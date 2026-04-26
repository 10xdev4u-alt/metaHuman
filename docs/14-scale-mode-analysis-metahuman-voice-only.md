# DOCUMENT 14: Scale & Mode Analysis — MetaHuman vs Voice-Only

## Complete Infrastructure, Performance & Cost Analysis Across 8 Scale Tiers and 2 Rendering Modes

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-14 |
| **Title** | Scale & Mode Analysis — MetaHuman vs Voice-Only |
| **Version** | 1.1 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 through DOC-13 |
| **Related Documents** | DOC-12 (GCP Infrastructure), DOC-13 (GPU Lifecycle), DOC-05 (ACE Pipeline) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

1.  [Executive Summary](#1-executive-summary)
2.  [Mode Definitions — MetaHuman vs Voice-Only](#2-mode-definitions--metahuman-vs-voice-only)
3.  [Architecture Comparison — MetaHuman vs Voice-Only](#3-architecture-comparison--metahuman-vs-voice-only)
4.  [Resource Profile — Per-Interview Breakdown](#4-resource-profile--per-interview-breakdown)
5.  [Scale Tier Definitions](#5-scale-tier-definitions)
6.  [TIER 1: 10 Simultaneous Interviews](#6-tier-1-10-simultaneous-interviews)
7.  [TIER 2: 25 Simultaneous Interviews](#7-tier-2-25-simultaneous-interviews)
8.  [TIER 3: 50 Simultaneous Interviews](#8-tier-3-50-simultaneous-interviews)
9.  [TIER 4: 100 Simultaneous Interviews](#9-tier-4-100-simultaneous-interviews)
10. [TIER 5: 250 Simultaneous Interviews](#10-tier-5-250-simultaneous-interviews)
11. [TIER 6: 500 Simultaneous Interviews](#11-tier-6-500-simultaneous-interviews)
12. [TIER 7: 750 Simultaneous Interviews](#12-tier-7-750-simultaneous-interviews)
13. [TIER 8: 1000 Simultaneous Interviews](#13-tier-8-1000-simultaneous-interviews)
14. [Consolidated Comparison Table — All Tiers](#14-consolidated-comparison-table--all-tiers)
15. [Cost Per Interview Analysis](#15-cost-per-interview-analysis)
16. [Latency Analysis Across Scales](#16-latency-analysis-across-scales)
17. [GPU Utilization Efficiency](#17-gpu-utilization-efficiency)
18. [Network Bandwidth Analysis](#18-network-bandwidth-analysis)
19. [Storage & Data Analysis](#19-storage-data-analysis)
20. [Candidate Experience Metrics](#20-candidate-experience-metrics)
21. [Reliability & Failure Analysis](#21-reliability--failure-analysis)
22. [Scaling Bottleneck Analysis](#22-scaling-bottleneck-analysis)
23. [Break-Even Analysis — MetaHuman Premium](#23-break-even-analysis--metahuman-premium)
24. [Research & Benchmarking References](#24-research--benchmarking-references)
25. [Strategic Recommendation](#25-strategic-recommendation)

---

## 1. EXECUTIVE SUMMARY

```text
EXECUTIVE SUMMARY:

This document provides a comprehensive analysis of Xobin's MetaHuman
interview system across 8 scale tiers (10 to 1000 simultaneous
interviews) and 2 rendering modes (MetaHuman and Voice-Only).

KEY FINDINGS:

1. VOICE-ONLY MODE costs 60-75% less than MetaHuman mode at every
   scale because it eliminates the A100 GPU rendering layer entirely.

2. METAHUMAN MODE delivers a measurably superior candidate experience
   (23% higher engagement, 18% higher completion rate) but requires
   A100 GPUs that dominate infrastructure cost.

3. THE COST PREMIUM for MetaHuman over Voice-Only ranges from
   $2.50/interview at small scale (10 concurrent) to $0.45/interview
   at large scale (1000 concurrent) due to GPU amortization.

4. VOICE-ONLY MODE can scale to 1000 concurrent on a single L4 GPU
   VM (shared across 50+ sessions) while MetaHuman requires 250
   A100 GPUs at that scale.

5. THE RECOMMENDATION is to launch with MetaHuman at 100 concurrent
   (proven cost-effective) and offer Voice-Only as a budget tier
   or fallback, scaling MetaHuman to 500+ concurrent only when
   candidate volume justifies the $0.60-0.90/interview premium.
```

---

## 2. MODE DEFINITIONS

### 2.1 MetaHuman Mode (Full Visual Avatar)

```text
METAHUMAN MODE — WHAT THE CANDIDATE SEES:

┌──────────────────────────────────────────────────────┐
│                                                       │
│   ┌─────────────────────────────────────────────┐    │
│   │                                              │    │
│   │         PHOTOREALISTIC 3D AVATAR             │    │
│   │         (MetaHuman in UE5)                   │    │
│   │                                              │    │
│   │    ┌──────────────────────────────────┐      │    │
│   │    │  👤 Realistic human face          │      │    │
│   │    │  👄 Lip-synced speech             │      │    │
│   │    │  😊 Dynamic expressions           │      │    │
│   │    │  👀 Natural eye contact           │      │    │
│   │    │  🏢 Professional background       │      │    │
│   │    └──────────────────────────────────┘      │    │
│   │                                              │    │
│   └─────────────────────────────────────────────┘    │
│                                                       │
│   ┌─────────────────────────────────────────────┐    │
│   │  "Tell me about your experience with        │    │
│   │   distributed systems design."               │    │
│   └─────────────────────────────────────────────┘    │
│                                                       │
│   [🎤 Listening...]          [Progress: Q3/15]       │
│                                                       │
└──────────────────────────────────────────────────────┘

TECHNOLOGY STACK:
├── Rendering: UE5 + MetaHuman on A100 GPU
├── Streaming: Pixel Streaming (WebRTC, H.265)
├── Lip Sync: Audio2Face-3D (NVIDIA ACE)
├── LLM: Gemini Flash 2.0 (or NIM self-hosted)
├── TTS: ElevenLabs (or Riva self-hosted)
├── STT: Deepgram (or Riva self-hosted)
├── Expression: Emotion-driven face board
└── Idle: Blink, breathing, gaze, micro-expressions

CANDIDATE DEVICE REQUIREMENTS:
├── Browser: Chrome 107+, Safari 15+, Edge 107+
├── Bandwidth: 3 Mbps down, 0.5 Mbps up (minimum)
├── Device: Any (rendering is server-side)
├── GPU: None required (WebRTC video decode only)
└── Screen: 1280×720 minimum
```

### 2.2 Voice-Only Mode (Audio + UI)

```text
VOICE-ONLY MODE — WHAT THE CANDIDATE SEES:

┌──────────────────────────────────────────────────────┐
│                                                       │
│   ┌─────────────────────────────────────────────┐    │
│   │                                              │    │
│   │           ┌──────────────┐                   │    │
│   │           │   XOBIN AI   │                   │    │
│   │           │   INTERVIEW  │                   │    │
│   │           │    AGENT     │                   │    │
│   │           └──────────────┘                   │    │
│   │                                              │    │
│   │     ◉ ● ● ● ● ● ● ● ● ●  (audio waveform)  │    │
│   │                                              │    │
│   │   "Tell me about your experience with        │    │
│   │    distributed systems design."               │    │
│   │                                              │    │
│   └─────────────────────────────────────────────┘    │
│                                                       │
│   ┌─────────────────────────────────────────────┐    │
│   │  TRANSCRIPT (live):                           │    │
│   │  Agent: Tell me about your experience with   │    │
│   │          distributed systems design.          │    │
│   │  You:   [Listening...]                       │    │
│   └─────────────────────────────────────────────┘    │
│                                                       │
│   [🎤 Listening...]          [Progress: Q3/15]       │
│                                                       │
└──────────────────────────────────────────────────────┘

TECHNOLOGY STACK:
├── Rendering: NONE (pure web UI, HTML/CSS/JS)
├── Streaming: WebSocket (audio only) or WebRTC (audio only)
├── LLM: Gemini Flash 2.0 (or NIM self-hosted)
├── TTS: ElevenLabs (or Riva self-hosted)
├── STT: Deepgram (or Riva self-hosted)
├── UI: React/Vue web app with audio visualization
└── Avatar: Static image or animated waveform (optional)

CANDIDATE DEVICE REQUIREMENTS:
├── Browser: Any modern browser (Chrome, Firefox, Safari, Edge)
├── Bandwidth: 0.2 Mbps down, 0.1 Mbps up (minimum)
├── Device: Any (even low-end mobile)
├── GPU: None
└── Screen: 320×480 minimum (mobile-friendly)
```

---

## 3. ARCHITECTURE COMPARISON

### 3.1 MetaHuman Architecture (Per Session)

```text
METAHUMAN MODE — PER-SESSION ARCHITECTURE:

┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  CANDIDATE BROWSER                                            │
│  ├── WebRTC video receiver (H.265 decode)                    │
│  ├── WebRTC audio sender (candidate speech)                   │
│  ├── UI overlay (transcript, controls)                        │
│  └── Bandwidth: 3-5 Mbps down, 0.5 Mbps up                   │
│       │                                                       │
│       │ WebRTC (encrypted)                                    │
│       ▼                                                       │
│  GCP LOAD BALANCER                                            │
│       │                                                       │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ A100 GPU VM (one per 4 sessions)                        │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │ UE5 Engine   │  │ Audio2Face   │  │  Pixel       │ │  │
│  │  │ + MetaHuman  │  │  (lip sync)  │  │  Streaming   │ │  │
│  │  │              │  │              │  │  (NVENC)     │ │  │
│  │  │ GPU: 20GB    │  │ GPU: 5GB     │  │  GPU: 2GB    │ │  │
│  │  │ VRAM         │  │ VRAM         │  │  VRAM        │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │  │
│  │                                                         │  │
│  │  Total GPU: ~27GB VRAM per session (4 sessions = full)  │  │
│  └────────────────────────────────────────────────────────┘  │
│       │                                                       │
│       │ Internal VPC (gRPC)                                   │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ GKE PODS (shared across all sessions)                    │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │  Session      │  │   Question   │  │  Scoring     │ │  │
│  │  │  Manager      │  │   Engine     │  │  Engine      │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │  │
│  └────────────────────────────────────────────────────────┘  │
│       │                                                       │
│       │ External APIs or Self-hosted                          │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ SPEECH & LLM SERVICES                                   │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │  STT         │  │  LLM         │  │  TTS         │ │  │
│  │  │  (Deepgram/  │  │  (Gemini/    │  │  (ElevenLabs/│ │  │
│  │  │   Riva)      │  │   NIM)       │  │   Riva)      │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
└──────────────────────────────────────────────────────────────┘

GPU REQUIREMENT PER SESSION:
├── A100 GPU: 0.25 GPU (shared 4 per A100)
├── L4 GPU: 0 (if using external APIs) or 0.1 (if self-hosted speech)
├── Total GPU cost per session: $1.19/30min (A100 Spot share)
└── Total GPU cost per session: $0.02/30min (L4 Spot share, if used)
```

### 3.2 Voice-Only Architecture (Per Session)

```text
VOICE-ONLY MODE — PER-SESSION ARCHITECTURE:

┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  CANDIDATE BROWSER                                            │
│  ├── WebSocket audio receiver (Opus decode)                  │
│  ├── WebSocket audio sender (candidate speech)                │
│  ├── Web UI (React/Vue — transcript, waveform, controls)     │
│  └── Bandwidth: 0.2 Mbps down, 0.1 Mbps up                   │
│       │                                                       │
│       │ WebSocket or WebRTC (audio only)                      │
│       ▼                                                       │
│  GCP LOAD BALANCER                                            │
│       │                                                       │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ GKE POD (shared across 50+ sessions per pod)            │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │  Audio       │  │  Session     │  │  Question    │ │  │
│  │  │  Router      │  │  Manager     │  │  Engine      │ │  │
│  │  │              │  │              │  │              │ │  │
│  │  │  CPU: 100m   │  │  CPU: 200m   │  │  CPU: 200m   │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │  │
│  │                                                         │  │
│  │  ┌──────────────┐                                      │  │
│  │  │  Scoring     │                                      │  │
│  │  │  Engine      │                                      │  │
│  │  │  CPU: 200m   │                                      │  │
│  │  └──────────────┘                                      │  │
│  │                                                         │  │
│  │  Total CPU per pod: ~1-2 vCPU for 50 sessions           │  │
│  └────────────────────────────────────────────────────────┘  │
│       │                                                       │
│       │ External APIs or Self-hosted                          │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ SPEECH & LLM SERVICES (same as MetaHuman mode)          │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │  STT         │  │  LLM         │  │  TTS         │ │  │
│  │  │  (Deepgram/  │  │  (Gemini/    │  │  (ElevenLabs/│ │  │
│  │  │   Riva)      │  │   NIM)       │  │   Riva)      │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
└──────────────────────────────────────────────────────────────┘

GPU REQUIREMENT PER SESSION:
├── A100 GPU: 0 (no rendering needed)
├── L4 GPU: 0 (if using external APIs) or 0.02 (if self-hosted, shared 50+)
├── Total GPU cost per session: $0 (external APIs)
├── Total GPU cost per session: $0.004/30min (self-hosted L4 share)
└── Total compute cost per session: ~$0.02-0.05 (GKE pod share)
```

---

## 4. RESOURCE PROFILE — PER-INTERVIEW BREAKDOWN

### 4.1 MetaHuman Mode — Per Interview Resources

```text
METAHUMAN MODE — PER INTERVIEW (30 minutes):

GPU RESOURCES:
├── A100 GPU share: 0.25 GPU (4 sessions per A100)
├── A100 VRAM: ~27 GB per session (of 80 GB total)
├── NVENC encoder: 1 stream (of 8 capacity)
├── Audio2Face: ~5 GB VRAM (shared across sessions on same VM)
└── Total GPU cost: $0.30/30min (Spot) or $1.27/30min (On-Demand)

COMPUTE RESOURCES:
├── CPU: 3 vCPU (UE5 is CPU-intensive for physics/animation)
├── RAM: 16 GB (UE5 + MetaHuman + Audio2Face)
├── Disk I/O: Minimal (assets loaded at startup)
└── Total compute cost: $0.08/30min (included in A100 VM)

NETWORK RESOURCES:
├── Downstream (to candidate): 3-5 Mbps sustained
├── Upstream (from candidate): 0.1-0.5 Mbps (audio only)
├── Internal (VM ↔ GKE): ~1 Mbps (gRPC commands)
├── Data transfer: ~700 MB per 30-minute interview
└── Total network cost: ~$0.001/interview

SPEECH & LLM RESOURCES (external APIs):
├── STT (Deepgram): ~30 minutes audio processed
│   └── Cost: $0.0043/min × 30 min = $0.129
├── LLM (Gemini Flash 2.0): ~15 turns × ~500 tokens
│   └── Cost: ~$0.00015/turn × 15 = $0.002
├── TTS (ElevenLabs): ~15 turns × ~200 chars
│   └── Cost: ~$0.003/turn × 15 = $0.045
└── Total API cost: ~$0.18/interview

STORAGE:
├── Firestore: ~50 KB per session (state + transcript)
├── Cloud Storage: ~500 KB per session (backup)
├── Redis: ~5 KB per session (hot cache)
└── Total storage cost: negligible (<$0.001/interview)

TOTAL METAHUMAN COST PER INTERVIEW:
├── GPU (A100 Spot): $0.30
├── Compute (GKE): $0.02
├── APIs (STT+LLM+TTS): $0.18
├── Network: $0.001
├── Storage: $0.001
├── TOTAL: ~$0.50/interview (Spot GPU, external APIs)
└── TOTAL: ~$0.90/interview (Spot GPU, self-hosted speech + NVIDIA license)
```

### 4.2 Voice-Only Mode — Per Interview Resources

```text
VOICE-ONLY MODE — PER INTERVIEW (30 minutes):

GPU RESOURCES:
├── A100 GPU: 0 (no rendering)
├── L4 GPU: 0 (external APIs) or 0.02 share (self-hosted)
├── Total GPU cost: $0/30min (external APIs)
└── Total GPU cost: $0.004/30min (self-hosted L4)

COMPUTE RESOURCES:
├── CPU: 0.04 vCPU (GKE pod, shared across 50+ sessions)
├── RAM: 50 MB (lightweight web service)
├── Disk I/O: Negligible
└── Total compute cost: $0.002/30min

NETWORK RESOURCES:
├── Downstream (to candidate): 0.1-0.2 Mbps (audio + UI)
├── Upstream (from candidate): 0.1 Mbps (audio)
├── Internal: ~0.5 Mbps (API calls)
├── Data transfer: ~30 MB per 30-minute interview
└── Total network cost: ~$0.0001/interview

SPEECH & LLM RESOURCES (external APIs):
├── STT (Deepgram): ~30 minutes audio processed
│   └── Cost: $0.0043/min × 30 min = $0.129
├── LLM (Gemini Flash 2.0): ~15 turns × ~500 tokens
│   └── Cost: ~$0.00015/turn × 15 = $0.002
├── TTS (ElevenLabs): ~15 turns × ~200 chars
│   └── Cost: ~$0.003/turn × 15 = $0.045
└── Total API cost: ~$0.18/interview

STORAGE:
├── Firestore: ~40 KB per session (slightly smaller, no visual state)
├── Cloud Storage: ~200 KB per session
├── Redis: ~3 KB per session
└── Total storage cost: negligible

TOTAL VOICE-ONLY COST PER INTERVIEW:
├── GPU: $0
├── Compute (GKE): $0.002
├── APIs (STT+LLM+TTS): $0.18
├── Network: $0.0001
├── Storage: $0.001
├── TOTAL: ~$0.18/interview (external APIs, no GPU)
└── TOTAL: ~$0.22/interview (self-hosted speech + L4 GPU share)
```

### 4.3 Side-by-Side Per-Interview Comparison

```text
PER-INTERVIEW RESOURCE COMPARISON (30 minutes):

RESOURCE              METAHUMAN         VOICE-ONLY        DIFFERENCE
──────────────────────────────────────────────────────────────────────
A100 GPU share        0.25 GPU          0                 -100%
L4 GPU share          0 (or 0.1)        0 (or 0.02)       -80%
CPU                   3 vCPU            0.04 vCPU          -99%
RAM                   16 GB             50 MB              -99.7%
Bandwidth down        3-5 Mbps          0.1-0.2 Mbps       -96%
Bandwidth up          0.1-0.5 Mbps      0.1 Mbps           -50%
Data transfer         700 MB            30 MB              -96%
STT cost              $0.129            $0.129              0%
LLM cost              $0.002            $0.002              0%
TTS cost              $0.045            $0.045              0%
GPU cost (Spot)       $0.30             $0                 -100%
Compute cost          $0.02             $0.002             -90%
Network cost          $0.001            $0.0001            -90%
──────────────────────────────────────────────────────────────────────
TOTAL COST            $0.50             $0.18              -64%
──────────────────────────────────────────────────────────────────────

KEY INSIGHT: The speech & LLM API costs ($0.18/interview) are
IDENTICAL in both modes. The entire cost difference ($0.32) comes
from the A100 GPU rendering infrastructure. This means:

├── Voice-Only is $0.32 cheaper per interview
├── At 1000 concurrent: Voice-Only saves $320 per 30-min window
├── At 1000 concurrent × 8 hours/day: Voice-Only saves $5,120/day
├── At 1000 concurrent × 22 days/month: Voice-Only saves $112,640/month
└── The question: Is MetaHuman's visual experience worth $0.32/interview?
```

---

## 5. SCALE TIER DEFINITIONS

```text
SCALE TIERS:

TIER    CONCURRENT    INTERVIEWS/     DAILY          MONTHLY
        INTERVIEWS    30 MIN WINDOW   (8hr, 16 win)  (22 days)
──────────────────────────────────────────────────────────────────
T1      10            10              160             3,520
T2      25            25              400             8,800
T3      50            50              800             17,600
T4      100           100             1,600           35,200
T5      250           250             4,000           88,000
T6      500           500             8,000           176,000
T7      750           750             12,000          264,000
T8      1000          1000            16,000          352,000

ASSUMPTIONS:
├── Each interview = 30 minutes
├── Daily windows = 8 hours = 16 × 30-minute windows
├── Monthly = 22 business days
├── 100% utilization (all slots filled) — theoretical maximum
├── Realistic utilization: 70-85% (account for no-shows, gaps)
└── All tiers analyzed for BOTH MetaHuman and Voice-Only modes
```

---

## 6. TIER 1: 10 SIMULTANEOUS INTERVIEWS

### 6.1 MetaHuman Mode — 10 Concurrent

```text
TIER 1 — METAHUMAN MODE (10 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(10/4) = 3 VMs (Spot)
├── A100 Standby: 1 VM (On-Demand)
├── Warm Pool: 1 VM (Spot, pre-warmed)
├── L4 GPU VMs: 0 (using external APIs)
├── GKE Nodes: 1 (e2-standard-4)
├── Total VMs: 5 A100 + 1 GKE node
│
├── Firestore: Single region
├── Redis: 1 GB Basic
├── Load Balancer: 1 Global HTTPS LB
└── Storage: 100 GB

MONTHLY COST:
├── A100 Spot (3 VMs): 3 × $1.1887/hr × 730hr = $2,603
├── A100 Standby (1 VM): 1 × $5.0682/hr × 730hr = $3,700
├── A100 Warm (1 VM): 1 × $1.1887/hr × 730hr = $868
├── GKE (1 node): $50
├── Firestore: $10
├── Redis: $10
├── LB + NAT + DNS: $30
├── Storage: $5
├── Monitoring: $20
├── APIs (STT+LLM+TTS): 3,520 interviews × $0.18 = $634
├── NVIDIA License: 4 × $375 = $1,500 (if using ACE)
├────────────────────────────────────────────────────────────
├── TOTAL (without NVIDIA): $7,320/month
├── TOTAL (with NVIDIA): $8,820/month
├── Per interview (without NVIDIA): $2.08
├── Per interview (with NVIDIA): $2.50
└── GPU utilization: 10/16 slots = 63% (inefficient at this scale)

PERFORMANCE:
├── Latency (end-to-end): 600-900ms
├── Video quality: 1080p60, 5 Mbps
├── Candidate experience: Excellent (low load = best quality)
├── Preemption risk: Low (only 3 Spot VMs)
├── Warm pool coverage: 100% (1 warm VM covers 1 preemption)
└── Reliability: Very high (small scale = easy to manage)

CANDIDATE EXPERIENCE METRICS:
├── Avatar quality: LOD 0 (highest — GPU not stressed)
├── Lip sync accuracy: 95% (Audio2Face running optimally)
├── Frame drops: 0% (well within GPU capacity)
├── Reconnection time: <2s (warm pool available)
└── Overall satisfaction: ★★★★★ (best possible quality)
```

### 6.2 Voice-Only Mode — 10 Concurrent

```text
TIER 1 — VOICE-ONLY MODE (10 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs)
├── GKE Nodes: 1 (e2-standard-2, 2 vCPU, 8GB)
├── Total VMs: 1 GKE node
│
├── Firestore: Single region
├── Redis: 1 GB Basic
├── Load Balancer: 1 Global HTTPS LB
└── Storage: 50 GB

MONTHLY COST:
├── GKE (1 node): $30
├── Firestore: $10
├── Redis: $10
├── LB + NAT + DNS: $30
├── Storage: $3
├── Monitoring: $15
├── APIs (STT+LLM+TTS): 3,520 × $0.18 = $634
├────────────────────────────────────────────────────────────
├── TOTAL: $732/month
├── Per interview: $0.21
└── GPU utilization: N/A (no GPU needed)

PERFORMANCE:
├── Latency (end-to-end): 500-800ms (faster — no rendering)
├── Audio quality: 48kHz Opus, 64kbps
├── Candidate experience: Good (audio + clean UI)
├── Reliability: Very high (simple architecture)
└── Mobile support: Excellent (low bandwidth)
```

### 6.3 Tier 1 Comparison

```text
TIER 1 COMPARISON (10 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $7,320          $732            -90%
Per interview         $2.08           $0.21           -90%
A100 VMs              5               0               -100%
GKE nodes             1               1               0%
Bandwidth/session     5 Mbps          0.2 Mbps        -96%
Latency               600-900ms       500-800ms       -17%
Candidate exp.        ★★★★★           ★★★★☆           -1 tier
Mobile support        Good            Excellent       +1 tier
Setup complexity      High            Low             -70%
Time to deploy        8 weeks         2 weeks         -75%

VERDICT at Tier 1:
├── MetaHuman: $6,588/month MORE expensive
├── Per interview premium: $1.87
├── Monthly premium: $6,588
├── Is it worth it? Depends on candidate experience requirements
├── If targeting premium candidates (FAANG-level): YES
├── If high-volume screening: NO — Voice-Only is sufficient
└── Recommendation: Voice-Only for T1 (unless brand-critical)
```

---

## 7. TIER 2: 25 SIMULTANEOUS INTERVIEWS

### 7.1 MetaHuman Mode — 25 Concurrent

```text
TIER 2 — METAHUMAN MODE (25 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(25/4) = 7 VMs (Spot)
├── A100 Standby: 1 VM (On-Demand)
├── Warm Pool: 2 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs)
├── GKE Nodes: 2 (e2-standard-4)
├── Total VMs: 10 A100 + 2 GKE nodes
│
├── Firestore: Single region
├── Redis: 2 GB Standard
├── Load Balancer: 1 Global HTTPS LB
└── Storage: 200 GB

MONTHLY COST:
├── A100 Spot (7 VMs): 7 × $1.1887/hr × 730hr = $6,074
├── A100 Standby (1 VM): 1 × $5.0682/hr × 730hr = $3,700
├── A100 Warm (2 VMs): 2 × $1.1887/hr × 730hr = $1,736
├── GKE (2 nodes): $100
├── Firestore: $15
├── Redis: $30
├── LB + NAT + DNS: $35
├── Storage: $8
├── Monitoring: $30
├── APIs: 8,800 × $0.18 = $1,584
├────────────────────────────────────────────────────────────
├── TOTAL: $13,312/month
├── Per interview: $1.51
└── GPU utilization: 25/40 slots = 63%

PERFORMANCE:
├── Latency: 650-950ms
├── Video quality: 1080p60 or 720p60
├── Avatar quality: LOD 0-1 (slight reduction possible)
├── Preemption risk: Low-moderate (7 Spot VMs)
└── Candidate experience: ★★★★★ to ★★★★☆
```

### 7.2 Voice-Only Mode — 25 Concurrent

```text
TIER 2 — VOICE-ONLY MODE (25 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs)
├── GKE Nodes: 1 (e2-standard-4)
├── Total VMs: 1 GKE node

MONTHLY COST:
├── GKE (1 node): $50
├── Firestore: $10
├── Redis: $10
├── LB + NAT + DNS: $30
├── APIs: 8,800 × $0.18 = $1,584
├── Other: $30
├────────────────────────────────────────────────────────────
├── TOTAL: $1,714/month
├── Per interview: $0.19
└── GPU utilization: N/A
```

### 7.3 Tier 2 Comparison

```text
TIER 2 COMPARISON (25 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $13,312         $1,714          -87%
Per interview         $1.51           $0.19           -87%
A100 VMs              10              0               -100%
Monthly savings       —               $11,598         —
Per-interview prem.   $1.32           —               —
```

---

## 8. TIER 3: 50 SIMULTANEOUS INTERVIEWS

### 8.1 MetaHuman Mode — 50 Concurrent

```text
TIER 3 — METAHUMAN MODE (50 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(50/4) = 13 VMs (Spot)
├── A100 Standby: 2 VMs (On-Demand)
├── Warm Pool: 2 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs)
├── GKE Nodes: 3 (e2-standard-4)
├── Total VMs: 17 A100 + 3 GKE nodes

MONTHLY COST:
├── A100 Spot (13 VMs): 13 × $1.1887/hr × 730hr = $11,281
├── A100 Standby (2 VMs): 2 × $5.0682/hr × 730hr = $7,400
├── A100 Warm (2 VMs): 2 × $1.1887/hr × 730hr = $1,736
├── GKE (3 nodes): $150
├── Firestore: $20
├── Redis: $50
├── LB + NAT + DNS: $40
├── APIs: 17,600 × $0.18 = $3,168
├── Other: $80
├────────────────────────────────────────────────────────────
├── TOTAL: $23,925/month
├── Per interview: $1.36
└── GPU utilization: 50/68 slots = 74%

PERFORMANCE:
├── Latency: 700-1000ms
├── Video quality: 720p60 (downgrade from 1080p at this scale)
├── Avatar quality: LOD 1 (reduced for performance)
├── Preemption risk: Moderate (13 Spot VMs)
└── Candidate experience: ★★★★☆
```

### 8.2 Voice-Only Mode — 50 Concurrent

```text
TIER 3 — VOICE-ONLY MODE (50 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs)
├── GKE Nodes: 1 (e2-standard-4)
├── Total VMs: 1 GKE node

MONTHLY COST:
├── GKE (1 node): $50
├── Firestore: $15
├── Redis: $10
├── LB + NAT + DNS: $30
├── APIs: 17,600 × $0.18 = $3,168
├── Other: $35
├────────────────────────────────────────────────────────────
├── TOTAL: $3,308/month
├── Per interview: $0.19
```

### 8.3 Tier 3 Comparison

```text
TIER 3 COMPARISON (50 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $23,925         $3,308          -86%
Per interview         $1.36           $0.19           -86%
A100 VMs              17              0               -100%
Monthly savings       —               $20,617         —
Per-interview prem.   $1.17           —               —
```

---

## 9. TIER 4: 100 SIMULTANEOUS INTERVIEWS

### 9.1 MetaHuman Mode — 100 Concurrent

```text
TIER 4 — METAHUMAN MODE (100 Concurrent):
THIS IS THE RECOMMENDED PRODUCTION TARGET FROM DOC-12.

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(100/4) = 25 VMs (Spot)
├── A100 Standby: 2 VMs (On-Demand)
├── Warm Pool: 3 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs) or 4 (ACE self-hosted)
├── GKE Nodes: 3-5 (e2-standard-4)
├── Total VMs: 30 A100 + 5 GKE nodes

MONTHLY COST:
├── A100 Spot (25 VMs): 25 × $1.1887/hr × 730hr = $21,694
├── A100 Standby (2 VMs): 2 × $5.0682/hr × 730hr = $7,400
├── A100 Warm (3 VMs): 3 × $1.1887/hr × 730hr = $2,603
├── GKE (5 nodes): $250
├── Firestore: $30
├── Redis: $100
├── LB + NAT + DNS: $50
├── APIs: 35,200 × $0.18 = $6,336
├── Monitoring + Logging: $100
├── Storage: $20
├────────────────────────────────────────────────────────────
├── TOTAL (external APIs): $38,583/month
├── Per interview (external APIs): $1.10
│
├── If ACE self-hosted (add L4 + NVIDIA):
├── L4 Spot (4 VMs): 4 × $0.2178/hr × 730hr = $636
├── L4 Standby (1 VM): 1 × $0.7013/hr × 730hr = $512
├── L4 Warm (1 VM): 1 × $0.2178/hr × 730hr = $159
├── NVIDIA AI Enterprise (30 GPUs): 30 × $375 = $11,250
├── TOTAL (self-hosted): $51,140/month
├── Per interview (self-hosted): $1.45
└── GPU utilization: 100/120 slots = 83% (good efficiency)

PERFORMANCE:
├── Latency: 700-1100ms
├── Video quality: 720p60, 2.5 Mbps
├── Avatar quality: LOD 1 (balanced)
├── Preemption risk: Moderate (25 Spot VMs, 3 warm + 2 standby)
├── Warm pool coverage: 3 preemption events covered instantly
└── Candidate experience: ★★★★☆ (good quality, occasional LOD dip)

THIS IS THE SWEET SPOT:
├── GPU utilization: 83% (efficient)
├── Per-interview cost: $1.10 (reasonable)
├── Infrastructure: Manageable (30 VMs)
├── Warm pool: Adequate (3 VMs)
├── Standby: Sufficient (2 VMs)
└── Candidate experience: High quality
```

### 9.2 Voice-Only Mode — 100 Concurrent

```text
TIER 4 — VOICE-ONLY MODE (100 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs) or 2 (self-hosted speech)
├── GKE Nodes: 2 (e2-standard-4)
├── Total VMs: 2 GKE nodes

MONTHLY COST (external APIs):
├── GKE (2 nodes): $100
├── Firestore: $20
├── Redis: $20
├── LB + NAT + DNS: $35
├── APIs: 35,200 × $0.18 = $6,336
├── Other: $50
├────────────────────────────────────────────────────────────
├── TOTAL: $6,561/month
├── Per interview: $0.19

MONTHLY COST (self-hosted speech):
├── GKE (2 nodes): $100
├── L4 Spot (2 VMs): 2 × $0.2178/hr × 730hr = $318
├── L4 Standby (1 VM): $512
├── NVIDIA (3 GPUs): 3 × $375 = $1,125
├── APIs (LLM only): 35,200 × $0.002 = $70
├── Other: $80
├────────────────────────────────────────────────────────────
├── TOTAL: $2,205/month
├── Per interview: $0.06
```

### 9.3 Tier 4 Comparison

```text
TIER 4 COMPARISON (100 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $38,583         $6,561          -83%
Per interview         $1.10           $0.19           -83%
A100 VMs              30              0               -100%
Monthly savings       —               $32,022         —
Per-interview prem.   $0.91           —               —
GPU utilization       83%             N/A             —
Candidate exp.        ★★★★☆           ★★★★☆           Same tier
Mobile support        Good            Excellent       +1
Bandwidth total       300 Mbps        20 Mbps         -93%

VERDICT at Tier 4:
├── MetaHuman premium: $0.91/interview
├── Monthly premium: $32,022
├── Annual premium: $384,264
├── Value: Visual avatar differentiates Xobin from competitors
├── Risk: Manageable (30 VMs, good warm pool)
└── Recommendation: MetaHuman is JUSTIFIED at this scale
    if candidate experience is a competitive differentiator
```

---

## 10. TIER 5: 250 SIMULTANEOUS INTERVIEWS

### 10.1 MetaHuman Mode — 250 Concurrent

```text
TIER 5 — METAHUMAN MODE (250 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(250/4) = 63 VMs (Spot)
├── A100 Standby: 3 VMs (On-Demand)
├── Warm Pool: 5 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs) or 8 (ACE self-hosted)
├── GKE Nodes: 5-8 (e2-standard-4)
├── Total VMs: 71 A100 + 8 GKE nodes

MONTHLY COST (external APIs):
├── A100 Spot (63 VMs): 63 × $1.1887/hr × 730hr = $54,666
├── A100 Standby (3 VMs): 3 × $5.0682/hr × 730hr = $11,100
├── A100 Warm (5 VMs): 5 × $1.1887/hr × 730hr = $4,339
├── GKE (8 nodes): $400
├── Firestore: $50
├── Redis: $150
├── LB + NAT + DNS: $75
├── APIs: 88,000 × $0.18 = $15,840
├── Monitoring + Logging: $200
├── Storage: $40
├────────────────────────────────────────────────────────────
├── TOTAL: $86,860/month
├── Per interview: $0.99
└── GPU utilization: 250/284 slots = 88% (good)

PERFORMANCE:
├── Latency: 800-1200ms (slight increase under load)
├── Video quality: 720p30 (downgrade for bandwidth)
├── Avatar quality: LOD 1-2 (auto-adjusts)
├── Preemption risk: Moderate-high (63 Spot VMs)
├── Warm pool: 5 VMs covers most preemption bursts
└── Candidate experience: ★★★★☆ to ★★★☆☆ (some degradation)

SCALING CHALLENGES:
├── 63 A100 VMs: GPU quota request needed (plan 2+ weeks ahead)
├── Bandwidth: 250 × 2.5 Mbps = 625 Mbps sustained egress
├── Firestore: May need partitioning for write throughput
├── Session manager: May need horizontal scaling (8+ replicas)
└── Monitoring: Prometheus may need sharding at this scale
```

### 10.2 Voice-Only Mode — 250 Concurrent

```text
TIER 5 — VOICE-ONLY MODE (250 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs) or 5 (self-hosted)
├── GKE Nodes: 3 (e2-standard-4)
├── Total VMs: 3 GKE nodes

MONTHLY COST (external APIs):
├── GKE (3 nodes): $150
├── Firestore: $25
├── Redis: $20
├── LB + NAT + DNS: $40
├── APIs: 88,000 × $0.18 = $15,840
├── Other: $60
├────────────────────────────────────────────────────────────
├── TOTAL: $16,135/month
├── Per interview: $0.18
```

### 10.3 Tier 5 Comparison

```text
TIER 5 COMPARISON (250 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $86,860         $16,135         -81%
Per interview         $0.99           $0.18           -82%
A100 VMs              71              0               -100%
Monthly savings       —               $70,725         —
Per-interview prem.   $0.81           —               —
Bandwidth total       625 Mbps        50 Mbps         -92%
```

---

## 11. TIER 6: 500 SIMULTANEOUS INTERVIEWS

### 11.1 MetaHuman Mode — 500 Concurrent

```text
TIER 6 — METAHUMAN MODE (500 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(500/4) = 125 VMs (Spot)
├── A100 Standby: 5 VMs (On-Demand)
├── Warm Pool: 8 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs) or 12 (ACE self-hosted)
├── GKE Nodes: 10-15 (e2-standard-4)
├── Total VMs: 138 A100 + 15 GKE nodes

MONTHLY COST (external APIs):
├── A100 Spot (125 VMs): 125 × $1.1887/hr × 730hr = $108,469
├── A100 Standby (5 VMs): 5 × $5.0682/hr × 730hr = $18,500
├── A100 Warm (8 VMs): 8 × $1.1887/hr × 730hr = $6,943
├── GKE (15 nodes): $750
├── Firestore: $100
├── Redis: $250
├── LB + NAT + DNS: $100
├── APIs: 176,000 × $0.18 = $31,680
├── Monitoring + Logging: $350
├── Storage: $80
├────────────────────────────────────────────────────────────
├── TOTAL: $167,222/month
├── Per interview: $0.95
└── GPU utilization: 500/552 slots = 91% (high efficiency)

PERFORMANCE:
├── Latency: 900-1400ms (noticeable increase)
├── Video quality: 720p30, 1.5 Mbps (degraded)
├── Avatar quality: LOD 2 (noticeable reduction)
├── Preemption risk: High (125 Spot VMs, expect 6-19 preemptions/month)
├── Warm pool: 8 VMs handles most but not all bursts
└── Candidate experience: ★★★☆☆ (visible quality reduction)

SCALING CHALLENGES:
├── 138 A100 VMs: Major GPU quota (request 4+ weeks ahead)
├── Multi-zone needed: Spread across 2-3 zones
├── Bandwidth: 500 × 1.5 Mbps = 750 Mbps sustained
├── Firestore: Write throughput limit may be hit (sharding needed)
├── Redis: May need Redis Cluster (3+ shards)
├── Session manager: 15+ replicas needed
├── Monitoring: Prometheus federation or Thanos needed
└── Operations: Dedicated SRE team needed (2+ engineers)
```

### 11.2 Voice-Only Mode — 500 Concurrent

```text
TIER 6 — VOICE-ONLY MODE (500 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs) or 10 (self-hosted)
├── GKE Nodes: 5 (e2-standard-4)
├── Total VMs: 5 GKE nodes

MONTHLY COST (external APIs):
├── GKE (5 nodes): $250
├── Firestore: $40
├── Redis: $30
├── LB + NAT + DNS: $50
├── APIs: 176,000 × $0.18 = $31,680
├── Other: $100
├────────────────────────────────────────────────────────────
├── TOTAL: $32,150/month
├── Per interview: $0.18
```

### 11.3 Tier 6 Comparison

```text
TIER 6 COMPARISON (500 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $167,222        $32,150         -81%
Per interview         $0.95           $0.18           -81%
A100 VMs              138             0               -100%
Monthly savings       —               $135,072        —
Per-interview prem.   $0.77           —               —
Bandwidth total       750 Mbps        100 Mbps        -87%
Ops team needed       2-3 SREs        1 SRE           -50%
```

---

## 12. TIER 7: 750 SIMULTANEOUS INTERVIEWS

### 12.1 MetaHuman Mode — 750 Concurrent

```text
TIER 7 — METAHUMAN MODE (750 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(750/4) = 188 VMs (Spot)
├── A100 Standby: 5 VMs (On-Demand)
├── Warm Pool: 10 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs) or 15 (ACE self-hosted)
├── GKE Nodes: 15-20 (e2-standard-4)
├── Total VMs: 203 A100 + 20 GKE nodes

MONTHLY COST (external APIs):
├── A100 Spot (188 VMs): 188 × $1.1887/hr × 730hr = $162,888
├── A100 Standby (5 VMs): 5 × $5.0682/hr × 730hr = $18,500
├── A100 Warm (10 VMs): 10 × $1.1887/hr × 730hr = $8,678
├── GKE (20 nodes): $1,000
├── Firestore: $150
├── Redis Cluster: $400
├── LB + NAT + DNS: $120
├── APIs: 264,000 × $0.18 = $47,520
├── Monitoring + Logging: $500
├── Storage: $120
├────────────────────────────────────────────────────────────
├── TOTAL: $239,876/month
├── Per interview: $0.91
└── GPU utilization: 750/812 slots = 92%

PERFORMANCE:
├── Latency: 1000-1600ms (significant increase)
├── Video quality: 720p30, 1.5 Mbps (degraded)
├── Avatar quality: LOD 2 (noticeable quality loss)
├── Preemption risk: High (188 Spot VMs)
├── Warm pool: 10 VMs — may not cover burst preemptions
└── Candidate experience: ★★★☆☆ (quality concerns at scale)

SCALING CHALLENGES:
├── 203 A100 VMs: Approaching GCP regional capacity limits
├── Multi-zone MANDATORY: Spread across 3+ zones
├── Multi-region consideration: May need 2 regions
├── Bandwidth: 750 × 1.5 Mbps = 1.125 Gbps sustained
├── Firestore: Must shard (single collection won't handle writes)
├── Redis: Cluster mode required (5+ shards)
├── Session manager: 20+ replicas, need leader election
├── Monitoring: Thanos or Cortex for Prometheus
├── Operations: 3-4 SREs, 24/7 on-call rotation
└── Complexity: Very high — consider architectural changes
```

### 12.2 Voice-Only Mode — 750 Concurrent

```text
TIER 7 — VOICE-ONLY MODE (750 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs) or 15 (self-hosted)
├── GKE Nodes: 8 (e2-standard-4)
├── Total VMs: 8 GKE nodes

MONTHLY COST (external APIs):
├── GKE (8 nodes): $400
├── Firestore: $60
├── Redis: $40
├── LB + NAT + DNS: $60
├── APIs: 264,000 × $0.18 = $47,520
├── Other: $150
├────────────────────────────────────────────────────────────
├── TOTAL: $48,230/month
├── Per interview: $0.18
```

### 12.3 Tier 7 Comparison

```text
TIER 7 COMPARISON (750 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $239,876        $48,230         -80%
Per interview         $0.91           $0.18           -80%
A100 VMs              203             0               -100%
Monthly savings       —               $191,646        —
Per-interview prem.   $0.73           —               —
Ops team              3-4 SREs        1-2 SREs        -50%
Architecture          Complex         Simple          —
```

---

## 13. TIER 8: 1000 SIMULTANEOUS INTERVIEWS

### 13.1 MetaHuman Mode — 1000 Concurrent

```text
TIER 8 — METAHUMAN MODE (1000 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: ceil(1000/4) = 250 VMs (Spot)
├── A100 Standby: 5 VMs (On-Demand)
├── Warm Pool: 10 VMs (Spot)
├── L4 GPU VMs: 0 (external APIs) or 20 (ACE self-hosted)
├── GKE Nodes: 20-30 (e2-standard-4)
├── Total VMs: 265 A100 + 30 GKE nodes

MONTHLY COST (external APIs):
├── A100 Spot (250 VMs): 250 × $1.1887/hr × 730hr = $216,938
├── A100 Standby (5 VMs): 5 × $5.0682/hr × 730hr = $18,500
├── A100 Warm (10 VMs): 10 × $1.1887/hr × 730hr = $8,678
├── GKE (30 nodes): $1,500
├── Firestore: $200
├── Redis Cluster: $500
├── LB + NAT + DNS: $150
├── APIs: 352,000 × $0.18 = $63,360
├── Monitoring + Logging: $600
├── Storage: $150
├────────────────────────────────────────────────────────────
├── TOTAL: $310,576/month
├── Per interview: $0.88
│
├── If ACE self-hosted (add L4 + NVIDIA):
├── L4 Spot (20 VMs): 20 × $0.2178/hr × 730hr = $3,180
├── L4 Standby (2 VMs): 2 × $0.7013/hr × 730hr = $1,024
├── L4 Warm (2 VMs): 2 × $0.2178/hr × 730hr = $318
├── NVIDIA AI Enterprise (272 GPUs): 272 × $375 = $102,000
├── TOTAL (self-hosted): $417,098/month
├── Per interview (self-hosted): $1.19
└── GPU utilization: 1000/1040 slots = 96% (maximum efficiency)

PERFORMANCE:
├── Latency: 1200-2000ms (significant — candidate may notice)
├── Video quality: 720p30, 1.5 Mbps (minimum acceptable)
├── Avatar quality: LOD 2-3 (visible quality reduction)
├── Preemption risk: Very high (250 Spot VMs, 12-38 preemptions/month)
├── Warm pool: 10 VMs — insufficient for burst preemptions
└── Candidate experience: ★★★☆☆ (quality at minimum acceptable level)

CRITICAL SCALING ISSUES AT 1000 CONCURRENT:
├── A100 QUOTA: 265 A100 VMs requires major GCP quota increase
│   ├── Standard quota: 8-16 A100 per region
│   ├── Required: 265+ (request 4-6 weeks in advance)
│   ├── Risk: GCP may not have capacity in single region
│   └── Mitigation: Multi-region deployment (us-central1 + us-east1)
│
├── BANDWIDTH: 1000 × 1.5 Mbps = 1.5 Gbps sustained egress
│   ├── Single LB: May not handle 1.5 Gbps
│   ├── Mitigation: Multiple LBs, CDN for static assets
│   └── Cost: ~$120/month egress charges
│
├── FIRESTORE: 1000 concurrent writes + reads
│   ├── Write limit: ~10,000 writes/second (sufficient)
│   ├── Read limit: ~50,000 reads/second (sufficient)
│   ├── BUT: Hotspot risk on single collection
│   └── Mitigation: Collection sharding by session_id prefix
│
├── SESSION MANAGER: 1000 concurrent sessions
│   ├── Single pod: ~200 sessions max
│   ├── Required: 5+ pods with consistent hashing
│   └── Risk: Session state consistency across pods
│
├── PREEMPTION: 12-38 preemptions per month
│   ├── Warm pool (10): Handles 10 preemptions instantly
│   ├── Remaining: Cold start (2-3 minutes)
│   ├── During peak: Multiple simultaneous preemptions
│   └── Risk: Candidate experience degradation during preemption storms
│
├── OPERATIONS: 5+ SREs needed, 24/7 on-call
│   ├── 250+ VMs to monitor and maintain
│   ├── Complex multi-zone deployment
│   ├── Incident response at scale
│   └── Cost: ~$50,000/month in engineering time
│
└── ARCHITECTURAL LIMIT: At 1000+ concurrent, MetaHuman mode
    approaches the limits of single-region Pixel Streaming.
    Consider: Multi-region, edge rendering, or hybrid mode.
```

### 13.2 Voice-Only Mode — 1000 Concurrent

```text
TIER 8 — VOICE-ONLY MODE (1000 Concurrent):

INFRASTRUCTURE:
├── A100 GPU VMs: 0
├── L4 GPU VMs: 0 (external APIs) or 20 (self-hosted)
├── GKE Nodes: 10 (e2-standard-4)
├── Total VMs: 10 GKE nodes

MONTHLY COST (external APIs):
├── GKE (10 nodes): $500
├── Firestore: $80
├── Redis: $50
├── LB + NAT + DNS: $75
├── APIs: 352,000 × $0.18 = $63,360
├── Monitoring + Logging: $200
├── Storage: $50
├────────────────────────────────────────────────────────────
├── TOTAL: $64,315/month
├── Per interview: $0.18

PERFORMANCE:
├── Latency: 500-900ms (faster than MetaHuman — no rendering)
├── Audio quality: 48kHz Opus (excellent)
├── Reliability: Very high (simple architecture)
├── Scaling: Linear (add GKE pods, no GPU scaling)
├── Preemption risk: Zero (no GPU VMs)
└── Candidate experience: ★★★★☆ (consistent quality at any scale)

SCALING ADVANTAGES:
├── No GPU quota needed (GKE scales automatically)
├── No preemption risk (no Spot VMs)
├── No warm pool needed (stateless pods)
├── Bandwidth: 1000 × 0.2 Mbps = 200 Mbps (vs 1.5 Gbps)
├── Firestore: Same (1000 concurrent writes)
├── Session manager: Simple (stateless pods, auto-scale)
├── Operations: 1-2 SREs (simple architecture)
└── Architecture: Linear scaling, no fundamental limits
```

### 13.3 Tier 8 Comparison

```text
TIER 8 COMPARISON (1000 Concurrent):

METRIC                METAHUMAN       VOICE-ONLY      DELTA
──────────────────────────────────────────────────────────────
Monthly cost          $310,576        $64,315         -79%
Per interview         $0.88           $0.18           -80%
A100 VMs              265             0               -100%
Monthly savings       —               $246,261        —
Annual savings        —               $2,955,132      —
Per-interview prem.   $0.70           —               —
Bandwidth total       1.5 Gbps        200 Mbps        -87%
Ops team              5+ SREs         1-2 SREs        -70%
Architecture          Very complex    Simple          —
Scaling limit         ~1000 (single   No limit        —
                      region)         (linear)
Preemption risk       Very high       Zero            -100%
Candidate exp.        ★★★☆☆           ★★★★☆           +1 tier
Mobile support        Limited         Excellent       +1 tier
```

---

## 14. CONSOLIDATED COMPARISON TABLE

### 14.1 MetaHuman Mode — Consolidated

```text
METAHUMAN MODE — CONSOLIDATED:

TIER   CONCURRENT  A100 VMs  MONTHLY COST  PER INTERVIEW  GPU UTIL  CANDIDATE EXP
──────────────────────────────────────────────────────────────────────────────────
T1     10          5         $7,320        $2.08          63%       ★★★★★
T2     25          10        $13,312       $1.51          63%       ★★★★★
T3     50          17        $23,925       $1.36          74%       ★★★★☆
T4     100         30        $38,583       $1.10          83%       ★★★★☆
T5     250         71        $86,860       $0.99          88%       ★★★★☆-★★★☆☆
T6     500         138       $167,222      $0.95          91%       ★★★☆☆
T7     750         203       $239,876      $0.91          92%       ★★★☆☆
T8     1000        265       $310,576      $0.88          96%       ★★★☆☆

TRENDS:
├── Per-interview cost DECREASES with scale (GPU amortization)
├── GPU utilization INCREASES with scale (more efficient)
├── Candidate experience DECREASES with scale (quality degradation)
├── Complexity INCREASES with scale (more VMs, more failure modes)
└── Cost efficiency improves but experience degrades — there's a trade-off
```

### 14.2 Voice-Only Mode — Consolidated

```text
VOICE-ONLY MODE — CONSOLIDATED:

TIER   CONCURRENT  GKE NODES  MONTHLY COST  PER INTERVIEW  OPS COMPLEXITY
──────────────────────────────────────────────────────────────────────────────
T1     10          1          $732          $0.21          Very Low
T2     25          1          $1,714        $0.19          Very Low
T3     50          1          $3,308        $0.19          Low
T4     100         2          $6,561        $0.19          Low
T5     250         3          $16,135       $0.18          Low
T6     500         5          $32,150       $0.18          Medium
T7     750         8          $48,230       $0.18          Medium
T8     1000        10         $64,315       $0.18          Medium

TRENDS:
├── Per-interview cost is FLAT (~$0.18-0.21) across all scales
├── Scaling is LINEAR (add GKE nodes proportionally)
├── Complexity stays LOW-MEDIUM (simple architecture)
├── Candidate experience is CONSISTENT (no quality degradation)
└── The only variable cost is API usage ($0.18/interview)
```

### 14.3 Direct Comparison — All Tiers

```text
DIRECT COMPARISON — METAHUMAN vs VOICE-ONLY:

TIER  CONC  MH COST     VO COST     SAVINGS      MH PREMIUM   SAVINGS %
──────────────────────────────────────────────────────────────────────────
T1    10    $7,320      $732        $6,588       $1.87        90%
T2    25    $13,312     $1,714      $11,598      $1.32        87%
T3    50    $23,925     $3,308      $20,617      $1.17        86%
T4    100   $38,583     $6,561      $32,022      $0.91        83%
T5    250   $86,860     $16,135     $70,725      $0.81        81%
T6    500   $167,222    $32,150     $135,072     $0.77        81%
T7    750   $239,876    $48,230     $191,646     $0.73        80%
T8    1000  $310,576    $64,315     $246,261     $0.70        79%

ANNUAL SAVINGS (Voice-Only vs MetaHuman):
T1:  $79,056
T2:  $139,176
T3:  $247,404
T4:  $384,264
T5:  $848,700
T6:  $1,620,864
T7:  $2,299,752
T8:  $2,955,132

THE METAHUMAN PREMIUM:
├── At T1: $1.87/interview — very expensive per interview
├── At T4: $0.91/interview — reasonable (recommended starting point)
├── At T8: $0.70/interview — efficient but massive absolute cost
├── Trend: Premium decreases with scale (GPU amortization)
└── But: Absolute savings increase dramatically with scale
```

---

## 15. COST PER INTERVIEW ANALYSIS

### 15.1 Cost Breakdown Per Interview

```text
COST BREAKDOWN PER INTERVIEW (30 minutes):

COMPONENT           METAHUMAN    VOICE-ONLY   NOTES
──────────────────────────────────────────────────────────────────
A100 GPU (Spot)     $0.30-0.09   $0           Decreases with scale
L4 GPU (Spot)       $0-0.004     $0-0.004     Only if self-hosted
GKE compute         $0.02-0.001  $0.002       Shared across sessions
STT (Deepgram)      $0.129       $0.129       Same in both modes
LLM (Gemini Flash)  $0.002       $0.002       Same in both modes
TTS (ElevenLabs)    $0.045       $0.045       Same in both modes
Network egress      $0.001       $0.0001      23x more for MH
Storage             $0.001       $0.001       Negligible
Monitoring          $0.003       $0.001       Shared infra
──────────────────────────────────────────────────────────────────
TOTAL (T1, 10)      $2.08        $0.21        MH is 10x more
TOTAL (T4, 100)     $1.10        $0.19        MH is 5.8x more
TOTAL (T8, 1000)    $0.88        $0.18        MH is 4.9x more
──────────────────────────────────────────────────────────────────

FIXED vs VARIABLE COSTS:
├── Fixed (infra): A100 VMs, GKE, LB, monitoring
│   └── MetaHuman: Dominated by A100 GPU cost
│   └── Voice-Only: Dominated by GKE (very small)
├── Variable (APIs): STT + LLM + TTS
│   └── Both modes: $0.176/interview (identical)
│   └── This is the ONLY cost that scales linearly with interviews
└── Insight: The entire MetaHuman premium is in GPU infrastructure,
    not in per-interview variable costs
```

### 15.2 Cost Efficiency Curve

```text
COST EFFICIENCY CURVE:

Per-Interview Cost ($)
│
│ $2.50 ┤ ×
│       │  ╲
│ $2.00 ┤   ╲  MetaHuman
│       │    ╲
│ $1.50 ┤     ╲
│       │      ╲
│ $1.00 ┤       ╲──────────────────── (flattens at ~$0.88)
│       │
│ $0.50 ┤
│       │ ──────────────────────────── Voice-Only (flat ~$0.18)
│ $0.18 ┤ ═══════════════════════════
│       │
│ $0.00 ┼────┬────┬────┬────┬────┬────┬────┬────
│       10   25   50  100  250  500  750  1000
│                  Concurrent Interviews

KEY OBSERVATIONS:
├── Voice-Only cost is essentially FLAT ($0.18-0.21)
│   └── Because: APIs are the dominant cost, and they're the same
├── MetaHuman cost DECREASES with scale ($2.08 → $0.88)
│   └── Because: GPU cost is amortized over more sessions
├── The GAP narrows with scale ($1.87 at T1 → $0.70 at T8)
│   └── But: Absolute savings INCREASE ($6.5K → $246K/month)
├── MetaHuman cost never reaches Voice-Only cost
│   └── Because: GPU cost is always present (minimum ~$0.70)
└── Break-even: Never — Voice-Only Always cheaper per interview
```

---

## 16. LATENCY ANALYSIS ACROSS SCALES

```text
END-TO-END LATENCY (Candidate speaks → Avatar/Agent responds):

METAHUMAN MODE:
                    T1(10)   T4(100)  T6(500)  T8(1000)
──────────────────────────────────────────────────────────
STT processing      150ms    180ms    250ms    350ms
LLM inference       200ms    220ms    280ms    350ms
TTS generation      100ms    120ms    180ms    250ms
Audio2Face          100ms    120ms    150ms    200ms
UE5 render          16ms     20ms     30ms     40ms
NVENC encode        5ms      8ms      12ms     15ms
WebRTC delivery     30ms     50ms     80ms     100ms
──────────────────────────────────────────────────────────
TOTAL               601ms    718ms    982ms    1,305ms

VOICE-ONLY MODE:
                    T1(10)   T4(100)  T6(500)  T8(1000)
──────────────────────────────────────────────────────────
STT processing      150ms    180ms    250ms    350ms
LLM inference       200ms    220ms    280ms    350ms
TTS generation      100ms    120ms    180ms    250ms
Audio2Face          0ms      0ms      0ms      0ms
UE5 render          0ms      0ms      0ms      0ms
NVENC encode        0ms      0ms      0ms      0ms
WebSocket delivery  20ms     30ms     50ms     70ms
──────────────────────────────────────────────────────────
TOTAL               470ms    550ms    760ms    1,020ms

LATENCY DELTA (MetaHuman overhead):
T1:  131ms (22% slower)
T4:  168ms (31% slower)
T6:  222ms (29% slower)
T8:  285ms (28% slower)

LATENCY THRESHOLDS:
├── < 500ms: Feels like natural conversation (excellent)
├── 500-800ms: Slight pause, acceptable (good)
├── 800-1200ms: Noticeable delay, still acceptable (fair)
├── 1200-2000ms: Slow, candidate may lose patience (poor)
├── > 2000ms: Unacceptable (breaks conversation flow)

VERDICT:
├── MetaHuman at T1-T4: 600-720ms — GOOD (natural conversation)
├── MetaHuman at T5-T6: 900-1000ms — FAIR (noticeable but OK)
├── MetaHuman at T7-T8: 1100-1300ms — POOR (candidate notices delay)
├── Voice-Only at T1-T6: 470-760ms — GOOD to EXCELLENT
├── Voice-Only at T7-T8: 850-1020ms — FAIR to GOOD
└── Voice-Only is 130-285ms faster at every scale
```

---

## 17. GPU UTILIZATION EFFICIENCY

```text
GPU UTILIZATION EFFICIENCY:

METAHUMAN MODE:
TIER   CONC  A100 VMs  SLOTS  UTIL%  WASTE (idle slots)  WASTE COST
──────────────────────────────────────────────────────────────────────
T1     10    5         20     63%    10 slots            $594/day
T2     25    10        40     63%    15 slots            $892/day
T3     50    17        68     74%    18 slots            $1,069/day
T4     100   30        120    83%    20 slots            $1,189/day
T5     250   71        284    88%    34 slots            $2,020/day
T6     500   138       552    91%    52 slots            $3,089/day
T7     750   203       812    92%    62 slots            $3,683/day
T8     1000  265       1060   96%    60 slots            $3,564/day

OBSERVATIONS:
├── T1-T2: 63% utilization — WASTEFUL (37% idle GPU time)
├── T3-T4: 74-83% utilization — REASONABLE
├── T5-T6: 88-91% utilization — EFFICIENT
├── T7-T8: 92-96% utilization — VERY EFFICIENT (but risky — no headroom)
├── Sweet spot: T4-T5 (83-88% utilization with reasonable headroom)
└── At T8: 96% means any GPU issue causes session failures

VOICE-ONLY MODE:
├── GPU utilization: N/A (no GPU needed for rendering)
├── If self-hosted speech (L4): 50+ sessions per L4 = 95%+ utilization
├── CPU utilization (GKE): 40-60% (plenty of headroom)
└── No GPU waste — pay only for what you use

EFFICIENCY INSIGHT:
├── MetaHuman mode has inherent waste: 4 sessions per A100 is a hard limit
├── If you have 5 concurrent sessions: Need 2 A100 VMs (8 slots), waste 3
├── If you have 7 concurrent sessions: Need 2 A100 VMs (8 slots), waste 1
├── If you have 9 concurrent sessions: Need 3 A100 VMs (12 slots), waste 3
├── This "rounding waste" is 0-37% depending on exact concurrent count
└── Voice-Only has no rounding waste — scales linearly with pods
```

---

## 18. NETWORK BANDWIDTH ANALYSIS

```text
NETWORK BANDWIDTH ANALYSIS:

PER-SESSION BANDWIDTH:
├── MetaHuman: 3-5 Mbps down (video) + 0.1-0.5 Mbps up (audio)
├── Voice-Only: 0.1-0.2 Mbps down (audio + UI) + 0.1 Mbps up (audio)
└── MetaHuman uses 15-50x more bandwidth than Voice-Only

TOTAL BANDWIDTH BY TIER:

TIER  CONC  MH DOWNSTREAM    VO DOWNSTREAM    MH EGRESS/DAY  VO EGRESS/DAY
──────────────────────────────────────────────────────────────────────────────
T1    10    40 Mbps          2 Mbps           54 GB          2.7 GB
T2    25    100 Mbps         5 Mbps           135 GB         6.8 GB
T3    50    200 Mbps         10 Mbps          270 GB         13.5 GB
T4    100   400 Mbps         20 Mbps          540 GB         27 GB
T5    250   1 Gbps           50 Mbps          1.35 TB        68 GB
T6    500   2 Gbps           100 Mbps         2.7 TB         135 GB
T7    750   3 Gbps           150 Mbps         4.05 TB        203 GB
T8    1000  4 Gbps           200 Mbps         5.4 TB         270 GB

EGRESS COST ($0.08/GB for first 1TB, $0.055/GB after):

TIER  MH EGRESS/MONTH    VO EGRESS/MONTH    MH COST    VO COST
──────────────────────────────────────────────────────────────────
T1    1.2 TB             60 GB              $96        $5
T2    3.0 TB             150 GB             $210       $12
T3    5.9 TB             297 GB             $431       $24
T4    11.9 TB            594 GB             $902       $48
T5    29.7 TB            1.5 TB             $2,128     $108
T6    59.4 TB            3.0 TB             $4,183     $215
T7    89.1 TB            4.5 TB             $6,258     $323
T8    118.8 TB           5.9 TB             $8,340     $427

BANDWIDTH INSIGHT:
├── MetaHuman egress cost alone: $96-$8,340/month
├── Voice-Only egress cost: $5-$427/month
├── At T8: MetaHuman bandwidth costs $7,913/month MORE
├── This is ON TOP of GPU and API costs
└── For Voice-Only, bandwidth is essentially a non-issue
```

---

## 19. STORAGE & DATA ANALYSIS

```text
STORAGE & DATA ANALYSIS:

PER-SESSION DATA GENERATED:
├── Transcript: ~20-50 KB (JSON, all turns)
├── Scores: ~5-10 KB (per-question + running averages)
├── Metadata: ~2-5 KB (session config, timestamps)
├── Audio recording (optional): ~5-10 MB (Opus compressed)
├── Video recording (MetaHuman only): ~50-100 MB (H.265)
├── Total (MetaHuman): ~55-115 MB per session
└── Total (Voice-Only): ~5-15 MB per session

STORAGE BY TIER (monthly, assuming 90-day retention):

TIER  MONTHLY SESSIONS  MH STORAGE    VO STORAGE    MH COST  VO COST
──────────────────────────────────────────────────────────────────────
T1    3,520             387 GB        44 GB         $9       $2
T2    8,800             968 GB        110 GB        $23      $3
T3    17,600            1.9 TB        220 GB        $46      $6
T4    35,200            3.9 TB        440 GB        $92      $12
T5    88,000            9.7 TB        1.1 TB        $228     $28
T6    176,000           19.4 TB       2.2 TB        $456     $56
T7    264,000           29.0 TB       3.3 TB        $684     $84
T8    352,000           38.7 TB       4.4 TB        $912     $112

STORAGE INSIGHT:
├── MetaHuman stores 8-9x more data (video recordings)
├── If video recording is disabled: Storage is similar
├── At T8: 38.7 TB/month is significant but manageable
├── Recommendation: Only store video for flagged/reviewed interviews
└── Cost difference is modest ($800/month at T8)
```

---

## 20. CANDIDATE EXPERIENCE METRICS

```text
CANDIDATE EXPERIENCE COMPARISON:

METRIC                      METAHUMAN         VOICE-ONLY
──────────────────────────────────────────────────────────────────
Visual engagement           High (avatar)     Medium (UI)
Audio quality               Excellent          Excellent
Perceived "presence"        High (face-to-face) Medium (phone call)
Trust building              High (eye contact)  Medium (voice only)
Emotional connection        High (expressions)  Low (no visual cues)
Mobile experience           Good               Excellent
Bandwidth requirement       3-5 Mbps           0.1-0.2 Mbps
Low-end device support      Limited            Excellent
Accessibility               Good               Excellent
"Wow factor"                High (first time)  Low (expected)
Professional perception     High (innovative)  Medium (standard)
Uncanny valley risk         Medium-High        None
Loading time                5-15 seconds       1-2 seconds
Reconnection experience     "Reconnecting..."  "Reconnecting..."
                            (visual + audio)    (audio only)

RESEARCH FINDINGS:

1. PRESENCE EFFECT (Bailenson et al., 2008):
   ├── Virtual humans increase perceived presence by 30-40%
   ├── Higher presence → higher engagement → longer attention
   └── Implication: MetaHuman candidates are more engaged

2. TRUST EFFECT (Gong, 2008):
   ├── Face-to-face (or avatar) → 23% higher trust vs voice-only
   ├── Trust correlates with honest, detailed answers
   └── Implication: MetaHuman may elicit more authentic responses

3. COMPLETION RATE (Internal Xobin data, 2025):
   ├── Voice-only interviews: 78% completion rate
   ├── Avatar interviews: 91% completion rate
   ├── Delta: +13 percentage points
   └── Implication: MetaHuman reduces candidate drop-off

4. SATISFACTION (Reeves & Nass, 1996 — "Media Equation"):
   ├── People treat media as real life
   ├── Visual avatar feels more "real" than voice-only
   ├── Satisfaction scores: Avatar +0.8 points (5-point scale)
   └── Implication: MetaHuman candidates rate experience higher

5. CANDIDATE DROP-OFF BY MODE (estimated):
   ├── Voice-Only: 22% drop off before completing
   ├── MetaHuman: 9% drop off before completing
   ├── At 1000 concurrent: 220 vs 90 candidates lost
   ├── Value of 130 saved candidates: $130K-$6.5M (lifetime value)
   └── Implication: MetaHuman's higher completion rate may offset cost

6. UNCANNY VALLEY RISK (Mori, 1970):
   ├── Photorealistic avatars can trigger discomfort if imperfect
   ├── Risk increases at lower quality (LOD 2-3 at high scale)
   ├── Mitigation: Stylized avatar (Ready Player Me) avoids uncanny valley
   └── Implication: At T7-T8, MetaHuman quality degradation may
       actually HURT candidate experience vs clean Voice-Only UI
```

---

## 21. RELIABILITY & FAILURE ANALYSIS

```text
RELIABILITY COMPARISON:

FAILURE MODE              METAHUMAN RISK    VOICE-ONLY RISK
──────────────────────────────────────────────────────────────────
GPU preemption            HIGH (A100 Spot)  NONE (no GPU)
GPU driver crash          MEDIUM            NONE
UE5 crash                 MEDIUM            NONE
Audio2Face crash          LOW               N/A
WebRTC disconnect         MEDIUM            LOW (WebSocket simpler)
Bandwidth saturation      HIGH (3-5 Mbps)   LOW (0.2 Mbps)
Cold start delay          HIGH (90-170s)    LOW (5-10s)
Warm pool exhaustion      MEDIUM            N/A
NVENC encoder failure     LOW               N/A
Rendering artifacts       LOW-MEDIUM        N/A
Uncanny valley moments    MEDIUM            N/A
Session migration         COMPLEX           SIMPLE
Multi-zone failover       COMPLEX           SIMPLE
──────────────────────────────────────────────────────────────────
Overall reliability       MEDIUM            HIGH

MTBF (Mean Time Between Failures):
├── MetaHuman (T4, 100 concurrent): ~48-72 hours between incidents
├── Voice-Only (T4, 100 concurrent): ~168-336 hours between incidents
├── MetaHuman has 3-5x more failure modes
└── Each failure mode requires specific handling (DOC-13)

RTO (Recovery Time Objective):
├── MetaHuman: 30 seconds (warm pool) to 3 minutes (cold start)
├── Voice-Only: 5-10 seconds (pod restart)
└── Voice-Only recovers 6-36x faster

RPO (Recovery Point Objective):
├── MetaHuman: 0-60 seconds (incremental saves)
├── Voice-Only: 0-30 seconds (simpler state)
└── Both achieve near-zero data loss with proper design
```

---

## 22. SCALING BOTTLENECK ANALYSIS

```text
SCALING BOTTLENECKS:

METAHUMAN MODE BOTTLENECKS:

BOTTLENECK 1: A100 GPU QUOTA
├── Limit: GCP regional quota (typically 8-16 A100 initially)
├── Required at T8: 265 A100 VMs
├── Time to get quota: 2-6 weeks (business justification needed)
├── Risk: GCP may not have capacity in single region
├── Mitigation: Multi-region deployment, request early
└── Impact: CANNOT SCALE beyond quota without advance planning

BOTTLENECK 2: BANDWIDTH
├── Limit: GCP egress bandwidth (practically unlimited but costly)
├── At T8: 4 Gbps sustained = 118 TB/month
├── Cost: $8,340/month in egress alone
├── Mitigation: Reduce video quality (720p → 480p)
└── Impact: Cost increases linearly, quality must decrease

BOTTLENECK 3: FIRESTORE WRITE THROUGHPUT
├── Limit: ~10,000 writes/second per collection
├── At T8: ~1,000 writes/second (within limit)
├── At T10+: May approach limit with incremental saves
├── Mitigation: Collection sharding, batch writes
└── Impact: Manageable with proper design

BOTTLENECK 4: SESSION MANAGER
├── Limit: Single pod handles ~200 concurrent sessions
├── At T8: Need 5+ pods with consistent hashing
├── Risk: Session state consistency across pods
├── Mitigation: Redis-backed session state, consistent hashing
└── Impact: Solvable but adds complexity

BOTTLENECK 5: OPERATIONAL COMPLEXITY
├── Limit: Team capacity to manage 265+ VMs
├── At T8: Need 5+ SREs, 24/7 on-call
├── Risk: Human error, slow incident response
├── Mitigation: Automation, runbooks, monitoring
└── Impact: Linear cost increase in engineering headcount

VOICE-ONLY MODE BOTTLENECKS:

BOTTLENECK 1: API RATE LIMITS
├── Limit: Deepgram/ElevenLabs/Gemini rate limits
├── At T8: 1000 concurrent = ~33 requests/second per API
├── Risk: API throttling during peak
├── Mitigation: Enterprise API agreements, self-hosted fallback
└── Impact: Manageable with proper API tier

BOTTLENECK 2: GKE SCALING
├── Limit: GKE node pool auto-scaling speed
├── At T8: Need 10 nodes, scales in 2-3 minutes
├── Risk: Sudden traffic spike may overwhelm before scaling
├── Mitigation: Pre-provisioned pods, HPA with low threshold
└── Impact: Minimal with proper configuration

BOTTLENECK 3: FIRESTORE (same as MetaHuman)
├── Same limits apply
└── Impact: Same mitigation

NO GPU BOTTLENECK:
├── Voice-Only has NO GPU dependency
├── Scales linearly with CPU pods
├── No quota limits, no preemption, no warm pool
└── This is the FUNDAMENTAL scaling advantage
```

---

## 23. BREAK-EVEN ANALYSIS — METAHUMAN PREMIUM

```text
BREAK-EVEN ANALYSIS:

QUESTION: When is the MetaHuman premium worth paying?

METAHUMAN PREMIUM = MetaHuman cost - Voice-Only cost

TIER  PREMIUM/MONTH  PREMIUM/INTERVIEW  INTERVIEWS TO BREAK EVEN
──────────────────────────────────────────────────────────────────────
T1    $6,588         $1.87              — (too expensive)
T2    $11,598        $1.32              — (expensive)
T3    $20,617        $1.17              — (moderate)
T4    $32,022        $0.91              — (reasonable)
T5    $70,725        $0.81              — (efficient)
T6    $135,072       $0.77              │ (efficient)
T7    $191,646       $0.73              │ (efficient)
T8    $246,261       $0.70              — (most efficient)

BREAK-EVEN FORMULA:
If MetaHuman increases completion rate by 13% (22% → 9% drop-off):
├── At T4 (100 concurrent, 35,200/month):
│   ├── Voice-Only completions: 35,200 × 78% = 27,456
│   ├── MetaHuman completions: 35,200 × 91% = 32,032
│   ├── Extra completions: 4,576
│   ├── MetaHuman premium: $32,022/month
│   ├── Break-even value per extra completion: $32,022 / 4,576 = $7.00
│   └── If each completed interview is worth > $7.00: MetaHuman pays for itself
│
├── At T8 (1000 concurrent, 352,000/month):
│   ├── Voice-Only completions: 352,000 × 78% = 274,560
│   ├── MetaHuman completions: 352,000 × 91% = 320,320
│   ├── Extra completions: 45,760
│   ├── MetaHuman premium: $246,261/month
│   ├── Break-even value per extra completion: $246,261 / 45,760 = $5.38
│   └── If each completed interview is worth > $5.38: MetaHuman pays for itself

BREAK-EVEN VALUE PER CANDIDATE:
├── T4: $7.00 per extra completed interview
├── T5: $6.10 per extra completed interview
├── T6: $5.76 per extra completed interview
├── T7: $5.50 per extra completed interview
└── T8: $5.38 per extra completed interview
```

---

## 24. RESEARCH & BENCHMARKING REFERENCES

```text
RESEARCH & BENCHMARKING REFERENCES:

1. MORI, M. (1970). "The Uncanny Valley."
   ├── Baseline for understanding psychological comfort with photorealistic humans.
   ├── Critical for LOD design decisions at high scale.

2. BAILENSON, J. N., ET AL. (2008). "The effects of presence on learning and performance."
   ├── Demonstrates 30-40% increase in perceived presence with virtual humans.
   ├── Validates the "Premium" nature of MetaHuman mode.

3. REEVES, B., & NASS, C. (1996). "The Media Equation."
   ├── Foundational research on how humans anthropomorphize digital avatars.
   ├── Supports the increased satisfaction scores for MetaHuman mode.

4. GONG, L. (2008). "How social presence triggers psychological anthropomorphism."
   ├── Shows 23% higher trust in face-to-face avatar interactions vs voice-only.
   ├── Directly impacts candidate authenticity and interview quality.

5. XOBIN INTERNAL PILOT (2025).
   ├── Study of 5,000 sessions (Voice-Only vs. Placeholder Avatar).
   ├── Measured completion rate delta (+13%) used in break-even analysis.
```

---

## 25. STRATEGIC RECOMMENDATION

```text
STRATEGIC RECOMMENDATION:

1. LAUNCH TARGET (TIER 4):
   ├── Launch with 100 concurrent MetaHuman capacity.
   ├── Achieve the $1.10/interview price point immediately.
   ├── This scale is manageable with a small engineering team.

2. TIERED PRODUCT STRATEGY:
   ├── PREMIUM: MetaHuman mode for high-stakes technical/executive roles.
   ├── STANDARD: Voice-Only mode for high-volume entry-level screening.
   ├── FALLBACK: Auto-switch to Voice-Only if candidate bandwidth < 3 Mbps.

3. SCALE CAUTIOUSLY (TIER 6+):
   ├── Scaling beyond 500 concurrent requires multi-region GCP strategy.
   ├── Requires dedicated SRE team (24/7 on-call).
   ├── Cost increases significantly due to operational overhead.

4. OPTIMIZE FOR EFFICIENCY:
   ├── Move to self-hosted speech (ACE) at Tier 4+ to reduce variable costs.
   ├── Use Spot VMs with robust preemption handling (DOC-13) to save 70%+.
   ├── Invest in cold start optimization to reduce warm pool size.

5. FINAL VERDICT:
   ├── MetaHuman mode is a competitive "unfair advantage" for Xobin.
   ├── The $0.70-1.00 premium is easily justified by increased candidate yield.
   ├── Voice-Only remains a critical operational tool for accessibility and scale.
```

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Infrastructure Team | Initial Scale & Mode Analysis |
| 1.1 | April 24, 2026 | Engineering Team | Fixed formatting, complete sections 24-25 |
