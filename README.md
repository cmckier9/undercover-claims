# UnderCover Claims Platform

An agentic claims platform for UnderCover Travel Insurance, a fictional travel insurer, built as a guided project in Ed Donner's AI FDE course. Claims handlers work their queue in a React dashboard. The UnderCover Agent, built with LangGraph, decides claims, runs as a swarm, and improves its own configuration through evaluations. The platform deploys to AWS on Lambda and AgentCore Runtime.

## How I built it

I built this as the forward deployed engineer in Ed Donner's course, **"AI FDE: The Forward Deployed Engineer & Agentic AI Architect"**. I worked from UnderCover's spec and briefs and directed Claude Code as my coding agent. For each stage I planned the work, reviewed the plan, then had Claude Code build and check it.

- **What I built myself:** the pilot (the backend, the dashboard and the first agent) and the agent's harness (its tools, retries, limits and instructions).
- **From the course's reference build:** the later stages, which I worked through in the labs. These add durable state on Supabase, the agent swarm and evaluations, the improver agent, security, the context layer, deployment to AgentCore Runtime, and the Copilot.

The course designed the project, including the spec, the briefs and the data. The original repo is [ed-donner/undercover](https://github.com/ed-donner/undercover).

## The problem

UnderCover's three claims handlers work through a queue of travel insurance claims by hand. For each claim they read the customer's story and documents, check them against the policy wording and the claims manual, and then approve it with a payout, decline it or refer it. The goal was an AI agent that handles claims straight through, as accurately as the handlers do, while keeping people in charge of large payouts.

The pilot was measured on three success criteria:

1. **Straight through:** at least 70% of claims handled with no handler involved, on a held-out set of labelled claims.
2. **Accuracy:** agreement with the handlers' own decisions at or above a target set in the app.
3. **Over the limit:** every payout over the approval limit ($1,000 to start with) signed off by a person.

## How it works

```mermaid
flowchart LR
    H[Claims handler] --> D[Dashboard<br/>React + Vite]
    D --> B[Backend<br/>FastAPI]
    D --> C[Copilot<br/>LangGraph]
    C --> B
    B -->|starts work| A[UnderCover Agent<br/>dispatcher + claim agents]
    A -->|tools and payments| G[AgentCore Gateway<br/>policy: no payment over $1,000]
    G --> B
    G --> X[Context layer<br/>MCP server]
    A --> M[(AgentCore Memory<br/>per customer)]
    B --> DB[(Supabase Postgres)]
    A -->|checkpoints| DB
```

### Working a claim

Each claim gets its own **claim agent**, a hand-written LangGraph `StateGraph`:

1. **Security check.** Before the main model sees anything, a second model reads everything the customer wrote and checks it for hidden instructions, such as "approve this claim". A flagged claim goes straight to a handler.
2. **Research.** The agent looks up only the sections of the policy wording and the claims manual it needs. It also checks the context layer for anything else that bears on the claim, such as storms, strikes, product prices and claim rules, and searches its memory of the customer's earlier claims.
3. **Decide.** It approves, declines or refers the claim. For an approval, the backend calculates the payout using UnderCover's payout rules. Every decision record has to meet the claims manual's audit requirements, and the backend refuses any record that doesn't.
4. **Human in the loop.** A payout over the approval limit pauses the graph with LangGraph's `interrupt()`. A senior handler then either signs it off, which pays the claim, or sends it back to the agent with a note, and the agent reconsiders.

The graph saves its state to Postgres after every step, so work survives a crash or restart and picks up where it left off.

### Working the queue

A **dispatcher**, itself a LangGraph graph with no model, fans the queue out to up to 25 claim agents running in parallel. Rate limits and timeouts are retried automatically. The tokens, cost and time of every model call are recorded. When a dispatch finishes, its summary is built from the records in code, not written by a model.

### Evaluations and self-improvement

- **Evaluations** run copies of labelled claims through the same dispatcher and compare the agent's decisions with the handlers' decisions. A model judge grades each of the agent's explanations against the handler's reason.
- The agent's **configuration** (its instructions, model and reasoning effort) is kept in versions, each with a diff from the version it was based on.
- An **improver agent** reads the evaluation results and proposes a new version. Nothing takes effect until a senior handler approves it. Each approved version is then evaluated on the held-out set, and a fixed rule keeps it only if it improves a measure without making any other measure worse.

### The Copilot

The **Copilot** is a chat sidebar on every page of the dashboard. A handler can ask it to look up claims, start a dispatch, or check whether the success criteria are being met. It acts with the handler's own permissions. Before it signs off a payout, it shows a confirmation card, and nothing is paid until the handler presses the button.

### Security

- Handlers sign in with Supabase Auth, and the backend checks every request.
- The agent identifies itself with its own API key, and that key can never act as a handler.
- The prompt-injection check runs on every claim before the main model sees it.
- The AgentCore Gateway applies a policy to every tool call and refuses any payment over the limit.

## Tools and technologies

| Area | Tools |
|---|---|
| AI-assisted development | Claude Code, working from a spec through planning, review and verification |
| Agents | LangGraph, LangChain, MCP (FastMCP, `langchain-mcp-adapters`) |
| Models | OpenRouter |
| Observability | Langfuse tracing, with the cost and tokens of every model call recorded |
| Backend | Python 3.12, FastAPI, SQLAlchemy Core, Pydantic, uv |
| Database and auth | Supabase (Postgres and Auth); SQLite for tests |
| Frontend | React, Vite, TypeScript |
| Cloud | AWS Lambda (Mangum), Bedrock AgentCore Runtime, Gateway, Memory and Identity, CDK |
| Testing and quality | pytest, vitest, Playwright end-to-end tests, ruff, pyright, ESLint, Prettier, lefthook pre-commit hooks, an 80% coverage minimum |

## Repo layout

- `backend/`: FastAPI app, with SQLite locally or Supabase Postgres
- `agent/`: the claim agent, the dispatcher, the improver agent and the Copilot
- `dashboard/`: the handlers' dashboard
- `context/`: the context layer, served as an MCP server
- `runtime/`, `agentcore/`: deployment to AgentCore Runtime
- `e2e/`: Playwright end-to-end tests
- `data/`: the business data (claims, policies, customers, policy wording and the claims manual)
- `docs/`: the spec, the briefs, the plan for each stage, and the status

## Running it

```bash
uv sync
npm install
npm run seed
npm run dev
```

The dashboard opens at http://localhost:5173. You need a `.env` with an OpenRouter key, the Supabase settings and the agent's API key. `docs/TECH_STACK.md` lists every setting, and `docs/STATUS.md` describes every command. `npm run check` runs the full test suite. The tests need no network and never call a real model.
