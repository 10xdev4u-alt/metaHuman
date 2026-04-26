# DOCUMENT 07

# Interview Flow Design & State Machine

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
│  │           │ │          │ │          │ │ QUESTIONS    │  │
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
ENTRY: Question delivered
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

### 5.2 Transition Diagram (Simplified)

```
                    ┌─────────┐
                    │ CREATED │
                    └────┬────┘
                         │ T01
                    ┌────▼────┐
              T03   │ WAITING │   T02
           ┌───────┤         ├───────┐
           │       └─────────┘       │
      ┌────▼────┐               ┌────▼─────┐
      │ EXPIRED │               │CONNECTING│
      └─────────┘          ┌────┤          ├────┐
                           │    └────┬─────┘    │
                      T05  │    T04  │    T06   │
                    ┌──────▼──┐ ┌───▼───┐ ┌────▼─────┐
                    │RECONNECT│ │WARMUP │ │ DEGRADED │
                    └────┬────┘ └───┬───┘ └──────────┘
                    T08  │    T09   │
                    ┌────▼────┐ ┌──▼──────────────────┐
                    │ ABORTED │ │  INTERVIEW LOOP      │
                    └─────────┘ │                      │
                                │ Q_DELIVERY → LISTEN  │
                                │      ↓         ↓     │
                                │  EVALUATING          │
                                │   ↓    ↓    ↓        │
                                │ FOLLOW TRANS WRAPUP  │
                                │   ↓     ↓     ↓      │
                                │  LISTEN Q_DEL COMPL  │
                                └──────────────────────┘
```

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

### 6.2 Candidate Experience Principles

```
DESIGN PRINCIPLES FOR CANDIDATE EXPERIENCE:

1. RESPECT FOR TIME
   ├── Never exceed stated duration by more than 2 minutes
   ├── Show time awareness ("We have about 5 minutes left")
   └── Research: Candidates who feel their time is respected
       rate interviews 30% higher (Hausknecht et al., 2004)

2. PSYCHOLOGICAL SAFETY
   ├── No trick questions
   ├── No gotcha moments
   ├── Encouraging tone throughout
   ├── Normalize difficulty: "This one's a bit more challenging"
   └── Research: Psychological safety improves response quality
       by 20-30% (Edmondson, 1999)

3. PERCEIVED FAIRNESS
   ├── Same questions for all candidates (same role)
   ├── Clear, consistent scoring criteria
   ├── Opportunity to ask questions at the end
   └── Research: Perceived fairness is the #1 predictor of
       candidate satisfaction, even above outcome (Gilliland, 1993)

4. ACTIVE LISTENING
   ├── Acknowledge every response ("Thank you", "I see", "Good example")
   ├── Reference previous answers: "Earlier you mentioned X, how does
   │   that relate to this approach?"
   └── Research: Active listening cues increase trust by 35%
       in human-computer interaction (Nass & Brave, 2005)

5. TRANSPARENT PROCESS
   ├── Explain interview format upfront
   ├── Explain what's being assessed (without revealing rubric)
   ├── Explain next steps and timeline
   └── Research: Process transparency increases acceptance rates
       by 25% (Bauer et al., 2001)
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
│                                                       │
│  Each question has:                                   │
│  ├── question_text: string                            │
│  ├── expected_answer_points: [string]                 │
│  ├── scoring_rubric: {dimension: criteria}            │
│  ├── follow_up_prompts: [string]                      │
│  ├── time_limit: seconds                              │
│  └── prerequisites: [question_ids]                    │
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
│                                                       │
│  Process:                                             │
│  1. Filter: Remove already-asked questions            │
│  2. Filter: Remove questions above max difficulty     │
│     (never start at expert level)                     │
│  3. Filter: Ensure mandatory topics are covered       │
│  4. Score: Each remaining question gets a priority    │
│     score based on:                                   │
│     ├── Position appropriateness (early vs late)      │
│     ├── Difficulty match (to candidate's level)       │
│     ├── Topic coverage (fill gaps)                    │
│     ├── Category balance (mix technical + behavioral) │
│     └── Randomization factor (prevent predictability) │
│  5. Select: Highest priority question                 │
│                                                       │
│  Output: question_id + delivery_config                │
└──────────────────────────────────────────────────────┘
```

### 7.2 Question Flow Pattern

```
INTERVIEW QUESTION FLOW (30-minute, 15 questions):

POSITION   CATEGORY        DIFFICULTY    PURPOSE
─────────────────────────────────────────────────────
Q1         Technical        1-2          Warm-up, build confidence
Q2         Technical        2-3          Establish baseline
Q3         Behavioral       2            Break technical monotony
Q4         Technical        3            Core assessment begins
Q5         Technical        3-4          Adaptive: up or down
Q6         Behavioral       3            Mix in behavioral
Q7         Technical        3-4          Deep technical probe
Q8         Technical        4            Challenge question
Q9         Behavioral       3-4          Situational/behavioral
Q10        Technical        4-5          Advanced (if candidate strong)
Q11        Technical        3-4          Consolidation
Q12        Behavioral       3            Values/culture fit
Q13        Technical        4            Final technical challenge
Q14        Situational      3            Hypothetical scenario
Q15        Open             2            Closing, reflection

ADAPTATION RULES:
├── If avg score < 2.5 after Q5: Reduce difficulty by 1 level
├── If avg score > 4.0 after Q5: Increase difficulty by 1 level
├── If avg score 2.5-4.0: Maintain difficulty
├── Always include at least 2 behavioral questions
├── Always include at least 1 question from each mandatory topic
└── Never ask the same question twice in an interview
```

### 7.3 Adaptive Difficulty Algorithm

```
DIFFICULTY ADAPTATION LOGIC:

After every 3 questions, recalculate target difficulty:

current_avg = average(scores for last 3 questions)
target_difficulty = base_difficulty + adjustment

Where:
├── current_avg < 2.0: adjustment = -2 (significantly easier)
├── current_avg 2.0-2.5: adjustment = -1 (slightly easier)
├── current_avg 2.5-3.5: adjustment = 0 (maintain)
├── current_avg 3.5-4.0: adjustment = +1 (slightly harder)
├── current_avg > 4.0: adjustment = +2 (significantly harder)

Constraints:
├── target_difficulty must be in range [1, 5]
├── Never decrease below 1 (don't ask trivially easy questions)
├── Never increase above 5 (don't ask impossible questions)
├── Maximum difficulty change per cycle: ±1 (gradual adjustment)
└── Minimum questions at any difficulty: 2 (don't oscillate)

PURPOSE:
├── Keep candidate in "flow state" — challenged but not overwhelmed
├── Better differentiation: Strong candidates get harder questions,
│   weaker candidates get appropriate questions
├── More accurate scoring: Everyone is assessed at their level
└── Research: Adaptive testing produces 30% more reliable scores
    than fixed-difficulty tests (Wainer, 2000 — Computerized
    Adaptive Testing literature)
```

---

## 8. DIFFICULTY ADAPTATION — PERFORMANCE-BASED SCALING

### 8.1 Difficulty Levels Defined

```
DIFFICULTY LEVELS:

LEVEL 1 — BASIC (Knowledge Recall)
├── "What is REST?"
├── "Explain the difference between a stack and a queue."
├── "What does SQL stand for?"
├── Target: Junior candidates, warm-up for all
└── Expected score: 4-5 for competent candidates

LEVEL 2 — FOUNDATIONAL (Understanding)
├── "Explain how HTTP caching works."
├── "When would you use a NoSQL database over SQL?"
├── "Describe the MVC pattern and its benefits."
├── Target: Junior-mid candidates, baseline for mid
└── Expected score: 3-5 for competent candidates

LEVEL 3 — INTERMEDIATE (Application)
├── "Design a simple rate limiter for an API."
├── "How would you optimize a slow database query?"
├── "Walk me through implementing authentication for a web app."
├── Target: Mid-level candidates, core assessment
└── Expected score: 3-4 for competent mid-level

LEVEL 4 — ADVANCED (Analysis)
├── "Design a distributed caching system for 1M users."
├── "How would you handle data consistency in a microservices architecture?"
├── "Analyze the trade-offs between event-driven and request-response patterns."
├── Target: Senior candidates, differentiation
└── Expected score: 3-4 for competent senior

LEVEL 5 — EXPERT (Evaluation & Creation)
├── "Design a real-time bidding system that handles 100K requests/sec."
├── "How would you architect a migration from monolith to microservices
│    with zero downtime for a system serving 10M daily users?"
├── "Evaluate the CAP theorem trade-offs for a global e-commerce platform."
├── Target: Staff+ candidates, exceptional assessment
└── Expected score: 2-4 even for strong candidates
```

