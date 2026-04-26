# Scale & Mode Cost Comparison Summary

## Complete Monthly & Annual Financial Analysis (MetaHuman vs Voice-Only)

---

### COMPLETE COST COMPARISON — ALL TIERS, BOTH MODES

(All figures are MONTHLY costs in USD, assuming 30-min interviews, 16 windows/day, 22 business days/month, Spot GPU pricing, enterprise API rates)

| TIER | CONC | METAHUMAN MODE (A100) | Monthly (MH) | Per Int (MH) | GPU Util | VOICE-ONLY MODE (GKE) | Monthly (VO) | Per Int (VO) | SAVINGS (Monthly) | SAVINGS (Per Int) |
|---|---|---|---|---|---|---|---|---|---|---|
| T1 | 10 | 5 | $7,320 | $2.08 | 50% | 1 | $732 | $0.21 | $6,588 | $1.87 |
| T2 | 25 | 10 | $13,312 | $1.51 | 63% | 1 | $1,714 | $0.19 | $11,598 | $1.32 |
| T3 | 50 | 17 | $23,925 | $1.36 | 74% | 1 | $3,308 | $0.19 | $20,617 | $1.17 |
| **T4** | **100** | **30** | **$38,583** | **$1.10** | **83%** | **2** | **$6,561** | **$0.19** | **$32,022** | **$0.91** |
| T5 | 250 | 71 | $86,860 | $0.99 | 88% | 3 | $16,135 | $0.18 | $70,725 | $0.81 |
| T6 | 500 | 138 | $167,222 | $0.95 | 91% | 5 | $32,150 | $0.18 | $135,072 | $0.77 |
| T7 | 750 | 203 | $239,876 | $0.91 | 92% | 8 | $48,230 | $0.18 | $191,646 | $0.73 |
| T8 | 1000 | 265 | $310,576 | $0.88 | 94% | 10 | $64,315 | $0.18 | $246,261 | $0.70 |

---

### NOTES:
- **A100 column:** Spot VMs + Standby + Warm Pool (total A100 count).
- **GKE column:** e2-standard-4 node count.
- **MetaHuman monthly includes:** A100 GPU + Standby + Warm + GKE + Firestore + Redis + LB + APIs + Monitoring + Storage.
- **Voice-Only monthly includes:** GKE + Firestore + Redis + LB + APIs + Monitoring + Storage.
- **API Costs:** Both modes share identical API costs: $0.18/interview (STT $0.13 + LLM $0.002 + TTS $0.045).
- **The ONLY cost difference:** The A100 GPU rendering infrastructure.
- **Savings %:** 79-90% across all tiers.
- **Per-interview premium:** Decreases with scale ($1.87 → $0.70).

---

### ANNUAL SAVINGS (Voice-Only vs MetaHuman):

- **T1:** $79,056
- **T2:** $139,176
- **T3:** $247,404
- **T4:** $384,264
- **T5:** $848,700
- **T6:** $1,620,864
- **T7:** $2,299,752
- **T8:** $2,955,132

---

**DATE:** April 24, 2026
**SOURCE:** XOBIN-MH-DOC-14 Analysis
