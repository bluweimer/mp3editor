# Slack Call Recording Analysis — Implementation Todo

## Overview
A Slack bot that:
1. Detects when a call recording is shared in a channel
2. Sends the audio to Hume AI for emotion/prosody/sarcasm analysis
3. Identifies awkward or notable interaction moments
4. Clips those moments from the MP3
5. Posts the clips back to the Slack channel

---

## Phase 1 — Project Setup

- [ ] Initialize Python project with `pyproject.toml` or `requirements.txt`
- [ ] Install core dependencies:
  - `slack-bolt` — Slack event handling and API calls
  - `hume` — Hume AI Python SDK (`hume[audio]`)
  - `pydub` — MP3 slicing and export (requires `ffmpeg` system dep)
  - `httpx` or `requests` — downloading Slack files
  - `python-dotenv` — environment variable management
- [ ] Install system dependency: `ffmpeg`
- [ ] Create `.env` file with slots for:
  - `SLACK_BOT_TOKEN` (xoxb-...)
  - `SLACK_APP_TOKEN` (xapp-... for Socket Mode) or signing secret for HTTP
  - `HUME_API_KEY`

---

## Phase 2 — Slack App Configuration

- [ ] Create a Slack App at https://api.slack.com/apps
- [ ] Enable the following **Bot Token Scopes**:
  - `files:read` — download shared files
  - `files:write` — upload result clips
  - `channels:history` / `groups:history` — read messages
  - `chat:write` — post messages
- [ ] Subscribe to **Event Subscriptions**:
  - `file_shared` — triggers when any file is uploaded to a channel
  - `message.channels` (optional, for command triggers)
- [ ] Enable **Socket Mode** (recommended for dev; avoids public URL requirement)
  - Generate an App-Level Token with `connections:write` scope
- [ ] Install app to workspace and capture Bot Token

### Slack File Download Flow
```
file_shared event → call files.info API → get url_private_download
→ GET request with Authorization: Bearer <BOT_TOKEN> header → raw audio bytes
```

- [ ] Implement `download_slack_file(file_id, bot_token) -> bytes`
  - Call `client.files_info(file=file_id)` to get metadata
  - Check `file.mimetype` is audio (`audio/mpeg`, `audio/mp4`, `audio/ogg`, etc.)
  - Fetch `file.url_private_download` with `Authorization` header
  - Return raw bytes and original filename

---

## Phase 3 — Hume AI Integration

### Key Hume Concepts
- **Expression Measurement API** — batch job that analyzes audio for:
  - `prosody` model: emotion scores + speech features per utterance with **timestamps**
  - Each prediction includes `time.begin` / `time.end` (seconds) and emotion scores
  - 48 emotions scored 0–1 (e.g., Awkwardness, Contempt, Confusion, Amusement, Sarcasm-adjacent signals)
- **Relevant emotion signals for "awkward" moments**:
  - `Awkwardness` — direct signal
  - `Confusion` — misunderstanding cues
  - `Contempt` — dismissive tone
  - `Distress` — uncomfortable exchanges
  - `Embarrassment` — social friction
  - `Doubt` — uncertainty/hedging
  - Note: Hume has **no dedicated sarcasm model**. Best approach: cross-reference
    the **Prosody** model (acoustic incongruence — high `Amusement` + low `Joy`) with
    the **Language** model (up to 50 tokens of context — flags meaning shifts). A
    mismatch between positive-word content and negative/amused prosody = sarcasm signal.

### Implementation Steps

- [ ] Submit audio job via Hume SDK (current API as of 2025):
  ```python
  from hume import HumeClient
  from hume.expression_measurement.batch import Models, Prosody, Language

  client = HumeClient(api_key=HUME_API_KEY)

  job = client.expression_measurement.batch.start_inference_job(
      models=Models(
          prosody=Prosody(granularity="utterance"),
          language=Language(granularity="sentence"),  # for sarcasm via text
      ),
      urls=["https://signed-url-to-recording.mp3"],
      # OR use local file upload (max 100MB) via multipart form
  )
  ```
  Note: File size limits — 1 GB via URL, 100 MB via local upload, max 3 hours duration.

