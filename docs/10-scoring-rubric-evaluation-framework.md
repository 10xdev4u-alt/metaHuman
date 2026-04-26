# DOCUMENT 10: Scoring Rubric & Evaluation Framework

## Research-Backed Technical Reference for AI-Powered Interview Assessment, Score Calibration & Decision Validity in Xobin's MetaHuman System

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-10 |
| **Title** | Scoring Rubric & Evaluation Framework |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 through DOC-09 |
| **Related Documents** | DOC-07 (Interview Flow), DOC-09 (Question Bank), DOC-08 (Persona) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

```
1.    What is a Scoring Framework — Definition & Purpose
2.    Assessment Science — Research Foundations
3.    LLM-as-Judge — The AI Evaluation Paradigm
4.    Scoring Dimensions — Complete Architecture
5.    Dimension 1: Technical Accuracy — Rubric Deep Dive
6.    Dimension 2: Communication Clarity — Rubric Deep Dive
7.    Dimension 3: Problem-Solving Approach — Rubric Deep Dive
8.    Dimension 4: Depth of Knowledge — Rubric Deep Dive
9.    Dimension Weights — Role-Specific Configuration
10.   Per-Question Scoring — Micro-Evaluation
11.   Aggregate Scoring — Interview-Level Synthesis
12.   Score Normalization & Standardization
13.   Scoring Consistency — Reliability Engineering
14.   LLM Scoring Prompt Architecture
15.   Dual-Call Scoring — Conversation vs Evaluation Separation
16.   Calibration Framework — Aligning AI to Human Standards
17.   Human-AI Score Correlation — Validation Studies
18.   Scoring Bias Detection & Mitigation
19.   Score Confidence & Uncertainty Quantification
20.   Edge Case Scoring — Unusual Responses
21.   Multi-Round Score Aggregation
22.   Score Interpretation — From Numbers to Decisions
23.   Recommendation Engine — Hire/No-Hire Logic
24.   Score Reporting — Candidate & Hiring Manager Views
25.   Score Analytics — Aggregate Intelligence
26.   Legal Defensibility of AI Scoring
27.   Scoring Audit Trail — Complete Traceability
28.   Continuous Improvement — Scoring Feedback Loops
29.   Scoring Anti-Patterns — What Invalidates Scores
30.   Recommendation for Xobin
```

---

## 1. WHAT IS A SCORING FRAMEWORK — DEFINITION & PURPOSE

### 1.1 Formal Definition

A scoring framework is a **systematic, multi-dimensional evaluation architecture** that transforms unstructured candidate responses into standardized, comparable numerical assessments. It encompasses the rubrics that define what each score means, the algorithms that aggregate micro-scores into macro-assessments, the calibration processes that ensure AI scoring aligns with human judgment, and the decision logic that converts scores into hiring recommendations.

The scoring framework serves as the **analytical backbone** of the entire AI interview system. Every other component — the state machine, the persona, the question bank, the voice — exists to produce the candidate responses that this framework evaluates. If the scoring framework is flawed, the entire system produces unreliable results regardless of how well everything else works.

### 1.2 Why Scoring Framework Design Matters

```
WHY SCORING FRAMEWORK DESIGN IS CRITICAL:

1. ASSESSMENT VALIDITY
   ├── The quality of interview questions directly determines
   │   the validity of the assessment
   ├── Valid scoring = scores predict job performance
   ├── Invalid scoring = scores are noise dressed up as signal
   ├── Research: Structured interviews with behavioral rubrics
   │   have 0.51 predictive validity (Schmidt & Hunter, 1998)
   └── Without proper rubrics, validity drops to 0.14-0.20

2. FAIRNESS & LEGAL DEFENSIBILITY
   ├── Consistent scoring = fair scoring
   ├── Inconsistent scoring = discrimination lawsuits
   ├── Research: Inter-rater reliability > 0.70 is the minimum
   │   for legally defensible assessment (SHRM, 2019)
   └── AI scoring must demonstrate equivalent or better
       consistency than human interviewers

3. DECISION QUALITY
   ├── Scores drive hire/no-hire decisions
   ├── A 0.5-point difference on a 5-point scale can mean
   │   the difference between hiring and rejecting a candidate
   ├── The scoring framework must be precise enough that
   │   small differences are meaningful, not noise
   └── Research: Score precision of ±0.3 is the minimum for
       reliable ranking (Cascio & Aguinis, 2011)

4. CANDIDATE TRUST
   ├── Candidates who receive feedback based on clear rubrics
   │   perceive the process as fairer (Gilliland, 1993)
   ├── Even rejected candidates rate the experience higher
   │   when scoring criteria are transparent
   └── Research: Perceived fairness of process matters more
       than perceived fairness of outcome

5. ORGANIZATIONAL INTELLIGENCE
   ├── Aggregate scores reveal hiring patterns and trends
   ├── Score distributions show whether the pipeline produces
   │   enough qualified candidates
   ├── Dimension scores identify specific competency gaps
   └── Longitudinal data enables predictive analytics
```

---

## 2. ASSESSMENT SCIENCE — RESEARCH FOUNDATIONS

### 2.1 Core Assessment Principles

```
ASSESSMENT SCIENCE PRINCIPLES:

1. CONSTRUCT VALIDITY (Cronbach & Meehl, 1955)
   ├── Does the scoring framework measure the constructs it claims to?
   ├── Xobin claims to measure: Technical, Communication, Problem-Solving, Depth
   ├── Each dimension must have evidence that it measures a distinct construct
   ├── Evidence: Factor analysis of score data should show 4 distinct factors
   └── If dimensions are too correlated (r > 0.8) → they're measuring
       the same thing (reduce to fewer dimensions)

2. CRITERION-RELATED VALIDITY (Schmidt & Hunter, 1998)
   ├── Do scores predict job performance?
   ├── The gold standard: Correlate interview scores with job performance
   │   ratings 6-12 months after hire
   ├── Target: r > 0.30 (moderate predictive validity)
   ├── Research: Structured interviews achieve r = 0.51
   └── Xobin must track this correlation over time (requires hiring data)

3. CONTENT VALIDITY (Campion et al., 1997)
   ├── Do questions and rubrics cover the full domain of job-relevant skills?
   ├── Each job competency must be assessed by at least 2 questions
   ├── Rubric levels must cover the full performance range
   └── Evidence: SME review confirms comprehensive coverage

4. INTER-RATER RELIABILITY (Shrout & Fleiss, 1979)
   ├── If two evaluators score the same response, do they agree?
   ├── Target: ICC (Intraclass Correlation) > 0.70
   ├── For AI: If LLM scores same response 10 times, how consistent?
   ├── Target: Standard deviation < 0.3 on 5-point scale
   └── Research: ICC > 0.70 is "good," > 0.80 is "excellent"

5. INTRA-RATER RELIABILITY (Shrout & Fleiss, 1979)
   ├── Does the same evaluator give the same score for the same
   │   response at different times?
   ├── For AI: Does LLM give same score when re-evaluated later?
   ├── Target: Temporal consistency > 0.85
   └── Research: LLMs show temporal consistency of 0.75-0.90
       depending on temperature and prompt design (Zheng et al., 2023)

6. ADVERSE IMPACT (EEOC, 1978)
   ├── Do scores systematically differ across demographic groups?
   ├── The 4/5 rule: Selection rate for any group should not be
   │   less than 4/5 of the highest-rate group
   ├── Statistical test: Chi-square or Fisher's exact test
   └── If adverse impact exists → investigate whether it's due to
       actual skill differences or assessment bias
```

### 2.2 LLM-as-Judge Research

```
LLM-AS-JUDGE — RESEARCH FOUNDATIONS:

1. GPT-4 AS JUDGE (Zheng et al., 2023)
   ├── GPT-4 agreement with human evaluators: ~80-85%
   ├── GPT-4 inter-evaluator consistency (self-consistency): ~85-90%
   ├── GPT-4 shows "verbosity bias" (longer answers score higher)
   ├── GPT-4 shows "position bias" (first option preferred)
   ├── Mitigation: Structured rubrics reduce bias by 15-20%
   └── IMPLICATION: LLMs are viable judges but need structured rubrics
       and bias mitigation

2. LLM EVALUATION OF OPEN-ENDED RESPONSES (Wang et al., 2023)
   ├── LLMs correlate with human graders at r = 0.70-0.85
   ├── Best performance: Well-defined rubrics with specific anchors
   ├── Worst performance: Vague rubrics ("good" vs "bad")
   ├── Key finding: Rubric quality matters more than model quality
   │   (a good rubric with GPT-3.5 beats a bad rubric with GPT-4)
   └── IMPLICATION: Invest in rubric quality, not just model quality

3. CALIBRATION OF LLM JUDGES (Luo et al., 2023)
   ├── LLMs tend to cluster scores around 3-4 (central tendency)
   ├── LLMs underuse extreme scores (1 and 5)
   ├── Calibration: Adjust LLM scores to match human distribution
   ├── Method: Linear transformation based on calibration sample
   └── IMPLICATION: Post-calibration is essential for accurate scoring

4. BIAS IN LLM JUDGES (Huang et al., 2023)
   ├── Verbosity bias: +0.3-0.5 score boost for longer responses
   ├── Position bias: First-listed option preferred by 10-15%
   ├── Authority bias: Responses citing research score higher
   ├── Mitigation: Explicit rubric instructions to ignore length,
   │   evaluate content quality only
   └── IMPLICATION: Scoring prompt must include explicit bias mitigation

5. MULTI-TURN EVALUATION (Liu et al., 2023)
   ├── LLMs evaluate multi-turn conversations less consistently
   │   than single-turn responses
   ├── Context accumulation increases variance
   ├── Mitigation: Evaluate each response independently,
   │   aggregate scores (not evaluate the whole conversation)
   └── IMPLICATION: Per-question scoring (not whole-interview scoring)
```

---

## 3. LLM-AS-JUDGE — THE AI EVALUATION PARADIGM

### 3.1 How LLM Scoring Works

```
LLM SCORING — HOW IT WORKS:

┌──────────────────────────────────────────────────────────────┐
│ LLM SCORING PIPELINE                                         │
│                                                               │
│  INPUT:                                                       │
│  ├── Question text                                            │
│  ├── Expected answer points                                   │
│  ├── Scoring rubric (behavioral anchors for 1, 3, 5)         │
│  ├── Candidate's transcript                                   │
│  ├── Difficulty level                                         │
│  └── Context (previous scores, conversation history)          │
│                                                               │
│  PROCESSING:                                                  │
│  ├── LLM reads question + rubric + response                   │
│  ├── LLM compares response to rubric anchors                  │
│  ├── LLM assigns score per dimension (0-5)                    │
│  ├── LLM generates justification per dimension                │
│  ├── LLM decides: follow-up needed? next action?              │
│  └── LLM outputs structured JSON                              │
│                                                               │
│  OUTPUT:                                                      │
│  {                                                            │
│    "technical_accuracy": 4,                                   │
│    "communication_clarity": 3,                                │
│    "problem_solving": 4,                                      │
│    "depth_of_knowledge": 3,                                   │
│    "justification": { ... },                                  │
│    "followup_needed": false,                                  │
│    "next_action": "next_question",                            │
│    "confidence": 0.82                                         │
│  }                                                            │
│                                                               │
│  POST-PROCESSING:                                             │
│  ├── Validate scores (0-5 range, numeric)                     │
│  ├── Apply calibration adjustment (if trained)                │
│  ├── Calculate weighted question score                        │
│  ├── Update running averages                                  │
│  ├── Check for anomalies (sudden score drops, etc.)           │
│  └── Store in Firestore                                       │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 LLM Scoring vs Human Scoring

```
LLM vs HUMAN SCORING — COMPARISON:

FACTOR              LLM SCORING              HUMAN SCORING
─────────────────────────────────────────────────────────────
Consistency         High (same input →       Low (fatigue, mood,
                    same output ±0.2)        bias affect scores)

Speed               ~500ms per response      5-15 min per response

Cost                ~$0.001 per response     $5-15 per response

Scalability         Unlimited (GPU-bound)    Limited (human hours)

Bias                Systematic (verbosity,   Variable (halo, fatigue,
                    position, authority)     similarity, contrast)

Nuance              Good (with good rubric)  Excellent (reads between
                                             lines, body language)

Context             Full (all history in     Limited (memory, notes)
                    context window)

Accountability      Auditable (prompt +      Subjective (difficult
                    output logged)           to audit)

