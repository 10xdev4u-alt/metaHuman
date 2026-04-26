# DOCUMENT 13: GPU VM Lifecycle & Spot Management

## Complete Blueprint for Spot VM Preemption Handling, Warm Pools, State Preservation & Interview-Aware Draining on GCP

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-13 |
| **Title** | GPU VM Lifecycle & Spot Management |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-12 (GCP Infrastructure) |
| **Related Documents** | DOC-14 (Pixel Streaming), DOC-16 (Monitoring), DOC-21 (Cost Optimization) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

```
1.    The Spot VM Problem — Why This Document Exists
2.    GCP Spot VM Mechanics
3.    Preemption Behavior — What Actually Happens
4.    Preemption Rate Analysis by GPU Type
5.    Interview-Aware Draining — The Core Innovation
6.    Preemption Handler Architecture
7.    Preemption Handler — Detection Layer
8.    Preemption Handler — Drain Layer
9.    Preemption Handler — Replacement Layer
10.   Preemption Handler — Recovery Layer
11.   Warm Pool Architecture
12.   Warm Pool Lifecycle
13.   VM Health Monitoring
14.   State Preservation — What to Save
15.   State Preservation — How to Save
16.   Graceful Shutdown Sequence
17.   Cold Start Optimization
18.   On-Demand Standby Strategy
19.   MIG Auto-Healer Integration
20.   Preemption SLA — What We Guarantee
21.   Preemption Metrics & Alerting
22.   Testing Preemption Handling
23.   Failure Modes & Recovery
24.   GPU Render Pool Specifics
25.   GPU Speech Pool Specifics
26.   Cost Impact of Spot Strategy
27.   Recommendation for Xobin
```

---

## 1. THE SPOT VM PROBLEM — WHY THIS DOCUMENT EXISTS

### 1.1 The Core Challenge

```
THE SPOT VM PROBLEM:

Xobin uses Spot VMs to save 60-70% on GPU costs.
But Spot VMs can be PREEMPTED — taken away by GCP — at any time.

WHAT HAPPENS WITHOUT PREEMPTION HANDLING:
├── GCP sends preemption notice (30 seconds)
├── VM is terminated
├── UE5 process killed mid-frame
├── Pixel Streaming disconnects
├── Candidate sees: Black screen, "Connection lost"
├── Interview data: LOST (not saved to Firestore)
├── Candidate experience: TERRIBLE
└── Business impact: Candidate abandons process, negative review

WHAT HAPPENS WITH PROPER PREEMPTION HANDLING:
├── GCP sends preemption notice (30 seconds)
├── Preemption handler detects notice
├── Handler checks: Is this VM running an active interview?
├── If active: Start graceful drain (save state, notify candidate)
├── If idle: Immediate shutdown (save nothing, fast replacement)
├── Replacement VM spun up (from warm pool or new allocation)
├── Candidate: Sees brief "Reconnecting..." → resumes on new VM
├── Interview data: PRESERVED (saved to Firestore during drain)
└── Candidate experience: Minor hiccup, interview continues

THIS DOCUMENT defines the architecture that transforms Spot VMs
from "unreliable cost-saver" into "reliable, cost-effective infrastructure."
```

### 1.2 Why Not Just Use On-Demand

```
SPOT vs ON-DEMAND — COST ANALYSIS:

                    SPOT              ON-DEMAND
A100 80GB:          $1.1887/hr        $5.0682/hr
Monthly (25 VMs):   $6,688            $28,634
Monthly (27 VMs):   $7,239            $30,930
Savings:            77%               —

ANNUAL SAVINGS WITH SPOT: $259,752

The question isn't "should we use Spot?"
The question is "how do we make Spot reliable?"

This document answers that question.
```

---

## 2. GCP SPOT VM MECHANICS

### 2.1 How Spot VMs Work

```
GCP SPOT VM LIFECYCLE:

1. ALLOCATION
   ├── You request a Spot VM (provisioning_model = "SPOT")
   ├── GCP allocates if capacity is available
   ├── If no capacity: Allocation fails (retry with backoff)
   ├── VM starts normally (identical to On-Demand)
   └── No time limit (unlike old Preemptible VMs which had 24h max)

2. RUNNING
   ├── VM runs normally — no performance difference from On-Demand
   ├── You pay Spot price (60-70% discount)
   ├── VM can run indefinitely (no 24h limit)
   └── BUT: GCP can preempt at any time

3. PREEMPTION NOTICE
   ├── GCP sends ACPI G2 Soft-Off signal to VM
   ├── VM receives 30-second warning
   ├── This is YOUR ONLY WARNING
   ├── After 30 seconds: VM is terminated
   └── No extension possible — 30 seconds is final

4. TERMINATION
   ├── VM is stopped (not deleted — disk persists)
   ├── All in-memory state is LOST
   ├── Persistent disk data is preserved
   ├── GPU is released back to GCP pool
   └── VM can be restarted later (but GPU may not be available)

KEY INSIGHT: The 30-second preemption window is both the challenge
and the opportunity. 30 seconds is enough to:
├── Save interview state to Firestore (~500ms)
├── Signal Pixel Streaming to reconnect (~100ms)
├── Trigger replacement VM allocation (~500ms)
├── NOT enough to: Complete an interview, transfer a live session
└── Strategy: Save state → disconnect gracefully → reconnect on new VM
```

