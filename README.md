<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Clemens Huber, AI infrastructure and RAG engineer" src="assets/banner-light.svg" width="100%">
</picture>

I build AI prototypes for companies, on their own hardware. Before that I was a full-stack web developer, which is why the prototypes come with tests, CI and deployment instead of a notebook.

**Available for AI prototype projects:** [huber-clemens@proton.me](mailto:huber-clemens@proton.me)

## How I build an on-prem RAG system

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Reference architecture: sources are parsed, embedded and indexed; retrieval uses fusion and reranking; an agent generates a draft; a reflector accepts it, sends the query back to retrieval up to three times, or refuses; an evaluation stage scores answers and tunes ingestion and retrieval." src="assets/architecture-light.svg" width="100%">
</picture>

Three mechanisms matter more than the model: a **reflector** that retries retrieval or refuses instead of guessing, an **evaluation loop** that tunes chunking, `k` and reranking against measured scores, and **access rules** applied at retrieval time. Each stage is tagged with the repository where I built it.

| Stage | What it does | Repository |
|---|---|---|
| Evaluate | Retrieval and answer quality, hallucinations separated from retrieval misses | [rag-arena](https://github.com/Cl3mi/rag-arena) |
| Retrieve, agents, reflector | Hybrid retrieval, role-based access, LangGraph agents | [agentic-rag-lab](https://github.com/Cl3mi/agentic-rag-lab) |
| Serve | LiteLLM gateway, Ollama, one GPU server for ten isolated accounts | [rag-lab](https://github.com/Cl3mi/rag-lab) |
| Ingest | Offline, eight-phase analysis of document collections | [huginn](https://github.com/Cl3mi/huginn) |
| Vision | Local vision-language model with human review for engineering drawings | [sindri](https://github.com/Cl3mi/sindri) |
| Deliver | CI, CodeQL, secret scanning, cloud delivery | [labyrinth](https://github.com/Cl3mi/labyrinth) |

## Evidence

| Repository | What you can check |
|---|---|
| [sindri](https://github.com/Cl3mi/sindri) | 1,190+ commits, 15 architecture decision records, an experiment log with control runs |
| [rag-arena](https://github.com/Cl3mi/rag-arena) | 77 unit tests, type checking and CI |
| [agentic-rag-lab](https://github.com/Cl3mi/agentic-rag-lab) | 61 evaluation questions across 8 pipeline configurations, CI |
| [rag-lab](https://github.com/Cl3mi/rag-lab) | Full test suite in CI, 10 isolated accounts on one GPU |
| [labyrinth](https://github.com/Cl3mi/labyrinth) | Team project with CI, CodeQL, gitleaks and Trivy |

## Research

**Cyber Security Training 2.0: from theoretical learning to practical experience.**
Peer-reviewed at NWISEd 2025 ([CEUR Vol. 4076](https://ceur-ws.org/Vol-4076/short7.pdf)), with a 28-participant study. The training platform is open source: [hackshop](https://github.com/Cl3mi/hackshop).

## Stack

Python · TypeScript · Java · LangGraph · Ollama · vLLM · LiteLLM · n8n · PostgreSQL / pgvector · FAISS · SvelteKit · React · Docker · GitHub Actions