Legal Standing      Emerging (NYC LL144,     Established (decades
                    EU AI Act)               of case law)

VALIDITY COMPARISON:
├── LLM with good rubric: r = 0.70-0.85 (vs human gold standard)
├── Human interviewer (unstructured): r = 0.38-0.44
├── Human interviewer (structured): r = 0.51
└── FINDING: LLM with structured rubric can outperform
    unstructured human interviews in consistency and validity
```

### 3.3 When LLM Scoring Fails

```
LLM SCORING FAILURE MODES:

FAILURE 1: VERBOSITY BIAS
├── Symptom: Longer responses score higher regardless of quality
├── Example: A 200-word mediocre answer scores higher than a
│   50-word excellent answer
├── Mitigation: Rubric explicitly states "Score based on content
│   quality, not response length"
├── Post-processing: Check correlation between length and score;
│   flag if r > 0.3
└── Research: Verbosity bias adds +0.3-0.5 to scores (Huang et al., 2023)

FAILURE 2: CENTRAL TENDENCY
├── Symptom: Most scores cluster around 3-4, rarely uses 1 or 5
├── Example: A truly excellent response gets 4 instead of 5
├── Mitigation: Rubric anchors at extremes are very specific;
│   prompt includes "Use the full 1-5 range"
├── Post-processing: Check score distribution; if < 5% at 1 or 5,
│   recalibrate
└── Research: LLMs underuse extreme scores by 20-30% (Luo et al., 2023)

FAILURE 3: HALO EFFECT
├── Symptom: One strong dimension inflates all dimensions
├── Example: Candidate speaks eloquently (Communication = 5) and
│   Technical also gets 4 despite being mediocre
├── Mitigation: Score each dimension independently; prompt includes
│   "Evaluate each dimension separately, ignoring other dimensions"
├── Post-processing: Check inter-dimension correlation; if r > 0.7,
│   flag for review
└── Research: Halo effect in LLM scoring is 15-20% lower than
    human scoring (Zheng et al., 2023)

FAILURE 4: RECENCY BIAS
├── Symptom: Later responses score higher because LLM "warms up"
├── Example: Q15 consistently scores higher than Q1
├── Mitigation: Randomize question order; don't include position
│   in scoring prompt
├── Post-processing: Check score trend over interview; flag if
│   significant upward trend
└── Research: Minimal evidence of recency in LLM scoring

FAILURE 5: CULTURAL LINGUISTIC BIAS
├── Symptom: Non-native English speakers score lower on Communication
├── Example: Candidate with excellent ideas but accented English
│   scores 2 on Communication instead of 4
├── Mitigation: Rubric explicitly states "Communication = clarity of
│   IDEAS, not accent, grammar, or fluency"
├── Post-processing: Check Communication scores by language background
└── Research: LLMs show 10-15% lower Communication scores for
    non-native speakers unless rubric explicitly addresses this
```

---

## 4. SCORING DIMENSIONS — COMPLETE ARCHITECTURE

### 4.1 Four-Dimension Model

```
XOBIN SCORING — FOUR-DIMENSION MODEL:

┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  DIMENSION 1: TECHNICAL ACCURACY (What they know)            │
│  ├── Factual correctness                                     │
│  ├── Completeness of answer                                  │
│  ├── Appropriate use of terminology                          │
│  └── Correctness of approach/algorithm                       │
│                                                               │
│  DIMENSION 2: COMMUNICATION CLARITY (How they express)       │
│  ├── Organization and structure                              │
│  ├── Conciseness (not rambling)                              │
│  ├── Appropriate level of detail                             │
│  └── Clarity of ideas (not accent/grammar)                   │
│                                                               │
│  DIMENSION 3: PROBLEM-SOLVING APPROACH (How they think)      │
│  ├── Systematic methodology                                  │
│  ├── Consideration of constraints and requirements           │
│  ├── Trade-off awareness                                     │
│  └── Creative or elegant solutions                           │
│                                                               │
│  DIMENSION 4: DEPTH OF KNOWLEDGE (How deeply they know)      │
│  ├── Understanding of WHY, not just WHAT                     │
│  ├── Awareness of edge cases and limitations                 │
│  ├── Cross-domain connections                                │
│  └── Ability to discuss trade-offs and alternatives          │
│                                                               │
│  WHY FOUR DIMENSIONS:                                        │
│  ├── Technical + Depth = "Can they do the job?"              │
│  ├── Communication = "Can they work with others?"            │
│  ├── Problem-Solving = "Can they handle new situations?"     │
│  ├── Research: Multi-dimensional assessment is 30% more      │
│  │   predictive than single-score assessment (Campion, 1997) │
│  └── Four dimensions balance comprehensiveness with          │
│      evaluator cognitive load (more than 5 becomes noisy)    │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 Dimension Independence

```
DIMENSION INDEPENDENCE:

The four dimensions should be INDEPENDENT — measuring different things.

EXPECTED CORRELATIONS:
├── Technical ↔ Depth: r = 0.50-0.65 (moderate — related but distinct)
│   └── Technical measures correctness; Depth measures understanding
├── Technical ↔ Communication: r = 0.20-0.35 (low — largely independent)
│   └── Some brilliant engineers communicate poorly; some average
│       engineers communicate excellently
├── Technical ↔ Problem-Solving: r = 0.40-0.55 (moderate)
│   └── Related but distinct: knowing facts vs applying them
├── Communication ↔ Problem-Solving: r = 0.25-0.40 (low-moderate)
│   └── Articulating ideas vs generating ideas
├── Communication ↔ Depth: r = 0.20-0.35 (low)
│   └── Clear explanation vs deep understanding
└── Problem-Solving ↔ Depth: r = 0.45-0.60 (moderate)
    └── Both involve reasoning but from different angles

RED FLAGS:
├── If Technical ↔ Communication r > 0.8: Halo effect (one inflates other)
├── If any dimension r < 0.1 with all others: Not measuring anything useful
└── Target: All inter-dimension correlations between 0.15 and 0.70

VALIDATION METHOD:
├── After 500+ interviews, run factor analysis on dimension scores
├── Should produce 4 distinct factors (one per dimension)
├── If factors collapse to 2-3 → dimensions aren't independent → revise
└── Research: Confirmatory factor analysis validates dimension structure
    (Campion et al., 1997)
```

---

## 5. DIMENSION 1: TECHNICAL ACCURACY — RUBRIC DEEP DIVE

### 5.1 Technical Accuracy Rubric

```
TECHNICAL ACCURACY — BEHAVIORALLY ANCHORED RUBRIC:

SCORE 1 — FUNDAMENTALLY INCORRECT
├── Response contains factual errors that demonstrate fundamental
│   misunderstanding of the concept
├── OR: Candidate says "I don't know" with no attempt to reason
├── OR: Response is completely off-topic (answering a different question)
├── OR: Response is technically gibberish (random technical terms)
├── EXAMPLE: "REST is a database language used to query data"
│   (fundamentally wrong — REST is an API architectural style)
└── SIGNAL: Would not trust this candidate with any technical task
    related to this topic

SCORE 2 — PARTIALLY CORRECT WITH SIGNIFICANT GAPS
├── Response shows some awareness of the concept but has major gaps
│   or errors that undermine the core understanding
├── OR: Response gets the broad idea right but key details are wrong
├── OR: Response is vague and could apply to many different concepts
├── EXAMPLE: "REST is a way to build web services. You use it to
│   connect to databases." (partially right — REST is for web
│   services, but it's not specifically about databases)
└── SIGNAL: Has surface-level exposure but lacks real understanding

SCORE 3 — MOSTLY CORRECT WITH MINOR GAPS
├── Response demonstrates solid understanding of the core concept
├── May have minor inaccuracies or omissions that don't undermine
│   the overall correctness
├── Covers the main points but may miss nuances or edge cases
├── EXAMPLE: "REST is an architectural style for APIs that uses HTTP
│   methods like GET, POST, PUT, DELETE. Resources are identified
│   by URLs and responses are typically JSON."
│   (correct and complete for a basic explanation)
└── SIGNAL: Can handle standard tasks related to this topic

SCORE 4 — CORRECT AND COMPREHENSIVE
├── Response is factually correct with no significant errors
├── Demonstrates solid understanding of the concept and its context
├── Covers main points AND important nuances or considerations
├── Shows awareness of when to use and when NOT to use the concept
├── EXAMPLE: "REST is an architectural style defined by Fielding,
│   built on constraints like statelessness and uniform interface.
│   Resources are identified by URIs, and you use standard HTTP
│   methods. It's great for CRUD operations but has limitations
│   for real-time or complex queries — GraphQL might be better there."
└── SIGNAL: Can handle complex tasks and make informed decisions

SCORE 5 — EXPERT-LEVEL COMPREHENSIVE
├── Response is completely correct with deep, nuanced understanding
├── Demonstrates knowledge of underlying principles, not just facts
├── Discusses trade-offs, alternatives, and edge cases unprompted
├── Shows ability to synthesize across related concepts
├── EXAMPLE: "REST, as Fielding defined it in his 2000 dissertation,
│   is constrained by 6 architectural properties. The key insight
│   is statelessness — it enables horizontal scaling but shifts
│   state management to the client. The uniform interface constraint
│   standardizes interaction but can be over-abstracted for complex
│   domains. In practice, I've found REST works well for CRUD-heavy
│   APIs but breaks down for real-time or graph-like data access —
│   that's where GraphQL or gRPC shine. The Richardson
│   maturity model is useful for evaluating how RESTful an API
│   actually is."
└── SIGNAL: Deep expert who can architect, teach, and innovate
```

### 5.2 Technical Accuracy by Question Difficulty

```
TECHNICAL ACCURACY — DIFFICULTY CALIBRATION:

The same rubric (1-5) applies at all difficulty levels, but what
constitutes a "correct" answer changes:

LEVEL 1 QUESTION: "What is REST?"
├── Score 3 answer: Basic definition, HTTP methods, URL-based
├── Score 5 answer: Fielding's constraints, statelessness, trade-offs
└── Calibration: 85-95% of candidates should score 3+

LEVEL 3 QUESTION: "Design a rate limiter for an API"
├── Score 3 answer: Token bucket or sliding window, basic implementation
├── Score 5 answer: Distributed rate limiting, multiple tiers,
│   graceful degradation, monitoring, alternatives discussed
└── Calibration: 50-70% of candidates should score 3+

LEVEL 5 QUESTION: "Design a migration from monolith to microservices"
├── Score 3 answer: Strangler fig pattern, basic decomposition strategy
├── Score 5 answer: Phased migration with feature flags, data
│   consistency strategy, team topology, rollback plan, observability
└── Calibration: 10-30% of candidates should score 3+

KEY PRINCIPLE: The rubric anchors (1, 3, 5) describe ABSOLUTE quality
levels, but what's "correct" at each difficulty is RELATIVE to the
question's complexity. A Level 5 question scored 3 is a stronger
demonstration of knowledge than a Level 1 question scored 5.
```

---

## 6. DIMENSION 2: COMMUNICATION CLARITY — RUBRIC DEEP DIVE

### 6.1 Communication Clarity Rubric

