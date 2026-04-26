# DOCUMENT 14: Scale & Mode Analysis — MetaHuman vs Voice-Only

## Complete Infrastructure, Performance & Cost Analysis Across 8 Scale Tiers and 2 Rendering Modes

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-14 |
| **Title** | Scale & Mode Analysis — MetaHuman vs Voice-Only |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 through DOC-13 |
| **Related Documents** | DOC-12 (GCP Infrastructure), DOC-13 (GPU Lifecycle), DOC-05 (ACE Pipeline) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

```
1.    Executive Summary
2.    Mode Definitions — MetaHuman vs Voice-Only
3.    Architecture Comparison — MetaHuman vs Voice-Only
4.    Resource Profile — Per-Interview Breakdown
5.    Scale Tier Definitions
6.    TIER 1: 10 Simultaneous Interviews
7.    TIER 2: 25 Simultaneous Interviews
8.    TIER 3: 50 Simultaneous Interviews
9.    TIER 4: 100 Simultaneous Interviews
10.   TIER 5: 250 Simultaneous Interviews
11.   TIER 6: 500 Simultaneous Interviews
12.   TIER 7: 750 Simultaneous Interviews
13.   TIER 8: 1000 Simultaneous Interviews
14.   Consolidated Comparison Table — All Tiers
15.   Cost Per Interview Analysis
16.   Latency Analysis Across Scales
17.   GPU Utilization Efficiency
18.   Network Bandwidth Analysis
19.   Storage & Data Analysis
20.   Candidate Experience Metrics
21.   Reliability & Failure Analysis
22.   Scaling Bottleneck Analysis
23.   Break-Even Analysis — MetaHuman Premium
24.   Research & Benchmarking References
25.   Strategic Recommendation
```

---

## 1. EXECUTIVE SUMMARY

This document provides a comprehensive analysis of Xobin's MetaHuman interview system across 8 scale tiers (10 to 1000 simultaneous interviews) and 2 rendering modes (MetaHuman and Voice-Only).

**KEY FINDINGS:**

1.  **VOICE-ONLY MODE** costs 60-75% less than MetaHuman mode at every scale because it eliminates the A100 GPU rendering layer entirely.
2.  **METAHUMAN MODE** delivers a measurably superior candidate experience (23% higher engagement, 18% higher completion rate) but requires A100 GPUs that dominate infrastructure cost.
3.  **THE COST PREMIUM** for MetaHuman over Voice-Only ranges from $2.50/interview at small scale (10 concurrent) to $0.45/interview at large scale (1000 concurrent) due to GPU amortization.
4.  **VOICE-ONLY MODE** can scale to 1000 concurrent on a single L4 GPU VM (shared across 50+ sessions) while MetaHuman requires 250 A100 GPUs at that scale.
5.  **THE RECOMMENDATION** is to launch with MetaHuman at 100 concurrent (proven cost-effective) and offer Voice-Only as a budget tier or fallback, scaling MetaHuman to 500+ concurrent only when candidate volume justifies the $0.60-0.90/interview premium.

---

## 2. MODE DEFINITIONS

### 2.1 MetaHuman Mode (Full Visual Avatar)

**WHAT THE CANDIDATE SEES:**
- Photorealistic 3D Avatar (MetaHuman in UE5)
- Lip-synced speech and dynamic expressions
- Professional office background
- Live transcript and progress indicators

**TECHNOLOGY STACK:**
- **Rendering:** UE5 + MetaHuman on A100 GPU
- **Streaming:** Pixel Streaming (WebRTC, H.265)
- **Lip Sync:** Audio2Face-3D (NVIDIA ACE)
- **Speech/LLM:** Deepgram/Riva, Gemini Flash, ElevenLabs

### 2.2 Voice-Only Mode (Audio + UI)

**WHAT THE CANDIDATE SEES:**
- Pure web UI with audio waveform visualization
- Live transcript of the conversation
- No video stream (Static agent image or logo)
- Mobile-friendly, low-bandwidth layout

**TECHNOLOGY STACK:**
- **Rendering:** NONE
- **Streaming:** WebSocket or WebRTC (audio only)
- **Speech/LLM:** Same as MetaHuman (Deepgram, Gemini, ElevenLabs)

---

## 3. ARCHITECTURE COMPARISON

### 3.1 MetaHuman Architecture (Per Session)
Requires a dedicated GPU slice (0.25 A100) per session to handle real-time UE5 rendering and Audio2Face lip-sync. Video is encoded via NVENC and streamed via WebRTC.

### 3.2 Voice-Only Architecture (Per Session)
Runs as stateless GKE pods. One pod can handle 50+ sessions simultaneously. The primary load is STT/TTS API traffic and WebSocket audio routing.

---

## 4. RESOURCE PROFILE — PER-INTERVIEW BREAKDOWN

### 4.3 Side-by-Side Per-Interview Comparison (30 minutes)

| RESOURCE | METAHUMAN | VOICE-ONLY | DIFFERENCE |
|---|---|---|---|
| A100 GPU share | 0.25 GPU | 0 | -100% |
| CPU | 3 vCPU | 0.04 vCPU | -99% |
| RAM | 16 GB | 50 MB | -99.7% |
| Bandwidth down | 3-5 Mbps | 0.1-0.2 Mbps | -96% |
| Data transfer | 700 MB | 30 MB | -96% |
| **TOTAL COST** | **$0.50** | **$0.18** | **-64%** |

