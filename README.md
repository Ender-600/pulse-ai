# Pulse AI

An AI-powered idea validation platform that simulates stakeholder reactions to help founders and product teams stress-test ideas before building them.

**Live demo:** [pulse-ai-psi-blush.vercel.app](https://pulse-ai-psi-blush.vercel.app)

## What It Does

Pulse AI generates diverse synthetic personas — each with unique demographics, psychographics, and behavioral traits — and has them react to your idea in a simulated "war room." You get structured feedback including scores, risks, strategic recommendations, and a decision trace showing how each persona reasoned about your concept.

### Key Features

- **Single Idea Evaluation** — Submit an idea and receive structured feedback from AI-generated personas
- **A/B Comparison** — Pit two ideas against each other using the same persona panel
- **Persona Simulation** — Generate 1–100 diverse personas with realistic demographics and psychographic profiles
- **Risk Analysis** — Identify risks with severity, likelihood, and suggested mitigations
- **Strategic Output** — Scorecard, recommendation summary, and actionable next steps
- **Director Chat** — Interactive follow-up conversation about your simulation results
- **Ideas Portfolio** — Track all your ideas, simulations, and API credit usage in one place

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui (Radix) |
| Animation | Framer Motion |
| Visualization | React Flow |
| Database & Auth | Supabase (PostgreSQL + Google OAuth) |
| AI / LLM | Keywords AI (OpenAI-compatible API) |
| Validation | Zod |

## Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project
- A [Keywords AI](https://keywordsai.co) API key

### Setup

1. Clone the repository:

```bash
git clone https://github.com/Ender-600/pulse-ai.git
cd pulse-ai/keywords-hackathon
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env.local` file in the `keywords-hackathon/` directory:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
KEYWORDSAI_API_KEY=your_keywords_ai_api_key
```

4. Apply database migrations — run the SQL files in `supabase/migrations/` in order via the Supabase Dashboard SQL Editor, or use the Supabase CLI:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

5. Start the dev server:

```bash
npm run dev
```

The app will be running at `http://localhost:3000`.

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `KEYWORDSAI_BASE_URL` | `https://api.keywordsai.co/api` | Keywords AI endpoint |
| `PRIMARY_MODEL` | `gpt-5-mini` | LLM model to use |
| `PROMPT_SIMULATION_DIRECTOR_ID` | `local:simulation_director` | Director prompt template |
| `PROMPT_PERSONA_PROFILE_ID` | `local:persona_profile` | Persona profile prompt template |
| `PROMPT_PERSONA_RESPONSE_ID` | `local:persona_response` | Persona response prompt template |
| `PROMPT_DECISION_TRACE_ID` | `local:decision_trace` | Decision trace prompt template |

## Project Structure

```
keywords-hackathon/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── page.tsx            # Landing page + idea input
│   │   ├── login/              # Google OAuth login
│   │   ├── ideas/              # Ideas portfolio
│   │   ├── run/[id]/           # Simulation results view
│   │   └── api/                # API routes (chat, summary)
│   ├── components/
│   │   ├── sim/                # Simulation UI (PersonaCard, ResultPanels, DirectorChat, etc.)
│   │   ├── landing/            # Landing page components
│   │   └── ui/                 # shadcn/ui primitives
│   ├── lib/
│   │   ├── sim/                # Core simulation engine
│   │   ├── personaAgent.ts     # Persona generation logic
│   │   ├── keywordsClient.ts   # Keywords AI client
│   │   └── schemas.ts          # Zod schemas
│   └── prompts/                # LLM prompt templates
├── supabase/
│   └── migrations/             # Database migration SQL files
└── package.json
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm start` | Run production server |
| `npm run lint` | Run ESLint |
| `npm run experiment` | Run a single experiment via CLI |

## License

[MIT](LICENSE)
