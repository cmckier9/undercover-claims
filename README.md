# UnderCover Claims Platform

An agentic claims platform for UnderCover Travel Insurance, a fictional travel insurer, built as a guided project in Ed Donner's AI FDE course. Claims handlers work their queue in a React dashboard. The UnderCover Agent, built with LangGraph, decides claims, runs as a swarm, and improves its own configuration through evaluations. The platform deploys to AWS on Lambda and AgentCore Runtime.

## How I built it

I built this as the forward deployed engineer in Ed Donner's course, **"AI FDE: The Forward Deployed Engineer & Agentic AI Architect"**. I worked from UnderCover's spec and briefs and directed Claude Code as my coding agent. For each stage I planned the work, reviewed the plan, then had Claude Code build and check it.

- **What I built myself:** the pilot (the backend, the dashboard and the first agent) and the agent's harness (its tools, retries, limits and instructions).
- **From the course's reference build:** the later stages, which I worked through in the labs. These add durable state on Supabase, the agent swarm and evaluations, the improver agent, security, the context layer, deployment to AgentCore Runtime, and the Copilot.

The course designed the project, including the spec, the briefs and the data. The original repo is [ed-donner/undercover](https://github.com/ed-donner/undercover).

## What's in it

- `backend/`: FastAPI app, with SQLite locally or Supabase Postgres
- `agent/`: the claim agent, a dispatcher, an improver agent and the Copilot
- `dashboard/`: the handlers' dashboard (React and Vite)
- `context/`: the context layer, served as an MCP server
- `runtime/`, `agentcore/`: deployment to AgentCore Runtime
- `e2e/`: Playwright end-to-end tests
- `docs/`: the spec, tech stack, plans and status

## Running it

```bash
uv sync
npm install
npm run seed
npm run dev
```

You need a `.env` with your keys. `docs/STATUS.md` lists the settings and describes every command.