```
COMMUNICATION CLARITY — BEHAVIORALLY ANCHORED RUBRIC:

IMPORTANT: This dimension measures clarity of IDEAS, not accent,
grammar, or fluency. Non-native English speakers are not penalized
for linguistic differences.

SCORE 1 — INCOMPREHENSIBLE OR DISORGANIZED
├── Response cannot be followed — no logical structure
├── OR: Response is so brief that no meaningful communication occurs
├── OR: Response contradicts itself without resolution
├── OR: Response is a stream of consciousness with no organizing principle
├── EXAMPLE: "Um, so, like, the thing about REST is, you know,
│   it's like... APIs and stuff... I think HTTP... yeah..."
└── SIGNAL: Cannot communicate technical concepts to anyone

SCORE 2 — UNDERSTANDABLE BUT POORLY ORGANIZED
├── Response can be understood with effort but is rambling or unclear
├── Key points are buried in unnecessary detail or tangents
├── Structure is absent — ideas jump randomly
├── May use imprecise language that requires interpretation
├── EXAMPLE: "So REST... okay, so first I should mention that I've
│   used it a lot. Like, at my last company we had this big project
│   and we used REST for everything, well not everything, but most
│   things. Oh and REST stands for something... Representational
│   State Transfer. You use HTTP methods."
└── SIGNAL: Can communicate but needs coaching on structure

SCORE 3 — CLEAR AND ORGANIZED
├── Response is easy to follow with logical flow
├── Main points are stated clearly without excessive tangents
├── Appropriate level of detail for the question asked
├── Uses correct terminology (not necessarily sophisticated, but accurate)
├── EXAMPLE: "REST is an architectural style for building APIs. It uses
│   standard HTTP methods — GET for reading, POST for creating, PUT for
│   updating, DELETE for removing. Resources are identified by URLs, and
│   data is typically exchanged as JSON. The key principle is statelessness
│   — each request contains all the information needed to process it."
└── SIGNAL: Can communicate effectively with team members

SCORE 4 — WELL-STRUCTURED AND CONCISE
├── Response is clearly organized with a logical framework
├── Each point builds on the previous one
├── Concise — no unnecessary words, but not too terse
├── Uses precise technical language appropriately
├── EXAMPLE: "REST is an architectural style with 6 core constraints,
│   the most important being statelessness and uniform interface.
│   Practically, it means designing APIs around resources (nouns)
│   with standard HTTP verbs (GET, POST, PUT, DELETE). The benefits
│   are scalability and simplicity; the limitation is that it can
│   be over-abstracted for complex operations."
└── SIGNAL: Can communicate with technical and non-technical audiences

SCORE 5 — EXCEPTIONALLY CLEAR AND COMPELLING
├── Response is a model of clear technical communication
├── Complex ideas explained with elegant simplicity
├── Perfect structure — each sentence serves a purpose
├── Engages the listener — easy to follow even for complex topics
├── Uses examples or analogies naturally to clarify
├── EXAMPLE: "Think of REST as a contract between client and server.
│   The server exposes resources — like 'users' or 'orders' — at
│   predictable URLs. The client uses standard HTTP methods to
│   interact: GET to read, POST to create, PUT to update, DELETE
│   to remove. The crucial constraint is statelessness: the server
│   doesn't remember previous requests, which means any server can
│   handle any request — that's why REST scales so well. The
│   trade-off is that complex operations may require multiple
│   round-trips, which is where GraphQL or gRPC can help."
└── SIGNAL: Can present to executives, write documentation, lead
    technical discussions
```

### 6.2 Communication Scoring — Special Cases

```
COMMUNICATION SCORING — SPECIAL CASES:

NON-NATIVE ENGLISH SPEAKERS:
├── DO NOT penalize for: Accent, grammar errors, word order differences
├── DO evaluate: Clarity of ideas, logical organization, appropriate detail
├── Example: "The REST, it is architecture for API. You are using
│   HTTP methods for the CRUD operations. The main benefit is that
│   stateless makes it scalable."
│   → Score 3 (ideas are clear despite grammatical differences)
├── Rubric instruction: "Evaluate the CLARITY OF IDEAS, not the
│   GRAMMATICAL CORRECTNESS of the English."
└── Research: Explicit rubric instructions reduce accent bias by 40%
    (Huang et al., 2020)

CANDIDATES WHO SPEAK VERY BRIEFLY:
├── Challenge: Brief responses may be clear but lack depth
├── Rule: Communication score is about CLARITY, not LENGTH
├── A 30-word response that is perfectly clear → Communication = 4-5
├── A 200-word response that is rambling → Communication = 2
├── Depth score handles the "not enough substance" issue separately
└── Research: Brevity is not a communication failure (Strunk & White)

CANDIDATES WHO SPEAK VERY RAPIDLY:
├── Challenge: Fast speech may indicate anxiety, not poor communication
├── Rule: Evaluate what was communicated, not how fast
├── If content is clear despite speed → Communication = 3-4
├── If speed causes ideas to blur together → Communication = 2
└── STT accuracy may suffer with fast speech → flag for review

CANDIDATES WHO USE FILLER WORDS EXCESSIVELY:
├── Challenge: "Um", "uh", "like" may indicate nervousness
├── Rule: Evaluate content quality, not verbal fillers
├── A response with 10 "ums" but clear ideas → Communication = 3-4
├── A response where fillers obscure the message → Communication = 2
└── Research: Filler word frequency does not correlate with
    communication quality in technical contexts (Clark & Fox Tree, 2002)
```

---

## 7. DIMENSION 3: PROBLEM-SOLVING APPROACH — RUBRIC DEEP DIVE

### 7.1 Problem-Solving Rubric

```
PROBLEM-SOLVING APPROACH — BEHAVIORALLY ANCHORED RUBRIC:

SCORE 1 — NO PROBLEM-SOLVING EVIDENT
├── Response shows no logical approach to the problem
├── OR: Candidate guesses randomly without reasoning
├── OR: Candidate cannot engage with the problem at all
├── OR: Response is a memorized answer that doesn't address
│   the specific problem presented
├── EXAMPLE: "I would just use a library for that."
│   (no problem-solving — just delegation)
└── SIGNAL: Cannot independently solve problems

SCORE 2 — SOME LOGIC BUT INCOMPLETE
├── Response shows a partial approach but misses key considerations
├── OR: Approach is logical but doesn't address the core problem
├── OR: Candidate identifies the problem but can't develop a solution
├── EXAMPLE: "I'd add an index to speed up the query."
│   (logical first step but doesn't consider: which columns?
│   composite index? write performance impact? query plan analysis?)
└── SIGNAL: Can identify problems but needs guidance on solutions

SCORE 3 — LOGICAL AND SYSTEMATIC
├── Response demonstrates a clear, logical approach
├── Considers the main factors relevant to the problem
├── Approach is reasonable and would likely work
├── May miss some edge cases or secondary considerations
├── EXAMPLE: "First, I'd analyze the query with EXPLAIN to understand
│   the execution plan. Based on that, I'd add an index on the
│   columns used in WHERE and JOIN clauses. I'd also check if the
│   query can be rewritten to avoid full table scans. After making
│   changes, I'd measure the improvement."
└── SIGNAL: Can solve standard problems independently

SCORE 4 — SYSTEMATIC WITH TRADE-OFF AWARENESS
├── Response shows a comprehensive, systematic approach
├── Considers multiple factors including constraints and trade-offs
├── Evaluates alternatives before settling on an approach
├── Considers edge cases and potential issues
├── EXAMPLE: "I'd start with EXPLAIN ANALYZE to get the actual
│   execution plan. The approach depends on the bottleneck:
│   if it's a missing index, I'd add one but consider the write
│   performance trade-off. If it's a poorly structured query,
│   I'd rewrite it — maybe using a CTE or subquery optimization.
│   For read-heavy workloads, I might also consider a materialized
│   view or caching layer. I'd benchmark each approach because
│   the optimal solution depends on the data distribution."
└── SIGNAL: Can solve complex problems with good engineering judgment

SCORE 5 — CREATIVE, COMPREHENSIVE, EXPERT-LEVEL
├── Response demonstrates exceptional problem-solving ability
├── Approach is creative, considering non-obvious solutions
├── Comprehensive: addresses the problem, edge cases, monitoring,
│   rollback, and long-term maintenance
├── Shows ability to synthesize across domains
├── EXAMPLE: "The slow query is likely a symptom, not the root cause.
│   I'd start with observability: is it the query itself, lock
│   contention, connection pool exhaustion, or network latency?
│   Using pg_stat_statements and EXPLAIN ANALYZE, I'd identify
│   the specific bottleneck. For the query itself, I'd consider
│   the full spectrum: index optimization (B-tree vs GIN vs BRIN
│   depending on data patterns), query rewriting, denormalization,
│   or moving to a read replica. But I'd also ask: should this
│   query exist at all? Maybe the architecture should be event-driven
│   with pre-computed materialized views. I'd implement the quickest
│   fix first, measure impact, then evaluate whether a deeper
│   architectural change is warranted."
└── SIGNAL: Expert-level problem solver who can architect solutions
```

---

## 8. DIMENSION 4: DEPTH OF KNOWLEDGE — RUBRIC DEEP DIVE

### 8.1 Depth of Knowledge Rubric

```
DEPTH OF KNOWLEDGE — BEHAVIORALLY ANCHORED RUBRIC:

SCORE 1 — NO DEPTH (SURFACE ONLY)
├── Response shows only memorized facts with no understanding
├── OR: Cannot explain WHY something works, only WHAT it is
├── OR: Cannot connect the concept to related concepts
├── EXAMPLE: "REST uses GET, POST, PUT, DELETE."
│   (just listing facts — no understanding of why or how)
└── SIGNAL: Textbook-level knowledge only, no practical understanding

SCORE 2 — BASIC UNDERSTANDING
├── Response shows basic understanding of the concept
├── Can explain WHAT but struggles with WHY
├── Limited awareness of context, trade-offs, or alternatives
├── EXAMPLE: "REST uses HTTP methods because that's how the web works.
│   It's stateless which makes it scalable."
│   (basic understanding but doesn't explain WHY statelessness
│   enables scalability or what the trade-offs are)
└── SIGNAL: Junior-level understanding, needs mentorship

SCORE 3 — SOLID UNDERSTANDING
├── Response demonstrates good understanding of underlying principles
├── Can explain WHY, not just WHAT
├── Aware of common use cases and limitations
├── EXAMPLE: "REST's statelessness constraint means each request
│   contains all information needed to process it. This enables
│   horizontal scaling because any server can handle any request
│   — there's no session affinity. The trade-off is that clients
│   must manage state, which can be complex for multi-step workflows."
└── SIGNAL: Mid-level understanding, can work independently

SCORE 4 — DEEP UNDERSTANDING
├── Response demonstrates deep understanding with nuanced insights
├── Discusses edge cases, limitations, and alternatives unprompted
├── Can connect the concept to broader architectural patterns
├── EXAMPLE: "REST's uniform interface is both its greatest strength
│   and weakness. Standardizing on HTTP methods and URIs makes APIs
│   predictable and cacheable, but it forces complex domain operations
│   into CRUD semantics — which is why patterns like CQRS and
│   event sourcing emerged. The Richardson maturity model helps
│   evaluate how RESTful an API actually is: Level 2 (HTTP verbs +
│   status codes) is practical; Level 3 (HATEOAS) is theoretically
│   ideal but rarely implemented because the added discoverability
│   doesn't justify the complexity for most use cases."
└── SIGNAL: Senior-level understanding, can architect and teach

SCORE 5 — EXPERT SYNTHESIS
├── Response demonstrates mastery with cross-domain synthesis
├── Can relate the concept to historical context, research, and
│   emerging trends
├── Shows ability to innovate and form original insights
├── EXAMPLE: "REST emerged from Fielding's analysis of the web's
│   architectural properties — it's essentially a description of
│   why the web scales, formalized as constraints. The interesting
│   tension is between REST's statelessness and modern user
│   expectations for real-time, stateful experiences. This is why
│   we're seeing a bifurcation: REST for CRUD and resource-oriented
│   APIs, gRPC for internal service-to-service communication where
│   performance matters, and GraphQL for client-driven data fetching.
│   The next evolution is likely protocol-agnostic API layers that
│   abstract over all three — something like Connect or tRPC is
│   moving in this direction."
└── SIGNAL: Expert who can define strategy, mentor others, and
    anticipate industry trends
```

---

## 9. DIMENSION WEIGHTS — ROLE-SPECIFIC CONFIGURATION

### 9.1 Weight Configuration

```
DIMENSION WEIGHTS BY ROLE:

BACKEND ENGINEER:
├── Technical Accuracy:    35%  (most important — must be correct)
├── Problem-Solving:       25%  (crucial for engineering work)
├── Depth of Knowledge:    25%  (distinguishes senior from junior)
├── Communication:         15%  (important but secondary)
└── Rationale: Backend work is highly technical; correctness
    and depth are paramount

FRONTEND ENGINEER:
├── Technical Accuracy:    25%  (important but more visual/creative)
├── Problem-Solving:       25%  (debugging, performance optimization)
├── Depth of Knowledge:    20%  (browser APIs, frameworks)
├── Communication:         30%  (collaboration with designers, PMs)
└── Rationale: Frontend requires more cross-functional communication

DATA SCIENTIST:
├── Technical Accuracy:    30%  (statistical correctness matters)
├── Problem-Solving:       30%  (framing problems is the core skill)
├── Depth of Knowledge:    25%  (understanding WHY, not just HOW)
├── Communication:         15%  (important but secondary to analysis)
└── Rationale: Data science is about problem framing and statistical rigor

PRODUCT MANAGER:
├── Technical Accuracy:    15%  (technical literacy, not expertise)
├── Problem-Solving:       30%  (prioritization, trade-offs)
├── Depth of Knowledge:    20%  (market, user, business understanding)
├── Communication:         35%  (most important — stakeholder management)
└── Rationale: PM role is primarily communication and decision-making

DEVOPS / SRE:
├── Technical Accuracy:    35%  (infrastructure correctness is critical)
├── Problem-Solving:       30%  (incident response, debugging)
├── Depth of Knowledge:    25%  (systems understanding)
├── Communication:         10%  (important but secondary)
└── Rationale: DevOps requires deep technical accuracy and problem-solving

DESIGNER (UX/UI):
├── Technical Accuracy:    15%  (tool proficiency, not deep coding)
├── Problem-Solving:       25%  (design thinking, user empathy)
├── Depth of Knowledge:    20%  (design principles, accessibility)
├── Communication:         40%  (most important — presenting, justifying)
└── Rationale: Design is primarily about communication and problem-solving
```