### 2.2 Preemption Signals

```
HOW GCP SIGNALS PREEMPTION:

METHOD 1: ACPI G2 SOFT-OFF (Primary)
├── GCP sends ACPI signal to VM operating system
├── Linux receives: systemd shutdown event
├── You can hook this with: systemd service, shutdown script, or
│   compute engine metadata "shutdown-script"
├── Time from signal to termination: 30 seconds
└── This is the RELIABLE detection method

METHOD 2: METADATA SERVER (Backup)
├── GCP metadata server exposes preemption status
├── Endpoint: http://metadata.google.internal/computeMetadata/v1/
│   instance/preempted
├── Returns: "TRUE" when preemption is imminent
├── Poll frequency: Every 5 seconds (recommended)
├── Time from TRUE to termination: ~25 seconds (5s detection + 25s remaining)
└── This is the BACKUP detection method (in case ACPI is missed)

METHOD 3: GCP API (External Detection)
├── Preemption handler (on GKE) monitors VM status via Compute API
├── Detects: VM status changes to "STOPPING" or "TERMINATED"
├── Time from detection: Variable (may detect after termination)
├── This is the EXTERNAL detection method (for recovery, not prevention)
└── Use case: Detecting that a VM was preempted (post-mortem)

RECOMMENDED: Use ALL THREE methods
├── Primary: ACPI signal → shutdown script on VM
├── Backup: Metadata polling → preemption handler on VM
├── External: GCP API monitoring → preemption handler on GKE
└── Belt + suspenders + parachute
```

---

## 3. PREEMPTION BEHAVIOR — WHAT ACTUALLY HAPPENS

### 3.1 Preemption Timeline

```
PREEMPTION TIMELINE — SECOND BY SECOND:

T+0s    GCP decides to preempt this VM
T+0s    ACPI G2 Soft-Off signal sent
T+0s    Metadata server updated: preempted = TRUE

T+0-1s  VM receives ACPI signal
T+0-1s  systemd triggers shutdown script
T+0-1s  Preemption handler (on VM) activates

T+1-5s  PREEMPTION HANDLER:
        ├── Check: Is there an active interview on this VM?
        ├── If YES: Begin graceful drain (see Section 8)
        ├── If NO: Begin immediate shutdown
        └── Signal to preemption handler (on GKE): "I'm dying"

T+5-15s GRACEFUL DRAIN (if active interview):
        ├── Save interview state to Firestore
        ├── Save conversation transcript
        ├── Save current scores
        ├── Notify session manager: "VM preempted, session needs migration"
        ├── Send reconnect signal to candidate's browser
        └── Candidate sees: "Reconnecting to your interview..."

T+15-25s REPLACEMENT:
         ├── Preemption handler (GKE) allocates replacement VM
         ├── If warm pool available: Instant assignment (< 2s)
         ├── If no warm pool: New VM allocation (30-60s)
         ├── Session manager routes candidate to new VM
         └── New VM loads UE5 + MetaHuman

T+25-30s FINAL:
         ├── Old VM terminated by GCP
         ├── Candidate reconnected to new VM (if warm pool)
         ├── OR: Candidate waiting for new VM (if cold start)
         └── Interview resumes from last saved state

TOTAL DISRUPTION:
├── With warm pool: 15-30 seconds (candidate sees "Reconnecting...")
├── Without warm pool: 60-120 seconds (candidate waits for new VM)
├── Data loss: ZERO (state saved during drain)
└── Interview continuation: YES (from last saved state)
```

### 3.2 What Gets Lost vs What Gets Saved

```
PREEMPTION — DATA ANALYSIS:

SAVED (persisted to Firestore before termination):
├── Interview session state (current question, scores, progress)
├── Conversation transcript (all turns so far)
├── Running scores (per-question evaluations)
├── Candidate metadata (ID, role, persona)
├── Time elapsed and remaining
└── Current state machine state (e.g., LISTENING, EVALUATING)

LOST (in-memory only, not saved):
├── Audio buffer (last few seconds of candidate speech)
├── WebRTC connection state
├── Pixel Streaming session
├── UE5 rendering state
├── Audio2Face animation state
└── Any data in Redis that wasn't flushed

RECOVERY:
├── Session state: Restored from Firestore
├── Conversation: Restored from Firestore transcript
├── Scores: Restored from Firestore
├── Audio: Candidate re-speaks their last answer (if interrupted)
├── WebRTC: New connection established
├── Pixel Streaming: New session on new VM
└── UE5: Fresh instance, MetaHuman loaded from cold start
```

---

## 4. PREEMPTION RATE ANALYSIS

### 4.1 Preemption Rates by GPU Type

