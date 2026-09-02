# ultrafast-mvp-skills

A lightweight Coding Agents skill that codifies "ultrafast MVP" principles and an agentic TDD workflow for shipping quickly with minimal operational overhead.

This repository intentionally focuses on a single, opinionated stack:
- Next.js on Vercel
- Supabase for Postgres and Auth

It provides guidance for two common product shapes:
- No long-running jobs: keep request handling simple and rely on Vercel preview deployments plus basic logs/observability.
- With long-running jobs: separate execution from the request path using Vercel Workflow (WDK), with a `jobs` table in Postgres for status, idempotency, retries, and failure reasons.

The workflow emphasizes:
- Define verifiable success criteria first
- Ask targeted clarifying questions before coding
- Write tests first (minimal but critical coverage)
- Iterate until tests pass, then keep changes surgical

## Install

```bash
npx skills add kskueda/ultrafast-mvp-skills
```

## License

MIT
