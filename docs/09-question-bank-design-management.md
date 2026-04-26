# DOCUMENT 09: Question Bank Design & Management

## Research-Backed Technical Reference for Interview Question Architecture, Calibration & Lifecycle in Xobin's MetaHuman System

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-09 |
| **Title** | Question Bank Design & Management |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 through DOC-08 |
| **Related Documents** | DOC-07 (Interview Flow), DOC-10 (Scoring Rubric), DOC-08 (Persona) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

```
1.    What is a Question Bank — Definition & Purpose
2.    Interview Question Science — Research Foundations
3.    Question Taxonomy — Types, Categories & Formats
4.    Question Design Principles — Writing Effective Questions
5.    Difficulty Calibration — Assigning & Validating Levels
6.    Bloom's Taxonomy Alignment — Cognitive Demand Mapping
7.    Role-Specific Question Architecture
8.    Question Bank Data Model — Schema & Storage
9.    Question Lifecycle — Creation to Retirement
10.   Question-Answer Pair Design — Expected Answers & Rubrics
11.   Technical Question Design — Knowledge Through Design
12.   Behavioral Question Design — STAR Format Engineering
13.   Situational Question Design — Hypothetical Scenarios
14.   Question Selection Algorithm — Adaptive Engine
15.   Question Randomization — Fairness Through Variety
16.   Question Quality Assurance — Review & Validation
17.   Bias Detection & Mitigation in Questions
18.   Question Bank Scaling — 100 to 10,000 Questions
19.   RAG Integration — Knowledge Base Architecture
20.   Question Analytics — Measuring Effectiveness
21.   Question Bank Governance — Roles & Permissions
22.   Legal & Compliance Review
23.   Question Versioning — Change Tracking
24.   Multi-Language Question Support
25.   Dynamic Question Generation — AI-Assisted Creation
26.   Question Bank Testing — Validation Framework
27.   Question Bank API Design
28.   Question Bank for Multi-Round Interviews
29.   Question Bank Maintenance — Ongoing Operations
30.   Recommendation for Xobin
```

---

## 1. WHAT IS A QUESTION BANK — DEFINITION & PURPOSE

### 1.1 Formal Definition

A question bank is a **structured, curated repository of interview questions** organized by role, category, difficulty, and topic — each paired with expected answer guidelines, scoring rubrics, follow-up prompts, and metadata. It is the **content backbone** of the AI interview system: without it, the state machine has nothing to ask, the LLM has nothing to evaluate, and the candidate has nothing to respond to.

The question bank serves three simultaneous functions:

1. **Assessment instrument** — each question is a calibrated measurement tool designed to elicit evidence of specific competencies
2. **Conversation content** — each question is a conversational prompt that must sound natural when spoken by the AI persona
3. **Adaptive data** — each question carries metadata that enables the selection algorithm to build personalized, fair interview paths

### 1.2 Why Question Bank Design Matters

```
WHY QUESTION BANK DESIGN IS CRITICAL:

1. ASSESSMENT VALIDITY
   ├── The quality of interview questions directly determines
   │   the validity of the assessment
   ├── Poorly designed questions produce noise, not signal
   ├── Research: Well-designed structured interview questions
   │   have 0.51 validity coefficient (Schmidt & Hunter, 1998)
   └── Poorly designed questions drop to 0.14-0.20

2. CANDIDATE EXPERIENCE
   ├── Questions that feel relevant and fair → positive experience
   ├── Questions that feel arbitrary or trick-based → negative experience
   ├── Research: Question relevance is the #2 predictor of
   │   candidate satisfaction (after perceived fairness) (Hausknecht et al., 2004)
   └── Xobin implication: Every question must feel purposeful

3. LEGAL DEFENSIBILITY
   ├── Questions must be job-related and consistent
   ├── Same questions for all candidates (same role)
   ├── Questions must not discriminate (disparate impact)
   ├── Research: Structured interviews with job-related questions
   │   are legally defensible (EEOC Uniform Guidelines, 1978)
   └── Xobin implication: Question bank must be auditable

4. ADAPTIVE ASSESSMENT
   ├── Adaptive difficulty requires questions at every level
   ├── If bank is too small → candidates see repeat questions
   ├── If bank lacks difficulty range → can't differentiate skill levels
   ├── Research: Computerized Adaptive Testing (CAT) requires
   │   5-10× the number of questions as a fixed test (Wainer, 2000)
   └── Xobin implication: Need 200+ questions per role minimum

5. SCORING CONSISTENCY
   ├── Each question needs a rubric for consistent scoring
   ├── Without rubrics, LLM scoring is inconsistent
   ├── Research: Behavioral anchoring improves inter-rater
   │   reliability by 30% (Campion et al., 1997)
   └── Xobin implication: Every question must have a rubric
```

---

## 2. INTERVIEW QUESTION SCIENCE — RESEARCH FOUNDATIONS

### 2.1 Structured Interview Question Research

```
KEY RESEARCH FINDINGS:

1. QUESTION TYPE EFFECTIVENESS (Huffcutt et al., 2001)
   ├── Situational questions: r = 0.34 (predictive validity)
   ├── Behavioral questions: r = 0.36 (predictive validity)
   ├── Combination: r = 0.42 (highest validity)
   ├── Unstructured: r = 0.14 (lowest validity)
   └── IMPLICATION: Xobin should use a mix of situational and
       behavioral questions for maximum predictive validity

2. QUESTION DIFFICULTY AND DISCRIMINATION (Campion et al., 1997)
   ├── Questions that are too easy: No differentiation (ceiling effect)
   ├── Questions that are too hard: No differentiation (floor effect)
   ├── Optimal difficulty: 50-70% of candidates answer adequately
   ├── Discrimination: Questions should separate strong from weak
   └── IMPLICATION: Each question must be calibrated so that
       50-70% of target-level candidates score 3+ out of 5

3. QUESTION SPECIFICITY (Campion et al., 1997)
   ├── Specific questions produce more specific, scorable responses
   ├── Vague questions produce vague, unscoreable responses
   ├── Example: "Tell me about yourself" (vague, low validity)
   │   vs "Describe a specific API you designed and the
   │   trade-offs you made" (specific, high validity)
   └── IMPLICATION: Every question must be specific enough
       to elicit concrete, scorable responses

4. BEHAVIORAL VS SITUATIONAL (Janz et al., 1986)
   ├── Behavioral: "Tell me about a time when..." (past performance)
   ├── Situational: "What would you do if..." (hypothetical)
   ├── Behavioral better predicts future performance (r = 0.36)
   ├── Situational easier for entry-level (no experience needed)
   └── IMPLICATION: Use behavioral for experienced candidates,
       situational for entry-level, mix for mid-level

5. FOLLOW-UP PROBES (Campion et al., 1997)
   ├── Follow-up probes improve validity by 15-20%
   ├── Probes should target: specificity, reasoning, alternatives
   ├── Maximum 2 probes per question (diminishing returns)
   └── IMPLICATION: Every question must have 2-3 follow-up prompts

6. QUESTION ORDER EFFECTS (Maurer et al., 2003)
   ├── Primacy effect: First questions disproportionately influence ratings
   ├── Recency effect: Last questions disproportionately influence ratings
   ├── Mitigation: Randomize question order within categories
   └── IMPLICATION: Question selection must include randomization

7. COGNITIVE DEMAND AND BLOOM'S TAXONOMY (Anderson & Krathwohl, 2001)
   ├── Lower-order (Remember, Understand): Test knowledge
   ├── Middle-order (Apply, Analyze): Test skills
   ├── Higher-order (Evaluate, Create): Test judgment
   ├── Balanced mix produces most valid assessment
   └── IMPLICATION: Question bank must cover all Bloom's levels
```

