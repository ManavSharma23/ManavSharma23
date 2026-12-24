# 👋 Hi, I'm Manav Sharma

🎓 **B.Tech in Computer Science & Engineering**  
💻 **Full-Stack, Backend & Applied AI Engineer**  
📍 Delhi, India  
---

## 🚀 About Me

- 🔭 Designing concurrent backend architectures, stateful WebSocket applications, applied computer vision pipelines, and modular web systems.
- 💡 Focused on spatial-temporal deep learning (LSTM/GCN), transactional systems, authoritative multiplayer state engines, and heuristic search algorithms.
- 🛠️ Core stack: Python, TypeScript, Node.js, React, Express.js, Socket.IO, Prisma, PyTorch, MediaPipe, and OpenSeesPy.
- 🤝 Open to collaboration across Backend Engineering, Full-Stack Systems, Machine Learning, and Computer Vision.

---

## 🧠 Tech Stack

### 💻 Programming Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=java&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=mysql&logoColor=white)

### 🤖 AI, Deep Learning & Computer Vision
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

### 🌐 Full-Stack, Real-Time & Web Engineering
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### 🛠️ Databases, Validation & Testing
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

---

## 📌 Featured Projects

### 🌉 Plate Girder Analysis & Visualization (FOSSEE – IIT Bombay)
*Structural engineering analysis and load envelope extraction pipeline built with Python and OpenSeesPy.*
- Post-processed finite element bridge simulations to compute shear, axial force, bending moment, and deflection envelopes.
- Implemented breadth-first search (BFS) girder detection algorithms and automated grillage structural connectivity reconstruction.
- Handled dynamic IRC:6 moving-load trace extractions and vehicle envelope computations.
- Automated engineering report generation via LaTeX and interactive visualization via Plotly and Matplotlib.
- **Tech Stack:** `Python`, `OpenSeesPy`, `Plotly`, `Matplotlib`, `LaTeX`, `Pytest`.

---

### 🏥 [PulseCare — Clinical Appointment & Operations Platform](https://github.com/ManavSharma23/healthcare-appointment-manager)
*Production-grade healthcare platform featuring 5 specialized role-based workspaces, atomic concurrency holds, and LLM clinical triages.*
- **5 Role-Based Workspaces:** Tailored consoles for **Patient**, **Doctor**, **Admin**, **Clinical Insights & Analytics**, and an elevated **Super Admin / Developer Workstation**.
- **Atomic Concurrency Hold Engine:** Implemented transactional 5-minute slot reservation locks to eliminate double-booking during checkout under parallel requests (verified with Vitest concurrent test suites).
- **AI Pre-Visit Intake Triage:** Evaluates patient symptoms using structured LLM prompts to determine clinical urgency (`High`, `Medium`, `Low`), extract chief complaints, and formulate discussion points, backed by deterministic offline fallbacks.
- **Clinical Governance & Automation:** Automated schedule conflict handling on doctor leave, dead-letter notification queue with manual retries, and searchable audit logs with 1-click CSV export.
- **Tech Stack:** `TypeScript`, `Node.js`, `Prisma ORM`, `SQLite`, `Vitest`, `REST API`, `Google Calendar API`.

---

