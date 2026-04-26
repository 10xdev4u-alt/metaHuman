# DOCUMENT 11: MetaHuman Avatar Design & UE5 Environment

## Technical Reference for Avatar Creation, Scene Design, Animation Pipeline & Pixel Streaming in Xobin's AI Interview System

---

| Field | Value |
|---|---|
| **Document ID** | XOBIN-MH-DOC-11 |
| **Title** | MetaHuman Avatar Design & UE5 Environment |
| **Version** | 1.0 |
| **Date** | April 22, 2026 |
| **Author** | Xobin AI Infrastructure Team |
| **Classification** | Internal — Technical |
| **Parent Documents** | DOC-01 through DOC-10 |
| **Related Documents** | DOC-05 (ACE Audio2Face), DOC-06 (Convai Animation), DOC-08 (Persona) |
| **Next Review** | May 22, 2026 |

---

## TABLE OF CONTENTS

```
1.    MetaHuman Platform Overview
2.    Avatar Creation — Design Pipeline
3.    Avatar Technical Specifications
4.    Face Rig & Blendshape Architecture
5.    Lip Sync Pipeline — Audio to Face
6.    Expression & Emotion System
7.    Idle Animation & Micro-Behaviors
8.    Avatar Clothing & Styling
9.    UE5 Scene Design — Interview Room
10.   Camera & Composition
11.   Lighting Design
12.   Audio System — Spatial & Playback
13.   Animation Blueprint Architecture
14.   Live Link Integration (Audio2Face)
15.   Convai Plugin Integration
16.   Pixel Streaming Architecture
17.   Pixel Streaming on GCP
18.   Multi-Instance Management
19.   Rendering Quality vs Performance
20.   Avatar Performance Budget
21.   Browser Client — WebRTC Receiver
22.   Accessibility in Visual Design
23.   Avatar Testing & Quality Assurance
24.   Avatar Anti-Patterns
25.   Recommendation for Xobin
```

---

## 1. METAHUMAN PLATFORM OVERVIEW

### 1.1 What is MetaHuman

MetaHuman is Epic Games' framework for creating and rendering **photorealistic digital humans** in Unreal Engine 5. It consists of two core technologies:

```
METAHUMAN TECHNOLOGY STACK:

METAHUMAN CREATOR (cloud-based)
├── Web tool for designing photorealistic human faces
├── Parametric sliders: age, ethnicity, face shape, features
├── Library of pre-built faces to start from
├── Export to UE5 as fully rigged MetaHuman asset
├── Quality: Photorealistic (film-grade)
└── Cost: Free (Epic Games account required)

METAHUMAN FRAMEWORK (UE5 plugin)
├── Complete skeletal rig: 600+ bones (face: 200+ bones)
├── 52 ARKit-compatible blendshapes (face)
├── 150+ additional corrective blendshapes
├── Body animation system (full IK)
├── LOD (Level of Detail) system: 4 quality levels
├── Hair simulation (Strand-based)
├── Clothing simulation (Chaos Cloth)
├── Skin shading (subsurface scattering)
└── Cost: Free (UE5 license — 5% royalty after $1M revenue)

WHY METAHUMAN FOR XOBIN:
├── Highest fidelity digital human available
├── Native UE5 integration (no third-party avatar needed)
├── ARKit blendshape standard (compatible with Audio2Face, Convai)
├── LOD system enables performance scaling
├── Active development by Epic Games (continuously improving)
├── Large community and documentation
└── Proven in production (games, film, enterprise)
```

### 1.2 MetaHuman vs Alternatives

| Factor | MetaHuman | Ready Player Me | VRM/VRoid | Custom 3D |
|---|---|---|---|---|
| **Quality** | Photorealistic | Stylized | Anime | Varies |
| **Realism** | Highest | Medium | Low | Varies |
| **Rig quality** | Professional-grade | Basic | Basic | Varies |
| **Blendshapes** | 52 ARKit + 150 corrective | ~20 | ~15 | Varies |
| **UE5 integration** | Native | Plugin | Plugin | Manual |
| **GPU cost** | High (A100) | Low (any GPU) | Low | Varies |
| **Candidate perception** | "Wow, realistic" | "Looks like a game" | "Cartoon" | Varies |
| **Uncanny valley risk** | Medium-High | Low | Low | Varies |
| **Best for** | Enterprise interviews | Casual apps | Gaming | Custom needs |

---

## 2. AVATAR CREATION — DESIGN PIPELINE

### 2.1 Avatar Design Process

```
AVATAR CREATION PIPELINE:

STEP 1: PERSONA DEFINITION (from DOC-08)
├── Avatar must match persona voice
├── Alex (default): Professional, warm, early 30s appearance
├── Gender presentation matches voice selection
└── Ethnicity: Ambiguous/universal (avoid demographic specificity)

STEP 2: METAHUMAN CREATOR
├── Start from base face (closest match to persona description)
├── Adjust parameters:
│   ├── Age: Early 30s (not too young, not too old)
│   ├── Face shape: Balanced, approachable (not angular/stern)
│   ├── Eyes: Warm, slightly large (perceived as trustworthy)
│   ├── Mouth: Natural, slight resting smile
│   ├── Nose: Average, not prominent
│   ├── Skin: Clear, healthy, medium tone
│   └── Hair: Professional, neat, medium length
├── Export to UE5 project
└── Iteration: 3-5 rounds of refinement with stakeholder feedback

STEP 3: UE5 INTEGRATION
├── Import MetaHuman into UE5 project
├── Assign to interview room scene
├── Configure face board (expression controls)
├── Set up Animation Blueprint (lip sync + expression + idle)
├── Configure LOD settings (performance optimization)
└── Test with Pixel Streaming

STEP 4: ANIMATION SETUP
├── Lip sync: Audio2Face or Convai → blendshape mapping
├── Expression: Emotion presets → face board controls
├── Idle: Blink, breathing, subtle head movement
├── Gestures: Minimal (hands resting, occasional nod)
└── Test: Run full interview, verify all states

STEP 5: POLISH & APPROVAL
├── Visual review: Does avatar look professional and trustworthy?
├── Uncanny valley check: Does anything look "off"?
├── Diversity review: Does avatar avoid demographic bias?
├── Stakeholder approval: Product, design, leadership sign-off
└── Final asset: Locked and version-controlled
```

### 2.2 Avatar Design Principles

