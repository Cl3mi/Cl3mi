<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Clemens Huber, AI infrastructure and RAG engineer" src="assets/banner-light.svg" width="100%">
</picture>

Most AI projects end as a demo that nobody measures or maintains. I build individually programmed AI solutions for companies, from the first requirements workshop to a system running on their own hardware, measured from day one. Before that I was a full-stack web developer, which is why the prototypes come with tests, CI and deployment instead of a notebook.

**Available for AI prototype projects:** [huber-clemens@proton.me](mailto:huber-clemens@proton.me)

## How a project runs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lifecycle-dark.svg">
  <img alt="Five project steps for an individually programmed AI solution: requirements, planning, implementation, setup and rollout. Each step lists what I do and the business value (Mehrwert) the client gets, and a feedback arrow leads from rollout back to requirements for the next iteration." src="assets/lifecycle-light.svg" width="100%">
</picture>

Five steps, each ending in a concrete *Mehrwert* (business value). I support every step, whether as one project or individually.

## What a reliable AI system looks like

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.svg">
  <img alt="A production AI system: prepared data, selection of permitted context, the AI model as the smallest block, an independent verification step, and a decision that answers, refuses or hands over to a human. Measurement and operation feed back into the data and the search." src="assets/system-light.svg" width="100%">
</picture>

The model is one block of many. What makes a system dependable is everything around it:

- **Measure before you scale.** Success criteria up front, a golden set of reference questions, and quality tracked from day one.
- **Verify, don't trust.** An independent second check per claim; unsupported statements are corrected or refused.
- **Refuse rather than guess.** The quality gate is set by the cost of a wrong answer against the cost of asking a human.
- **Own the data.** Versions, validity and access rights are managed, and every data set has a named owner.

### Reference implementations

| Repository | Focus |
|---|---|
| [rag-arena](https://github.com/Cl3mi/rag-arena) | Measuring retrieval and answer quality across three pipelines |
| [agentic-rag-lab](https://github.com/Cl3mi/agentic-rag-lab) | Source-backed answers with access control; refuses instead of guessing |
| [rag-lab](https://github.com/Cl3mi/rag-lab) | Reproducible on-prem setup: one GPU server for ten isolated accounts |
| [huginn](https://github.com/Cl3mi/huginn) | Offline analysis of document collections |
| [sindri](https://github.com/Cl3mi/sindri) | Offline drawing analysis with a quality gate and human review |
| [labyrinth](https://github.com/Cl3mi/labyrinth) | Tests, CI and security scanning in a team project |

## Research

**Cyber Security Training 2.0: from theoretical learning to practical experience.**
Peer-reviewed at NWISEd 2025 ([CEUR Vol. 4076](https://ceur-ws.org/Vol-4076/short7.pdf)), with a 28-participant study. The training platform is open source: [hackshop](https://github.com/Cl3mi/hackshop).

## Stack

Python · TypeScript · Java · LangGraph · Ollama · vLLM · LiteLLM · n8n · PostgreSQL / pgvector · FAISS · SvelteKit · React · Docker · GitHub Actions
