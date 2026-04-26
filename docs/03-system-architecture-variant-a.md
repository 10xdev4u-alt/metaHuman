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
| Data privacy is critical | **Poor** | Audio sent to external APIs |
| > 20,000 interviews/month | **Consider B** | Cost crossover point |

### 1.3 External Service Options

| Layer | Premium | Standard | Xobin Existing |
|---|---|---|---|
| **STT** | Deepgram Nova-3 | Google Cloud STT v2 | Xobin's current STT |
| **TTS** | ElevenLabs Turbo v2.5 | Azure Neural TTS | Xobin's current TTS |
| **LLM** | GPT-4o | Gemini 1.5 Flash | Gemini Flash (recommended) |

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
└──────────────────────────┬──────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────▼──────────────────────────────┐  │
│   │  GKE CLUSTER (Microservices)                             │  │
│   │                                                          │  │
│   │  ┌──────────┐ ┌──────────────┐ ┌────────────────────┐  │  │
│   │  │ WebSocket│ │ Interview    │ │ Session Manager    │  │  │
│   │  │ Gateway  │─│ Orchestrator │─│ + Analytics        │  │  │
│   │  └──────────┘ └──────┬───────┘ └────────────────────┘  │  │
│   │                      │                                   │  │
│   │        ┌─────────────┼──────────────┐                   │  │
│   │        ▼             ▼              ▼                    │  │
│   │  ┌──────────┐ ┌──────────────┐ ┌──────────┐            │  │
│   │  │ STT      │ │ LLM Service  │ │ TTS      │            │  │
│   │  │ Proxy    │ │              │ │ Proxy    │            │  │
│   │  └──────────┘ └──────────────┘ └──────────┘            │  │
│   └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│   ┌──────────────────────────▼──────────────────────────────┐  │
│   │  GPU VM MIG (A100 80GB Spot Instances)                   │  │
│   │                                                          │  │
│   │  ┌──────────┐ ┌───────────┐ ┌────────────────────────┐ │  │
│   │  │ UE5      │ │Audio2Face │ │ Pixel Streaming        │ │  │
│   │  │MetaHuman │─┤(Local)    │─┤ (NVENC H.265)          │ │  │
│   │  └──────────┘ └───────────┘ └────────────────────────┘ │  │
│   │                                                          │  │
│   │  25 VMs, 4 streams/GPU, 100 concurrent                  │  │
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

### 2.2 Architecture Principles

| Principle | Implementation |
|---|---|
| **Separation of concerns** | Each layer handles one responsibility |
| **External speech, internal render** | STT/TTS via APIs; rendering self-hosted |
| **Session isolation** | Each interview runs in its own context |
| **Graceful degradation** | Fallback chains for every external service |
| **Cost awareness** | Every API call tracked; caching reduces redundant calls |
| **Privacy by design** | Audio streamed, not stored (unless consented) |
| **Scalability** | Stateless microservices scale horizontally; GPU VMs via MIG |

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
                           │
            ┌──────────────┼──────────────┐
            │              │              │
            ▼              ▼              ▼
    ┌──────────────┐ ┌──────────┐ ┌──────────────┐
    │ GKE          │ │ GPU VM   │ │ External     │
    │ Microservices│ │ MIG      │ │ APIs         │
    │              │ │          │ │              │
    │ WS Gateway   │ │ Audio2Face│ │ Deepgram STT │
    │ Orchestrator │ │ UE5      │ │ Gemini LLM   │
    │ Session Mgr  │ │ MetaHuman│ │ ElevenLabs   │
    │ Analytics    │ │ Pixel Str.│ │ TTS          │
    └──────────────┘ └──────────┘ └──────────────┘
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

| Requirement | Minimum | Recommended |
|---|---|---|
| **Browser** | Chrome 90, Edge 90, Safari 15 | Chrome latest |
| **WebRTC** | Supported | Hardware H.265 decode |
| **Internet** | 5 Mbps down / 1 Mbps up | 20 Mbps down / 5 Mbps up |
| **Microphone** | Any built-in or external | Noise-canceling headset |

### 5.2 Client Architecture (Snippet)

```javascript
// Core client architecture — simplified
class XobinInterviewClient {
    constructor(sessionId) {
        this.sessionId = sessionId;
        this.ws = null;       // WebSocket for audio + control
        this.pc = null;       // RTCPeerConnection for video stream
        this.audioContext = null;
    }

    async initialize() {
        await this.setupAudioCapture();   // getUserMedia → AudioWorklet
        await this.setupWebSocket();      // Control + audio upload
        await this.setupWebRTC();         // Video stream from GPU VM
        this.startAudioStreaming();       // Send 200ms PCM chunks
    }

    setupAudioCapture() {
        // getUserMedia: 16kHz, mono, echo cancellation, noise suppression
        // AudioWorklet: process 3200 samples (200ms) per chunk
        // Convert Float32 → Int16 for WebSocket transmission
    }
}
```

---

## 7. LAYER 3 — WEBSOCKET GATEWAY

### 7.1 Responsibilities
- **CONNECTION:** Accept/authenticate WebSocket, maintain session pool.
- **AUDIO ROUTING:** Receive binary audio → buffer → forward to STT.
- **MESSAGE ROUTING:** JSON control messages between candidate ↔ backend.
- **STREAM MANAGEMENT:** Coordinate Pixel Stream assignment.

---

## 8. LAYER 4 — EXTERNAL STT INTEGRATION

### 8.1 STT Proxy Architecture
Input raw PCM (16kHz, 16-bit, mono), route via adapters (Deepgram Primary, Google Fallback) with circuit breaker patterns.

### 8.2 Provider Comparison
| Feature | Deepgram Nova-3 | Google Cloud STT v2 |
|---|---|---|
| **Latency** | ~200-300ms | ~300-500ms |
| **Accuracy** | ~4-5% WER | ~5-7% WER |

---

## 9. LAYER 5 — AI ENGINE (LLM + INTERVIEW LOGIC)

### 9.1 Emotion Mapping
| Interview State | Smile | Attentive | Curious | Encouraging | Thinking | Serious |
|---|---|---|---|---|---|---|
| **Welcome** | 0.7 | 0.8 | 0.0 | 0.5 | 0.0 | 0.0 |
| **Listening** | 0.2 | 1.0 | 0.2 | 0.3 | 0.0 | 0.0 |

---

## 10. LAYER 6 — EXTERNAL TTS INTEGRATION

### 10.1 TTS Proxy Architecture
Text-to-speech with caching (Redis) for common phrases and pre-generated questions. Fallback chain: ElevenLabs → Azure → Google.

---

## 11. LAYER 7 — FACIAL ANIMATION (Audio2Face)

### 11.1 Audio2Face on GPU VM
Runs locally on A100. Receives TTS audio (WAV 48kHz), outputs per-frame 52 ARKit blendshape weights to UE5 actor.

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

## 28. COST MODEL SUMMARY

### 28.1 Monthly Cost (100 Concurrent / 35,200 Monthly)

| Component | TTS Choice | Monthly Cost | Cost/Interview |
|---|---|---|---|
| ElevenLabs TTS | Premium quality | ~$157,586 | **$4.48** |
| Azure Neural TTS | Standard quality | ~$29,760 | **$0.85** |
| Xobin Existing | Internal | **~$12,160** | **$0.35** |

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Engineering Team | Initial Architecture for Variant A |