### 2.2 Question Design Principles from Research

```
RESEARCH-BACKED QUESTION DESIGN PRINCIPLES:

PRINCIPLE 1: JOB-RELATEDNESS
├── Every question must relate to actual job tasks
├── "Would you use this in the role?" must be answerable as YES
├── Research: Job-related questions are legally defensible and
│   more predictive (EEOC Guidelines, 1978)
└── Test: Can you draw a clear line from this question to a
    specific job competency?

PRINCIPLE 2: BEHAVIORAL SPECIFICITY
├── Ask for specific examples, not general opinions
├── "Tell me about a time when..." > "What do you think about..."
├── Research: Specific behavioral questions produce 30% more
│   reliable scores than general questions (Campion et al., 1997)
└── Test: Does the question require a concrete example?

PRINCIPLE 3: ONE CONSTRUCT PER QUESTION
├── Each question should measure ONE competency
├── Don't combine: "Tell me about a time you led a team AND
│   resolved a conflict AND delivered under pressure"
├── Research: Multi-construct questions reduce scoring reliability
└── Test: Can you score this on a single dimension?

PRINCIPLE 4: CULTURAL NEUTRALITY
├── Questions must not assume specific cultural context
├── Avoid: "Tell me about your Thanksgiving project" (US-specific)
├── Use: "Tell me about a project with a tight deadline"
├── Research: Culturally biased questions reduce diversity by 15-20%
└── Test: Would this question make sense to a candidate from
    any cultural background?

PRINCIPLE 5: CLEAR AND UNAMBIGUOUS
├── Questions must be interpretable in only one way
├── Avoid: "Tell me about your experience with systems" (vague)
├── Use: "Describe a distributed system you designed and the
│   consistency model you chose"
├── Research: Ambiguous questions produce 40% more variance in
│   responses (noise, not signal)
└── Test: Could two people interpret this question differently?

PRINCIPLE 6: APPROPRIATE DIFFICULTY
├── Questions must match the target difficulty level
├── Level 1: Any competent candidate should answer
├── Level 5: Only exceptional candidates should answer well
├── Research: Optimal difficulty = 50-70% success rate
│   (Campion et al., 1997)
└── Test: What percentage of target-level candidates would
    score 3+ on this question?
```

---

## 3. QUESTION TAXONOMY — TYPES, CATEGORIES & FORMATS

### 3.1 Question Type Classification

```
QUESTION TYPE TAXONOMY:

DIMENSION 1: CONTENT TYPE
├── TECHNICAL: Tests knowledge, skills, and technical reasoning
│   ├── Knowledge: "What is X?" (factual recall)
│   ├── Comprehension: "Explain how X works" (understanding)
│   ├── Application: "How would you implement X?" (practical)
│   ├── Analysis: "What are the trade-offs between X and Y?" (evaluative)
│   └── Design: "Design a system that does X" (creative/synthesis)
│
├── BEHAVIORAL: Tests past performance as predictor of future behavior
│   ├── Achievement: "Tell me about a time you accomplished X"
│   ├── Challenge: "Describe a difficult situation you overcame"
│   ├── Conflict: "Tell me about a disagreement with a colleague"
│   ├── Failure: "Describe a time something went wrong"
│   └── Growth: "How have you developed your skills recently?"
│
└── SITUATIONAL: Tests judgment and reasoning in hypothetical scenarios
    ├── Problem-solving: "What would you do if X happened?"
    ├── Ethical: "How would you handle an ethical dilemma?"
    ├── Prioritization: "You have X and Y competing priorities..."
    ├── Interpersonal: "Your team member isn't pulling their weight..."
    └── Strategic: "You need to decide between X and Y approach..."

DIMENSION 2: RESPONSE FORMAT
├── OPEN-ENDED: Candidate provides extended verbal response
│   ├── Most common in AI interviews
│   ├── Produces richest data for LLM evaluation
│   └── Time: 30-120 seconds per response
│
├── STRUCTURED: Candidate follows a specific framework
│   ├── STAR format for behavioral (Situation, Task, Action, Result)
│   ├── Design framework for technical (Requirements, Approach, Trade-offs)
│   └── Produces more consistent, scorable responses
│
└── CLARIFICATION: Follow-up probes (not standalone questions)
    ├── Specificity: "Can you give a specific example?"
    ├── Reasoning: "What was your reasoning?"
    ├── Alternatives: "Did you consider other approaches?"
    ├── Impact: "What was the outcome?"
    └── Depth: "How would you handle [edge case]?"

DIMENSION 3: COGNITIVE LEVEL (Bloom's Taxonomy)
├── REMEMBER: Recall facts and basic concepts (Level 1)
├── UNDERSTAND: Explain ideas or concepts (Level 2)
├── APPLY: Use information in new situations (Level 3)
├── ANALYZE: Draw connections among ideas (Level 4)
├── EVALUATE: Justify a stand or decision (Level 5)
└── CREATE: Produce new or original work (Level 6)
```

### 3.2 Category Distribution by Interview Type

```
CATEGORY DISTRIBUTION:

TECHNICAL INTERVIEW (30 min, 15 questions):
├── Technical Knowledge:      3 questions (20%)
├── Technical Application:    4 questions (27%)
├── Technical Analysis:       3 questions (20%)
├── Technical Design:         2 questions (13%)
├── Behavioral (technical):   2 questions (13%)
└── Situational (technical):  1 question (7%)

BEHAVIORAL INTERVIEW (30 min, 12 questions):
├── Behavioral Achievement:   3 questions (25%)
├── Behavioral Challenge:     2 questions (17%)
├── Behavioral Conflict:      2 questions (17%)
├── Behavioral Failure:       1 question (8%)
├── Behavioral Growth:        2 questions (17%)
└── Situational (soft skills): 2 questions (17%)

MIXED INTERVIEW (30 min, 15 questions) — XOBIN DEFAULT:
├── Technical Knowledge:      2 questions (13%)
├── Technical Application:    2 questions (13%)
├── Technical Analysis:       2 questions (13%)
├── Technical Design:         1 question (7%)
├── Behavioral Achievement:   2 questions (13%)
├── Behavioral Challenge:     1 question (7%)
├── Behavioral Conflict:      1 question (7%)
├── Behavioral Growth:        1 question (7%)
├── Situational (mixed):      2 questions (13%)
└── Open/Reflection:          1 question (7%)
```

---

## 4. QUESTION DESIGN PRINCIPLES — WRITING EFFECTIVE QUESTIONS

### 4.1 The Question Anatomy

Every question in the Xobin bank has a structured anatomy:

```
QUESTION ANATOMY:

┌──────────────────────────────────────────────────────────────┐
│ QUESTION ANATOMY                                              │
│                                                               │
│  QUESTION TEXT: The actual words the avatar speaks            │
│  "Can you describe a time when you had to optimize a slow    │
│   database query? What was the situation and what did you do?"│
│                                                               │
│  METADATA:                                                    │
│  ├── question_id: q_backend_042                              │
│  ├── role: backend_engineer                                  │
│  ├── category: technical_application                         │
│  ├── topic: database_optimization                            │
│  ├── difficulty: 3                                           │
│  ├── bloom_level: apply                                      │
│  ├── time_limit: 120 seconds                                │
│  ├── position_tags: [mid_interview, core]                    │
│  └── version: 1.2                                            │
│                                                               │
│  EXPECTED ANSWER POINTS:                                     │
│  ├── Identifies a specific slow query                        │
│  ├── Describes diagnosis method (EXPLAIN, profiling)         │
│  ├── Explains optimization approach (indexing, rewriting)    │
│  ├── Mentions results (latency improvement, metrics)         │
│  └── Shows awareness of trade-offs (read vs write perf)      │
│                                                               │
│  SCORING RUBRIC:                                             │
│  ├── Technical 1: No specific example or incorrect approach  │
│  ├── Technical 3: Correct approach, some specifics           │
│  ├── Technical 5: Comprehensive, specific, trade-offs aware  │
│  └── (Detailed anchors for all 4 dimensions, all 6 levels)   │
│                                                               │
│  FOLLOW-UP PROMPTS:                                          │
│  ├── F1 (specificity): "What specific metrics improved?"     │
│  ├── F2 (reasoning): "Why did you choose indexing over       │
│  │                     query rewriting?"                     │
│  └── F3 (depth): "How would you approach this at 10× scale?" │
│                                                               │
│  CLARIFICATION VARIANT:                                      │
│  "Let me rephrase: Have you ever worked on making a          │
│   database query run faster? What steps did you take?"       │
│                                                               │
│  RELATIONS:                                                  │
│  ├── prerequisite: q_backend_015 (basic SQL knowledge)       │
│  ├── related: q_backend_043 (indexing strategies)            │
│  └── escalation: q_backend_078 (distributed query optim)     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 Question Writing Checklist

```
QUESTION WRITING CHECKLIST:

BEFORE WRITING:
□ Identify the competency being assessed
□ Determine the target difficulty level
□ Determine the Bloom's taxonomy level
□ Verify job-relatedness (maps to actual job tasks)
□ Check for existing similar questions (avoid duplicates)

WRITING THE QUESTION:
□ Question is specific (not vague or overly broad)
□ Question asks for ONE thing (not multi-part)
□ Question uses clear, simple language (8th-grade reading level)
□ Question is culturally neutral (no assumptions about background)
□ Question is gender-neutral (no gendered pronouns or roles)
□ Question can be spoken naturally (conversational, not academic)
□ Question fits within 30 seconds of speech delivery
□ Question doesn't give away the expected answer

WRITING THE EXPECTED ANSWER:
□ 3-5 key points that a good answer should include
□ Points are specific and observable (not subjective)
□ Points cover different quality levels (basic to excellent)
□ Points don't require a single "right answer" (multiple valid approaches)

WRITING THE RUBRIC:
□ Behavioral anchors for scores 1, 3, and 5 (minimum)
□ Anchors are specific and observable
□ All 4 dimensions covered (technical, communication, problem-solving, depth)
□ Rubric is consistent with other questions at same difficulty

WRITING FOLLOW-UPS:
□ At least 2 follow-up prompts
□ Follow-ups target different probes (specificity, reasoning, alternatives)
□ Follow-ups don't lead the candidate to the answer
□ Follow-ups are natural (would a human interviewer ask this?)

FINAL REVIEW:
□ Question has been reviewed by at least 2 subject matter experts
□ Question has been tested with 3+ sample responses
□ Question difficulty has been validated (50-70% of target candidates score 3+)
□ Question has no legal or compliance issues
□ Question has been assigned to appropriate role(s)
```

### 4.3 Good vs Bad Questions

```
GOOD QUESTION vs BAD QUESTION:

BAD: "Tell me about your experience with databases."
├── Problem: Too vague, no specific competency, unscoreable
├── Candidate could talk about anything (no signal)
└── Difficulty: Undefined

GOOD: "Describe a time you had to choose between SQL and NoSQL
       for a project. What factors influenced your decision?"
├── Specific: Asks for a concrete decision with reasoning
├── Job-related: Database selection is a real engineering task
├── Scoreable: Can assess technical knowledge, reasoning, trade-offs
├── Difficulty: 3 (mid-level, requires real experience)
└── Bloom's: Analyze (comparing and evaluating options)

---

BAD: "Do you know Kubernetes?"
├── Problem: Yes/no question, no depth, no signal
├── Candidate says "yes" → no information gained
└── Difficulty: 1 (trivially easy, no differentiation)

GOOD: "Walk me through how you would deploy a stateless
       application to a Kubernetes cluster. What configuration
       decisions would you make and why?"
├── Specific: Asks for a concrete process with reasoning
├── Job-related: K8s deployment is a real DevOps task
├── Scoreable: Can assess knowledge, application, reasoning
├── Difficulty: 3-4 (requires hands-on experience)
└── Bloom's: Apply + Analyze (using knowledge + evaluating options)

---

BAD: "What would you do if a team member was being difficult?"
├── Problem: Vague, hypothetical, no specifics
├── Candidate gives generic answer ("I'd communicate better")
└── Difficulty: Undefined, not predictive

GOOD: "Tell me about a specific time when you disagreed with a
       teammate about a technical approach. How did you handle
       the disagreement and what was the outcome?"
├── Specific: Asks for a concrete past event
├── Job-related: Technical disagreements happen daily
├── Scoreable: Can assess conflict resolution, communication, outcome
├── Difficulty: 2-3 (most candidates have this experience)
└── Bloom's: Evaluate (judging and resolving competing perspectives)

---

BAD: "How good are you at Python?"
├── Problem: Self-assessment, not behavioral, no signal
├── Everyone says "good" → no differentiation
└── Difficulty: Undefined

GOOD: "Describe a complex Python project you worked on. What
       design patterns did you use and why? What would you
       do differently if you started over?"
├── Specific: Asks for concrete project with reflection
├── Job-related: Python project work is the actual job
├── Scoreable: Can assess technical depth, design thinking, self-awareness
├── Difficulty: 3-4 (requires real project experience)
└── Bloom's: Evaluate (reflecting on past decisions)
```

---

## 5. DIFFICULTY CALIBRATION — ASSIGNING & VALIDATING LEVELS

### 5.1 Difficulty Level Definitions

```
DIFFICULTY LEVELS — CALIBRATED DEFINITIONS:

LEVEL 1 — ENTRY (Knowledge Recall)
├── WHO SHOULD ANSWER WELL: Any candidate with basic training
├── WHAT IT TESTS: Factual knowledge, definitions, basic concepts
├── EXAMPLE: "What is a REST API?"
├── EXPECTED SUCCESS RATE: 85-95% of candidates score 3+
├── BLOOM'S: Remember / Understand
├── INTERVIEW POSITION: Warmup (Q1-Q2)
└── DIFFERENTIATION: Minimal (most candidates get these right)

LEVEL 2 — FOUNDATIONAL (Understanding & Basic Application)
├── WHO SHOULD ANSWER WELL: Junior developers (0-2 years)
├── WHAT IT TESTS: Understanding of concepts, basic application
├── EXAMPLE: "Explain the difference between SQL and NoSQL databases.
│            When would you choose one over the other?"
├── EXPECTED SUCCESS RATE: 70-85% of candidates score 3+
├── BLOOM'S: Understand / Apply
├── INTERVIEW POSITION: Early (Q2-Q4)
└── DIFFERENTIATION: Low-Moderate

