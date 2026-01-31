# 🎨 Responsive Hogwarts Portraits - Master Guide

**Project Vision**: Create interactive, AI-powered portraits that detect viewers, analyze their appearance, and respond with contextual dialogue—just like the magical paintings in Harry Potter.

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Hardware & Software Stack](#hardware--software-stack)
3. [System Architecture](#system-architecture)
4. [Pipeline Workflows](#pipeline-workflows)
5. [Phase-by-Phase Implementation](#phase-by-phase-implementation)
6. [Technical Deep Dives](#technical-deep-dives)
7. [Learning Resources](#learning-resources)
8. [Troubleshooting](#troubleshooting)
9. [Future Enhancements](#future-enhancements)

---

## 🎯 Project Overview

### What We're Building

An interactive installation where:
1. **Kinect V2 sensor** detects when someone approaches
2. **Color camera** captures a photo of the person
3. **AI Vision** analyzes their appearance (clothing, colors, style)
4. **AI Language Model** generates a contextual, character-appropriate response
5. **Text-to-Speech** converts the response to audio
6. **3D Portrait** (in Unreal Engine) lip-syncs and speaks the response
7. **Projection mapping** displays the portrait on a physical frame/wall

### Why This Is Unique

- **Real-time interaction** (not pre-recorded responses)
- **Context-aware** (responds to what you're actually wearing/doing)
- **Physically immersive** (projection mapping creates tangible magic)
- **Scalable** (can create multiple portraits with different personalities)

---

## 🛠️ Hardware & Software Stack

### Hardware

| Component | Model/Version | Purpose | Status |
|-----------|---------------|---------|--------|
| **Kinect Sensor** | Xbox One Kinect V2 | Person detection + photo capture | ✅ Ordered (arriving today) |
| **Kinect Adapter** | Official Microsoft adapter | USB 3.0 + Power connection | ✅ Ordered |
| **Projector** | (TBD - your existing setup) | Display portrait on physical surface | 🔄 To configure |
| **PC** | Windows 10/11, USB 3.0 | Main processing unit | ✅ Ready |

**Kinect V2 Specs:**
- 1920×1080 RGB camera (30 fps)
- 512×424 depth sensor
- 70° horizontal × 60° vertical field of view
- Tracks up to 6 people simultaneously
- 25 joints per skeleton

### Software Stack

#### Core Applications
- **Blender 5.0** - 3D modeling and asset creation
- **Unreal Engine 5** - Real-time rendering and animation
- **MadMapper** - Projection mapping and surface alignment
- **TouchDesigner** - Sensor integration and logic orchestration
- **Cursor IDE** - AI-assisted development environment

#### AI Services
- **OpenAI GPT-4o** - Vision analysis + dialogue generation
- **ElevenLabs** or **OpenAI TTS** - Text-to-speech synthesis

#### Plugins & SDKs
- **Kinect for Windows SDK 2.0** - Sensor drivers and API
- **Azure Kinect Body Tracking SDK** - Advanced skeleton tracking
- **OVR Lipsync** (Unreal) - Real-time lip synchronization
- **Metahuman Animator** (Unreal) - Facial animation
- **NDI Tools** - Network video output (Unreal → MadMapper)

#### MCP Integrations (Already Configured)
- **BlenderMCP** - AI control of Blender via Cursor
- **ComfyUI MCP** - AI image generation (for portrait textures)

---

## 🏗️ System Architecture

### High-Level Data Flow

```
┌─────────────┐
│   Kinect    │ ◄─── Person walks by
│   Sensor    │
└──────┬──────┘
       │ (Depth + RGB data)
       ▼
┌─────────────────┐
│ TouchDesigner   │ ◄─── Orchestration layer
│  - Detect person│
│  - Capture photo│
│  - Trigger APIs │
└──────┬──────────┘
       │
       ├─────────────────────────────────┐
       │                                 │
       ▼                                 ▼
┌─────────────┐                  ┌──────────────┐
│  OpenAI API │                  │ Unreal Engine│
│  - Vision   │                  │  - Metahuman │
│  - Chat     │                  │  - Lipsync   │
└──────┬──────┘                  └──────┬───────┘
       │                                 │
       ▼                                 │
┌─────────────┐                         │
│ TTS Service │                         │
│ (ElevenLabs)│                         │
└──────┬──────┘                         │
       │                                 │
       └─────────────┬───────────────────┘
                     │ (Audio + Animation)
                     ▼
              ┌──────────────┐
              │  MadMapper   │
              │  - Alignment │
              │  - Projection│
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │  Projector   │
              └──────────────┘
```

### Component Responsibilities

**TouchDesigner** (The Brain)
- Receives Kinect sensor data
- Detects when a person enters the frame
- Captures RGB photo at the right moment
- Makes API calls to OpenAI
- Receives text response and triggers TTS
- Sends audio file to Unreal Engine
- Coordinates timing of all systems

**OpenAI API** (The Intelligence)
- **Vision API**: Analyzes photo ("Person wearing red Gryffindor scarf")
- **Chat API**: Generates character-appropriate response ("Ah, a Gryffindor! How... predictably brave.")

**Unreal Engine** (The Performer)
- Hosts 3D Metahuman character
- Receives audio file from TouchDesigner
- Uses OVR Lipsync to animate mouth in real-time
- Applies post-processing (oil painting effect)
- Outputs video via NDI to MadMapper

**MadMapper** (The Projector)
- Receives video feed from Unreal
- Maps video to physical surface (frame/wall)
- Handles perspective correction and color calibration

---

## 🔄 Pipeline Workflows

### Workflow 1: Asset Creation (One-Time Setup)

**Blender → Unreal → MadMapper**

```
Step 1: Blender
├─ Create portrait (3D bust or textured plane)
├─ Apply materials and textures
├─ UV unwrap properly
├─ Apply all transforms
└─ Export as FBX

Step 2: Unreal Engine
├─ Import FBX
├─ Set up materials (PBR workflow)
├─ Create dramatic lighting
├─ Add post-process volume (oil painting look)
├─ Set up camera
└─ Configure NDI output

Step 3: MadMapper
├─ Receive NDI feed from Unreal
├─ Align to physical surface
├─ Calibrate colors
└─ Test projection
```

**Key Export Settings (Blender → Unreal):**
- Format: FBX 7.4 Binary
- Scale: 1.0 (or 0.01 if using cm)
- Forward: -Y Forward
- Up: Z Up
- Apply Transforms: YES
- Mesh: Include smoothing, tangent space

### Workflow 2: Real-Time Interaction (Runtime)

**Kinect → TouchDesigner → AI → Unreal → MadMapper**

```
1. DETECTION (Kinect → TouchDesigner)
   └─ Kinect detects skeleton
   └─ TouchDesigner triggers "person detected" event

2. CAPTURE (TouchDesigner)
   └─ Freeze frame from Kinect RGB camera
   └─ Save as JPEG

3. ANALYSIS (TouchDesigner → OpenAI Vision)
   └─ Send image to GPT-4o Vision API
   └─ Prompt: "Describe this person's appearance, focusing on clothing colors and style"

4. GENERATION (OpenAI Chat)
   └─ Send description + character prompt to GPT-4o
   └─ Prompt: "You are Phineas Nigellus Black, a grumpy Slytherin headmaster. 
              A student wearing [description] just walked by. 
              Make a short, snarky comment (max 20 words)."

5. SYNTHESIS (TTS)
   └─ Send text to ElevenLabs API
   └─ Receive audio file (MP3/WAV)

6. ANIMATION (TouchDesigner → Unreal)
   └─ Send audio file path to Unreal via OSC/WebSocket
   └─ Unreal plays audio
   └─ OVR Lipsync analyzes audio and animates mouth in real-time

7. PROJECTION (Unreal → MadMapper)
   └─ Unreal outputs video via NDI
   └─ MadMapper projects onto physical surface
```

**Timing Considerations:**
- Detection: Instant
- Photo capture: 33ms (1 frame @ 30fps)
- Vision API: ~1-2 seconds
- Chat API: ~1-3 seconds
- TTS: ~2-4 seconds
- **Total latency: 4-10 seconds** (acceptable for "thinking" portrait)

---

## 📅 Phase-by-Phase Implementation

### Phase 0: Infrastructure Setup ✅ COMPLETE

- [x] Install Blender 5.0
- [x] Install BlenderMCP and configure Cursor integration
- [x] Install ComfyUI MCP
- [x] Test basic Blender automation (brick wall test)
- [x] Verify animation and video export capabilities

### Phase 1: Static Portrait Pipeline 🔄 IN PROGRESS (TODAY)

**Goal**: Create a static portrait and project it successfully

**Tasks**:
- [ ] Create portrait in Blender (3D bust or textured plane)
- [ ] Export to Unreal Engine 5
- [ ] Set up dramatic lighting in Unreal
- [ ] Apply oil painting post-process effect
- [ ] Configure NDI output from Unreal
- [ ] Import to MadMapper
- [ ] Align projection to physical surface
- [ ] Test and calibrate

**Success Criteria**: Static portrait projects clearly on wall/frame

**Estimated Time**: 2-3 hours

### Phase 2: Kinect Integration ⏳ NEXT

**Goal**: Detect people and capture photos

**Tasks**:
- [ ] Install Kinect for Windows SDK 2.0
- [ ] Install Azure Kinect Body Tracking SDK
- [ ] Test Kinect sensor (verify RGB + depth)
- [ ] Install TouchDesigner (free version)
- [ ] Create TouchDesigner project
- [ ] Implement person detection logic
- [ ] Implement photo capture on detection
- [ ] Save photos to disk for testing

**Success Criteria**: Kinect detects person and saves photo automatically

**Estimated Time**: 3-4 hours

### Phase 3: AI Integration ⏳ FUTURE

**Goal**: Analyze photos and generate responses

**Tasks**:
- [ ] Set up OpenAI API credentials
- [ ] Create TouchDesigner → OpenAI Vision API connection
- [ ] Test vision analysis (describe clothing/appearance)
- [ ] Create character prompt templates
- [ ] Implement Chat API call with character context
- [ ] Test response generation
- [ ] Set up ElevenLabs API (or OpenAI TTS)
- [ ] Implement TTS synthesis
- [ ] Test end-to-end: photo → analysis → response → audio

**Success Criteria**: System generates contextual audio response to photo

**Estimated Time**: 4-5 hours

### Phase 4: Animation Integration ⏳ FUTURE

**Goal**: Make portrait speak with lip sync

**Option A: Metahuman (Recommended)**
- [ ] Create Metahuman in Unreal
- [ ] Stylize as oil painting (shaders/post-process)
- [ ] Install OVR Lipsync plugin
- [ ] Configure audio input from TouchDesigner
- [ ] Test lip sync with sample audio
- [ ] Integrate with TouchDesigner pipeline

**Option B: 2D Image Warping**
- [ ] Install SadTalker or Live2D
- [ ] Test with static portrait image
- [ ] Integrate with TouchDesigner
- [ ] Optimize for real-time performance

**Success Criteria**: Portrait mouth moves in sync with generated audio

**Estimated Time**: 5-8 hours (Metahuman) or 6-10 hours (2D warping)

### Phase 5: Polish & Optimization ⏳ FUTURE

**Tasks**:
- [ ] Add idle animations (blinking, breathing, subtle movement)
- [ ] Implement multiple character personalities
- [ ] Add ambient sound effects
- [ ] Optimize latency (parallel API calls where possible)
- [ ] Add error handling (no person detected, API failures)
- [ ] Create admin interface (character selection, volume control)
- [ ] Test with multiple users
- [ ] Document final system

**Success Criteria**: Robust, polished installation ready for public display

**Estimated Time**: 6-10 hours

---

## 🔬 Technical Deep Dives

### Kinect V2 Technical Details

**Why Kinect V2 is Perfect for This:**
1. **Dual sensors**: Depth (for detection) + RGB (for vision)
2. **Fast skeleton tracking**: Detects person in <100ms
3. **Good lighting tolerance**: Works in various lighting conditions
4. **Affordable**: ~$50-100 used market
5. **Well-documented**: Extensive SDK and community support

**Key APIs:**
```csharp
// Skeleton tracking
BodyFrameReader bodyReader = sensor.BodyFrameSource.OpenReader();

// RGB camera
ColorFrameReader colorReader = sensor.ColorFrameSource.OpenReader();

// Depth sensor
DepthFrameReader depthReader = sensor.DepthFrameSource.OpenReader();
```

**TouchDesigner Integration:**
- Use `Kinect CHOP` operator for skeleton data
- Use `Kinect TOP` operator for RGB/depth video
- Use `Select CHOP` to detect when body is present

### OpenAI API Integration

**Vision API Example:**
```python
import openai
import base64

# Load image
with open("person.jpg", "rb") as f:
    image_data = base64.b64encode(f.read()).decode()

# Analyze
response = openai.ChatCompletion.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this person's clothing and appearance"},
                {"type": "image_url", "image_url": f"data:image/jpeg;base64,{image_data}"}
            ]
        }
    ]
)

description = response.choices[0].message.content
```

**Character Response Example:**
```python
# Generate character response
character_prompt = """You are Phineas Nigellus Black, former Headmaster of Hogwarts.
You are perpetually grumpy, sarcastic, and disdainful of students.
You particularly dislike Gryffindors and anyone who looks too cheerful.
Respond in character with a short, cutting remark (max 20 words)."""

response = openai.ChatCompletion.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": character_prompt},
        {"role": "user", "content": f"A student wearing {description} just walked by your portrait."}
    ],
    max_tokens=50,
    temperature=0.9
)

dialogue = response.choices[0].message.content
```

### Unreal Engine Metahuman Workflow

**Creating a Stylized Metahuman:**

1. **Generate base Metahuman** (MetaHuman Creator)
2. **Import to Unreal** (Quixel Bridge)
3. **Apply oil painting shader**:
   - Use Post Process Volume
   - Enable "Stylized Rendering"
   - Add custom material with:
     - Edge detection (Sobel filter)
     - Color quantization (posterize)
     - Canvas texture overlay
     - Brush stroke normal map

**OVR Lipsync Setup:**
```
1. Install OVR Lipsync plugin (Epic Marketplace - FREE)
2. Add OVRLipSyncActorComponent to Metahuman
3. Configure viseme mapping (phoneme → blend shape)
4. Feed audio file to component
5. Component automatically drives facial blend shapes
```

**Real-time Audio Pipeline:**
```
TouchDesigner → OSC/WebSocket → Unreal Blueprint
    ↓
Load audio file (WAV/MP3)
    ↓
OVRLipSyncComponent.ProcessAudio()
    ↓
Blend shapes animate mouth
```

### Blender → Unreal Best Practices

**Critical Settings:**

**In Blender:**
- Object → Apply → All Transforms (Ctrl+A)
- Set origin to geometry center
- Clean topology (no N-gons, minimal triangles)
- UV unwrap (non-overlapping, good texel density)
- Name objects clearly (no spaces, no special characters)
- Scale: 1 Blender unit = 1 meter (or use consistent scale)

**Export (FBX):**
```
Format: FBX 7.4 Binary
Scale: 1.0
Forward: -Y Forward
Up: Z Up

☑ Apply Scalings: FBX All
☑ Apply Transform
☑ Bake Animation (if animated)
☑ Add Leaf Bones (if rigged)

Geometry:
☑ Smoothing: Face
☑ Export Subdivision Surface
☑ Apply Modifiers
```

**In Unreal:**
- Import as Skeletal Mesh (if rigged) or Static Mesh
- Enable "Import Normals and Tangents"
- Set material import to "Create New Materials"
- Check scale (should match Blender)
- Rebuild materials using Unreal's PBR workflow

**Material Conversion:**
Blender Principled BSDF → Unreal PBR
- Base Color → Base Color
- Metallic → Metallic
- Roughness → Roughness
- Normal → Normal
- Emission → Emissive Color

**DO NOT** try to export Blender shader nodes—rebuild in Unreal.

### MadMapper Projection Mapping

**Setup Workflow:**

1. **Physical Setup**:
   - Mount projector securely
   - Measure throw distance
   - Ensure perpendicular alignment (minimize keystone)

2. **MadMapper Configuration**:
   - Create new project
   - Add NDI source (from Unreal)
   - Create surface (quad or custom shape)
   - Use corner pins to align to physical frame

3. **Calibration**:
   - Project test pattern (grid)
   - Adjust corner pins for perfect alignment
   - Use "Soft Edge" for blending (if multiple projectors)
   - Adjust brightness/contrast for ambient light

4. **Color Calibration**:
   - Project white, measure with phone camera
   - Adjust color temperature
   - Match to physical frame color

**Pro Tips:**
- Use high-contrast edges for alignment
- Calibrate in actual lighting conditions
- Save multiple presets (day/night lighting)
- Use MadMapper's "Warp" for curved surfaces

---

## 📚 Learning Resources

### Kinect Development

**Official Documentation:**
- [Kinect for Windows SDK 2.0 Documentation](https://docs.microsoft.com/en-us/previous-versions/windows/kinect/dn799271(v=ieb.10))
- [Azure Kinect DK Documentation](https://docs.microsoft.com/en-us/azure/kinect-dk/)

**Tutorials:**
- [Kinect V2 with TouchDesigner](https://derivative.ca/community-post/tutorial/kinect-v2-touchdesigner/62147)
- [Body Tracking Basics](https://www.youtube.com/watch?v=K_7k3fnxPq0)

### Blender → Unreal Pipeline

**Video Tutorials:**
1. **"How To Create 3D Assets For Unreal Engine 5 | Full Process"**
   - [YouTube Link](https://www.youtube.com/watch?v=feRJpB9zPE0)
   - Covers: Modeling → UV → Export → Import → Materials
   - Duration: ~30 minutes
   - **START HERE** for pipeline basics

2. **"The Blender to Unreal Engine Workflow"**
   - [YouTube Link](https://www.youtube.com/watch?v=N8y_eH7QB2o)
   - Covers: Conceptual understanding, common pitfalls
   - Duration: ~20 minutes
   - Great for mental model

3. **"My Indie Blender to Unreal Engine 5 Workflow"**
   - [YouTube Link](https://www.youtube.com/watch?v=Q9HNRzgRT5E)
   - Covers: Environment workflow, scene export
   - Duration: ~25 minutes
   - Useful for full scene export

4. **"Blender to UE5 workflow using USD"** (Advanced)
   - [Epic Games Tutorial](https://dev.epicgames.com/community/learning/tutorials/RxbD/unreal-engine-tutorial-blender-to-ue5-workflow-using-usd)
   - Covers: USD pipeline, live updates
   - **Pro-level workflow** for iterative development

### Unreal Engine Metahuman

**Official Resources:**
- [MetaHuman Creator](https://www.unrealengine.com/en-US/metahuman)
- [MetaHuman Documentation](https://docs.unrealengine.com/5.0/en-US/metahuman-documentation/)
- [OVR Lipsync Plugin](https://developer.oculus.com/documentation/unreal/audio-ovrlipsync-unreal/)

**Tutorials:**
- [Creating Your First MetaHuman](https://www.youtube.com/watch?v=S3F1vZYpH8c)
- [MetaHuman Lipsync Tutorial](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

### TouchDesigner

**Getting Started:**
- [TouchDesigner Official Tutorials](https://derivative.ca/learn)
- [TouchDesigner 101](https://www.youtube.com/watch?v=wmM1lCWtn6o)
- [Kinect + TouchDesigner Integration](https://derivative.ca/community-post/tutorial/kinect-v2-touchdesigner/62147)

### Projection Mapping

**MadMapper:**
- [MadMapper Official Tutorials](https://madmapper.com/tutorials)
- [Projection Mapping Basics](https://www.youtube.com/watch?v=XSR0Xady02o)
- [NDI Setup Guide](https://madmapper.com/madmapper-ndi/)

### AI APIs

**OpenAI:**
- [Vision API Documentation](https://platform.openai.com/docs/guides/vision)
- [Chat API Documentation](https://platform.openai.com/docs/guides/chat)
- [Best Practices for Prompting](https://platform.openai.com/docs/guides/prompt-engineering)

**ElevenLabs:**
- [API Documentation](https://elevenlabs.io/docs/api-reference/text-to-speech)
- [Voice Library](https://elevenlabs.io/voice-library)

---

## 🐛 Troubleshooting

### Kinect Issues

**Problem**: Kinect not detected
- **Solution**: Verify USB 3.0 connection (blue port), check power adapter
- **Check**: Device Manager → "Kinect for Windows v2 Sensor"

**Problem**: Poor skeleton tracking
- **Solution**: Ensure 1.5-4 meters distance, good lighting, no reflective surfaces

**Problem**: Depth sensor not working
- **Solution**: Check for IR interference (sunlight, other IR devices)

### Blender → Unreal Issues

**Problem**: Model imports at wrong scale
- **Solution**: In Blender, apply scale (Ctrl+A), export with scale 1.0 or 0.01

**Problem**: Materials look wrong
- **Solution**: Don't rely on Blender materials—rebuild in Unreal using PBR workflow

**Problem**: Normals inverted/shading artifacts
- **Solution**: In Blender, recalculate normals (Alt+N → Recalculate Outside)

**Problem**: UV issues/texture stretching
- **Solution**: Check UV map in Blender, ensure no overlapping, good texel density

### Unreal Engine Issues

**Problem**: Metahuman won't import
- **Solution**: Ensure Unreal 5.0+, install Quixel Bridge, check internet connection

**Problem**: Lipsync not working
- **Solution**: Verify OVR Lipsync plugin enabled, check audio file format (WAV preferred)

**Problem**: NDI output not visible in MadMapper
- **Solution**: Install NDI Tools, enable NDI plugin in Unreal, check firewall

### TouchDesigner Issues

**Problem**: Kinect CHOP shows no data
- **Solution**: Verify Kinect SDK installed, check Kinect in Device Manager

**Problem**: API calls failing
- **Solution**: Check API keys, verify internet connection, check rate limits

**Problem**: High latency
- **Solution**: Optimize image size before sending to API, use parallel processing

### Projection Mapping Issues

**Problem**: Alignment drift over time
- **Solution**: Secure projector mount, use lens shift instead of keystone

**Problem**: Washed out colors
- **Solution**: Calibrate in actual lighting, increase projector brightness, use darker wall

**Problem**: Visible edges/seams
- **Solution**: Use MadMapper soft edge, adjust blend zones

---

## 🚀 Future Enhancements

### Near-Term (After Phase 5)

1. **Multiple Characters**
   - Create 3-5 different portrait personalities
   - Randomize which portrait responds
   - Character-specific dialogue styles

2. **Conversation Memory**
   - Store previous interactions in database
   - Reference past encounters ("You again?")
   - Build ongoing narratives

3. **Gesture Recognition**
   - Detect waving, bowing, rude gestures
   - Respond to physical interactions
   - Track gaze direction

4. **Environmental Awareness**
   - Detect time of day (morning grumpiness)
   - Weather awareness (if raining outside)
   - Event context (Halloween, holidays)

### Mid-Term

5. **Multi-Portrait Network**
   - Multiple portraits that talk to each other
   - Gossip about visitors between portraits
   - Synchronized performances

6. **Voice Recognition**
   - Allow visitors to speak to portraits
   - AI processes speech → generates response
   - Full two-way conversation

7. **Emotion Detection**
   - Analyze visitor facial expressions
   - Respond to mood (comfort sad visitors, tease happy ones)
   - Adjust tone based on emotion

8. **Physical Interaction**
   - Detect objects visitor is holding
   - Respond to props (wands, books, pets)
   - Interactive quests/challenges

### Long-Term

9. **AR Integration**
   - Mobile app shows portrait on phone screen
   - Portrait "follows" you around room
   - Take photos with portrait

10. **Blockchain/NFT Integration**
    - Mint unique interactions as NFTs
    - Collectible portrait moments
    - Community-driven character development

11. **Educational Mode**
    - Historical figures as portraits
    - Educational dialogue about their era
    - Museum installation potential

12. **Therapeutic Applications**
    - Companion portraits for elderly care
    - Motivational coaches
    - Mental health support characters

---

## 📊 Project Metrics & Goals

### Performance Targets

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| Detection Latency | <100ms | TBD | ⏳ |
| Total Response Time | <10s | TBD | ⏳ |
| Lipsync Accuracy | >90% | TBD | ⏳ |
| Projection Alignment | <5px drift | TBD | ⏳ |
| Uptime | >95% | TBD | ⏳ |

### Budget Tracking

| Item | Cost | Status |
|------|------|--------|
| Kinect V2 + Adapter | ~$100 | ✅ Purchased |
| OpenAI API Credits | ~$20/month | ⏳ To setup |
| ElevenLabs API | ~$5-22/month | ⏳ To setup |
| Unreal Engine | FREE | ✅ |
| TouchDesigner | FREE (non-commercial) | ⏳ To install |
| MadMapper | $60-800 (depending on version) | ⏳ To purchase |
| **Total Estimated** | **~$200-1000** | |

### Timeline

| Phase | Estimated Duration | Target Completion |
|-------|-------------------|-------------------|
| Phase 1: Static Portrait | 2-3 hours | Today (Day 1) |
| Phase 2: Kinect Integration | 3-4 hours | Day 2-3 |
| Phase 3: AI Integration | 4-5 hours | Day 4-5 |
| Phase 4: Animation | 5-8 hours | Day 6-8 |
| Phase 5: Polish | 6-10 hours | Day 9-12 |
| **Total** | **20-30 hours** | **~2 weeks** |

---

## 🎓 Key Learnings & Insights

### Design Principles

1. **Latency is Acceptable for "Thinking"**
   - 5-10 second delay feels natural for a portrait "thinking"
   - Add subtle idle animation during processing
   - Don't try to fake instant responses

2. **Context is Everything**
   - Generic responses feel robotic
   - Specific observations create magic ("Nice Gryffindor scarf!")
   - Character consistency matters more than variety

3. **Physical Presence Matters**
   - Projection mapping creates tangible magic
   - Screen-based version loses 50% of impact
   - Frame design affects perceived authenticity

4. **Fail Gracefully**
   - API failures should have fallback responses
   - No person detected? Portrait should idle naturally
   - Error states should stay in character

### Technical Insights

1. **Kinect V2 is Overkill (In a Good Way)**
   - We only need basic person detection
   - Could use simpler PIR sensor + webcam
   - But Kinect enables future gesture/skeleton features

2. **Unreal is the Right Choice**
   - Real-time rendering is crucial
   - Metahuman quality is unmatched
   - NDI output is seamless

3. **TouchDesigner is the Glue**
   - Perfect for sensor → API → engine orchestration
   - Visual programming speeds up iteration
   - Community support is excellent

4. **AI Quality > Speed**
   - GPT-4o vision is worth the latency
   - Character consistency requires good prompting
   - TTS quality makes or breaks immersion

### Lessons from Testing

*(To be filled in as we test)*

---

## 📝 Character Profiles

### Portrait 1: Phineas Nigellus Black

**Background**: Former Headmaster of Hogwarts (1847-1925), Slytherin, least popular headmaster in history

**Personality**:
- Perpetually grumpy and sarcastic
- Disdainful of students, especially Gryffindors
- Reluctant to help, but occasionally insightful
- Obsessed with his own importance

**Dialogue Style**:
- Short, cutting remarks
- Frequent sighs and eye rolls
- References to "in my day"
- Backhanded compliments

**Sample Prompts**:
```
System: You are Phineas Nigellus Black, former Headmaster of Hogwarts.
You are perpetually grumpy, sarcastic, and disdainful of students.
Respond in character with a short remark (max 20 words).

User: A student wearing a red Gryffindor hoodie just walked by.
Assistant: "Gryffindor red. How... predictably garish. Do you people own anything subtle?"

User: A student wearing all black just walked by.
Assistant: "Finally, someone with taste. Though I suspect it's accidental."
```

### Portrait 2: The Fat Lady

**Background**: Guards Gryffindor Tower entrance, loves singing and wine

**Personality**:
- Cheerful and theatrical
- Easily offended if interrupted while singing
- Gossips about other portraits
- Protective of "her" Gryffindors

**Dialogue Style**:
- Dramatic and operatic
- Frequent singing references
- Warm to Gryffindors, suspicious of others
- Loves compliments

### Portrait 3: Sir Cadogan

**Background**: Eccentric knight, famously incompetent but brave

**Personality**:
- Overly enthusiastic and brave
- Challenges everyone to duels
- Completely oblivious to danger
- Loyal but unreliable

**Dialogue Style**:
- Archaic language ("Thou!" "Forsooth!")
- Constant duel challenges
- Exaggerated bravery
- Misunderstands modern things

*(Add more characters as developed)*

---

## 🔗 Quick Links

### Documentation
- [This Master Guide](PROJECT_MASTER_GUIDE.md)
- [Installation Steps](INSTALLATION_STEPS.md) *(to be created)*
- [API Configuration](API_CONFIG.md) *(to be created)*
- [Character Dialogue Database](characters/) *(to be created)*

### External Resources
- [Kinect SDK Download](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
- [TouchDesigner Download](https://derivative.ca/download)
- [MadMapper](https://madmapper.com)
- [OpenAI Platform](https://platform.openai.com)
- [ElevenLabs](https://elevenlabs.io)

### Community
- [TouchDesigner Forum](https://forum.derivative.ca)
- [Unreal Engine Forum](https://forums.unrealengine.com)
- [r/projectionmapping](https://reddit.com/r/projectionmapping)
- [r/Kinect](https://reddit.com/r/Kinect)

---

## 📋 Appendix

### Glossary

**Kinect V2**: Xbox One Kinect sensor with RGB camera and depth sensor

**Skeleton Tracking**: Detecting human body position and joint locations

**TouchDesigner**: Visual programming environment for real-time interactive media

**Metahuman**: Unreal Engine's photorealistic digital human creation tool

**OVR Lipsync**: Oculus plugin for automatic lip synchronization

**NDI**: Network Device Interface, protocol for video over IP

**Projection Mapping**: Projecting video onto 3D surfaces with alignment

**FBX**: Autodesk's 3D asset exchange format

**PBR**: Physically Based Rendering, realistic material workflow

**TTS**: Text-to-Speech synthesis

**API**: Application Programming Interface

**OSC**: Open Sound Control, protocol for real-time communication

**UV Mapping**: 2D representation of 3D surface for texturing

**Viseme**: Visual representation of a phoneme (mouth shape for speech)

### Version History

- **v1.0** (2026-01-31): Initial master guide created
  - Complete system architecture documented
  - Phase-by-phase implementation plan
  - Learning resources compiled
  - Technical deep dives added

---

**Last Updated**: 2026-01-31
**Project Status**: Phase 1 (Static Portrait Pipeline)
**Next Milestone**: Complete Blender → Unreal → MadMapper workflow

---

*This is a living document. Update as the project evolves.*

