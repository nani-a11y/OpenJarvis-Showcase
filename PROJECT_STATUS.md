# Project Status — Tom / OpenJarvis

**Development Stage:** Active Development (Pre-Release Engineering & Validation)  
**Target Reference Hardware:** Intel Core i5-8265U, 8 GB RAM, Intel UHD 620, Linux (PipeWire), CPU-only local inference

---

## Summary

Tom / OpenJarvis has completed foundational architecture, security hardening, hardware baselining, and initial voice pipeline remediation. The system is **not yet a finished consumer release**: while core local inference, speech I/O, memory, and security boundaries are operational, hands-free wake-word accuracy and long-duration reliability under stress are still under active work.

---

## 1. Completed Engineering Milestones

- **Security Hardening Audit & Remediation:**
  - Eliminated automatic confirmation bypasses in managed-agent SSE streaming routes so sensitive tools fail closed without explicit approval.
  - Replaced shell-interpolated execution with tokenized `shell=False` argument vectors, environment sanitization, and process-group termination/reaping on timeout.
  - Hardened AppleScript/channel input handling and enforced safe boundaries around native execution paths.
- **Hardware & Runtime Baseline:**
  - Established reproducible CPU-only baselines on 8 GB RAM hardware across Ollama (`qwen2.5:3b`, `llama3.2:3b`), Faster-Whisper (`base` CPU `int8`), and Kokoro TTS.
- **Voice Pipeline Reliability Remediation:**
  - Fixed PortAudio stream teardown race conditions during playback-to-listening transitions.
  - Added a circular pre-roll audio buffer (~320 ms) and calibrated speech RMS gating to avoid clipped speech onset.
  - Implemented memory-pressure monitoring with hysteresis to stabilize state transitions on 8 GB RAM.
- **SQLite Memory & Dependency Verification:**
  - Verified pure-Python SQLite FTS5 fallback behavior and server unavailability contracts.

---

## 2. Experimental Features

- **Neural "Hey Tom" Wake-Word Detector:**
  - Built a compact streaming PyTorch CNN classifier (168,913 parameters) with 40-band log-mel feature extraction and silence RMS gating (`0.00%` idle CPU load, ~`2.1 ms` per-frame inference on CPU).
  - **Empirical Status:** In controlled synthetic streaming evaluations on unseen voices, negative specificity reached **100.0%** (eliminating the heuristic detector's false-activation problem), while positive unseen-speaker recall reached **41.7%** at a `0.05` threshold.
  - **Assessment:** **Not production-ready.** Requires broader multi-speaker training data and physical room validation before replacing push-to-talk as the primary trigger.

---

## 3. Remaining Reliability & Validation Work

- **Wake-Word Generalization:** Improve unseen-speaker recall from experimental levels to reliable hands-free operation without sacrificing false-activation rejection.
- **Concurrency & Load Testing:** Validate multi-request stability and resource contention between Ollama, Faster-Whisper, and Kokoro TTS on 8 GB RAM.
- **Memory & Audio Device Recovery:** Verify graceful recovery from memory pressure spikes and audio device disconnects/reconnections over extended sessions.
- **Continuous Operation Soak Testing:** Run multi-hour unattended stability tests to detect subtle leaks or deadlocks.
- **Release & Packaging Preparation:** Finalize licensing, user-facing documentation, and packaging strategy once reliability gates pass.
