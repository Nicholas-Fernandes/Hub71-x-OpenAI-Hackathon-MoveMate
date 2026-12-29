# MoveMate

**AI relocation companion for moving to Abu Dhabi** — built for the Hub71 AI Hackathon.

MoveMate turns relocation into a structured journey with a personalized settlement plan, document guidance, and step-by-step task tracking.

## Try it

- The **rule-based move guide** works out of the box with no API key required.
- To enable **AI chat and generated voice**, open the assistant and paste your own OpenAI API key.
- The key stays in browser session storage and is sent in the `x-openai-api-key` header only for AI requests; the MoveMate server forwards it to OpenAI and never persists or logs it. Clear the field or close the tab to remove it.

## Tech stack & structure

- **Frontend** (`artifacts/movemate-abu-dhabi`): React, TypeScript, Vite, Tailwind CSS
- **API server** (`artifacts/api-server`): Express, TypeScript, OpenAI Responses & Speech APIs
- **Shared packages** (`lib/`): OpenAPI spec, generated client, Zod schemas, Drizzle DB setup

## Run locally

```bash
pnpm install
PORT=3000 BASE_PATH=/ pnpm run build
```

No `OPENAI_API_KEY` server secret is required — visitors optionally supply their own key in the assistant UI.
