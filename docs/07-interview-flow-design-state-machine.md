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

```
1.    What is an Interview Flow — Research-Backed Definition
2.    Interview Science — Research Foundations
3.    State Machine Architecture — Complete Design
4.    State Definitions — Every State Explained
5.    State Transitions — Conditions & Triggers
6.    Candidate Journey — End-to-End Experience Map
7.    Question Selection Engine — Adaptive Logic
8.    Difficulty Adaptation — Performance-Based Scaling
9.    Follow-Up Question Logic — Probing Depth
10.   Turn-Taking Architecture — Who Speaks When
11.   Time Management — Per-Question & Total Duration
12.   Scoring Rubric — Multi-Dimensional Evaluation
13.   Scoring Pipeline — Real-Time Evaluation Flow
14.   Interview Types — Technical, Behavioral, Mixed
15.   Multi-Round Interview Design
16.   Error Handling & Recovery States
17.   Graceful Degradation — When Things Break
18.   Candidate Experience Design — Psychological Principles
19.   Conversation Design — Prompt Engineering for Interviews
20.   Interruption Handling — When Candidate Talks Over Avatar
21.   Silence Management — Thinking Time & Prompts
22.   Emotional Intelligence — Avatar Response to Candidate State
23.   Accessibility & Inclusivity Design
24.   Analytics Instrumentation — What to Measure
25.   A/B Testing Framework — Interview Flow Experiments
26.   State Machine Implementation Reference
27.   Interview Flow Variants — By Role Type
28.   Edge Cases & Corner Scenarios
29.   Quality Assurance — Testing the Interview Flow
30.   Recommendation for Xobin
```

---

## 1. WHAT IS AN INTERVIEW FLOW — RESEARCH-BACKED DEFINITION

### 1.1 Formal Definition

An interview flow is a **structured, state-driven conversational protocol** that governs the complete lifecycle of an AI-conducted interview — from candidate greeting through question delivery, response evaluation, adaptive follow-up, scoring, and farewell. It is the **behavioral blueprint** that transforms a generic conversational AI into a purpose-built assessment instrument.

The interview flow encompasses five core dimensions:

1. **Temporal structure** — how time is allocated across questions, pauses, and transitions
2. **Conversational structure** — who speaks when, how turns are managed, how interruptions are handled
3. **Adaptive structure** — how difficulty adjusts based on candidate performance in real-time
4. **Evaluative structure** — how responses are scored, when scoring happens, what dimensions are measured
5. **Emotional structure** — how the avatar's tone, expression, and pacing adapt to maintain candidate comfort and engagement

### 1.2 Why Interview Flow Design Matters

Research in industrial-organizational psychology consistently demonstrates that **structured interviews are 2× more predictive of job performance** than unstructured interviews (Schmidt & Hunter, 1998; Huffcutt & Arthur, 1994). The structure itself — consistent questions, standardized scoring, controlled flow — is what produces reliable, valid assessments.

For AI-conducted interviews, flow design is even more critical because:

- **The AI has no social intuition** — it cannot read a room, sense tension, or improvise naturally the way a skilled human interviewer can. Every behavior must be explicitly designed into the state machine.
- **Candidate experience is entirely flow-dependent** — without warm body language or genuine human rapport, the flow design IS the experience. A poorly designed flow feels robotic; a well-designed flow feels supportive.
- **Scoring validity depends on consistency** — if the flow varies between candidates (different question order, different follow-up depth, different time pressure), scores become incomparable.

### 1.3 Research Foundations

| Research Area | Key Finding | Relevance to Xobin |
|---|---|---|
| **Structured Interviews** (Schmidt & Hunter, 1998) | Structured interviews have 0.51 validity coefficient for predicting job performance (vs 0.38 for unstructured) | Xobin's AI interviews MUST be structured for legal defensibility and predictive validity |
| **Interview Anxiety** (McCarthy & Goffin, 2004) | Interview anxiety reduces performance by 0.2-0.4 SD; warm interviewers reduce anxiety by 25% | Avatar warmth and flow design directly impact candidate performance and fairness |
| **Question-Order Effects** (Maurer et al., 2003) | Primacy and recency effects distort interviewer ratings; consistent ordering mitigates | AI must use consistent question ordering within categories, with randomized category order |
| **Probing Depth** (Campion et al., 1997) | Follow-up probes improve assessment validity by 15-20% when responses are vague | AI must have systematic follow-up logic, not just move to next question |
| **Time Pressure** (Arvey et al., 1990) | Excessive time pressure reduces response quality and increases adverse impact | AI must provide generous time limits and never rush candidates |
| **Conversational AI Turn-Taking** (Skantze, 2021) | Optimal pause threshold for detecting end-of-turn is 300-700ms; shorter feels interruptive, longer feels awkward | Xobin's VAD must use ~500ms silence threshold with intelligent endpointing |
| **Digital Human Interaction** (TUMSphere, 2024) | SUS 76.4 with MetaHuman NPCs; users valued "being heard" and "remembering context" | Flow must include acknowledgment, context carryover, and active listening cues |

---