LEVEL 3 — INTERMEDIATE (Applied Knowledge)
├── WHO SHOULD ANSWER WELL: Mid-level developers (2-5 years)
├── WHAT IT TESTS: Practical application, real-world problem-solving
├── EXAMPLE: "Describe how you would implement rate limiting
│            for an API that handles 10,000 requests per second."
├── EXPECTED SUCCESS RATE: 50-70% of candidates score 3+
├── BLOOM'S: Apply / Analyze
├── INTERVIEW POSITION: Core (Q4-Q10)
└── DIFFERENTIATION: Moderate (separates mid from junior)

LEVEL 4 — ADVANCED (Analysis & Evaluation)
├── WHO SHOULD ANSWER WELL: Senior developers (5-8 years)
├── WHAT IT TESTS: Deep analysis, trade-off evaluation, system thinking
├── EXAMPLE: "Design a distributed caching strategy for a global
│            e-commerce platform. Discuss consistency, availability,
│            and partition tolerance trade-offs."
├── EXPECTED SUCCESS RATE: 30-50% of candidates score 3+
├── BLOOM'S: Analyze / Evaluate
├── INTERVIEW POSITION: Core-Advanced (Q7-Q13)
└── DIFFERENTIATION: High (separates senior from mid)

LEVEL 5 — EXPERT (Creation & Synthesis)
├── WHO SHOULD ANSWER WELL: Staff+ developers (8+ years)
├── WHAT IT TESTS: Original thinking, synthesis, architectural vision
├── EXAMPLE: "You're tasked with migrating a monolithic application
│            serving 50M daily users to microservices with zero
│            downtime. Design the migration strategy, including
│            risk mitigation, team coordination, and rollback plan."
├── EXPECTED SUCCESS RATE: 10-30% of candidates score 3+
├── BLOOM'S: Evaluate / Create
├── INTERVIEW POSITION: Advanced (Q10-Q15)
└── DIFFERENTIATION: Very High (separates staff from senior)
```

### 5.2 Difficulty Calibration Process

```
DIFFICULTY CALIBRATION PROCESS:

STEP 1: INITIAL ASSIGNMENT (by question author)
├── Author assigns difficulty based on level definitions
├── Author justifies assignment with reasoning
├── Author identifies target candidate level
└── Output: Draft difficulty (1-5)

STEP 2: PEER REVIEW (by 2+ subject matter experts)
├── Reviewers independently assess difficulty
├── Reviewers test with sample responses (3+ per question)
├── If reviewers disagree by >1 level → discussion required
└── Output: Reviewed difficulty (1-5)

STEP 3: EMPIRICAL CALIBRATION (after deployment)
├── Collect scores from 20+ real candidates
├── Calculate: What % of candidates score 3+ on this question?
├── Compare to target:
│   ├── Level 1: Target 85-95% → If outside, adjust
│   ├── Level 2: Target 70-85%
│   ├── Level 3: Target 50-70%
│   ├── Level 4: Target 30-50%
│   └── Level 5: Target 10-30%
├── If outside target range → adjust difficulty level
└── Output: Calibrated difficulty (1-5)

STEP 4: DISCRIMINATION ANALYSIS
├── Does the question separate strong from weak candidates?
├── Calculate point-biserial correlation:
│   ├── r > 0.3: Good discrimination
│   ├── r 0.1-0.3: Moderate discrimination
│   └── r < 0.1: Poor discrimination (consider removing)
├── Questions with poor discrimination should be revised or retired
└── Output: Discrimination score (r value)

STEP 5: ONGOING MONITORING
├── Recalibrate quarterly with new data
├── Track difficulty drift (questions may become easier/harder
│   over time as candidate pool changes)
├── Alert if success rate deviates >15% from target
└── Output: Quarterly calibration report
```

### 5.3 Difficulty Distribution Target

```
QUESTION BANK DIFFICULTY DISTRIBUTION:

TARGET DISTRIBUTION (per role, per 200 questions):

Level 1 (Entry):        20 questions (10%)
Level 2 (Foundational):  40 questions (20%)
Level 3 (Intermediate):  60 questions (30%)
Level 4 (Advanced):      50 questions (25%)
Level 5 (Expert):        30 questions (15%)

WHY THIS DISTRIBUTION:
├── Most interview time spent at Level 3-4 (core assessment)
├── Level 1-2 for warmup and baseline (not too many — ceiling effect)
├── Level 5 for differentiation of top candidates (not too many — floor effect)
├── Adaptive algorithm selects from appropriate level based on performance
└── Research: CAT literature recommends more items at target difficulty
    with fewer at extremes (Wainer, 2000)
```

---

## 6. BLOOM'S TAXONOMY ALIGNMENT — COGNITIVE DEMAND MAPPING

### 6.1 Bloom's Taxonomy for Interview Questions

```
BLOOM'S TAXONOMY — INTERVIEW APPLICATION:

LEVEL 1: REMEMBER (Recall facts and basic concepts)
├── Question pattern: "What is X?" / "Define X" / "List the types of X"
├── Interview use: Warmup, baseline knowledge check
├── Example: "What is the difference between a stack and a queue?"
├── Scoring: Binary-ish (knows it or doesn't), low differentiation
├── Bank allocation: 10% of questions
└── Difficulty mapping: Level 1

LEVEL 2: UNDERSTAND (Explain ideas or concepts)
├── Question pattern: "Explain how X works" / "Why does X happen?"
├── Interview use: Baseline comprehension, early interview
├── Example: "Explain how HTTP caching works and when it's useful."
├── Scoring: Can they explain clearly? Do they understand WHY?
├── Bank allocation: 15% of questions
└── Difficulty mapping: Level 1-2

LEVEL 3: APPLY (Use knowledge in new situations)
├── Question pattern: "How would you implement X?" / "Given Y, what would you do?"
├── Interview use: Core assessment, practical skills
├── Example: "How would you implement authentication for a REST API?"
├── Scoring: Practical approach, correct implementation, edge cases
├── Bank allocation: 25% of questions
└── Difficulty mapping: Level 2-3

LEVEL 4: ANALYZE (Draw connections, break down problems)
├── Question pattern: "What are the trade-offs?" / "Compare X and Y" / "Why did Z fail?"
├── Interview use: Core assessment, deeper understanding
├── Example: "Compare microservices and monolithic architectures.
│            What are the trade-offs for a team of 5 engineers?"
├── Scoring: Systematic comparison, awareness of trade-offs, contextual reasoning
├── Bank allocation: 25% of questions
└── Difficulty mapping: Level 3-4

LEVEL 5: EVALUATE (Justify decisions, assess approaches)
├── Question pattern: "Evaluate this approach" / "What would you recommend?" / "Was this the right call?"
├── Interview use: Advanced assessment, judgment
├── Example: "A team chose to use a message queue for real-time
│            notifications. Evaluate this decision. What are the
│            trade-offs, and would you have chosen differently?"
├── Scoring: Critical thinking, justified reasoning, awareness of alternatives
├── Bank allocation: 15% of questions
└── Difficulty mapping: Level 4-5

LEVEL 6: CREATE (Produce new solutions, design systems)
├── Question pattern: "Design a system that..." / "How would you architect..." / "Create a plan for..."
├── Interview use: Advanced assessment, architectural thinking
├── Example: "Design a real-time collaborative editing system
│            (like Google Docs) for 10,000 concurrent users."
├── Scoring: Completeness, creativity, trade-off awareness, scalability thinking
├── Bank allocation: 10% of questions
└── Difficulty mapping: Level 4-5
```

### 6.2 Bloom's Distribution by Interview Type

```
BLOOM'S DISTRIBUTION:

                    Remember  Understand  Apply  Analyze  Evaluate  Create
TECHNICAL INTERVIEW   10%       10%        25%    25%      15%       15%
BEHAVIORAL INTERVIEW   0%        5%        20%    30%      30%       15%
MIXED INTERVIEW       7%        8%        23%    27%      22%       13%

MIXED = Xobin default (balanced cognitive demand)
```

---

## 7. ROLE-SPECIFIC QUESTION ARCHITECTURE

### 7.1 Role Template Structure

```
ROLE TEMPLATE STRUCTURE:

Each role has a question bank template that defines:

1. ROLE IDENTIFICATION
   ├── role_id: "backend_engineer"
   ├── role_name: "Backend Software Engineer"
   ├── level: ["junior", "mid", "senior"]
   └── department: "Engineering"

2. COMPETENCY MAP
   ├── Core competencies (must assess):
   │   ├── Programming proficiency
   │   ├── System design
   │   ├── Database knowledge
   │   ├── API design
   │   └── Problem-solving
   ├── Secondary competencies (should assess):
   │   ├── Testing & quality
   │   ├── DevOps awareness
   │   └── Security awareness
   └── Soft competencies (always assess):
       ├── Communication
       ├── Collaboration
       ├── Learning agility
       └── Ownership

3. QUESTION ALLOCATION
   ├── Per competency: Minimum 2 questions per difficulty level
   ├── Per category: As defined in Section 3.2
   ├── Total per role: Minimum 200 questions
   └── Coverage: Every competency × every difficulty level

4. TOPIC MAP
   ├── Programming: [python, java, go, javascript, ...]
   ├── System Design: [distributed_systems, caching, queues, ...]
   ├── Databases: [sql, nosql, indexing, transactions, ...]
   ├── API: [rest, graphql, grpc, authentication, ...]
   ├── Testing: [unit, integration, e2e, tdd, ...]
   └── DevOps: [ci_cd, containers, monitoring, ...]
```

### 7.2 Role Coverage Matrix

```
ROLE COVERAGE MATRIX (Backend Engineer Example):

COMPETENCY          L1    L2    L3    L4    L5    TOTAL
────────────────────────────────────────────────────────
Programming         3     4     5     4     3     19
System Design       1     3     5     6     5     20
Databases           2     4     5     4     3     18
API Design          2     3     4     4     3     16
Testing             2     3     3     2     1     11
DevOps              1     2     3     2     1     9
Security            1     2     2     2     1     8
Communication       2     3     4     3     2     14
Collaboration       2     3     3     2     1     11
Learning            2     3     3     2     1     11
Ownership           2     2     3     2     1     10
────────────────────────────────────────────────────────
TOTAL               22    34    44    35    22    157

+ Situational:     3     5     8     5     3     24
+ Open/Reflection: 1     2     3     2     1     9
+ Buffer/Duplicate: 5     5     5     5     5     25
────────────────────────────────────────────────────────
GRAND TOTAL                                          215

Note: Buffer questions are alternatives for A/B testing and
to ensure no candidate sees the same question twice.
```

---

## 8. QUESTION BANK DATA MODEL — SCHEMA & STORAGE

### 8.1 Firestore Data Model

```
QUESTION BANK — FIRESTORE SCHEMA:

COLLECTION: question_banks/{role_id}/questions/{question_id}

DOCUMENT SCHEMA:
{
  // IDENTIFICATION
  "question_id": "q_backend_042",
  "version": "1.2",
  "created_at": "2026-03-15T10:00:00Z",
  "updated_at": "2026-04-10T14:30:00Z",
  "created_by": "sme_jane_doe",
  "status": "active",  // draft | review | active | deprecated | retired
  
  // CONTENT
  "question_text": "Describe a time when you had to optimize a slow database query...",
  "question_text_ssml": "<speak><prosody rate='95%'>Describe a time when...</prosody></speak>",
  "clarification_text": "Let me rephrase: Have you ever worked on making a database query run faster?",
  
  // CLASSIFICATION
  "role": "backend_engineer",
  "category": "technical_application",
  "topic": "database_optimization",
  "subtopic": "query_performance",
  "tags": ["sql", "performance", "optimization", "indexing"],
  "competency": "database_knowledge",
  
  // DIFFICULTY & COGNITIVE LEVEL
  "difficulty": 3,
  "difficulty_justification": "Requires hands-on experience with query optimization",
  "bloom_level": "apply",
  
  // TIMING
  "time_limit_seconds": 120,
  "soft_limit_seconds": 90,
  "delivery_time_seconds": 12,  // How long it takes avatar to speak
  
  // POSITION
  "position_tags": ["mid_interview", "core", "technical_block"],
  "min_position": 4,   // Don't ask before question 4
  "max_position": 12,  // Don't ask after question 12
  
  // EXPECTED ANSWER
  "expected_answer_points": [
    "Identifies a specific slow query with context",
    "Describes diagnosis method (EXPLAIN, profiling, logging)",
    "Explains optimization approach (indexing, query rewriting, caching)",
    "Mentions measurable results (latency reduction, throughput improvement)",
    "Shows awareness of trade-offs (read vs write, storage vs speed)"
  ],
  
  // SCORING RUBRIC
  "rubric": {
    "technical_accuracy": {
      "1": "No specific example, or approach is fundamentally wrong",
      "2": "Vague example, approach has significant gaps",
      "3": "Specific example with correct optimization approach",
      "4": "Detailed example with multiple optimization techniques and results",
      "5": "Comprehensive with trade-off analysis, metrics, and alternative approaches"
    },
    "communication_clarity": {
      "1": "Incomprehensible or completely disorganized",
      "2": "Understandable but rambling or unclear structure",
      "3": "Clear and organized, follows logical flow",
      "4": "Well-structured, concise, uses appropriate technical language",
      "5": "Exceptionally clear, compelling narrative, perfect structure"
    },
    "problem_solving": {
      "1": "No problem-solving approach evident",
      "2": "Some logic but misses key considerations",
      "3": "Logical approach considering main factors",
      "4": "Systematic approach with trade-off consideration",
      "5": "Creative, comprehensive approach with expert judgment"
    },
    "depth_of_knowledge": {
      "1": "No depth, surface-level only",
      "2": "Basic understanding, textbook-level",
      "3": "Good understanding, can explain WHY",
      "4": "Deep understanding, discusses edge cases",
      "5": "Expert understanding, synthesizes across domains"
    }
  },
  
  // FOLLOW-UPS
  "follow_ups": [
    {
      "type": "specificity",
      "prompt": "What specific metrics improved after your optimization?",
      "trigger": "response_lacks_metrics"
    },
    {
      "type": "reasoning",
      "prompt": "Why did you choose indexing over query rewriting in that case?",
      "trigger": "response_lacks_reasoning"
    },
    {
      "type": "depth",
      "prompt": "How would you approach this if the table had 100 million rows?",
      "trigger": "response_is_strong"
    }
  ],
  
  // RELATIONSHIPS
  "prerequisites": ["q_backend_015", "q_backend_022"],
  "related": ["q_backend_043", "q_backend_044"],
  "escalation": "q_backend_078",  // Harder version of this question
  
  // CALIBRATION DATA
  "calibration": {
    "times_asked": 156,
    "avg_score": 3.2,
    "success_rate": 0.58,  // % scoring 3+
    "discrimination": 0.35,  // point-biserial r
    "last_calibrated": "2026-04-01",
    "difficulty_adjustments": [
      {"date": "2026-03-01", "from": 4, "to": 3, "reason": "Success rate too low (0.35)"}
    ]
  },
  
  // USAGE TRACKING
  "usage": {
    "total_uses": 156,
    "last_used": "2026-04-20",
    "roles_used_for": ["backend_engineer", "fullstack_engineer"],
    "avg_interview_position": 7.3
  }
}
```

### 8.2 Storage Architecture

```
QUESTION BANK STORAGE:

PRIMARY: Firestore
├── Collection: question_banks/{role_id}/questions/{question_id}
├── Advantages: Real-time, scalable, integrates with Xobin platform
├── Query: By role, category, difficulty, topic, tags
└── Backup: Daily export to Cloud Storage

RAG INDEX: Vector Database (Pinecone or Firestore Vector)
├── Embedding: Question text + expected answer points
├── Purpose: Semantic search for question retrieval
├── Use case: "Find questions similar to X" or "Find questions about Y"
└── Update: On question create/update

CACHE: Memorystore Redis
├── Purpose: Pre-fetched question sets for active interviews
├── TTL: 1 hour (refresh from Firestore)
├── Key: "{role_id}:{interview_type}:{difficulty_range}"
└── Benefit: <1ms question retrieval during interview

BACKUP: Cloud Storage
├── Format: JSON export of full question bank
├── Frequency: Daily
├── Retention: 90 days
└── Purpose: Disaster recovery, audit trail
```

---

## 9. QUESTION LIFECYCLE — CREATION TO RETIREMENT

### 9.1 Lifecycle States

```
QUESTION LIFECYCLE:

┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  DRAFT   │───►│  REVIEW  │───►│  ACTIVE  │───►│DEPRECATED│
│          │    │          │    │          │    │          │
│ Author   │    │ SME      │    │ In use   │    │ Being    │
│ creates  │    │ reviews  │    │interviews│    │ phased   │
│ question │    │ + tests  │    │          │    │ out      │
└──────────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘
                     │               │               │
                     ▼               ▼               ▼
                ┌──────────┐    ┌──────────┐    ┌──────────┐
                │ REJECTED │    │RETIRED   │    │ ARCHIVED │
                │          │    │          │    │          │
                │ Doesn't  │    │ No longer│    │ Kept for │
                │ meet     │    │ used in  │    │ reference│
                │ quality  │    │any inter-│    │ only     │
                │ standards│    │  views   │    │          │
                └──────────┘    └──────────┘    └──────────┘
```

### 9.2 Lifecycle Transitions

```
LIFECYCLE TRANSITIONS:

DRAFT → REVIEW
├── Trigger: Author submits for review
├── Requirements: All fields complete, checklist passed
├── Reviewer: 2+ subject matter experts (SMEs)
└── Timeline: 3-5 business days for review

REVIEW → ACTIVE
├── Trigger: 2+ SMEs approve
├── Requirements: Rubric validated, difficulty assigned, follow-ups written
├── Validation: Tested with 3+ sample responses
└── Timeline: Immediate upon approval

REVIEW → REJECTED
├── Trigger: 1+ SME rejects with reason
├── Requirements: Specific feedback provided
├── Action: Author revises and resubmits
└── Max retries: 3 (then escalate to question bank manager)

ACTIVE → DEPRECATED
├── Trigger: Question effectiveness declining OR content outdated
├── Criteria:
│   ├── Discrimination < 0.1 for 3+ months
│   ├── Success rate deviates >20% from target
│   ├── Technology referenced is obsolete
│   └── Candidate complaints about question quality
├── Action: Mark deprecated, stop selecting for new interviews
└── Timeline: 30-day deprecation period (still valid for in-progress interviews)

DEPRECATED → RETIRED
├── Trigger: 30 days after deprecation, no active interviews using it
├── Action: Remove from selection algorithm
├── Data: Keep calibration data for historical analysis
└── Timeline: Immediate

ACTIVE → RETIRED (emergency)
├── Trigger: Legal issue, bias detected, critical error
├── Action: Immediate removal from selection
├── Notification: Question bank manager + legal team
└── Timeline: Immediate

ANY STATE → ARCHIVED
├── Trigger: Question retired for 90+ days
├── Action: Move to archive collection (cold storage)
├── Purpose: Historical reference, pattern analysis
└── Can be reactivated: Yes, with fresh review
```

---

## 10. QUESTION-ANSWER PAIR DESIGN — EXPECTED ANSWERS & RUBRICS

### 10.1 Expected Answer Design

```
EXPECTED ANSWER DESIGN:

PURPOSE: The expected answer is NOT the "correct answer" — it's a
guide for the LLM evaluator about what a GOOD answer looks like.
Many valid approaches may exist.

STRUCTURE:
├── Key Points: 3-5 things a good answer should include
├── Quality Levels: What differentiates a 1, 3, and 5 score
├── Common Mistakes: What candidates often get wrong
├── Red Flags: Answers that indicate fundamental misunderstanding
└── Alternative Approaches: Other valid ways to answer

EXAMPLE — "Design a rate limiter for an API":

KEY POINTS:
├── Identifies rate limiting algorithm (token bucket, sliding window, etc.)
├── Discusses where to implement (client, server, gateway, distributed)
├── Addresses storage/state (in-memory, Redis, distributed counter)
├── Handles edge cases (burst traffic, multiple endpoints, user tiers)
├── Discusses response to limit exceeded (429 status, retry-after header)

QUALITY LEVELS:
├── Score 1: "I'd use a counter" (no specifics, no trade-offs)
├── Score 3: Token bucket algorithm, in-memory, handles basic cases
├── Score 5: Distributed rate limiting with Redis, sliding window,
│   multiple tiers, graceful degradation, monitoring, and metrics

COMMON MISTAKES:
├── Only discusses client-side rate limiting (ignores server-side)
├── Doesn't address distributed systems (single-server thinking)
├── Doesn't mention what happens when limit is exceeded
└── Confuses rate limiting with load balancing

ALTERNATIVE APPROACHES:
├── Token bucket (most common)
├── Sliding window log (precise but memory-intensive)
├── Sliding window counter (good balance)
├── Leaky bucket (smooths traffic)
└── Any of these are valid — score based on reasoning, not algorithm choice
```

### 10.2 Rubric Design for LLM Evaluation

```
RUBRIC DESIGN FOR LLM EVALUATION:

The rubric must be specific enough that the LLM can consistently
score responses. Vague rubrics produce inconsistent scores.

BAD RUBRIC (vague):
├── Technical 1: "Poor answer"
├── Technical 3: "Okay answer"
├── Technical 5: "Great answer"
└── Problem: What makes an answer "poor" vs "okay"? LLM can't tell.

GOOD RUBRIC (behaviorally anchored):
├── Technical 1: "Answer is factually incorrect, shows fundamental
│   misunderstanding of rate limiting concepts, OR candidate says
│   'I don't know' with no attempt to reason through it."
├── Technical 2: "Answer mentions rate limiting but has significant
│   gaps (e.g., no algorithm mentioned, or describes algorithm
│   incorrectly, or doesn't address where to implement)."
├── Technical 3: "Answer correctly describes a rate limiting approach
│   (token bucket, sliding window, etc.) with reasonable implementation
│   details. May miss edge cases or distributed considerations."
├── Technical 4: "Answer demonstrates solid understanding with specific
│   algorithm choice, addresses implementation location, handles common
│   edge cases, and shows awareness of trade-offs."
├── Technical 5: "Answer is comprehensive: specific algorithm with
│   justification, distributed implementation, multiple tiers,
│   graceful degradation, monitoring, and discussion of alternatives."
└── Problem: Each level has specific, observable criteria that the
    LLM can evaluate against the candidate's actual response.
```

---

## 11. TECHNICAL QUESTION DESIGN — KNOWLEDGE THROUGH DESIGN

### 11.1 Technical Question Templates

```
TECHNICAL QUESTION TEMPLATES:

TEMPLATE 1: KNOWLEDGE CHECK (Level 1-2)
├── Pattern: "What is [concept]? Can you give an example of when you'd use it?"
├── Example: "What is database indexing? When would you add an index
│            to a table, and when would you avoid it?"
├── Tests: Factual knowledge + basic understanding
├── Time: 60 seconds
└── Follow-up: "Can you explain the trade-offs of adding too many indexes?"

TEMPLATE 2: EXPLAIN & APPLY (Level 2-3)
├── Pattern: "Explain how [technology] works. How would you use it to [task]?"
├── Example: "Explain how HTTP/2 differs from HTTP/1.1. How would
│            you leverage these differences when optimizing a web
│            application's performance?"
├── Tests: Understanding + practical application
├── Time: 90 seconds
└── Follow-up: "What are the limitations of HTTP/2?"

TEMPLATE 3: DESIGN CHALLENGE (Level 3-4)
├── Pattern: "Design a [system] that [requirement]. Walk me through
│            your approach, including [specific consideration]."
├── Example: "Design a notification system that delivers real-time
│            alerts to 1 million users. Walk me through your
│            architecture, including how you handle delivery
│            guarantees and scaling."
├── Tests: System design, trade-off awareness, scalability thinking
├── Time: 120 seconds
└── Follow-up: "How would you handle a 10× spike in notifications?"

TEMPLATE 4: TRADE-OFF ANALYSIS (Level 4)
├── Pattern: "Compare [approach A] and [approach B] for [scenario].
│            What are the trade-offs? Which would you choose and why?"
├── Example: "Compare using a message queue (Kafka) vs webhooks for
│            event-driven communication between microservices. What
│            are the trade-offs for a team of 8 engineers?"
├── Tests: Analytical thinking, contextual reasoning, decision-making
├── Time: 120 seconds
└── Follow-up: "What if the team grew to 50 engineers?"

TEMPLATE 5: DEBUGGING SCENARIO (Level 3-4)
├── Pattern: "You notice [symptom]. Walk me through your debugging
│            process. What tools would you use and why?"
├── Example: "You notice that API response times have increased from
│            100ms to 2 seconds over the past week. Walk me through
│            your investigation process."
├── Tests: Problem-solving methodology, tooling knowledge, systematic thinking
├── Time: 120 seconds
└── Follow-up: "You find the issue is a slow database query. What's next?"

TEMPLATE 6: ARCHITECTURAL DECISION (Level 4-5)
├── Pattern: "You need to [business requirement] with [constraints].
│            How would you approach this? What key decisions would
│            you make and what trade-offs would you accept?"
├── Example: "You need to migrate a monolithic application to
│            microservices while maintaining 99.9% uptime. The
│            system handles 10M requests/day. How would you
│            approach this migration?"
├── Tests: Architectural thinking, risk management, strategic planning
├── Time: 180 seconds
└── Follow-up: "How would you handle data consistency during migration?"
```

---

## 12. BEHAVIORAL QUESTION DESIGN — STAR FORMAT ENGINEERING

### 12.1 STAR Framework

```
STAR FRAMEWORK FOR BEHAVIORAL QUESTIONS:

S — SITUATION: "Tell me about a time when..."
   └── Sets the context (when, where, what was happening)

T — TASK: "What was your responsibility?"
   └── Defines the candidate's specific role

A — ACTION: "What did you do?"
   └── Describes the candidate's specific actions

R — RESULT: "What was the outcome?"
   └── Reveals the impact and what they learned

DESIGN PRINCIPLE: Questions should naturally elicit all four STAR
components. If a question only gets Situation and Task but not
Action and Result, the follow-up should probe for the missing parts.
```

### 12.2 Behavioral Question Library

```
BEHAVIORAL QUESTIONS — COMPETENCY MAPPING:

COMPETENCY: COLLABORATION
├── Q1 (Level 2): "Tell me about a time you worked with someone
│   whose working style was very different from yours."
├── Q2 (Level 3): "Describe a situation where you had to collaborate
│   with a team that was resistant to your technical approach."
├── Q3 (Level 4): "Tell me about a cross-functional project where
│   you had to align engineering, product, and design on a
│   controversial technical decision."
└── Follow-ups: "What was the outcome?" "What would you do differently?"

COMPETENCY: CONFLICT RESOLUTION
├── Q1 (Level 2): "Tell me about a disagreement you had with a
│   teammate about a technical approach."
├── Q2 (Level 3): "Describe a time when you received critical
│   feedback that you initially disagreed with."
├── Q3 (Level 4): "Tell me about a situation where two senior
│   engineers on your team had fundamentally different architectural
│   visions. How did you help resolve it?"
└── Follow-ups: "How did you feel about the outcome?" "What did you learn?"

COMPETENCY: LEADERSHIP
├── Q1 (Level 2): "Tell me about a time you took initiative on a
│   project without being asked."
├── Q2 (Level 3): "Describe a situation where you had to influence
│   a decision without formal authority."
├── Q3 (Level 4): "Tell me about a time you had to make a difficult
│   technical decision that affected the entire team."
└── Follow-ups: "How did you get buy-in?" "What was the impact?"

COMPETENCY: FAILURE & LEARNING
├── Q1 (Level 2): "Tell me about a time something you worked on
│   didn't go as planned."
├── Q2 (Level 3): "Describe a technical decision you made that
│   you later realized was wrong. What happened?"
├── Q3 (Level 4): "Tell me about a project that failed despite
│   your team's best efforts. What did you learn?"
└── Follow-ups: "What would you do differently?" "How did this change your approach?"

COMPETENCY: OWNERSHIP
├── Q1 (Level 2): "Tell me about a time you went above and beyond
│   what was expected of you."
├── Q2 (Level 3): "Describe a situation where you identified a
│   problem that wasn't your responsibility but you addressed it anyway."
├── Q3 (Level 4): "Tell me about a time you took ownership of a
│   failing project and turned it around."
└── Follow-ups: "What motivated you?" "What was the result?"

COMPETENCY: COMMUNICATION
├── Q1 (Level 2): "Tell me about a time you had to explain a
│   complex technical concept to a non-technical audience."
├── Q2 (Level 3): "Describe a situation where miscommunication
│   caused a problem on your team. How did you resolve it?"
├── Q3 (Level 4): "Tell me about a time you had to present a
│   controversial technical recommendation to senior leadership."
└── Follow-ups: "How did you tailor your message?" "What was the outcome?"
```

---

## 13. SITUATIONAL QUESTION DESIGN — HYPOTHETICAL SCENARIOS

### 13.1 Situational Question Framework

```
SITUATIONAL QUESTION FRAMEWORK:

STRUCTURE:
├── Scenario: Realistic workplace situation
├── Constraint: Time, resource, or political limitation
├── Question: "What would you do? Walk me through your approach."
└── Evaluation: Approach quality, not "right answer"

DESIGN PRINCIPLES:
├── Scenario must be realistic (based on actual workplace situations)
├── Scenario must have multiple valid approaches (no single "right" answer)
├── Scenario must include a tension or constraint (not trivially easy)
├── Scenario must be job-related (would this actually happen in the role?)
└── Scenario must not require insider knowledge (any qualified candidate
    can reason about it)
```

---

## 14. QUESTION SELECTION ALGORITHM — ADAPTIVE ENGINE

### 14.1 Selection Algorithm Design

```
QUESTION SELECTION ALGORITHM:

INPUTS:
├── role_id: "backend_engineer"
├── interview_type: "mixed"
├── total_questions: 15
├── difficulty_base: 3
├── difficulty_current: 3 (adjusted by performance)
├── questions_already_asked: [q_001, q_003, q_007, ...]
├── mandatory_topics: ["system_design", "api_design", "databases"]
├── mandatory_categories: {"technical": 7, "behavioral": 5, "situational": 3}
├── time_remaining: 1200 seconds
└── candidate_scores_so_far: [3.5, 4.0, 2.5, ...]

ALGORITHM:

Step 1: FILTER
├── Remove: questions_already_asked
├── Remove: questions with status != "active"
├── Remove: questions outside position range for current question number
├── Remove: questions from categories already at quota
└── Output: eligible_questions

Step 2: SCORE (each eligible question gets a priority score)
├── Topic Coverage Score: +3 if topic not yet covered AND is mandatory
├── Difficulty Match Score: +5 if difficulty == difficulty_current
│   ├── +3 if difficulty == difficulty_current ± 1
│   └── +0 if difficulty difference > 1
├── Category Balance Score: +2 if category underrepresented
├── Bloom's Balance Score: +2 if Bloom's level underrepresented
├── Discrimination Score: +question.discrimination (0-1)
├── Freshness Score: +1 if used < 10 times (prefer underused)
├── Prerequisite Score: +2 if prerequisites were covered
└── Random Factor: +random(0, 2) (prevent deterministic selection)

Step 3: SELECT
├── Sort eligible_questions by total priority score (descending)
├── Select top-scoring question
├── If top question has tie → random selection among tied
└── Output: selected_question

Step 4: VALIDATE
├── Check: Question not asked in last 30 days to any candidate (prevent leaks)
├── Check: Question not part of current A/B test exclusion group
├── Check: Question text doesn't conflict with previous question (no redundancy)
└── If validation fails → select next-highest scoring question
```

---

## 15. QUESTION RANDOMIZATION — FAIRNESS THROUGH VARIETY

### 15.1 Randomization Strategy

```
QUESTION RANDOMIZATION:

PURPOSE: Prevent question order effects (primacy/recency bias)
and ensure candidates can't share questions with future candidates.

STRATEGY: CONSTRAINED RANDOMIZATION
├── Within each category block, randomize question order
├── Maintain difficulty progression (don't jump randomly between 1 and 5)
├── Ensure mandatory topics appear by position X
├── Ensure no two candidates see identical question sequence
└── Research: Constrained randomization preserves structure while
    reducing order effects (Maurer et al., 2003)

IMPLEMENTATION:
├── Questions grouped into "blocks" by category
│   Block 1: Technical (Q1-Q2) — randomized within block
│   Block 2: Behavioral (Q3) — randomized within block
│   Block 3: Technical (Q4-Q7) — randomized within block
│   Block 4: Behavioral (Q8-Q9) — randomized within block
│   Block 5: Mixed (Q10-Q13) — randomized within block
│   Block 6: Closing (Q14-Q15) — randomized within block
├── Within each block, randomize selection
├── Between blocks, maintain progression
└── Seed: Use session_id as random seed (deterministic but unique)
```

---

## 17. BIAS DETECTION & MITIGATION IN QUESTIONS

### 17.1 Bias Types in Questions

```
QUESTION BIAS TYPES:

1. CULTURAL BIAS
   ├── Example: "Tell me about your experience with Thanksgiving deadlines"
   ├── Fix: "Tell me about your experience with tight end-of-year deadlines"

2. GENDER BIAS
   ├── Example: "How do you handle aggressive teammates?"
   ├── Fix: "How do you handle teammates with very direct communication styles?"

3. SOCIOECONOMIC BIAS
   ├── Example: "Tell me about a personal project you built"
   ├── Fix: "Tell me about a project (professional or personal) where
   │        you went beyond the basic requirements"

4. EXPERIENCE BIAS
   ├── Example: "Describe your experience leading a team of 10+"
   ├── Fix: "Tell me about a time you influenced or coordinated
   │        work across multiple people"

5. EDUCATION BIAS
   ├── Example: "How did you apply what you learned in your CS degree?"
   ├── Fix: "How did you develop your approach to [technical concept]?"
```

---

## 18. QUESTION BANK SCALING — 100 TO 10,000 QUESTIONS

### 18.1 Scaling Roadmap

- **PHASE 1 (Month 1-2):** MVP BANK (100 questions per role, 3 core roles).
- **PHASE 2 (Month 3-4):** PRODUCTION BANK (200 questions per role, 5 major roles).
- **PHASE 3 (Month 5-6):** SCALE (500 questions per role, 10+ roles).

---

## 19. RAG INTEGRATION — KNOWLEDGE BASE ARCHITECTURE

### 19.1 RAG for Question Selection
Enable semantic search for question retrieval beyond simple metadata filtering. Query Vector DB for "Find questions similar to candidate's weak area" or "Find questions about [topic] at difficulty [N]".

### 19.2 RAG for Dynamic Follow-Ups
Instead of using only pre-written follow-ups, use RAG to retrieve the most relevant follow-up based on what the candidate actually said (e.g., if they mention "Redis", RAG retrieves a Redis-specific probe).

---

## 22. LEGAL & COMPLIANCE REVIEW

### 22.1 Legal Requirements
1. **JOB-RELATEDNESS (EEOC):** Every question must be demonstrably related to job performance.
2. **CONSISTENCY (Title VII):** Same questions for all candidates in the same role/round.
3. **NON-DISCRIMINATION:** No questions about age, gender, race, religion, or disability.
4. **CANDIDATE CONSENT:** Inform that interview is AI-conducted and obtain recording consent.

---

## 25. DYNAMIC QUESTION GENERATION — AI-ASSISTED CREATION

### 25.1 Workflow
1. SME defines core parameters (role, competency, difficulty).
2. LLM generates draft (text, rubric, follow-ups).
3. SME reviews and edits (mandatory human review).
4. Assessment specialist validates rubric quality.

---

## 30. RECOMMENDATION FOR XOBIN

### 30.1 Question Bank Strategy Summary
Implement a **constrained randomization** algorithm with **adaptive difficulty** selection. Build a Firestore-backed bank starting with 200 questions per role. Prioritize **behaviorally anchored rubrics** to ensure LLM evaluation remains objective and consistent across the candidate pool.

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Engineering Team | Final technical reference for Question Bank |
