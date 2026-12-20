# FluentAI — Setup Guide

## 1. Install Node.js (required)
Download and install from: https://nodejs.org (choose the LTS version)

After installing, restart your terminal/PowerShell.

## 2. Clone the repository and install dependencies

If you already cloned the repository, open its folder and run `npm ci`.
Otherwise, run:

```bash
git clone https://github.com/LucaSilvaDev/FluentAI.git
cd FluentAI
npm ci
```

## 3. Configure Gemini for AI features

Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
From the project folder, copy the environment template:

**Windows PowerShell:** `Copy-Item .env.example .env`

**macOS or Linux:** `cp .env.example .env`

Open `.env` and replace the placeholder with your own key:

```dotenv
GEMINI_API_KEY=your_gemini_api_key_here
```

Keep the key in your local `.env` file. Never commit or share it.

## 4. Start the server
```
npm start
```
Or for development (auto-restart):
```
npm run dev
```

## 5. Open the app
Go to: http://localhost:3000

---

## Features
- Dashboard with XP, streaks, level progress
- Complete English lessons A1 → C2
- AI Tutor (Alex) — 4 conversation modes
- Grammar exercises with instant feedback
- Vocabulary flashcards with spaced repetition
- Dictionary search (Free Dictionary API)
- Daily English news with word tooltips
- Speaking practice (Web Speech API)
- IT/Developer English section
- Dark/Light theme
- Portuguese/English UI toggle