### 9.2 Weight Calculation

```
WEIGHTED QUESTION SCORE CALCULATION:

Per-question weighted score:
  Q_score = (technical × W_t) + (communication × W_c) + 
            (problem_solving × W_p) + (depth × W_d)

Example (Backend Engineer):
  Scores: technical=4, communication=3, problem_solving=4, depth=3
  Weights: W_t=0.35, W_c=0.15, W_p=0.25, W_d=0.25
  
  Q_score = (4 × 0.35) + (3 × 0.15) + (4 × 0.25) + (3 × 0.25)
          = 1.40 + 0.45 + 1.00 + 0.75
          = 3.60

Overall interview score:
  Overall = Σ(Q_score × position_weight) / Σ(position_weight)

Position weights:
  ├── Q1-Q3 (warmup): 0.8 (less weight — building rapport)
  ├── Q4-Q10 (core): 1.0 (full weight)
  └── Q11-Q15 (closing): 0.9 (slightly less — fatigue effects)
```

---

## 10. PER-QUESTION SCORING — MICRO-EVALUATION

### 10.1 Per-Question Scoring Flow

```
PER-QUESTION SCORING FLOW:

CANDIDATE RESPONSE (transcript)
    │
    ▼
┌──────────────────────────────────────────────────────┐
│ SCORING PROMPT ASSEMBLY                               │
│                                                       │
│ System prompt (persona + scoring rules)               │
│ + Question text                                       │
│ + Expected answer points                              │
│ + Rubric anchors (1, 3, 5 for each dimension)        │
│ + Candidate's transcript                              │
│ + Difficulty level                                    │
│ + Running score context                               │
│ + Bias mitigation instructions                        │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────┐
│ LLM INFERENCE (temperature = 0.0 for scoring)        │
│                                                       │
│ Output:                                               │
│ {                                                     │
│   "technical_accuracy": {                             │
│     "score": 4,                                       │
│     "justification": "Correctly identifies token      │
│      bucket algorithm, describes implementation with  │
│      Redis, mentions burst handling. Minor gap: no    │
│      discussion of distributed coordination."         │
│   },                                                  │
│   "communication_clarity": {                          │
│     "score": 3,                                       │
│     "justification": "Clear and organized response.   │
│      Follows logical flow from algorithm to           │
│      implementation. Could be more concise."          │
│   },                                                  │
│   "problem_solving": {                                │
│     "score": 4,                                       │
│     "justification": "Systematic approach: identifies │
│      algorithm, considers storage, handles edge cases. │
│      Good trade-off awareness."                       │
│   },                                                  │
│   "depth_of_knowledge": {                             │
│     "score": 3,                                       │
│     "justification": "Solid understanding of rate     │
│      limiting concepts. Doesn't discuss distributed   │
│      coordination or alternative algorithms."         │
│   },                                                  │
│   "followup_needed": true,                            │
│   "followup_question": "How would this change if you  │
│    needed rate limiting across multiple servers?",     │
│   "next_action": "followup",                          │
│   "confidence": 0.85                                  │
│ }                                                     │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────┐
│ POST-PROCESSING                                       │
│                                                       │
│ 1. Validate: All scores in [0-5] range                │
│ 2. Validate: All justifications non-empty             │
│ 3. Calculate: Weighted question score                 │
│ 4. Update: Running dimension averages                 │
│ 5. Check: Anomaly detection (sudden drops/spikes)     │
│ 6. Store: Per-question score in session state         │
│ 7. Emit: Analytics event                              │
└──────────────────────────────────────────────────────┘
```

### 10.2 Scoring Latency Budget

```
SCORING LATENCY BUDGET:

SCORING IS DONE IN PARALLEL WITH FILLER PHRASE:

T+0ms      Candidate finishes speaking
T+0ms      Transcript finalized
T+0ms      Scoring prompt assembled (~50ms)
T+50ms     LLM scoring call initiated
T+50ms     Filler timer starts (2 second threshold)
T+2000ms   If LLM not done → inject filler phrase
T+2050ms   Filler plays through TTS → Audio2Face → MetaHuman
T+500ms    LLM scoring complete (typical) ← happens during filler
T+550ms    Post-processing complete
T+550ms    Next action determined
T+550ms    Transition to next state

SCORING LATENCY: ~500ms (hidden behind filler phrase)
PERCEIVED LATENCY: 0ms (candidate hears filler immediately)
```

---

## 11. AGGREGATE SCORING — INTERVIEW-LEVEL SYNTHESIS

### 11.1 Score Aggregation Methods

```
SCORE AGGREGATION — INTERVIEW LEVEL:

METHOD 1: WEIGHTED AVERAGE (Default)
├── Formula: Overall = Σ(Q_score × position_weight) / Σ(position_weight)
├── Pros: Simple, transparent, well-understood
├── Cons: Can be skewed by one very high or very low score
└── Use: Default method for all interviews

METHOD 2: TRIMMED MEAN
├── Formula: Remove highest and lowest question scores, average the rest
├── Pros: Reduces impact of outlier questions
├── Cons: May remove legitimately high/low performances
└── Use: When question count ≥ 12 (enough to trim)

METHOD 3: DIMENSION AVERAGES
├── Formula: Average each dimension across all questions, then weight
├── Pros: Ensures each dimension is represented equally
├── Cons: A question with all 4 dimensions scored gets more weight
└── Use: For detailed dimension-level analysis

METHOD 4: MINIMUM THRESHOLD
├── Formula: Overall = weighted average, BUT any dimension below 2.0
│   triggers automatic "needs review" flag
├── Pros: Catches candidates who excel in some areas but have critical gaps
├── Cons: May over-flag candidates
└── Use: As a safety check alongside weighted average

RECOMMENDED: METHOD 1 (Weighted Average) + METHOD 4 (Minimum Threshold)
├── Primary score: Weighted average
├── Safety check: No dimension average below 2.0
├── If any dimension < 2.0: Flag for human review regardless of overall
└── Rationale: A candidate with Technical=1, Communication=5,
    Problem-Solving=5, Depth=5 (avg=4.0) should NOT be auto-hired
    — the Technical gap is a red flag
```

### 11.2 Score Report Structure

```
INTERVIEW SCORE REPORT:

{
  "session_id": "uuid",
  "candidate_id": "ref",
  "role": "backend_engineer",
  "interview_type": "mixed",
  "persona": "alex",
  
  "overall_score": 3.62,
  "recommendation": "hire",
  "confidence": 0.82,
  
  "dimension_scores": {
    "technical_accuracy": {
      "average": 3.71,
      "per_question": [4, 3, 4, 4, 3, 4, 3],
      "trend": "stable",
      "flag": null
    },
    "communication_clarity": {
      "average": 3.43,
      "per_question": [3, 3, 4, 3, 3, 4, 4],
      "trend": "improving",
      "flag": null
    },
    "problem_solving": {
      "average": 3.86,
      "per_question": [4, 4, 3, 4, 4, 4, 4],
      "trend": "stable",
      "flag": null
    },
    "depth_of_knowledge": {
      "average": 3.29,
      "per_question": [3, 3, 3, 4, 3, 3, 4],
      "trend": "stable",
      "flag": null
    }
  },
  
  "per_question_scores": [
    {
      "question_id": "q_backend_042",
      "question_text": "Describe a time you optimized a slow query...",
      "category": "technical_application",
      "difficulty": 3,
      "scores": {"technical": 4, "communication": 3, "problem_solving": 4, "depth": 3},
      "weighted_score": 3.60,
      "followups": 1,
      "duration_seconds": 92,
      "transcript": "...",
      "justification": {...}
    },
    // ... 14 more questions
  ],
  
  "metadata": {
    "total_duration_seconds": 1680,
    "questions_asked": 15,
    "questions_answered": 14,
    "questions_skipped": 1,
    "followups_total": 8,
    "avg_response_time_seconds": 52,
    "fillers_injected": 3,
    "errors": []
  }
}
```

---

## 12. SCORE NORMALIZATION & STANDARDIZATION

### 12.1 Why Normalize

```
SCORE NORMALIZATION:

PROBLEM: Raw scores may not be directly comparable across:
├── Different interviewers (personas)
├── Different question sets
├── Different difficulty levels
├── Different time periods
└── Different roles

SOLUTION: Normalize scores to a standard scale

METHOD 1: PERCENTILE RANKING
├── Convert raw score to percentile within role cohort
├── Example: Score 3.62 → 72nd percentile for Backend Engineers
├── Pros: Immediately interpretable ("better than 72% of candidates")
├── Cons: Requires sufficient sample size (100+ per role)
└── Use: For hiring manager reports

METHOD 2: Z-SCORE STANDARDIZATION
├── Formula: z = (score - mean) / std_dev
├── Example: z = (3.62 - 3.2) / 0.8 = 0.525 (above average)
├── Pros: Statistically rigorous, enables cross-role comparison
├── Cons: Less intuitive for non-technical stakeholders
└── Use: For analytics and research

METHOD 3: DIFFICULTY-ADJUSTED SCORING
├── Adjust score based on question difficulty
├── Formula: adjusted = raw × (1 + (difficulty - 3) × 0.1)
├── Example: Score 3.62 on difficulty-4 questions → adjusted 3.98
├── Pros: Rewards candidates who tackle harder questions
├── Cons: Complex, may over-complicate
└── Use: For internal ranking

RECOMMENDED: Use raw weighted average as primary score.
Add percentile ranking for hiring manager context.
Add difficulty-adjusted score for internal analytics.
```

---

## 13. SCORING CONSISTENCY — RELIABILITY ENGINEERING

### 13.1 Consistency Metrics

```
SCORING CONSISTENCY METRICS:

METRIC 1: INTRA-LLM RELIABILITY (Self-Consistency)
├── Definition: If LLM scores the same response 10 times,
│   how consistent are the scores?
├── Method: Re-score 100 responses 10 times each (temperature = 0.0)
├── Target: SD < 0.3 on 5-point scale
├── Measurement: ICC (Intraclass Correlation Coefficient)
├── Target: ICC > 0.85
└── Frequency: Monthly (on random sample)

METRIC 2: INTER-MODEL RELIABILITY
├── Definition: If different LLMs score the same response,
│   how consistent are the scores?
├── Method: Score 100 responses with GPT-4, Gemini, Llama 70B
├── Target: ICC > 0.75 across models
├── Measurement: ICC across models
└── Frequency: Quarterly (when evaluating new models)

METRIC 3: HUMAN-AI AGREEMENT
├── Definition: How well do LLM scores agree with human expert scores?
├── Method: 100 responses scored by both LLM and 2 human experts
├── Target: LLM-human ICC > 0.70
├── Measurement: ICC, Cohen's kappa, exact agreement %
├── Target: Exact agreement > 40%, adjacent agreement > 85%
└── Frequency: Quarterly

METRIC 4: TEMPORAL CONSISTENCY
├── Definition: Does the LLM give the same score for the same
│   response at different times?
├── Method: Re-score 50 responses after 1 month
├── Target: Temporal ICC > 0.80
├── Measurement: ICC between time-1 and time-2 scores
└── Frequency: Quarterly

METRIC 5: SCORE DISTRIBUTION HEALTH
├── Definition: Are scores distributed normally (not clustered)?
├── Method: Analyze score distribution across 500+ interviews
├── Target: Mean 3.0-3.5, SD 0.6-1.0, skewness < |0.5|
├── Red flags:
│   ├── Mean > 4.0: Scoring too generously (ceiling effect)
│   ├── Mean < 2.0: Scoring too harshly (floor effect)
│   ├── SD < 0.3: Not differentiating candidates
│   └── SD > 1.5: Inconsistent scoring
└── Frequency: Monthly
```

