# Contributing to SeizeLearn 🚀

Thank you for your interest in contributing to **SeizeLearn**! Whether you are fixing a bug, adding a new learning module, improving UI accessibility, or tackling a `good first issue`, your contributions are welcome.

---

## 🛠️ Local Development Setup

Contributors **do not** need private Firebase or Gemini API credentials to run and test the UI locally—SeizeLearn gracefully falls back to **local-first storage** and built-in heuristic evaluation when `.env.local` is absent.

### 1. Fork & Clone
1. Click **Fork** in the top-right corner of [Divahar2507/seize_tech_learn](https://github.com/Divahar2507/seize_tech_learn).
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/seize_tech_learn.git
   cd seize_tech_learn
   ```

### 2. Install Dependencies
```bash
npm install
```

### 3. (Optional) Configure Environment Variables
If you want to connect your own Firebase project, Google OAuth Client ID, or Gemini API key:
```bash
cp .env.example .env.local
```
Never commit `.env.local` or any API secrets to Git.

### 4. Start the Dev Server
```bash
npm run dev
```
Open [http://localhost:5173/](http://localhost:5173/) in your browser. Use the **Demo Learner** sign-in option inside the Sign In modal if testing authenticated flows locally without OAuth.

---

## 🔍 Quality Checks (Required Before PR)

Our GitHub Actions CI pipeline ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) checks every Pull Request. Make sure both commands succeed locally before pushing:

```bash
# 1. Strict TypeScript check (must exit with 0 errors)
npm run lint

# 2. Production Vite bundle check
npm run build
```

---

## 📂 Where Everything Lives

- `src/components/` — UI pages & modals (`LessonPlayer`, `PracticeStudio`, `GrowthDashboard`, `ActiveRecallDrill`, `ProjectHub`, `PortfolioProfileView`, etc.)
- `src/data/` — Course modules, flashcards, quizzes, projects, roadmaps, and daily challenges (great place for `good first issue` content additions!)
- `src/context/LearningContext.tsx` — Centralized state, XP/streak logic, and local/cloud sync
- `src/services/` — Firebase Auth/Firestore integration (`firebase.ts`) and Gemini AI helpers (`ai.ts`)
- `src/utils/soundEffects.ts` — Zero-dependency Web Audio synthesizer
- `src/types/learning.ts` — Shared TypeScript interfaces

---

## 🎯 Finding a Good First Issue

1. Check the [**Issues**](https://github.com/Divahar2507/seize_tech_learn/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) tab for tasks labeled `good first issue`.
2. Comment on the issue (*"I'd like to work on this!"*) so maintainers can assign it to you and prevent duplicate effort.
3. Create a descriptive feature branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```
4. Commit your changes with clear messages and open a **Pull Request** targeting `main`.

---

## 📋 Pull Request Guidelines

- Keep PRs focused on a single issue or improvement.
- Match existing TypeScript types, Tailwind CSS dark-mode styling, and English-only UI conventions.
- Do not introduce external heavy dependencies when existing browser APIs or repo utilities suffice.
- Never include personal credentials, API keys, or `.env.local` in commits.

Thank you for helping learners build real-world skills! 💜
