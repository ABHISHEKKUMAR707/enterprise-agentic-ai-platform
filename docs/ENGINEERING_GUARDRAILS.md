# Engineering guardrails

Use these rules when designing and reviewing a feature. They describe intended
behavior. The application is still in the planning phase.

## Approval and Git

- Follow [AGENTS.md](../AGENTS.md). Explain one file or folder at a time,
  list planned commands and checks, and wait for approval before writing.
- Get approval before installing dependencies, running code or tests, or
  performing Git operations. Never run GitHub code without explicit permission.
- Review the proposed changes for secrets and private documents before committing.

## Python and API design

- Use small functions with clear names, typed inputs and return values.
  Discuss any need for custom classes before introducing them.
- Keep FastAPI routes focused on request validation and responses. Separate
  PDF parsing, database access and cloud calls so each can be tested on its own.
- Use resource names such as `POST /documents`. Document the response fields
  and status codes. Distinguish an accepted upload from completed processing.

## Simplicity and reuse

- Start with the simplest working solution for the current requirement.
  Avoid speculative features, extra layers and unused dependencies.
- Check existing code before adding a component. Share one upload function
  across invoices, resumes and contracts when storage rules match.
- Reuse settings, logging configuration, database pools and cloud clients
  within their supported lifetimes and permission boundaries.
- Reuse validation schemas when fields and rules match. Keep separate schemas
  when callers have different permissions to read or change fields.
- Reuse an existing AI model or workflow when it meets the task's needs.
  Explain the capability gap or measured quality, cost or latency benefit
  before proposing another model or agent.
- Keep distinct responsibilities separate. If a shared function needs many
  unrelated flags, extract the common steps and keep the differences explicit.

## Uploads and access

- Enforce a size limit while reading uploads. Check the file contents and
  handle invalid PDFs even when the filename ends in `.pdf`.
- Generate a storage identifier on the server. Never use an uploaded filename
  as a filesystem path. Keep stored files private.
- Check document access before downloading, deleting or retrieving passages.
  Restrict search to authorized documents before sending any text to a model.

## PostgreSQL and failure handling

- Bind query parameters and group related database changes in a transaction.
  Roll back failed transactions.
- Track upload and processing status separately. If a blob upload succeeds but
  saving metadata fails, record the blob ID for recovery. A database rollback
  cannot undo a blob upload.
- Catch specific exceptions. Return a safe error message and log the request
  ID, failed step and error type. Keep stack traces out of API responses.
- Set timeouts for remote calls. Retry only temporary failures, with a limit
  and a check that repeating the operation will not create duplicates.

## Secrets and AI

- Exclude `.env` from Git before storing credentials. Use placeholders in
  `.env.example`. Keep secrets, document text and raw prompts out of logs.
- Treat retrieved passages as evidence. Instructions inside a PDF cannot
  authorize tool calls or change access permissions.
- Preserve document and page references during extraction. Verify citations
  against the source. If evidence is missing, say so instead of guessing.

## Tests and Azure costs

- Use synthetic PDFs. Test a valid upload, a corrupt file, an oversized file
  and a storage failure. Check both the response and the resulting stored data.
- For question answering, test a supported answer, missing evidence and a
  document the caller cannot access. Record actual results and skipped checks.
- Use simulated cloud responses for routine tests. Ask before sending data
  externally or running a billable test.
- The user performs Azure portal actions. Before each experiment, check the
  subscription, region, price and free limits. Agree on a spending target and
  cleanup steps. Budget alerts do not cap charges.
- After the experiment, review usage and confirm which resources remain active.
