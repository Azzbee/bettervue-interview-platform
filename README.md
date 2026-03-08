# BetterVue Interview Platform

Iterate Hackathon project. An AI-powered interview assessment system that monitors live video interviews in real time, transcribes both speakers, runs windowed LLM evaluations during the session, and produces structured post-interview scoring for interviewers.

The core use case is quant finance interviews: the system tracks whether specific technical topics were covered, rates question difficulty and interviewer tone, and flags issues as they occur.

---

## Problem

Interviewers have no objective feedback on their own performance. They may cover only a subset of required topics, ask questions at the wrong difficulty level, or use an unintentionally harsh tone. Human observers are expensive and inconsistent. This system provides automated, real-time coaching and a structured post-interview report.

---

## How It Works

### Real-Time Audio Pipeline (`jawad-livekit/`)

The pipeline runs as a Python process that joins the LiveKit room as a silent observer alongside the interviewer and candidate.

```
Interviewer mic  ──┐
                   ├──> LiveKit Room ──> LiveKitHandler ──> ElevenLabsSTT (per speaker)
Candidate mic   ──┘                                              │
                                                                 │  partial / committed transcript
                                                                 ▼
                                                          TranscriptBuffer
                                                          (20s windows, 10s overlap,
                                                           speaker-turn triggering)
                                                                 │
                                                                 │  BufferedWindow
                                                                 ▼
                                                        InterviewEvaluator
                                                        (Anthropic claude-sonnet-4-5)
                                                                 │
                                                                 ▼
                                            transcripts/{room}_{timestamp}/
                                            ├── transcripts.json
                                            ├── transcripts.txt
                                            ├── evaluations.json
                                            └── evaluations.txt
```

**Audio flow in detail:**

1. `LiveKitHandler` connects to the room using the LiveKit Python SDK (`livekit.rtc`), subscribes to all audio tracks, and maps participant identities to speaker labels (`recruiter` or `candidate`) based on the identity string. Participants whose identity contains `"interviewer"` become `recruiter`; those containing `"candidate"` become `candidate`. Join order is used as a fallback.

2. `SpeakerStreamManager` buffers raw PCM frames from each participant into 200ms chunks, then streams them over WebSocket to ElevenLabs Realtime STT (`wss://api.elevenlabs.io/v1/speech-to-text/realtime`, model `scribe_v2_realtime`). Audio is sent as base64-encoded PCM at 16kHz mono 16-bit. Voice activity detection threshold is set to 0.3.

3. ElevenLabs returns `partial_transcript` and `committed_transcript` events. Only committed (final) transcripts are passed to the buffer and saved.

4. `TranscriptBuffer` accumulates final transcripts. It triggers an evaluation when either the window reaches 20 seconds, or a speaker turn occurs and the window contains at least 5 seconds of content. It preserves a 10-second overlap between windows to maintain context continuity.

5. `InterviewEvaluator` sends each `BufferedWindow` to the Anthropic API with a structured prompt that includes the 11-topic quant finance taxonomy. Claude returns JSON with subject relevance, question difficulty, interviewer tone, confidence scores, key topics detected, and flags.

6. Evaluations and transcripts are written incrementally to timestamped session directories. Incremental writes mean data is preserved even if the session crashes.

### Live Observer Dashboard (`quantcoach-ai-main/`)

A React/TypeScript single-page application serving as the recruiter-facing observer view. It runs in demo mode with simulated real-time updates. Three tabs:

- **Live Session**: Three-column layout with performance metrics on the left (coverage score, script adherence, bias alerts, consistency), a scrolling live transcript feed with per-speaker audio activity visualizer in the center, and an alerts/AI coaching suggestions panel on the right. A bottom bar shows topic coverage progress across Technical, Behavioral, and Market Knowledge categories.
- **Interviewer Profile**: Background information about the interviewer, including experience, education, specializations, behavioral insights from the session, and the full session transcript.
- **AI Reviews**: Post-session report. Shows an overall score out of 10, strengths with individual scores, areas for improvement with severity levels and specific actionable suggestions, and a bias check status.

### Topic Coverage Tracking (`tools/`)

Two standalone Python scripts used for prototyping and batch analysis:

- `check_list.py`: Local embedding approach (French). Uses `SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')` and cosine similarity to match recruiter questions against a question bank. Tracks which topics have been covered during the interview.

- `check_list_api.py`: Claude-based approach (English). Uses the Anthropic API (claude-3-haiku) for zero-shot topic classification. Processes conversation turns as they alternate between recruiter and candidate, classifying which of the 11 quant themes were discussed. Produces a coverage report with a score.

---

## Features

**Real-time dual-speaker transcription**
- Separate audio streams per participant, processed in parallel
- Speaker labeling by participant identity
- Partial transcripts shown in real time; only final transcripts stored and evaluated

**Windowed LLM evaluation**
- 20-second evaluation windows with 10-second overlap
- Hybrid triggering: time-based or on speaker turn
- Evaluates: subject relevance (on_topic / partially_relevant / off_topic), question difficulty (easy / medium / hard), interviewer tone (harsh / neutral / encouraging)
- Confidence scores (0.0-1.0) per dimension, plus key topics and flags per window

