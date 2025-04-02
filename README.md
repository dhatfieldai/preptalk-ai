# PrepTalk AI

PrepTalk AI is a Next.js AI-powered interview practice app that lets users run voice-based mock interviews and receive detailed feedback powered by VAPI + OpenAI.

## 🚀 What It Does

- Provides a **voice interview experience** where the AI interviewer asks questions, listens to your voice answers, and responds naturally.
- Stores interview sessions and generates **structured feedback** (scores, strengths, improvements) after each interview.
- Supports **user authentication** (Firebase Auth) and interview tracking.

## 🧩 Key Features

- 🎙️ Real-time voice interview interaction using **VAPI**
- 🧠 Feedback generation using **OpenAI (GPT-4)**
- 🔐 Authentication & data storage via **Firebase (Auth + Firestore)**
- 📄 Feedback summary with scores and improvement suggestions
- 📱 Modern UI with **Next.js App Router** + **Tailwind CSS**

## 🛠️ Getting Started

### 1) Install dependencies

```bash
npm install
```

### 2) Configure environment variables

Create a `.env.local` file in the repo root with the following values:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=...
NEXT_PUBLIC_VAPI_WEB_TOKEN=...
NEXT_PUBLIC_VAPI_WORKFLOW_ID=...
```

> **Note:** `NEXT_PUBLIC_VAPI_WEB_TOKEN` is used to initialize the VAPI SDK and `NEXT_PUBLIC_VAPI_WORKFLOW_ID` is the workflow ID used to start an interview.

### 3) Run development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🧭 Project Structure

- `app/` – Next.js App Router pages (dashboard, interview flow, feedback)
- `components/` – UI components like `Agent`, `InterviewCard`, auth forms
- `lib/` – helper utilities and API actions (Firebase + VAPI integrations)
- `constants/` – interview prompts, feedback schema, sample interviews
- `firebase/` – Firebase initialization (Auth + Firestore)

## ✅ Deployment

This app can be deployed on **Vercel** (recommended) or any platform that supports Next.js.

1. Push to a Git repository
2. Connect repository to Vercel
3. Set the same environment variables in Vercel
4. Deploy

---

If you want to extend the app, start by customizing `constants/interviewer` or adding new `Interview` workflows in `lib/vapi.sdk.ts`.