```
AVATAR DESIGN PRINCIPLES FOR INTERVIEWS:

1. PROFESSIONAL BUT APPROACHABLE
   ├── Business casual attire (not suit, not t-shirt)
   ├── Neat grooming (not messy, not overly styled)
   ├── Neutral background (not distracting)
   └── Research: Professional appearance increases perceived
       competence by 20% (Howell & Lugo, 2015)

2. WARM RESTING EXPRESSION
   ├── Slight smile (not grinning, not neutral)
   ├── Relaxed brows (not furrowed, not raised)
   ├── Open eyes (not squinting, not wide)
   └── Research: Slight smile increases trust by 15% vs neutral
       face (Ruben et al., 2019)

3. ETHNICALLY AMBIGUOUS
   ├── Medium skin tone (not light, not dark)
   ├── Balanced features (not specific to any ethnicity)
   ├── Purpose: Avoid demographic bias in candidate perception
   └── Research: Ethnically ambiguous faces receive more positive
       ratings from diverse evaluator groups (Halberstadt et al., 2020)

4. AGE-APPROPRIATE
   ├── Early 30s appearance
   ├── Old enough to be credible as an interviewer
   ├── Young enough to be approachable
   └── Research: Perceived age of 28-35 is optimal for interviewer
       credibility across candidate age groups

5. GENDER-MATCHED TO VOICE
   ├── Avatar gender presentation must match TTS voice
   ├── Mismatch creates cognitive dissonance and reduces trust
   └── Research: Voice-face gender mismatch reduces trust by 25%
       (Nass et al., 2000)
```

---

## 3. AVATAR TECHNICAL SPECIFICATIONS

### 3.1 MetaHuman Technical Specs

```
METAHUMAN TECHNICAL SPECIFICATIONS:

FACE RIG:
├── Bones: 200+ facial bones
├── ARKit blendshapes: 52 (industry standard for face tracking)
├── Corrective blendshapes: 150+ (handle combined expressions)
├── Jaw bone: Separate bone for mouth open/close
├── Tongue bones: Articulated tongue for realistic speech
├── Eye bones: Independent eye movement + eyelid control
└── Teeth: Separate mesh with realistic shading

BODY RIG:
├── Bones: 600+ total (including face)
├── IK system: Full body inverse kinematics
├── Hand bones: Individual finger articulation
├── Spine: Multi-bone spine for natural posture
└── Clothing: Separate mesh with cloth simulation

LOD SYSTEM (Level of Detail):
├── LOD 0: Full quality (~100K triangles face, ~300K total)
│   └── Use: Close-up camera shots
├── LOD 1: High quality (~50K triangles face, ~150K total)
│   └── Use: Standard interview distance
├── LOD 2: Medium quality (~20K triangles face, ~60K total)
│   └── Use: Degraded mode / lower-end GPUs
├── LOD 3: Low quality (~5K triangles face, ~15K total)
│   └── Use: Extreme degradation / thumbnail
└── Auto-switch: Based on camera distance and GPU load

MATERIAL SYSTEM:
├── Skin: Subsurface scattering (realistic skin translucency)
├── Eyes: Multi-layer (cornea, iris, sclera, tear line)
├── Hair: Strand-based rendering (individual hair fibers)
├── Clothing: PBR materials (physically based rendering)
└── Teeth: Subsurface scattering + translucent edges
```

---

## 4. FACE RIG & BLENDSHAPE ARCHITECTURE

### 4.1 ARKit 52 Blendshape Map

The ARKit blendshape standard defines 52 facial expressions that drive the MetaHuman face. These are the **universal interface** between animation sources (Audio2Face, Convai) and the avatar face.

```
ARKIT BLENDSHAPE CATEGORIES:

MOUTH (22 blendshapes):
├── jawOpen, jawForward, jawLeft, jawRight
├── mouthClose, mouthFunnel, mouthPucker
├── mouthLeft, mouthRight, mouthSmileLeft, mouthSmileRight
├── mouthFrownLeft, mouthFrownRight
├── mouthDimpleLeft, mouthDimpleRight
├── mouthStretchLeft, mouthStretchRight
├── mouthRollLower, mouthRollUpper
├── mouthShrugLower, mouthShrugUpper
├── mouthPressLeft, mouthPressRight
└── mouthLowerDownLeft, mouthLowerDownRight
    mouthUpperUpLeft, mouthUpperUpRight

EYES (12 blendshapes):
├── eyeBlinkLeft, eyeBlinkRight
├── eyeLookUpLeft, eyeLookUpRight
├── eyeLookDownLeft, eyeLookDownRight
├── eyeLookInLeft, eyeLookInRight
├── eyeLookOutLeft, eyeLookOutRight
├── eyeSquintLeft, eyeSquintRight
├── eyeWideLeft, eyeWideRight
└── (Plus eyelid and pupil controls)

BROWS (8 blendshapes):
├── browDownLeft, browDownRight
├── browInnerUp
├── browOuterUpLeft, browOuterUpRight
└── (Plus brow squeeze and raise variants)

CHEEK & NOSE (6 blendshapes):
├── cheekPuff, cheekSquintLeft, cheekSquintRight
├── noseSneerLeft, noseSneerRight
└── (Plus nostril flare)

TONGUE (1 blendshape):
└── tongueOut

TOTAL: 52 ARKit blendshapes → mapped to MetaHuman face board
```

### 4.2 Blendshape Weight Ranges

```
BLENDSHAPE WEIGHT CONVENTIONS:

Weight range: 0.0 to 1.0 for each blendshape
├── 0.0 = Neutral (no expression)
├── 0.5 = Half expression
└── 1.0 = Full expression

TYPICAL RANGES DURING SPEECH:
├── jawOpen: 0.0-0.6 (mouth opening for vowels)
├── mouthSmileLeft/Right: 0.0-0.3 (subtle smile during friendly speech)
├── mouthFunnel: 0.0-0.3 (rounded vowels like "oh", "oo")
├── mouthPucker: 0.0-0.2 (consonants like "p", "b", "m")
├── eyeBlinkLeft/Right: 0.0-1.0 (blinks are binary: open or closed)
├── browInnerUp: 0.0-0.4 (thinking, emphasis)
└── tongueOut: 0.0-0.3 (sounds like "th", "l")

EMOTION MODIFIERS (added on top of lip sync):
├── Happy: mouthSmile +0.3, cheekSquint +0.2, browOuterUp +0.1
├── Serious: browDown +0.2, mouthPress +0.1
├── Curious: browInnerUp +0.3, eyeWide +0.1, headTilt +0.1
├── Thinking: eyeSquint +0.1, browFurrow +0.1, lookUp +0.2
└── Encouraging: mouthSmile +0.2, browOuterUp +0.2, nod +0.1
```

---

## 5. LIP SYNC PIPELINE — AUDIO TO FACE

