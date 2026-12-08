# Voice Relay

**Hands-free browser voice UI backed by server-side `whisper.cpp` transcription and Groq LLM replies — tap once, talk, and loop straight back to listening without relying on browser `SpeechRecognition`.**

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115.6-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![whisper.cpp](https://img.shields.io/badge/STT-whisper.cpp-black)](https://github.com/ggerganov/whisper.cpp)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/the-shit?style=flat)](https://github.com/Osaka-Research/the-shit/stargazers)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Osaka-Research/the-shit)

[Quick Start](#quick-start) · [Why Voice Relay](#why-voice-relay) · [Features](#features) · [How It Works](#how-it-works) · [Configuration](#configuration)

```mermaid
flowchart LR
    Mic["Browser Mic<br/>Web Audio PCM -> 16 kHz WAV"] -->|RMS silence detector| Transcribe["POST /api/transcribe<br/>FastAPI"]
    Transcribe -->|multipart WAV| Whisper["whisper-server<br/>127.0.0.1:8090"]
    Whisper -->|transcript JSON| Reply["POST /api/reply<br/>FastAPI"]
    Reply -->|GROQ_API_KEY set| Groq["Groq Chat API<br/>openai/gpt-oss-20b"]
    Reply -->|no key / error| Fallback["Canned Fallback<br/>10 built-in replies"]
    Groq --> UI["Orb UI + Caption<br/>Optional speechSynthesis TTS"]
    Fallback --> UI
    UI -->|re-arms mic| Mic
```

---

## Why Voice Relay

Browser-native `SpeechRecognition` triggers Android system beeps on every start/stop, lacks Firefox support, and drops auto-restart on Safari. Self-hosting both Whisper and an LLM on a single CPU instance causes severe contention, while running `whisper.cpp` locally alongside a hosted Groq LLM keeps speech recognition consistent across browsers and keeps text generation fast.

| Approach | Browser Support | Per-Utterance Beeps | Server Compute | Setup |
|---|---|---|---|---|
| Browser `SpeechRecognition` | Chrome-only / flaky Safari | Yes (Android) | None | Zero |
| Local Whisper + Local 3B LLM | Modern browsers | None | Heavy CPU/RAM + 10 GB disk | Complex |
| **Voice Relay (`whisper.cpp` + Groq)** | **Chrome, Firefox, Safari, Edge** | **None** | **1 vCPU / 2 GB RAM (no disk)** | **1 Docker image** |

---

## Features

- **Hands-free continuous loop**: Tap the animated orb once (`idle` → `listening` → `thinking` → `speaking`) and it automatically re-arms after each reply without holding buttons or tapping again.
- **Zero-transcode WAV pipeline**: The browser captures raw PCM via `AudioContext`, downsamples to 16 kHz mono, and encodes standard 16-bit WAV client-side so `whisper-server` decodes it natively without spawning `ffmpeg` per request.
- **Client-side RMS silence detection**: Ends utterances automatically after `900 ms` of silence (`SPEECH_THRESHOLD = 0.02`), re-arms after `7000 ms` if no speech is detected, and caps recordings at `20000 ms`.
- **Resident `whisper-server` subprocess**: Compiled from `whisper.cpp` in Docker (`-DGGML_NATIVE=OFF` for portable CPU execution) and kept resident on `127.0.0.1:8090` with `--best-of 1 --no-fallback`.
- **Resilient LLM replies + optional TTS**: Routes transcripts to Groq's chat completions endpoint (`max_tokens: 80`), falls back to built-in replies if `GROQ_API_KEY` is unset or unreachable, and keeps browser `speechSynthesis` voice output toggleable (off by default).

---

## Quick Start

> **Note:** `navigator.mediaDevices.getUserMedia` requires HTTPS in production or `http://localhost` for local testing.

### Option 1: Docker (Recommended)

1. **Clone and build** (defaults to `tiny.en`; pass `--build-arg WHISPER_MODEL=base.en` for higher accuracy):
   ```bash
   git clone https://github.com/Osaka-Research/the-shit.git
   cd the-shit
   docker build -t voice-relay .
   ```

2. **Run the container** (omit `GROQ_API_KEY` to test with built-in fallback replies):
   ```bash
   docker run --rm -p 10000:10000 \
     -e GROQ_API_KEY=gsk_your_key_here \
     voice-relay
   ```

3. **Verify and open**:
   ```bash
   curl http://localhost:10000/api/health
   # Expected: {"status":"ok"}
   ```
   Open `http://localhost:10000`, allow microphone access, and tap the orb.

### Option 2: Render Blueprint

1. Click **Deploy to Render** above (or create a **New + → Blueprint** pointed at this repo — Render reads [`render.yaml`](render.yaml) on the `standard` plan).
2. Add `GROQ_API_KEY` in the Render dashboard under **Environment** (get a key at [console.groq.com](https://console.groq.com)) and trigger a **Manual Deploy** so the container picks up the new variable.
3. Open your `.onrender.com` HTTPS URL on desktop or mobile and tap **Start Conversation**.

### Option 3: Local Python Development

Requires a local [`whisper.cpp`](https://github.com/ggerganov/whisper.cpp) build (`cmake -B build && cmake --build build -j --target whisper-server` and `./models/download-ggml-model.sh base.en`):

1. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Start FastAPI + `whisper-server`**:
   ```bash
   WHISPER_SERVER_BIN=/path/to/whisper.cpp/build/bin/whisper-server \
   WHISPER_MODEL_PATH=/path/to/whisper.cpp/models/ggml-base.en.bin \
   LD_LIBRARY_PATH=/path/to/whisper.cpp/build/bin \
   GROQ_API_KEY=gsk_your_key_here \
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

3. **Verify**:
   ```bash
   curl http://localhost:8000/api/health
   # Expected: {"status":"ok"}
   ```

---

## How It Works

1. **Capture & Silence Detection (`app/static/app.js`)**: `startSession()` opens `getUserMedia({ audio: true })` and connects an `AnalyserNode` (`fftSize = 1024`) plus a `ScriptProcessorNode` (`4096` buffer) routed through a muted `GainNode`. Every `100 ms`, `volumeTick()` computes time-domain RMS and stops the utterance after `900 ms` of post-speech silence.
2. **Client WAV Encoding (`app/static/app.js`)**: Audio shorter than `0.3 s` or with no speech above threshold is skipped. Valid utterances are linearly downsampled to `16000 Hz`, packed into a 16-bit mono WAV `Blob`, and `POST`ed to `/api/transcribe`.
3. **Server Transcription (`app/main.py`)**: On FastAPI startup, `start_whisper_server()` spawns `whisper-server` on `127.0.0.1:8090` and waits up to `60 s` for the socket. `/api/transcribe` forwards the uploaded WAV to `http://127.0.0.1:8090/inference` (`120 s` timeout) and returns `{"transcript": "..."}`.
4. **LLM Reply & Loop Restart (`app/main.py` → `app/static/app.js`)**: The frontend posts `{ transcript }` to `/api/reply`, which queries `https://api.groq.com/openai/v1/chat/completions` (`30 s` timeout) or falls back to `CANNED_REPLIES`. The reply renders in the live caption and optional history drawer, optionally speaks via `speechSynthesis`, and immediately re-arms listening.

### Key Files

| Path | Role |
|---|---|
| `app/main.py` | FastAPI server, `whisper-server` subprocess lifecycle, `/api/transcribe` & `/api/reply` |
| `app/static/app.js` | Web Audio PCM capture, RMS silence detector, 16 kHz WAV encoder, state loop |
| `app/static/index.html` | Single-page orb UI, voice toggle, live caption, collapsible history drawer |
| `app/static/style.css` | Orb state animations (`idle`, `listening`, `thinking`, `speaking`) and layout |
| `Dockerfile` | Multi-stage build compiling `whisper-server` + downloading Whisper model into Python 3.12 |
| `render.yaml` | Render Docker service definition (`standard` plan, `/api/health` check) |
| `requirements.txt` | Pinned FastAPI, Uvicorn, Pydantic, HTTPX, and `python-multipart` dependencies |

---

## Configuration

### Environment Variables

| Name | Default | Description |
|---|---|---|
| `GROQ_API_KEY` | `""` | Groq API key from [console.groq.com](https://console.groq.com). Unset = canned fallback replies |
| `GROQ_MODEL` | `openai/gpt-oss-20b` | Any chat model ID from [Groq's catalog](https://console.groq.com/docs/models) |
| `GROQ_SYSTEM_PROMPT` | Voice-assistant prompt | Overrides the system prompt sent to Groq (`1–2` concise sentences by default) |
| `WHISPER_SERVER_BIN` | `whisper-server` | Path to the `whisper-server` binary (`/opt/whisper/bin/whisper-server` in Docker) |
| `WHISPER_MODEL_PATH` | `models/ggml-base.en.bin` | Path to GGML model (`/opt/whisper/models/ggml-model.bin` in Docker) |
| `WHISPER_SERVER_PORT` | `8090` | Localhost port for the resident `whisper-server` subprocess |
| `WHISPER_THREADS` | `2` | CPU threads passed to `whisper-server -t`; keep `<=` dedicated vCPUs |
| `PORT` | `10000` | HTTP port bound by `uvicorn` inside the Docker image |
| `LOG_LEVEL` | `INFO` | Python logging level |

### Docker Build Arguments

| Name | Default | Description |
|---|---|---|
| `WHISPER_MODEL` | `tiny.en` | GGML model downloaded during `docker build` (e.g., `tiny.en`, `base.en`) |

### HTTP Endpoints

| Method | Path | Request | Response |
|---|---|---|---|
| `GET` | `/` | — | Web UI (`app/static/index.html`) |
| `GET` | `/api/health` | — | `{"status": "ok"}` |
| `POST` | `/api/transcribe` | `multipart/form-data` (`file`) | `{"transcript": "..."}` |
| `POST` | `/api/reply` | `{"transcript": "...", "history": [...]}` | `{"reply": "..."}` |

---

If this saved you time debugging browser `SpeechRecognition` or deploying `whisper.cpp`, consider starring the repo so others can find it.