## 2. INTERVIEW SCIENCE — RESEARCH FOUNDATIONS

### 2.1 Structured Interview Taxonomy

Industrial-organizational psychology classifies interviews along two dimensions: **structure** (how standardized) and **content** (what is assessed). Xobin's AI interview sits in the **structured** category by design.

```
INTERVIEW TAXONOMY:

                        Content
                ┌─────────────────────────┐
                │  Situational  │ Behavioral│
                │  ("What would │ ("Tell me │
                │   you do if..")│ about a  │
                │               │ time when")│
────────────────┼───────────────┼───────────┤
High            │  BEST FOR:    │ BEST FOR: │
Structure       │  Problem-     │ Past      │
(Standardized   │  solving,     │ performance│
questions +     │  judgment,    │ prediction,│
rubric)         │  creativity   │ competency │
                │               │ validation │
                │  XOBIN USE:   │ XOBIN USE:│
                │  Technical    │ Behavioral │
                │  questions    │ questions  │
────────────────┼───────────────┼───────────┤
Low             │  Not          │ Not       │
Structure       │  recommended  │ recommended│
(Open-ended,    │  (low         │ (low      │
unstructured)   │  validity)    │ validity) │
                └───────────────┴───────────┘

XOBIN INTERVIEW = High Structure + Mixed Content
(Technical situational + Behavioral + Knowledge-based)
```

### 2.2 Key Principles from Interview Science

```
PRINCIPLES FOR XOBIN'S AI INTERVIEW FLOW:

1. STANDARDIZATION
   ├── Same core questions for all candidates (same role)
   ├── Same scoring rubric applied consistently
   ├── Same time limits per question category
   ├── Same follow-up probe structure
   └── Research basis: Schmidt & Hunter (1998) — structured
       interviews 2× more predictive than unstructured

2. BEHAVIORAL ANCHORING
   ├── Score each dimension against specific behavioral examples
   ├── 5-point scale with anchored descriptions (not just numbers)
   ├── Multiple raters (in AI: multiple evaluation passes)
   └── Research basis: Campion et al. (1997) — anchored rubrics
       improve inter-rater reliability by 30%

3. CANDIDATE WARMTH
   ├── Warm greeting reduces interview anxiety by 25%
   ├── Active listening cues ("I see", "That's interesting")
   ├── Encouraging tone for struggling candidates
   ├── Never dismissive or condescending
   └── Research basis: McCarthy & Goffin (2004) — interviewer
       warmth significantly impacts candidate performance

4. PROBING FOR DEPTH
   ├── Accept initial response, then probe deeper
   ├── Maximum 2 follow-ups per question (diminishing returns)
   ├── Follow-up should target: specifics, reasoning, alternatives
   └── Research basis: Campion et al. (1997) — probing improves
       validity by 15-20%

5. ADEQUATE TIME
   ├── Never rush candidates
   ├── Allow 120+ seconds for complex technical questions
   ├── Allow 60+ seconds for behavioral questions
   ├── Silence is OK — candidates are thinking
   └── Research basis: Arvey et al. (1990) — time pressure
       increases adverse impact and reduces fairness

6. CONSISTENT ENDING
   ├── Always end with same farewell sequence
   ├── Always allow candidate to ask questions
   ├── Always provide clear next-steps information
   └── Research basis: Maurer et al. (2003) — recency effects
       mean the ending disproportionately shapes overall impression
```

---

## 3. STATE MACHINE ARCHITECTURE — COMPLETE DESIGN

### 3.1 State Machine Overview

The interview flow is implemented as a **finite state machine (FSM)** where each state represents a distinct phase of the interview, and transitions are triggered by specific conditions (candidate actions, time events, system events).

```
INTERVIEW STATE MACHINE — COMPLETE OVERVIEW:

┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────┐   │
│  │ CREATED  │───►│ WAITING  │───►│ CONNECTING           │   │
│  │          │    │          │    │                      │   │
│  │ Session  │    │ Candidate│    │ WebRTC setup         │   │
│  │ initialized│  │ in lobby │    │ Audio calibration    │   │
│  └──────────┘    └──────────┘    └──────────┬───────────┘   │
│                                              │                │
│                                              ▼                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                    WARMUP                              │    │
│  │  Greeting → Avatar intro → Interview overview →       │    │
│  │  Technical check → "Let's begin"                       │    │
│  └──────────────────────────┬───────────────────────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              QUESTION DELIVERY                         │    │
│  │  Select question → Deliver via TTS → Wait for         │    │
│  │  response → Start timer                                │    │
│  └──────────────────────────┬───────────────────────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              LISTENING                                │    │
│  │  Capture audio → STT → Detect end-of-turn →          │    │
│  │  Handle silence / interruption                         │    │
│  └──────────────────────────┬───────────────────────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              EVALUATING                               │    │
│  │  Score response → Decide: follow-up or next →         │    │
│  │  Update running scores                                 │    │
│  └──────────────────────────┬───────────────────────────┘    │
│                              │                                │
│                  ┌───────────┼───────────┐                    │
│                  │           │           │                    │
│                  ▼           ▼           ▼                    │
│  ┌───────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │ FOLLOWUP  │ │TRANSITION│ │TIMEOUT   │ │ INTERVIEWEE  │  │
│  │           │ │          │ │          │ │              │  │
│  │ Probe     │ │ Brief    │ │ Gentle   │ │              │  │
│  │ deeper    │ │ ack +    │ │ nudge +  │ │ Candidate    │  │
│  │           │ │ next Q   │ │ continue │ │ asks Qs      │  │
│  └─────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘  │
│        │             │            │               │           │
│        └─────────────┴────────────┴───────────────┘           │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              WRAPUP                                    │    │
│  │  Final acknowledgment → Candidate questions →          │    │
│  │  Next steps → Farewell                                 │    │
│  └──────────────────────────┬───────────────────────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              COMPLETED                                │    │
│  │  Generate report → Release resources → Callback        │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ERROR STATES (accessible from any state):                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │RECONNECT │  │DEGRADED  │  │ABORTED   │  │EXPIRED   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 State Machine Properties

```
STATE MACHINE PROPERTIES:

States:           14 primary + 4 error = 18 total
Transitions:      32 defined transitions
Entry state:      CREATED
Terminal states:  COMPLETED, ABORTED, EXPIRED
Error states:     RECONNECT, DEGRADED, ABORTED, EXPIRED
Deterministic:    Yes (each state + trigger → exactly one next state)
Persistent:       Yes (state saved to Firestore, recoverable on crash)
Auditable:        Yes (every transition logged with timestamp + trigger)
```

---

## 4. STATE DEFINITIONS — EVERY STATE EXPLAINED

### 4.1 CREATED

```
STATE: CREATED
PURPOSE: Initial state when interview session is instantiated
ENTRY: API call to create interview session
DURATION: Instantaneous (transitions immediately)
ACTIONS:
  ├── Validate candidate credentials
  ├── Load interview configuration (role, question bank, duration)
  ├── Allocate session ID
  ├── Initialize Firestore document
  └── Pre-fetch first question from question bank
EXIT → WAITING (always, immediately)
DATA:
  ├── session_id: UUID
  ├── candidate_id: reference
  ├── role_id: reference
  ├── config: {duration: 30, type: "technical", difficulty: "adaptive"}
  └── created_at: timestamp
```

### 4.2 WAITING

```
STATE: WAITING
PURPOSE: Candidate is in the lobby, preparing to start
ENTRY: Session created successfully
DURATION: 0-300 seconds (candidate-controlled)
ACTIONS:
  ├── Display lobby UI (avatar visible, not speaking)
  ├── Show interview instructions
  ├── Show estimated duration
  ├── Show "Start Interview" button
  └── Background: Warm up GPU VM (pre-allocate MetaHuman instance)