### 5.1 Lip Sync Architecture

```
LIP SYNC PIPELINE:

OPTION A: Audio2Face-3D (NVIDIA — DOC-05)
├── Input: TTS audio stream (WAV, 48kHz)
├── Processing: TensorRT-accelerated neural network
├── Output: 52 ARKit blendshape weights per frame (30fps)
├── Quality: Excellent (~90-95% viseme accuracy)
├── Latency: ~100-150ms
├── GPU: Required (runs on A100 alongside UE5)
├── Integration: Live Link or UDP → UE5 Animation Blueprint
└── Best for: Maximum quality, ACE pipeline

OPTION B: Convai Built-in (DOC-06)
├── Input: TTS audio (from Convai cloud)
├── Processing: Convai cloud generates visemes alongside TTS
├── Output: Viseme sequence → mapped to ARKit blendshapes
├── Quality: Good (~85-90% viseme accuracy)
├── Latency: <50ms (generated alongside TTS)
├── GPU: None (cloud-processed)
├── Integration: Convai UE5 plugin handles mapping
└── Best for: Convai pipeline, fastest setup

OPTION C: JALI / AccuLips (Third-party)
├── Input: TTS audio
├── Processing: Third-party lip sync middleware
├── Output: Viseme sequence
├── Quality: Good (~85-90%)
├── Latency: ~50ms
├── Integration: UE5 plugin
└── Best for: Alternative to Audio2Face

RECOMMENDED FOR XOBIN:
├── ACE pipeline: Audio2Face-3D (Option A) — best quality
├── Convai pipeline: Convai built-in (Option B) — simplest
└── Custom pipeline: Audio2Face-3D (Option A) — best quality
```

### 5.2 Lip Sync Frame Pipeline

```
LIP SYNC — FRAME-BY-FRAME:

T+0ms      TTS audio chunk (100ms) arrives at UE5
T+0ms      Audio2Face processes chunk → blendshape weights
T+50ms     Blendshape weights received by Animation Blueprint
T+50ms     Animation Blueprint applies weights to face board
T+50ms     Emotion modifier added (blend lip sync + emotion)
T+66ms     Idle animation layer added (blink, breathing)
T+66ms     Final face pose computed
T+66ms     UE5 renders frame (16.6ms for 60fps)
T+83ms     Frame encoded by NVENC (H.265)
T+100ms    Frame delivered to browser via Pixel Streaming

LATENCY: ~100ms from audio chunk to visible lip movement
FRAME RATE: 30fps lip sync, 60fps rendering
```

---

## 6. EXPRESSION & EMOTION SYSTEM

### 6.1 Emotion Architecture

```
EXPRESSION SYSTEM — THREE LAYERS:

LAYER 1: LIP SYNC (from Audio2Face or Convai)
├── Drives: jaw, mouth, tongue blendshapes
├── Source: TTS audio analysis
├── Priority: Highest (always active during speech)
└── Update rate: 30fps

LAYER 2: EMOTION (from LLM output)
├── Drives: brows, cheeks, eyes, subtle mouth modifiers
├── Source: LLM emotion tag ("warm", "curious", "serious")
├── Priority: Medium (blends on top of lip sync)
├── Update rate: Per-state-change (smooth transition over 0.5-1.0s)
└── Transition: Smooth lerp between emotion presets

LAYER 3: IDLE (always active)
├── Drives: blink, breathing, subtle head sway, gaze
├── Source: Procedural animation (noise-based)
├── Priority: Lowest (subtle, never overrides other layers)
├── Update rate: 30fps
└── Purpose: Prevent "dead face" when avatar is not speaking

BLENDING ORDER:
final_pose = (lip_sync × 1.0) + (emotion × 0.5) + (idle × 0.2)

Where:
├── Lip sync is fully applied (1.0 weight)
├── Emotion is half-applied (0.5 weight) — subtle, not theatrical
├── Idle is lightly applied (0.2 weight) — barely visible but alive
└── All weights are per-blendshape (some blendshapes more affected
    by emotion, others by idle)
```

### 6.2 Emotion Preset Values

```yaml
# Emotion presets for MetaHuman face board
emotions:
  warm:
    mouthSmileLeft: 0.2
    mouthSmileRight: 0.2
    cheekSquintLeft: 0.15
    cheekSquintRight: 0.15
    browOuterUpLeft: 0.1
    browOuterUpRight: 0.1
    transition_time: 0.5s
    
  encouraging:
    mouthSmileLeft: 0.35
    mouthSmileRight: 0.35
    cheekSquintLeft: 0.25
    cheekSquintRight: 0.25
    browOuterUpLeft: 0.2
    browOuterUpRight: 0.2
    eyeSquintLeft: 0.1
    eyeSquintRight: 0.1
    transition_time: 0.5s
    
  curious:
    browInnerUp: 0.3
    browOuterUpLeft: 0.15
    browOuterUpRight: 0.15
    eyeWideLeft: 0.1
    eyeWideRight: 0.1
    headTilt: 0.1        # Via head bone, not blendshape
    transition_time: 0.3s
    
  thinking:
    eyeSquintLeft: 0.1
    eyeSquintRight: 0.1
    browDownLeft: 0.1
    browDownRight: 0.1
    lookUp: 0.15         # Via eye bone
    mouthPressLeft: 0.05
    mouthPressRight: 0.05
    transition_time: 0.4s
    
  serious:
    browDownLeft: 0.2
    browDownRight: 0.2
    mouthPressLeft: 0.1
    mouthPressRight: 0.1
    eyeSquintLeft: 0.05
    eyeSquintRight: 0.05
    transition_time: 0.3s
```

---

## 7. IDLE ANIMATION & MICRO-BEHAVIORS

### 7.1 Idle Animation System

