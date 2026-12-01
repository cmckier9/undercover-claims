# UnderCover Claims Platform

A claims platform for UnderCover Travel Insurance, a fictional travel insurer. It has a FastAPI backend, a React dashboard for claims handlers, and the UnderCover Agent, a LangGraph agent that decides claims. It deploys to AWS (Lambda and AgentCore Runtime).

## Credit

I built this while taking Ed Donner's course, **"AI FDE: The Forward Deployed Engineer & Agentic AI Architect"**. It isn't original work:

- The course designed the project: the spec, the briefs and the business data in `docs/` and `data/`.
- Ed Donner wrote the code with Claude Code, working from those documents. This repo is his reference build at the end of the course.

The original repo is [ed-donner/undercover](https://github.com/ed-donner/undercover). The course labs, guides and setup material aren't included here.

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