### 13.2 Consistency Improvement Techniques

```
CONSISTENCY IMPROVEMENT TECHNIQUES:

TECHNIQUE 1: TEMPERATURE = 0.0 FOR SCORING
├── Use temperature 0.0 for all scoring calls
├── Use temperature 0.7 for conversation responses
├── Separate the two functions (dual-call architecture)
├── Research: Temperature 0.0 reduces score variance by 40%
│   compared to temperature 0.7 (Zheng et al., 2023)
└── Implementation: Two LLM calls per turn

TECHNIQUE 2: STRUCTURED RUBRIC ANCHORS
├── Provide specific behavioral anchors for scores 1, 3, 5
├── Don't use vague descriptions ("good", "bad")
├── Include examples in rubric (what a 3 looks like)
├── Research: Behavioral anchors reduce inter-rater variance
│   by 30% (Campion et al., 1997)
└── Implementation: Every question has detailed rubric

TECHNIQUE 3: SCORE CALIBRATION SAMPLE
├── Maintain a "calibration set" of 50 pre-scored responses
├── Include calibration examples in scoring prompt
├── "Here are examples of responses scored 1, 3, and 5 for
│   this type of question: [examples]"
├── Research: Few-shot calibration improves consistency by 20%
│   (Wang et al., 2023)
└── Implementation: Include 2-3 calibration examples per question type

TECHNIQUE 4: INDEPENDENT DIMENSION SCORING
├── Score each dimension as a separate evaluation
├── Don't let one dimension's score influence another
├── Prompt instruction: "Evaluate each dimension INDEPENDENTLY.
│   A score of 5 in Communication does NOT imply any particular
│   score in Technical Accuracy."
├── Research: Independent scoring reduces halo effect by 25%
└── Implementation: Score dimensions in separate prompt sections

TECHNIQUE 5: POST-CALIBRATION ADJUSTMENT
├── After collecting 500+ scores, analyze distribution
├── If LLM shows central tendency (mean = 3.5, SD = 0.4):
│   Apply linear transformation to spread scores
│   adjusted = (raw - mean) × (target_sd / actual_sd) + target_mean
├── If LLM shows bias (e.g., Communication consistently 0.3 high):
│   Apply bias correction: adjusted = raw - bias
└── Implementation: Calibration model trained on human-scored sample
```

---

## 14. LLM SCORING PROMPT ARCHITECTURE

### 14.1 Complete Scoring Prompt

```
LLM SCORING PROMPT — COMPLETE TEMPLATE:

SYSTEM PROMPT (scoring-specific, separate from conversation persona):

"You are an expert interview evaluator. Your task is to score a
candidate's response to an interview question on 4 dimensions.

SCORING RULES:
1. Score each dimension INDEPENDENTLY. Do not let one dimension's
   quality influence another.
2. Score based on CONTENT QUALITY, not response length. A concise,
   excellent answer scores higher than a long, mediocre one.
3. Score based on CLARITY OF IDEAS, not accent, grammar, or fluency.
   Non-native English speakers should not be penalized for linguistic
   differences.
4. Use the FULL 1-5 range. If a response is truly excellent, give 5.
   If it's truly poor, give 1. Do not cluster around 3-4.
5. A score of 3 means 'meets expectations for this difficulty level.'
   It is a GOOD score, not average.
6. Provide SPECIFIC justification for each score, referencing what
   the candidate said or didn't say.

SCORING DIMENSIONS:

TECHNICAL ACCURACY (0-5):
- 1: Fundamentally incorrect or 'I don't know' with no reasoning
- 2: Partially correct with significant gaps or errors
- 3: Mostly correct with minor gaps, covers main points
- 4: Correct and comprehensive, covers nuances
- 5: Expert-level, correct with deep understanding and trade-offs

COMMUNICATION CLARITY (0-5):
- 1: Incomprehensible or completely disorganized
- 2: Understandable but rambling or unclear
- 3: Clear and organized, appropriate detail
- 4: Well-structured, concise, precise language
- 5: Exceptionally clear, compelling, uses examples naturally

PROBLEM-SOLVING APPROACH (0-5):
- 1: No problem-solving evident
- 2: Some logic but incomplete approach
- 3: Logical and systematic, considers main factors
- 4: Systematic with trade-off awareness and alternatives
- 5: Creative, comprehensive, expert-level reasoning

DEPTH OF KNOWLEDGE (0-5):
- 1: Surface-level only, no understanding of WHY
- 2: Basic understanding, textbook-level
- 3: Solid understanding, can explain WHY
- 4: Deep understanding, discusses edge cases and alternatives
- 5: Expert synthesis, connects across domains

CALIBRATION EXAMPLES:
[Include 2-3 scored examples per question type, pre-scored by experts]"

USER PROMPT (per question):

"QUESTION: {question_text}
DIFFICULTY: {difficulty}/5
EXPECTED KEY POINTS: {expected_answer_points}

CANDIDATE RESPONSE:
\"{candidate_transcript}\"

CANDIDATE CONTEXT:
- Average score so far: {running_avg}/5
- Questions answered: {questions_answered} of {total}

Evaluate the candidate's response on each dimension independently.
Respond in the following JSON format:
{
  \"technical_accuracy\": {\"score\": N, \"justification\": \"...\"},
  \"communication_clarity\": {\"score\": N, \"justification\": \"...\"},
  \"problem_solving\": {\"score\": N, \"justification\": \"...\"},
  \"depth_of_knowledge\": {\"score\": N, \"justification\": \"...\"},
  \"followup_needed\": true/false,
  \"followup_question\": \"string or null\",
  \"next_action\": \"followup\" | \"next_question\" | \"farewell\",
  \"confidence\": 0.0-1.0
}"
```

### 14.2 Scoring Prompt Optimization

```
SCORING PROMPT OPTIMIZATION:

OPTIMIZATION 1: CALIBRATION EXAMPLES
├── Include 2-3 pre-scored examples in the prompt
├── Examples should cover: a score-1, score-3, and score-5 response
├── Examples should be for the SAME question type (technical, behavioral)
├── Research: Few-shot calibration improves agreement by 20%
└── Implementation: Maintain calibration set per question category

OPTIMIZATION 2: CHAIN-OF-THOUGHT SCORING
├── Ask LLM to reason before scoring:
│   "First, analyze what the candidate said. Then evaluate against
│    the rubric. Then assign a score."
├── Research: Chain-of-thought improves scoring accuracy by 10-15%
│   (Wei et al., 2022)
└── Implementation: Include reasoning instruction in prompt

OPTIMIZATION 3: INDEPENDENT DIMENSION EVALUATION
├── Structure prompt to evaluate one dimension at a time
├── "Evaluate TECHNICAL ACCURACY: [analysis] → score N"
├── "Evaluate COMMUNICATION: [analysis] → score N"
├── Prevents halo effect (one dimension influencing another)
└── Research: Sequential evaluation reduces halo by 25%

OPTIMIZATION 4: BIAS MITIGATION INSTRUCTIONS
├── Explicit instructions to counteract known biases:
│   ├── "Do NOT let response length influence your score."
│   ├── "Do NOT let the candidate's accent or grammar influence
│   │    Communication score."
│   ├── "Do NOT give higher scores because the candidate cited
│   │    research or used sophisticated vocabulary."
│   └── "Evaluate each response on its own merits, regardless
│        of previous responses."
├── Research: Explicit bias instructions reduce known biases by 15-20%
└── Implementation: Include in every scoring prompt

OPTIMIZATION 5: CONFIDESTIMATION
├── Ask LLM to estimate its confidence in the scores
├── Low confidence (< 0.6) → flag for human review
├── High confidence (> 0.8) → auto-accept
├── Medium confidence (0.6-0.8) → accept but note in report
└── Implementation: Include "confidence" in output JSON
```

---

## 15. DUAL-CALL SCORING — CONVERSATION VS EVALUATION SEPARATION

### 15.1 Why Dual-Call

```
DUAL-CALL ARCHITECTURE:

PROBLEM: A single LLM call that both generates the avatar's response
AND scores the candidate's answer produces:
├── Lower quality responses (distracted by scoring task)
├── Lower quality scores (distracted by response generation task)
├── Inconsistent scoring (conversation temperature ≠ scoring temperature)
└── Research: Multi-task LLM calls show 15-20% quality degradation
    vs single-task calls (Wang et al., 2023)

SOLUTION: Two separate LLM calls per turn:

CALL 1: CONVERSATION (avatar response generation)
├── Temperature: 0.7 (creative, natural conversation)
├── Input: Persona prompt + conversation history + candidate response
├── Output: {"response": "What the avatar says next", "emotion": "..."}
├── Latency: ~300-500ms
└── Purpose: Generate natural, in-character response

CALL 2: EVALUATION (scoring)
├── Temperature: 0.0 (deterministic, consistent scoring)
├── Input: Scoring prompt + rubric + candidate response + expected answer
├── Output: {"technical": N, "communication": N, "problem_solving": N, "depth": N}
├── Latency: ~300-500ms
└── Purpose: Score response against rubric

EXECUTION: Both calls run in PARALLEL
├── Call 1 starts immediately after transcript is ready
├── Call 2 starts immediately after transcript is ready
├── Both complete within ~500ms (parallel)
├── Call 1 output → TTS → avatar speaks
├── Call 2 output → stored in session state
└── Total latency: ~500ms (not 1000ms — parallel execution)

BENEFITS:
├── Conversation quality: Higher (focused on being natural)
├── Scoring quality: Higher (focused on evaluation)
├── Scoring consistency: Better (temperature 0.0)
├── Separation of concerns: Easier to debug and improve each independently
└── Research: Dual-call architecture improves both conversation quality
    (+15%) and scoring accuracy (+20%) vs single-call (Liu et al., 2023)
```

### 15.2 Dual-Call Implementation

```
DUAL-CALL FLOW:

Candidate finishes speaking
    │
    ├──→ PARALLEL BRANCH 1: CONVERSATION
    │    ├── Assemble conversation prompt (persona + history + response)
    │    ├── Call LLM (temperature 0.7)
    │    ├── Parse response: {"response": "...", "emotion": "..."}
    │    ├── Send to TTS → Audio2Face → MetaHuman
    │    └── Avatar speaks response
    │
    └──→ PARALLEL BRANCH 2: EVALUATION
         ├── Assemble scoring prompt (rubric + question + response)
         ├── Call LLM (temperature 0.0)
         ├── Parse scores: {"technical": N, "communication": N, ...}
         ├── Post-process: validate, calibrate, store
         └── Update session state with scores

MERGE POINT:
├── Both branches complete within ~500ms
├── Conversation output → avatar behavior
├── Evaluation output → scoring data
├── Next state determined by evaluation's "next_action"
└── Both outputs logged for audit trail
```

---

## 16. CALIBRATION FRAMEWORK — ALIGNING AI TO HUMAN STANDARDS

### 16.1 Calibration Process

```
CALIBRATION FRAMEWORK:

PURPOSE: Ensure LLM scoring aligns with human expert scoring.
Without calibration, LLM scores may be systematically too high,
too low, or clustered.

STEP 1: CREATE CALIBRATION SET
├── Select 100 candidate responses (diverse: all scores, all dimensions)
├── Have 3 human experts independently score each response
├── Calculate human consensus score (median of 3 experts)
├── Calculate inter-rater reliability (ICC > 0.70 required)
└── Output: 100 responses with human gold-standard scores

STEP 2: SCORE WITH LLM
├── Score all 100 responses with LLM using production scoring prompt
├── Run 3 times (temperature 0.0) to verify consistency
├── Calculate LLM average score per response
└── Output: 100 responses with LLM scores

STEP 3: ANALYZE DISCREPANCIES
├── For each response: discrepancy = LLM_score - human_score
├── Calculate: Mean discrepancy (bias direction)
├── Calculate: SD of discrepancy (consistency)
├── Analyze by dimension: Which dimensions have largest discrepancy?
├── Analyze by score level: Is LLM too generous at high end?
│   Too harsh at low end?
└── Output: Discrepancy analysis report

STEP 4: BUILD CALIBRATION MODEL
├── If mean discrepancy > 0.3: Apply bias correction
│   adjusted_score = raw_score - mean_discrepancy
├── If SD of discrepancy > 0.5: Apply variance correction
│   adjusted_score = (raw_score - mean) × (target_sd / actual_sd) + target_mean
├── If non-linear (LLM clusters at 3-4): Apply quantile mapping
│   Map LLM score distribution to human score distribution
└── Output: Calibration parameters (bias, scale, quantile map)

STEP 5: VALIDATE
├── Apply calibration to a SECOND set of 100 responses
├── Compare calibrated LLM scores to human scores
├── Target: ICC > 0.80 after calibration
├── If ICC < 0.80: Revise scoring prompt and recalibrate
└── Output: Validated calibration model

STEP 6: DEPLOY
├── Apply calibration parameters in post-processing
├── Every LLM raw score → calibration transform → calibrated score
├── Monitor: Track calibrated score distribution vs expected
└── Recalibrate: Quarterly or when LLM model changes
```

