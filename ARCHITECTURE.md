# Architecture Overview — Tom / OpenJarvis

> **Showcase Notice:** This document describes the conceptual architecture and component boundaries of Tom / OpenJarvis. Internal implementation files, prompts, and private configurations are omitted.

---

## High-Level Interaction Flow

Tom processes spoken requests through a local, modular pipeline designed for deterministic state transitions and explicit safety boundaries:

```mermaid
flowchart LR
    U(["User"]) -->|"Voice Input"| VI["Voice Input &<br/>Wake-Word Gate"]
    VI -->|"Pre-Rolled Audio"| STT["Speech Recognition<br/>(Faster-Whisper)"]
    STT -->|"Text Query"| AO["Agent Orchestration<br/>& Context Memory"]
    AO -->|"Inference"| LLM["Local LLM<br/>(Ollama)"]
    AO -->|"Authorized Action"| TOOLS["Hardened Tool<br/>Executor"]
    LLM -->|"Draft Response"| RG["Response Generation"]
    TOOLS -->|"Tool Result"| RG
    RG -->|"Response Text"| TTS["Text-to-Speech<br/>(Kokoro TTS)"]
    TTS -->|"Spoken Audio"| U
```

---

## Subsystem Responsibilities

### 1. Audio & Speech Pipeline
- **Audio Capture & Recovery:** Interfaces with the Linux PipeWire/PortAudio stack. Uses a circular pre-roll buffer to capture speech onset cleanly and guards stream teardown to prevent race conditions during playback-to-listening transitions.
- **Wake-Word Layer (Experimental):** Evaluates incoming audio frames locally using an energy-gated streaming classifier (PyTorch) with an acoustic heuristic fallback, keeping idle CPU usage minimal when the room is silent.
- **Speech-to-Text (STT):** Converts captured utterances into text locally via Faster-Whisper (`int8` quantized CPU execution).
- **Text-to-Speech (TTS) & Barge-In:** Synthesizes spoken responses locally using Kokoro TTS while monitoring for user interruption so playback can yield back to listening.

### 2. Agent Orchestration & Intelligence
- **Orchestrator:** Routes user intents to general reasoning or specialized agent roles, managing conversation state and tool-calling loops.
- **Local LLM Backend:** Connects to a local Ollama daemon running compact models such as `qwen2.5:3b` and `llama3.2:3b` on CPU.
- **Memory & Resource Monitor:** Persists conversational and operational context in SQLite (with FTS5 full-text search and pure-Python fallback support) alongside a memory-pressure monitor that uses configurable thresholds and hysteresis to prevent oscillation on 8 GB RAM systems.

### 3. Security & Execution Boundary
- **Non-Shell Command Execution:** System tools execute via tokenized argument vectors (`shell=False`) rather than raw shell interpolation, blocking subshell chaining and injection vectors.
- **Process-Group Isolation:** Child processes run in isolated sessions so timeouts terminate and reap both direct children and background grandchildren.
- **Fail-Closed Confirmation Gates:** Sensitive tools require explicit human confirmation. Streaming API routes and managed-agent pipelines cannot auto-approve destructive actions.
- **Server & Capability Controls:** A FastAPI layer exposes SSE streaming endpoints guarded by authentication middleware (when configured) and capability policies.

### 4. Native Acceleration (Rust + PyO3)
- Performance-critical and structured primitives are organized in a modular Rust workspace exposed to Python through PyO3 bindings, while keeping untrusted command execution strictly behind the hardened Python execution boundary.

---

## Architectural Design Principles

```mermaid
flowchart TB
    subgraph LocalHost["Local Host Boundary (Zero-Cloud Default)"]
        direction TB
        Audio["PipeWire Audio I/O"]
        Speech["Faster-Whisper + Kokoro TTS"]
        Core["Python + Rust/PyO3 Core"]
        Model["Ollama Local Models"]
        Sec["Security & Confirmation Gate"]
        Store["SQLite FTS5 Memory"]
    end

    Audio <--> Speech
    Speech <--> Core
    Core <--> Model
    Core <--> Store
    Core --> Sec
```

1. **Local-First Execution:** Audio, memory, and primary reasoning stay on-device by default.
2. **Fail-Closed Safety:** Missing confirmation callbacks or ungranted capabilities block sensitive execution rather than falling back to permissive defaults.
3. **Resource Awareness:** Designed around an 8 GB RAM ceiling with silence-gated inference and memory-pressure hysteresis.
4. **Clear Separation of Concerns:** Audio transport, speech models, agent orchestration, and tool sandboxing are decoupled so individual modules can be upgraded or replaced independently.