### ⚔️ [TwoRivals — Real-Time 1v1 Multiplayer Platform](https://github.com/ManavSharma23/TwoRivals) · [Live Application](https://tworivals.onrender.com/)
*Full-stack TypeScript monorepo (`client` / `server` / `shared`) providing low-latency, session-based 1v1 competitive gameplay over WebSockets without requiring user registration.*
- **Game Suite & Match Formats:** Built 10 real-time two-player titles—**Clash of Pantheons** (54-card deck, 14 single-use relics, 7-step simultaneous resolution, sudden death), **Blitz Chess (2+1)**, **Wordle Race**, **Mini Battleship**, **Rock Paper Scissors**, **Connect 4**, **Dots & Boxes**, **Greed Dice**, **Matching Fruit**, and **Tic-Tac-Toe**—supporting standalone matches and turn-based **Bo1 / Bo3 / Bo5 Veto & Ban Draft** series.
- **Authoritative Server & Fair-Play Isolation:** Prevented client-side tampering and information leaks through server-side move validation and per-player state projection (`getPlayerView`) to withhold hidden hands, fleet positions, and secret words until resolution.
- **Matchmaking, Rooms & Fault Recovery:** Implemented a duplicate-safe public matchmaking queue, `crypto.randomBytes`-generated 6-character invite rooms with URL auto-join, and a **3-second disconnect grace window** that notifies the connected player, stops orchestrator timers, cleans up room state, and awards forfeit wins automatically.
- **Custom Chess Engine (`AtlasBot`) & Bot Heuristics:** Engineered an authoritative `0x88` alpha-beta Chess engine with transposition tables and quiescence search, alongside game-specific bot controllers for solo play and queue fallback.
- **Security, Transport & Privacy:** Enforced shared **Zod** payload validation on every Socket.IO event, HMAC-signed guest session tokens, token-bucket rate limiters across moves/chat/room creation, per-IP connection tracking, `helmet` CSP headers, and privacy-safe country badge resolution (without storing or broadcasting raw client IPs).
- **UI Architecture, Testing & Deployment:** Delivered responsive desktop (`1024px+`) and mobile (`100dvh`) interfaces with React, Tailwind CSS, Framer Motion, Web Audio synthesis, live Rival Chat, **45 Vitest unit tests** (`4` suites), `/health` monitoring, and strict cache-control production serving on Render ([tworivals.onrender.com](https://tworivals.onrender.com/)).
- **Tech Stack:** `TypeScript`, `React`, `Node.js`, `Express`, `Socket.IO`, `Tailwind CSS`, `Framer Motion`, `Zod`, `Vitest`, `Web Audio API`.

---

### 🚨 [Real-Time Fall Detection System (MediaPipe + LSTM)](https://github.com/ManavSharma23/fall-detection)
*Spatial-temporal fall detection system using human skeletal kinematics and recursive neural networks for live video inference.*
- **Skeletal Landmark Extraction:** Uses Google MediaPipe Pose to capture 33 3D skeletal keypoints in real time ($33 \times 3 = 99$ spatial features per frame) with low edge latency.
- **2-Layer LSTM Network:** Processes a 30-frame temporal sliding window (~1 sec at 30 FPS) with two stacked 128-unit LSTM layers and 0.3 dropout to distinguish normal daily locomotion from sudden fall transitions.
- **Coordinate-Invariant Pipeline:** Normalizes frame sequences via mean-standard deviation scaling and applies a $1.3\times$ weighted `CrossEntropyLoss` to counter class imbalance and minimize critical false negatives.
- **Dual-Mode CLI:** Supports dynamic training with confusion matrix / classification report generation as well as real-time webcam demo inference.
- **Tech Stack:** `Python 3.8+`, `PyTorch`, `Google MediaPipe`, `OpenCV`, `NumPy`, `Scikit-learn`.

---

## 🌍 Open Source Contributions

### [ospgrillage — Open Source Contributor](https://github.com/MonashSmartStructures/ospgrillage/releases/tag/v0.4.1)

- **Bug Fix (#131):** Fixed `start_edge` and `end_edge` node extraction across multiple edge groups
- Contributed a fix included in the **`MonashSmartStructures/ospgrillage` v0.4.1** release (`v0.4.0...v0.4.1`)
- Recognised under **New Contributors** for making a first contribution via **#131**

**Contribution:** [#131](https://github.com/MonashSmartStructures/ospgrillage/pull/131)  
**Release:** [v0.4.1 on GitHub](https://github.com/MonashSmartStructures/ospgrillage/releases/tag/v0.4.1)  
**Technology:** `Python`

---

## 📬 Connect With Me

- **Email:** [info.manavsharma2302@gmail.com](mailto:info.manavsharma2302@gmail.com)
- **Location:** Delhi, India
