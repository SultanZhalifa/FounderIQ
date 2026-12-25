# FounderIQ

Describe a startup idea and get a score, a Business Model Canvas, an investor pitch and a market analysis. Built with Next.js and the Claude API.

**Live:** [founderiq.vercel.app](https://founderiq.vercel.app)

## What it does

- **Idea Validator** scores the idea from 0 to 100 and lists strengths, weaknesses and next steps.
- **Business Canvas** fills in the nine boxes of a Business Model Canvas.
- **Pitch Crafter** writes a tagline, a 30-second pitch and a longer investor version.
- **Market Intel** estimates TAM, SAM and SOM, and names competitors.
- **Full Report** runs all four on one idea.
- **History** keeps every result in the browser (localStorage), so you can reopen, export or delete it.

Results stream in as they are generated. You can copy them as Markdown, print them to PDF, or share a link that runs the same idea again.

The numbers come from a language model, not from market data. Treat them as a starting point and check them before you use them.

## Run it locally

You need Node.js 20 or newer, pnpm 10 and an [Anthropic API key](https://console.anthropic.com).

```bash
git clone https://github.com/SultanZhalifa/FounderIQ.git
cd FounderIQ
pnpm install
cp .env.example .env.local   # then fill in ANTHROPIC_API_KEY
pnpm dev                     # http://localhost:3000
```

| Command | What it does |
| :-- | :-- |
| `pnpm build` | Production build, including the type check |
| `pnpm lint` | ESLint |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm format` | Prettier |

## How it is put together

```
app/(dashboard)/    One page per tool, plus the full report and history
app/api/analyze/    The only API route: checks the input, limits requests, streams the answer
prompts/            System prompt for each tool
lib/validations.ts  Zod schemas for requests and for the model's output
lib/export.ts       Markdown export
store/              Zustand store, saved to localStorage
__tests__/          Tests for the export, the schemas and the rate limiter
```

Next.js 16, TypeScript, Tailwind CSS v4, shadcn/ui, Vercel AI SDK, Zustand and Zod.

## Security notes

- The API key stays on the server. The browser only talks to `/api/analyze`.
- Ideas are limited to 4,000 characters and each client to 20 requests a minute.
- The rate limit lives in memory, so on Vercel it counts per instance. A shared store such as Upstash Redis would make it global. Set a spending limit on the API key as well.

## Deploy

Import the repo in Vercel and set `ANTHROPIC_API_KEY`.

## License

[MIT](LICENSE)
