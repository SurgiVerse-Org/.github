# SurgiVerse

<div align="center">
<img src="https://raw.githubusercontent.com/SurgiVerse-Org/.github/main/assets/cover.png" alt="SurgiVerse" width="100%">
</div>

## The Future Standard for Surgical Simulation

SurgiVerse replaces cadaveric labs, democratizes training access, and feeds the next generation of autonomous surgical AI. We combine VR simulation, real CT anatomy, haptic feedback, AI scoring, and accessible pricing into a single platform for surgical education.

---

## 🎯 Mission

To become the future standard for surgical simulation — replacing cadaveric labs, democratizing training access, and feeding the next generation of autonomous surgical AI. Every simulation run on our platform translates directly into safer real-world procedures.

## 🏆 The SurgiVerse Advantage

No existing competitor combines VR Simulation, Real CT Anatomy, Haptic Feedback, AI Scoring, Omniverse Robotics, and Accessible Pricing simultaneously. Our deep integration is our moat.

### Six Dimensions of Mastery

| Dimension | Description |
|-----------|-------------|
| 🥽 **VR Simulation** | Immersive surgical environments that mirror real operating rooms, allowing risk-free practice |
| 🧠 **Real CT Anatomy** | Train on accurate, patient-specific 3D anatomical models reconstructed from real CT scans |
| 🧤 **Haptic Feedback** | Experience realistic tissue resistance and force feedback with advanced haptic glove integration |
| 🤖 **AI Scoring** | Real-time, objective performance metrics and personalized feedback powered by AI |
| 🦾 **Omniverse Robotics** | Pioneering the next generation of robotic surgical training using NVIDIA Omniverse digital twins |
| 🌍 **Accessible Pricing** | Cost-effective platform designed to democratize surgical education across MENA and beyond |

---

## 📦 Projects

### SurgiVideoRAG
**Retrieval-Augmented Question Answering over Surgical Video**

Ask questions about real surgical videos and get answers grounded in operative footage. Visually-aligned retrieval over Cholec80, CholecT45 / SSG-QA, workflow and ENT corpora.

- 179 surgical videos · ~5K indexed clips · Q&A grounded in video
- Frozen foundation encoders: DINOv3-L, SurgMotion-L, VideoPrism-L
- Lightweight ridge classifiers and attention heads (no encoder fine-tuning)

