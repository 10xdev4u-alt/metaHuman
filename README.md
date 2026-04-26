# Xobin MetaHuman AI Interviewer

This project focuses on the development and deployment of a real-time, photorealistic digital human avatar for autonomous technical and behavioral interviews on the Xobin platform.

## Documentation Structure

The documentation is organized into 30 specific documents covering architecture, MetaHuman development, speech processing, and infrastructure.

### Foundational Documents
- [DOC 01: Project Overview & Scope Definition](docs/01-project-overview-scope-definition.md)
- [DOC 02: MetaHuman Technology Deep Dive](docs/02-metahuman-technology-deep-dive.md)
- [DOC 03: System Architecture — Variant A (External STT/TTS)](docs/03-system-architecture-variant-a.md)
- [DOC 04: System Architecture — Variant B (Self-Hosted STT/TTS)](docs/04-system-architecture-variant-b.md)
- [DOC 05: NVIDIA ACE Integration Blueprint](docs/05-nvidia-ace-integration-blueprint.md)
- [DOC 06: Convai Integration Alternative](docs/06-convai-integration-alternative.md)
- [DOC 07: Interview Flow Design & State Machine](docs/07-interview-flow-design-state-machine.md)
- [DOC 08: Voice & Persona Design](docs/08-voice-persona-design.md)
- [DOC 09: Question Bank Design & Management](docs/09-question-bank-design-management.md)
- [DOC 10: Scoring Rubric & Evaluation Framework](docs/10-scoring-rubric-evaluation-framework.md)

### MetaHuman Development Pipeline
- [DOC 11: MetaHuman Avatar Design & UE5 Environment](docs/11-metahuman-avatar-design-ue5-environment.md)

### Cloud Infrastructure & Deployment
- [DOC 12: GCP Infrastructure & Deployment](docs/12-gcp-infrastructure-deployment.md)
- [DOC 13: GPU VM Lifecycle & Spot Management](docs/13-gpu-vm-lifecycle-spot-management.md)

## High-Level Architecture
The system uses **Unreal Engine 5** for photorealistic rendering, **NVIDIA Audio2Face** for lip-sync, and a custom **STT -> LLM -> TTS** pipeline for real-time conversation.

## Tech Stack
- **Engine:** Unreal Engine 5.3+ (Pixel Streaming via WebRTC)
- **Animation:** NVIDIA Audio2Face, MetaHuman Creator
- **Speech:** Faster-Whisper (STT), Kokoro-82M (TTS)
- **AI:** Gemini 1.5 Flash
- **Cloud:** Google Cloud Platform (A100/L4 GPUs), GKE