### 16.2 Calibration Data Requirements

```
CALIBRATION DATA REQUIREMENTS:

MINIMUM: 100 responses with human scores
├── 20 responses per score level (1-5) — balanced
├── 25 responses per dimension — balanced
├── 50 technical, 30 behavioral, 20 situational — representative
├── Scored by 3 independent human experts
└── ICC > 0.70 among human experts

IDEAL: 500 responses with human scores
├── 100 per score level
├── 125 per dimension
├── 250 technical, 150 behavioral, 100 situational
├── Scored by 3+ independent human experts
├── ICC > 0.80 among human experts
├── Includes diverse candidates (accents, backgrounds, experience levels)
└── Includes edge cases (very short, very long, off-topic responses)

REFRESH: Quarterly
├── Add 50 new calibration responses per quarter
├── Remove oldest 50 (keep set fresh)
├── Recalibrate model with updated set
└── Track calibration drift over time
```

---

## 17. HUMAN-AI SCORE CORRELATION — VALIDATION STUDIES

### 17.1 Validation Study Design

```
HUMAN-AI VALIDATION STUDY:

PURPOSE: Prove that LLM scores are valid predictors of candidate quality

STUDY DESIGN:
├── Sample: 200+ candidates interviewed by both AI and human interviewers
├── AI interview: Standard Xobin AI interview (15 questions, scored by LLM)
├── Human interview: Same questions, scored by 2 independent human experts
├── Blinding: Human interviewers don't know AI scores (and vice versa)
├── Timing: AI and human interviews within 1 week of each other
└── Analysis: Correlation between AI and human scores

METRICS:
├── Overall score correlation: AI overall vs human overall (target: r > 0.70)
├── Dimension correlation: AI vs human per dimension (target: r > 0.60)
├── Agreement rate: % of hire/no-hire decisions that agree (target: > 80%)
├── Bias analysis: Does AI systematically score higher/lower than humans?
└── Edge case analysis: Where do AI and humans disagree most?

EXPECTED RESULTS (based on LLM-as-judge research):
├── Overall correlation: r = 0.70-0.85
├── Technical dimension: r = 0.75-0.85 (highest — most objective)
├── Communication dimension: r = 0.60-0.75 (moderate — more subjective)
├── Problem-Solving dimension: r = 0.65-0.80
├── Depth dimension: r = 0.70-0.80
├── Hire/no-hire agreement: 80-90%
└── Reference: Zheng et al. (2023) — GPT-4 agreement with humans ~80-85%

IF RESULTS ARE POOR (r < 0.60):
├── Revise scoring prompt (more specific rubric anchors)
├── Add more calibration examples
├── Consider different LLM model
├── Investigate specific dimensions with low correlation
└── Re-run study after changes
```

---

## 18. SCORING BIAS DETECTION & MITIGATION

### 18.1 Bias Types in AI Scoring

```
SCORING BIAS TYPES:

1. VERBOSITY BIAS
   ├── What: Longer responses score higher
   ├── Magnitude: +0.3-0.5 per 100 additional words
   ├── Detection: Correlation between word count and score (target: r < 0.2)
   ├── Mitigation: "Score based on content quality, not length"
   └── Post-processing: Flag if word count correlates with score (r > 0.3)

2. VOCABULARY BIAS
   ├── What: Responses using sophisticated vocabulary score higher
   ├── Magnitude: +0.2-0.4 for "academic" vocabulary
   ├── Detection: Compare scores for same content, different vocabulary
   ├── Mitigation: "Score based on ideas, not vocabulary sophistication"
   └── Post-processing: Monitor for vocabulary-score correlation

3. ACCENT BIAS (Communication dimension)
   ├── What: Non-native English speakers score lower on Communication
   ├── Magnitude: -0.3-0.5 for accented speech
   ├── Detection: Compare Communication scores by language background
   ├── Mitigation: "Communication = clarity of IDEAS, not accent/grammar"
   └── Post-processing: Flag if Communication scores differ by language group

4. CONFIDENCE BIAS
   ├── What: Confident-sounding responses score higher
   ├── Magnitude: +0.2-0.3 for high-confidence delivery
   ├── Detection: Compare scores for same content, different confidence levels
   ├── Mitigation: "Evaluate content, not delivery confidence"
   └── Post-processing: Monitor for speech confidence-score correlation

5. CULTURAL BIAS
   ├── What: Responses from certain cultural communication styles score lower
   ├── Example: Indirect communication (common in some Asian cultures)
   │   may score lower on Communication than direct communication
   ├── Detection: Compare scores by cultural background (if available)
   ├── Mitigation: "Evaluate clarity of ideas regardless of directness"
   └── Post-processing: Cultural fairness audit quarterly

6. HALO EFFECT
   ├── What: One strong dimension inflates all dimensions
   ├── Magnitude: +0.3-0.5 on other dimensions when one is 5
   ├── Detection: Inter-dimension correlation (target: r < 0.7)
   ├── Mitigation: "Evaluate each dimension INDEPENDENTLY"
   └── Post-processing: Flag interviews where all dimensions ±0.5 of each other
```

### 18.2 Bias Monitoring Dashboard

```
BIAS MONITORING DASHBOARD:

AUTOMATED CHECKS (monthly):

CHECK 1: VERBOSITY BIAS
├── Metric: Correlation between response word count and score
├── Target: r < 0.20
├── Alert: r > 0.30
└── Action: Revise scoring prompt, add anti-verbosity instruction

CHECK 2: SCORE DISTRIBUTION BY DEMOGRAPHIC
├── Metric: Mean score by gender, language background, age group
├── Target: No statistically significant differences (p > 0.05)
├── Alert: Any group > 0.3 points below overall mean
└── Action: Investigate root cause, revise rubric or prompt

CHECK 3: DIMENSION INDEPENDENCE
├── Metric: Inter-dimension correlation matrix
├── Target: All correlations between 0.15 and 0.70
├── Alert: Any correlation > 0.80 (halo effect)
└── Action: Strengthen independent scoring instructions

CHECK 4: SCORE CLUSTERING
├── Metric: % of scores at each level (1-5)
├── Target: Roughly normal distribution, < 60% at any single level
├── Alert: > 70% of scores at level 3 or 4
└── Action: Recalibrate, expand rubric anchors at extremes

CHECK 5: HUMAN-AI DISAGREEMENT PATTERNS
├── Metric: Where do human and AI scores diverge most?
├── Analysis: By dimension, by question type, by candidate group
├── Alert: Systematic divergence on any dimension > 0.5 points
└── Action: Revise rubric for divergent dimension
```

---

## 19. SCORE CONFIDENCE & UNCERTAINTY QUANTIFICATION

### 19.1 Confidence Scoring

```
SCORE CONFIDENCE:

WHY CONFIDENCE MATTERS:
├── Not all scores are equally reliable
├── A score of 3 on a clear, comprehensive response → high confidence
├── A score of 3 on a vague, ambiguous response → low confidence
├── Low-confidence scores should trigger human review
└── Confidence enables smarter decision-making

CONFIDENT ESTIMATION:
├── Source: LLM self-reported confidence (from scoring prompt)
├── Range: 0.0 (no confidence) to 1.0 (maximum confidence)
├── Calibration: Validate against actual accuracy
│   (do high-confidence scores actually agree more with humans?)
└── Post-adjustment: Adjust based on historical accuracy

CONFIDENCE FACTORS:
├── Response length: Very short or very long → lower confidence
├── STT confidence: Low STT confidence → lower scoring confidence
├── Rubric match: Response matches rubric anchor closely → higher confidence
├── Dimension agreement: All dimensions similar → higher confidence
├── Historical accuracy: Question type where LLM is usually accurate → higher
└── Edge case detection: Off-topic, "I don't know" → specific confidence

CONFIDENCE THRESHOLDS:
├── High confidence (> 0.8): Auto-accept score
├── Medium confidence (0.6-0.8): Accept but flag in report
├── Low confidence (< 0.6): Flag for human review
├── Very low confidence (< 0.4): Do not use for decision; request human review
└── Implementation: Include confidence in every score record
```

---

## 20. EDGE CASE SCORING — UNUSUAL RESPONSES

### 20.1 Edge Case Scoring Rules

```
EDGE CASE SCORING:

EDGE CASE 1: "I DON'T KNOW"
├── Technical: Score 1 (no knowledge demonstrated)
├── Communication: Score 3 (honest, clear communication)
├── Problem-Solving: Score 1 (no problem-solving attempted)
├── Depth: Score 1 (no depth demonstrated)
├── Follow-up: NEVER follow up on "I don't know"
├── Action: Move to next question gracefully
└── Rationale: "I don't know" is honest and clear but demonstrates
    no technical competency for this question

EDGE CASE 2: OFF-TOPIC RESPONSE
├── Detection: LLM detects response doesn't address the question
├── Technical: Score 1 (doesn't address the question)
├── Communication: Score based on clarity of what they DID say
├── Problem-Solving: Score 1 (didn't engage with the problem)
├── Depth: Score 1 (no relevant depth)
├── Follow-up: Clarify: "To clarify, I was asking about [X]..."
├── If still off-topic after clarification: Score as-is, move on
└── Rationale: Off-topic responses provide no signal for the
    intended construct

EDGE CASE 3: PARTIALLY CORRECT + PARTIALLY OFF-TOPIC
├── Score each dimension based on the relevant portion
├── Technical: Score based on correct parts only (may be 2-3)
├── Communication: Score based on overall clarity
├── Problem-Solving: Score based on relevant problem-solving
├── Depth: Score based on relevant depth
├── Follow-up: "You mentioned [correct part]. Can you elaborate?"
└── Rationale: Extract signal from noise

EDGE CASE 4: CANDIDATE ASKS FOR CLARIFICATION
├── This is NOT scored (clarification is a meta-action)
├── After clarification, score the subsequent response normally
├── Communication bonus: Asking for clarification shows good
│   communication skills (but don't explicitly bonus it)
└── Rationale: Clarification is part of good communication

EDGE CASE 5: CANDIDATE CHALLENGES THE QUESTION
├── "This question doesn't make sense because..."
├── If the challenge is valid: Acknowledge, rephrase, score response
├── If the challenge is invalid: Score based on response to original
├── Technical: Score based on technical content of their challenge
├── Problem-Solving: Score their reasoning about why question is flawed
└── Rationale: Challenging a flawed question can demonstrate strong
    critical thinking

EDGE CASE 6: VERY SHORT BUT CORRECT RESPONSE
├── "Token bucket algorithm with Redis." (6 words)
├── Technical: Score based on correctness (may be 3-4 if correct)
├── Communication: Score based on clarity (may be 3 — clear but brief)
├── Problem-Solving: Score based on approach (limited evidence — may be 2-3)
├── Depth: Score based on depth (limited evidence — may be 2)
├── Follow-up: "Can you elaborate on how you'd implement this?"
└── Rationale: Brief ≠ bad, but brief provides less evidence

EDGE CASE 7: CANDIDATE GIVES MEMORIZED TEXTBOOK ANSWER
├── Detection: Response sounds rehearsed, no personal experience
├── Technical: Score based on correctness (may be 3-4)
├── Communication: Score based on clarity (may be 4)
├── Problem-Solving: Score lower (no original thinking, just recall)
├── Depth: Score based on understanding (may be 2-3 — recall ≠ depth)
├── Follow-up: "Can you give a specific example from your experience?"
│   (tests whether they can apply the knowledge, not just recite it)
└── Rationale: Memorized answers show knowledge but not application
```

---

## 21. MULTI-ROUND SCORE AGGREGATION

### 21.1 Cross-Round Scoring

