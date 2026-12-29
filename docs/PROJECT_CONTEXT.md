# Project context

**Phase 00 — Foundation** · Updated 30 December 2026

The repository contains documentation only. The team has defined the first
milestone, selected a proposed stack and recorded the working rules. No API,
database schema or cloud integration has been implemented.

## Where to resume

1. Propose a learning tracker in `docs/LEARNING_PROGRESS.md` for approval.
   Record topics discussed separately from skills demonstrated in practice.
2. Review Azure eligibility and costs before choosing a region or model.
   The trial screenshot showed an expiry date of 25 January 2027. Recheck
   the remaining credit in the portal before planning any spending.
3. Plan local Python setup and exclude `.env` from Git before storing secrets.
4. After Phase 01 approval, start with a local FastAPI health endpoint and
   trace one request from the client to the Python function and back.

## First milestone

Upload one synthetic text-based PDF and ask a question. Check that the answer
cites the correct page and passage. Ask a second question whose answer is
absent and verify that the system reports insufficient evidence.

## Architecture decisions

- **Python** — Use small functions with explicit inputs and outputs. Discuss
  classes when a framework requires them or they solve a specific problem.
- **Local workload** — Run FastAPI and PDF text extraction locally. Limited
  laptop storage rules out downloading local language and embedding models.
- **Storage** — Keep PDF files in Azure Blob Storage and metadata in PostgreSQL.
  Azure hosting for PostgreSQL depends on the subscription allowance.
- **Retrieval** — Preserve page numbers during extraction. Plan to use Azure
  AI Search for keyword and vector retrieval and Azure OpenAI for embeddings
  and answers, subject to model access. Defer pgvector to avoid duplication.
- **Later work** — Evaluate basic retrieval before adding LangChain, LangGraph
  or MCP. Introduce Azure Queue Storage when processing needs a background worker.

The user performs Azure portal actions. Explain each step and its potential
cost first. Discuss one file at a time and obtain approval before writing.

See the [project overview](../README.md) and [working rules](../AGENTS.md).
