# ShipIt

**Turns a week of Reddit complaints into scored business ideas, with a plan to win the first customer.** Built by [Teodor Cotovanu](https://teodorcotovanu.github.io/) and [Iustin Epanu](https://github.com/Iustin-Epanu) for the "first 1,000 RON without a job" MVP challenge.

Pick a subreddit, in English or Romanian. ShipIt reads the week's top threads, finds problems people would pay to solve, scores each idea from 0 to 10 and writes the outreach plan.

## How it works

1. **Scrape:** Decodo fetches the threads and Cheerio parses them.
2. **Think:** GPT-4o-mini, through Insforge, returns 1 to 10 ideas with demand, pricing and revenue estimates.
3. **Validate:** `jsonrepair` and Zod reject malformed AI output before it reaches the screen.
4. **Act:** "Find leads" gives platforms, search queries and a step-by-step outreach plan.

**Stack:** Next.js 16 · TypeScript · Tailwind v4 · Zod · Cheerio · GPT-4o-mini

## Run it

```bash
npm install
npm run dev
```

Create `.env.local` first:

```bash
DECODO_API_KEY=...
INSFORGE_API_KEY=...
INSFORGE_URL=https://your-project.insforge.app

# Optional
INSFORGE_MODEL=openai/gpt-4o-mini
INSFORGE_RESULTS_TABLE=validated_saas_ideas
DECODO_PROXY_POOL=premium
DECODO_HEADLESS_MODE=html
DECODO_TIMEOUT_MS=30000
INSFORGE_TIMEOUT_MS=60000
```

MIT licensed.
