# Voice Dictation Server — Design Document

**Date:** 2026-01-29

## Overview

A real-time voice dictation system. Speak into a microphone and
transcribed text appears in the currently active text field on macOS.

The system consists of three components: a native macOS client, a
Dockerized Go server running voice activity detection, and swappable
STT backend containers behind a shared gRPC contract.

## Architecture

```
Client → Go Server (TEN VAD) → STTService gRPC interface
                                        │
                              ┌─────────┴─────────┐
                              │                    │
                        whisper.cpp           WhisperX
                        (Go container)     (Python container)
                        implements           implements
                        STTService           STTService
```

### Data Flow

```
Mic → Client → [ConnectRPC bidi stream] → Go Server → TEN VAD
                                                         │
                                              speech chunks only
                                                         │
                                                    STT Service
                                                         │
                                                   transcribed text
                                                         │
Client ← [ConnectRPC return stream] ← Go Server ← ← ← ←
   │
Paste into active text field
```

## Components

### 1. macOS Client (Go, native)

A single Go binary with three concerns:

- **Audio Capture** — CoreAudio via cgo. Opens default input device,
  captures 16kHz mono PCM, packages into `AudioChunk` messages. Runs
  in its own goroutine.
- **ConnectRPC Stream** — Opens a `Dictate` bidi stream to the server.
  One goroutine sends audio chunks, another reads `TranscriptSegment`
  responses.
- **Text Injection** — Writes received text to clipboard via
  `NSPasteboard`, simulates Cmd+V via `CGEventCreateKeyboardEvent`.
  Pastes into whatever field is currently focused.

**Lifecycle:** CLI process. Start it, it opens the mic and connects.
Ctrl+C to stop. No GUI for v1.

**Permissions:** macOS prompts for microphone access and accessibility
access (for simulated keystrokes). Both are one-time grants.

### 2. Go Server (Docker)

Receives the inbound audio stream and runs a pipeline:

1. **Audio Receiver** — Accepts the `Dictate` stream, buffers incoming
   `AudioChunk` messages, feeds raw PCM into the VAD.
2. **VAD Processor** — Wraps TEN VAD via Go bindings. Consumes 16kHz
   PCM frames (10ms or 16ms hops), tracks speech/non-speech state
   transitions. When a speech segment ends (silence detected), emits
   the accumulated speech audio as a complete `AudioSegment`.
3. **STT Dispatcher** — Takes completed speech segments, calls the
   internal `STTService.Transcribe` RPC, sends resulting text back on
   the response stream.

**Error handling:** If the STT service is unavailable, the server
returns a gRPC status error on the stream. The client can reconnect
and retry. No audio is persisted — if it's lost, it's lost. Stateless.

**Configuration:** STT service address, VAD sensitivity threshold,
minimum speech duration (to filter coughs/clicks).

### 3. STT Backends (Docker)

Both backends implement the same `STTService` protobuf contract.

#### whisper.cpp (Go container)

- Uses whisper.cpp Go bindings
- Loads GGML model at startup
- CPU-friendly, also supports CUDA/Metal
- Default backend

#### WhisperX (Python container)

- Python gRPC server
- Loads model at startup, keeps in memory
- Receives raw PCM, converts to numpy, runs `whisperx.transcribe()`
- Requires GPU (NVIDIA CUDA)
- Abstract `STTBackend` base class for future backends

```python
class STTBackend(ABC):
    @abstractmethod
    def transcribe(self, pcm_data: bytes, sample_rate: int) -> str:
        ...
```

## Protobuf Contracts

### Dictation Service (client ↔ server)

```protobuf
service DictationService {
  rpc Dictate(stream AudioChunk) returns (stream TranscriptSegment);
}

message AudioChunk {
  bytes pcm_data = 1;
  int64 timestamp_ms = 2;
}

message TranscriptSegment {
  string text = 1;
  bool is_final = 2;
}
```

### STT Service (server ↔ STT backend, internal)

```protobuf
service STTService {
  rpc Transcribe(AudioSegment) returns (TranscriptResult);
}

message AudioSegment {
  bytes pcm_data = 1;
  int64 duration_ms = 2;
}

message TranscriptResult {
  string text = 1;
  float confidence = 2;
}
```

The STT interface is **unary**, not streaming. The Go server collects
a full VAD-segmented speech chunk, then sends it as one request. VAD
pre-segments the audio so the always-open TCP connection of streaming
is unnecessary.

The `is_final` field on `TranscriptSegment` leaves room for partial
results later but is not required for v1.

## Docker Compose

```yaml
services:
  dictation-server:
    build: ./server
    ports:
      - "50051:50051"
    environment:
      - STT_ADDRESS=stt-whisper-cpp:50052
      - VAD_THRESHOLD=0.5
      - MIN_SPEECH_MS=250

  stt-whisper-cpp:
    build: ./stt-whisper-cpp
    ports:
      - "50052:50052"
    volumes:
      - ./models:/models
    environment:
      - MODEL_PATH=/models/ggml-base.en.bin

  stt-whisperx:
    build: ./stt-whisperx
    ports:
      - "50052:50052"
    volumes:
      - ./models:/models
    environment:
      - MODEL_SIZE=base.en
    profiles:
      - whisperx
    deploy:
      resources:
        reservations:
          devices:
            - capabilities: [gpu]
```

- `docker compose up` starts whisper.cpp by default
- `docker compose --profile whisperx up` starts WhisperX instead
- Model weights mounted as volume, persist across rebuilds
- `STT_ADDRESS` is the only config to switch backends

## Project Structure

```
voice-dictation/
  proto/
    dictation.proto
    stt.proto
  server/
    main.go
    vad.go
    stt_client.go
    Dockerfile
  client/
    main.go
    audio_darwin.go
    inject_darwin.go
  stt-whisper-cpp/
    main.go
    Dockerfile
  stt-whisperx/
    server.py
    backends/
      whisperx.py
    Dockerfile
  models/
  docker-compose.yml
```

## Key Design Decisions

1. **ConnectRPC over WebSocket** — VAD pre-segments audio into
   discrete chunks, so an always-open TCP connection is unnecessary.
   Request-scoped streams fit the actual data flow.

2. **Swappable STT via shared protobuf contract** — Any container
   implementing `STTService` can be used. Switch via config.

3. **Text injection via clipboard + paste** — More reliable across
   macOS apps than direct keystroke simulation. Works with any text
   field.

4. **Stateless server** — No audio persistence. Lost audio is lost.
   Keeps the server simple and the failure modes obvious.

5. **TEN VAD in Go server** — C library with Go bindings runs
   in-process. Low latency, no network hop for VAD.
