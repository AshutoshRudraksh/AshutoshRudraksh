# Hi, I'm Ashutosh Rudraksh

**Software Engineer @ Uber** · Ex-Meta Reality Labs · New York

I build **forward-deployed AI systems on production backends**: RAG/search, MCP tool use, agent evaluation gates, and the APIs that make them safe to ship.

[![Forward Deployed](https://img.shields.io/badge/Focus-Forward%20Deployed%20AI-111827?style=flat-square)](https://github.com/AshutoshRudraksh?tab=repositories)
[![Applied AI](https://img.shields.io/badge/Focus-Applied%20AI-2563eb?style=flat-square)](https://github.com/AshutoshRudraksh/reflex)
[![Backend](https://img.shields.io/badge/Focus-Backend%20Systems-0f766e?style=flat-square)](https://github.com/AshutoshRudraksh/trust-layer)
[![RAG MCP Evals](https://img.shields.io/badge/Work-RAG%20%C2%B7%20MCP%20%C2%B7%20Evals-7c3aed?style=flat-square)](https://github.com/AshutoshRudraksh/hybrid-search-reranker)

**Quick tour:** [Start here](#start-here) · [Featured work](#featured-work) · [How I work](#how-i-work) · [Role fit](#role-fit) · [Stack](#stack) · [Contact](#contact)

## Start here

| If you are hiring for... | Look at this first | Why it matters |
|---|---|---|
| **Forward Deployed Engineer** | [Reflex](https://github.com/AshutoshRudraksh/reflex) + [Pyx / Trust Layer](https://github.com/AshutoshRudraksh/trust-layer) | Customer-facing AI systems need contracts, gates, evidence, and human approval before action. |
| **AI Engineer** | [Hybrid Search Reranker](https://github.com/AshutoshRudraksh/hybrid-search-reranker) + [Research Agent](https://github.com/AshutoshRudraksh/research-agent) | Hybrid retrieval, reranking, LangGraph tool loops, and measured evals instead of vibes. |
| **Backend Engineer** | [Reflex](https://github.com/AshutoshRudraksh/reflex) + [Graph HITL Agent](https://github.com/AshutoshRudraksh/graph-hitl-agent) | Typed contracts, tiered routing, approval gates, and backend-agnostic decision flow. |
| **Product-minded builder** | [NAVAI](https://github.com/AshutoshRudraksh/NAVAIv02) | A real accessibility product: smartphone-only navigation for visually impaired users. |

## Featured work

> If a project here is useful to you, **star it** — the counts under each project are live, and stars are how other builders and hiring teams find the work.

### [Reflex](https://github.com/AshutoshRudraksh/reflex)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/reflex?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/reflex/stargazers) — decision runtime for AI agents

A backend-agnostic decision runtime: turn a repeated question into a typed contract, route it through a tiered cascade, learn from outcomes, and move trusted traffic to cheaper tiers.

**Signal:** agent infrastructure, typed contracts, evals, verification, cost routing.

### [Pyx / Trust Layer](https://github.com/AshutoshRudraksh/trust-layer)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/trust-layer?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/trust-layer/stargazers) — every lesson stands trial

A gate for agent memory: hidden-rubric grading by two judges, causal replay, a poison screen, human approval, and a bank of earned lessons served over MCP.

**Proof:** in the frozen eval, earned lessons scored **0.625** vs **0.4375** for no-memory / raw traces.

### [Hybrid Search Reranker](https://github.com/AshutoshRudraksh/hybrid-search-reranker)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/hybrid-search-reranker?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/hybrid-search-reranker/stargazers) — two-stage search and RAG engine

Dense vector search + BM25 lexical retrieval + Reciprocal Rank Fusion + cross-encoder reranking.

**Proof:** **84% Recall@5** and **0.7955 nDCG@5** on BEIR SciFact.

### [Research Agent](https://github.com/AshutoshRudraksh/research-agent)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/research-agent?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/research-agent/stargazers) — LangGraph tool-use loop

A two-node LangGraph loop where a local Ollama model (`qwen2.5:7b`) picks tools and LangGraph's ToolNode runs them.

**Signal:** agent orchestration, local models, tool calling, practical LLM systems.

### [NAVAI](https://github.com/AshutoshRudraksh/NAVAIv02)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/NAVAIv02?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/NAVAIv02/stargazers) — navigation AI for visually impaired users

Software-only navigation assistance for visually impaired users. Accessibility award-winning hack at HackOH/IO '24.

**Signal:** product sense, mobile AI, human-centered deployment.

### [Graph HITL Agent](https://github.com/AshutoshRudraksh/graph-hitl-agent)

[![Stars](https://img.shields.io/github/stars/AshutoshRudraksh/graph-hitl-agent?style=flat-square&label=%E2%AD%90%20stars)](https://github.com/AshutoshRudraksh/graph-hitl-agent/stargazers) — human approval for risky tool calls

A LangGraph demo of human-in-the-loop approval for risky agent actions.

**Signal:** the pattern FDE and platform teams need when agents stop chatting and start acting.

## How I work

```mermaid
flowchart LR
  A[User / customer intent] --> B[Typed contract]
  B --> C[Retrieve + tool use]
  C --> D{Eval + risk gate}
  D -->|safe| E[Execute]
  D -->|risky| F[Human approval]
  F --> E
  E --> G[Measured outcome]
  G --> H[Earn trust / route cheaper]
  H --> B
```

My rule is simple: **generation is cheap; verified action is the product.** If an agent can affect money, data, messages, or production systems, it needs evidence, gates, and a human path for the risky edge.

## Role fit

<details>
<summary><strong>Forward Deployed Engineering</strong> — click to expand</summary>

- I like the seam between customer reality and engineering: ambiguous problem, production constraints, fast prototype, measurable outcome.
- My projects are built around deployment questions: What can the agent do? What must it never do? What evidence proves it worked?
- Best examples: Reflex, Pyx / Trust Layer, NAVAI.

</details>

<details>
<summary><strong>Applied AI</strong> — click to expand</summary>

- RAG and semantic search: PostgreSQL + pgvector over 180K+ records at Uber; hybrid BM25/dense retrieval and reranking in open source.
- MCP and LLM tool use: MCP servers for tool orchestration across perception, evaluation, and testing pipelines at Meta Reality Labs.
- Agent systems: LangGraph loops, local-model tool use, eval gates, and memory admission control.

</details>

<details>
<summary><strong>Backend Systems</strong> — click to expand</summary>

- Production backend stack: Python, FastAPI, TypeScript, Java / Spring Boot, SQL.
- Systems tools: PostgreSQL, pgvector, Redis, Kafka, gRPC, Docker, Kubernetes, AWS.
- I care about contracts, observability, failure modes, and making AI features behave like real software.

</details>

## Stack

**Languages:** Python · TypeScript · Java · SQL

**AI / Agents:** LangGraph · LangChain · MCP · RAG · pgvector · PyTorch · Ollama

**Backend:** FastAPI · Node.js · Spring Boot · PostgreSQL · Redis · Kafka · gRPC

**Infra:** Docker · Kubernetes · AWS

## The Open Door

Most people send a connection request. I'd rather have a conversation.

[![Book a coffee chat](https://img.shields.io/badge/%E2%98%95%20Book%20a%20coffee%20chat-15%20minutes%2C%20one%20real%20problem-b45309?style=for-the-badge)](https://calendly.com/rudrakshashutosh)

Bring one of these:

- a gnarly agent failure you can't explain
- a search or RAG system that lies to you politely
- a role where the work above sounds useful

No pitch decks. Fifteen minutes, both of us leave smarter.

## Contact

[LinkedIn](https://www.linkedin.com/in/ashutosh1100) · rudrakshashutosh@gmail.com

If you are building AI systems that have to work in the real world, I am interested.
