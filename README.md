# 🎨 Responsive Hogwarts Portraits

**AI-powered, interactive portraits that detect viewers and respond with contextual dialogue—just like the magical paintings in Harry Potter.**

![Project Status](https://img.shields.io/badge/status-in%20development-yellow)
![Phase](https://img.shields.io/badge/phase-1%20(static%20portrait)-blue)

---

## 🎯 What Is This?

An interactive installation where:
1. **Kinect V2 sensor** detects when someone approaches
2. **AI Vision** analyzes their appearance (clothing, colors, style)
3. **AI generates** a contextual, character-appropriate response
4. **3D Portrait** speaks with real-time lip sync
5. **Projection mapping** displays on a physical frame/wall

**Result**: A portrait that actually sees you, thinks about what you're wearing, and makes snarky comments in character.

---

## 🛠️ Tech Stack

### Hardware
- **Xbox One Kinect V2** - Person detection + photo capture
- **PC** (Windows 10/11, USB 3.0)
- **Projector** - For physical display

### Software
- **Blender 5.0** - 3D modeling and asset creation
- **Unreal Engine 5** - Real-time rendering and animation
- **MadMapper** - Projection mapping
- **TouchDesigner** - Sensor integration and orchestration
- **Cursor IDE** - AI-assisted development

### AI Services
- **OpenAI GPT-4o** - Vision analysis + dialogue generation
- **ElevenLabs** - Text-to-speech synthesis

### Plugins
- **BlenderMCP** - AI control of Blender
- **OVR Lipsync** - Real-time lip synchronization
- **NDI Tools** - Video streaming

---

## 📋 Project Phases

- [x] **Phase 0**: Infrastructure Setup (BlenderMCP, ComfyUI)
- [ ] **Phase 1**: Static Portrait Pipeline (Blender → Unreal → MadMapper) ← **IN PROGRESS**
- [ ] **Phase 2**: Kinect Integration (Person detection + photo capture)
- [ ] **Phase 3**: AI Integration (Vision + dialogue + TTS)
- [ ] **Phase 4**: Animation (Metahuman + lip sync)
- [ ] **Phase 5**: Polish & Optimization

**Estimated Timeline**: 20-30 hours total (~2 weeks)

---

## 🚀 Quick Start

### Prerequisites
- Windows 10/11
- Blender 5.0+
- Unreal Engine 5.0+
- Kinect V2 + Adapter
- OpenAI API key
- ElevenLabs API key (or OpenAI TTS)

### Installation

```powershell
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Responsive-Hogwarts-Portraits.git
cd Responsive-Hogwarts-Portraits

# Install Kinect SDK
# Download from: https://www.microsoft.com/en-us/download/details.aspx?id=44561

# Install TouchDesigner
# Download from: https://derivative.ca/download

# Set up API credentials
cp .env.example .env
# Edit .env with your API keys
```

### First Run

1. **Create a portrait in Blender**
2. **Export to Unreal Engine**
3. **Set up projection in MadMapper**
4. **Test Kinect detection**
5. **Configure AI integration**

See [PROJECT_MASTER_GUIDE.md](PROJECT_MASTER_GUIDE.md) for detailed instructions.

---

## 📚 Documentation

- **[PROJECT_MASTER_GUIDE.md](PROJECT_MASTER_GUIDE.md)** - Complete technical documentation
- **[INSTALLATION.md](docs/INSTALLATION.md)** - Step-by-step setup guide *(coming soon)*
- **[API_SETUP.md](docs/API_SETUP.md)** - API configuration *(coming soon)*
- **[CHARACTERS.md](docs/CHARACTERS.md)** - Character profiles and dialogue *(coming soon)*

---

## 🎭 Character Profiles

### Phineas Nigellus Black
*Former Headmaster of Hogwarts, perpetually grumpy*

**Personality**: Sarcastic, disdainful, reluctant to help
**Sample Dialogue**: *"Gryffindor red. How... predictably garish."*

### The Fat Lady
*Guards Gryffindor Tower, loves singing*

**Personality**: Theatrical, cheerful, easily offended
**Sample Dialogue**: *"Oh, what a lovely scarf! Does it come in a key I can sing in?"*

### Sir Cadogan
*Eccentric knight, brave but incompetent*

**Personality**: Over-enthusiastic, challenges everyone to duels
**Sample Dialogue**: *"Forsooth! Stand and fight, thou varlet!"*

---

## 🎨 Example Use Cases

1. **Home Installation** - Greet guests with magical portraits
2. **Museum Exhibits** - Historical figures that interact
3. **Theme Parks** - Immersive Harry Potter experiences
4. **Events** - Interactive photo opportunities
5. **Education** - Engaging historical education
6. **Art Installations** - Gallery pieces that respond to viewers

---

## 🤝 Contributing

This is a personal project, but ideas and suggestions are welcome!

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

---

## 📊 Project Status

| Component | Status | Notes |
|-----------|--------|-------|
| Blender Setup | ✅ Complete | BlenderMCP configured |
| Kinect Hardware | 🚚 In Transit | Arriving today |
| Unreal Engine | ⏳ Pending | Phase 1 |
| TouchDesigner | ⏳ Pending | Phase 2 |
| AI Integration | ⏳ Pending | Phase 3 |
| Lip Sync | ⏳ Pending | Phase 4 |
| Projection Mapping | ⏳ Pending | Phase 1 |

---

## 🎓 Learning Resources

### Tutorials
- [Blender to Unreal Pipeline](https://www.youtube.com/watch?v=feRJpB9zPE0)
- [Kinect with TouchDesigner](https://derivative.ca/community-post/tutorial/kinect-v2-touchdesigner/62147)
- [MetaHuman Creation](https://www.unrealengine.com/en-US/metahuman)
- [Projection Mapping Basics](https://madmapper.com/tutorials)

### Documentation
- [Kinect SDK Docs](https://docs.microsoft.com/en-us/previous-versions/windows/kinect/)
- [OpenAI Vision API](https://platform.openai.com/docs/guides/vision)
- [Unreal Engine Docs](https://docs.unrealengine.com/)

---

## 📝 License

MIT License - See [LICENSE](LICENSE) for details

---

## 🙏 Acknowledgments

- **Microsoft** - Kinect V2 hardware and SDK
- **Epic Games** - Unreal Engine and MetaHuman
- **Derivative** - TouchDesigner
- **OpenAI** - GPT-4o Vision and Chat APIs
- **ElevenLabs** - Text-to-speech synthesis
- **Blender Foundation** - Blender 3D software
- **ahujasid** - BlenderMCP integration

---

## 📧 Contact

Questions? Ideas? Want to see it in action?

**Project Creator**: [Your Name]
**GitHub**: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

---

**⚡ Let's make some magic! 🎨**