| Resource | Link |
|----------|------|
| GitHub | [SurgiVerse-Org/SurgiVideoRAG](https://github.com/SurgiVerse-Org/SurgiVideoRAG) |
| HuggingFace | [SurgiVerse/SurgiVideoRAG](https://huggingface.co/SurgiVerse/SurgiVideoRAG) |
| Publications | [surgiverse-web.vercel.app/publications](https://surgiverse-web.vercel.app/publications) |

### SurgiVerse VR
**VR Surgical Simulation Platform**

Immersive VR surgical training on Meta Quest with real CT anatomy, haptic feedback (Dexmo gloves), and AI scoring. Pilot procedure: Myringotomy — live now on the SurgiVerse Meta Horizon app.

| Resource | Link |
|----------|------|
| Meta Horizon | [Get it on Meta Quest](https://www.meta.com/experiences/surgiverse/) |
| Demo Video | [Patient-Specific VR Simulation for Myringotomy](https://www.youtube.com/watch?v=surgiverse) |

---

## 📄 Publications

### Defended — Grade: A+
**B.Sc. Graduation Thesis · Spring 2026**

**SURGIVERSE: VR-Assisted Surgical Simulation and Training**

SurgiVerse is an immersive VR surgical-training platform: a high-fidelity 3D ear reconstructed from real CT and endoscopic data, wearable haptic-glove instrument interaction, and progressive tympanic-membrane tearing for risk-free myringotomy and grommet-insertion practice. Every session streams to a role-based web dashboard that drafts AI-assisted assessments for the supervising mentor to review, edit and approve.

- Faculty of Engineering, Ain Shams University — in academic partnership with the University of East London
- Supervision: Prof. Tamer Elnady & Dr. Nesma Rezk — Medical supervision: Dr. Anas Askoura
- 167 pages · PDF · exact defended copy, unmodified

[Read online](https://surgiverse-web.vercel.app/publications) · [Download PDF](https://surgiverse-web.vercel.app/publications)

### In Submission · IEEE CCECE 2027
**Ongoing Research · System Paper**

**SurgiVerse · ENT student performance** — Haptic Virtual Reality for Myringotomy Training and Student Performance Across Ten Attempts

George Tawadrous · Nesma Rezk · Tamer Elnady · Anas Askoura · Kirolos Sedra

36 students practiced myringotomy in VR using Dexmo haptic gloves. Each completed 10 to 20 attempts. We reproduced all 530 recorded scores from the simulator's scoring rules.

**Key results:**
- Mean score: 45 → 95 (across 10 attempts)
- Mean completion time: 195s → 112s
- Incisions in range: 10% → 55%
- 18 of 36 students reached max score (115) by attempt 10
- 530 student attempts · 1,355 measurable incisions · 39 max-score attempts

Manuscript available upon request.

### Working Paper / Preprint in Prep
**Ongoing Research · Evidence-Use Audit**

**SurgiVideoRAG: Retrieval and Visual Question Answering in Surgical Video**

Kirolos Sedra · George Tawadrous · Nesma Rezk · Tamer Elnady · Anas Askoura

When an AI assistant reviews retrieved surgical video clips to identify the current operative step, does it actually analyze the video frames — or just read the attached text labels?

**Key results:**
- Cholec80 reviewer ablation (385 queries): Pictures+labels 75.0%, Pictures only 46.5%, Scrambled labels 40.35%
- No-AI label vote: 80.0% (beats LLM reviewer)
- Supervised heads: DINOv3-L 90.2%, VideoPrism-L 82.6%, SurgMotion-L 88.0%, Combined 92.4%
- Cholec80-VQA: DINOv3-L 89.39%, VideoPrism-L 85.62%, SurgMotion-L 87.46%
- M2CAI16: DINOv3-L 79.3%, VideoPrism-L 78.3%, SurgMotion-L 83.7%
- SSG-QA (CholecT45): DINOv3-L 64.69% → 69.75% (oracle boxes)

---

## 👥 Team

### Lead Engineer
**George Tawadrous** — Lead Engineer, AI Engineer & Cloud Architect
- MLOps, VR Architecture, Gemini AI, Firebase, RAG Pipeline
- Open to graduate research positions (MSc/PhD) in surgical AI, computer vision and VR simulation
- 📧 surgiverse28@gmail.com
- 🔗 [GitHub — the3miaphysite3engineer3](https://github.com/the3miaphysite3engineer3)

### Engineers
| Name | Role | Expertise |
|------|------|-----------|
| **Youssef Hatem** | System Haptics Engineer | Dexmo Glove Integration, XR Physics, Embedded Systems |
| **Michael Shohda** | 3D Modeling & Unity Dev | CT Reconstruction, Unity Interactions |
| **Yousif Hazim** | 3D Modeling & Unity Dev | 3D Modeling, Unity XR Toolkit |
| **Youssef Habil** | Backend Architect | Firebase Auth, Firestore, Cloud Functions |
| **Mazen Saeed** | VR Interaction Developer | Unity XR Toolkit, Collider Systems |
| **Kirolos Sedra** | Software Architect | Software architecture, mentoring, code review |

### Advisors & Principal Investigators
| Name | Role | Affiliation |
|------|------|-------------|
| **Dr. Tamer El Nady** | Principal Investigator, DSDC | Professor of Acoustics, Ain Shams University |
| **Dr. Nesma Rezk** | Assistant Professor | Computer & Systems Engineering, Ain Shams University (PhD, Halmstad University) |
| **Dr. Anas Askoura** | Professor of Otorhinolaryngology | Head & Neck Surgery, Ain Shams University (MS, MRCS, MD ENT) |

### Sponsors
- **DSDC · Virtual Reality Lab** — Dynamic Systems & Digitalisation Cluster, Faculty of Engineering, Ain Shams University
- **iHub · Ain Shams University** — Innovation hub that helped SurgiVerse become SurgiVerse

---

## 🎬 SurgiVerse in Action

- **Patient-Specific VR Simulation for Myringotomy** (2:26) — Complete VR myringotomy and grommet insertion walkthrough
- **Interactive 3D Ear Canal & Tympanic Membrane Navigation on Meta Quest** (1:42) — Free exploration of real CT-segmented anatomy

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| 🌐 Website | [surgiverse-web.vercel.app](https://surgiverse-web.vercel.app) |
| 📄 Publications | [surgiverse-web.vercel.app/publications](https://surgiverse-web.vercel.app/publications) |
| 💻 GitHub | [github.com/SurgiVerse-Org](https://github.com/SurgiVerse-Org) |
| 🤗 HuggingFace | [huggingface.co/SurgiVerse](https://huggingface.co/SurgiVerse) |


---

## Strategic Positioning: Spatial LMS and Simulation Marketplace

SurgiVerse is evolving from a standalone surgical simulator into a **spatial learning management system (LMS)** and **multi-sided simulation marketplace**. Rather than building every procedure internally, SurgiVerse will provide the authoring infrastructure, compatible developer SDKs, cross-platform DLC export pipelines, quality-review workflow and distribution platform.

### Core Model

- **Professor-driven requests**: Professors specify the surgeries and training objectives they need for their courses
- **Developer marketplace**: Independent developers create simulations and variations using an open-source SurgiVerse/VRiMS SDK or compatible third-party tools (ORamaVR Creator, MAGES SDK), subject to licensing
- **Cross-platform export**: Open-source tooling and documented export pipelines for Pico, Meta Quest, Windows/SteamVR and WebXR. Developers export and upload DLCs or target-specific simulation packages rather than the core team building every scenario
- **Professor-led peer review**: Independent qualified professors review simulations for educational and clinical-content suitability before publication. Approved, versioned simulations enter a reusable global catalogue that other professors can adopt in their own courses. Peer review is distinct from formal clinical validation
- **Students**: Practise procedures in VR digital twins and receive structured assessment

### Business Model

- Institutional course integration and B2B2C distribution
- Developer compensation and marketplace revenue sharing
- Commission-funded requests and specialist modules
- Revisit unit economics, costs, forecast assumptions and pricing; do not invent financial figures

### Data and AI/Robotics Opportunity (Longer-Term)

- Capture consented simulation trials, learner performance, interaction trajectories and digital-twin state
- Curate permitted data for robotics simulation, AI model training and evaluation
- Obtain appropriate permissions, consent and de-identification
- Never imply personal or patient data can automatically be reused

### Important Distinctions

- **Current verified functionality**: VR surgical simulation on Meta Quest, real CT anatomy, haptic feedback, AI scoring, SurgiVideoRAG video QA
- **Planned capabilities**: Spatial LMS, simulation marketplace, professor peer review, cross-platform DLC export, developer SDK
- **VRiMS implementation vs SurgiVerse plans**: VRiMS provides the underlying infrastructure; SurgiVerse plans to build the marketplace and LMS layer on top

> **This is a planned expansion, not a claim that these features are already deployed in SurgiVerse.**