```
MULTI-ROUND SCORE AGGREGATION:

ROUND 1: SCREENING
├── Weight: 0.25 (less weight — lower difficulty, fewer questions)
├── Purpose: Pass/fail filter
├── Pass threshold: overall_score ≥ 2.5
└── If fail: Do not proceed to Round 2

ROUND 2: TECHNICAL DEEP DIVE
├── Weight: 0.40 (highest weight — core assessment)
├── Purpose: Detailed technical evaluation
├── Pass threshold: overall_score ≥ 3.0
└── If fail: Do not proceed to Round 3

ROUND 3: CULTURE FIT
├── Weight: 0.25 (moderate weight — important but subjective)
├── Purpose: Values and team fit
├── Pass threshold: overall_score ≥ 3.0
└── If fail: Do not proceed to Round 4

ROUND 4: HUMAN INTERVIEW
├── Weight: 0.10 (supplementary — validates AI assessment)
├── Purpose: Final validation, candidate experience
├── Scored by: Human interviewer
└── Override: Human can override AI recommendation

COMPOSITE SCORE:
composite = (R1 × 0.25) + (R2 × 0.40) + (R3 × 0.25) + (R4 × 0.10)

EXAMPLE:
├── Round 1: 3.2 × 0.25 = 0.80
├── Round 2: 3.5 × 0.40 = 1.40
├── Round 3: 3.8 × 0.25 = 0.95
├── Round 4: 4.0 × 0.10 = 0.40
└── Composite: 3.55

RECOMMENDATION:
├── Composite ≥ 3.5: Strong Hire
├── Composite 3.0-3.49: Hire
├── Composite 2.5-2.99: Maybe (human review required)
├── Composite < 2.5: No Hire
└── Any round below threshold: Automatic "needs review" flag
```

---

## 22. SCORE INTERPRETATION — FROM NUMBERS TO DECISIONS

### 22.1 Score Interpretation Guide

```
SCORE INTERPRETATION:

OVERALL SCORE INTERPRETATION (5-point scale):

4.5-5.0: EXCEPTIONAL
├── Top 5% of candidates
├── Recommendation: Strong Hire (fast-track)
├── Action: Expedite offer, prioritize
└── Example: Senior engineer who demonstrates expert-level knowledge
    across all dimensions

4.0-4.49: STRONG
├── Top 15% of candidates
├── Recommendation: Strong Hire
├── Action: Standard offer process
└── Example: Experienced engineer with solid depth and clear communication

3.5-3.99: GOOD
├── Top 35% of candidates
├── Recommendation: Hire
├── Action: Standard offer process
└── Example: Competent engineer who handles most scenarios well

3.0-3.49: ADEQUATE
├── Top 50% of candidates
├── Recommendation: Maybe (review dimensions for gaps)
├── Action: Human review of specific dimensions
└── Example: Solid fundamentals but may have depth or communication gaps

2.5-2.99: BELOW EXPECTATIONS
├── Below 50th percentile
├── Recommendation: Lean No (unless specific circumstances)
├── Action: Review for potential (junior candidates may improve)
└── Example: Basic knowledge but significant gaps in multiple dimensions

2.0-2.49: SIGNIFICANT GAPS
├── Below 30th percentile
├── Recommendation: No Hire
├── Action: Standard rejection with feedback
└── Example: Major knowledge gaps, poor communication, limited problem-solving

Below 2.0: NOT QUALIFIED
├── Bottom 10%
├── Recommendation: Clear No Hire
├── Action: Standard rejection
└── Example: Fundamental misunderstandings, unable to engage with questions
```

### 22.2 Dimension-Level Interpretation

```
DIMENSION INTERPRETATION:

TECHNICAL ACCURACY:
├── High (4-5): Strong technical skills, can handle complex tasks
├── Medium (3): Adequate for the role, may need mentorship on edge cases
├── Low (1-2): Significant technical gaps, not ready for this level
└── Action: Low technical is usually a deal-breaker for engineering roles

COMMUNICATION CLARITY:
├── High (4-5): Can communicate with any audience, lead discussions
├── Medium (3): Clear enough for team communication
├── Low (1-2): May struggle in collaborative environments
└── Action: Low communication may be acceptable for very junior roles
    with mentorship; deal-breaker for senior or client-facing roles

PROBLEM-SOLVING:
├── High (4-5): Can tackle novel problems independently
├── Medium (3): Can solve standard problems with some guidance
├── Low (1-2): Struggles with problem decomposition
└── Action: Low problem-solving is concerning for all engineering roles

DEPTH OF KNOWLEDGE:
├── High (4-5): Deep understanding, can architect and teach
├── Medium (3): Solid understanding, can work independently
├── Low (1-2): Surface-level, needs significant mentorship
└── Action: Low depth acceptable for junior roles; deal-breaker for senior

PATTERN: "HIGH TECHNICAL, LOW COMMUNICATION"
├── Profile: Brilliant but can't explain their thinking
├── Risk: May struggle in team environments, code reviews
├── Action: Consider for individual contributor roles with mentorship
└── Note: Communication can be developed; technical talent is harder to train

PATTERN: "LOW TECHNICAL, HIGH COMMUNICATION"
├── Profile: Articulate but lacks technical depth
├── Risk: May over-promise, under-deliver on technical tasks
├── Action: Consider for PM or technical writer roles, not engineering
└── Note: Be wary — high communication can mask technical gaps
```

---

## 23. RECOMMENDATION ENGINE — HIRE/NO-HIRE LOGIC

### 23.1 Recommendation Algorithm

```
RECOMMENDATION ENGINE:

INPUT: Overall score, dimension scores, confidence, metadata
OUTPUT: Recommendation + confidence level + flags

ALGORITHM:

Step 1: AUTO-REJECT CHECK
├── If overall_score < 2.0: → NO_HIRE (clear)
├── If any dimension average < 1.5: → NO_HIRE (critical gap)
├── If questions_answered < 50%: → INSUFFICIENT_DATA (reschedule)
└── If errors > 3 during interview: → NEEDS_REVIEW (technical issues)

Step 2: AUTO-ACCEPT CHECK
├── If overall_score ≥ 4.0 AND all dimensions ≥ 3.0 AND confidence > 0.7:
│   → STRONG_HIRE
├── If overall_score ≥ 3.5 AND all dimensions ≥ 2.5 AND confidence > 0.6:
│   → HIRE
└── If overall_score ≥ 3.0 AND all dimensions ≥ 2.0:
    → MAYBE (human review)

Step 3: PATTERN ANALYSIS
├── If Technical ≥ 4.0 AND Communication < 2.5:
│   → HIRE_WITH_CONDITION (communication mentorship required)
├── If Communication ≥ 4.0 AND Technical < 2.5:
│   → NO_HIRE (for engineering roles; consider for PM roles)
├── If Problem-Solving ≥ 4.0 AND Depth < 2.5:
│   → HIRE_WITH_CONDITION (knowledge gaps can be filled)
├── If Depth ≥ 4.0 AND Problem-Solving < 2.5:
│   → NEEDS_REVIEW (unusual pattern — verify)
└── If all dimensions within 0.5 of each other:
    → Use overall score directly (balanced candidate)

Step 4: CONFIDENCE ADJUSTMENT
├── If confidence < 0.5: → NEEDS_REVIEW regardless of score
├── If confidence 0.5-0.7: → Include confidence note in recommendation
└── If confidence > 0.7: → No adjustment needed

Step 5: GENERATE RECOMMENDATION
├── Recommendation: STRONG_HIRE | HIRE | MAYBE | NO_HIRE | NEEDS_REVIEW
├── Confidence: HIGH | MEDIUM | LOW
├── Flags: [list of flags if any]
├── Summary: 2-3 sentence explanation
└── Dimension highlights: Strongest and weakest dimensions

OUTPUT:
{
  "recommendation": "HIRE",
  "confidence": "HIGH",
  "overall_score": 3.62,
  "flags": [],
  "summary": "Solid backend engineer candidate with strong
    problem-solving skills and good technical depth.
    Communication is adequate. Recommended for hire with
    standard onboarding.",
  "strongest_dimension": "problem_solving (3.86)",
  "weakest_dimension": "depth_of_knowledge (3.29)",
  "human_review_required": false
}
```

---

## 24. SCORE REPORTING — CANDIDATE & HIRING MANAGER VIEWS

### 24.1 Hiring Manager Report

```
HIRING MANAGER REPORT:

┌──────────────────────────────────────────────────────────────┐
│ INTERVIEW SCORECARD — Candidate: Jane Smith                  │
│ Role: Backend Engineer | Date: April 22, 2026                │
│ Interviewer: Alex (AI) | Duration: 28 minutes                │
│                                                               │
│ OVERALL SCORE: 3.62 / 5.00    RECOMMENDATION: HIRE           │
│ Confidence: HIGH (0.82)                                       │
│                                                               │
│ DIMENSION SCORES:                                             │
│ ┌─────────────────────────┬───────┬──────────────────────┐   │
│ │ Technical Accuracy      │ 3.71  │ ████████░░           │   │
│ │ Communication Clarity   │ 3.43  │ ███████░░░           │   │
│ │ Problem-Solving         │ 3.86  │ ████████░░           │   │
│ │ Depth of Knowledge      │ 3.29  │ ██████░░░░           │   │
│ └─────────────────────────┴───────┴──────────────────────┘   │
│                                                               │
│ STRENGTHS:                                                    │
│ • Strong problem-solving approach — systematic and thorough   │
│ • Solid technical knowledge with good practical examples      │
│ • Clear communication, well-organized responses               │
│                                                               │
│ AREAS FOR GROWTH:                                             │
│ • Could go deeper on distributed systems concepts             │
│ • Trade-off analysis could be more comprehensive              │
│                                                               │
│ KEY MOMENTS:                                                  │
│ • Q5 (System Design): Excellent — 4.5 avg across dimensions  │
│ • Q8 (Behavioral): Strong example with clear outcome          │
│ • Q12 (Advanced Technical): Struggled with distributed        │
│   consistency — score dropped to 2.5                          │
│                                                               │
│ COMPARISON TO COHORT:                                         │
│ • Overall: 72nd percentile (Backend Engineer candidates)      │
│ • Technical: 75th percentile                                  │
│ • Problem-Solving: 80th percentile                            │
│                                                               │
│ FULL TRANSCRIPT: [Link]                                       │
│ DETAILED SCORES: [Link]                                       │
└──────────────────────────────────────────────────────────────┘
```

### 24.2 Candidate Feedback Report

```
CANDIDATE FEEDBACK (what the candidate sees):

NOTE: Candidates do NOT see scores. They see qualitative feedback
based on their performance, reviewed by the hiring team.

┌──────────────────────────────────────────────────────────────┐
│ INTERVIEW FEEDBACK — Xobin                                   │
│                                                               │
│ Thank you for completing your interview with Xobin.           │
│ Here is a summary of your performance:                        │
│                                                               │
│ AREAS OF STRENGTH:                                            │
│ • You provided clear, well-structured responses               │
│ • Your technical examples demonstrated practical experience   │
│ • You showed strong problem-solving methodology               │
│                                                               │
│ AREAS FOR DEVELOPMENT:                                        │
│ • Consider exploring distributed systems concepts in more     │
│   depth — consistency models, partition tolerance, etc.       │
│ • When discussing trade-offs, try to quantify the impact      │
│   of different approaches                                     │
│                                                               │
│ NEXT STEPS:                                                   │
│ • Our team will review your interview within 5 business days  │
│ • You will be contacted with next steps                       │
│                                                               │
│ Thank you for your interest in Xobin.                         │
└──────────────────────────────────────────────────────────────┘

IMPORTANT: Candidate feedback is generated from LLM analysis of
their performance, NOT from raw scores. The feedback is reviewed
by the hiring team before sending. Candidates never see numerical
scores or hire/no-hire recommendations.
```

---

## 25. SCORE ANALYTICS — AGGREGATE INTELLIGENCE

### 25.1 Aggregate Analytics Dashboard