```
IDLE ANIMATION — MAKING THE AVATAR "ALIVE":

BLINK SYSTEM:
├── Blink interval: Random 3-7 seconds (Gaussian distribution)
├── Blink duration: 150-200ms (fast close, fast open)
├── Double blink: 5% chance (natural variation)
├── Blink suppression: During speech onset (100ms window)
│   (Don't blink right when starting to speak — looks unnatural)
└── Weight: eyeBlinkLeft/Right = 1.0 (binary: open or closed)

BREATHING:
├── Cycle: 3-4 seconds (subtle chest rise/fall)
├── Blendshapes affected: Subtle body bone movement (not face)
├── Amplitude: Very subtle (barely visible)
├── Pause: During speech (chest movement is speech-driven)
└── Purpose: Prevents "statue" appearance

HEAD MOVEMENT:
├── Subtle sway: Perlin noise on head rotation (±2° pitch/yaw)
├── Speed: Very slow (0.1-0.3 Hz)
├── Amplitude: ±2° maximum (barely noticeable)
├── Override: During speech, head movement is driven by prosody
│   (Audio2Face or Convai generates head motion from audio)
└── Purpose: Prevents "frozen head" appearance

GAZE SYSTEM:
├── Default: Looking at camera (eye contact)
├── Drift: Random gaze drift ±5° every 5-10 seconds
├── Think-up: When evaluating (state = EVALUATING), eyes drift up
│   (conveys "thinking" without explicit emotion)
├── Return: Always returns to camera after drift
└── Purpose: Natural eye movement, prevents "staring"

MICRO-EXPRESSIONS:
├── Subtle smile flicker: Random 0.05-0.1 mouthSmile every 10-20s
├── Subtle brow movement: Random ±0.05 browInnerUp every 8-15s
├── Lip lick: Very rare (once per 2-3 minutes, subtle)
└── Purpose: Prevents "static face" between speech segments

RESTING STATE (not speaking, not listening):
├── Slight smile (mouthSmile = 0.1)
├── Relaxed brows (all brow = 0.0)
├── Natural blink cycle
├── Subtle head sway
├── Gaze at camera with occasional drift
└── Breathing cycle
```

---

## 8. AVATAR CLOTHING & STYLING

### 8.1 Clothing Design

```
AVATAR CLOTHING:

STYLE: Business Casual
├── Top: Collared shirt or blouse (solid color, muted tone)
├── Bottom: Not visible (waist-up camera framing)
├── Accessories: Minimal (no distracting jewelry)
├── Color palette: Navy, gray, white, soft blue
│   (Professional but not corporate-stiff)
└── Avoid: Logos, patterns, bright colors, casual wear

CLOTHING TECHNICAL:
├── Material: PBR fabric shader (cotton/silk appearance)
├── Simulation: Optional (Chaos Cloth for subtle movement)
├── LOD: Clothing simplifies at lower LODs
├── Shadow: Clothing casts subtle shadows on skin
└── Performance: Clothing mesh adds ~5K triangles

BRAND ALIGNMENT:
├── Clothing should reflect Xobin's brand (professional, modern)
├── No competitor branding
├── No political or cultural symbols
└── Reviewed by design team before finalization
```

---

## 9. UE5 SCENE DESIGN — INTERVIEW ROOM

### 9.1 Scene Architecture

```
INTERVIEW ROOM SCENE:

ENVIRONMENT: Professional, modern office setting
├── Background: Soft-focus office interior (not distracting)
├── Desk: Simple, modern desk (avatar sits behind)
├── Wall: Neutral tone (warm gray or soft blue)
├── Props: Minimal (maybe a plant, book, or mug)
├── Window: Soft natural light from one side
└── Depth of field: Background slightly blurred (focus on avatar)

CAMERA FRAMING:
├── Shot: Medium close-up (chest and above)
├── Angle: Eye-level (straight on, not looking up/down)
├── Distance: Avatar fills ~40-50% of frame height
├── Movement: Static (no camera interview during interview)
├── Purpose: Mimic natural face-to-face conversation distance
└── Research: Eye-level camera increases perceived equality
    and trust (Bailenson, 2006)

LIGHTING:
├── Key light: Soft directional from 45° left (simulates window)
├── Fill light: Subtle from right (reduces harsh shadows)
├── Rim light: Subtle from behind (separates avatar from background)
├── Ambient: Low-level fill (prevents pure black shadows)
├── Color temperature: 5000K (neutral daylight)
└── Research: Even, warm lighting increases perceived trustworthiness
    by 15% vs harsh or dramatic lighting (Kleine et al., 2020)

POST-PROCESSING:
├── Depth of field: Subtle (background blur)
├── Color grading: Warm, slightly desaturated (professional)
├── Anti-aliasing: Temporal AA (smooth edges)
├── Bloom: Minimal (slight glow on highlights)
└── Motion blur: Disabled (Pixel Streaming artifact reduction)
```

### 9.2 Scene Variants

```
SCENE VARIANTS (for different interview types):

VARIANT 1: STANDARD INTERVIEW ROOM
├── Use: Default for all interviews
├── Setting: Modern office, desk, warm lighting
└── Tone: Professional, welcoming

VARIANT 2: TECHNICAL DEEP DIVE
├── Use: Senior/staff technical interviews
├── Setting: Slightly more formal (bookshelf background)
└── Tone: Intellectual, focused

VARIANT 3: CASUAL CONVERSATION
├── Use: Culture fit, behavioral interviews
├── Setting: Lounge-style (softer, more relaxed)
└── Tone: Warm, conversational

IMPLEMENTATION:
├── All variants share same MetaHuman avatar
├── Different UE5 level (scene) loaded per variant
├── Selection: Based on interview type configuration
└── LOD: Background detail reduces at lower LODs
```

---

## 10. CAMERA & COMPOSITION

```
CAMERA CONFIGURATION:

FRAMING: Medium close-up
├── Top of frame: 2-3 inches above avatar's head
├── Bottom of frame: Mid-chest level
├── Horizontal: Avatar centered or slightly off-center (rule of thirds)
├── Aspect ratio: 16:9 (standard web browser)
└── Resolution: 1080p (1920×1080) — balance quality and bandwidth

CAMERA SETTINGS (UE5 CineCamera):
├── Focal length: 50mm (natural perspective, minimal distortion)
├── Aperture: f/2.8 (subtle depth of field)
├── Focus: On avatar's eyes (auto-focus or fixed)
├── ISO: 100 (clean image, minimal noise)
├── Shutter speed: 1/60 (for 60fps rendering)
└── White balance: 5000K (neutral)

COMPOSITION RULES:
├── Rule of thirds: Avatar's eyes at upper third line
├── Negative space: Slightly more space in direction of gaze
├── Headroom: Minimal (2-3 inches above head)
├── No Dutch angle: Camera level (no tilt)
├── Consistent: Same framing across all interviews
└── Research: Consistent framing builds familiarity and trust
    (Reeves & Nass, 1996)
```

---

## 11. LIGHTING DESIGN