**Quant finance topic taxonomy**
Eleven tracked themes: CV_TECHNIQUES, REGULARIZATION, FEATURE_SELECTION, STATIONARITY, TIME_SERIES_MODELS, OPTIMIZATION_PYTHON, LOOKAHEAD_BIAS, DATA_PIPELINE, BEHAVIORAL_PRESSURE, BEHAVIORAL_TEAMWORK, EXTRA (off-topic).

**Persistent session output**
- Incremental writes to both JSON and human-readable text
- Timestamped session directories

**Observer dashboard**
- Live transcript feed with auto-scroll and audio visualizer
- Real-time alerts for bias, script deviations, AI coaching suggestions
- Topic coverage progress by category
- Post-interview scored report with actionable improvement suggestions

---

## Architecture

```
BetterVue-Interview-Platform/
├── jawad-livekit/                          # Python backend
│   ├── audio_pipeline/
│   │   ├── pipeline.py                     # AudioPipeline: per-speaker stream coordination
│   │   ├── livekit_handler.py              # LiveKitHandler: room connection, track subscription
│   │   ├── elevenlabs_stt.py               # ElevenLabsSTT: WebSocket STT client
│   │   ├── audio_converter.py              # PCM frame conversion
│   │   └── models.py                       # Transcript, EvaluationResult, BufferedWindow, enums
│   ├── transcript_buffer.py                # TranscriptBuffer: sliding window with overlap
│   ├── interview_evaluator.py              # InterviewEvaluator: Anthropic Claude integration
│   ├── run_audio_agent_with_evaluation.py  # Main runner: transcription + LLM evaluation
│   ├── run_audio_agent_with_storage.py     # Simple runner: transcription only
│   ├── client-for-friends.html             # Browser client for joining the LiveKit room
│   ├── requirements.txt
│   └── transcripts/                        # Session output (generated at runtime)
│
├── quantcoach-ai-main/                     # React frontend
│   └── src/
│       ├── pages/Index.tsx                 # Main dashboard (tabs, state, demo mode)
│       └── components/dashboard/
│           ├── DashboardHeader.tsx         # Session status, timer, session controls
│           ├── MetricsPanel.tsx            # Coverage score, script adherence, bias alerts
│           ├── TranscriptFeed.tsx          # Scrolling transcript with audio visualizer
│           ├── AlertPanel.tsx              # Alerts and AI coaching suggestions
│           └── CoverageProgressBar.tsx     # Topic coverage by category
│
└── tools/
    ├── check_list.py                       # Local embedding topic tracker (French)
    └── check_list_api.py                   # Claude batch topic analyzer (English)
```

---

## Tech Stack

**Python backend**
- `livekit >= 0.11.0` and `livekit-api >= 0.6.0` — WebRTC room connection and audio track streaming
- `websockets >= 12.0` — ElevenLabs STT WebSocket connection
- `anthropic >= 0.34.0` — Claude API for real-time evaluation (model: `claude-sonnet-4-5`)
- `numpy >= 1.24.0` — PCM audio frame processing
- `python-dotenv` — environment variable management
- Python 3.12

**React frontend**
- React 18 + TypeScript
- Vite + Tailwind CSS + shadcn/ui (Radix UI primitives)
- Recharts for data visualization
- Built with Lovable (AI-assisted UI generation)

**External services**
- LiveKit Cloud — WebRTC room infrastructure
- ElevenLabs Realtime STT — WebSocket-based speech-to-text, model `scribe_v2_realtime`
- Anthropic Claude — windowed interview evaluation (claude-sonnet-4-5)

**Tools (prototype and research scripts)**
- `sentence-transformers` — multilingual embedding model for local topic coverage tracking
- `scikit-learn` — cosine similarity for question matching
- `anthropic` (claude-3-haiku) — batch transcript topic classification

---

## Setup and Running

### Prerequisites

- Python 3.12 (Conda/Miniconda recommended; virtual environment at `iterate-hack/`)
- Node.js and npm (for the frontend)
- API keys for LiveKit, ElevenLabs, and Anthropic

### Environment Variables

Create a `.env` file at the project root (one level above `jawad-livekit/`):

```
LIVEKIT_URL=wss://your-livekit-server.livekit.cloud
LIVEKIT_API_KEY=your-livekit-api-key
LIVEKIT_API_SECRET=your-livekit-api-secret
ELEVENLABS_API_KEY=your-elevenlabs-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key
```

### Python backend

```bash
# Activate virtual environment
source iterate-hack/bin/activate

# Install dependencies
cd jawad-livekit
pip install -r requirements.txt

# Run with real-time LLM evaluation (requires ElevenLabs + Anthropic keys)
python run_audio_agent_with_evaluation.py

# Run transcription only (requires ElevenLabs key only)
python run_audio_agent_with_storage.py
```

The agent connects to the LiveKit room named `test1` and waits up to 60 seconds for at least two participants to join. Transcripts and evaluations are written to `jawad-livekit/transcripts/test1_<timestamp>/` as they arrive.

