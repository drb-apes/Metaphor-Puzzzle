# **METAPHOR PUZZLE™ — TECHNICAL GAME DESIGN DOCUMENT (GDD)**
*(Engineering Edition — for Unity or Unreal)*

**Status**: Living Document  
**Last Updated**: 2026-08-08  
**Version**: 1.0  

---

## **1. Game Overview**

Metaphor Puzzle™ is a **sports‑science action‑puzzle game** where players solve biomechanical, timing, and pattern‑recognition challenges across multiple sports.  
The game uses modular sport systems, adaptive difficulty, and physics‑based motion.

### Core Pillars
- **Tactile**: Physical objects teach mental models
- **Realistic**: Real physics, real constraints
- **Metaphorical**: Every puzzle unlocks a thinking framework
- **Modular**: Expandable sport modules and puzzle packs

---

## **2. Target Platforms**

- PC (Windows/Mac)
- Mobile (iOS/Android)
- Console (Xbox/PlayStation/Switch)
- WebGL (optional)
- Physical Board Game (tabletop version)

---

## **3. Engine Specification**

### **Primary Engine: Unity**
- C# scripting
- URP (Universal Render Pipeline)
- DOTS/ECS optional for performance
- Unity Physics + Animation Rigging
- Addressables for modular sport packs

### **Alternative Engine: Unreal Engine 5**
- Blueprints + C++
- Chaos Physics
- Niagara VFX
- Modular gameplay framework

---

## **4. Core Systems Architecture**

### **4.1 Puzzle Engine**
Handles:
- tile interactions
- drag/rotate/match mechanics
- timing windows
- reaction zones
- scoring logic

**Technical Components:**
- `PuzzleManager.cs`
- `TileController.cs`
- `InputRouter.cs`
- `DifficultyScaler.cs`

**Data Source**: `/schemas/puzzle.schema.json`

---

### **4.2 Motion Simulation System**
Used for sports‑science puzzles.

Includes:
- trajectory prediction
- biomechanical arcs
- speed curves
- collision zones
- animation blending

**Technical Components:**
- `MotionGraph.cs`
- `PhysicsController.cs`
- `AnimationRig.cs`

---

### **4.3 Sport Module Framework**
Each sport is a **self‑contained module** with:
- unique puzzles
- unique physics parameters
- unique animations
- unique scoring rules

**Module Structure Example:**
```
/game/sports/
   /football/
      FootballModule.cs
      puzzles.json (references to puzzles)
      physics_config.json
      animations/
   /boxing/
      BoxingModule.cs
      puzzles.json
      physics_config.json
      animations/
```

---

### **4.4 Adaptive Difficulty System**
Real‑time difficulty adjustment based on:
- accuracy
- timing
- streaks
- fail rate

**Technical Components:**
- `AdaptiveAI.cs`
- `PlayerMetrics.cs`

**Config**: `/game/config/difficulty_scaling.json`

---

### **4.5 Player Progression System**
XP → Skill Trees → Unlocks

**Technical Components:**
- `XPManager.cs`
- `SkillTree.cs`
- `UnlockController.cs`

**Save Format**: `/game/data/player_save.json`

---

### **4.6 UI/UX System**
Brand‑driven black‑gold‑white interface.

Includes:
- main menu
- sport selection hub
- puzzle HUD
- scoring overlays
- animations

**Technical Components:**
- `UIManager.cs`
- `HUDController.cs`
- `MenuController.cs`

**Prefabs**: `/game/ui/prefabs/`

---

## **5. Data Architecture**

### **5.1 Puzzle Data Format**

See: `/schemas/puzzle.schema.json`

Example:
```json
{
  "id": "football_puzzle_01",
  "title": "Read the Defense",
  "type": "timing",
  "difficulty": 1,
  "sport": "football",
  "motionPattern": "arc_45",
  "successWindow": 0.35,
  "metaphor": "Indirect force creates direct results",
  "realWorldApplication": "NFL QB decision-making under pressure"
}
```

### **5.2 Sport Module Data**

Located in `/puzzles/{sport}/` with JSON files referencing:
- puzzle IDs
- physics parameters
- animations
- difficulty progression