```
LIGHTING SETUP:

THREE-POINT LIGHTING (adapted for digital human):

KEY LIGHT:
├── Position: 45° left, 30° above eye level
├── Type: Rectangular area light (soft shadows)
├── Intensity: 3.0 (primary illumination)
├── Color: 5000K (neutral daylight)
├── Size: Large (soft shadow edges)
└── Purpose: Primary illumination, creates natural depth

FILL LIGHT:
├── Position: 30° right, eye level
├── Type: Rectangular area light
├── Intensity: 1.0 (subtle fill)
├── Color: 5500K (slightly cooler — adds dimension)
├── Size: Large (very soft)
└── Purpose: Reduces harsh shadows from key light

RIM LIGHT:
├── Position: Behind avatar, 45° above
├── Type: Spot light
├── Intensity: 0.8 (subtle edge highlight)
├── Color: 6000K (cool — creates separation)
└── Purpose: Separates avatar from background

AMBIENT:
├── Source: UE5 Sky Light (low intensity)
├── Intensity: 0.3 (subtle fill everywhere)
├── Color: Warm (4800K)
└── Purpose: Prevents pure black areas

RESULT:
├── Face is evenly lit with natural depth
├── No harsh shadows on face
├── Avatar clearly separated from background
├── Warm, professional atmosphere
└── Consistent across all frames (no flickering)
```

---

## 12. AUDIO SYSTEM — SPATIAL & PLAYBACK

```
AUDIO ARCHITECTURE:

TTS AUDIO PLAYBACK:
├── Source: TTS audio stream (from ElevenLabs, Azure, Riva, or Convai)
├── Format: PCM 48kHz 16-bit mono
├── Playback: UE5 Audio Component attached to MetaHuman head bone
├── Spatial: Mono (avatar has one mouth, no spatial audio needed)
├── Volume: -6dB (comfortable listening level)
├── Latency: <50ms from audio receipt to playback start
└── Sync: Audio playback drives lip sync (audio is the master clock)

CANDIDATE AUDIO CAPTURE:
├── Source: Browser microphone via WebRTC
├── Processing: Noise suppression (browser-side or server-side)
├── Routing: To STT service (Deepgram, Whisper, Riva, or Convai)
├── Monitoring: Not played back to candidate (prevents echo)
└── Format: PCM 16kHz mono (STT input format)

AMBIENT AUDIO:
├── Optional: Subtle room tone (very low-level office ambiance)
├── Volume: -40dB (barely audible, adds realism)
├── Purpose: Prevents "dead silence" when avatar isn't speaking
└── Research: Subtle ambient sound increases perceived presence
    by 10% (Zotter & Brasil, 2017)

AUDIO MIXING:
├── TTS voice: -6dB (primary)
├── Ambient: -40dB (background)
├── UI sounds: -20dB (subtle — connection chime, etc.)
├── No background music (distracting for interviews)
└── Total dynamic range: ~34dB (comfortable for headphones/speakers)
```

---

## 13. ANIMATION BLUEPRINT ARCHITECTURE

```
ANIMATION BLUEPRINT — METAHUMAN FACE:

┌──────────────────────────────────────────────────────────────┐
│ ANIMATION BLUEPRINT: ABP_MetaHumanFace                       │
│                                                               │
│  ┌──────────────────────────────────────────────────────────┐│
│  │ LIP SYNC LAYER (Additive)                                ││
│  │ Input: Audio2Face/Convai blendshape weights              ││
│  │ Blend: 100% (fully applied)                              ││
│  │ Blendshapes: jawOpen, mouthShape, tongue, lipSync        ││
│  └──────────────────────┬───────────────────────────────────┘│
│                          │ +                                   │
│  ┌──────────────────────▼───────────────────────────────────┐│
│  │ EMOTION LAYER (Additive)                                 ││
│  │ Input: Emotion preset values (from LLM output)           ││
│  │ Blend: 50% (subtle overlay)                              ││
│  │ Blendshapes: brows, cheeks, eyes, subtle mouth           ││
│  │ Transition: Smooth lerp (0.5-1.0s between emotions)      ││
│  └──────────────────────┬───────────────────────────────────┘│
│                          │ +                                   │
│  ┌──────────────────────▼───────────────────────────────────┐│
│  │ IDLE LAYER (Additive)                                    ││
│  │ Input: Procedural (Perlin noise, timers)                 ││
│  │ Blend: 20% (very subtle)                                 ││
│  │ Controls: blink, gaze, head sway, breathing              ││
│  │ Override: Suppressed during active speech                 ││
│  └──────────────────────┬───────────────────────────────────┘│
│                          │ =                                   │
│  ┌──────────────────────▼───────────────────────────────────┐│
│  │ FINAL FACE POSE                                          ││
│  │ → Applied to MetaHuman face board                        ││
│  │ → Rendered by UE5 at 60fps                               ││
│  └──────────────────────────────────────────────────────────┘│
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## 14. LIVE LINK INTEGRATION (AUDIO2FACE)

```
LIVE LINK — AUDIO2FACE TO UE5:

PURPOSE: Stream blendshape weights from Audio2Face-3D service
to UE5 MetaHuman in real-time.

ARCHITECTURE:
├── Audio2Face runs as separate service (Docker container on A100 VM)
├── Audio2Face receives TTS audio chunks
├── Audio2Face generates blendshape weights per frame
├── Blendshape weights sent via Live Link protocol (TCP/UDP)
├── UE5 Live Link plugin receives weights
├── Animation Blueprint applies weights to face rig
└── Total pipeline latency: ~100-150ms

CONFIGURATION:
├── Live Link subject: "Audio2Face"
├── Frame rate: 30fps (matches Audio2Face output)
├── Transport: UDP (lowest latency) or TCP (most reliable)
├── Blendshape mapping: ARKit 52 → MetaHuman face board (auto-mapped)
└── Connection: IP:port of Audio2Face service (same VM or network)

ALTERNATIVE: DIRECT UDP
├── Audio2Face sends JSON blendshape data via UDP
├── UE5 Blueprint parses JSON and applies to face rig
├── Lower latency than Live Link (~5ms vs ~10ms)
├── More implementation work (custom Blueprint)
└── Use when: Maximum latency optimization needed

ALTERNATIVE: CONVAI PLUGIN
├── Convai plugin handles lip sync internally
├── No separate Audio2Face service needed
├── Plugin maps Convai visemes to MetaHuman blendshapes
├── Simplest integration (one plugin, no external service)
└── Use when: Using Convai pipeline
```

---

## 15. CONVAI PLUGIN INTEGRATION

```
CONVAI UE5 PLUGIN — METAHUMAN SETUP:

INSTALLATION:
├── Download from Convai developer portal or UE Marketplace
├── Enable in UE5 Project Settings → Plugins
├── Configure API key in Project Settings → Convai
└── Restart UE5