### 8.2 Adaptation in Action — Two Candidates

```
CANDIDATE A (Strong — Backend Engineer):

Q1 (Diff 2): Score 4.5 → Good start
Q2 (Diff 3): Score 4.0 → Strong
Q3 (Diff 2, Behavioral): Score 3.5 → Adequate
─── Adjustment: avg = 4.0 → increase to Diff 4 ───
Q4 (Diff 4): Score 3.5 → Handles well
Q5 (Diff 4): Score 4.0 → Very strong
Q6 (Diff 3, Behavioral): Score 4.0 → Good
─── Adjustment: avg = 3.8 → maintain at Diff 4 ───
Q7 (Diff 4): Score 3.0 → Struggles slightly
Q8 (Diff 5): Score 2.5 → Challenged
Q9 (Diff 3, Behavioral): Score 4.0 → Recovers
─── Adjustment: avg = 3.2 → decrease to Diff 3 ───
Q10-Q15: Mix of Diff 3-4, candidate performs well

Final assessment: Strong mid-senior, good communication


CANDIDATE B (Struggling — Junior Frontend):

Q1 (Diff 2): Score 3.0 → Adequate
Q2 (Diff 2): Score 2.5 → Below average
Q3 (Diff 2, Behavioral): Score 3.5 → Better
─── Adjustment: avg = 3.0 → maintain at Diff 2 ───
Q4 (Diff 2): Score 2.0 → Struggling
Q5 (Diff 3): Score 1.5 → Significantly struggling
Q6 (Diff 2, Behavioral): Score 3.0 → Adequate
─── Adjustment: avg = 2.2 → decrease to Diff 1 ───
Q7 (Diff 1): Score 3.5 → Better with easier questions
Q8 (Diff 2): Score 2.5 → Consistent
Q9 (Diff 2, Behavioral): Score 3.0 → Adequate
─── Adjustment: avg = 3.0 → maintain at Diff 2 ───
Q10-Q15: Mix of Diff 1-2, candidate shows basic competence

Final assessment: Junior level, needs growth, adequate communication
```

---

## 9. FOLLOW-UP QUESTION LOGIC — PROBING DEPTH

### 9.1 When to Follow Up

```
FOLLOW-UP DECISION LOGIC:

LLM evaluates response and decides: followup or next_question

FOLLOW-UP TRIGGERS (ask follow-up when):
├── Response is vague: "I used various technologies" → "Which specific
│   technologies and why did you choose them?"
├── Response lacks examples: "I would handle it carefully" → "Can you
│   give an example of a time you did this?"
├── Response is surface-level: "Microservices are small services" →
│   "How would you handle data consistency between these services?"
├── Response is incorrect (partially): Don't correct directly, but
│   probe: "Interesting approach. What about [edge case that
│   reveals the gap]?"
├── Response is too short (<20 words for a technical question):
│   "Can you elaborate on that?"
└── Response mentions something interesting: "You mentioned [X].
    Can you tell me more about that?"

DO NOT FOLLOW-UP WHEN:
├── Response is comprehensive and well-structured
├── Candidate explicitly said "I don't know" or "I'm not sure"
│   (don't pile on — move on gracefully)
├── Already asked 2 follow-ups for this question
├── Time is running short (< 5 minutes remaining)
└── Question is behavioral and candidate gave a complete STAR response
    (Situation, Task, Action, Result)
```

### 9.2 Follow-Up Types

```
FOLLOW-UP QUESTION TYPES:

1. SPECIFICITY PROBE
   ├── Purpose: Get concrete details
   ├── Template: "Can you give a specific example of when you [did X]?"
   ├── When: Response is too general
   └── Example: "You mentioned optimizing performance. What specific
       metrics did you improve and by how much?"

2. REASONING PROBE
   ├── Purpose: Understand decision-making
   ├── Template: "What was your reasoning behind [decision]?"
   ├── When: Response describes WHAT but not WHY
   └── Example: "You chose PostgreSQL. What factors led to that
       decision over other databases?"

3. ALTERNATIVES PROBE
   ├── Purpose: Test breadth of knowledge
   ├── Template: "Did you consider [alternative]? What are the trade-offs?"
   ├── When: Response shows only one approach
   └── Example: "You described a synchronous approach. How would
       an asynchronous approach change the design?"

4. IMPACT PROBE
   ├── Purpose: Understand outcomes and results
   ├── Template: "What was the outcome? What did you learn?"
   ├── When: Response describes action but not result
   └── Example: "After implementing that change, what happened?
       Did it solve the original problem?"

5. DEPTH PROBE
   ├── Purpose: Test limits of knowledge
   ├── Template: "How would you handle [more complex scenario]?"
   ├── When: Candidate handles current level well
   └── Example: "That works for 100 users. How would your design
       change for 1 million users?"
```

### 9.3 Follow-Up Flow State Machine

```
FOLLOW-UP SUB-FLOW:

Question Asked
    │
    ▼
Response Received
    │
    ├── Response Complete + Detailed → Score → TRANSITION
    │
    ├── Response Vague/Incomplete → FOLLOW-UP 1 (specificity or reasoning)
    │       │
    │       ├── Better Response → Score → TRANSITION
    │       │
    │       └── Still Vague → FOLLOW-UP 2 (depth or alternatives)
    │               │
    │               ├── Better Response → Score → TRANSITION
    │               │
    │               └── Still Weak → Score current → TRANSITION
    │                   (2 follow-ups max — don't frustrate candidate)
    │
    ├── Response Incorrect → FOLLOW-UP 1 (alternatives probe — test if
    │   candidate recognizes the gap)
    │       │
    │       ├── Self-corrects → Score higher → TRANSITION
    │       │
    │       └── Doesn't self-correct → Score lower → TRANSITION
    │
    └── "I don't know" → Acknowledge → TRANSITION
        (Never follow up on "I don't know" — it's cruel and
         produces no useful signal. Score 0, move on.)
```

---

## 10. TURN-TAKING ARCHITECTURE — WHO SPEAKS WHEN

### 10.1 Turn-Taking Rules

```
TURN-TAKING RULES:

RULE 1: CANDIDATE HAS PRIORITY
├── If candidate starts speaking while avatar is talking:
│   ├── Immediately stop avatar TTS (within 100ms)
│   ├── Switch to LISTENING state
│   └── Never talk over the candidate
├── Research: Interruption by AI is rated as the #1 most
│   frustrating behavior in conversational AI (Luger & Sellen, 2016)
└── Exception: If avatar is 90%+ through a question, let it finish
    (interrupting mid-question is more disruptive)

RULE 2: 500MS SILENCE = END OF TURN
├── After candidate stops speaking, wait 500ms
├── If candidate resumes within 500ms → continue listening
├── If silence exceeds 500ms → likely end of turn
├── BUT: Context-aware endpointing:
│   ├── If sentence sounds complete (LLM check) → endpoint at 300ms
│   ├── If sentence sounds incomplete → extend to 1000ms
│   └── If candidate says "um" or "let me think" → reset timer
└── Research: Optimal endpoint threshold is 300-700ms (Skantze, 2021)

RULE 3: AVATAR SPEAKS IN RESPONSES, NOT MONOLOGUES
├── Avatar should speak in 15-45 second segments maximum
├── If response would be longer, break into segments with pauses
│   "Let me explain that in two parts. First... [pause] ...and second..."
├── Research: Users disengage after 45 seconds of AI monologue
    (Cowan et al., 2015)
└── Exception: Delivering a question may take up to 20 seconds

RULE 4: ACKNOWLEDGE BEFORE NEXT ACTION
├── Always acknowledge candidate's response before next question
├── Brief acknowledgment: "Thank you" / "I see" / "Good example"
├── Never: Launch directly into next question without acknowledgment
└── Research: Acknowledgment cues increase perceived rapport by 40%
    (Bickmore & Picard, 2005)

RULE 5: THINKING TIME IS SACRED
├── After delivering a question, pause for at least 2 seconds
├── Do NOT fill silence while candidate is thinking
├── Only prompt after 30+ seconds of silence
└── Research: Candidates who feel rushed score 0.3 SD lower
    (Arvey et al., 1990)
```