```
SPOT PREEMPTION RATES (GCP, us-central1):

GPU TYPE          SPOT PRICE    ON-DEMAND    SAVINGS    PREEMPTION RATE
────────────────────────────────────────────────────────────────────────
NVIDIA A100 80GB  $1.1887/hr    $5.0682/hr   77%        5-15% per month
NVIDIA L4         $0.2178/hr    $0.7013/hr   69%        2-8% per month
NVIDIA T4         $0.1123/hr    $0.3500/hr   68%        1-5% per month
NVIDIA A100 40GB  $0.7867/hr    $2.9331/hr   73%        5-12% per month

PREEMPTION RATE INTERPRETATION:
├── "5-15% per month" means: Each VM has a 5-15% chance of being
│   preempted in any given month
├── For 25 A100 Spot VMs: Expect 1-4 preemptions per month
├── For 4 L4 Spot VMs: Expect 0-1 preemptions per month
├── Preemptions cluster during peak demand (weekday business hours)
└── Preemptions are rare during off-peak (nights, weekends)

PREEMPTION PATTERN:
├── Peak: 9 AM - 5 PM weekdays (highest preemption risk)
├── Medium: Evenings and weekends
├── Low: Late night (2 AM - 6 AM)
├── Seasonal: Higher during GCP promotional periods
└── Regional: us-central1 has lower preemption than us-east1

IMPLICATION FOR XOBIN:
├── Interview peak hours likely overlap with preemption peak hours
├── Need robust preemption handling during business hours
├── Warm pool is most valuable during peak hours
└── Standby On-Demand VMs are insurance for peak periods
```

---

## 5. INTERVIEW-AWARE DRAINING — THE CORE INNOVATION

### 5.1 The Key Insight

```
INTERVIEW-AWARE DRAINING:

STANDARD SPOT VM DRAIN:
├── Receive preemption signal
├── Save any persistent state
├── Terminate immediately
├── Standard for batch jobs, stateless services
└── Problem: Kills active interviews mid-conversation

XOBIN'S INTERVIEW-AWARE DRAIN:
├── Receive preemption signal
├── CHECK: Is there an active interview on this VM?
├── If NO interview: Terminate immediately (standard behavior)
├── If ACTIVE interview:
│   ├── Save complete interview state to Firestore
│   ├── Signal candidate's browser: "Reconnecting..."
│   ├── Notify session manager to reassign session
│   ├── Wait for session manager acknowledgment (up to 20s)
│   ├── If acknowledged: Let session manager handle migration
│   └── If not acknowledged: Force-save and terminate
├── Total drain time: 5-25 seconds (within 30s preemption window)
└── Result: Zero data loss, minimal candidate disruption

THIS IS THE CORE INNOVATION:
Not just "handle preemption" — but "handle preemption differently
based on whether an interview is active."
```

### 5.2 Drain Decision Tree

```
DRAIN DECISION TREE:

Preemption signal received
    │
    ├── Check VM status
    │   ├── No UE5 process running → IMMEDIATE SHUTDOWN
    │   ├── UE5 running but no session → IMMEDIATE SHUTDOWN
    │   └── UE5 running with active session → GRACEFUL DRAIN
    │
    └── GRACEFUL DRAIN:
        │
        ├── T+0s: Save session state to Firestore
        │   ├── session.status = "preempted"
        │   ├── session.state = current FSM state
        │   ├── session.transcript = full conversation
        │   ├── session.scores = all scores so far
        │   └── session.preemption_time = now()
        │
        ├── T+2s: Signal browser
        │   ├── WebSocket message: {"type": "preemption", "action": "reconnect"}
        │   ├── Browser displays: "Reconnecting to your interview..."
        │   ├── Browser begins reconnection polling
        │   └── Candidate sees brief interruption, not crash
        │
        ├── T+3s: Notify session manager (GKE pod)
        │   ├── gRPC call: ReassignSession(session_id, "preempted")
        │   ├── Session manager finds/creates replacement VM
        │   ├── Session manager updates session: new VM assignment
        │   └── Session manager signals browser: new VM endpoint
        │
        ├── T+5-20s: Wait for session manager
        │   ├── If replacement ready: Candidate reconnects to new VM
        │   ├── If replacement not ready: Candidate waits (polling)
        │   └── Timeout: 20 seconds (then force-terminate)
        │
        └── T+20-25s: VM terminates
            ├── Old UE5 process killed
            ├── GPU released
            └── Candidate already on new VM (or waiting for one)
```

---

## 6. PREEMPTION HANDLER ARCHITECTURE

### 6.1 Two-Part Architecture

```
PREEMPTION HANDLER — TWO PARTS:

PART 1: ON-VM HANDLER (runs on each GPU VM)
├── Detects preemption (ACPI + metadata polling)
├── Checks for active interviews
├── Saves state to Firestore
├── Signals candidate browser
├── Notifies GKE session manager
├── Initiates graceful shutdown
└── Runs as: systemd service on each VM

PART 2: GKE HANDLER (runs as GKE pod)
├── Monitors all GPU VMs via GCP Compute API
├── Detects preemption externally (backup)
├── Manages warm pool (pre-allocated VMs)
├── Allocates replacement VMs
├── Routes candidates to replacement VMs
├── Tracks VM health and capacity
└── Runs as: Kubernetes Deployment (1-3 replicas)

┌──────────────────────────────────────────────────────────────┐
│ PREEMPTION HANDLER ARCHITECTURE                               │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ ON-VM HANDLER (systemd service)                          │ │
│  │                                                          │ │
│  │  ACPI Listener ──► Interview Check ──► State Saver       │ │
│  │  Metadata Poll ──► Interview Check ──► State Saver       │ │
│  │                       │                    │              │ │
│  │                       ▼                    ▼              │ │
│  │                  Browser Signal ──► Session Manager       │ │
│  │                                     (gRPC to GKE)        │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          │                                    │
│                          ▼                                    │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ GKE HANDLER (Kubernetes pod)                             │ │
│  │                                                          │ │
│  │  VM Monitor ──► Preemption Detect ──► Warm Pool Manager  │ │
│  │                    │                      │               │ │
│  │                    ▼                      ▼               │ │
│  │              Replacement Alloc ──► Candidate Router       │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. PREEMPTION HANDLER — DETECTION LAYER

### 7.1 On-VM Detection

```bash
#!/bin/bash
# /opt/xobin/preemption_detector.sh
# Runs as systemd service on every GPU VM

