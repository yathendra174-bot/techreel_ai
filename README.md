# TechReel AI — Intelligent Technology Reel Recommendation Agent

## Problem statement
Students scroll short-form video for hours. Most of it is harmless but low-value. This
agent watches what a student engages with, infers their *underlying* interest — not the
literal keyword — and recommends genuinely useful technology content that fits that
interest, without defaulting to hype/clickbait.

## What's actually running
`techreel_ai.html` is a **single-file, dependency-free, fully functional
implementation of the entire pipeline** below. Open it in any browser — no build step,
no server, no API key required (`DEMO_MODE` is on by default). Every stage is real code,
not a mock:

```
Reel interaction data
  → analyzeReel()            content understanding, topic/domain tagging
  → buildDomainScores()       interaction-strength weighting (watch%, like, save, share)
  → inferInterestProfile()    cross-reel pattern detection + underlying interest inference
  → rankCandidates()          candidate retrieval + semantic relevance scoring
  → scoreCandidate()          educational value, engagement, credibility, hype penalty
  → buildRecommendationForReel()  final ranking, difficulty & confidence, explanation
  → UI (Dashboard / Reel History / Interest Profile / Recommendations / Trap Demo / Analytics)
```

An **AI_MODE toggle** in the top bar sends the inferred profile to the real Claude API
(`claude-sonnet-4-6`) to generate a sharper natural-language explanation on top of the
deterministic scores — this is the "if an LLM API is available, use it" requirement,
layered on top of a pipeline that works correctly even without one.

## Why this passes the trap
The scoring is **domain-weighted, not keyword-weighted**. A Java meme, an SWE lifestyle
reel, an interview joke, and a laptop comparison each tag into a shared `software
engineering` domain (with `hardware` and `career` as secondary), so the profile
aggregates across the *session*, not per-reel string matching. See the **AI vs Keyword
Matching** tab for a live side-by-side against a simulated naive keyword system.

The hype filter is explicit and inspectable: every candidate carries an
`educational_value`, `credibility`, and `hype_score`, and the final ranking formula is

```
final = 0.30·semantic_relevance + 0.25·interest_alignment + 0.20·educational_value
      + 0.15·engagement − 0.35·hype_penalty
```

A deliberately-included hype candidate ("7 AI Tools That Will 10x Your Productivity",
`hype_score: 85`) is topically adjacent to `career`/`ai` but consistently loses to
substantive candidates because of the penalty — click "view score breakdown" on any
recommendation card to show the judges the actual numbers.

## Required output fields
Every recommendation card renders exactly: `CURRENT REEL`, `INTEREST DETECTED`, `WHY`,
`RECOMMENDED TECH REEL`, `CATEGORY`, `WHY THIS RECOMMENDATION`, `DIFFICULTY`,
`CONFIDENCE` — plus an optional score breakdown for transparency.

## Data model
`REELS[]`: `id, title, category, description, transcript, watch_percentage, liked,
saved, shared, topics[{domain, weight}]`
`CANDIDATES[]`: `id, title, category, domains[], difficulty, educational_value,
credibility, engagement_score, hype_score`

These map directly onto the `reels` / `reel_interactions` / `recommendations` tables
described below if you move to a real database.

## Extending to the full production architecture
The brief calls for Next.js + FastAPI + Supabase + Vercel/Render. That's the right
target for a post-hackathon version; here's the direct lift path from this codebase:

**Frontend (Next.js/React):**
- `analyzeReel`, `inferInterestProfile`, `rankCandidates`, `buildRecommendationForReel`
  move as-is into `/lib/pipeline.ts` — they're pure functions with no DOM dependency.
- Tab components (`Dashboard`, `ReelHistory`, `InterestProfile`, `Recommendations`,
  `TrapDemo`, `Analytics`) map 1:1 to the current UI sections.

**Backend (FastAPI or Next.js API routes):**
```
POST /api/analyze-reels      → run analyzeReel() over a batch
POST /api/infer-interest     → inferInterestProfile()
POST /api/recommend          → rankCandidates() + buildRecommendationForReel()
GET  /api/reels               → serve REELS[] (from DB once persisted)
GET  /api/interest-profile   → last computed profile for a session
GET  /api/recommendations    → last computed recs for a session
```
Add request validation (pydantic/zod), try/catch around the optional Claude call, and
return typed JSON error responses instead of stack traces.

**Database (Supabase/Postgres):**
```sql
create table reels (
  id text primary key, title text, category text, description text, transcript text,
  topics jsonb
);
create table reel_interactions (
  id uuid primary key default gen_random_uuid(), user_id uuid references users(id),
  reel_id text references reels(id), watch_percentage int, liked bool, saved bool,
  shared bool, created_at timestamptz default now()
);
create table interest_profiles (
  id uuid primary key default gen_random_uuid(), user_id uuid references users(id),
  primary_interest text, secondary_interests jsonb, evidence text, confidence text,
  created_at timestamptz default now()
);
create table recommendations (
  id uuid primary key default gen_random_uuid(), user_id uuid references users(id),
  reel_id text references reels(id), recommended_title text, category text,
  difficulty text, confidence text, score_breakdown jsonb, created_at timestamptz default now()
);
```

**AI abstraction layer:** wrap the `fetch` call in `enrichWithClaude()` behind an
interface (`getLLMExplanation(prompt): Promise<string>`) with adapters for
OpenAI/Gemini/Claude selected via `LLM_PROVIDER` env var, falling back to
`DEMO_MODE=true` (deterministic, no call) when no key is set — this file already
implements exactly that fallback behavior client-side.

**Deployment:** frontend → Vercel; FastAPI (if split out) → Render/Railway; set CORS to
the Vercel origin; keep all keys in `.env` / platform secrets, never in source, ship an
`.env.example` with `ANTHROPIC_API_KEY=`, `LLM_PROVIDER=claude`, `DEMO_MODE=true`.

## Demo script for judges
1. Dashboard → **Try Demo** — loads the exact trap scenario, runs the visible pipeline
   sequence, lands on a real recommendation.
2. **AI vs Keyword Matching** tab — show the naive system landing on "more Java" while
   TechReel AI lands on system design/DSA, with the evidence sentence read aloud.
3. Any **Recommendations** card → "view score breakdown" — show the hype penalty
   suppressing the planted hype candidate even though it's topically adjacent.
4. **Analytics** tab — "hype content filtered" stat as the closing proof point.
"# techreel_ai" 