### 10.2 Turn-Taking State Diagram

```
TURN-TAKING FLOW:

AVATAR SPEAKING
    │
    ├── Candidate starts speaking (energy detected)
    │   └── → AVATAR STOPS → CANDIDATE SPEAKING
    │
    └── Avatar finishes speaking
        └── → PAUSE (2s minimum for questions)
            │
            ├── Candidate starts speaking
            │   └── → CANDIDATE SPEAKING
            │
            └── Silence > 30s
                └── → AVATAR PROMPTS ("Take your time")

CANDIDATE SPEAKING
    │
    ├── Silence > 500ms (end-of-turn detected)
    │   └── → AVATAR PROCESSING (evaluate + respond)
    │
    ├── Silence < 500ms (candidate pausing, not done)
    │   └── → Continue LISTENING
    │
    └── Candidate says filler ("um", "let me think")
        └── → Continue LISTENING (reset silence timer)

AVATAR PROCESSING
    │
    ├── LLM responds in <2s
    │   └── → AVATAR SPEAKING (response)
    │
    └── LLM takes >2s
        └── → FILLER PHRASE → AVATAR SPEAKING (filler)
            └── → LLM finishes → AVATAR SPEAKING (actual response)
```

---

## 11. TIME MANAGEMENT — PER-QUESTION & TOTAL DURATION

### 11.1 Time Budget

```
30-MINUTE INTERVIEW TIME BUDGET:

COMPONENT              ALLOCATION    NOTES
─────────────────────────────────────────────────────
Warmup                 60 seconds    Greeting, format, readiness
Questions (15)         22 minutes    ~88 seconds per question avg
  ├── Q delivery       15 sec avg    Avatar speaks question
  ├── Candidate answer 45 sec avg    Candidate responds
  ├── Follow-up        28 sec avg    1-2 follow-ups (if needed)
  └── Transition       3 sec avg     Brief acknowledgment
Wrapup                 3 minutes     Candidate Qs + farewell
Buffer                 2 minutes     Overage tolerance
─────────────────────────────────────────────────────
TOTAL                  30 minutes    Hard limit: 32 minutes
```

### 11.2 Per-Question Time Limits

| Question Type | Soft Limit | Hard Limit | Action on Exceed |
|---|---|---|---|
| Technical (basic) | 60 seconds | 120 seconds | Gentle prompt at 60s, move on at 120s |
| Technical (advanced) | 90 seconds | 180 seconds | Gentle prompt at 90s, move on at 180s |
| Behavioral | 90 seconds | 150 seconds | Gentle prompt at 90s, move on at 150s |
| Situational | 90 seconds | 180 seconds | Gentle prompt at 90s, move on at 180s |
| Follow-up | 45 seconds | 90 seconds | Move on at 90s |
| Candidate question | 30 seconds (answer) | 60 seconds | Brief answer, move on |

### 11.3 Time Management State Machine

```
TIME MANAGEMENT:

Each question has:
├── question_start: timestamp
├── soft_limit: seconds (gentle prompt)
├── hard_limit: seconds (force move on)
└── total_time_budget: seconds (interview-level)

INTERVIEW-LEVEL TIME MANAGEMENT:
├── At 80% of total time: Switch to "closing mode"
│   ├── Prioritize remaining mandatory questions
│   ├── Skip optional questions
│   └── Reduce follow-ups to max 1 per question
├── At 90% of total time: Final question warning
│   └── "We have time for one more question."
├── At 100% of total time: Graceful wrap-up
│   └── "That's all the time we have. Let me wrap up."
├── At 110% of total time: Hard stop
│   └── Force transition to WRAPUP regardless of current state
└── Never exceed 115% of stated duration (candidate trust)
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

### 12.2 Overall Score Calculation

```
OVERALL SCORE CALCULATION:

Per-question score = weighted average of 4 dimensions:
  question_score = (technical × 0.35) + (communication × 0.20) + 
                   (problem_solving × 0.25) + (depth × 0.20)

Overall interview score = weighted average of all question scores:
  overall_score = Σ(question_score × position_weight) / Σ(position_weight)

Position weights:
  ├── Q1-Q3 (warmup): weight = 0.8 (less weight — building rapport)
  ├── Q4-Q10 (core): weight = 1.0 (full weight — core assessment)
  └── Q11-Q15 (closing): weight = 0.9 (slightly less — fatigue effects)

Final recommendation:
  ├── overall_score ≥ 4.0: Strong Hire
  ├── overall_score 3.5-3.9: Hire
  ├── overall_score 3.0-3.4: Maybe (needs human review)
  ├── overall_score 2.5-2.9: Lean No
  └── overall_score < 2.5: No Hire

Note: These thresholds should be calibrated per role and adjusted
based on Xobin's hiring data over time.
```

### 12.3 Behavioral Anchoring Examples

```
BEHAVIORAL ANCHORS — TECHNICAL ACCURACY (Example: "Explain REST"):

SCORE 5: "REST is an architectural style defined by Fielding in 2000,
built on 6 constraints: client-server, stateless, cacheable, uniform
interface, layered system, and code-on-demand. The uniform interface
uses standard HTTP methods — GET for retrieval, POST for creation,
PUT for full update, PATCH for partial update, DELETE for removal.
Resources are identified by URIs and representations are typically
JSON or HATEOAS links for discoverability. REST's statelessness
enables horizontal scaling because any server can handle any request."

SCORE 3: "REST is a way to build APIs using HTTP. You use GET to
get data, POST to create data, PUT to update, and DELETE to delete.
Each resource has a URL. It's stateless so the server doesn't
remember previous requests."

SCORE 1: "REST is a type of API. You use it to connect to databases
and get data. It uses HTTP."

SCORE 0: "I've used REST APIs before but I can't really explain
how they work." OR silence
```

---

## 13. SCORING PIPELINE — REAL-TIME EVALUATION FLOW

### 13.1 Scoring Pipeline Architecture

```
SCORING PIPELINE:

Candidate Response (transcript)
    │
    ▼
┌──────────────────────────────────────────────────────┐
│ LLM EVALUATION PROMPT                                 │
│                                                       │
│ System: "You are an interview evaluator. Score the    │
│ candidate's response on 4 dimensions (0-5 each).     │
│ Provide brief justification for each score.           │
│                                                       │
│ QUESTION: [question text]                             │
│ EXPECTED ANSWER POINTS: [from question bank]          │
│ CANDIDATE RESPONSE: [transcript]                      │
│ DIFFICULTY LEVEL: [1-5]                               │
│ PREVIOUS SCORES: [running averages]                   │
│                                                       │
│ Output JSON:                                          │
│ {                                                     │
│   "technical": N,                                     │
│   "communication": N,                                 │
│   "problem_solving": N,                               │
│   "depth": N,                                         │
│   "justification": {brief per dimension},             │
│   "followup_needed": true/false,                      │
│   "followup_question": "string or null",              │
│   "next_action": "followup"|"next"|"farewell",        │
│   "emotion": "warm"|"encouraging"|...                 │
│ }"                                                    │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────┐
│ SCORE POST-PROCESSING                                 │
│                                                       │
│ 1. Validate scores (0-5 range, numeric)              │
│ 2. Apply dimension weights → question_score           │
│ 3. Apply position weights → weighted_score            │
│ 4. Update running averages                            │
│ 5. Check difficulty adjustment trigger                │
│ 6. Store in session state                             │
│ 7. Emit analytics event                               │
│ 8. Return to state machine                            │
└──────────────────────────────────────────────────────┘
```

### 13.2 LLM Scoring Prompt (Reference)

The evaluation prompt sent to the LLM after each candidate response:

```
EVALUATION PROMPT TEMPLATE:

You are evaluating a candidate's interview response.

