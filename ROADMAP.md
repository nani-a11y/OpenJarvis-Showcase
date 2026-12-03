# Roadmap — Tom / OpenJarvis

This roadmap outlines the planned engineering phases required to move Tom / OpenJarvis from active development and experimental voice prototyping toward a reliable local-first assistant.

---

## Roadmap Overview

| Milestone | Focus Area | Goal | Status |
| :--- | :--- | :--- | :---: |
| **Milestone 1** | Wake-Word Reliability | Achieve high unseen-speaker recall with near-zero ambient false activations | 🟡 In Progress |
| **Milestone 2** | Concurrency Testing | Verify safe behavior under overlapping voice, API, and tool workloads | 🔵 Planned |
| **Milestone 3** | Memory Recovery | Validate graceful degradation and recovery under 8 GB RAM pressure | 🔵 Planned |
| **Milestone 4** | Audio Device Recovery | Harden PipeWire / PortAudio hot-plug, suspend/resume, and stream fault recovery | 🔵 Planned |
| **Milestone 5** | Continuous Operation Validation | Multi-hour soak testing for stability, leak prevention, and thermal behavior | 🔵 Planned |
| **Milestone 6** | Installation & Release Preparation | Define licensing policy, packaging, and clean onboarding experience | 🔵 Planned |

---

## Detailed Milestones

### 1. Wake-Word Reliability
- Expand multi-speaker training and evaluation datasets (including diverse accents, speaking rates, and room acoustics).
- Evaluate lightweight pretrained speech embeddings or contrastive exemplar matching to overcome small-sample generalization limits.
- Conduct controlled physical microphone trials targeting high recall and minimal daily false activations.

### 2. Concurrency Testing
- Stress-test simultaneous interactions across the FastAPI server, SSE streams, background tasks, and voice pipeline.
- Ensure lock ordering, task cancellation, and resource budgets prevent deadlocks or starvation on 4-core CPU systems.

### 3. Memory Recovery
- Validate automatic cache/model unloading or backpressure when system RAM approaches configured thresholds.
- Verify that memory-pressure hysteresis recovers cleanly back to normal operation after transient spikes.

### 4. Audio Device Recovery
- Test microphone/speaker disconnect and reconnect events during idle, listening, and TTS playback states.
- Ensure PipeWire/PortAudio stream re-initialization succeeds cleanly without requiring an assistant restart.

### 5. Continuous Operation Validation
- Execute extended, unattended soak runs simulating realistic daily voice and tool-use patterns.
- Monitor RSS memory growth, file descriptor counts, process reaping, and CPU temperature stability.

### 6. Installation & Release Preparation
- Confirm final licensing policy for public vs. private components.
- Prepare clean, reproducible installation workflows and hardware requirement guidelines once all reliability gates are satisfied.