- [ ] Poll for completion then retrieve predictions:
  ```python
  import time
  while True:
      details = client.expression_measurement.batch.get_job_details(id=job.job_id)
      if details.state.status == "COMPLETED":
          break
      time.sleep(5)
  predictions = client.expression_measurement.batch.get_job_predictions(id=job.job_id)
  ```
  (Alternatively set `callback_url=` on submit to receive a webhook instead of polling.)

- [ ] Parse predictions to extract per-utterance emotion scores and timestamps:
  ```python
  segments = (
      predictions[0]["results"]["predictions"][0]
      ["models"]["prosody"]["grouped_predictions"][0]["predictions"]
  )
  for seg in segments:
      begin    = seg["time"]["begin"]   # seconds (float)
      end      = seg["time"]["end"]
      emotions = {e["name"]: e["score"] for e in seg["emotions"]}
      text     = seg.get("text", "")   # transcript of this utterance
  ```
- [ ] Implement `score_awkwardness(emotions: dict) -> float`:
  - Weighted sum of: `Awkwardness`, `Embarrassment`, `Confusion`, `Contempt`, `Distress`, `Doubt`
  - Penalize high `Joy` / `Interest` (those are "good" moments)
  - Optionally flag sarcasm via `Amusement` spike + `Contempt` spike
- [ ] Implement `find_awkward_moments(predictions, threshold=0.4) -> list[dict]`:
  - Returns list of `{begin, end, score, top_emotions}` for utterances above threshold
  - Merge adjacent utterances within 1–2 seconds into a single clip segment
  - Cap at N clips (e.g., top 5 by score) to avoid spamming

---

## Phase 4 — MP3 Clipping

- [ ] Implement `clip_audio(audio_bytes: bytes, begin_sec: float, end_sec: float, padding_sec=1.0) -> bytes`:
  ```python
  from pydub import AudioSegment
  import io

  audio = AudioSegment.from_file(io.BytesIO(audio_bytes))
  start_ms = max(0, int((begin_sec - padding_sec) * 1000))
  end_ms   = int((end_sec + padding_sec) * 1000)
  clip = audio[start_ms:end_ms]
  buf = io.BytesIO()
  clip.export(buf, format="mp3", bitrate="128k")
  return buf.getvalue()
  ```
- [ ] Add 1-second padding before/after each clip for context
- [ ] Handle edge cases: clip start < 0, clip end > total duration
- [ ] Implement `create_highlight_reel(audio_bytes, moments) -> bytes`:
  - Concatenate all awkward clips with a 0.5s silence gap between them
  - Option A: return individual clips
  - Option B: return a single combined highlight reel

---

## Phase 5 — Slack Bot Event Handler

- [ ] Set up Bolt app with Socket Mode:
  ```python
  from slack_bolt import App
  from slack_bolt.adapter.socket_mode import SocketModeHandler

  app = App(token=SLACK_BOT_TOKEN)

  @app.event("file_shared")
  def handle_file_shared(event, client, say):
      ...

  SocketModeHandler(app, SLACK_APP_TOKEN).start()
  ```
- [ ] In `handle_file_shared`:
  1. Get `file_id` from event payload
  2. Call `client.files_info(file=file_id)` — check it's an audio file
  3. Post an acknowledgment: "Analyzing your recording..."
  4. Download the audio bytes
  5. Save to a temp file, submit to Hume AI
  6. Await job completion (poll or use webhook)
  7. Parse results, find awkward moments
  8. Clip each moment
  9. Upload each clip via `client.files_upload_v2()`
  10. Reply in thread with summary of findings