CONTEXT:
- Role: {role_name}
- Question #{question_number} of {total_questions}
- Question difficulty: {difficulty}/5
- Question category: {category}
- Question: "{question_text}"
- Expected key points: {expected_answer_points}

CANDIDATE RESPONSE:
"{candidate_transcript}"

PREVIOUS PERFORMANCE:
- Average score so far: {running_average}/5
- Strongest dimension: {strongest}
- Weakest dimension: {weakest}

SCORING CRITERIA:
- Technical Accuracy (0-5): Is the answer correct and complete?
- Communication Clarity (0-5): Is it well-organized and articulate?
- Problem-Solving (0-5): Does it show logical reasoning?
- Depth of Knowledge (0-5): Does it show deep understanding?

FOLLOW-UP DECISION:
- Should we probe deeper? (max 2 follow-ups per question)
- Is the response too vague, incomplete, or interesting to explore?

Respond in JSON:
{
  "technical": <0-5>,
  "communication": <0-5>,
  "problem_solving": <0-5>,
  "depth": <0-5>,
  "justification": {
    "technical": "<brief reason>",
    "communication": "<brief reason>",
    "problem_solving": "<brief reason>",
    "depth": "<brief reason>"
  },
  "followup_needed": <true/false>,
  "followup_question": "<string or null>",
  "next_action": "followup" | "next_question" | "farewell",
  "avatar_response": "<what the avatar should say next — acknowledgment + optional follow-up>",
  "emotion": "warm" | "encouraging" | "curious" | "thinking" | "serious"
}
```

---

## 14. INTERVIEW TYPES — TECHNICAL, BEHAVIORAL, MIXED

### 14.1 Interview Type Configurations

```
INTERVIEW TYPE: TECHNICAL
├── Duration: 30-45 minutes
├── Questions: 12-18
├── Category mix: 80% technical, 20% behavioral
├── Difficulty range: 2-5 (adaptive)
├── Scoring weight: Technical 40%, Problem-solving 30%,
│   Communication 15%, Depth 15%
└── Follow-up focus: Technical depth, edge cases, trade-offs

INTERVIEW TYPE: BEHAVIORAL
├── Duration: 30-45 minutes
├── Questions: 10-15
├── Category mix: 20% situational, 80% behavioral
├── Difficulty range: 2-4 (less variation)
├── Scoring weight: Communication 30%, Problem-solving 25%,
│   Depth 25%, Technical 20%
└── Follow-up focus: Specific examples, outcomes, self-reflection

INTERVIEW TYPE: MIXED (Recommended for Xobin)
├── Duration: 30 minutes
├── Questions: 15
├── Category mix: 50% technical, 30% behavioral, 20% situational
├── Difficulty range: 1-5 (adaptive)
├── Scoring weight: Technical 30%, Problem-solving 25%,
│   Communication 25%, Depth 20%
└── Follow-up focus: Balanced across dimensions
```

### 14.2 Question Category Definitions

```
QUESTION CATEGORIES:

TECHNICAL — Knowledge & Application
├── Knowledge recall: "What is X?"
├── Conceptual understanding: "Explain how X works."
├── Application: "How would you implement X?"
├── Analysis: "What are the trade-offs between X and Y?"
└── Design: "Design a system that does X."

BEHAVIORAL — Past Performance
├── STAR format: "Tell me about a time when..."
├── Conflict resolution: "Describe a disagreement with a teammate."
├── Leadership: "Tell me about a time you led a project."
├── Failure: "Describe a time something went wrong. What did you learn?"
└── Growth: "How have you grown professionally in the last year?"

SITUATIONAL — Hypothetical Scenarios
├── "What would you do if..."
├── "Imagine you're given X constraint. How would you approach Y?"
├── "Your team disagrees on approach. How do you resolve it?"
├── "You discover a critical bug in production. Walk me through your response."
└── "You're asked to deliver a project with an impossible deadline. What do you do?"
```

---

## 15. MULTI-ROUND INTERVIEW DESIGN

### 15.1 Multi-Round Architecture

```
MULTI-ROUND INTERVIEW FLOW:

ROUND 1: SCREENING (AI-Conducted)
├── Duration: 15-20 minutes
├── Questions: 8-10
├── Difficulty: 1-3
├── Purpose: Basic qualification, communication check
├── Outcome: Pass/Fail + scores
└── Pass threshold: overall_score ≥ 2.5

ROUND 2: TECHNICAL DEEP DIVE (AI-Conducted)
├── Duration: 30-45 minutes
├── Questions: 15-20
├── Difficulty: 2-5 (adaptive)
├── Purpose: Technical competency assessment
├── Outcome: Detailed scores + recommendation
└── Pass threshold: overall_score ≥ 3.0

ROUND 3: CULTURE FIT (AI or Human)
├── Duration: 20-30 minutes
├── Questions: 8-12
├── Difficulty: 2-4
├── Purpose: Values alignment, team fit
├── Outcome: Fit assessment + scores
└── Pass threshold: overall_score ≥ 3.0

ROUND 4: FINAL INTERVIEW (Human)
├── Duration: 45-60 minutes
├── Conducted by: Hiring manager or team lead
├── Purpose: Final validation, sell the role
├── Input: All previous round scores + transcripts
└── Outcome: Hire/No-hire decision

CONVAI MEMORY ACROSS ROUNDS:
├── Round 1 scores available in Round 2 (Convai long-term memory)
├── Avatar can reference previous round: "In your last interview,
│   you mentioned X. Can you elaborate?"
├── Avoids asking same questions across rounds
└── Progressive difficulty: Round 2 starts where Round 1 left off
```

---

## 16. ERROR HANDLING & RECOVERY STATES

### 16.1 Error Classification

```
ERROR CLASSIFICATION:

CRITICAL (ABORT immediately):
├── GPU VM crash (no MetaHuman rendering)
├── WebRTC connection permanently lost
├── Convai/ACE backend completely down
├── Data corruption in session state
└── Action: Save partial data, abort, notify ops, email candidate

DEGRADED (Continue with reduced quality):
├── High latency (>500ms network)
├── Packet loss (>5%)
├── STT accuracy drops (noisy audio)
├── TTS quality degrades
├── LLM slow but responsive
└── Action: Warn candidate, reduce quality, continue

RECOVERABLE (Retry and resume):
├── Brief network interruption (<5s)
├── STT timeout (retry)
├── TTS timeout (retry)
├── LLM timeout (retry with fallback)
├── Audio2Face hiccup (skip frame, continue)
└── Action: Retry 3 times, then degrade or abort

NON-CRITICAL (Log and continue):
├── Single frame drop in Pixel Streaming
├── Minor lip sync delay
├── Expression preset fails to load
├── Analytics event fails to emit
└── Action: Log error, continue interview
```

### 16.2 Recovery Procedures

```
RECOVERY PROCEDURES:

PROCEDURE: STT FAILURE
├── Symptom: STT returns empty transcript or times out
├── Recovery: Retry STT with same audio (cached)
├── If retry fails: Use fallback STT (Deepgram API)
├── If fallback fails: Avatar says "I didn't catch that.
│   Could you repeat your answer?"
├── If 3 consecutive failures: Move to next question
└── Log: Mark question as "STT_FAILED", score as 0

PROCEDURE: LLM FAILURE
├── Symptom: LLM times out (>5s) or returns invalid JSON
├── Recovery: Retry LLM with same prompt
├── If retry fails: Use fallback LLM (Gemini Flash API)
├── If fallback fails: Use pre-computed generic response
│   "Thank you for that answer. Let me move to the next question."
├── If 3 consecutive failures: Abort interview
└── Log: Mark as "LLM_FAILED", flag for human review

PROCEDURE: TTS FAILURE
├── Symptom: TTS returns no audio or garbled audio
├── Recovery: Retry TTS with same text
├── If retry fails: Use fallback TTS (browser-based Web Speech API)
├── If fallback fails: Display text on screen (mute avatar)
│   "We're experiencing audio issues. Please read the question
│   on screen and respond verbally."
└── Log: Mark as "TTS_DEGRADED"