BLUEPRINT SETUP:
├── Create Blueprint: BP_InterviewMetaHuman (based on MetaHuman actor)
├── Add component: ConvaiCharacter
│   ├── Character ID: From Convai console (links to persona config)
│   ├── Auto Lip Sync: Enabled
│   ├── Auto Expression: Enabled
│   └── Audio Component: Attached to head bone
├── Add component: ConvaiAudioCapture
│   ├── Microphone input: WebRTC or native
│   └── Auto-start: On session begin
└── Add component: ConvaiSessionManager
    ├── Session start: On warmup state
    ├── Session end: On completed state
    └── Event handlers: OnResponse, OnEmotion, OnAudioStart

EVENT FLOW:
├── OnResponse: Receive LLM response text → display in UI
├── OnAudioStart: TTS audio begins → lip sync activates
├── OnAudioEnd: TTS audio ends → lip sync deactivates
├── OnEmotion: Emotion tag received → expression preset applies
└── OnSessionEnd: Cleanup, release resources

METAHUMAN SPECIFIC:
├── Convai auto-detects MetaHuman face rig
├── Auto-maps visemes to ARKit blendshapes
├── Expression presets mapped to face board controls
├── No manual mapping required (Convai handles it)
└── Test: Run built-in Convai chat to verify lip sync
```

---

## 16. PIXEL STREAMING ARCHITECTURE

### 16.1 What is Pixel Streaming

```
PIXEL STREAMING — DEFINITION:

Pixel Streaming is UE5's technology for rendering 3D content
on a server GPU and streaming the video to a web browser via
WebRTC. The browser receives a video stream (like Netflix)
and sends back user input (audio, clicks, keyboard).

WHY PIXEL STREAMING FOR XOBIN:
├── Candidate doesn't need a powerful GPU (any browser works)
├── MetaHuman rendering happens on server (A100 GPU)
├── Candidate sees photorealistic avatar on any device
├── No plugin installation (WebRTC is native in all browsers)
├── Works on mobile, tablet, desktop
└── Latency: 50-150ms (acceptable for conversation)

PIXEL STREAMING FLOW:

UE5 (A100 GPU VM)
├── Renders MetaHuman at 60fps
├── Encodes H.265 via NVENC (hardware encoder)
├── Packages as WebRTC video stream
├── Sends to Signaling Server
│
Signaling Server (GKE pod)
├── Manages WebRTC connections
├── Routes streams to correct browser sessions
├── Handles ICE/STUN/TURN negotiation
│
Browser (Candidate's device)
├── Receives WebRTC video stream
├── Displays in <video> element (or canvas)
├── Captures microphone audio
├── Sends audio back via WebRTC data channel
└── Displays UI overlay (transcript, controls)

LATENCY BUDGET:
├── Render: 16.6ms (60fps)
├── Encode (NVENC): 5-10ms
├── Network (server → browser): 30-80ms
├── Decode (browser): 5-10ms
├── Display: 0ms (immediate)
├── TOTAL: ~60-120ms (video only, not including AI pipeline)
```

### 16.2 Pixel Streaming Configuration

```
PIXEL STREAMING CONFIGURATION:

RESOLUTION: 1920×1080 (1080p)
├── Alternative: 1280×720 (720p) for bandwidth-constrained users
├── Adaptive: Start at 1080p, drop to 720p if bandwidth insufficient
└── Candidate can toggle quality in settings

FRAME RATE: 60fps
├── Alternative: 30fps for bandwidth-constrained users
├── Note: Lip sync is 30fps but rendering at 60fps is smoother
└── Adaptive: Drop to 30fps if GPU load > 90%

CODEC: H.265 (HEVC)
├── Alternative: H.264 (wider browser support, lower quality)
├── Selection: Auto-negotiate based on browser capability
├── Bitrate: 3-5 Mbps (1080p), 1.5-2.5 Mbps (720p)
└── Hardware: NVENC on A100 (zero CPU overhead)

AUDIO: Opus codec via WebRTC
├── Sample rate: 48kHz
├── Bitrate: 64kbps (mono, high quality speech)
├── Echo cancellation: Browser-side
├── Noise suppression: Browser-side or server-side
└── Direction: Bidirectional (avatar audio out, candidate audio in)

WEBRTC CONFIGURATION:
├── ICE servers: Google STUN + Xobin TURN server
├── Transport: UDP (preferred) or TCP (fallback)
├── DTLS: Enabled (encrypted transport)
├── SRTP: Enabled (encrypted media)
└── Max bitrate: 5 Mbps (configurable)
```

---

## 17. PIXEL STREAMING ON GCP

### 17.1 GCP Architecture

```
PIXEL STREAMING ON GCP:

GPU VM (A100 80GB):
├── UE5 application (MetaHuman + interview room)
├── Pixel Streaming plugin (built into UE5)
├── Signaling Server (Node.js, bundled with UE5)
├── Audio2Face (if using ACE pipeline)
├── Preemption handler (for Spot VMs)
└── Ports: 80 (HTTP), 8888 (Signaling), 40000-40100 (WebRTC UDP)

LOAD BALANCER:
├── Type: GCP Global External HTTPS Load Balancer
├── Routes: Browser → Nearest region → GPU VM
├── SSL termination: At load balancer
├── Health checks: HTTP GET to signaling server
└── Session affinity: Client IP (same candidate → same VM)

SCALING:
├── MIG (Managed Instance Group) with auto-scaling
├── Metric: Concurrent Pixel Streaming sessions per VM
├── Target: 4 concurrent sessions per A100 (see capacity planning)
├── Scale up: When average sessions/VM > 3.5
├── Scale down: When average sessions/VM < 1.5
└── Min instances: 2 (always-on for fast cold start)
```

### 17.2 Capacity Planning

```
PIXEL STREAMING CAPACITY:

A100 80GB CAPACITY:
├── MetaHuman rendering: ~4 concurrent streams at 1080p60
├── Each stream uses ~20GB VRAM (MetaHuman + textures + encoder)
├── NVENC can encode 8+ streams simultaneously
├── Bottleneck: GPU rendering, not encoding
├── At 100 concurrent: Need 25 A100 VMs (4 streams each)
└── At 100 concurrent + standby: 27 A100 VMs

L4 24GB CAPACITY (budget alternative):
├── MetaHuman rendering: ~1-2 concurrent streams at 1080p30
├── Quality: Lower LOD, reduced lighting complexity
├── Use: Budget tier or degraded mode
└── Not recommended for primary production

CAPACITY FORMULA:
VMs_needed = ceil(concurrent_users / streams_per_VM)
Total_VM = VMs_needed + standby_VMs

For 100 concurrent:
├── A100: ceil(100/4) + 2 = 27 VMs
├── Monthly cost: 25× $267.12 (Spot) + 2× $2,402.52 (On-Demand) = $11,483
└── Per-interview cost: $11,483 / 35,200 = $0.33
```

---

## 18. MULTI-INSTANCE MANAGEMENT

```
MULTI-INSTANCE ARCHITECTURE:

CHALLENGE: Each candidate needs their own MetaHuman instance.
Multiple candidates = multiple UE5 instances on multiple VMs.

SOLUTION: One UE5 instance per candidate, managed by MIG

LIFECYCLE:
1. Candidate clicks "Start Interview"
2. Load balancer routes to available GPU VM
3. VM spawns UE5 instance (or assigns pre-warmed instance)
4. Pixel Streaming session established
5. Interview runs
6. Interview ends → UE5 instance released
7. VM available for next candidate

PRE-WARMING:
├── Keep 2-5 UE5 instances warm (loaded but no session)
├── Reduces cold start from 30-60s to 2-5s
├── Cost: Pre-warmed instances use GPU even when idle
├── Trade-off: Cost vs candidate experience
└── Recommended: 2 pre-warmed per active VM pool

COLD START MITIGATION:
├── Show "Preparing your interview room..." during cold start
├── Display progress bar (UE5 loading is predictable)
├── Play welcome audio while visual loads
├── Target: <10 seconds from "Start" to visible avatar
└── Research: Loading screens with progress indicators reduce
    abandonment by 50% vs blank screens (Nielsen, 2012)
```

---

## 19. RENDERING QUALITY VS PERFORMANCE

```
QUALITY vs PERFORMANCE TRADE-OFFS:

SETTING          QUALITY 1 (MAX)    QUALITY 2 (BALANCED)    QUALITY 3 (BUDGET)
───────────────────────────────────────────────────────────────────────────────
Resolution       1920×1080          1280×720                960×540
Frame Rate       60fps              30fps                   30fps
LOD              0 (full)           1 (high)                2 (medium)
Shadow Quality   Ultra              High                    Medium
Hair Strands     Full               Reduced                 Cards (flat)
Skin Shading     Full SSS           Partial SSS             Simplified
Anti-Aliasing    Temporal AA        Temporal AA             FXAA
Post-Processing  Full               Minimal                 Disabled
Codec            H.265              H.265                   H.264
Bitrate          5 Mbps             2.5 Mbps                1.5 Mbps
VRAM per stream  ~20 GB             ~12 GB                  ~6 GB
Streams per A100  4                  6-8                     10-12
Streams per L4   1                  1-2                     2-3
GPU Cost/stream  $67/month          $40/month               $25/month

RECOMMENDED FOR XOBIN: QUALITY 2 (BALANCED)
├── Good visual quality (candidates impressed)
├── Reasonable GPU cost ($40/stream/month)
├── 6-8 concurrent per A100 (better utilization)
├── 720p is sufficient for face-to-face conversation
└── 30fps is sufficient for speech-driven animation
```

---

## 20. AVATAR PERFORMANCE BUDGET

```
PERFORMANCE BUDGET PER STREAM:

TRIANGLE COUNT:
├── Face: 50K (LOD 1)
├── Body: 100K (LOD 1)
├── Clothing: 10K
├── Hair: 30K (strand) or 5K (cards)
├── Scene: 20K (room, desk, props)
├── TOTAL: ~210K triangles per stream

DRAW CALLS:
├── MetaHuman: ~50 draw calls
├── Scene: ~20 draw calls
├── Post-processing: ~10 draw calls
├── TOTAL: ~80 draw calls per stream

VRAM USAGE:
├── MetaHuman textures: ~4 GB
├── Scene textures: ~1 GB
├── Render targets: ~2 GB
├── NVENC encoder: ~1 GB
├── Audio2Face (if co-located): ~2 GB
├── TOTAL: ~10 GB per stream (LOD 1, 720p)

GPU UTILIZATION:
├── Rendering: ~15% per stream (A100)
├── Encoding: ~5% per stream (NVENC)
├── Audio2Face: ~5% per stream
├── TOTAL: ~25% per stream (A100)
├── Max concurrent: 4 streams (before quality degradation)
└── Headroom: Keep utilization < 80% (20% buffer)
```

---

## 21. BROWSER CLIENT — WEBRTC RECEIVER

```
BROWSER CLIENT ARCHITECTURE:

REQUIREMENTS:
├── WebRTC support (all modern browsers)
├── H.265 decode (Chrome 107+, Edge, Safari; Firefox via flag)
├── H.264 fallback (all browsers)
├── WebSocket (for signaling and data)
├── MediaRecorder API (for audio capture)
└── Minimum: Chrome 90+, Firefox 90+, Safari 15+, Edge 90+

CLIENT COMPONENTS:
├── Video player: <video> element receiving WebRTC stream
├── Audio capture: MediaRecorder → WebSocket → server
├── UI overlay: Transcript display, controls, progress
├── Connection manager: WebRTC + WebSocket lifecycle
└── Quality adapter: Monitor bandwidth, adjust quality

BANDWIDTH REQUIREMENTS:
├── Minimum: 2 Mbps down, 0.5 Mbps up
├── Recommended: 5 Mbps down, 1 Mbps up
├── 1080p60: 5 Mbps down
├── 720p30: 1.5-2.5 Mbps down
└── Adaptive: Auto-switch quality based on bandwidth

MOBILE SUPPORT:
├── iOS Safari: WebRTC supported (H.264 only)
├── Android Chrome: Full WebRTC support
├── Responsive UI: Adapts to screen size
├── Audio: Works with built-in microphone
└── Limitation: Smaller screen → avatar appears smaller
    (still functional but less impressive)
```

---

## 22. ACCESSIBILITY IN VISUAL DESIGN

```
VISUAL ACCESSIBILITY:

LOW VISION:
├── Transcript text: Minimum 16px, high contrast
├── UI controls: Large touch targets (44×44px minimum)
├── Color contrast: WCAG AA (4.5:1 for text)
├── Zoom: Browser zoom supported (up to 200%)
└── Screen reader: All UI elements labeled (ARIA)

COLOR BLINDNESS:
├── No color-only indicators (always add icon or text)
├── Status indicators: Color + shape (green circle + "Connected")
├── Score visualization: Pattern + color (not just color)
└── Tested with: Deuteranopia, Protanopia, Tritanopia simulators

MOTION SENSITIVITY:
├── Avatar animation: Subtle (no dramatic movements)
├── Reduced motion mode: Disable idle animations, reduce expression range
├── Prefers-reduced-motion: CSS media query support
└── No flashing or strobing effects

COGNITIVE ACCESSIBILITY:
├── Clean UI: Minimal distractions
├── Clear instructions: Simple language
├── Progress indicator: Question N of 15
├── Consistent layout: Same UI across all interview states
└── Pause option: Candidate can request pause
```

---

## 23. AVATAR TESTING & QUALITY ASSURANCE

```
AVATAR TESTING CHECKLIST:

VISUAL QUALITY:
□ Avatar looks photorealistic at standard camera distance
□ No visible texture seams or artifacts
□ Hair renders correctly (no clipping through face)
□ Clothing fits properly (no body clipping)
□ Skin shading looks natural (no plastic appearance)
□ Eyes look alive (not glassy or dead)
□ Teeth look natural (not too white or too prominent)

LIP SYNC QUALITY:
□ Lip sync matches audio within 100ms
□ Visemes are accurate for English speech
□ Jaw movement looks natural (not exaggerated)
□ Tongue movement visible for "th", "l" sounds
□ Lip sync doesn't stutter or freeze
□ Lip sync handles fast speech without breaking

EXPRESSION QUALITY:
□ Emotion transitions are smooth (no snapping)
□ Emotions are subtle (not theatrical)
□ Emotion matches LLM output (curious when LLM says curious)
□ Idle animation is natural (not robotic)
□ Blinking looks natural (not mechanical)
□ Gaze direction is appropriate (looking at camera)

PERFORMANCE:
□ 60fps rendering at target quality (or 30fps at budget)
□ No frame drops during speech
□ No audio-video desync
□ VRAM usage within budget
□ GPU utilization within budget
□ Cold start < 10 seconds

PIXEL STREAMING:
□ Video quality is clear at 720p and 1080p
□ Audio is clear and synced with video
□ Connection is stable for 30+ minutes
□ Reconnection works if connection drops
□ Works on Chrome, Firefox, Safari, Edge
□ Works on mobile (iOS Safari, Android Chrome)

CANDIDATE EXPERIENCE:
□ Avatar feels "present" (not like watching a video)
□ Avatar feels professional (appropriate for interview)
□ Avatar feels warm (not cold or robotic)
□ No uncanny valley moments (nothing looks "off")
□ Loading experience is smooth (progress indicator)
□ Overall impression: "This is impressive"
```

---

## 24. AVATAR ANTI-PATTERNS

```
AVATAR ANTI-PATTERNS — NEVER DO THESE:

1. DEAD FACE
   ├── No blinking, no breathing, no movement between speech
   ├── Fix: Idle animation system (Section 7)
   └── Impact: Uncanny valley, candidate discomfort

2. EXAGGERATED EXPRESSIONS
   ├── Big grins, dramatic frowns, theatrical surprise
   ├── Fix: Subtle emotion presets (Section 6)
   └── Impact: Uncanny valley, unprofessional

3. LIP SYNC LAG
   ├── Mouth moves 200ms+ after audio
   ├── Fix: Optimize Audio2Face pipeline, reduce buffering
   └── Impact: Extremely distracting, breaks immersion

4. STARING (NO BLINK)
   ├── Avatar doesn't blink for 10+ seconds
   ├── Fix: Blink timer with random 3-7s interval
   └── Impact: Creepy, uncanny valley

5. ROBOTIC HEAD MOVEMENT
   ├── Head moves in mechanical patterns (left-right-left)
   ├── Fix: Perlin noise-based subtle sway
   └── Impact: Looks like a robot, not a human

6. WRONG GENDER VOICE-FACE MISMATCH
   ├── Female voice with male-presenting avatar (or vice versa)
   ├── Fix: Persona design ensures voice-face match (DOC-08)
   └── Impact: Cognitive dissonance, reduced trust

7. DISTRACTING BACKGROUND
   ├── Busy office, moving objects, bright colors behind avatar
   ├── Fix: Soft-focus neutral background (Section 9)
   └── Impact: Candidate attention divided

8. POOR LIGHTING
   ├── Harsh shadows on face, dark areas, overexposed highlights
   ├── Fix: Three-point lighting setup (Section 11)
   └── Impact: Avatar looks unprofessional or scary

9. LOW RESOLUTION STREAM
   ├── Pixelated face, compression artifacts
   ├── Fix: Minimum 720p, H.265, 2.5+ Mbps
   └── Impact: Destroys photorealism, looks like a webcam

10. UNCANNY VALLEY TRAP
    ├── Almost human but something is "off"
    ├── Fix: Test with diverse users, fix specific issues
    └── Impact: WORSE than clearly non-human — causes discomfort
    ├── Research: Mori (1970) — the uncanny valley effect
    └── Mitigation: If MetaHuman feels uncanny, consider
        stylized avatar (Ready Player Me) as alternative
```

---

## 25. RECOMMENDATION FOR XOBIN

### 25.1 MetaHuman + UE5 Recommendation

```
RECOMMENDED SETUP:

AVATAR: MetaHuman (photorealistic)
├── Created in MetaHuman Creator
├── Persona-matched (Alex: warm, professional, early 30s)
├── Ethnically ambiguous, gender matches voice
├── Business casual attire
└── Reviewed by design team

SCENE: Modern interview room
├── Soft-focus background, warm lighting
├── Three-point lighting setup
├── 50mm camera, eye-level, medium close-up
└── Consistent across all interviews

ANIMATION: Three-layer system
├── Layer 1: Lip sync (Audio2Face or Convai)
├── Layer 2: Emotion (from LLM output)
├── Layer 3: Idle (blink, breathing, gaze, head sway)
└── Blended in Animation Blueprint

PIXEL STREAMING: UE5 native
├── 720p30 (balanced quality/cost)
├── H.265 codec, 2.5 Mbps
├── 6-8 concurrent per A100 VM
├── 27 A100 VMs for 100 concurrent
└── Monthly: ~$11,500 (rendering infrastructure)

COST:
├── MetaHuman creation: $0 (free tool)
├── Scene design: 1-2 weeks (one-time)
├── Animation setup: 1-2 weeks (one-time)
├── Pixel Streaming infra: ~$11,500/month (at scale)
└── Per-interview rendering cost: ~$0.33

TIMELINE:
├── Week 1-2: Avatar creation + scene design
├── Week 3-4: Animation setup + lip sync integration
├── Week 5-6: Pixel Streaming + performance optimization
├── Week 7-8: Testing + polish + launch
└── Total: 8 weeks (parallel with backend development)
```

---

## REVISION HISTORY

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | April 22, 2026 | Engineering Team | Final technical reference for Avatar & UE5 |