EXIT → CONNECTING (candidate clicks "Start")
EXIT → EXPIRED (candidate doesn't start within 5 minutes)
DATA:
  ├── wait_start: timestamp
  └── lobby_instructions: rendered
```

### 4.3 CONNECTING

```
STATE: CONNECTING
PURPOSE: Establishing WebRTC connection and calibrating audio
ENTRY: Candidate clicks "Start Interview"
DURATION: 5-30 seconds
ACTIONS:
  ├── Establish WebRTC connection to GPU VM
  ├── Start Pixel Streaming session
  ├── Calibrate microphone (detect input level)
  ├── Run audio echo test (play tone, verify capture)
  ├── Test network quality (latency, jitter, packet loss)
  ├── Initialize Convai/ACE session on backend
  └── Load MetaHuman into initial pose
EXIT → WARMUP (connection stable, audio OK)
EXIT → RECONNECT (connection failed, retry)
EXIT → DEGRADED (audio OK but network poor — proceed with warning)
DATA:
  ├── webrtc_stats: {latency, jitter, packet_loss}
  ├── audio_level: dB
  ├── connection_quality: "good" | "degraded" | "poor"
  └── gpu_vm_id: reference
```

### 4.4 WARMUP

```
STATE: WARMUP
PURPOSE: Greet candidate, establish rapport, set expectations
ENTRY: WebRTC connected, audio calibrated
DURATION: 30-90 seconds (avatar-controlled, not timed)
ACTIONS:
  ├── Avatar speaks greeting (TTS + lip sync + expression)
  │   "Hello! Welcome to your interview with Xobin.
  │    I'm Alex, and I'll be your interviewer today."
  ├── Avatar introduces interview format
  │   "This interview will take about 30 minutes.
  │    We'll cover some technical and behavioral questions.
  │    There are no trick questions — just be yourself."
  ├── Avatar sets interaction expectations
  │   "I'll ask one question at a time. Take your time
  │    to think before answering. If you need me to
  │    repeat or clarify anything, just say so."
  ├── Avatar asks readiness check
  │   "Are you ready to begin?"
  ├── Candidate responds (STT captures "yes", "ready", "let's go")
  └── Avatar confirms
      "Great, let's start."
EXIT → QUESTION_DELIVERY (candidate confirms readiness)
EXIT → TIMEOUT (candidate doesn't respond within 30s — repeat readiness check)
EXIT → FOLLOWUP (candidate asks a question before starting)
DATA:
  ├── greeting_delivered: true
  ├── candidate_ready: true/false
  └── warmup_duration: seconds
EMOTION: warm, welcoming (Audio2Face: slight smile, open expression)
```

### 4.5 QUESTION_DELIVERY

```
STATE: QUESTION_DELIVERY
PURPOSE: Select and deliver the next interview question
ENTRY: Previous question evaluated, or warmup complete
DURATION: 5-15 seconds (avatar speech time)
ACTIONS:
  ├── Question Selection Engine picks next question
  │   ├── If first question: Select from "opening" category
  │   ├── If mid-interview: Select based on adaptive logic
  │   ├── If final questions: Select from "closing" category
  │   └── Apply randomization within difficulty tier
  ├── Avatar delivers question via TTS + lip sync
  │   ├── Pre-question transition: Brief acknowledgment of previous answer
  │   │   "Thank you for that answer." / "Good, I see."
  │   │   OR for first question: "Let's start with..."
  │   ├── Question text: As defined in question bank
  │   └── Post-question cue: Subtle visual indicator (avatar leans slightly forward)
  ├── Start question timer
  ├── Switch to LISTENING state
  └── Display subtle UI indicator (candidate's turn)
EXIT → LISTENING (question delivered, awaiting response)
DATA:
  ├── question_id: reference
  ├── question_text: string
  ├── question_category: "technical" | "behavioral" | "situational"
  ├── question_difficulty: 1-5
  ├── question_number: N of total
  └── delivery_timestamp: timestamp
EMOTION: neutral → curious (for technical) or warm (for behavioral)
```

### 4.6 LISTENING

```
STATE: LISTENING
PURPOSE: Capture and process candidate's spoken response
ENTRY: QUESTION_DELIVERY
DURATION: 10-300 seconds (candidate-controlled, max per question type)
ACTIONS:
  ├── Capture audio via WebRTC → STT pipeline
  ├── Display interim transcript in UI (real-time)
  ├── Monitor for end-of-turn:
  │   ├── Silence > 500ms after speech → likely end of turn
  │   ├── Silence > 500ms BUT within first 2 seconds of answer
  │   │   → Candidate may be thinking, don't endpoint yet
  │   └── LLM-based endpointing: Does the response sound complete?
  ├── Monitor for silence (no speech at all):
  │   ├── 30 seconds: Subtle visual cue (avatar nods encouragingly)
  │   ├── 60 seconds: Avatar prompts "Take your time."
  │   ├── 120 seconds: Avatar prompts "Would you like me to rephrase?"
  │   └── 180 seconds: Avatar prompts "We can skip this one if you'd like."
  ├── Monitor for interruption (candidate starts speaking while avatar speaks):
  │   └── Stop avatar TTS immediately → Listen to candidate
  ├── Monitor for clarification request:
  │   └── If STT detects "can you repeat" / "what do you mean" → CLARIFICATION
  └── On end-of-turn detected → EVALUATING
EXIT → EVALUATING (candidate finished speaking)
EXIT → TIMEOUT (max time exceeded)
EXIT → CLARIFICATION (candidate asked for clarification)
EXIT → FOLLOWUP (candidate asks a question mid-answer)
DATA:
  ├── transcript_full: string (final)
  ├── transcript_interim: string (real-time)
  ├── speech_duration: seconds
  ├── silence_duration: seconds (after speech)
  ├── word_count: number
  ├── confidence: float (STT confidence)
  └── interruptions: count
EMOTION: attentive, encouraging (Audio2Face: slight nod, engaged expression)
```

### 4.7 EVALUATING

```
STATE: EVALUATING
PURPOSE: Score the candidate's response and decide next action
ENTRY: Candidate finished speaking (end-of-turn detected)
DURATION: 200-2000ms (LLM processing time)
ACTIONS:
  ├── Send transcript to LLM with evaluation prompt
  │   ├── System prompt includes: scoring rubric, question context,
  │   │   conversation history, difficulty level
  │   ├── LLM returns: scores + feedback + next_action + emotion
  │   └── Parallel: If LLM takes >2s, inject filler phrase
  ├── Parse LLM response:
  │   ├── Scores: {technical: 0-5, communication: 0-5, problem_solving: 0-5, depth: 0-5}
  │   ├── Next action: "followup" | "next_question" | "farewell"
  │   ├── Emotion: "warm" | "encouraging" | "curious" | "thinking" | "serious"
  │   └── Follow-up question (if next_action = "followup")
  ├── Store scores in session state
  ├── Calculate running totals and difficulty adjustment
  └── Transition based on next_action
EXIT → FOLLOWUP (LLM decided to probe deeper)
EXIT → TRANSITION (LLM decided to move to next question)
EXIT → WRAPUP (all questions covered or time expired)
DATA:
  ├── scores: {technical: N, communication: N, problem_solving: N, depth: N}
  ├── overall_score: weighted average
  ├── next_action: string
  ├── emotion: string
  ├── followup_question: string (if applicable)
  ├── evaluation_latency: ms
  └── filler_injected: true/false
```

### 4.8 FOLLOWUP

```
STATE: FOLLOWUP
PURPOSE: Probe deeper into candidate's response with a follow-up question
ENTRY: Evaluation determined follow-up needed
DURATION: 5-15 seconds (avatar speech) + LISTENING duration
ACTIONS:
  ├── Avatar delivers follow-up question
  │   ├── Transition: "Can you tell me more about..." / "Why did you choose that approach?"
  │   ├── Follow-up targets one of:
  │   │   ├── Specificity: "Can you give a specific example?"
  │   │   ├── Reasoning: "What was your reasoning behind that?"
  │   │   ├── Alternatives: "Did you consider other approaches?"
  │   │   ├── Impact: "What was the outcome of that decision?"
  │   │   └── Depth: "How would you handle [edge case]?"
  │   └── Maximum 2 follow-ups per question (then move on)
  ├── Switch to LISTENING
  └── Track follow-up count for this question
EXIT → LISTENING (follow-up delivered)
EXIT → TRANSITION (max follow-ups reached — move on regardless)
DATA:
  ├── followup_number: 1 or 2
  ├── followup_type: "specificity" | "reasoning" | "alternatives" | "impact" | "depth"
  ├── original_question_id: reference
  └── followup_text: string
EMOTION: curious, engaged (Audio2Face: raised brows, tilted head)
```

### 4.9 TRANSITION

```
STATE: TRANSITION
PURPOSE: Brief acknowledgment before moving to next question
ENTRY: Evaluation complete, next question selected
DURATION: 2-5 seconds (avatar speech)
ACTIONS:
  ├── Avatar delivers brief acknowledgment
  │   ├── Good response: "Thank you, that's a great example."
  │   ├── Adequate response: "I see, thank you."
  │   ├── Weak response: "Alright, let's move on." (neutral, not dismissive)
  │   └── Never: Negative feedback, criticism, or visible disappointment
  ├── If question was last in category: Brief category transition
  │   "Now let's move on to some behavioral questions."
  ├── If question was second-to-last: Time warning
  │   "We have time for one or two more questions."
  └── Proceed to QUESTION_DELIVERY
EXIT → QUESTION_DELIVERY (always)
DATA:
  ├── acknowledgment_text: string
  ├── category_transition: true/false
  └── time_remaining: seconds
EMOTION: warm (always — never negative during transitions)
```

### 4.10 CLARIFICATION

```
STATE: CLARIFICATION
PURPOSE: Handle candidate's request to repeat or clarify the question
ENTRY: STT detected clarification request
DURATION: 5-15 seconds (avatar speech) + LISTENING
ACTIONS:
  ├── Avatar rephrases the question
  │   ├── Original: "Describe your experience with microservices."
  │   ├── Rephrase: "I'm asking about your hands-on experience
  │   │              designing or working with microservice
  │   │              architectures. Any project is fine."
  │   └── Maximum 2 clarifications per question (then simplify)
  ├── If max clarifications reached:
  │   "Let me simplify: Have you worked with services that
  │    communicate with each other over APIs?"
  └── Switch to LISTENING
EXIT → LISTENING (clarification delivered)
EXIT → TRANSITION (max clarifications — move on)
DATA:
  ├── clarification_number: 1 or 2
  ├── original_question_id: reference
  ├── rephrased_text: string
  └── simplified: true/false
EMOTION: helpful, patient (Audio2Face: warm smile, patient expression)
```

### 4.11 TIMEOUT

```
STATE: TIMEOUT
PURPOSE: Handle extended silence or unresponsiveness
ENTRY: Candidate hasn't responded within time limit
DURATION: 5-10 seconds (avatar speech) + LISTENING or transition
ACTIONS:
  ├── Level 1 (30-60s silence): Encouraging prompt
  │   "Take your time. I'm here when you're ready."
  ├── Level 2 (60-120s silence): Rephrase offer
  │   "Would you like me to rephrase the question?"
  ├── Level 3 (120-180s silence): Skip offer
  │   "We can skip this question if you'd prefer. Just let me know."
  ├── Level 4 (180s+ silence): Auto-skip with grace
  │   "That's alright, let's move on to the next one."
  │   (Score as 0 for this question, move to TRANSITION)
  └── If candidate responds at any level → LISTENING
EXIT → LISTENING (candidate responds after prompt)
EXIT → TRANSITION (auto-skip after Level 4)
DATA:
  ├── timeout_level: 1-4
  ├── silence_duration: seconds
  └── auto_skipped: true/false
EMOTION: patient, understanding (Audio2Face: gentle, non-judgmental)
```

### 4.12 WRAPUP

```
STATE: WRAPUP
PURPOSE: Conclude the interview gracefully
ENTRY: All questions covered OR time expired
DURATION: 30-60 seconds (avatar speech + candidate questions)
ACTIONS:
  ├── Avatar signals interview completion
  │   "That covers all the questions I had for today."
  ├── Avatar opens floor for candidate questions
  │   "Before we wrap up, do you have any questions for me
  │    about the role or the process?"
  ├── If candidate asks questions:
  │   ├── Avatar answers (from knowledge base or generic)
  │   │   "That's a great question. Based on what I know..."
  │   ├── Maximum 3 candidate questions (then gently wrap up)
  │   └── If question is outside scope: "I don't have that
  │       specific information, but the hiring team will be
  │       happy to address that in the next round."
  ├── Avatar delivers next steps
  │   "Thank you for your time today. Our team will review
  │    your responses and you'll hear back within [X] business
  │    days with next steps."
  ├── Avatar delivers farewell
  │   "It was great speaking with you. Have a wonderful day!"
  ├── Avatar holds smile for 2 seconds, then fades to idle
  └── Session transitions to COMPLETED
EXIT → COMPLETED (always)
DATA:
  ├── candidate_questions: [{question, answer}]
  ├── farewell_delivered: true
  └── wrapup_duration: seconds
EMOTION: warm, appreciative (Audio2Face: genuine smile, positive expression)
```

### 4.13 COMPLETED

```
STATE: COMPLETED
PURPOSE: Post-interview processing and report generation
ENTRY: Farewell delivered
DURATION: 5-30 seconds (background processing)
ACTIONS:
  ├── Stop Pixel Streaming session
  ├── Release GPU VM resources
  ├── Generate interview report:
  │   ├── Per-question scores
  │   ├── Dimension averages
  │   ├── Overall recommendation (hire/no-hire/maybe)
  │   ├── Full transcript
  │   ├── Duration and timing data
  │   └── Interview metadata
  ├── Save to Firestore
  ├── Trigger callback to Xobin platform
  ├── Send notification to hiring team
  └── Mark session as terminal
EXIT → None (terminal state)
DATA:
  ├── completed_at: timestamp
  ├── total_duration: seconds
  ├── questions_asked: count
  ├── questions_answered: count
  ├── overall_score: float
  ├── recommendation: "hire" | "no_hire" | "maybe"
  └── report_url: string
```

### 4.14 Error States

```
STATE: RECONNECT
PURPOSE: Handle temporary connection loss
TRIGGER: WebRTC disconnect or network interruption
ACTIONS:
  ├── Attempt reconnection (3 retries, 5s intervals)
  ├── If reconnected: Resume previous state
  ├── If failed after 3 retries: Transition to ABORTED
  └── UI shows: "Reconnecting... Please wait."
MAX DURATION: 30 seconds before abort

STATE: DEGRADED
PURPOSE: Continue interview with reduced quality
TRIGGER: High latency (>500ms), packet loss (>5%), or low audio quality
ACTIONS:
  ├── Warn candidate: "We're experiencing some connection issues.
  │   The interview will continue but quality may be slightly reduced."
  ├── Reduce video quality (lower bitrate Pixel Streaming)
  ├── Increase STT timeout (allow more time for processing)
  ├── Disable non-essential animations
  └── Continue interview at reduced quality
MAX DURATION: Remainder of interview (monitor, abort if worsens)

STATE: ABORTED
PURPOSE: End interview due to unrecoverable error
TRIGGER: Reconnect failed, critical service crash, or candidate requests
ACTIONS:
  ├── Save partial transcript and scores
  ├── Inform candidate: "We're experiencing technical difficulties.
  │   We'll reach out to reschedule. We apologize for the inconvenience."
  ├── Release resources
  ├── Notify Xobin operations team
  └── Flag session for follow-up
DATA:
  ├── abort_reason: string
  ├── abort_timestamp: timestamp
  └── partial_data_saved: true

STATE: EXPIRED
PURPOSE: Handle sessions that never started
TRIGGER: Candidate in WAITING state for >5 minutes
ACTIONS:
  ├── Release allocated GPU VM
  ├── Mark session as expired
  └── Send reminder email to candidate (optional)
DATA:
  ├── expired_at: timestamp
  └── wait_duration: seconds
```

---

## 5. STATE TRANSITIONS — CONDITIONS & TRIGGERS

### 5.1 Complete Transition Table

| # | From State | To State | Trigger | Guard Condition | Action |
|---|---|---|---|---|---|
| T01 | CREATED | WAITING | Session init complete | Always | Allocate resources |
| T02 | WAITING | CONNECTING | Candidate clicks "Start" | Within 5 min | Init WebRTC |
| T03 | WAITING | EXPIRED | Timer expires | >5 min idle | Release resources |
| T04 | CONNECTING | WARMUP | WebRTC stable | Latency <500ms | Start warmup |
| T05 | CONNECTING | RECONNECT | WebRTC failed | Retry count <3 | Retry connection |
| T06 | CONNECTING | DEGRADED | WebRTC marginal | Latency >500ms | Warn + continue |
| T07 | RECONNECT | WARMUP | Reconnect success | Always | Resume |
| T08 | RECONNECT | ABORTED | Reconnect failed | Retry count =3 | Abort |
| T09 | WARMUP | QUESTION_DELIVERY | Candidate ready | "yes"/"ready" detected | Start questions |
| T10 | WARMUP | TIMEOUT | No response | >30s silence | Repeat readiness |
| T11 | TIMEOUT | QUESTION_DELIVERY | Candidate responds | After warmup timeout | Start questions |
| T12 | QUESTION_DELIVERY | LISTENING | Question delivered | Always | Start listening |
| T13 | LISTENING | EVALUATING | End-of-turn detected | Silence >500ms | Evaluate response |
| T14 | LISTENING | TIMEOUT | No speech | >30s silence | Prompt candidate |
| T15 | LISTENING | CLARIFICATION | Clarification detected | "repeat"/"clarify" | Rephrase |
| T16 | TIMEOUT | LISTENING | Candidate responds | After any timeout level | Resume listening |
| T17 | TIMEOUT | TRANSITION | Max timeout (L4) | >180s silence | Auto-skip question |
| T18 | CLARIFICATION | LISTENING | Clarification delivered | Always | Resume listening |
| T19 | CLARIFICATION | TRANSITION | Max clarifications | Count =2 | Move on |
| T20 | EVALUATING | FOLLOWUP | LLM: follow-up needed | follow_ups <2 | Ask follow-up |
| T21 | EVALUATING | TRANSITION | LLM: move to next | Always (no follow-up) | Acknowledge |
| T22 | EVALUATING | WRAPUP | All questions done | question_count = total | Wrap up |
| T23 | FOLLOWUP | LISTENING | Follow-up delivered | Always | Listen |
| T24 | FOLLOWUP | TRANSITION | Max follow-ups | follow_ups =2 | Move on |
| T25 | TRANSITION | QUESTION_DELIVERY | Acknowledgment done | Always | Next question |
| T26 | WRAPUP | COMPLETED | Farewell delivered | Always | Generate report |
| T27 | Any | RECONNECT | Connection lost | Retry possible | Reconnect |
| T28 | Any | ABORTED | Critical error | Unrecoverable | Abort |
| T29 | Any | ABORTED | Candidate requests exit | "end interview" | Abort gracefully |
| T30 | DEGRADED | Any | Quality restored | Latency <300ms | Resume normal |
| T31 | DEGRADED | ABORTED | Quality worsens | Critical degradation | Abort |
| T32 | COMPLETED | (terminal) | Report generated | Always | — |

---

## 6. CANDIDATE JOURNEY — END-TO-END EXPERIENCE MAP

### 6.1 Candidate Journey Timeline

```
CANDIDATE JOURNEY — 30-MINUTE INTERVIEW:

00:00 — LOBBY
  Candidate sees: Avatar waiting, interview instructions, "Start" button
  Candidate feels: Prepared, in control

00:00-00:30 — CONNECTION
  Candidate sees: "Connecting..." with progress indicator
  Candidate feels: Brief anticipation

00:30-01:30 — WARMUP (60 seconds)
  Candidate hears: "Hello! Welcome to your interview..."
  Candidate feels: Welcomed, at ease, knows what to expect
  Avatar emotion: Warm, smiling, open

01:30-03:00 — QUESTION 1 (Technical, Easy)
  Avatar: "Let's start with something straightforward.
           Can you explain what an API is and give an example?"
  Candidate: Answers (45-90 seconds)
  Avatar: "Thank you. Can you tell me about a time you
           designed an API for a specific use case?" (follow-up)
  Candidate: Answers (45-60 seconds)
  Avatar: "Great, thank you." (transition)
  Candidate feels: Warmed up, gaining confidence

03:00-06:00 — QUESTIONS 2-3 (Technical, Medium)
  Avatar: Asks progressively harder technical questions
  Candidate: Answers with varying quality
  Avatar: Probes deeper on strong answers, moves on from weak ones
  Candidate feels: Challenged but supported

06:00-08:00 — QUESTION 4 (Behavioral)
  Avatar: "Tell me about a time when you had to resolve a
           conflict with a team member."
  Candidate: Shares experience
  Avatar: "What was the outcome? What would you do differently?"
  Candidate feels: Sharing authentically, being heard

08:00-15:00 — QUESTIONS 5-8 (Technical, Adaptive Difficulty)
  Avatar: Difficulty adjusts based on performance
  ├── If candidate doing well: Harder questions, deeper probes
  └── If candidate struggling: Easier questions, more encouragement
  Candidate feels: Appropriately challenged

15:00-20:00 — QUESTIONS 9-12 (Mixed Technical + Behavioral)
  Avatar: Mixes question types for variety
  Candidate feels: Engaged, not monotonous

20:00-25:00 — QUESTIONS 13-15 (Advanced, if reached)
  Avatar: "We have about 5 minutes left. Let me ask you..."
  Candidate feels: Time awareness, focused

25:00-27:00 — CANDIDATE QUESTIONS
  Avatar: "Do you have any questions for me?"
  Candidate: Asks 1-3 questions
  Avatar: Answers helpfully
  Candidate feels: Valued, informed

27:00-28:00 — FAREWELL
  Avatar: "Thank you for your time. You'll hear back within
           5 business days. Have a wonderful day!"
  Candidate feels: Positive ending, clear expectations

28:00 — COMPLETED
  Candidate sees: "Interview complete" confirmation
  Candidate feels: Satisfied with experience regardless of outcome
```

---

## 7. QUESTION SELECTION ENGINE — ADAPTIVE LOGIC

### 7.1 Question Selection Architecture

```
QUESTION SELECTION ENGINE:

┌──────────────────────────────────────────────────────┐
│ QUESTION BANK (in Convai RAG / Firestore)             │
│                                                       │
│  Questions organized by:                              │
│  ├── Role: [frontend, backend, data_science, ...]     │
│  ├── Category: [technical, behavioral, situational]   │
│  ├── Difficulty: [1 = basic, 5 = expert]              │
│  ├── Topic: [api_design, system_design, leadership]   │
│  ├── Type: [knowledge, application, analysis]         │
│  └── Bloom's Level: [remember, understand, apply,     │
│                      analyze, evaluate, create]       │
└──────────────────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────┐
│ SELECTION ALGORITHM                                    │
│                                                       │
│  Inputs:                                              │
│  ├── Current question number (N of total)             │
│  ├── Candidate's running score (0-5 average)          │
│  ├── Questions already asked (avoid repeats)          │
│  ├── Time remaining                                   │
│  ├── Role requirements (mandatory topics)             │
│  └── Difficulty adjustment signal                     │
└──────────────────────────────────────────────────────┘
```

---

## 12. SCORING RUBRIC — MULTI-DIMENSIONAL EVALUATION

### 12.1 Scoring Dimensions

```
SCORING DIMENSIONS (4 dimensions, each 0-5):

DIMENSION 1: TECHNICAL ACCURACY
├── 0: No meaningful response or completely incorrect
├── 1: Response shows fundamental misunderstanding
├── 2: Response is partially correct but has significant gaps
├── 3: Response is mostly correct with minor gaps
├── 4: Response is correct and demonstrates solid understanding
└── 5: Response is correct, comprehensive, and shows deep expertise

DIMENSION 2: COMMUNICATION CLARITY
├── 0: Incomprehensible or no response
├── 1: Response is disorganized, hard to follow
├── 2: Response is understandable but rambling or unclear
├── 3: Response is clear and organized
├── 4: Response is well-structured, concise, and articulate
└── 5: Response is exceptionally clear, structured, and compelling

DIMENSION 3: PROBLEM-SOLVING APPROACH
├── 0: No problem-solving demonstrated
├── 1: Approach is random or illogical
├── 2: Approach shows some logic but misses key considerations
├── 3: Approach is logical and considers main factors
├── 4: Approach is systematic, considers trade-offs, and is well-reasoned
└── 5: Approach is creative, comprehensive, and demonstrates expert judgment

DIMENSION 4: DEPTH OF KNOWLEDGE
├── 0: No depth demonstrated
├── 1: Surface-level only, no understanding of underlying concepts
├── 2: Basic understanding, can't go beyond textbook answers
├── 3: Good understanding, can explain WHY not just WHAT
├── 4: Deep understanding, can discuss edge cases and trade-offs
└── 5: Expert understanding, can synthesize across domains and innovate
```

---

## 26. STATE MACHINE IMPLEMENTATION REFERENCE

### 26.1 State Machine Data Model

```json
{
  "session_id": "uuid",
  "candidate_id": "ref",
  "role_id": "ref",
  "state": "LISTENING",
  "previous_state": "QUESTION_DELIVERY",
  "config": {
    "interview_type": "mixed",
    "total_questions": 15,
    "duration_minutes": 30,
    "difficulty_base": 3,
    "difficulty_current": 3,
    "max_followups": 2
  }
}
```

---

## 28. EDGE CASES & CORNER SCENARIOS

```
EDGE CASES:

EC1: CANDIDATE ANSWERS IN A DIFFERENT LANGUAGE
├── Detection: STT detects non-English speech
├── Response: "I appreciate your response. Could you please answer
│   in English so I can evaluate it properly?"
└── Log: Flag for human review

EC4: CANDIDATE BECOMES HOSTILE
├── Detection: Aggressive language, raised voice, profanity
├── Response: Remain calm and professional
└── Action: Transition to ABORTED, flag for human review

EC7: CANDIDATE ANSWERS A DIFFERENT QUESTION
├── Detection: LLM detects response doesn't match question topic
├── Response: "Thank you for that. To clarify, I was asking about
│   [rephrased question]. Could you address that specifically?"
└── Research: This happens ~10% of the time in interviews
```

---

## 30. RECOMMENDATION FOR XOBIN

### 30.1 Interview Flow Design Summary

```
XOBIN INTERVIEW FLOW — RECOMMENDED DESIGN:

STRUCTURE:
├── Type: Mixed (50% technical, 30% behavioral, 20% situational)
├── Duration: 30 minutes (hard limit: 32 minutes)
├── Questions: 15 (adaptive difficulty)
├── Follow-ups: Max 2 per question
├── Candidate Qs: Max 3 at end

STATE MACHINE:
├── 14 primary states + 4 error states = 18 total
├── State persisted to Firestore (recoverable)
└── Implemented as deterministic FSM
```
