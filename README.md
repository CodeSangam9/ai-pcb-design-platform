# AI-Powered PCB Design Automation Platform

An AI-assisted platform that automates parts of PCB design that were previously manual — from design input to an inspectable, iterable output.

Built with **React.js, TypeScript, Node.js/Express, Firebase, Google Gemini API, OpenRouter API, Three.js, and Tailwind CSS**.

## Highlights

- LLM-powered design assistance using Gemini and OpenRouter APIs
- Interactive 3D visualisation with Three.js
- Firebase-backed data and state handling
- Tested across **100+ test designs**, cutting manual design time by about **60%**

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Three.js, Recharts |
| Backend | Node.js, Express.js (`server.ts`) |
| AI | Google Gemini API (`@google/genai`), OpenRouter API |
| Data | Firebase / Firestore |
| Deploy | Vercel |

## Run locally

**Prerequisites:** Node.js

1. Install dependencies:
   ```bash
   npm install
   ```
2. Set `GEMINI_API_KEY` in `.env.local` to your Gemini API key (see `.env.example`).
3. Run the app:
   ```bash
   npm run dev
   ```
4. Type-check:
   ```bash
   npm run lint
   ```

## Author

Sangmeshwar Bhure — Associate Software Engineer (Generative AI)
[GitHub](https://github.com/CodeSangam9) · [LinkedIn](https://www.linkedin.com/in/sangmeshwar-bhure-36a698280)
