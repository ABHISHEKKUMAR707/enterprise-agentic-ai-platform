# Enterprise Agentic Document Intelligence Platform

**Phase 00 — Planning and documentation.** There is no runnable application yet.

Finding an answer in a long PDF can take time. Checking the answer means
finding the exact passage again. This project aims to let users ask questions
about their documents and verify each answer against the original page.

## First milestone

Start with one text-based PDF and one question. For example, a user could ask
how much notice a sample agreement requires before cancellation.

1. Upload and validate the PDF through a FastAPI endpoint.
2. Store the file and track its processing status.
3. Extract the text and preserve page numbers when splitting it into passages.
4. Retrieve relevant passages and use them to generate an answer. This approach
   is called retrieval-augmented generation (RAG).
5. Cite the supporting page and passage. If the agreement gives no notice
   period, say that the document does not provide enough information.

We will test both cases with a sample PDF and check each citation against
the original text.

## Learning goals

- Trace an upload from the HTTP request through Python functions to storage.
- Understand retrieval and measure answer quality before adding agent workflows.
- Learn to debug failures, protect document access and track cloud costs.

## Proposed technology stack

| Component | Planned role |
| --- | --- |
| Python and FastAPI | Run the API locally using small functions |
| PostgreSQL | Track document metadata and processing status |
| Azure Blob Storage | Store original PDFs |
| PyMuPDF | Extract text page by page |
| Azure AI Search | Find passages by keyword and semantic similarity |
| Azure OpenAI | Generate embeddings and answers using hosted models |

Azure Database for PostgreSQL is the preferred database host if the subscription
qualifies. We will check service availability, model access and costs before
provisioning resources.

## Development roadmap

| Phase | Planned work |
| --- | --- |
| 00 — Foundation | Define the project, working rules and learning plan |
| 01 — Basic application | Build the API, PDF upload and storage |
| 02 — AI application | Add RAG, citations, evaluation and OCR for scanned PDFs |
| 03 — Agent workflows | Explore LangChain, LangGraph and Model Context Protocol (MCP) |
| 04 — Scaling | Move long tasks to workers using Azure Queue Storage |
| 05 — Cloud deployment | Deploy the API and workers and review operating costs |
| 06 — Production readiness | Expand security tests, monitoring, CI/CD and failure recovery |

Testing and security checks start with the first feature. Individual Azure
experiments can begin before the full application is deployed.

## Setup

No installation or Azure credentials are needed to review this repository.
Setup and run commands will be added once the first API is implemented and
tested. Keep real credentials out of version control.

See [AGENTS.md](AGENTS.md) for the coding and review workflow.
