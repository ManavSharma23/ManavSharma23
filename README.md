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

### 🏥 [PulseCare — Clinical Appointment & Operations Platform](https://github.com/ManavSharma23/healthcare-appointment-manager) · [Live Application](https://pulsecare-demo-gjkt.onrender.com)
*Full-stack clinical scheduling and operations platform featuring 5 role-based workspaces, PostgreSQL concurrency locks, transactional outbox delivery, and an interactive engineering showcase.*
- **5 Role-Based Workspaces:** Tailored consoles for **Patient** (Forest Teal), **Doctor** (Clinical Blue), **Admin** (Dark Slate + Amber), **Live Insights & Analytics**, and an elevated **Super Admin** workstation (15-minute memory-only JWT).
- **Atomic Concurrency Hold Engine:** PostgreSQL partial unique index (`uniq_doc_slot`) enforces 5-minute slot holds and eliminates double-bookings under parallel requests (verified with 20-request concurrent PostgreSQL tests in Vitest).
- **Transactional Outbox & Worker:** Domain commits and notification/triage events share a single Prisma `$transaction`, drained asynchronously via `FOR UPDATE SKIP LOCKED` with retries and dead-letter recovery.
- **Timezone-Aware Scheduling & Triage:** Anchors doctor shifts, lunch breaks, and leave conflict cascades in `CLINIC_TIMEZONE` (`Asia/Kolkata`), paired with Gemini LLM symptom triage and explicit **AI-generated** vs. **Rules-based fallback** labeling.
- **Super Admin Root Governance:** 1-click booking maintenance kill-switch, live appointment force-cancel, outbox queue inspector/requeue, PII anonymization, global session revocation, config diff with rollback, and JSON compliance bundle export.
- **Hardened Security & Verification:** `0 .innerHTML` DOM rendering, Helmet CSP, `httpOnly` refresh token rotation with reuse detection, patient-only public signup, tiered API rate limiting, and **30/30 passing Vitest tests** (unit, security routes, and Postgres concurrency).
- **Interactive Engineering Showcase & Tech Stack:** Dedicated `/features`, `/lab` (live double-booking race), `/architecture`, `/security`, and `/design` pages. Built with `TypeScript`, `Node.js`, `Express 5`, `PostgreSQL`, `Prisma ORM`, `Vitest`, `Zod`, `Helmet`, and `Google Calendar API`.

---  

### ⚔️ [TwoRivals — Real-Time 1v1 Multiplayer Platform](https://github.com/ManavSharma23/TwoRivals) · [Live Application](https://tworivals.onrender.com)
*Full-stack TypeScript monorepo (`client` / `server` / `shared`) providing low-latency, session-based 1v1 competitive gameplay over WebSockets without requiring user registration.*
- **Game Suite & Draft Series:** Implemented 10 real-time games—**Clash of Pantheons** (54-card deck, 14 single-use relics, 7-step simultaneous resolution, `+18` Demolition, Sudden Death), **Blitz Chess (2+1)**, **Wordle Race**, **Mini Battleship**, **Rock Paper Scissors**, **Connect 4**, **Dots & Boxes**, **Greed Dice**, **Matching Fruit**, and **Tic-Tac-Toe**—playable as standalone matches or Bo1/Bo3/Bo5 Ban-Pick Veto series.
- **Authoritative State & Animation Isolation:** Prevented tampering and hidden-data leaks with server-side move validation and per-player state projection (`getPlayerView`), while decoupling multi-stage client animations into snapshot-keyed finite state machines so rapid `state_update` packets never cut off card reveals.
- **Matchmaking, Sessions & 3s Fault Recovery:** Built a duplicate-safe matchmaking queue, `crypto.randomBytes` 6-character invite rooms with URL auto-join, stateless `HMAC-SHA256` guest tokens (`crypto.timingSafeEqual`), and a **3-second disconnect grace window** (`0ms` on explicit leave) that halts room timers, cleans up memory, and awards forfeit wins automatically.
- **Custom `0x88` Chess AI & Bot Controllers:** Engineered a zero-binary server-side **`0x88` alpha-beta Chess engine** (iterative deepening, `131,072`-entry transposition table, MVV-LVA/killer move ordering, quiescence search, PeSTO tapered evaluation) alongside minimax and heuristic bots for all 10 titles.
- **Security, Caching & Production Hardening:** Enforced shared **Zod** validation on all Socket.IO events, per-socket token-bucket rate limiters, per-IP connection tracking, `helmet` CSP headers, privacy-safe IP/timezone country flags, and strict `no-store` HTML vs. immutable hashed-asset caching on Render (`512 MB` single-service deployment; verified by **45 Vitest unit tests** across 4 suites).
- **Tech Stack:** `TypeScript`, `React`, `Node.js`, `Express`, `Socket.IO`, `Tailwind CSS`, `Framer Motion`, `Vite`, `Zod`, `Vitest`, `Web Audio API`.

---

### 🚆 [RailView — 2D Coach Explorer & Segment Reservation Engine](https://github.com/ManavSharma23/RailGrid) · [Live Application](https://railview-xi.vercel.app)
*High-integrity Indian Railways coach blueprint and multi-stop segment reservation platform featuring transactional row-level locking, route-timeline availability inspection, and a live 20-thread concurrency race simulator.*
- **Multi-Stop Segment Inventory & Inspector:** Models partial-route berth availability using interval-overlap math (`ex_from < req_to AND ex_to > req_from`) with a leg-by-leg **Route Segment Availability** timeline in the Seat Inspector so non-overlapping journeys can share the same physical berth.
- **ACID Row-Level Locking & Race Simulator:** Two-stage 5-minute temporary seat holds (`seat_locks`) and PNR confirmation protected by `SELECT ... FOR UPDATE` transactions on PostgreSQL (Neon) / MySQL 8.0, verified via an interactive **20-Thread Race Simulator** (`1` confirmed, `19 × 409 Conflict`) and **14/14 passing `pytest` tests**.
- **Programmatic 2D Coach Blueprints:** Generates spatial bay and compartment layouts for `1A` (Coupe/Cabins, 18 berths), `2A` (46 berths with Bay 8 half-bay), `3A`/`3E`/`SL` (72 berths), and `CC`/`EC` (`3+2` Chair Car rows, 78 seats) with washroom proximity, charging-socket, and emergency-window indicators plus a stateless `GET /api/coaches/lookup` tool.
- **Smart Group Recommender & Route UX:** Weighted bay/cluster scoring for group adjacency, senior-citizen lower-berth placement, and quiet mid-coach bays, paired with interactive route-timeline station pickers, single-month calendar selection, and a cache-aside train loader across 14 Indian trains.
- **Auth & Cloud Deployment:** `HS256` PyJWT + `bcrypt` authentication with 1-click Demo Traveler access (`demo@railview.in`), foreign-PNR cancellation protection (`403`), pooled TLS DB connectivity, and unified FastAPI + Vite deployment on **Vercel Services + Neon Postgres**.
- **Tech Stack:** `Python`, `FastAPI`, `SQLAlchemy 2.0`, `PostgreSQL (Neon)`, `MySQL 8.0`, `PyJWT`, `React 18`, `TypeScript`, `Zustand`, `Tailwind CSS`, `Vite`, `Pytest`.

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