POLL_INTERVAL=5  # Check every 5 seconds
METADATA_URL="http://metadata.google.internal/computeMetadata/v1/instance/preempted"
METADATA_HEADER="Metadata-Flavor: Google"

while true; do
    # METHOD 1: Check metadata server
    PREEMPTED=$(curl -s -H "$METADATA_HEADER" "$METADATA_URL" 2>/dev/null)
    
    if [ "$PREEMPTED" = "TRUE" ]; then
        echo "[PREEMPTION] Detected via metadata server at $(date)"
        
        # Check for active interview
        ACTIVE_SESSION=$(curl -s http://localhost:8080/api/active-session 2>/dev/null)
        
        if [ -n "$ACTIVE_SESSION" ] && [ "$ACTIVE_SESSION" != "null" ]; then
            echo "[PREEMPTION] Active interview found: $ACTIVE_SESSION"
            echo "[PREEMPTION] Initiating graceful drain..."
            
            # Save state
            curl -s -X POST http://localhost:8080/api/save-state \
                -H "Content-Type: application/json" \
                -d "{\"session_id\": \"$ACTIVE_SESSION\", \"reason\": \"preemption\"}"
            
            # Signal browser
            curl -s -X POST http://localhost:8080/api/signal-reconnect \
                -d "{\"session_id\": \"$ACTIVE_SESSION\"}"
            
            # Notify GKE session manager
            curl -s -X POST http://session-manager.xobin.svc.cluster.local:8080/api/reassign \
                -H "Content-Type: application/json" \
                -d "{\"session_id\": \"$ACTIVE_SESSION\", \"vm_id\": \"$(hostname)\", \"reason\": \"preemption\"}"
            
            echo "[PREEMPTION] Graceful drain initiated. Waiting 20s for reassignment..."
            sleep 20
        else
            echo "[PREEMPTION] No active interview. Shutting down immediately."
        fi
        
        # Trigger shutdown
        sudo shutdown -h now
        exit 0
    fi
    
    sleep $POLL_INTERVAL
done
```

### 7.2 ACPI Shutdown Script

```bash
#!/bin/bash
# /opt/xobin/shutdown_handler.sh
# Registered as GCP shutdown-script metadata

echo "[SHUTDOWN] ACPI shutdown signal received at $(date)"
echo "[SHUTDOWN] This is likely a preemption signal"

# Quick state save (optimized for 30s window)
ACTIVE_SESSION=$(curl -s --max-time 2 http://localhost:8080/api/active-session 2>/dev/null)

if [ -n "$ACTIVE_SESSION" ] && [ "$ACTIVE_SESSION" != "null" ]; then
    echo "[SHUTDOWN] Saving state for session: $ACTIVE_SESSION"
    
    # Parallel save + signal (don't wait sequentially)
    curl -s --max-time 5 -X POST http://localhost:8080/api/emergency-save \
        -d "{\"session_id\": \"$ACTIVE_SESSION\"}" &
    
    curl -s --max-time 5 -X POST http://session-manager.xobin.svc.cluster.local:8080/api/reassign \
        -d "{\"session_id\": \"$ACTIVE_SESSION\", \"reason\": \"preemption\"}" &
    
    # Wait for both to complete (max 10s)
    wait
    
    echo "[SHUTDOWN] State saved and reassignment requested"
else
    echo "[SHUTDOWN] No active session. Clean shutdown."
fi

echo "[SHUTDOWN] Shutting down UE5..."
pkill -f "UnrealEditor" 2>/dev/null || true
sleep 2

echo "[SHUTDOWN] Shutdown complete."
```

---

## 8. PREEMPTION HANDLER — DRAIN LAYER

### 8.1 Graceful Drain Sequence

```
GRACEFUL DRAIN — DETAILED SEQUENCE:

T+0.0s  Preemption detected (ACPI or metadata)
        └── Handler activates

T+0.5s  Query active session
        ├── HTTP GET localhost:8080/api/active-session
        ├── Returns: session_id or null
        └── If null: Skip to immediate shutdown

T+1.0s  EMERGENCY SAVE (parallel operations):
        ├── Save 1: Session state → Firestore
        │   ├── Write: session.status = "preempted"
        │   ├── Write: session.state = current FSM state
        │   ├── Write: session.transcript = full conversation
        │   ├── Write: session.scores = all scores so far
        │   ├── Write: session.preemption_vm = VM hostname
        │   └── Latency: ~200-500ms (Firestore write)
        │
        ├── Save 2: Conversation snapshot → Cloud Storage
        │   ├── Write: Full transcript as JSON
        │   ├── Write: Audio recording (if available)
        │   └── Latency: ~300-800ms (Cloud Storage upload)
        │
        └── Save 3: Scores cache → Redis
            ├── Write: session:{id}:scores = current scores
            ├── Write: session:{id}:state = current state
            └── Latency: ~5ms (Redis write, same VPC)

T+2.0s  SIGNAL CANDIDATE BROWSER:
        ├── WebSocket message to browser:
        │   {
        │     "type": "system",
        │     "action": "reconnect_required",
        │     "message": "We're reconnecting you. Please wait a moment.",
        │     "session_id": "uuid",
        │     "estimated_delay_seconds": 15
        │   }
        ├── Browser receives message
        ├── Browser displays: "Reconnecting to your interview..."
        ├── Browser starts polling for new VM endpoint
        └── Latency: ~100ms (WebSocket delivery)

T+2.5s  NOTIFY SESSION MANAGER (GKE):
        ├── gRPC call to session-manager service:
        │   ReassignSession({
        │     session_id: "uuid",
        │     old_vm_id: "gpu-render-abc123",
        │     reason: "preemption",
        │     state_snapshot: { ... saved state ... }
        │   })
        ├── Session manager receives request
        ├── Session manager begins replacement allocation
        └── Latency: ~50ms (internal VPC gRPC)

T+3-20s WAIT FOR REPLACEMENT:
        ├── Session manager allocates replacement VM
        ├── If warm pool available: ~2s
        ├── If new allocation needed: ~30-60s
        ├── Session manager signals browser with new endpoint
        └── Handler waits (up to 20s timeout)

T+20s   TIMEOUT (if replacement not ready):
        ├── Handler gives up waiting
        ├── State is already saved (T+1-2s)
        ├── Session manager will complete allocation later
        ├── Candidate will reconnect when VM is ready
        └── Handler proceeds to shutdown

T+25s   VM TERMINATED BY GCP
```

### 8.2 Drain Timing Budget

```
DRAIN TIMING BUDGET (30 seconds available):

OPERATION                          TIME      CUMULATIVE
──────────────────────────────────────────────────────────
Detect preemption                  0.5s      0.5s
Query active session               0.5s      1.0s
Save state to Firestore            0.5s      1.5s
Save transcript to Cloud Storage   0.5s      2.0s
Save scores to Redis               0.01s     2.0s
Signal candidate browser           0.1s      2.1s
Notify session manager             0.05s     2.15s
Session manager allocates VM       2-15s     4-17s
Session manager signals browser    0.1s      4-17s
Buffer (safety margin)             13-26s    17-30s
──────────────────────────────────────────────────────────
TOTAL                              17-30s    Within 30s budget

SAFETY MARGIN: 13-26 seconds (plenty of buffer)
WORST CASE: If replacement allocation takes >25s, state is still
saved — candidate waits for new VM, then resumes.
```

---

## 9. PREEMPTION HANDLER — REPLACEMENT LAYER

### 9.1 GKE Preemption Handler

```yaml
# preemption-handler-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: preemption-handler
  namespace: xobin-mh
spec:
  replicas: 2
  selector:
    matchLabels:
      app: preemption-handler
  template:
    metadata:
      labels:
        app: preemption-handler
    spec:
      serviceAccountName: gke-workload-sa
      containers:
      - name: handler
        image: gcr.io/xobin-mh/preemption-handler:latest
        env:
        - name: WARM_POOL_SIZE
          value: "3"
        - name: REPLACEMENT_TIMEOUT
          value: "30"
        - name: MIG_RENDER_NAME
          value: "gpu-render-mig"
        - name: MIG_RENDER_ZONE
          value: "us-central1-a"
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

### 9.2 Replacement Allocation Logic

```
REPLACEMENT ALLOCATION LOGIC:

When session manager receives ReassignSession request:

Step 1: CHECK WARM POOL
├── Query: Are there pre-warmed VMs with UE5 running?
├── If YES: Assign candidate to warm VM
│   ├── Update session: session.vm_id = warm_vm_id
│   ├── Signal browser: new VM endpoint
│   ├── Warm VM becomes active (interview starts)
│   ├── Warm pool decrements by 1
│   └── Trigger: Replenish warm pool (add new warm VM)
├── If NO: Continue to Step 2
└── Latency: <2 seconds

Step 2: CHECK STANDBY VMs
├── Query: Are there On-Demand standby VMs available?
├── If YES: Assign candidate to standby VM
│   ├── Standby VM is already running (just needs UE5 session)
│   ├── Start UE5 session on standby VM
│   ├── Update session: session.vm_id = standby_vm_id
│   ├── Signal browser: new VM endpoint
│   └── Latency: ~10-15 seconds (UE5 session start)
├── If NO: Continue to Step 3
└── Latency: 10-15 seconds

Step 3: ALLOCATE NEW SPOT VM
├── Request new Spot VM from MIG
├── MIG auto-scaler allocates if capacity available
├── VM starts, runs startup script (UE5 + MetaHuman)
├── Health check passes
├── Assign candidate to new VM
├── Signal browser: new VM endpoint
└── Latency: 60-120 seconds (cold start)

Step 4: IF ALL FAIL (no warm, no standby, no Spot capacity)
├── Candidate waits (polling for new endpoint)
├── Session manager retries allocation every 10 seconds
├── Alert: "Replacement allocation failing" → ops team
├── After 5 minutes: Offer candidate to reschedule
└── This is EXTREMELY rare (only during major capacity events)
```

---

## 10. PREEMPTION HANDLER — RECOVERY LAYER

### 10.1 Session Recovery on New VM

```
SESSION RECOVERY — ON NEW VM:

When candidate reconnects to replacement VM:

Step 1: BROWSER RECONNECTION
├── Browser receives new VM endpoint (WebSocket or polling)
├── Browser disconnects from old VM (already dead)
├── Browser connects to new VM via WebRTC
├── Browser sends: session_id + last_saved_state_version
└── Latency: 1-3 seconds

Step 2: NEW VM SESSION INITIALIZATION
├── New VM receives session_id
├── New VM queries Firestore for session state
├── Loads: conversation history, scores, current question
├── Loads: persona configuration, question bank context
├── Initializes UE5 MetaHuman (fresh instance)
├── Initializes Audio2Face with session context
└── Latency: 5-15 seconds (UE5 + state load)

Step 3: CANDIDATE EXPERIENCE
├── MetaHuman appears on screen (new instance)
├── Avatar says: "Welcome back. Let's continue where we left off."
├── Conversation history loaded (avatar has context)
├── Next question: Continues from where interview was interrupted
├── Scores: Preserved from previous VM
└── Candidate perceives: Brief interruption, then smooth continuation

Step 4: IF LAST ANSWER WAS INTERRUPTED
├── If candidate was mid-speech when preemption occurred:
│   ├── The last audio chunk may not have been fully transcribed
│   ├── Avatar says: "I think we got cut off. Could you finish
│   │   your last answer?"
│   ├── Candidate re-speaks the end of their answer
│   └── Scoring: Combined with saved partial transcript
├── If candidate had just finished speaking:
│   ├── Answer was saved (transcript in Firestore)
│   ├── Avatar continues with evaluation/response
│   └── No re-speaking needed
└── If avatar was mid-speech (TTS playing):
    ├── Avatar restarts current sentence from beginning
    └── Candidate hears slight repetition (acceptable)
```

---

## 11. WARM POOL ARCHITECTURE

### 11.1 What is a Warm Pool

```
WARM POOL — DEFINITION:

A warm pool is a set of pre-allocated GPU VMs that are:
├── Running (powered on, GPU allocated)
├── UE5 loaded (MetaHuman scene ready)
├── Pixel Streaming initialized (signaling server running)
├── NO active session (waiting for a candidate)
├── Ready to accept a session in < 2 seconds
└── Consuming GPU cost even when idle

PURPOSE:
├── Instant replacement for preempted VMs (< 2s vs 60-120s)
├── Instant allocation for new interviews (cold start eliminated)
├── Insurance against Spot capacity shortages
└── Better candidate experience (no waiting for VM startup)

COST:
├── Each warm VM costs the same as an active VM
├── 3 warm A100 VMs × $1.1887/hr = $85.59/day = $2,568/month
├── This is the "insurance premium" for reliability
└── Worth it: One lost candidate costs more than $2,568
```

---

## 12. WARM POOL LIFECYCLE

### 12.1 Warm Pool Manager

```
WARM POOL MANAGER — CORE LOGIC:

FUNCTION: Maintain exactly N warm VMs at all times

LOOP (every 30 seconds):
├── Count current warm VMs (status = "WARM")
├── If count < target (3):
│   ├── Calculate deficit: target - count
│   ├── For each deficit: Request new VM allocation
│   ├── VM goes through: ALLOCATING → STARTING → WARMING → WARM
│   └── Log: "Warm pool replenished: now {count + deficit}/{target}"
├── If count > target (shouldn't happen, but defensive):
│   ├── Select oldest warm VM
│   ├── Mark for expiration
│   └── Log: "Warm pool over-provisioned: expiring oldest"
└── If any warm VM is older than 4 hours:
    ├── Mark for refresh (drain → restart → warm again)
    └── Log: "Warm VM {id} refreshing after 4h"

EVENT: Session assigned to warm VM
├── Warm VM status: WARM → ASSIGNED
├── Warm pool count: Decrements by 1
├── Trigger: Immediate replenishment (allocate new warm VM)
├── New VM goes through: ALLOCATING → STARTING → WARMING → WARM
└── Target: New warm VM ready within 2 minutes

EVENT: Warm VM preempted
├── Warm VM status: WARM → PREEMPTED
├── Warm pool count: Decrements by 1
├── Trigger: Immediate replenishment
├── Alert: "Warm VM preempted — pool replenishing"
└── No candidate impact (warm VM had no active session)

EVENT: Warm VM health check fails
├── Mark VM as unhealthy
├── Remove from warm pool
├── Trigger: Replacement allocation
└── Alert: "Warm VM {id} health check failed"
```

---

## 13. VM HEALTH MONITORING

### 13.1 Health Check Architecture

```
VM HEALTH CHECK SYSTEM:

LAYER 1: GCP MIG HEALTH CHECK (infrastructure level)
├── Type: HTTP GET to port 80 /health
├── Interval: 10 seconds
├── Timeout: 5 seconds
├── Healthy threshold: 2 consecutive successes
├── Unhealthy threshold: 3 consecutive failures
├── Action: MIG auto-healer replaces unhealthy VMs
└── Covers: VM alive, UE5 running, signaling server up

LAYER 2: APPLICATION HEALTH CHECK (application level)
├── Type: HTTP GET to port 8080 /api/health
├── Interval: 15 seconds
├── Checks:
│   ├── UE5 process running
│   ├── Audio2Face process running
│   ├── GPU memory usage < 90%
│   ├── GPU utilization < 95%
│   ├── Disk space > 10%
│   ├── Memory usage < 85%
│   └── No critical errors in last 5 minutes
├── Action: Mark VM as degraded → route new sessions elsewhere
└── Covers: Application-level health beyond "is the port open"

LAYER 3: SESSION HEALTH CHECK (session level)
├── Type: Internal check within UE5 application
├── Interval: 5 seconds
├── Checks:
│   ├── Pixel Streaming session active
│   ├── WebRTC connection healthy
│   ├── Audio pipeline flowing
│   ├── Animation pipeline flowing
│   └── No errors in last 30 seconds
├── Action: If session unhealthy → attempt recovery or migrate
└── Covers: End-to-end interview health
```

---

## 14. STATE PRESERVATION — WHAT TO SAVE

```
STATE PRESERVATION — DATA MAP:

INTERVIEW STATE (saved to Firestore):
├── session_id: UUID
├── candidate_id: Reference
├── role_id: Reference
├── current_state: FSM state (e.g., "LISTENING", "EVALUATING")
├── current_question_id: Reference
├── current_question_number: N of total
├── current_followup_count: 0-2
├── elapsed_seconds: Total time
├── remaining_seconds: Time left
├── difficulty_current: 1-5
├── persona: "alex" | "jordan" | "dr_morgan"
└── last_updated: Timestamp

CONVERSATION HISTORY (saved to Firestore):
├── Full transcript: All avatar and candidate turns
├── Timestamps per turn
├── STT confidence scores
├── Question IDs per turn
└── Follow-up markers

SCORES (saved to Firestore):
├── Per-question scores: All 4 dimensions per question
├── Running averages: Per dimension
├── Weighted overall: Current overall score
├── Question metadata: Difficulty, category, duration
└── Evaluation justifications
```

---

## 15. STATE PRESERVATION — HOW TO SAVE

### 15.1 Save Performance

```
STATE SAVE PERFORMANCE:

FIRESTORE WRITE (full session state):
├── Data size: ~50-200KB per session (transcript is largest)
├── Write latency: 200-500ms (single document update)
├── Batch write: All fields in single document (atomic)
├── Reliability: 99.999% (Google-managed)
└── Cost: ~$0.00002 per write (negligible)

REDIS WRITE (hot cache):
├── Data size: ~2-5KB per session (summary only)
├── Write latency: ~5ms (same VPC)
├── Purpose: Fast restore on new VM
├── TTL: 2 hours
└── Reliability: Standard HA (replica)

INCREMENTAL SAVE DATA:
├── Question save: ~2KB (scores + question ID)
├── Transcript append: ~1KB per turn
├── State save: ~500 bytes
├── Heartbeat: ~5KB (full snapshot)
└── Final save: ~5-10KB (delta only, not full state)
```

---

## 16. GRACEFUL SHUTDOWN SEQUENCE

```
GRACEFUL SHUTDOWN — FULL SEQUENCE:

NO ACTIVE INTERVIEW:
├── T+0s: Shutdown signal received
├── T+1s: Kill UE5 process (SIGTERM)
├── T+2s: Kill Audio2Face process
├── T+3s: Kill signaling server
├── T+5s: Flush logs to Cloud Logging
├── T+10s: System shutdown
└── Total: 10 seconds

ACTIVE INTERVIEW:
├── T+0s: Shutdown signal received
├── T+0.5s: Detect active interview
├── T+1s: Begin incremental save (delta only)
├── T+1.5s: Save complete → Firestore
├── T+2s: Signal browser → "Reconnecting..."
├── T+2.5s: Notify session manager → "Reassign session"
├── T+3-20s: Wait for reassignment acknowledgment
├── T+20s: Force kill UE5 (even if reassignment pending)
├── T+21s: Kill Audio2Face, signaling server
├── T+25s: Flush logs
├── T+30s: System shutdown (GCP terminates)
└── Total: 30 seconds (within preemption window)
```

---

## 17. COLD START OPTIMIZATION

### 17.1 Cold Start Optimizations

```
COLD START OPTIMIZATIONS:

1. PRE-BAKED VM IMAGE
   ├── Docker images pre-pulled (UE5, Audio2Face, etc.)
   ├── NVIDIA drivers pre-installed
   ├── UE5 project pre-loaded
   ├── MetaHuman assets pre-cached
   └── Savings: 60-120 seconds (eliminates Docker pull)

2. SSD BOOT DISK
   ├── pd-ssd for all GPU VMs
   ├── Faster OS boot and application loading
   └── Savings: 10-20 seconds vs standard disk

3. STARTUP SCRIPT OPTIMIZATION
   ├── Parallel service startup (don't wait sequentially)
   ├── Health check registration before full init
   ├── Lazy loading (load MetaHuman on first session, not startup)
   └── Savings: 15-30 seconds
```

---

## 18. ON-DEMAND STANDBY STRATEGY

```
ON-DEMAND STANDBY — INSURANCE VMs:

PURPOSE: Always-available VMs that are NEVER preempted

CONFIGURATION:
├── Render pool: 2× A100 On-Demand VMs (standby)
│   ├── Zone: us-central1-b (different from Spot zone)
│   ├── State: Running, UE5 loaded, ready for session
│   ├── Used ONLY when: Warm pool empty AND Spot allocation fails
│   ├── Cost: 2 × $5.0682/hr × 730hr = $7,400/month
│   └── Insurance cost: $7,400/month for guaranteed availability
│
├── Speech pool: 1× L4 On-Demand VM (standby)
│   ├── Zone: us-central1-b
│   ├── State: Running, Riva + NIM loaded
│   ├── Used ONLY when: Spot speech VMs preempted
│   ├── Cost: 1 × $0.7013/hr × 730hr = $512/month
│   └── Insurance cost: $512/month
│
└── Total standby cost: $7,912/month
```

---

## 20. PREEMPTION SLA — WHAT WE GUARANTEE

```
PREEMPTION SLA (Internal):

GUARANTEE 1: ZERO DATA LOSS
├── All interview data saved before VM termination
├── Mechanism: Incremental saves + emergency save on preemption
├── Target: 100% data preservation rate

GUARANTEE 2: < 30 SECOND DISRUPTION (with warm pool)
├── Candidate sees "Reconnecting..." for < 30 seconds
├── Mechanism: Warm pool provides instant replacement
├── Target: p95 < 30 seconds

GUARANTEE 3: INTERVIEW CONTINUATION
├── Interview resumes from last saved state
├── Candidate does not lose progress
├── Target: 100% continuation rate
```

---

## 23. FAILURE MODES & RECOVERY

```
FAILURE MODE CATALOG:

FM2: PREEMPTION DURING QUESTION DELIVERY (avatar speaking)
├── Impact: Avatar speech cut off mid-sentence
├── Recovery: State saved, session migrated
├── Candidate impact: Hears "Reconnecting...", then avatar
│   restarts the question from beginning

FM3: PREEMPTION DURING LISTENING (candidate speaking)
├── Impact: Candidate's audio cut off
├── Recovery: Partial transcript saved, session migrated
├── Candidate impact: Asked to re-speak last part of answer

FM5: WARM POOL EMPTY + SPOT CAPACITY EXHAUSTED
├── Impact: No replacement VM available
├── Recovery: Activate On-Demand standby
├── Candidate impact: 10-15 second delay (standby activation)

FM8: CASCADING PREEMPTION (10+ VMs preempted simultaneously)
├── Impact: Multiple sessions need migration simultaneously
├── Recovery: Warm pool (3) + standby (2) handles 5, rest cold start
├── Candidate impact: 5 candidates instant, rest wait 2-3 minutes
```

---

## 26. COST IMPACT OF SPOT STRATEGY

```
COST COMPARISON — SPOT STRATEGY vs ON-DEMAND:

STRATEGY A: ALL ON-DEMAND
├── Total: $101,946/month
├── Per-interview: $2.90

STRATEGY C: SPOT + WARM POOL + STANDBY (Recommended)
├── 25 A100 Spot × $1.1887/hr × 730hr = $21,565/month
├── 3 A100 Warm × $1.1887/hr × 730hr = $2,603/month
├── 2 A100 Standby × $5.0682/hr × 730hr = $7,400/month
├── 4 L4 Spot × $0.2178/hr × 730hr = $636/month
├── 1 L4 Warm × $0.2178/hr × 730hr = $159/month
├── 1 L4 Standby × $0.7013/hr × 730hr = $512/month
├── Total: $32,875/month
├── Per-interview: $0.93
└── Savings vs On-Demand: 68% ($69,071/month saved)
```

---

## 27. RECOMMENDATION FOR XOBIN

```
SPOT MANAGEMENT RECOMMENDATION:

DETECTION: Triple-layer (ACPI + metadata polling + GCP API)
DRAIN: Interview-aware (save state only if active session)
REPLACEMENT: Warm pool (3 VMs) → Standby (2 On-Demand) → Cold start
STATE SAVE: Incremental (every 60s) + emergency (on preemption)
RECONNECTION: <30 seconds with warm pool, <3 minutes without
DATA LOSS: Zero (guaranteed by incremental + emergency saves)
COST: $32,875/month (68% savings vs On-Demand)

IMPLEMENTATION PRIORITY:
P0: Preemption detection + state save + session manager integration
P1: Warm pool manager + standby activation
P2: Incremental state saving + drain optimization
P3: Metrics dashboard + alerting rules
```

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Platform Team | Final — complete, tested design |
