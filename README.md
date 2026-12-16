# Hi, I'm Clemens Huber

**I build AI prototypes for companies: RAG pipelines and AI infrastructure that run on your own hardware.**

Former full-stack web developer, now focused on getting AI from idea to a working, measured prototype.
Available for AI prototype projects: [huber-clemens@proton.me](mailto:huber-clemens@proton.me)

## What I do

- **RAG pipelines.** Hybrid retrieval, reranking, agents and an evaluation harness, so quality is measured instead of guessed.
  → [`rag-arena`](https://github.com/Cl3mi/rag-arena), [`agentic-rag-lab`](https://github.com/Cl3mi/agentic-rag-lab)
- **AI infrastructure.** Local and offline LLM stacks, GPU serving, isolated multi-user setups, data that stays on-premise.
  → [`rag-lab`](https://github.com/Cl3mi/rag-lab), [`huginn`](https://github.com/Cl3mi/huginn)
- **From prototype to production.** Tests, CI, architecture decision records and cloud delivery.
  → [`labyrinth`](https://github.com/Cl3mi/labyrinth), [`sindri`](https://github.com/Cl3mi/sindri)

## Featured projects

| Project | Problem | What I built |
|---|---|---|
| [**rag-arena**](https://github.com/Cl3mi/rag-arena) | "Add RAG to the website" hides many decisions, and failures are hard to tell apart | Three complete RAG pipelines over the same corpus, compared on retrieval and answer quality, with hallucinations and retrieval misses classified |
| [**agentic-rag-lab**](https://github.com/Cl3mi/agentic-rag-lab) | Companies need answers across PDFs, tables, mail and chat without sending data to the cloud | A local, agent-orchestrated RAG system: LangGraph agents, hybrid retrieval, role-based access, and a reflector that refuses instead of guessing. Evaluated on 61 questions in eight configurations |
| [**rag-lab**](https://github.com/Cl3mi/rag-lab) | Ten students need working RAG setups on a single GPU server | One server with ten isolated n8n accounts behind a LiteLLM gateway, with Ollama embeddings, pgvector and Docling, provisioned and checked by scripts |
| [**huginn**](https://github.com/Cl3mi/huginn) | You need to understand a document collection you cannot read | An offline, eight-phase pipeline that extracts structure, metadata and retrieval insights, on CPU or GPU |
| [**labyrinth**](https://github.com/Cl3mi/labyrinth) | A multi-module team project had to be shipped and operated like a real service | A Java multiplayer game (Spring Boot server, WebSocket) with CI, CodeQL, secret scanning and infrastructure as code |
| [**sindri**](https://github.com/Cl3mi/sindri) | Inspection sheets for engineering drawings are made by hand | An offline pipeline where a local vision-language model finds inspection characteristics, places balloons and exports Excel and PDF after human review. Tuned for precision over recall, with documented decisions and experiments |

## Research

**Cyber Security Training 2.0: from theoretical learning to practical experience.**
Peer-reviewed at NWISEd 2025 ([CEUR Vol. 4076](https://ceur-ws.org/Vol-4076/short7.pdf)), with a 28-participant study.
The training platform is open source: [`hackshop`](https://github.com/Cl3mi/hackshop).

## Stack

Python · TypeScript · Java · SvelteKit · LangGraph · Ollama · LiteLLM · n8n · PostgreSQL / pgvector · Docker · GitHub Actions

## Contact

[huber-clemens@proton.me](mailto:huber-clemens@proton.me)
