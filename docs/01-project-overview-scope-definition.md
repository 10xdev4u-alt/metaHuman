# DOCUMENT 01: Project Overview & Scope Definition

## Xobin MetaHuman AI Interviewer — Real-Time Avatar System

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-01 |
| **Title** | Project Overview & Scope Definition |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

1. [Purpose & Vision](#1-purpose--vision)
2. [Project Scope](#2-project-scope)
3. [Problem Statement](#3-problem-statement)
4. [Solution Overview](#4-solution-overview)
5. [System Context Diagram](#5-system-context-diagram)
6. [Architecture Variants](#6-architecture-variants)
7. [Technology Stack Summary](#7-technology-stack-summary)
8. [Scale Requirements](#8-scale-requirements)
9. [Performance Requirements](#9-performance-requirements)
10. [Infrastructure Overview](#10-infrastructure-overview)
11. [Financial Summary](#11-financial-summary)
12. [Component Inventory](#12-component-inventory)
13. [Data Flow Overview](#13-data-flow-overview)
14. [Integration Points with Xobin Platform](#14-integration-points-with-xobin-platform)
15. [Security & Privacy Requirements](#15-security--privacy-requirements)
16. [Stakeholder Map](#16-stakeholder-map)
17. [Risk Register](#17-risk-register)
18. [Success Criteria](#18-success-criteria)
19. [Assumptions](#19-assumptions)
20. [Constraints](#20-constraints)
21. [Dependencies](#21-dependencies)
22. [Document Map](#22-document-map-cross-reference-to-docs-02-30)
23. [Glossary](#23-glossary)
24. [Revision History](#24-revision-history)

---

## 1. PURPOSE & VISION

### 1.1 Purpose
This document defines the complete scope, architecture, scale, and constraints for **Xobin's MetaHuman AI Interviewer** — a real-time, photorealistic digital human avatar that conducts autonomous technical and behavioral interviews on the Xobin assessment platform.

This is the **foundational document** (Document 01 of 30) from which all subsequent technical documents derive their scope, requirements, and constraints.

### 1.2 Vision
Replace or augment Xobin's current interview process with an AI-driven avatar that:
- **Looks** like a real human interviewer (photorealistic MetaHuman rendered in Unreal Engine 5).
- **Speaks** with a natural, warm, professional voice (TTS-driven speech).
- **Listens** to candidate responses in real-time (STT-driven transcription).
- **Thinks** — asks contextual follow-up questions, adapts difficulty, evaluates responses (LLM-driven reasoning).
- **Feels** alive — displays natural facial expressions, lip sync, blinking, micro-movements (Audio2Face + UE5 animation system).
- **Scales** to 100+ simultaneous interviews across the platform.
- **Costs** under $1.00 per interview at scale.

### 1.3 Business Context
Xobin currently provides skills assessment and interview infrastructure. The MetaHuman AI Interviewer extends this by offering:

| Current State | Future State (This Project) |
|---|---|
| Text-based or human-conducted interviews | AI avatar conducts live, spoken interviews |
| Limited by human interviewer availability | 24/7/365 availability |
| 1 interview per interviewer at a time | 100+ simultaneous interviews |
| Cost per interview: $25-100 (human) | Cost per interview: $0.15-0.22 (AI) |
| Inconsistent evaluation criteria | Standardized, rubric-based scoring |
| Scheduling required | On-demand, instant start |

---

## 2. PROJECT SCOPE

### 2.1 In Scope
```mermaid
graph TD
    A[IN SCOPE] --> B[MetaHuman Avatar Creation & Customization]
    A --> C[Real-Time Rendering & Streaming]
    A --> D[Animation & Expression System]
    A --> E[Speech Processing Pipeline]
    A --> F[AI Interview Engine]
    A --> G[Infrastructure & Deployment]
    A --> H[Integration with Xobin Platform]

    B --> B1[Photorealistic face/body/hair via MetaHuman Creator]
    B --> B2[Custom modifications in Blender]
    B --> B3[Professional interview attire]

    C --> C1[Unreal Engine 5 scene setup]
    C --> C2[Pixel Streaming to browser - WebRTC]
    C --> C3[LOD management for performance]

    D --> D1[Lip sync - Audio2Face]
    D --> D2[Facial expression blending]
    D --> D3[Idle animation - blinking, breathing]

    E --> E1[Speech-to-Text - STT]
    E --> E2[Text-to-Speech - TTS]
    E --> E3[Voice persona design]

    F --> F1[LLM integration - Gemini Flash]
    F --> F2[Interview flow state machine]
    F --> F3[Question generation & RAG]

    G --> G1[GCP GPU VM management - Spot]
    G --> G2[GKE microservices cluster]
    G --> G3[Monitoring & CI/CD]

    H --> H1[Candidate portal integration]
    H --> H2[Score/report generation]
```

### 2.2 Out of Scope
- Mobile native app (iOS/Android) — Phase 2.
- VR/AR headset support — Phase 2.
- Multi-language support — Phase 2 (English only in Phase 1).
- Candidate-side avatar (candidate as avatar).
- Video recording storage beyond 90 days (handled by compliance).
- Custom LLM training / fine-tuning (using commercial LLM APIs).
- Physical hardware procurement (cloud-only via GCP).
- Legal/compliance review of AI interviewing (separate workstream).

---

## 3. PROBLEM STATEMENT

### 3.1 Current Pain Points
| Pain Point | Impact | Severity |
|---|---|---|
| **Interviewer availability** | Candidates wait days for interview slots | High |
| **Cost per interview** | $25-100 per interview (human interviewer time) | High |
| **Inconsistency** | Different interviewers ask different questions, score differently | Medium |
| **Scalability** | Cannot handle demand spikes (campus hiring, bulk assessments) | High |
| **Candidate experience** | Text-based assessments feel impersonal | Medium |
| **Time zone constraints** | Interviewers work specific hours, candidates globally distributed | Medium |

### 3.2 Why MetaHuman?
- **Verizon** deployed a real-time interactive MetaHuman with emotion-recognition capabilities, demonstrating production-scale viability.
- **TUMSphere** integrated LLMs with Unreal Engine via Convai, achieving high usability scores and reduced social anxiety in users.
- **NVIDIA ACE** provides a production-ready microservices framework for digital human agents.

---

## 4. SOLUTION OVERVIEW

### 4.1 High-Level Solution
A **photorealistic MetaHuman avatar** rendered in **Unreal Engine 5**, streamed via **Pixel Streaming (WebRTC)**, powered by an **STT → LLM → TTS pipeline**, with **NVIDIA Audio2Face** driving real-time lip sync.

### 4.2 Dimension Comparison
| Dimension | Chatbot | MetaHuman AI Interviewer |
|---|---|---|
| **Visual presence** | None (text) or static image | Photorealistic human, real-time rendered |
| **Vocal interaction** | Text input/output | Spoken conversation (STT + TTS) |
| **Engagement** | Low (easily ignored) | High (feels like talking to a person) |
| **Trust building** | Minimal | Strong (eye contact, warmth, professionalism) |

---

## 5. SYSTEM CONTEXT DIAGRAM

### 5.1 External System Interactions
```mermaid
graph LR
    Candidate(Candidate Browser) <-->|WebRTC| MH_System[MetaHuman AI Interviewer]
    Xobin_Platform[Xobin Platform] <-->|REST/WS| MH_System
    MH_System <-->|APIs| Gemini[Gemini Flash LLM]
    MH_System <-->|Storage/Data| GCP_Services[GCP Firestore/SQL/Storage]
```

### 5.2 Internal Component Interaction
```mermaid
graph TD
    subgraph "GPU VM POOL"
        UE5[UE5 MetaHuman Renderer]
        A2F[Audio2Face Lip Sync]
        Speech[Speech Processing STT/TTS]
    end
    
    subgraph "GKE Cluster"
        Orch[Interview Orchestrator]
        Sess[Session Manager]
        Anal[Analytics Engine]
    end

    Speech --> Orch
    Orch --> Gemini[Gemini Flash]
    Orch --> Sess
    Sess --> Firestore[(Firestore)]
    Orch --> A2F
    A2F --> UE5
    UE5 -->|Pixel Streaming| Candidate
```

---

## 6. ARCHITECTURE VARIANTS

### 6.1 Variant A — External STT/TTS
Use third-party APIs (Deepgram, ElevenLabs, Azure).
- **Pros:** Maximum quality, faster time-to-market.
- **Cons:** Higher per-interview cost, external latency.

### 6.2 Variant B — Self-Hosted STT/TTS
Run **Faster-Whisper (STT)** and **Kokoro-82M (TTS)** on GCP GPU VMs.
- **Pros:** Cost optimization, data privacy, lower latency.
- **Cons:** Higher setup complexity, GPU management overhead.

---

## 7. TECHNOLOGY STACK SUMMARY

| Layer | Component | Technology |
|---|---|---|
| **Avatar** | Design & Rigging | MetaHuman Creator, Blender, UE5 |
| **Rendering** | Engine & Streaming | Unreal Engine 5.3+, Pixel Streaming (WebRTC) |
| **Animation** | Lip Sync & Expressions | NVIDIA Audio2Face-3D, UE5 Control Rig |
| **Speech** | STT & TTS | Faster-Whisper (INT8), Kokoro-82M |
| **AI Engine** | LLM & Logic | Gemini 1.5 Flash, FastAPI Orchestrator |
| **Infra** | Cloud & Compute | GCP Spot VMs (A100/L4), GKE, Firestore |

---

## 8. SCALE REQUIREMENTS

- **Simultaneous interviews:** 100 target.
- **Interviews per month:** 35,200 (at full capacity).
- **GPU Density:** 4 MetaHuman streams per A100 80GB; 25 STT users per L4.

---

## 9. PERFORMANCE REQUIREMENTS

### 9.1 Latency Budget (Target)
- **STT:** < 300ms
- **LLM:** < 500ms
- **TTS:** < 200ms
- **Audio2Face:** < 200ms
- **Pixel Streaming:** < 100ms
- **Total E2E:** < 1.5s (Target) / < 3.5s (Worst Case)

---

## 10. INFRASTRUCTURE OVERVIEW (GCP)

- **GPU Pool 1 (Speech):** 4× g2-standard-12 Spot (L4 GPUs).
- **GPU Pool 2 (Rendering):** 25× a2-ultragpu-1g Spot (A100 80GB).
- **GKE Cluster:** 5× e2-standard-4 for microservices.
- **Global Load Balancer:** Multi-region support for low-latency streaming.

---

## 11. FINANCIAL SUMMARY

- **Total Monthly Infrastructure (100 Concurrent):** ~$9,399.
- **Cost Per Interview (Full Capacity):** **$0.27**.
- **Pilot Cost (5,000 interviews):** ~$1.00/interview.

---

## 12. COMPONENT INVENTORY

### 12.1 Software Components

| Component | Type | Language/Framework | Deployment | Reference Doc |
|---|---|---|---|---|
| MetaHuman Avatar | 3D Asset | UE5 Blueprint + C++ | GPU VM (Pool 2) | Doc 09-12 |
| Interview Room Scene | 3D Environment | UE5 | GPU VM (Pool 2) | Doc 13 |
| Animation Controller | Logic | UE5 Blueprint + C++ | GPU VM (Pool 2) | Doc 14 |
| Pixel Streamer | Streaming | UE5 built-in | GPU VM (Pool 2) | Doc 27 |
| Audio2Face Service | ML Inference | Python + NVIDIA SDK | GPU VM (Pool 2) | Doc 23 |
| Faster-Whisper Server | ML Inference | Python + CTranslate2 | GPU VM (Pool 1) | Doc 21 |
| Kokoro-82M Server | ML Inference | Python | GPU VM (Pool 1) | Doc 22 |
| Interview Orchestrator | API | Python (FastAPI) | GKE | Doc 20, 25 |
| Session Manager | State Mgmt | Python (FastAPI) | GKE | Doc 20 |
| Analytics Engine | Processing | Python | GKE | Doc 20 |
| WebSocket Gateway | Networking | Python (FastAPI) | GKE | Doc 20 |
| Candidate Portal | Frontend | HTML5 + JavaScript | Cloud CDN | Doc 30 |
| Preemption Handler | System | Python | GPU VMs (all) | Doc 27 |
| Monitoring Agent | Observability | Prometheus + Grafana | GKE | Doc 30 |

### 12.2 Infrastructure Components (Terraform-Managed)

| Component | GCP Resource | Reference Doc |
|---|---|---|
| GPU VMs (Speech) | `google_compute_instance` + MIG | Doc 27 |
| GPU VMs (Rendering) | `google_compute_instance` + MIG | Doc 27 |
| GKE Cluster | `google_container_cluster` | Doc 28 |
| Firewall Rules | `google_compute_firewall` | Doc 27 |
| Load Balancer | `google_compute_global_forwarding_rule` | Doc 28 |
| Firestore | `google_firestore_database` | Doc 26 |
| Cloud SQL | `google_sql_database_instance` | Doc 26 |
| Memorystore | `google_redis_instance` | Doc 26 |
| Cloud Storage | `google_storage_bucket` | Doc 26 |
| Secret Manager | `google_secret_manager_secret` | Doc 26 |
| Budget Alert | `google_billing_budget` | Doc 29 |
| IAM Roles | `google_project_iam_binding` | Doc 26 |

---

## 13. DATA FLOW OVERVIEW

1. **Capture:** Browser captures candidate audio via WebRTC.
2. **Transcribe:** STT converts audio to text.
3. **Reason:** LLM evaluates response and generates next question + emotional cue.
4. **Synthesize:** TTS converts text to speech audio.
5. **Animate:** Audio2Face generates facial blendshapes from audio.
6. **Render:** UE5 renders MetaHuman with lip sync and expressions.
7. **Stream:** Pixel Streaming sends video back to the candidate.

---

## 14. INTEGRATION POINTS WITH XOBIN PLATFORM

- **REST API:** For starting/stopping sessions and fetching status.
- **Webhooks:** For delivering final reports and recordings.
- **JWT:** For secure candidate authentication.

---

## 15. SECURITY & PRIVACY REQUIREMENTS

- **In-Transit:** TLS 1.3 + WebRTC SRTP.
- **At-Rest:** AES-256 for all databases and storage.
- **Privacy:** Variant B ensures audio never leaves Xobin-controlled infrastructure.

---

## 16. STAKEHOLDER MAP

### 16.1 RACI Matrix

| Activity | Product | Engineering | 3D Art | AI/ML | Infra | QA |
|---|---|---|---|---|---|---|
| MetaHuman creation | I | C | **R/A** | I | I | I |
| UE5 scene setup | C | **R/A** | C | I | I | I |
| STT/TTS integration | I | **R** | I | **A** | C | C |
| LLM prompt design | **R** | C | I | **A** | I | I |
| GCP infrastructure | I | C | I | I | **R/A** | I |
| Performance testing | I | C | I | C | C | **R/A** |
| Security review | I | C | I | I | C | **R/A** |
| Budget approval | **A** | R | I | I | R | I |
| Interview flow design | **R/A** | C | I | C | I | C |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

---

## 17. RISK REGISTER

| ID | Risk | Mitigation |
|---|---|---|
| **T1** | Spot VM preemption | Firestore persistence + MIG auto-replacement |
| **T2** | Uncanny valley effect | Focus on eye movement and micro-expressions |
| **T3** | High E2E Latency | Pre-generate phrases, stream TTS, optimize A2F |

---

## 18. SUCCESS CRITERIA

- **Phase 1:** E2E Latency < 3.5s, STT accuracy > 92%, Cost < $1.00.
- **Phase 3:** E2E Latency < 2.0s, Cost < $0.27, System Uptime > 99.5%.

---

## 19. ASSUMPTIONS
- A1: GCP approves A100 GPU quotas.
- A2: Spot pricing remains stable.
- A3: Gemini Flash API availability.

---

## 20. CONSTRAINTS
- C1: Must run on GCP.
- C2: Must be browser-based (no installs).
- C6: Budget ceiling of $15k/month at full scale.

---

## 21. DEPENDENCIES
- GCP GPU quota approval.
- Xobin platform API specs.
- Scoring rubric definition.

---

## 22. DOCUMENT MAP (CROSS-REFERENCE TO DOCS 02-30)

| Doc | Title |
|---|---|
| **01** | **Project Overview & Scope Definition** |
| 02-08 | Foundation & System Architecture |
| 09-15 | MetaHuman Development Pipeline |
| 16-20 | Variant A (External) Integration |
| 21-25 | Variant B (Self-Hosted) Integration |
| 26-30 | GCP Hosting & Infrastructure |

---

## 23. GLOSSARY

| Term | Definition |
|---|---|
| **MetaHuman** | Epic Games' framework for creating photorealistic digital humans in Unreal Engine |
| **Pixel Streaming** | UE5 technology that renders frames on a server GPU and streams video to a browser via WebRTC |
| **Audio2Face** | NVIDIA's AI model that generates facial animation blendshapes from audio input |
| **Faster-Whisper** | CTranslate2-based reimplementation of OpenAI Whisper, optimized for speed with INT8 quantization |
| **Kokoro-82M** | Open-source text-to-speech model with 82 million parameters, optimized for low-latency synthesis |
| **Lumen** | UE5's fully dynamic global illumination and reflection system |
| **Nanite** | UE5's virtualized geometry system for rendering massive polygon counts efficiently |
| **Groom** | UE5's strand-based hair rendering and simulation system |
| **Control Rig** | UE5's procedural animation framework used for MetaHuman facial and body control |
| **Spot VM** | GCP virtual machines offered at steep discounts (60-70%) with the risk of preemption |
| **MIG** | Managed Instance Group — GCP's auto-scaling, auto-healing VM group |
| **GKE** | Google Kubernetes Engine — managed Kubernetes cluster service |
| **CUD** | Committed Use Discount — GCP pricing discount for 1-year or 3-year commitments |
| **WebRTC** | Web Real-Time Communication — browser protocol for peer-to-peer audio/video/data streaming |
| **LLM** | Large Language Model — AI model (e.g., Gemini, GPT-4) that generates text responses |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **INT8** | 8-bit integer quantization — reduces model size and VRAM usage by ~60% with minimal accuracy loss |
| **Blendshape** | A 3D mesh deformation target used to create facial expressions |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with retrieved context from a knowledge base |
| **VRAM** | Video RAM — memory on a GPU, critical for ML model inference and 3D rendering |
| **WER** | Word Error Rate — metric for STT accuracy (lower is better) |
| **MOS** | Mean Opinion Score — subjective metric for TTS quality (1-5 scale) |

---

## 24. REVISION HISTORY

| Version | Date | Changes |
|---|---|---|
| 1.0 | April 22, 2026 | Initial Foundation Document |

---

## APPROVAL
*Pending final review by Engineering and Product leads.*