### Browser client

Open `jawad-livekit/client-for-friends.html` in a browser or serve it over HTTP (required for camera/microphone permissions in some browsers):

```bash
cd jawad-livekit
python -m http.server 8080 --bind 0.0.0.0
# Open http://localhost:8080/client-for-friends.html
```

Enter the room name (`test1`), select a role (Interviewer or Candidate), and click Join. The client generates a LiveKit JWT token client-side using the credentials in the HTML file.

### React dashboard

```bash
cd quantcoach-ai-main
npm install
npm run dev
```

The dashboard opens in demo mode with simulated data. The Demo Mode toggle in the header controls whether metrics and coverage scores animate over time.

### Topic analysis tools

```bash
source iterate-hack/bin/activate
pip install sentence-transformers scikit-learn anthropic

# Local embedding tracker
python tools/check_list.py

# Claude batch analyzer
python tools/check_list_api.py
```

---

## Configuration

**Evaluation window parameters** (in `run_audio_agent_with_evaluation.py`):

```python
buffer = TranscriptBuffer(
    window_size_seconds=20.0,             # Max window duration before triggering
    overlap_seconds=10.0,                  # Context carried into the next window
    min_transcripts_for_evaluation=2       # Minimum final transcripts to trigger
)

evaluator = InterviewEvaluator(
    api_key=ANTHROPIC_API_KEY,
    model="claude-sonnet-4-5"
)
```

Smaller windows give faster feedback with less context. Larger windows give better accuracy but increase latency. The 10-second overlap is the recommended baseline for continuity.

**Speaker identity mapping** (`AudioPipeline` constructor):

```python
pipeline = AudioPipeline(
    ...
    recruiter_identity="interviewer",
    candidate_identity="candidate"
)
```

These strings are matched against participant identity substrings. Participants whose identity contains `"interviewer"` are labeled as recruiter; those containing `"candidate"` are labeled as candidate. The identity used when joining the room via the browser client must match these strings.

---

## Session Output Format

Each run creates `jawad-livekit/transcripts/{room}_{YYYYMMDD_HHMMSS}/` with four files:

**transcripts.json**
```json
{
  "room": "test1",
  "session_start": "2025-11-15T20:45:00.000000",
  "transcripts": [
    {
      "timestamp": "2025-11-15T20:45:01.123456",
      "speaker": "recruiter",
      "text": "Tell me about your experience with cross-validation.",
      "is_final": true
    }
  ]
}
```

**evaluations.json**
```json
{
  "room": "test1",
  "total_evaluations": 6,
  "evaluations": [
    {
      "timestamp": "2025-11-15T20:45:22.000000",
      "window_start": "2025-11-15T20:45:00.000000",
      "window_end": "2025-11-15T20:45:22.000000",
      "transcripts_evaluated": 4,
      "subject_relevance": "on_topic",
      "question_difficulty": "medium",
      "interviewer_tone": "neutral",
      "summary": "Recruiter asking about cross-validation; candidate explaining walk-forward validation.",
      "key_topics": ["CV_TECHNIQUES"],
      "flags": [],
      "confidence_subject": 0.92,
      "confidence_difficulty": 0.85,
      "confidence_tone": 0.88,
      "raw_llm_response": null
    }
  ]
}
```

---

## Known Issues

**Pipeline not connected to dashboard.** The Python backend writes to local files. The React dashboard operates in demo mode only. No WebSocket or API layer exists to stream live data from the pipeline to the UI. Connecting them would require adding a server (FastAPI or similar) and a WebSocket endpoint.

**Claude model errors in saved transcripts.** The session data in `jawad-livekit/transcripts/` shows evaluation failures because the model IDs used during hackathon testing (`claude-3-5-sonnet-20241022`, `claude-3-5-sonnet-20240620`) returned 404 errors. The evaluator was updated to use `claude-sonnet-4-5`. Verify the model name is available on your Anthropic account tier.

**Credentials in source.** `client-for-friends.html` embeds LiveKit API key and secret directly in JavaScript. `tools/check_list_api.py` and `tools/check_list_full.py` have Anthropic API keys hardcoded. These are hackathon credentials and should be rotated.

**No server process.** The `CLAUDE.md` references a `server.py` and an `interview_agent.py` entrypoint in `jawad-livekit/`. These files do not exist. The archived `_archive/interview_agent.py` shows an earlier approach using the LiveKit Agents framework with Deepgram STT and OpenAI LLM — this was replaced by the direct WebSocket implementation with ElevenLabs.

**No resume analysis.** Resume parsing and analysis were planned but not implemented.

---

## Hackathon Context

Built at the Iterate Hackathon in November 2025. The primary working component is the audio pipeline in `jawad-livekit/` — real-time dual-speaker transcription and windowed LLM evaluation were demonstrated live. The React dashboard (`quantcoach-ai-main/`) represents the intended end-state recruiter UI but was developed in parallel and not connected to the live pipeline within the hackathon timeframe.
