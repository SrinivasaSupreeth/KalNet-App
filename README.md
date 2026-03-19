# Explain My Plan — AI Clarity & Structuring Tool

A small full-stack app that turns a messy idea or plan into a structured plan, identifies missing pieces, and suggests practical next steps.

## ✅ Features

- **Free-form input**: paste any idea or plan in plain language.
- **Structured output**: extracts Goal, Method, Steps, Timeline, Resources.
- **Missing elements detection**: flags gaps like unclear goals or missing timelines.
- **Simplified summary**: generates a clearer version of the original input.
- **Actionable next steps**: provides a short list of practical actions.
- **Clarity score**: assigns a 0–100 score based on plan completeness.
- **Iteration support**: edit and re-run the analysis to see improvements.
- **Before vs After comparison**: compare clarity scores and key metrics between analyses.
- **PDF export**: download a formatted PDF report of your analysis.

## 🚀 Getting Started (Local)

### Requirements

- Node.js 20+ (recommended)
- An OpenAI API key (optional; if missing, the app uses a built-in fallback)

### Setup

```bash
npm install
```

Create a `.env.local` file at the project root and add:

```bash
OPENAI_API_KEY=your_openai_api_key_here
```

### Run locally

```bash
npm run dev
```

Then open: http://localhost:3000

## 🧠 Prompt Design (How the AI is Asked)

The backend asks the LLM to return a **strict JSON object** with the following fields:

- `goal`: Clearly stated objective
- `method`: Approach or strategy
- `steps`: Ordered step-by-step actions
- `timeline`: A rough schedule or duration
- `resources`: Tools, skills, or budget needed
- `simplified`: A clearer rewrite of the original idea
- `actionSteps`: Practical next actions
- `missingElements`: Gaps in the plan (e.g., timeline, resources)
- `clarityScore`: A 0–100 score for how complete the plan is

This keeps the output consistent and easy to render.

## 📊 Clarity Score Logic

The clarity score is computed on the backend using a simple heuristic:

- **Goal clarity** (30 points)
- **Detailed steps** (30 points)
- **Timeline presence** (20 points)
- **Resources defined** (20 points)

Each category is scored based on whether the field is present and reasonably detailed. Missing or vague fields lower the score.

## 🧩 Project Structure

- `/src/app`: Next.js app routes and UI
- `/src/app/api/analyze`: API route that calls the LLM and returns structured output
- `/src/lib/ai.ts`: Prompt and analysis logic
- `/src/types/analysis.ts`: Shared type definitions

## ✅ Next Steps (Optional Enhancements)

- Add persistence (Supabase/MongoDB) to track versions over time


---

**Note:** This project is intentionally focused on clarity and user experience—keeping the UI simple while highlighting the core idea of converting messy plans into actionable structure.