### **5.3 Player Save Data**
- XP
- unlocked sports
- unlocked puzzles
- settings
- progress per puzzle

Stored locally or cloud‑synced.

---

## **6. Art & Visual Technical Specs**

### **6.1 Style**
- sharp angles
- kinetic arcs
- puzzle geometry
- aggressive multi‑sport energy

### **6.2 Asset Types**
- vector UI
- low‑poly 3D motion rigs
- VFX for timing windows
- shader‑based glow effects

**Asset Pipeline**: `/game/assets/`

---

## **7. Audio Technical Specs**
- SFX for tile interactions
- motion cues
- "solve" chimes
- sport‑specific ambience

Audio middleware optional:
- FMOD
- Wwise

**Audio Files**: `/game/audio/`

---

## **8. First Playable Prototype Requirements**

### **Included Systems**
- puzzle engine
- one sport module (Football or Boxing)
- 5 puzzles
- basic scoring
- simple animations
- main menu
- save/load

### **Sport Module Recommendation**
**Football IQ** or **Boxing IQ**  
(best for physics + timing puzzles)

---

## **9. Technical Roadmap**

### **Phase 1 — Prototype (4–6 weeks)**
- [ ] Puzzle engine implementation
- [ ] UI skeleton
- [ ] One sport module
- [ ] Basic physics
- [ ] 5–10 working puzzles

### **Phase 2 — Alpha (8–12 weeks)**
- [ ] Adaptive difficulty system
- [ ] Skill trees
- [ ] 3 sport modules
- [ ] Full UI/UX
- [ ] 30 puzzles complete

### **Phase 3 — Beta (12–20 weeks)**
- [ ] Visual polish
- [ ] VFX
- [ ] Audio integration
- [ ] Performance optimization
- [ ] Cross-platform testing

### **Phase 4 — Launch**
- [ ] Steam release
- [ ] Mobile ports
- [ ] Console versions

---

## **10. Monetization (Optional)**

- Paid base game ($19.99)
- Sport module DLC ($4.99 each)
- Cosmetic packs ($2.99)
- Seasonal puzzle drops (free monthly)

---

## **11. Licensing Integration**

Potential partners:
- NBA Jr. League
- NFL Flag
- USA Boxing
- Youth sports organizations

Brand overlays:
- splash screens
- module branding
- licensed puzzle packs

---

## **12. Security & Compliance**

- COPPA (child-safe content)
- GDPR (player data)
- ESRB E10+ (rating target)
- Safe youth content guidelines

---

## **13. Technical Risks**

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Physics complexity | High | Prototype early with simplified models |
| Multi‑sport scalability | Medium | Use modular architecture from day 1 |
| Mobile optimization | High | Profile early; use DOTS if needed |
| Licensing approval | Medium | Budget 4–6 weeks for license timelines |

---

## **14. Developer Requirements**

### Team Roles
- Gameplay Programmer
- Physics Programmer
- UI/UX Designer
- Technical Artist
- Animator
- Audio Designer
- QA/Tester

### Tools & Stack
- **Version Control**: Git (GitHub)
- **CI/CD**: GitHub Actions
- **Project Management**: GitHub Projects
- **Design**: Figma
- **3D Modeling**: Blender
- **Audio**: Reaper or Audition

---

## **15. Build & Deployment**

### Development Workflow
- Feature branches per system
- PR reviews before merge to `main`
- Automated testing on commit
- Staging builds for testing

### Platforms
- **Web**: WebGL build
- **Desktop**: Standalone executables
- **Mobile**: TestFlight (iOS), Google Play Beta (Android)
- **Console**: Unity for Console (requires publisher partnership)

---

## **16. Next Steps**

- [ ] Set up Unity project skeleton
- [ ] Implement PuzzleManager system
- [ ] Create first sport module blueprint (Football)
- [ ] Build 5 prototype puzzles
- [ ] Establish physics parameters
- [ ] Design UI mockups
- [ ] Create first playable prototype

---

**Questions? Open an issue in the repo or update this doc as decisions are made.**