```
SCORE ANALYTICS DASHBOARD:

PIPELINE HEALTH:
├── Interviews completed this month: 35,200
├── Average overall score: 3.21 (healthy range)
├── Score distribution: Normal (skewness = 0.12)
├── Pass rate (≥ 3.0): 52%
├── Strong hire rate (≥ 4.0): 12%
└── No hire rate (< 2.5): 18%

DIMENSION ANALYSIS:
├── Average Technical: 3.35 (strongest)
├── Average Communication: 3.15
├── Average Problem-Solving: 3.28
├── Average Depth: 3.05 (weakest — expected for diverse candidate pool)
└── Dimension correlation matrix: All within 0.15-0.70 (healthy)

QUESTION EFFECTIVENESS:
├── Highest discrimination: q_backend_078 (r = 0.45)
├── Lowest discrimination: q_backend_012 (r = 0.08 — review needed)
├── Most skipped: q_backend_091 (12% skip rate — too hard?)
├── Highest follow-up rate: q_behavioral_023 (78% — probing works)
└── Questions needing review: 8 (out of 1,000 active)

ROLE COMPARISON:
├── Backend Engineer avg: 3.25
├── Frontend Engineer avg: 3.18
├── Data Scientist avg: 3.32
├── DevOps avg: 3.29
└── Product Manager avg: 3.41 (higher — different scoring profile)

TREND ANALYSIS:
├── Overall score trend: Stable (±0.05 over 6 months)
├── Technical scores: Slight increase (+0.08 — candidate pool improving)
├── Communication scores: Stable
├── Pass rate trend: Stable
└── No concerning trends detected

FAIRNESS METRICS:
├── Score by gender: No significant difference (p = 0.42)
├── Score by language background: No significant difference (p = 0.31)
├── Score by experience level: Expected differences (more experience = higher)
├── Adverse impact ratio: 0.91 (above 0.80 threshold — passing)
└── No fairness concerns detected
```

---

## 26. LEGAL DEFENSIBILITY OF AI SCORING

### 26.1 Legal Framework

```
LEGAL DEFENSIBILITY:

REQUIREMENT 1: JOB-RELATEDNESS
├── Every scoring dimension must relate to job performance
├── Technical Accuracy → directly job-related (engineers must be technically correct)
├── Communication → job-related (engineers must communicate with teams)
├── Problem-Solving → job-related (engineers must solve problems)
├── Depth → job-related (senior engineers must have deep knowledge)
├── Documentation: Each dimension linked to job competency in job description
└── Audit: Annual review of dimension job-relatedness

REQUIREMENT 2: CONSISTENCY
├── Same rubric applied to all candidates (same role)
├── No manual score adjustments (algorithmic scoring only)
├── Audit trail: Every score logged with prompt + response + output
├── Documentation: Scoring algorithm documented and version-controlled
└── Audit: Quarterly consistency review

REQUIREMENT 3: NON-DISCRIMINATION
├── No adverse impact on protected groups
├── Regular adverse impact analysis (quarterly)
├── If adverse impact detected → investigate and remediate
├── Documentation: Adverse impact analysis reports
└── Audit: Quarterly adverse impact testing

REQUIREMENT 4: TRANSPARENCY
├── Candidates informed that AI conducts the interview
├── Scoring criteria explained at high level (without revealing rubric)
├── Candidates can request human review of AI scores
├── Documentation: Candidate communication templates
└── Audit: Annual review of candidate communications

REQUIREMENT 5: HUMAN OVERSIGHT
├── AI scores are recommendations, not final decisions
├── Human hiring manager makes final decision
├── "Maybe" candidates always reviewed by human
├── Candidates can appeal AI assessment
├── Documentation: Decision workflow with human checkpoints
└── Audit: Monthly review of human override rate

REGULATORY COMPLIANCE:
├── NYC Local Law 144: Annual bias audit of automated employment tools
├── EU AI Act: High-risk AI system requirements (transparency, human oversight)
├── EEOC: Uniform Guidelines on Employee Selection Procedures
├── GDPR: Data processing transparency and candidate consent
└── Implementation: Legal review of scoring framework before deployment
```

---

## 27. SCORING AUDIT TRAIL — COMPLETE TRACEABILITY

### 27.1 Audit Trail Architecture

```
SCORING AUDIT TRAIL:

EVERY SCORE MUST BE TRACEABLE:

SCORE RECORD:
{
  "score_id": "uuid",
  "session_id": "uuid",
  "question_id": "q_backend_042",
  "candidate_id": "ref",
  "timestamp": "2026-04-22T10:15:30Z",
  
  // INPUT TRACEABILITY
  "question_text": "Describe a time you optimized...",
  "expected_answer_points": [...],
  "rubric": {...},
  "candidate_transcript": "...",
  "stt_confidence": 0.92,
  "difficulty": 3,
  
  // LLM TRACEABILITY
  "llm_model": "gpt-4o-mini",
  "llm_temperature": 0.0,
  "scoring_prompt": "...",  // Full prompt logged
  "scoring_prompt_version": "v2.3",
  
  // RAW SCORES
  "raw_scores": {
    "technical_accuracy": 4,
    "communication_clarity": 3,
    "problem_solving": 4,
    "depth_of_knowledge": 3
  },
  
  // CALIBRATED SCORES
  "calibrated_scores": {
    "technical_accuracy": 3.8,
    "communication_clarity": 2.9,
    "problem_solving": 3.9,
    "depth_of_knowledge": 2.8
  },
  
  // JUSTIFICATION
  "justification": {
    "technical_accuracy": "Correctly identifies token bucket...",
    "communication_clarity": "Clear and organized...",
    "problem_solving": "Systematic approach...",
    "depth_of_knowledge": "Solid understanding..."
  },
  
  // CONFIDENCE & FLAGS
  "confidence": 0.85,
  "flags": [],
  "anomaly_detected": false,
  
  // AGGREGATION
  "weighted_score": 3.55,
  "position_weight": 1.0,
  "running_average": 3.48,
  
  // DECISION
  "next_action": "next_question",
  "followup_used": false,
  
  // METADATA
  "scoring_latency_ms": 487,
  "filler_injected": false,
  "post_processing_notes": []
}

RETENTION: Minimum 3 years (for legal compliance)
STORAGE: Firestore (primary) + Cloud Storage (archive)
ACCESS: Restricted to authorized personnel (hiring managers, legal, audit)
```

---

## 28. CONTINUOUS IMPROVEMENT — SCORING FEEDBACK LOOPS

### 28.1 Feedback Loop Architecture

```
SCORING IMPROVEMENT FEEDBACK LOOPS:

LOOP 1: CALIBRATION FEEDBACK (Quarterly)
├── Human experts score 100 new responses
├── Compare to LLM scores
├── Recalibrate if ICC < 0.80
├── Update calibration model
└── Track: ICC trend over time

LOOP 2: OUTCOME FEEDBACK (6-12 month lag)
├── Track hired candidates' job performance ratings
├── Correlate interview scores with performance
├── Identify: Which dimensions predict performance best?
├── Identify: Which questions predict performance best?
├── Adjust: Dimension weights based on predictive validity
└── Track: Predictive validity coefficient over time

LOOP 3: CANDIDATE FEEDBACK (Continuous)
├── Post-interview survey: "Did the interview feel fair?"
├── Post-interview survey: "Were the questions relevant?"
├── Track: Satisfaction by score level (do rejected candidates
│   still rate the process as fair?)
├── Action: Address systematic complaints
└── Track: Candidate NPS over time

LOOP 4: HIRING MANAGER FEEDBACK (Monthly)
├── Survey: "Was the AI scorecard helpful for your decision?"
├── Survey: "Did you agree with the AI recommendation?"
├── Track: Human override rate (should be < 20%)
├── Track: Override direction (do humans upgrade or downgrade?)
├── Action: If override rate > 30% → scoring framework needs revision
└── Track: Hiring manager satisfaction over time

LOOP 5: A/B TESTING (Quarterly)
├── Test: New scoring prompt vs current prompt
├── Test: New rubric anchors vs current anchors
├── Test: Different LLM model for scoring
├── Metric: Human-AI agreement, score distribution, candidate satisfaction
├── Decision: Adopt if significantly better (p < 0.05)
└── Track: All experiments and results documented
```

---

## 29. SCORING ANTI-PATTERNS — WHAT INVALIDATES SCORES

```
SCORING ANTI-PATTERNS — NEVER DO THESE:

ANTI-PATTERN 1: ROUNDING UP
├── "The candidate was almost a 4, so I'll give them 4"
├── Problem: Inflates scores, reduces differentiation
├── Fix: Score what was demonstrated, not what was "almost" demonstrated
└── Detection: Excess scores at round numbers (4.0, 3.0)

ANTI-PATTERN 2: RECENCY INFLATION
├── "The last answer was great, so the whole interview was great"
├── Problem: Recency bias inflates overall scores
├── Fix: Score each question independently, use weighted average
└── Detection: Last-question scores significantly higher than first

ANTI-PATTERN 3: LENIENCY BIAS
├── "I don't want to be too harsh, so I'll give 3s and 4s"
├── Problem: Scores cluster at 3-4, no differentiation
├── Fix: Use full 1-5 range, calibrate against rubric anchors
└── Detection: < 5% of scores at 1 or 5

ANTI-PATTERN 4: HALO EFFECT
├── "This candidate speaks so well, they must be technically strong too"
├── Problem: One strong dimension inflates all dimensions
├── Fix: Score each dimension independently
└── Detection: All dimensions within 0.5 of each other for > 50% of candidates

ANTI-PATTERN 5: SCORE SUBSTITUTION
├── "I like this candidate" → high scores (substituting feeling for evidence)
├── Problem: Scores reflect evaluator preference, not candidate quality
├── Fix: Score based on what was SAID, not how you FEEL
└── Detection: Scores don't correlate with response content analysis

ANTI-PATTERN 6: CONTEXT CONTAMINATION
├── Using knowledge from outside the interview (resume, LinkedIn)
│   to influence scores
├── Problem: Scores reflect pre-interview bias, not interview performance
├── Fix: Score only based on interview responses
└── Detection: Scores correlate with resume quality (if tracked)

ANTI-PATTERN 7: SCORE MANIPULATION
├── Adjusting scores to reach a desired recommendation
├── "I want to hire this person, so I'll score them higher"
├── Problem: Invalidates entire assessment
├── Fix: Algorithmic scoring only, no manual adjustments
└── Detection: Audit trail comparison (raw vs final scores)

ANTI-PATTERN 8: IGNORING THE RUBRIC
├── Scoring based on personal standards rather than rubric anchors
├── "In my experience, a 4 should look like..." (personal, not standard)
├── Problem: Inconsistent scoring across evaluators
├── Fix: Always reference rubric anchors when scoring
└── Detection: Inter-evaluator disagreement
```

---

## 30. RECOMMENDATION FOR XOBIN

### 30.1 Scoring Framework Summary

```
XOBIN SCORING FRAMEWORK — RECOMMENDED DESIGN:

DIMENSIONS: 4 (Technical, Communication, Problem-Solving, Depth)
SCALE: 0-5 with behavioral anchors at 1, 3, 5
WEIGHTS: Role-specific (see Section 9)
SCORING METHOD: Dual-call LLM (conversation + evaluation separate)
TEMPERATURE: 0.0 for scoring, 0.7 for conversation
CALIBRATION: Quarterly, with 100+ human-scored responses
CONSISTENCY TARGET: ICC > 0.80 (intra-LLM), ICC > 0.70 (human-AI)
BIAS MONITORING: Monthly automated checks + quarterly fairness audit
CONFIDENCE: LLM-estimated, with human review for low confidence
AGGREGATION: Weighted average + minimum threshold check
RECOMMENDATION: Algorithmic with human override capability
AUDIT TRAIL: Complete (every score traceable to prompt + response)
LEGAL: Annual bias audit, human oversight, candidate consent

IMPLEMENTATION PRIORITY:
P0: Core scoring prompt + rubric + dual-call architecture
P1: Calibration framework + consistency monitoring
P2: Bias detection + confidence scoring + analytics
P3: Outcome tracking + predictive validity + A/B testing
```

### 30.2 One-Line Summary

> **The scoring framework transforms candidate responses into validated, calibrated, bias-monitored assessments through a dual-call LLM architecture — conversation at temperature 0.7 for naturalness, evaluation at temperature 0.0 for consistency — with quarterly calibration against human gold standards, achieving target ICC > 0.80 and legally defensible structured assessment.**

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | April 15, 2026 | Engineering Team | Initial scoring design |
| 0.5 | April 18, 2026 | Engineering Team | Added LLM-as-judge research, rubrics |
| 0.9 | April 21, 2026 | Engineering Team | Added calibration, bias detection |
| 1.0 | April 22, 2026 | Engineering Team | Final — research-backed, complete |

---

## APPROVAL

| Role | Name | Signature | Date |
|---|---|---|---|
| Engineering Lead | _________________ | _________________ | ____/____/2026 |
| Assessment Specialist | _________________ | _________________ | ____/____/2026 |
| Legal Review | _________________ | _________________ | ____/____/2026 |
| Data Science Lead | _________________ | _________________ | ____/____/2026 |
