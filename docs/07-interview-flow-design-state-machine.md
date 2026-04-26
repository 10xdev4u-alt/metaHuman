# DOCUMENT 07: Interview Flow Design & State Machine

## Research-Backed Technical Reference for Conversational Interview Architecture in Xobin's MetaHuman System

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-07 |
| **Title** | Interview Flow Design & State Machine |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01, DOC-02, DOC-03, DOC-04, DOC-05, DOC-06 |
| **Related Documents** | DOC-08 (Voice & Persona), DOC-09 (Question Bank), DOC-10 (Scoring) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

1. [What is an Interview Flow — Research-Backed Definition](#1-what-is-an-interview-flow--research-backed-definition)
2. [Interview Science — Research Foundations](#2-interview-science--research-foundations)
3. [State Machine Architecture — Complete Design](#3-state-machine-architecture--complete-design)
4. [State Definitions — Every State Explained](#4-state-definitions--every-state-explained)
5. [State Transitions — Conditions & Triggers](#5-state-transitions--conditions--triggers)
6. [Candidate Journey — End-to-End Experience Map](#6-candidate-journey--end-to-end-experience-map)
7. [Question Selection Engine — Adaptive Logic](#7-question-selection-engine--adaptive-logic)
8. [Difficulty Adaptation — Performance-Based Scaling](#8-difficulty-adaptation--performance-based-scaling)
9. [Follow-Up Question Logic — Probing Depth](#9-follow-up-question-logic--probing-depth)
10. [Turn-Taking Architecture — Who Speaks When](#10-turn-taking-architecture--who-speaks-when)
11. [Time Management — Per-Question & Total Duration](#11-time-management--per-question--total-duration)
12. [Scoring Rubric — Multi-Dimensional Evaluation](#12-scoring-rubric--multi-dimensional-evaluation)
13. [Scoring Pipeline — Real-Time Evaluation Flow](#13-scoring-pipeline--real-time-evaluation-flow)
14. [Interview Types — Technical, Behavioral, Mixed](#14-interview-types--technical-behavioral-mixed)
15. [Multi-Round Interview Design](#15-multi-round-interview-design)
16. [Error Handling & Recovery States](#16-error-handling--recovery-states)
17. [Graceful Degradation — When Things Break](#17-graceful-degradation--when-things-break)
18. [Candidate Experience Design — Psychological Principles](#18-candidate-experience-design--psychological-principles)
19. [Conversation Design — Prompt Engineering for Interviews](#19-conversation-design--prompt-engineering-for-interviews)
20. [Interruption Handling — When Candidate Talks Over Avatar](#20-interruption-handling--when-candidate-talks-over-avatar)
21. [Silence Management — Thinking Time & Prompts](#21-silence-management--thinking-time--prompts)
22. [Emotional Intelligence — Avatar Response to Candidate State](#22-emotional-intelligence--avatar-response-to-candidate-state)
23. [Accessibility & Inclusivity Design](#23-accessibility--inclusivity-design)
24. [Analytics Instrumentation — What to Measure](#24-analytics-instrumentation--what-to-measure)
25. [A/B Testing Framework — Interview Flow Experiments](#25-ab-testing-framework--interview-flow-experiments)
26. [State Machine Implementation Reference](#26-state-machine-implementation-reference)
27. [Interview Flow Variants — By Role Type](#27-interview-flow-variants--by-role-type)
28. [Edge Cases & Corner Scenarios](#28-edge-cases--corner-scenarios)
29. [Quality Assurance — Testing the Interview Flow](#29-quality-assurance--testing-the-interview-flow)
30. [Recommendation for Xobin](#30-recommendation-for-xobin)

---

## 1. WHAT IS AN INTERVIEW FLOW — RESEARCH-BACKED DEFINITION

### 1.1 Formal Definition
An interview flow is a **structured, state-driven conversational protocol** that governs the complete lifecycle of an AI-conducted interview. It is the behavioral blueprint that transforms a generic conversational AI into a purpose-built assessment instrument.

### 1.2 Research Foundations
- **Structured Interviews (Schmidt & Hunter, 1998):** 2× more predictive of job performance than unstructured ones.
- **Interview Anxiety (McCarthy & Goffin, 2004):** Warm interviewers reduce anxiety by 25%.
- **Probing Depth (Campion et al., 1997):** Systematic follow-ups improve validity by 15-20%.
- **Turn-Taking (Skantze, 2021):** Optimal endpoint threshold is 300-700ms.

---

## 3. STATE MACHINE ARCHITECTURE — COMPLETE DESIGN

### 3.1 Overview
The interview is implemented as a **Finite State Machine (FSM)** with 14 primary and 4 error states.

```text
CREATED → WAITING → CONNECTING → WARMUP
  ↓
QUESTION_DELIVERY ↔ LISTENING ↔ EVALUATING
  ↓
FOLLOWUP / TRANSITION / TIMEOUT
  ↓
WRAPUP → COMPLETED
```

---

## 4. STATE DEFINITIONS — EVERY STATE EXPLAINED

### 4.4 WARMUP
- **Purpose:** Greet candidate, establish rapport, set format expectations.
- **Action:** Avatar delivers intro, format overview, and readiness check.
- **Emotion:** Warm, welcoming.

### 4.6 LISTENING
- **Purpose:** Capture spoken response via STT.
- **Endpointing:** 500ms silence threshold with context-aware logic.
- **Interruption:** Immediate TTS stop (<100ms) if candidate speaks.

### 4.7 EVALUATING
- **Purpose:** Score response on 4 dimensions (0-5).
- **Latency:** <2s; inject filler phrase ("Let me think...") if exceeded.

---

## 7. QUESTION SELECTION ENGINE — ADAPTIVE LOGIC

Questions are selected from a bank based on Role, Difficulty (1-5), and Category.
- **Adaptive Rule:** Recalculate target difficulty every 3 questions.
- **Buffer:** Maintain candidate "flow state" (Csikszentmihalyi, 1990).

---

## 10. TURN-TAKING ARCHITECTURE — WHO SPEAKS WHEN

1. **Candidate Priority:** STOP avatar immediately if candidate talks.
2. **500ms Silence:** Threshold for end-of-turn detection.
3. **Acknowledgment:** Always acknowledge ("I see", "Good point") before the next question.

---

## 12. SCORING RUBRIC — MULTI-DIMENSIONAL EVALUATION

### 12.1 Dimensions (0-5 scale)
- **Technical Accuracy:** Correctness and completeness.
- **Communication Clarity:** Structure and articulation.
- **Problem-Solving:** Logical reasoning and systematic approach.
- **Depth of Knowledge:** Understanding of edge cases and "why."

---

## 16. ERROR HANDLING & RECOVERY STATES

- **Critical:** Abort and notify if GPU/WebRTC fails permanently.
- **Recoverable:** 3 retries for STT/TTS/LLM timeouts.
- **Degraded:** Switch to audio-only if Pixel Streaming bitrate drops critically.

---

## 21. SILENCE MANAGEMENT — THINKING TIME & PROMPTS

- **30s:** Subtle nod.
- **60s:** "Take your time."
- **120s:** "Would you like me to rephrase?"
- **180s:** Auto-skip question gracefully.

---

## 28. EDGE CASES & CORNER SCORING SCENARIOS

- **EC1 (Language):** Prompt for English if non-English detected.
- **EC3 (AI Query):** Admit to being AI-powered but focused on assessment.
- **EC4 (Hostility):** Maintain professional calm; abort if persistent.

---

## 30. RECOMMENDATION FOR XOBIN

1. **Deterministic FSM:** Use a persistent Firestore-backed state machine.
2. **Peak-End Rule:** Focus on a warm greeting and genuine farewell.
3. **Structured Scoring:** Use behavioral anchors for all 4 dimensions.
4. **Graceful Degradation:** Never hard-crash; always offer an audio-only or text-only fallback.
