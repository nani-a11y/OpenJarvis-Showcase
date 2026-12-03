# Tom / OpenJarvis — Local-First Personal AI Assistant

> [!NOTE]
> **Project Showcase Only:** This repository is a **public architectural showcase** for **Tom (OpenJarvis)**. It is **not** a downloadable software release, and it does not contain the private agent implementation, system prompts, configuration files, model weights, or runtime scripts.

---

## Introduction

**Tom (OpenJarvis)** is a personal AI assistant built from the ground up for **local-first operation**. The project explores how modern speech processing, local large language models (LLMs), multi-agent orchestration, and hardened system automation can operate together on modest consumer hardware without depending on cloud-hosted inference for core interaction.

### Project Vision

Our vision is a **modular, privacy-conscious, multi-agent personal assistant** that runs under the user's direct control—combining natural voice interaction, local reasoning, persistent memory, and safe tool execution while keeping sensitive context on the user's own machine.

---

## Core Capabilities Overview

| Area | Capability | Current Status |
| :--- | :--- | :--- |
| **Voice & Wake-Word** | Streaming wake-word detection ("Hey Tom") with energy-gated fallback | 🟡 **Experimental** |
| **Speech-to-Text** | Local transcription via Faster-Whisper (`base`, CPU `int8`) | 🟢 **Implemented** |
| **Text-to-Speech** | Local neural synthesis via Kokoro TTS | 🟢 **Implemented** |
| **Local LLM Inference** | Offline model execution through Ollama (`qwen2.5:3b`, `llama3.2:3b`) | 🟢 **Implemented** |
| **Multi-Agent Orchestration** | Task routing across specialized agent roles and managed agents | 🟢 **Implemented** |
| **Memory & Resource Monitoring** | SQLite FTS5 persistence and memory-pressure monitoring with hysteresis | 🟢 **Implemented** |
| **Tool & Automation Layer** | Hardened command execution and desktop/workflow automation | 🟢 **Implemented** |
| **API & Server** | FastAPI server with SSE streaming and capability policies | 🟢 **Implemented** |
| **Security Controls** | `shell=False` execution boundary, process-group isolation, explicit confirmation gates | 🟢 **Implemented** |
| **Audio Recovery & Barge-In** | Playback interruption, pre-roll audio buffering, and stream recovery | 🟡 **Implemented (Validation Ongoing)** |
| **Local-First Privacy** | Zero-cloud default for voice, memory, and primary LLM inference | 🟢 **Implemented** |
| **Modular Extensibility** | Pluggable engines, memory backends, and Rust/PyO3 native extensions | 🟢 **Implemented** |

> [!WARNING]
> **Experimental Wake-Word Status:** Neural and heuristic "Hey Tom" wake-word detection are under active research and empirical validation. While negative rejection has been significantly hardened in controlled tests, unseen-speaker recall is not yet at production-ready levels.

For a detailed breakdown of all 12 capability areas, see [FEATURES.md](./FEATURES.md).

---

## Conceptual Architecture

Tom is structured as a decoupled, event-driven pipeline separating audio I/O, speech processing, agent orchestration, local inference, and security enforcement.

```mermaid
flowchart LR
    U(["User"]) -->|"Voice Input"| VI["Audio Capture & Wake-Word"]
    VI -->|"Buffered Speech"| STT["Speech Recognition<br/>(Faster-Whisper)"]
    STT -->|"Transcribed Intent"| AO["Agent Orchestration<br/>& Memory"]
    AO -->|"Reasoning & Planning"| LLM["Local LLM (Ollama)<br/>& Hardened Tools"]
    LLM -->|"Structured Output"| RG["Response Generation"]
    RG -->|"Text"| TTS["Text-to-Speech<br/>(Kokoro TTS)"]
    TTS -->|"Spoken Audio"| U
```

For a deeper look at component boundaries and security isolation, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Technology Stack

All core runtime components verified in the development environment:

| Layer | Technologies |
| :--- | :--- |
| **Core Runtime** | Python, Rust + PyO3 (native acceleration workspace) |
| **Local LLM Serving** | Ollama (`qwen2.5:3b`, `llama3.2:3b`) |
| **Speech-to-Text (STT)** | Faster-Whisper |
| **Text-to-Speech (TTS)** | Kokoro TTS |
| **Wake-Word Research** | PyTorch (compact streaming CNN prototype) |
| **Audio Subsystem** | PipeWire / PortAudio (`sounddevice`, `soundfile`) |
| **API & Streaming** | FastAPI, Uvicorn, Pydantic, Server-Sent Events (SSE) |
| **Persistence** | SQLite (with FTS5 full-text search) |

---

## Development Hardware Profile

Reported engineering baselines and reliability tests are conducted on modest, CPU-only consumer hardware to ensure the architecture remains viable without dedicated GPUs:

- **CPU:** Intel Core i5-8265U (4 cores / 8 threads)
- **Memory:** 8 GB RAM
- **Graphics:** Intel UHD 620 (integrated; inference runs on CPU)
- **Audio Stack:** Linux desktop environment with PipeWire
- **Inference Mode:** CPU-based local inference (Ollama, Faster-Whisper `int8`, Kokoro TTS, PyTorch CPU)

> *Note: Latency, throughput, and memory headroom vary significantly by hardware configuration, thermal headroom, and selected model sizes.*

---

## Project Status & Roadmap

Tom / OpenJarvis is **actively developed**. Core security hardening, hardware baselining, and initial voice pipeline remediation have been completed, while hands-free wake-word reliability and long-duration stress testing remain active priorities.

- **Completed Milestones:** Security boundary hardening, hardware baseline profiling, audio capture/teardown race remediation, memory-pressure hysteresis, and initial neural wake-word prototyping.
- **Experimental Features:** Custom local "Hey Tom" streaming neural wake-word classifier.
- **Next Priorities:** Wake-word recall improvement, concurrency testing, memory and audio device recovery under stress, continuous operation validation, and release preparation.

See [PROJECT_STATUS.md](./PROJECT_STATUS.md) and [ROADMAP.md](./ROADMAP.md) for full details.

---

## Privacy & Security Philosophy

- **Privacy Philosophy:** Personal voice data, conversational memory, and local automation context belong on the user's device. Tom is designed so core voice interaction and reasoning execute locally without mandatory cloud telemetry or external data harvesting.
- **Security Philosophy:** An assistant with tool access must fail closed. Sensitive operations require explicit confirmation gates—never automatic approval bypasses—and command execution is constrained to non-shell argument vectors (`shell=False`) with process-group isolation and capability policies.

---

## Contact & Contribution Policy

This repository serves strictly as a **public showcase** of Tom / OpenJarvis's architecture, engineering milestones, and roadmap.

- **No Source Distribution:** Pull requests against private runtime code or requests for private prompts, weights, or internal datasets cannot be accepted here.
- **Feedback & Collaboration:** Architectural discussions, ideas, and inquiries are welcome via GitHub Issues on this showcase repository.

---

## Showcase Documentation Index

- [ARCHITECTURE.md](./ARCHITECTURE.md) — Conceptual system architecture, data flow, and security boundaries
- [FEATURES.md](./FEATURES.md) — Detailed feature catalog with implementation maturity indicators
- [PROJECT_STATUS.md](./PROJECT_STATUS.md) — Current engineering status, verified milestones, and open gaps
- [ROADMAP.md](./ROADMAP.md) — Upcoming reliability, validation, and release milestones
