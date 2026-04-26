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
| **Next Review** | May 22, 2026 |

---

## 1. VARIANT B DEFINITION & SCOPE

### 1.1 What is Variant B?
Variant B replaces **all external speech APIs** with self-hosted models running on GCP GPU VMs. The only external API call remaining is the **LLM (Gemini Flash)**.

### 1.2 Why Variant B?
- **Cost:** Eliminates massive monthly STT/TTS API fees.
- **Privacy:** Candidate audio never leaves GCP infrastructure.
- **Control:** Full ownership of model versions, quality, and latency.
- **Scale:** Cost per interview drops as utilization increases (fixed GPU cost).

---

## 2. VARIANT A vs B — WHAT CHANGES

### 2.1 Delta Map
- **Removed:** Deepgram API, ElevenLabs API, Azure TTS API, External STT/TTS Proxies.
- **Added:** GPU Pool 1 (L4 VMs), Faster-Whisper Server, Kokoro-82M Server, Silero VAD, Model Registry, DCGM Monitoring.

### 2.2 Latency Comparison
Variant B is typically **~320ms faster** than Variant A due to local inference (no API round-trip) and Kokoro's optimized synthesis.

---

## 3. ARCHITECTURE OVERVIEW

### 3.1 Dual-Pool GPU Design
- **GPU Pool 1 (Speech):** L4 GPUs (24GB) for Whisper INT8 and Kokoro.
- **GPU Pool 2 (Rendering):** A100 GPUs (80GB) for UE5 MetaHuman, Audio2Face, and Pixel Streaming.

### 3.2 High-Level Diagram
```mermaid
graph TD
    Candidate[Candidate Browser] <-->|WebRTC/WS| Gateway[GKE WebSocket Gateway]
    Gateway <-->|Local| Whisper[L4: Faster-Whisper]
    Gateway <-->|Local| Kokoro[L4: Kokoro-82M]
    Gateway <-->|External| Gemini[Gemini Flash LLM]
    Kokoro -->|Audio Bytes| A2F[A100: Audio2Face]
    A2F -->|Blendshapes| UE5[A100: UE5 MetaHuman]
    UE5 -->|Pixel Streaming| Candidate
```

---

## 4. SELF-HOSTED STT: FASTER-WHISPER

### 4.1 Specifications
- **Model:** `large-v3-turbo` (INT8 quantized).
- **Inference Time:** ~300ms for 5s chunk.
- **VRAM:** ~3GB (INT8).
- **Concurrency:** 25 users per L4 GPU.

### 4.2 Implementation Snippet
```python
# Route audio to local Faster-Whisper
async def forward_to_stt(session_id: str, audio_chunk: bytes):
    async with aiohttp.ClientSession() as session:
        async with session.post(
            f"http://whisper-server.xobin.svc.cluster.local/v1/transcribe",
            data=audio_chunk,
            headers={"X-Session-ID": session_id}
        ) as resp:
            return await resp.json()
```

---

## 5. SELF-HOSTED TTS: KOKORO-82M

### 5.1 Specifications
- **Parameters:** 82 Million.
- **Latency:** <150ms.
- **VRAM:** ~1.5GB.
- **Default Voice:** `af_heart` (Warm/Professional).

---

## 6. GPU RESOURCE ALLOCATION (Pool 1 - L4)

| Component | VRAM Usage |
|---|---|
| Faster-Whisper INT8 | 3.0 GB |
| Kokoro-82M | 1.5 GB |
| Per-stream buffers (25) | 4.0 GB |
| OS/Docker Overhead | 1.5 GB |
| **Free Buffer** | **14.0 GB** |

---

## 7. PREEMPTION HANDLING (Spot VMs)

Firestore is used for session persistence. If a Spot VM receives a preemption notice:
1. `preemption-handler` detects notice via Metadata API.
2. Active session states are flushed to Firestore.
3. MIG replaces the instance; LB redirects candidates.
4. Interview resumes from last checkpoint (<10s loss).

---

## 8. COST MODEL (Variant B)

| Volume | Monthly Cost | Cost/Interview |
|---|---|---|
| 5,000 (Pilot) | $6,500 | $1.30 |
| 35,200 (Full) | $11,651 | **$0.33** |

*Savings: Up to 93% compared to high-end external API options (ElevenLabs).*

---

## 9. MONITORING & OBSERVABILITY

- **DCGM Exporter:** Tracks GPU temperature, utilization, and VRAM.
- **Whisper/Kokoro Metrics:** Inference time p95, WER (Word Error Rate), and MOS (Mean Opinion Score).
- **Circuit Breaker:** Automatic fallback to Variant A APIs if local services fail.

---

## 10. REVISION HISTORY

| Version | Date | Changes |
|---|---|---|
| 1.0 | April 22, 2026 | Initial Architecture for Variant B |