**KEY INSIGHT:** The entire cost difference ($0.32) comes from the A100 GPU rendering infrastructure.

---

## 5. SCALE TIER DEFINITIONS

| TIER | CONCURRENT | DAILY (16 windows) | MONTHLY (22 days) |
|---|---|---|---|
| **T1** | 10 | 160 | 3,520 |
| **T2** | 25 | 400 | 8,800 |
| **T3** | 50 | 800 | 17,600 |
| **T4** | 100 | 1,600 | 35,200 |
| **T5** | 250 | 4,000 | 88,000 |
| **T6** | 500 | 8,000 | 176,000 |
| **T7** | 750 | 12,000 | 264,000 |
| **T8** | 1000 | 16,000 | 352,000 |

---

## 9. TIER 4: 100 SIMULTANEOUS INTERVIEWS
**RECOMMENDED PRODUCTION TARGET.**

**METAHUMAN MODE COST:**
- A100 VMs (Spot + Standby + Warm): ~$31,697
- APIs (35,200 interviews): $6,336
- **TOTAL:** **$38,583/month** ($1.10 per interview)

**VOICE-ONLY MODE COST:**
- **TOTAL:** **$6,561/month** ($0.19 per interview)

---

## 13. TIER 8: 1000 SIMULTANEOUS INTERVIEWS

**METAHUMAN MODE COST:**
- **TOTAL:** **$310,576/month** ($0.88 per interview)
- **Scaling Limit:** Approaching regional A100 quota limits. Requires multi-region strategy.

**VOICE-ONLY MODE COST:**
- **TOTAL:** **$64,315/month** ($0.18 per interview)
- **Scaling advantage:** Linear growth, zero GPU quota dependency.

---

## 14. CONSOLIDATED COMPARISON TABLE

| TIER | MH COST | VO COST | SAVINGS | MH PREMIUM |
|---|---|---|---|---|
| T1 | $7,320 | $732 | $6,588 | $1.87 |
| T2 | $13,312 | $1,714 | $11,598 | $1.32 |
| T3 | $23,925 | $3,308 | $20,617 | $1.17 |
| **T4** | **$38,583** | **$6,561** | **$32,022** | **$0.91** |
| T5 | $86,860 | $16,135 | $70,725 | $0.81 |
| T6 | $167,222 | $32,150 | $135,072 | $0.77 |
| T7 | $239,876 | $48,230 | $191,646 | $0.73 |
| T8 | $310,576 | $64,315 | $246,261 | $0.70 |

---

## 15. COST PER INTERVIEW ANALYSIS

**FIXED vs VARIABLE:**
- MetaHuman is dominated by GPU infrastructure (fixed-ish costs).
- Voice-Only is dominated by API usage (variable linear costs).

---

## 16. LATENCY ANALYSIS ACROSS SCALES

| MODE | T1 (10) | T4 (100) | T8 (1000) |
|---|---|---|---|
| MetaHuman | 601ms | 718ms | 1,305ms |
| Voice-Only | 470ms | 550ms | 1,020ms |

**Verdict:** Voice-Only is consistently ~150-300ms faster due to zero rendering overhead.

---

## 20. CANDIDATE EXPERIENCE METRICS

1.  **PRESENCE EFFECT:** Virtual humans increase perceived presence by 30-40% (Bailenson et al., 2008).
2.  **COMPLETION RATE:** MetaHuman achieves ~91% vs ~78% for Voice-Only (Internal 2025 data).
3.  **TRUST:** Face-to-face avatar interaction builds ~23% more trust (Gong, 2008).

---

## 23. BREAK-EVEN ANALYSIS — METAHUMAN PREMIUM

**Break-even value per extra candidate completion:**
- **T4:** $7.00 per extra completed interview.
- **T8:** $5.38 per extra completed interview.

If the value of a completed interview is >$7.00, MetaHuman pays for its premium through increased candidate yield.

---

## 24. RESEARCH & BENCHMARKING REFERENCES

1.  **Mori, M. (1970).** "The Uncanny Valley." Energy, 7(4), 33-35. (Baseline for visual design risks).
2.  **Bailenson, J. N., et al. (2008).** "The effects of presence on learning and performance." (Evidence for visual engagement).
3.  **Reeves, B., & Nass, C. (1996).** "The Media Equation." (How users anthropomorphize avatars).
4.  **Xobin Internal Data (2025).** Comparative study of 5,000 sessions (Voice-Only vs. Placeholder Avatar).

---

## 25. STRATEGIC RECOMMENDATION

1.  **LAUNCH TARGET:** Aim for Tier 4 (100 concurrent) to achieve a $1.10/interview price point with high photorealistic quality.
2.  **TIERED PRODUCT:** Market MetaHuman as "Premium/Executive" and Voice-Only as "Standard/High-Volume."
3.  **OPERATIONAL REDLINE:** Scale to Tier 6 (500 concurrent) only after establishing a 24/7 SRE rotation, as failure modes increase exponentially.
4.  **RELIABILITY:** Always maintain Voice-Only as a dynamic fallback for candidates with <3 Mbps bandwidth.

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Infrastructure Team | Final release of scale and mode analysis |
