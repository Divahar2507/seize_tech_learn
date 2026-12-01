# SeizeLearn — Practical Skills to Career Platform

<div align="center">

![SeizeLearn Banner](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=1200&auto=format&fit=crop&q=80)

**Learn useful skills. Build real proof. Grow every day.**  
*Open-source practical skills-to-career learning platform with embedded CodeLabs, automated unit testing, AI tutoring, and verifiable career portfolios.*

[![CI / Production Build](https://github.com/Divahar2507/seize_tech_learn/actions/workflows/ci.yml/badge.svg)](https://github.com/Divahar2507/seize_tech_learn/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)
[![Good First Issues](https://img.shields.io/github/issues/Divahar2507/seize_tech_learn/good%20first%20issue?color=8b5cf6&label=good%20first%20issues)](https://github.com/Divahar2507/seize_tech_learn/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
[![React 19](https://img.shields.io/badge/React-19.0.1-61dafb?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?logo=vite)](https://vitejs.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/TailwindCSS-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-v12-FFCA28?logo=firebase)](https://firebase.google.com/)

</div>

---

## 🌟 Key Features

- **🌐 Deep URL Routing & Navigation:** Bookmarkable, shareable URLs (`/courses/:id`, `/courses/:id/lessons/:lessonId`, `/practice`, `/projects/:id`, `/dashboard`, `/drills`, `/profile`, `/verify/:id`) via `react-router-dom`.
- **⚡ Embedded In-Lesson CodeLab & Practice Studio:**
  - Write, preview, and verify HTML/CSS/JS or AI prompts directly inside lessons with `Ctrl + Enter` shortcut and automated assertions.
  - Real-time isolated iframe sandbox + in-browser console REPL in Practice Studio.
  - Gemini-powered **AI Code Tutor** and **C.T.C.O Prompt Engineering Evaluator** (with seamless local heuristic fallback).
  - Web Speech API voice pronunciation lab & Google X-Y-Z Resume bullet analyzer.
- **🎮 Gamification & Retention Engine:**
  - Zero-dependency Web Audio synthesizer (`src/utils/soundEffects.ts`) with header mute toggle.
  - Duolingo-style **Streak Shield**, 30-day activity heatmap, badges, and **Weekly Global Learner Leaderboard**.
- **🧠 Active Recall Drills (`/drills`):** Spaced-repetition flashcard deck & 60-Second Blitz mode.
- **🏆 Verified Career Portfolio & Credentials:** Public portfolio page (`/profile`) and tamper-resistant certificates (`/verify/:certificateId`) with 1-Click **Add to LinkedIn** and PDF print export.
- **🔐 Google OAuth 2.0 Authentication:** Google One-Click / GIS Sign-In with automatic Firestore cloud sync and local-first fallback mode (no backend keys required for contributors).
- **🛡️ Production Hardened:** React Error Boundaries, GDPR JSON export & account deletion, and offline-first caching.

---

## 🚀 Quick Start (For Contributors & Developers)

### 1. Fork & Clone the repository
```bash
git clone https://github.com/Divahar2507/seize_tech_learn.git
cd seize_tech_learn
```

### 2. Install dependencies
```bash
npm install
```

### 3. (Optional) Configure Environment Variables
SeizeLearn runs out-of-the-box in **local-first mode** without any `.env.local` file. If you want to test cloud sync or live Gemini AI, copy `.env.example` to `.env.local`:
```bash
cp .env.example .env.local
```

### 4. Start Development Server
```bash
npm run dev
```
Open [http://localhost:5173/](http://localhost:5173/) in your browser.

---

## 📦 Production Build & Testing

```bash
# Type check with TypeScript compiler
npm run lint

# Production build with chunk splitting and tree shaking
npm run build

# Preview production build locally
npm run preview
```

---

## 🤝 Contributing & Good First Issues

Contributions of all skill levels are welcome!
- Read our **[Contributing Guide](CONTRIBUTING.md)** for setup details and PR guidelines.
- Look for open **[Good First Issues](https://github.com/Divahar2507/seize_tech_learn/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** to get started quickly.

---

## 📂 Project Structure

```text
seize_tech_learn/
├── .github/
│   ├── ISSUE_TEMPLATE/            # Bug, feature & good first issue templates
│   ├── PULL_REQUEST_TEMPLATE.md   # Standardized PR verification checklist
│   └── workflows/ci.yml           # Automated CI build & typecheck pipeline
├── public/
│   ├── _redirects                 # SPA rewrites for Netlify/Cloudflare
│   └── manifest.webmanifest       # PWA mobile installability manifest
├── src/
│   ├── components/                # Modular React views & modals
│   ├── context/                   # Global state, XP/streak & cloud sync
│   ├── data/                      # Course catalogs, flashcards, roadmaps, challenges
│   ├── services/                  # Firebase Auth/Firestore & Gemini AI client
│   ├── types/                     # Strict TypeScript interface contracts
│   ├── utils/                     # Web Audio sound synthesizer
│   ├── App.tsx                    # Route definitions and code splitting
│   └── main.tsx                   # Application entry point
├── CONTRIBUTING.md                # Contributor onboarding guide
├── LICENSE                        # MIT License
├── firebase.json                  # Firebase Hosting configuration
├── vercel.json                    # Vercel deployment rewrites & cache headers
└── vite.config.ts                 # Rollup chunk optimization
```

---

## 📄 License

Licensed under the [MIT License](LICENSE) © 2026 [SeizeLearn](https://github.com/Divahar2507/seize_tech_learn).
