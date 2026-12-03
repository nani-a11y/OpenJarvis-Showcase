# Feature Catalog — Tom / OpenJarvis

> **Legend:**  
> 🟢 **Implemented** — Built and verified in internal testing  
> 🟡 **Experimental** — Functional prototype under active empirical evaluation (not production-ready)  
> 🔵 **Planned** — Scheduled on the engineering roadmap

---

## Detailed Capability Breakdown

| # | Feature Area | Description | Status | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 1 | **Voice Interaction & Wake-Word** | Hands-free "Hey Tom" wake-word pipeline with silence RMS gating, sliding-window neural classification (PyTorch), and acoustic fallback. | 🟡 **Experimental** | Neural classifier achieved 100% hard-negative rejection in synthetic streaming trials, but unseen-speaker recall (41.7% at 0.05 threshold) is **not** yet production-ready. Push-to-talk remains available. |
| 2 | **Speech-to-Text (Faster-Whisper)** | Offline speech transcription using Faster-Whisper (`base`, CPU `int8`). | 🟢 **Implemented** | Verified on CPU-only Linux hardware. |
| 3 | **Text-to-Speech (Kokoro TTS)** | Local neural voice synthesis (`bm_george` voice profile) for natural spoken responses. | 🟢 **Implemented** | Integrated with audio playback and interruption handling. |
| 4 | **Local LLM Integration (Ollama)** | Local language model inference via Ollama supporting compact models (`qwen2.5:3b`, `llama3.2:3b`). | 🟢 **Implemented** | Operates fully offline; latency scales with hardware capabilities. |
| 5 | **Multi-Agent Orchestration** | Orchestration layer coordinating specialized agent templates, managed agents, and task delegation. | 🟢 **Implemented** | Supports structured tool calling and streaming responses. |
| 6 | **Memory & Resource Monitoring** | Persistent SQLite FTS5 memory store (with pure-Python fallback) paired with RAM pressure monitoring and hysteresis. | 🟢 **Implemented** | Hysteresis prevents rapid state flapping under 8 GB RAM load. |
| 7 | **Tool Execution & Automation** | Local tool execution and desktop/workflow automation primitives. | 🟢 **Implemented** | Constrained by security policies and confirmation requirements. |
| 8 | **API & Server Integration** | FastAPI backend with Uvicorn, Pydantic schemas, and Server-Sent Events (SSE) for real-time agent streaming. | 🟢 **Implemented** | Supports authenticated access and managed-agent routes. |
| 9 | **Security & Confirmation Controls** | `shell=False` tokenized command execution, process-group timeout cleanup, environment sanitization, and fail-closed confirmation gates. | 🟢 **Implemented** | Audited to prevent confirmation bypasses and shell injection. |
| 10 | **Audio Interruption & Recovery** | Barge-in detection during TTS playback, circular pre-roll capture buffering, and PortAudio stream teardown/recovery. | 🟡 **Implemented (Validation Ongoing)** | Core teardown race fixes are verified; extended stress validation is ongoing. |
| 11 | **Local-First Privacy Design** | End-to-end local voice, memory, and inference pipeline without mandatory cloud dependencies. | 🟢 **Implemented** | Keeps user audio and personal context on the local machine. |
| 12 | **Modular Extensibility** | Pluggable engine adapters, optional memory backends (FAISS, BM25, ColBERT), and Rust/PyO3 native workspace crates. | 🟢 **Implemented** | Enables swapping components without rewriting the core loop. |
| 13 | **Wake-Word Reliability & Multi-Speaker Training** | Expanded speaker diversity, acoustic augmentation, and physical room validation to reach production recall targets. | 🔵 **Planned** | Next major milestone for hands-free voice UX. |
| 14 | **Long-Duration Stress & Concurrency Validation** | Extended soak testing for memory recovery, audio device hot-swap/recovery, and concurrent requests. | 🔵 **Planned** | Required before release preparation. |