- [ ] Implement `upload_clip_to_slack(client, channel, thread_ts, clip_path, label)`:
  ```python
  # Note: files.upload was sunset March 11, 2025. Use files_upload_v2 which
  # wraps files.getUploadURLExternal + files.completeUploadExternal internally.
  client.files_upload_v2(
      channel=channel,
      thread_ts=thread_ts,
      file=clip_path,                 # local file path
      filename=f"{label}.mp3",
      title=label,
      initial_comment=f"Notable moment: {label}"
  )
  ```
- [ ] Format the summary message:
  - List each clip with timestamp, duration, top emotions, awkwardness score
  - Use Slack Block Kit for a clean formatted card

---

## Phase 6 — Error Handling & Edge Cases

- [ ] Handle non-audio files gracefully (silently ignore or notify)
- [ ] Handle Hume job failures (retry once, then notify user)
- [ ] Handle recordings with no awkward moments found (post friendly message)
- [ ] Handle large files: Hume local upload limit is **100 MB**; for larger files upload
      to S3/GCS and pass a signed URL (limit: 1 GB, 3 hours max duration)
- [ ] Handle long recordings: consider chunking if > 3 hours
- [ ] Add timeout handling for Hume job polling (max wait ~5 min)
- [ ] Rate limiting: Slack file upload and Hume API rate limits

---

## Phase 7 — Configuration & Tuning

- [ ] Make awkwardness threshold configurable via env var (`AWKWARD_THRESHOLD=0.4`)
- [ ] Make max clips configurable (`MAX_CLIPS=5`)
- [ ] Make padding duration configurable (`CLIP_PADDING_SEC=1.0`)
- [ ] Define and tune the emotion weighting dict
- [ ] Add option to also detect "sarcasm moments" as a separate category

---

## Phase 8 — Testing

- [ ] Unit test `score_awkwardness()` with mock emotion dicts
- [ ] Unit test `find_awkward_moments()` with mock Hume predictions
- [ ] Unit test `clip_audio()` with a sample MP3 file
- [ ] Integration test: end-to-end with a real test recording
- [ ] Test Slack event handling with Slack's built-in test event tools

---

## Phase 9 — Deployment

- [ ] Containerize with Docker (include ffmpeg in image)
- [ ] Add `Dockerfile` and `docker-compose.yml`
- [ ] Deploy to Railway, Render, Fly.io, or any always-on host
  - Socket Mode = no public URL needed (simpler deployment)
- [ ] Set environment variables in deployment platform
- [ ] Add health check endpoint (optional, for HTTP mode)

---

## File Structure

```
mp3editor/
├── .env
├── requirements.txt
├── main.py               # Bolt app entry point + event handlers
├── hume_client.py        # Hume AI job submission + prediction parsing
├── audio_clipper.py      # pydub-based clipping logic
├── awkward_detector.py   # Emotion scoring + moment detection logic
├── slack_utils.py        # File download/upload helpers
└── todo.md
```

---

## Key API References

- **Hume AI Expression Measurement Overview**: https://dev.hume.ai/docs/expression-measurement/overview
- **Hume AI Batch API**: https://dev.hume.ai/docs/expression-measurement/rest
- **Hume Batch Start Inference Job**: https://dev.hume.ai/reference/expression-measurement-api/batch/start-inference-job
- **Hume Get Job Predictions**: https://dev.hume.ai/reference/expression-measurement-api/batch/get-job-predictions
- **Hume Python SDK**: https://github.com/HumeAI/hume-python-sdk
- **Slack Bolt Python**: https://github.com/slackapi/bolt-python
- **Slack `file_shared` event**: https://api.slack.com/events/file_shared
- **Slack `files.info`**: https://api.slack.com/methods/files.info
- **Slack files.upload sunset notice (March 2025)**: https://api.slack.com/changelog/2024-04-a-better-way-to-upload-files-is-here-to-stay
- **Slack files_upload_v2 tutorial**: https://api.slack.com/tutorials/tracks/uploading-files-python
- **pydub**: https://github.com/jiaaro/pydub
