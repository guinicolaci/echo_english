# Echo — AI English Tutor

Echo is an interactive web application designed to help learners practice and improve their English speaking skills through structured, AI-assisted exercises. Instead of a generic chatbot, Echo acts as a focused tutor — combining conversation practice, pronunciation drills, vocabulary in context, image description, and practice history in one clean web interface.

> **Important Notice:** In the public deployment, the default OpenAI voice/audio API key is deactivated to avoid recurring API costs. The remaining product interface and flows remain available to explore, and running locally with your own keys enables the full audio experience.

<a href="https://echo-english-three.vercel.app/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/Visit-Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo">
</a>

---

## Live Demo in Action

### Interactive walkthrough (exploring exercises and practice flows)

![Echo English interactive walkthrough](docs/demo-desktop.gif)

### Desktop & Mobile Previews

| Desktop (`1440×900`) | Mobile (`390×844`) |
| --- | --- |
| ![Echo Desktop](docs/preview-desktop.png) | ![Echo Mobile](docs/preview-mobile.png) |

### Exercise Modules

| Conversation Practice | Pronunciation Guide |
| --- | --- |
| ![Conversation Practice](docs/feature-conversation.png) | ![Pronunciation Guide](docs/feature-pronunciation.png) |

---

## Features

- **Conversation Practice:** Open-ended English conversation with grammatical corrections and natural phrasing suggestions.
- **Pronunciation Guide:** Repeat targeted phrases and receive feedback focused on clarity and accent improvement.
- **Vocabulary in Context:** Practice target words in original sentences while the AI checks context and usage.
- **Image Description:** Build descriptive fluency by narrating randomly selected Unsplash imagery.
- **AI-Generated Voice:** Listen to natural pronunciation models powered by text-to-speech (`tts-1`) and speech-to-text (`whisper-1`).
- **Practice History:** Track completed sessions over time with Supabase persistence.

---

## Tech Stack

- **Frontend:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI / shadcn/ui, Lucide React
- **Backend & Persistence:** Supabase (Postgres, Auth, Edge Functions)
- **AI & Media:** OpenAI API (`gpt-4o`, `whisper-1`, `tts-1`), Unsplash API

---

## Running Locally

1. Clone the repository and install dependencies:

```bash
npm install
```

2. Copy `.env.example` to `.env.local` and provide your own Supabase, OpenAI, and Unsplash keys:

```bash
cp .env.example .env.local
```

3. Start the development server:

```bash
npm run dev
```
