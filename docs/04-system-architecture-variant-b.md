# DOCUMENT 04: System Architecture — Variant B (Self-Hosted STT/TTS)

## Complete Architecture for Self-Hosted Speech Processing on GCP

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-04 |
| **Title** | System Architecture — Variant B (Self-Hosted STT/TTS) |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01, DOC-02, DOC-03 |
| **Child Documents** | DOC-21 (Whisper), DOC-22 (Kokoro), DOC-23 (Audio2Face), DOC-24 (Variant B Cost), DOC-25 (Variant B Code) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

1. [Variant B Definition & Scope](#1-variant-b-definition--scope)
2. [Variant A vs B — What Changes](#2-variant-a-vs-b--what-changes)
3. [Architecture Overview](#3-architecture-overview)
4. [Complete System Diagram](#4-complete-system-diagram)
5. [Component Inventory](#5-component-inventory)
6. [GPU Pool Architecture — Dual-Pool Design](#6-gpu-pool-architecture--dual-pool-design)
7. [Layer 1 — Candidate Browser (Unchanged from Doc 03)](#7-layer-1--candidate-browser-unchanged-from-doc-03)
8. [Layer 2 — WebSocket Gateway (Modified)](#8-layer-2--websocket-gateway-modified)
9. [Layer 3 — Self-Hosted STT (Faster-Whisper)](#9-layer-3--self-hosted-stt-faster-whisper)
10. [Layer 4 — Interview Orchestrator (Unchanged from Doc 03)](#10-layer-4--interview-orchestrator-unchanged-from-doc-03)
11. [Layer 5 — Self-Hosted TTS (Kokoro-82M)](#11-layer-5--self-hosted-tts-kokoro-82m)
12. [Layer 6 — Audio2Face (Local, Unchanged from Doc 03)](#12-layer-6--audio2face-local-unchanged-from-doc-03)
13. [Layer 7 — MetaHuman Rendering (Unchanged from Doc 03)](#13-layer-7--metahuman-rendering-unchanged-from-doc-03)
14. [Layer 8 — Pixel Streaming (Unchanged from Doc 03)](#14-layer-8--pixel-streaming-unchanged-from-doc-03)
15. [Complete Data Flow — Single Interview Turn](#15-complete-data-flow--single-interview-turn)
16. [Latency Budget — Variant B Analysis](#16-latency-budget--variant-b-analysis)
17. [GPU Resource Allocation & Sharing](#17-gpu-resource-allocation--sharing)
18. [Docker Container Architecture](#18-docker-container-architecture)
19. [Self-Hosted STT — Faster-Whisper Deep Dive](#19-self-hosted-stt--faster-whisper-deep-dive)
20. [Self-Hosted TTS — Kokoro-82M Deep Dive](#20-self-hosted-tts--kokoro-82m-deep-dive)
21. [Combined GPU Workload Profiling](#21-combined-gpu-workload-profiling)
22. [Session Persistence & Preemption Handling](#22-session-persistence--preemption-handling)
23. [Scaling Architecture — Variant B](#23-scaling-architecture--variant-b)
24. [Cost Model — Variant B](#24-cost-model--variant-b)
25. [Variant A vs B — Final Comparison](#25-variant-a-vs-b--final-comparison)
26. [Migration from Variant A to B](#26-migration-from-variant-a-to-b)
27. [Testing & Validation](#27-testing--validation)
28. [Risk Register — Variant B Specific](#28-risk-register--variant-b-specific)
29. [Monitoring & Observability](#29-monitoring--observability)
30. [Recommendation & Next Steps](#30-recommendation--next-steps)

---

## 1. VARIANT B DEFINITION & SCOPE

### 1.1 What is Variant B?

Variant B replaces **all external speech APIs** with self-hosted models running on GCP GPU VMs. The only external API call remaining is the **LLM (Gemini Flash)**.

```text
VARIANT B CORE PRINCIPLE:
┌─────────────────────────────────────────────────────────┐
│  Self-Hosted:  STT (Faster-Whisper)                     │
│                TTS (Kokoro-82M)                          │
│                Lip Sync (Audio2Face)                     │
│                Rendering (UE5 MetaHuman)                 │
│                                                         │
│  External:     LLM only (Gemini Flash)                  │
│                                                         │
│  Result:       $0 speech processing cost                │
│                Full data privacy                        │
│                Zero vendor lock-in                      │
└─────────────────────────────────────────────────────────┘
```

### 1.2 Why Variant B?

| Driver | Detail |
|---|---|
| **Cost** | Eliminates $4,500-$145,000/month in STT/TTS API fees |
| **Privacy** | Candidate audio never leaves GCP infrastructure |
| **Control** | Full ownership of model versions, quality tuning, latency |
| **Scale** | Cost per interview drops as utilization increases (fixed GPU cost) |
| **Xobin STT/TTS Report** | Already validated: Faster-Whisper INT8 = 25 users/GPU on L4 at $1,640/month |

---

## 2. VARIANT A vs B — WHAT CHANGES

### 2.1 Delta Map

```text
COMPONENT CHANGES (Variant A → Variant B):

UNCHANGED:
├── Candidate Browser          ✅ Same
├── WebRTC / Signaling         ✅ Same
├── WebSocket Gateway          ⚠️ Modified (routes to local STT instead of API)
├── Interview Orchestrator     ✅ Same logic, different STT/TTS endpoints
├── Audio2Face                 ✅ Same (already local on GPU VM)
├── MetaHuman + UE5            ✅ Same
├── Pixel Streaming            ✅ Same
├── Firestore / Redis / Storage ✅ Same
├── GKE Microservices          ✅ Same cluster
├── Monitoring                 ✅ Same + GPU metrics
└── Security                   ✅ Same + no external audio transmission

REMOVED:
├── Deepgram API               ❌ Replaced by Faster-Whisper
├── ElevenLabs API             ❌ Replaced by Kokoro-82M
├── Azure TTS API              ❌ Replaced by Kokoro-82M
├── STT Proxy (external)       ❌ Replaced by local Whisper server
├── TTS Proxy (external)       ❌ Replaced by local Kokoro server
└── External API key management ❌ Reduced (only Gemini key remains)

ADDED:
├── GPU Pool 1 (L4 VMs)        🆕 Speech processing (Whisper + Kokoro)
├── Faster-Whisper Server       🆕 Docker container on L4 VMs
├── Kokoro-82M Server           🆕 Docker container on L4 VMs
├── Silero VAD                  🆕 Voice Activity Detection filter
├── Model Registry               🆕 Version management for ML models
└── GPU Monitoring (DCGM)       🆕 NVIDIA Data Center GPU Manager
```

### 2.2 What Stays the Same

Everything from Document 03 that doesn't involve external STT/TTS APIs remains identical:
- Candidate browser (HTML/JS/WebRTC) — same
- WebSocket Gateway — same, just routes STT to local endpoint
- Interview Orchestrator — same logic, same state machine, same LLM calls
- Audio2Face — already ran locally on GPU VM in Variant A
- MetaHuman + UE5 — identical rendering pipeline
- Pixel Streaming — identical configuration
- All data stores (Firestore, Redis, Cloud Storage) — same
- GKE cluster — same, just different service endpoints
- Security architecture — same, actually simpler (fewer external connections)

---

## 3. ARCHITECTURE OVERVIEW

### 3.1 High-Level Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                      CANDIDATE BROWSER                           │
│                 (Unchanged from Variant A)                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │ WebRTC + WebSocket
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    GCP — us-central1                               │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │  LOAD BALANCER (Global, Premium Tier)                      │   │
│  └──────────────────────────┬────────────────────────────────┘   │
│                             │                                     │
│  ┌──────────────────────────▼────────────────────────────────┐   │
│  │  GKE CLUSTER (Microservices)                               │   │
│  │  ┌──────────┐  ┌────────────┐  ┌───────────────────────┐ │   │
│  │  │ WS       │  │ Interview  │  │ Session Manager       │ │   │
│  │  │ Gateway  │──│Orchestrator│──│ + Analytics           │ │   │
│  │  └──────────┘  └─────┬──────┘  └───────────────────────┘ │   │
│  │                       │                                    │   │
│  │                       │ REST                               │   │
│  └───────────────────────┼────────────────────────────────────┘   │
│                          │                                        │
│  ┌───────────────────────┼────────────────────────────────────┐   │
│  │  GPU POOL 1: SPEECH PROCESSING (L4 VMs)                    │   │
│  │                       │                                     │   │
│  │  ┌────────────────────▼────────────────────────────────┐  │   │
│  │  │  g2-standard-12 Spot VM (NVIDIA L4, 24GB)           │  │   │
│  │  │                                                      │  │   │
│  │  │  ┌───────────────┐  ┌──────────────────────────┐   │  │   │
│  │  │  │ Faster-Whisper │  │ Kokoro-82M               │   │  │   │
│  │  │  │ (INT8, large-  │  │ (TTS, <150ms latency)    │   │  │   │
│  │  │  │  v3-turbo)     │  │                           │   │  │   │
│  │  │  │ ~300ms latency │  │ Speaker: Xobin-Alex       │   │  │   │
│  │  │  │ 25 users/GPU   │  │ 48kHz WAV output          │   │  │   │
│  │  │  └───────────────┘  └──────────────────────────┘   │  │   │
│  │  │                                                      │  │   │
│  │  │  ┌──────────────────────────────────────────────┐   │  │   │
│  │  │  │ Silero VAD v5 (Voice Activity Detection)      │   │  │   │
│  │  │  └──────────────────────────────────────────────┘   │  │   │
│  │  └──────────────────────────────────────────────────────┘  │   │
│  │                                                              │   │
│  │  4× active Spot VMs + 1× On-Demand standby                  │   │
│  │  Capacity: 100 concurrent speech streams (25/GPU)            │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  GPU POOL 2: METAHUMAN RENDERING (A100 VMs)                  │  │
│  │                                                              │  │
│  │  ┌──────────────────────────────────────────────────────┐   │  │
│  │  │  a2-ultragpu-1g Spot VM (A100 80GB)                   │   │  │
│  │  │                                                       │   │  │
│  │  │  ┌──────────┐  ┌───────────┐  ┌──────────────────┐  │   │  │
│  │  │  │ UE5      │  │Audio2Face │  │ Pixel Streaming  │  │   │  │
│  │  │  │MetaHuman │◄─┤(Local)    │  │ (NVENC H.265)    │  │   │  │
│  │  │  └──────────┘  └───────────┘  └──────────────────┘  │   │  │
│  │  └──────────────────────────────────────────────────────┘   │  │
│  │                                                              │  │
│  │  25× Spot VMs (4 MetaHuman streams each)                     │  │
│  │  Capacity: 100 concurrent MetaHuman streams                   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  DATA LAYER                                                  │  │
│  │  Firestore + Memorystore Redis + Cloud Storage + Cloud SQL   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
                           │
                           │ HTTPS (ONLY external call)
                           ▼
              ┌────────────────────────┐
              │  Gemini Flash (LLM)    │
              │  (Only external API)   │
              └────────────────────────┘
```

### 3.2 Architecture Principles (Variant B Specific)

| Principle | Implementation |
|---|---|
| **Zero audio egress** | All speech processing stays within GCP VPC |
| **Dual GPU pools** | L4 for speech, A100 for rendering — right-sizing each workload |
| **INT8 quantization** | Whisper runs in INT8 for 60% VRAM reduction, 25 users/GPU |
| **Local inference** | No API calls for STT/TTS — all model inference on local GPU |
| **Single external dependency** | Only Gemini Flash API (LLM) — everything else self-hosted |

---

## 4. COMPLETE SYSTEM DIAGRAM

### 4.1 Detailed Component Diagram

```text
CANDIDATE BROWSER (unchanged)
┌──────────────────────────────────────────────┐
│  getUserMedia → WebSocket (audio chunks)      │
│  WebRTC ← Pixel Streaming (H.265 video)      │
└──────────────────────────┬───────────────────┘
                           │
                           ▼
GCP LOAD BALANCER (unchanged)
┌──────────────────────────────────────────────┐
│  /ws/* → GKE Gateway                          │
│  /api/* → GKE Orchestrator                    │
│  /stream/* → GPU VM MIG (Pixel Streaming)     │
└──────────────────────────┬───────────────────┘
                           │
            ┌──────────────┼──────────────┐
            │              │              │
            ▼              ▼              ▼
    ┌──────────┐  ┌──────────────┐  ┌──────────────┐
    │ GKE      │  │ GPU POOL 1   │  │ GPU POOL 2   │
    │ Services │  │ (L4 Speech)  │  │ (A100 Render)│
    │          │  │              │  │              │
    │ WS Gateway│  │ Faster-Whisp │  │ UE5 MetaHuman│
    │ Orchestr. │  │ Kokoro TTS   │  │ Audio2Face   │
    │ Session   │  │ Silero VAD   │  │ Pixel Stream │
    │ Analytics │  │              │  │              │
    └─────┬─────┘  └──────┬───────┘  └──────┬───────┘
          │               │                 │
          │    ┌──────────┘                 │
          │    │ TTS audio (WAV)            │
          │    ▼                            │
          │  Audio2Face on Pool 2 ──────────┤
          │    (blendshape weights)         │
          │                                │
          └────────────────────────────────┘
                         │
                         ▼
              ┌────────────────────┐
              │ Gemini Flash (LLM) │
              │ (only external API)│
              └────────────────────┘
```

### 4.2 Internal Communication

```text
SERVICE COMMUNICATION (Variant B):

GKE Gateway ──REST──► Faster-Whisper (L4 VM)     : STT
GKE Gateway ──REST──► Kokoro-82M (L4 VM)         : TTS
GKE Orchestrator ──REST──► Gemini Flash (external): LLM
GKE Orchestrator ──gRPC──► GPU VM (A100)          : Commands
GPU VM (L4) ──REST──► GPU VM (A100)               : TTS audio → Audio2Face
GPU VM (A100) ──WebRTC──► Candidate Browser        : Video stream

All L4 ↔ A100 communication stays within GCP VPC (zero egress cost)
```

---

## 5. COMPONENT INVENTORY

### 5.1 Variant B Specific Components

| # | Component | Technology | Location | New in V-B? |
|---|---|---|---|---|
| 1 | **Faster-Whisper Server** | Python + CTranslate2 | GPU Pool 1 (L4) | Yes |
| 2 | **Kokoro-82M Server** | Python + PyTorch | GPU Pool 1 (L4) | Yes |
| 3 | **Silero VAD** | PyTorch (CPU) | GPU Pool 1 (L4) | Yes |
| 4 | **Speech Docker Image** | Docker (CUDA 12.2) | GPU Pool 1 (L4) | Yes |
| 5 | **DCGM Exporter** | NVIDIA DCGM | Both GPU Pools | Yes |
| 6 | **Model Registry** | Cloud Storage + local cache | GCP + GPU VMs | Yes |

---

## 6. GPU POOL ARCHITECTURE — DUAL-POOL DESIGN

### 6.1 Why Two GPU Pools?

Different workloads need different GPUs:

| Workload | GPU Need | Best GPU | Why |
|---|---|---|---|
| **STT (Whisper INT8)** | VRAM-heavy, compute-light | L4 (24GB) | Cheapest GPU with enough VRAM |
| **TTS (Kokoro)** | Compute-light, latency-sensitive | L4 (24GB) | Runs alongside Whisper |
| **MetaHuman Rendering** | Compute + VRAM heavy | A100 (80GB) | Nanite, Lumen, strands = heavy |
| **Audio2Face** | Compute-heavy | A100 (80GB) | TensorRT inference on same GPU as UE5 |
| **Pixel Streaming (NVENC)** | Encoder-specific | A100 (80GB) | NVENC hardware encoder |

### 6.2 Pool 1 — Speech Processing (L4)

- **Machine Type:** g2-standard-12
- **GPU:** 1× NVIDIA L4 (24 GB HBM)
- **Per-GPU Capacity:** 25 concurrent speech streams.
- **VRAM Allocation:** Whisper INT8 (3GB), Kokoro (1.5GB), CUDA Context (1GB), Per-stream buffers (4GB).
- **Monthly Cost:** ~$1,932 (4 Spot + 1 On-Demand).

### 6.3 Pool 2 — MetaHuman Rendering (A100)

- **Machine Type:** a2-ultragpu-1g
- **GPU:** 1× NVIDIA A100 80GB
- **Per-GPU Capacity:** 4 concurrent MetaHuman streams.
- **VRAM Allocation:** UE5 Shared (3GB), MetaHuman x4 (2.6GB), Audio2Face x4 (4GB), NVENC (1GB).
- **Monthly Cost:** ~$8,788 (25 Spot + 2 On-Demand).

---

## 8. LAYER 2 — WEBSOCKET GATEWAY (MODIFIED)

### 8.1 Configuration Change
```python
# Variant B config
STT_ENDPOINT = "http://whisper-server.xobin.svc.cluster.local/v1/transcribe"
TTS_ENDPOINT = "http://kokoro-server.xobin.svc.cluster.local/v1/synthesize"
```

### 8.2 Audio Routing
Gateway routes raw audio chunks directly to the local Faster-Whisper server on the L4 VM via the internal VPC network.

---

## 9. LAYER 3 — SELF-HOSTED STT (FASTER-WHISPER)

### 9.1 Faster-Whisper Server
- **Model:** Whisper `large-v3-turbo` (INT8 quantized).
- **Engine:** CTranslate2 for high-speed inference.
- **Latency:** ~300ms for 5-second audio chunk.
- **VAD Filter:** Silero VAD v5 to filter silence and reduce GPU load by ~40%.

---

## 11. LAYER 5 — SELF-HOSTED TTS (KOKORO-82M)

### 11.1 Kokoro-82M Server
- **Model:** 82 million parameter StyleTTS2-based model.
- **Latency:** <150ms for typical interview phrases.
- **Quality:** MOS ~4.2/5.0.
- **Output:** WAV (48kHz, 16-bit) directly compatible with Audio2Face.

---

## 15. COMPLETE DATA FLOW — SINGLE INTERVIEW TURN

### 15.1 Variant B Data Flow

```text
VARIANT B — SINGLE INTERVIEW TURN
══════════════════════════════════

STEP 1: CANDIDATE SPEAKS
  T+0ms     Browser captures audio (16kHz, mono, PCM)

STEP 2: AUDIO TO GATEWAY
  T+200ms   Audio chunk (200ms) sent via WebSocket to GKE Gateway

STEP 3: GATEWAY TO LOCAL WHISPER
  T+250ms   Gateway routes audio to Faster-Whisper on L4 VM
            (internal GCP VPC, <5ms transit)

STEP 4: WHISPER TRANSCRIPTION
  T+550ms   Faster-Whisper returns transcript (~300ms inference)
            Silero VAD filters silence before Whisper processes

STEP 5: INTERIM/FINAL TRANSCRIPT
  T+550ms   If interim: sent to UI, continue accumulating
            If final: sent to Orchestrator

STEP 6: LLM PROCESSING
  T+600ms   Orchestrator calls Gemini Flash (only external call)
  T+1400ms  LLM returns response (~800ms)

STEP 7: LOCAL TTS GENERATION
  T+1400ms  Orchestrator sends response text to Kokoro on L4 VM
  T+1550ms  Kokoro generates audio (~150ms)

STEP 8: TTS AUDIO TO GPU VM
  T+1570ms  Audio bytes sent from L4 VM → A100 VM (internal VPC, <5ms)

STEP 9: AUDIO2FACE PROCESSING
  T+1570ms  Audio2Face starts processing (overlaps with audio streaming)
  T+1770ms  Blendshape weights generated (~200ms)

STEP 10: METAHUMAN RENDERS
  T+1770ms  UE5 applies lip sync + emotion + idle animation
  T+1800ms  NVENC encodes frame to H.265

STEP 11: CANDIDATE SEES RESPONSE
  T+2000ms  Pixel Streaming delivers frame to browser (~200ms)

TOTAL LATENCY: ~2,000ms (typical)
```

---

## 16. LATENCY BUDGET — VARIANT B ANALYSIS

| Stage | Best | Typical | Worst |
|---|---|---|---|
| Audio transit + processing | 185ms | 365ms | 685ms |
| LLM processing (Gemini) | 400ms | 800ms | 1500ms |
| Local TTS synthesis | 82ms | 155ms | 315ms |
| Rendering + delivery | 185ms | 350ms | 665ms |
| **TOTAL** | **1,059ms** | **1,885ms** | **3,285ms** |

---

## 17. GPU RESOURCE ALLOCATION & SHARING

- **L4 (Speech):** 42% VRAM utilization at 25 users. Headroom for burst up to 35 users possible.
- **A100 (Rendering):** ~70% compute utilization at 4 streams. Supports hardware-accelerated H.265 encoding via NVENC.

---

## 18. DOCKER CONTAINER ARCHITECTURE

### 18.1 Container Layout per L4 VM
Runs `whisper-server`, `kokoro-server`, and `preemption-handler` as co-located containers sharing the L4 GPU.

### 18.2 Container Layout per A100 VM
Runs `ue5-streamer`, `audio2face`, and `preemption-handler`. Uses NVIDIA Container Toolkit for GPU passthrough.

---

## 22. SESSION PERSISTENCE & PREEMPTION HANDLING

- **Preemption Handler:** Polls GCP Metadata server every 5s. On notice, triggers session checkpoint to Firestore.
- **Recovery Time:** <120s for A100 VM replacement; <10s interruption for L4 speech processing via standby VM redirection.

---

## 23. SCALING ARCHITECTURE — VARIANT B

- **Speech Pool Scaling:** Scale up at 80% capacity (80 users), Scale down at 30%.
- **Rendering Pool Scaling:** Scale up at 80% capacity (80 users), Scale down at 30% (600s cooldown to prevent thrashing).

---

## 24. COST MODEL — VARIANT B

### 24.1 Monthly Cost Breakdown (100 Concurrent)

| Component | Monthly Cost |
|---|---|
| GPU Pool 1 (L4 Speech) | $1,932 |
| GPU Pool 2 (A100 Render) | $8,788 |
| GKE + Data + Support | $931 |
| **TOTAL** | **~$11,651/month** |

### 24.2 Cost Per Interview
- **Full Capacity (35,200/mo):** **$0.33**
- **Savings vs ElevenLabs:** **$145,000+ / month**

---

## 25. VARIANT A vs B — FINAL COMPARISON

- **Latency:** Variant B is ~15% faster due to internal networking.
- **Cost:** Variant B is up to 93% cheaper than premium external APIs.
- **Privacy:** Variant B keeps all audio within Xobin VPC.
- **Decision:** Use B for scale (>20k/mo), use A for speed-to-market.

---

## 26. MIGRATION FROM VARIANT A TO B

8-week migration path:
1. **Weeks 1-2:** STT Shadow Mode.
2. **Weeks 3-4:** TTS A/B Testing.
3. **Weeks 5-6:** L4 Pool Deployment.
4. **Weeks 7-8:** Final Cutover & Cleanup.

---

## 27. TESTING & VALIDATION

- **STT:** WER benchmark against Deepgram baseline.
- **TTS:** MOS scoring panel (Target > 4.0).
- **Chaos:** Simulated Spot preemption during active sessions.

---

## 28. RISK REGISTER — VARIANT B SPECIFIC

- **V-B1:** Accent sensitivity in Whisper (Mitigation: Fine-tuning).
- **V-B3:** GPU Quota Approval (Mitigation: Early submission).
- **V-B8:** High-concurrency audio artifacts (Mitigation: Load testing).

---

## 29. MONITORING & OBSERVABILITY

- **Metrics:** Whisper/Kokoro inference times, GPU VRAM usage via DCGM, circuit breaker status.
- **Alerts:** >500ms STT p95, >90% GPU utilization.

---

## 30. RECOMMENDATION & NEXT STEPS

- **Pilot:** Start with Variant A.
- **Migration:** Move to B once volume exceeds 10k/month or budget requires optimization.
- **Next Doc:** Document 05 — NVIDIA ACE Integration.

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Engineering Team | Full technical architecture for self-hosted Variant B |
