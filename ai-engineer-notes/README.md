# AI Engineer Notes

Beginner-friendly notes on building applications with large language models (LLMs), in simple English. There are 32 lessons, from the first API call to agents, deployment and security. Each one has explanations, examples, common mistakes, interview questions with answers, and practice tasks.

## How to use these notes

1. Read the lessons in order. Later ones build on earlier ones.
2. Type out the "Full example" yourself instead of copying it. The code is in Python, and API keys go in a `.env` file that is never committed.
3. Before an interview, read only "Quick revision" and "Interview questions" in each file. [Lesson 28](28-ai-concepts-revision.md) is a revision sheet for the main concepts.

Model names, prices and free plans were checked in January 2027. They change often, so check the linked documentation before you rely on them.

## Part 1: LLM basics

| # | Lesson |
|---|---|
| 01 | [Intro and setup](01-intro-and-setup.md) |
| 02 | [Your first LLM call](02-first-llm-call.md) |
| 03 | [System role and temperature](03-system-role-and-temperature.md) |
| 04 | [Tokens explained](04-tokens-explained.md) |
| 05 | [JSON output and Pydantic](05-json-and-pydantic.md) |

## Part 2: Prompting

| # | Lesson |
|---|---|
| 06 | [Prompt engineering](06-prompt-engineering.md) |
| 07 | [ReAct and intro to agents](07-react-and-intro-to-agents.md) |
| 08 | [Prompt chaining](08-prompt-chaining.md) |
| 09 | [Streaming](09-streaming.md) |

## Part 3: RAG (answering from your own documents)

| # | Lesson |
|---|---|
| 10 | [What is RAG](10-what-is-rag.md) |
| 11 | [Embeddings without maths](11-embeddings.md) |
| 12 | [Your first RAG system](12-first-rag-system.md) |
| 13 | [Qdrant vector database](13-qdrant-vector-database.md) |
| 14 | [Multi-tenant RAG](14-multi-tenant-rag.md) |
| 15 | [Chunking strategies](15-chunking-strategies.md) |
| 16 | [RAG evaluation](16-rag-evaluation.md) |

## Part 4: Agents and LangGraph

| # | Lesson |
|---|---|
| 17 | [Why LLMs fail at maths](17-why-llms-fail-at-maths.md) |
| 18 | [Your first AI agent](18-first-ai-agent.md) |
| 19 | [ARC-AGI-3 and reading benchmarks](19-arc-agi-3-and-benchmarks.md) |
| 20 | [LangGraph basics](20-langgraph-basics.md) |
| 21 | [LangGraph implementation](21-langgraph-implementation.md) |

## Part 5: Multi-agent systems and MCP

| # | Lesson |
|---|---|
| 22 | [Multi-agent systems](22-multi-agent-systems.md) |
| 23 | [Build a multi-agent system](23-build-multi-agent-system.md) |
| 24 | [Agent evaluation](24-agent-evaluation.md) |
| 25 | [What is MCP](25-what-is-mcp.md) |
| 26 | [Build an MCP server](26-build-mcp-server.md) |

## Part 6: Production, security and multimodal

| # | Lesson |
|---|---|
| 27 | [Evaluation, observability and guardrails](27-eval-observability-guardrails.md) |
| 28 | [AI concepts revision](28-ai-concepts-revision.md) |
| 29 | [Evaluation, observability and guardrails: practical](29-eval-observability-guardrails-practical.md) |
| 30 | [Deployment](30-deployment.md) |
| 31 | [AI security: red vs blue](31-ai-security-red-vs-blue.md) |
| 32 | [Multimodal AI](32-multimodal-ai.md) |