PROCEDURE: METAHUMAN RENDERING FAILURE
├── Symptom: UE5 crashes or Pixel Streaming disconnects
├── Recovery: Restart UE5 instance, reconnect WebRTC
├── If recovery fails: Switch to audio-only mode
│   "We're experiencing a video issue. The interview will
│   continue with audio only."
├── If audio-only fails: Abort
└── Log: Mark as "RENDER_FAILED"

PROCEDURE: CANDIDATE DISCONNECT
├── Symptom: WebRTC disconnect, candidate's browser closes
├── Recovery: Wait 30s for reconnection
├── If reconnected: Resume from last state (state saved in Firestore)
├── If not reconnected: Email candidate with rejoin link
├── If no rejoin within 1 hour: Mark as ABORTED
└── Log: Mark disconnect timestamp, resume timestamp
```

---

## 17. GRACEFUL DEGRADATION — WHEN THINGS BREAK

### 17.1 Degradation Levels

```
DEGRADATION LEVELS:

LEVEL 0: FULL EXPERIENCE
├── MetaHuman rendering: Full quality
├── Audio: High quality (48kHz)
├── Animation: Full lip sync + expressions + head motion
├── Latency: <2s
└── Candidate experience: Optimal

LEVEL 1: MINOR DEGRADATION
├── MetaHuman rendering: Reduced quality (lower LOD)
├── Audio: Standard quality (16kHz)
├── Animation: Lip sync only (no expressions)
├── Latency: 2-4s
└── Candidate experience: Good (minor quality reduction)

LEVEL 2: MAJOR DEGRADATION
├── MetaHuman rendering: Static image + animated mouth
├── Audio: Compressed (8kHz)
├── Animation: Basic mouth open/close only
├── Latency: 4-6s
└── Candidate experience: Acceptable (clearly reduced)

LEVEL 3: AUDIO ONLY
├── MetaHuman rendering: Disabled (audio-only call)
├── Audio: Standard quality
├── Animation: None
├── Latency: 2-4s
└── Candidate experience: Acceptable (phone interview feel)

LEVEL 4: TEXT ONLY
├── MetaHuman rendering: Disabled
├── Audio: Disabled (both STT and TTS fail)
├── Animation: None
├── Interface: Chat-based (type questions, type answers)
├── Latency: 5-10s (LLM processing only)
└── Candidate experience: Poor but functional
```

---

## 18. CANDIDATE EXPERIENCE DESIGN — PSYCHOLOGICAL PRINCIPLES

### 18.1 Psychological Design Principles

```
PSYCHOLOGICAL PRINCIPLES FOR INTERVIEW FLOW:

1. PEAK-END RULE (Kahneman, 2000)
   ├── People judge experiences primarily by the peak moment
   │   and the ending, not the average
   ├── DESIGN IMPLICATION: Make the greeting warm and the farewell
   │   genuine. These disproportionately shape overall impression.
   └── Implementation: WARMUP state is 60s of pure warmth.
       WRAPUP state includes candidate questions + clear next steps.

2. FLOW STATE (Csikszentmihalyi, 1990)
   ├── People are most engaged when challenge matches skill level
   ├── DESIGN IMPLICATION: Adaptive difficulty keeps candidate in
   │   flow — not bored (too easy) or anxious (too hard)
   └── Implementation: Difficulty adaptation algorithm adjusts
       every 3 questions based on performance.

3. SOCIAL PRESENCE THEORY (Short, Williams & Christie, 1976)
   ├── Higher social presence → more engagement, more trust
   ├── DESIGN IMPLICATION: MetaHuman avatar with lip sync and
   │   expressions creates higher social presence than text or
   │   voice-only interfaces
   └── Implementation: Full MetaHuman rendering with Audio2Face
       or Convai animation.

4. COGNITIVE LOAD THEORY (Sweller, 1988)
   ├── Working memory is limited; excessive load reduces performance
   ├── DESIGN IMPLICATION: Don't overwhelm candidates with complex
   │   instructions, rapid question changes, or confusing UI
   └── Implementation: Simple instructions, one question at a time,
       clean UI, generous time limits.

5. RECIPROCITY PRINCIPLE (Cialdini, 1984)
   ├── When someone gives us something, we feel obligated to reciprocate
   ├── DESIGN IMPLICATION: When avatar gives encouragement and warmth,
   │   candidates feel more comfortable sharing openly
   └── Implementation: Active listening cues, acknowledgment of
       responses, encouragement for struggling candidates.

6. PROCESS FAIRNESS (Gilliland, 1993)
   ├── Perceived fairness of the PROCESS matters more than
   │   perceived fairness of the OUTCOME
   ├── DESIGN IMPLICATION: Consistent questions, clear rubric,
   │   transparent process, opportunity to ask questions
   └── Implementation: Same questions per role, explained format,
       candidate Q&A at end.
```

---

## 19. CONVERSATION DESIGN — PROMPT ENGINEERING FOR INTERVIEWS

### 19.1 System Prompt Architecture

```
SYSTEM PROMPT LAYERS:

LAYER 1: IDENTITY (who the avatar is)
├── Name, role, personality traits
├── Communication style and tone
└── Consistent across all interactions

LAYER 2: BEHAVIOR (what the avatar does)
├── Interview rules (one question at a time, etc.)
├── Follow-up logic (when and how to probe)
├── Scoring instructions (rubric, output format)
└── Emotional response mapping

LAYER 3: CONTEXT (what the avatar knows)
├── Current question and expected answers
├── Candidate's previous responses (conversation history)
├── Running scores and difficulty adjustment
├── Time remaining and question progress
└── Knowledge base (via RAG)

LAYER 4: CONSTRAINTS (what the avatar must NOT do)
├── Never reveal scoring criteria
├── Never break character
├── Never express personal opinions
├── Never ask inappropriate questions
├── Never give negative feedback directly
└── Never mention being an AI model
```

### 19.2 Response Quality Guidelines

```
AVATAR RESPONSE QUALITY GUIDELINES:

DO:
├── Acknowledge every response ("Thank you", "Good example", "I see")
├── Use the candidate's name occasionally (if known)
├── Vary acknowledgment phrases (don't repeat "Thank you" every time)
├── Mirror candidate's energy (enthusiastic → enthusiastic, calm → calm)
├── Use natural speech patterns (contractions, pauses, emphasis)
├── Show genuine curiosity ("That's interesting, tell me more")
└── Maintain professional warmth throughout

DO NOT:
├── Use robotic phrases ("Processing your response", "Analyzing answer")
├── Give explicit feedback ("That was wrong", "Correct answer")
├── Express frustration or impatience
├── Rush through questions
├── Ask multiple questions at once
├── Use jargon the candidate hasn't introduced
├── Break character or reference the AI system
└── Make assumptions about candidate's background

VARIETY IN ACKNOWLEDGMENTS:
├── "Thank you for that." / "Good, I appreciate that." / "I see."
├── "That's a great example." / "Interesting approach."
├── "Let me think about that... [pause] Alright, next question."
├── "Good. Now let me ask you about..."
└── "Thank you. I'd like to explore something different now."
```

---

## 20. INTERRUPTION HANDLING — WHEN CANDIDATE TALKS OVER AVATAR

### 20.1 Interruption Scenarios

```
INTERRUPTION HANDLING:

SCENARIO 1: Candidate interrupts question mid-delivery
├── Avatar stops speaking immediately (<100ms)
├── Switch to LISTENING
├── If question was >80% delivered: Treat as answered
├── If question was <80% delivered: After candidate finishes,
│   avatar says "To make sure we're on the same page, the
│   question was: [remaining part]"
└── Reasoning: Candidate may have anticipated the question
    and started answering early — that's a good sign

SCENARIO 2: Candidate interrupts follow-up
├── Avatar stops immediately
├── Listen to candidate's interjection
├── If it's a valid answer: Score it, move on
├── If it's a clarification: Address it, then continue
└── Reasoning: Candidate may have additional context to add

SCENARIO 3: Candidate interrupts avatar's acknowledgment
├── Avatar stops immediately
├── Listen to what candidate says
├── If candidate is adding to their answer: Score the combined response
├── If candidate is asking a question: Address it
└── Reasoning: Candidate may have thought of something important

SCENARIO 4: Candidate talks excessively (doesn't stop)
├── After 180 seconds of continuous speech:
│   Avatar gently interjects: "That's very thorough. Let me
│   ask you a follow-up on one specific point."
├── After 300 seconds: "Thank you, that's very comprehensive.
│   Let's move to the next question."
└── Never: Interrupt before 60 seconds (let them talk)
```

---

## 21. SILENCE MANAGEMENT — THINKING TIME & PROMPTS

### 21.1 Silence Handling Protocol

```
SILENCE HANDLING:

AFTER QUESTION DELIVERED:
├── 0-5 seconds: Normal thinking time. Avatar shows "listening" pose.
├── 5-15 seconds: Still normal. Avatar nods subtly (encouraging).
├── 15-30 seconds: Extended thinking. Avatar maintains patient expression.
├── 30-60 seconds: Level 1 prompt.
│   Avatar: "Take your time. I'm here when you're ready."
│   (Said gently, with warm expression)
├── 60-120 seconds: Level 2 prompt.
│   Avatar: "Would you like me to rephrase the question?"
│   (Offering help, not pressuring)
├── 120-180 seconds: Level 3 prompt.
│   Avatar: "We can skip this question if you'd prefer.
│   Just let me know." (Giving an out, not forcing)
├── 180+ seconds: Level 4 — auto-skip.
│   Avatar: "That's alright, let's move on to the next one."
│   (Graceful, no judgment, score as 0 for this question)

DURING ANSWER (mid-speech pause):
├── 0-500ms: Normal pause (sentence boundary)
├── 500ms-2s: Candidate may be thinking of next point. Wait.
├── 2-5s: Candidate may be done or thinking. Wait.
├── 5-10s: Likely done. Use context-aware endpointing.
│   (LLM checks: Does the response sound complete?)
└── 10s+: End of turn. Proceed to evaluation.

RESEARCH BASIS:
├── Arvey et al. (1990): Time pressure reduces performance by 0.2-0.4 SD
├── Skantze (2021): Optimal endpoint is 300-700ms after speech
├── TUMSphere (2024): Users accepted 2.9s latency when avatar
│   appeared engaged and patient
└── McCarthy & Goffin (2004): Patient interviewers reduce anxiety
```

---

## 22. EMOTIONAL INTELLIGENCE — AVATAR RESPONSE TO CANDIDATE STATE

### 22.1 Emotion Detection & Response

```
EMOTIONAL INTELLIGENCE IN INTERVIEW FLOW:

DETECTING CANDIDATE STATE (from audio analysis):
├── Speech pace: Fast → anxious/excited, Slow → uncertain/thinking
├── Volume: Loud → confident, Quiet → nervous/unsure
├── Filler words: Many → nervous, Few → confident
├── Hesitations: Frequent → uncertain, Rare → prepared
├── Pitch variation: High → engaged, Monotone → tired/disengaged
└── Content cues: "I don't know" → struggling, "Absolutely" → confident

AVATAR EMOTIONAL RESPONSES:

CANDIDATE APPEARS NERVOUS:
├── Avatar: Warmer tone, more encouraging
├── Expression: Gentle smile, relaxed posture
├── Words: "That's a good start" / "You're doing well"
├── Action: Slow down speech pace slightly
└── NEVER: "Don't be nervous" (makes it worse)

CANDIDATE APPEARS CONFIDENT:
├── Avatar: Match energy, professional and direct
├── Expression: Engaged, curious
├── Words: "Good, let's go deeper" / "Interesting, challenge me on this"
├── Action: Increase difficulty, ask harder follow-ups
└── NEVER: Be dismissive of confidence

CANDIDATE APPEARS FRUSTRATED:
├── Avatar: Calm, patient, understanding
├── Expression: Empathetic, neutral
├── Words: "I understand this is challenging" / "Let's try a different angle"
├── Action: Reduce difficulty, offer clarification
└── NEVER: Express frustration back or be condescending

CANDIDATE APPEARS BORED/DISENGAGED:
├── Avatar: More energetic, change question type
├── Expression: Brighter, more animated
├── Words: "Let's try something different" / "Here's an interesting scenario"
├── Action: Switch to situational/behavioral (more engaging than knowledge)
└── NEVER: Call out disengagement ("Are you paying attention?")

CANDIDATE SAYS "I DON'T KNOW":
├── Avatar: Warm, non-judgmental
├── Expression: Understanding, encouraging
├── Words: "That's okay. Let me try a different angle." OR
│         "No problem, let's move on to something else."
├── Action: Offer simpler version OR move to next question
├── NEVER: "You should know this" or "That's basic"
└── NEVER: Ask follow-up on "I don't know" (no signal, only stress)
```

---

## 23. ACCESSIBILITY & INCLUSIVITY DESIGN

### 23.1 Accessibility Features

```
ACCESSIBILITY DESIGN:

VISUAL ACCESSIBILITY:
├── High contrast UI for transcript display
├── Adjustable font size for on-screen text
├── Screen reader compatibility for lobby/wrapup UI
├── Color-blind safe indicators (not just red/green)
└── No reliance on color alone for state indication

AUDIO ACCESSIBILITY:
├── Real-time captions (STT transcript displayed on screen)
├── Adjustable TTS speed (candidate can request slower speech)
├── Visual indicators for when avatar is speaking vs listening
├── Option for text-only mode (if candidate is deaf/hard-of-hearing)
└── Sign language avatar option (future enhancement)

COGNITIVE ACCESSIBILITY:
├── Clear, simple instructions (8th-grade reading level)
├── One concept at a time (no multi-part questions)
├── Generous time limits (no time pressure)
├── Option to request clarification without penalty
├── Option to skip questions without penalty (limited skips)
└── Progress indicator (question N of 15)

LANGUAGE ACCESSIBILITY:
├── Support for non-native English speakers
├── Slower speech option
├── Simplified vocabulary option
├── No penalization for accent or grammar
└── STT models trained on diverse accents

NEURODIVERSITY ACCESSIBILITY:
├── Predictable structure (same flow every time)
├── Minimal sensory overload (clean UI, no flashy animations)
├── Option to see questions as text (not just audio)
├── Fidget-friendly: No penalty for movement or noise
└── Clear transitions between states (no abrupt changes)
```

---

## 24. ANALYTICS INSTRUMENTATION — WHAT TO MEASURE

### 24.1 Key Metrics

```
INTERVIEW FLOW METRICS:

CANDIDATE EXPERIENCE METRICS:
├── Total interview duration (target: 28-32 minutes)
├── Questions completed (target: 15/15)
├── Average response time per question
├── Silence events (>30s) per interview
├── Clarification requests per interview
├── Interruption count (avatar interrupted candidate)
├── Candidate-initiated terminations (abort rate)
└── Post-interview satisfaction score (if collected)

TECHNICAL PERFORMANCE METRICS:
├── STT word error rate (WER) per interview
├── LLM evaluation latency (p50, p95, p99)
├── TTS generation latency (p50, p95)
├── Audio2Face / Convai animation latency
├── End-to-end pipeline latency (p50, p95)
├── Filler phrase injection rate
├── Error rate per service
├── Reconnection events per interview
└── Degradation events per interview

ASSESSMENT QUALITY METRICS:
├── Score distribution (normal? skewed?)
├── Score variance across candidates (enough differentiation?)
├── Inter-question score correlation (are questions measuring different things?)
├── Dimension balance (are all 4 dimensions scored consistently?)
├── Difficulty adaptation effectiveness (do harder questions produce lower scores?)
├── Follow-up rate (what % of questions get follow-ups?)
└── Skip rate (what % of questions are skipped?)

BUSINESS METRICS:
├── Interviews per day (throughput)
├── Cost per interview
├── GPU utilization (VMs per concurrent interview)
├── Candidate completion rate (started → finished)
├── Pass rate by role
├── Correlation with human interviewer scores (if available)
└── Time-to-hire (from application to offer)
```

---

## 25. A/B TESTING FRAMEWORK — INTERVIEW FLOW EXPERIMENTS

### 25.1 Experiment Design

```
A/B TESTING FRAMEWORK:

EXPERIMENT TYPES:

1. PERSONA EXPERIMENTS
   ├── Variable: Avatar name, voice, personality
   ├── Metric: Candidate satisfaction, completion rate
   ├── Example: "Alex" (warm) vs "Jordan" (professional)
   └── Duration: 2 weeks, 200+ interviews per variant

2. QUESTION ORDER EXPERIMENTS
   ├── Variable: Question sequence within category
   ├── Metric: Score distribution, candidate performance
   ├── Example: Easy-first vs random vs hard-first
   └── Duration: 2 weeks, 200+ interviews per variant

3. DIFFICULTY ADAPTATION EXPERIMENTS
   ├── Variable: Adaptation aggressiveness
   ├── Metric: Score differentiation, candidate experience
   ├── Example: Conservative (±0.5) vs aggressive (±1.5)
   └── Duration: 4 weeks, 500+ interviews per variant

4. FOLLOW-UP DEPTH EXPERIMENTS
   ├── Variable: Max follow-ups per question
   ├── Metric: Assessment validity, interview duration
   ├── Example: 1 follow-up max vs 2 follow-ups max vs 3
   └── Duration: 2 weeks, 200+ interviews per variant

5. TIME LIMIT EXPERIMENTS
   ├── Variable: Per-question time limits
   ├── Metric: Response quality, candidate stress
   ├── Example: 60s vs 90s vs 120s for technical questions
   └── Duration: 2 weeks, 200+ interviews per variant

EXPERIMENT PROTOCOL:
├── Define hypothesis: "Changing X will improve Y by Z%"
├── Define variants: A (control) vs B (treatment)
├── Randomize: Assign candidates to A or B randomly
├── Measure: Collect metrics for both variants
├── Analyze: Statistical significance (p < 0.05)
├── Decide: Adopt B if significantly better, keep A otherwise
└── Document: Record all experiments and results
```

---

## 26. STATE MACHINE IMPLEMENTATION REFERENCE

### 26.1 State Machine Data Model

```
SESSION STATE (stored in Firestore):

{
  "session_id": "uuid",
  "candidate_id": "ref",
  "role_id": "ref",
  "state": "LISTENING",                    // Current state
  "previous_state": "QUESTION_DELIVERY",   // For recovery
  
  "config": {
    "interview_type": "mixed",
    "total_questions": 15,
    "duration_minutes": 30,
    "difficulty_base": 3,
    "difficulty_current": 3,
    "max_followups": 2
  },
  
  "progress": {
    "questions_asked": 7,
    "questions_answered": 6,
    "questions_skipped": 1,
    "current_question_id": "q_123",
    "current_followup_count": 0,
    "elapsed_seconds": 840,
    "remaining_seconds": 960
  },
  
  "scores": {
    "per_question": [
      {
        "question_id": "q_100",
        "scores": {"technical": 4, "communication": 3, "problem_solving": 4, "depth": 3},
        "weighted_score": 3.55,
        "followups": 1,
        "duration_seconds": 92
      }
    ],
    "running_averages": {
      "technical": 3.5,
      "communication": 3.2,
      "problem_solving": 3.8,
      "depth": 3.0,
      "overall": 3.4
    }
  },
  
  "conversation": [
    {"role": "avatar", "text": "Hello! Welcome...", "timestamp": "..."},
    {"role": "candidate", "text": "Thank you, excited to be here", "timestamp": "..."},
    ...
  ],
  
  "metadata": {
    "created_at": "timestamp",
    "started_at": "timestamp",
    "gpu_vm_id": "ref",
    "connection_quality": "good",
    "errors": [],
    "degradation_level": 0
  }
}
```

### 26.2 State Transition Function (Pseudocode)

```
STATE TRANSITION FUNCTION:

function transition(session, trigger, data):
    current_state = session.state
    
    match (current_state, trigger):
        
        case (WAITING, CANDIDATE_STARTS):
            session.state = CONNECTING
            init_webrtc(session)
            
        case (CONNECTING, CONNECTION_OK):
            session.state = WARMUP
            deliver_greeting(session)
            
        case (CONNECTING, CONNECTION_FAILED):
            if session.reconnect_count < 3:
                session.state = RECONNECT
                attempt_reconnect(session)
            else:
                session.state = ABORTED
                abort_interview(session, "connection_failed")
        
        case (WARMUP, CANDIDATE_READY):
            session.state = QUESTION_DELIVERY
            deliver_first_question(session)
            
        case (LISTENING, END_OF_TURN):
            session.state = EVALUATING
            evaluate_response(session, data.transcript)
            
        case (LISTENING, SILENCE_30S):
            session.state = TIMEOUT
            prompt_candidate(session, level=1)
            
        case (EVALUATING, FOLLOWUP_NEEDED):
            if session.progress.current_followup_count < 2:
                session.state = FOLLOWUP
                deliver_followup(session, data.followup_question)
            else:
                session.state = TRANSITION
                deliver_acknowledgment(session)
                
        case (EVALUATING, NEXT_QUESTION):
            session.state = TRANSITION
            deliver_acknowledgment(session)
            
        case (EVALUATING, ALL_DONE):
            session.state = WRAPUP
            begin_wrapup(session)
            
        case (TRANSITION, ACK_DELIVERED):
            session.state = QUESTION_DELIVERY
            deliver_next_question(session)
            
        case (WRAPUP, FAREWELL_DELIVERED):
            session.state = COMPLETED
            generate_report(session)
    
    # Save state to Firestore (every transition)
    save_session(session)
    log_transition(session, current_state, session.state, trigger)
```

---

## 27. INTERVIEW FLOW VARIANTS — BY ROLE TYPE

### 27.1 Role-Specific Configurations

```
ROLE: SOFTWARE ENGINEER (Backend)
├── Questions: 15, Duration: 30 min
├── Categories: 60% technical, 25% behavioral, 15% situational
├── Technical topics: System design, APIs, databases, distributed systems
├── Difficulty range: 2-5
└── Key assessment: Problem-solving approach, technical depth

ROLE: SOFTWARE ENGINEER (Frontend)
├── Questions: 15, Duration: 30 min
├── Categories: 55% technical, 25% behavioral, 20% situational
├── Technical topics: JavaScript, React, CSS, performance, accessibility
├── Difficulty range: 2-5
└── Key assessment: UI/UX thinking, attention to detail

ROLE: DATA SCIENTIST
├── Questions: 15, Duration: 35 min
├── Categories: 50% technical, 30% behavioral, 20% situational
├── Technical topics: Statistics, ML algorithms, data pipelines, experimentation
├── Difficulty range: 2-5
└── Key assessment: Statistical thinking, communication of complex ideas

ROLE: PRODUCT MANAGER
├── Questions: 12, Duration: 30 min
├── Categories: 25% technical, 40% behavioral, 35% situational
├── Technical topics: Basic technical literacy, data analysis, metrics
├── Difficulty range: 2-4
└── Key assessment: Strategic thinking, stakeholder management, prioritization

ROLE: DESIGNER (UX/UI)
├── Questions: 12, Duration: 30 min
├── Categories: 20% technical, 35% behavioral, 45% situational
├── Technical topics: Design systems, user research, prototyping, accessibility
├── Difficulty range: 2-4
└── Key assessment: Design thinking, user empathy, process

ROLE: DEVOPS / SRE
├── Questions: 15, Duration: 35 min
├── Categories: 65% technical, 20% behavioral, 15% situational
├── Technical topics: CI/CD, monitoring, incident response, infrastructure
├── Difficulty range: 2-5
└── Key assessment: Systems thinking, reliability mindset, troubleshooting
```

---

## 28. EDGE CASES & CORNER SCORING SCENARIOS

### 28.1 Edge Case Catalog

```
EDGE CASES:

EC1: CANDIDATE ANSWERS IN A DIFFERENT LANGUAGE
├── Detection: STT detects non-English speech
├── Response: "I appreciate your response. Could you please answer
│   in English so I can evaluate it properly?"
├── If continues: Score based on STT's best translation attempt
└── Log: Flag for human review

EC2: CANDIDATE READS FROM A SCRIPT
├── Detection: Unnaturally fluent, no pauses, no filler words
├── Response: Continue normally (don't call it out)
├── Mitigation: Ask follow-up that requires improvisation
│   "Can you give a different example?" (script won't have this)
└── Note: This is an assessment signal, not an error

EC3: CANDIDATE ASKS "IS THIS AN AI?"
├── Response: "I'm an AI-powered interviewer designed by Xobin
│   to conduct fair, consistent interviews. I'm here to assess
│   your skills in a structured way. Shall we continue?"
├── Never: Lie about being AI
├── Never: Break character into "I'm a large language model..."
└── Transition: Back to interview flow

EC4: CANDIDATE BECOMES HOSTILE
├── Detection: Aggressive language, raised voice, profanity
├── Response: Remain calm and professional
│   "I understand this can be frustrating. Would you like to
│   take a moment, or would you prefer to end the interview?"
├── If continues: "I think it's best if we pause here. Our team
│   will follow up with you. Thank you for your time."
├── Action: Transition to ABORTED, flag for human review
└── Never: Respond with hostility or defensiveness

EC5: CANDIDATE ASKS A QUESTION DURING THE INTERVIEW
├── If relevant to current question: Answer briefly, continue
├── If about the role/company: "That's a great question. I'll
│   make a note for the hiring team to address that. For now,
│   let's continue with the interview."
├── If about scoring: "I can't share specific scoring details,
│   but I can tell you that all candidates are evaluated on
│   the same criteria."
└── Save all candidate questions for inclusion in report

EC6: BACKGROUND NOISE (construction, baby crying, etc.)
├── Detection: STT confidence drops, noise detected
├── Response: "I'm having a bit of trouble hearing you clearly.
│   Would you like to take a moment to find a quieter spot?"
├── If continues: Do best with available audio, flag transcript
│   quality in report
└── Never: Penalize candidate for environmental factors

EC7: CANDIDATE ANSWERS A DIFFERENT QUESTION
├── Detection: LLM detects response doesn't match question topic
├── Response: "Thank you for that. To clarify, I was asking about
│   [rephrased question]. Could you address that specifically?"
├── If continues: Score what they said, note the mismatch
└── Research: This happens ~10% of the time in interviews

EC8: NETWORK FLUCTUATION DURING CRITICAL ANSWER
├── Detection: Packet loss spike during candidate speech
├── Response: If STT confidence < 50%: "I think I missed part of
│   your answer due to a connection issue. Could you repeat the
│   last part?"
├── If STT confidence > 50%: Process with available transcript
└── Log: Flag as "PARTIAL_AUDIO" in report

EC9: CANDIDATE COMPLETES INTERVIEW EARLY
├── Detection: Candidate says "I think that's all" before all questions
├── Response: "We have time for a few more questions if you're up for
│   it. Or we can wrap up here if you'd prefer."
├── If candidate wants to continue: Ask remaining questions
├── If candidate wants to stop: Proceed to WRAPUP
└── Score: Based on questions answered, weighted for coverage

EC10: CANDIDATE ASKS TO RESTART
├── Response: "I understand. Unfortunately, I can't restart the
│   interview from the beginning, but our team can schedule a
│   new session for you. Would you like to continue with this
│   one or end here?"
├── Action: If they want to end, transition to ABORTED
└── Note: This is rare but should be handled gracefully
```

---

## 29. QUALITY ASSURANCE — TESTING THE INTERVIEW FLOW

### 29.1 Testing Strategy

```
INTERVIEW FLOW TESTING:

TEST TYPE 1: UNIT TESTS (State Machine)
├── Test every state transition
├── Test all guard conditions
├── Test error state transitions
├── Test state persistence and recovery
└── Coverage: 100% of transitions

TEST TYPE 2: INTEGRATION TESTS (Pipeline)
├── Test STT → LLM → TTS → Animation flow
├── Test filler phrase injection timing
├── Test silence detection and prompting
├── Test interruption handling
├── Test reconnection and state recovery
└── Coverage: All critical paths

TEST TYPE 3: CONVERSATION TESTS (Quality)
├── Run 50+ simulated interviews with varied profiles
├── Score conversation quality (human evaluators)
├── Test question selection consistency
├── Test difficulty adaptation effectiveness
├── Test follow-up appropriateness
└── Coverage: All interview types and role configurations

TEST TYPE 4: LOAD TESTS (Scale)
├── Simulate 100 concurrent interviews
├── Measure latency under load
├── Test GPU VM allocation and release
├── Test Convai/ACE backend under load
└── Coverage: Peak expected load (100 concurrent)

TEST TYPE 5: ADVERSARIAL TESTS (Edge Cases)
├── Test all edge cases from Section 28
├── Test with noisy audio, accents, fast/slow speech
├── Test with adversarial candidates (hostile, evasive)
├── Test with incomplete transcripts, LLM failures
└── Coverage: All documented edge cases

TEST TYPE 6: CANDIDATE EXPERIENCE TESTS (UX)
├── Internal team runs through the full interview
├── External beta testers (10-20 people)
├── Collect qualitative feedback
├── Measure SUS score (target: >70, like TUMSphere's 76.4)
└── Coverage: Diverse demographics, roles, experience levels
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
├── Every transition logged and auditable
├── State persisted to Firestore (recoverable)
└── Implemented as deterministic FSM

ADAPTIVE DIFFICULTY:
├── Base difficulty: 3 (mid-level)
├── Adjustment: Every 3 questions based on performance
├── Range: 1-5 (never trivially easy or impossible)
└── Research-backed: Adaptive testing 30% more reliable (Wainer, 2000)

SCORING:
├── 4 dimensions: Technical, Communication, Problem-Solving, Depth
├── Each scored 0-5 with behavioral anchors
├── Weighted average with position adjustment
└── Research-backed: Structured interviews 2× more predictive (Schmidt & Hunter, 1998)

CANDIDATE EXPERIENCE:
├── Warm greeting (60 seconds)
├── Active listening cues throughout
├── Generous time limits (no rushing)
├── Graceful handling of silence, errors, and edge cases
├── Clear next steps at farewell
└── Research-backed: Warmth reduces anxiety 25% (McCarthy & Goffin, 2004)

KEY DESIGN DECISIONS:
├── Never reveal scoring criteria (legal + validity)
├── Never ask follow-up on "I don't know" (compassion + no signal)
├── Always acknowledge before next question (rapport)
├── Always allow candidate to ask questions at end (fairness)
├── Always save state on every transition (recovery)
└── Always degrade gracefully (never hard-crash mid-interview)
```

### 30.2 Implementation Priority

```
PRIORITY ORDER FOR IMPLEMENTATION:

P0 (Must have for MVP):
├── Core state machine (CREATED → WAITING → CONNECTING → WARMUP → 
│   QUESTION_DELIVERY → LISTENING → EVALUATING → TRANSITION → WRAPUP → COMPLETED)
├── Basic question selection (randomized within category)
├── Basic scoring (LLM evaluation with rubric)
├── Basic time management (per-question limits)
└── Basic error handling (reconnect, abort)

P1 (Must have for production):
├── Adaptive difficulty algorithm
├── Follow-up logic (2 follow-ups max)
├── Silence management (4-level prompting)
├── Filler phrase injection
├── Comprehensive error handling (all error states)
├── State persistence and recovery
└── Analytics instrumentation

P2 (Should have for quality):
├── Emotional intelligence (detect + respond to candidate state)
├── Accessibility features (captions, adjustable speed)
├── A/B testing framework
├── Multi-round support
├── Edge case handling (all 10 scenarios)
└── Conversation quality testing (SUS measurement)

P3 (Nice to have):
├── Advanced analytics (score correlation, question effectiveness)
├── Role-specific flow variants
├── Multi-language support
├── Candidate experience survey
└── Adaptive time management (adjust based on candidate pace)
```

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | April 15, 2026 | Engineering Team | Initial state machine design |
| 0.5 | April 18, 2026 | Engineering Team | Added research citations, scoring rubric |
| 0.9 | April 21, 2026 | Engineering Team | Added edge cases, testing strategy |
| 1.0 | April 22, 2026 | Engineering Team | Final — complete, research-backed |

---

## APPROVAL

| Role | Name | Signature | Date |
|---|---|---|---|
| Engineering Lead | _________________ | _________________ | ____/____/2026 |
| Product Owner | _________________ | _________________ | ____/____/2026 |
| I/O Psychology Advisor | _________________ | _________________ | ____/____/2026 |
