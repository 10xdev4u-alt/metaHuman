# DOCUMENT 03: System Architecture — Variant A (External STT/TTS)

## Complete Architecture Specification for External Speech Services Integration

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-03 |
| **Title** | System Architecture — Variant A (External STT/TTS) |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 (Project Overview), DOC-02 (MetaHuman Deep Dive) |
| **Child Documents** | DOC-16 (External STT), DOC-17 (External TTS), DOC-18 (External LLM), DOC-19 (Variant A Cost), DOC-20 (Variant A Code) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

1. [Variant A Definition & Scope](#1-variant-a-definition--scope)
2. [Architecture Overview](#2-architecture-overview)
3. [Complete System Diagram](#3-complete-system-diagram)
4. [Component Inventory](#4-component-inventory)
5. [Layer 1 — Candidate Browser](#5-layer-1--candidate-browser)
6. [Layer 2 — WebRTC & Signaling](#6-layer-2--webrtc--signaling)
7. [Layer 3 — WebSocket Gateway](#7-layer-3--websocket-gateway)
8. [Layer 4 — External STT Integration](#8-layer-4--external-stt-integration)
9. [Layer 5 — AI Engine (LLM + Interview Logic)](#9-layer-5--ai-engine-llm--interview-logic)
10. [Layer 6 — External TTS Integration](#10-layer-6--external-tts-integration)
11. [Layer 7 — Facial Animation (Audio2Face)](#11-layer-7--facial-animation-audio2face)
12. [Layer 8 — MetaHuman Rendering (UE5)](#12-layer-8--metahuman-rendering-ue5)
13. [Layer 9 — Pixel Streaming Delivery](#13-layer-9--pixel-streaming-delivery)
14. [Complete Data Flow — Single Interview Turn](#14-complete-data-flow--single-interview-turn)
15. [Complete Data Flow — Full Interview Lifecycle](#15-complete-data-flow--full-interview-lifecycle)
16. [Latency Budget — Detailed Analysis](#16-latency-budget--detailed-analysis)
17. [Error Handling & Fallback Chains](#17-error-handling--fallback-chains)
18. [Session Management & State Persistence](#18-session-management--state-persistence)
19. [Scaling Architecture](#19-scaling-architecture)
20. [Security Architecture](#20-security-architecture)
21. [Monitoring & Observability](#21-monitoring--observability)
22. [Configuration Management](#22-configuration-management)
23. [API Specifications](#23-api-specifications)
24. [Service Communication Patterns](#24-service-communication-patterns)
25. [Disaster Recovery & Failover](#25-disaster-recovery--failover)
26. [Testing Strategy](#26-testing-strategy)
27. [Deployment Architecture](#27-deployment-architecture)
28. [Cost Model Summary](#28-cost-model-summary)
29. [Variant A vs B Decision Framework](#29-variant-a-vs-b-decision-framework)
30. [Migration Path to Variant B](#30-migration-path-to-variant-b)

---

## 1. VARIANT A DEFINITION & SCOPE

### 1.1 What is Variant A?

Variant A is the architecture where **speech processing (STT and TTS) is handled by external cloud APIs** while MetaHuman rendering, animation, and orchestration run on GCP GPU VMs.

```text
VARIANT A CORE PRINCIPLE:
┌─────────────────────────────────────────────────────────┐
│  Xobin owns:  Rendering, Animation, Orchestration,      │
│               AI Logic, Infrastructure                  │
│                                                         │
│  External owns: Speech-to-Text, Text-to-Speech          │
│                                                         │
│  Xobin pays:  GPU VMs + API call fees                   │
└─────────────────────────────────────────────────────────┘
```

### 1.2 When Variant A is the Right Choice

| Scenario | Fit | Reason |
|---|---|---|
| Xobin already has STT/TTS contracts | **Perfect** | Leverage existing investment |
| Pilot / proof-of-concept phase | **Perfect** | Fastest to launch |
| < 5,000 interviews/month | **Good** | API costs manageable |
| Maximum audio quality needed | **Good** | Best-in-class TTS (ElevenLabs) |
| Limited ML engineering capacity | **Good** | No model deployment needed |

---

## 2. ARCHITECTURE OVERVIEW

### 2.1 High-Level Architecture

```text
┌───────────────────────────────────────────────────────────────┐
│                      CANDIDATE DEVICE                          │
│                  (Browser — Chrome/Edge/Safari)                │
│                                                                │
│   ┌──────────┐    ┌──────────────┐    ┌───────────────────┐  │
│   │ Microphone│    │ WebRTC       │    │ Video Player      │  │
│   │ Capture   │    │ Audio Send   │    │ (MetaHuman Stream)│  │
│   │ (16kHz)   │    │ (Opus codec) │    │ (H.265 decode)    │  │
│   └─────┬─────┘    └──────┬───────┘    └────────┬──────────┘  │
└─────────┼─────────────────┼──────────────────────┼─────────────┘
          │                 │                      ▲
          ▼                 ▼                      │
┌───────────────────────────────────────────────────────────────┐
│                    GCP — us-central1                             │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │  LOAD BALANCER (Global Premium, Cloud Armor, TLS 1.3)   │  │
│   └──────────────────────────┬──────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────▼──────────────────────────────┐  │
│   │  GKE CLUSTER (Microservices)                             │  │
│   │                                                          │  │
│   │  ┌──────────┐ ┌──────────────┐ ┌────────────────────┐  │  │
│   │  │ WebSocket│ │ Interview    │ │ Session Manager    │  │  │
│   │  │ Gateway  │─│ Orchestrator │─│ + Analytics        │  │  │
│   │  └──────────┘ └──────┬───────┘ └────────────────────┘  │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────▼──────────────────────────────┐  │
│   │  GPU VM MIG (A100 80GB Spot Instances)                   │  │
│   │                                                          │  │
│   │  ┌──────────┐ ┌───────────┐ ┌────────────────────────┐ │  │
│   │  │ UE5      │ │Audio2Face │ │ Pixel Streaming        │ │  │
│   │  │MetaHuman │─┤(Local)    │─┤ (NVENC H.265)          │ │  │
│   │  └──────────┘ └───────────┘ └────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │  DATA LAYER                                              │  │
│   │  Firestore + Redis + Cloud Storage + Cloud SQL           │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
          │
          │ API calls (HTTPS)
          ▼
┌───────────────────────────────────────────────────────────────┐
│  EXTERNAL APIs                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐ │
│  │ STT Service  │  │ LLM Service  │  │ TTS Service        │ │
│  │ (Deepgram /  │  │ (Gemini      │  │ (ElevenLabs /      │ │
│  │  Xobin STT)  │  │  Flash)      │  │  Azure / Xobin)    │ │
│  └──────────────┘  └──────────────┘  └────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
```

---

## 3. COMPLETE SYSTEM DIAGRAM

### 3.1 Detailed Component Diagram with Protocols

```text
CANDIDATE BROWSER
┌──────────────────────────────────────────────────────┐
│  getUserMedia() → AudioWorklet (16kHz, mono, PCM)    │
│  WebSocket client → binary audio chunks (200ms)      │
│  WebRTC player → H.265 video + Opus audio decode     │
└──────────────────────────┬───────────────────────────┘
                           │ WebSocket (audio up)
                           │ WebRTC (video/audio down)
                           ▼
┌──────────────────────────────────────────────────────┐
│  GCP GLOBAL LOAD BALANCER                            │
│  /ws/*     → GKE WebSocket Gateway (sticky sessions) │
│  /api/*    → GKE Orchestrator (REST)                 │
│  /stream/* → GPU VM MIG (Pixel Streaming direct)     │
│  /*        → Cloud CDN (static assets)               │
│  Cloud Armor: DDoS protection + rate limiting         │
└──────────────────────────┬───────────────────────────┘
```

---

## 4. COMPONENT INVENTORY

### 4.1 Complete Component List

| # | Component | Technology | Location | Instances |
|---|---|---|---|---|
| 1 | Candidate Portal | HTML5 + JS + WebRTC | Cloud CDN | Static |
| 2 | Global Load Balancer | GCP HTTP(S) LB | GCP | 1 |
| 3 | WebSocket Gateway | FastAPI + Uvicorn | GKE | 3-10 (auto-scale) |
| 4 | Interview Orchestrator | FastAPI | GKE | 3-10 (auto-scale) |
| 5 | Session Manager | FastAPI + Firestore | GKE | 3-5 |
| 6 | Analytics Engine | Python + Cloud SQL | GKE | 2-5 |
| 7 | STT Proxy | FastAPI + provider SDK | GKE | 2-5 |
| 8 | TTS Proxy | FastAPI + provider SDK | GKE | 2-5 |
| 9 | LLM Service | FastAPI + Gemini SDK | GKE | 3-10 |
| 10 | UE5 MetaHuman App | UE5 + MetaHuman Plugin | GPU VM (A100) | 25 (MIG) |
| 11 | Audio2Face Service | NVIDIA Audio2Face | GPU VM (A100) | 25 (co-located) |
| 12 | Pixel Streaming Server | UE5 Pixel Streaming | GPU VM (A100) | 25 (co-located) |
| 13 | Preemption Handler | Python watchdog | GPU VM (A100) | 25 |
| 14 | Firestore | GCP managed | GCP | 1 |
| 15 | Memorystore Redis | GCP managed | GCP | 1 (5 GB) |
| 16 | Cloud Storage | GCP managed | GCP | 1 bucket |
| 17 | Secret Manager | GCP managed | GCP | N secrets |

---

## 5. LAYER 1 — CANDIDATE BROWSER

### 5.1 Browser Requirements
- **Browser:** Chrome 90+, Edge 90+, Safari 15+.
- **Network:** 5 Mbps down / 1 Mbps up minimum.
- **Audio:** 16kHz mono capture via AudioWorklet.

---

## 6. LAYER 2 — WebRTC & SIGNALING

### 6.1 WebRTC Setup
Video (H.265) and Audio (Opus) flow between the GPU VM and the browser. Signaling is handled via the GKE WebSocket Gateway to assign instances from the MIG.

---

## 8. LAYER 4 — EXTERNAL STT INTEGRATION

### 8.1 STT Proxy
Input: 16kHz PCM. Provider Adapters: Deepgram (Primary), Google Cloud STT (Fallback). Circuit breaker auto-switches after 3 failures.

---

## 9. LAYER 5 — AI ENGINE (LLM + INTERVIEW LOGIC)

### 9.1 Interview State Machine
IDLE → WELCOME → QUESTIONING → LISTENING → EVALUATING → FOLLOW-UP → FAREWELL → COMPLETE.

### 9.2 Emotion Mapping
Direct mapping between interview states and MetaHuman emotion parameters (Smile, Attentiveness, Curiosity, etc.).

---

## 10. LAYER 6 — EXTERNAL TTS INTEGRATION

### 10.1 TTS Proxy
Adapters: ElevenLabs (Premium), Azure (Standard). Caching: Redis stores common phrases and pre-generated questions.

---

## 14. COMPLETE DATA FLOW — SINGLE INTERVIEW TURN

```text
SINGLE QUESTION-AND-ANSWER CYCLE
═════════════════════════════════

T+0ms      Candidate speaks → browser captures audio (16kHz, mono)
T+200ms    Audio chunk sent via WebSocket to GKE Gateway
T+250ms    Gateway forwards to STT Proxy → Deepgram API
T+500ms    Deepgram returns interim transcript → sent to UI
T+15000ms  Candidate finishes → Deepgram returns final transcript
T+15100ms  Transcript sent to Interview Orchestrator → Gemini Flash
T+15900ms  LLM returns response → ElevenLabs API
T+16300ms  ElevenLabs returns audio → GPU VM (Audio2Face)
T+16550ms  Audio2Face generates blendshape weights → UE5 Render
T+16800ms  Pixel Streaming delivers to browser

TOTAL: ~1,800ms (best case) — ~2,500ms (typical)
```

---

## 16. LATENCY BUDGET — DETAILED ANALYSIS

| Stage | Best | Typical | Worst |
|---|---|---|---|
| Audio transit + processing | 200ms | 300ms | 600ms |
| LLM processing (Gemini) | 400ms | 800ms | 1500ms |
| TTS generation | 200ms | 400ms | 800ms |
| Rendering + delivery | 183ms | 300ms | 650ms |
| **TOTAL** | **1,223ms** | **2,220ms** | **4,150ms** |

---

## 17. ERROR HANDLING & FALLBACK CHAINS

- **STT Fallback:** Deepgram → Google → Azure → UI Prompt.
- **LLM Fallback:** Gemini Flash → GPT-4o-mini → Claude Haiku.
- **TTS Fallback:** ElevenLabs → Azure → Google → Pre-recorded.

---

## 18. SESSION MANAGEMENT & STATE PERSISTENCE

Firestore stores full session context (history, transcript, scores, emotion state). State is flushed every 10 seconds or on any state change event.

---

## 19. SCALING ARCHITECTURE

- **GKE:** Auto-scales 3-20 pods based on CPU/Connections.
- **GPU MIG:** Auto-scales 5-30 VMs based on session capacity (4 streams per A100).

---

## 21. MONITORING & OBSERVABILITY

- **Tooling:** Cloud Monitoring + Grafana.
- **Alerts:** >4s E2E latency, >90% GPU usage, >5% STT error rate.

---

## 28. COST MODEL SUMMARY

| Component | TTS Choice | Monthly Cost | Cost/Interview |
|---|---|---|---|
| ElevenLabs TTS | Premium quality | ~$157,586 | **$4.48** |
| Azure Neural TTS | Standard quality | ~$29,760 | **$0.85** |
| Xobin Existing | Internal | **~$12,160** | **$0.35** |

---

## 29. VARIANT A vs B DECISION FRAMEWORK

- **Use A:** For pilot phase, fastest time-to-market, or if existing contracts exist.
- **Move to B:** When volume > 20k/mo or API costs exceed $10k/mo.

---

## 30. MIGRATION PATH TO VARIANT B

8-week path: STT Migration (W1-2) → TTS Migration (W3-4) → L4 Pool Deployment (W5-6) → Final Validation (W7-8).

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Engineering Team | Initial Architecture for Variant A |
