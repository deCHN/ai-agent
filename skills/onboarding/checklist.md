# onboarding checklist

## Before deep reading
- [ ] Confirm the repository root and project scope.
- [ ] Read `README.md` or equivalent top-level documentation.
- [ ] Identify the primary language(s), framework(s), and package manager(s).
- [ ] Classify the project shape: service, CLI, web app, worker, library, monolith, or multi-component system.
- [ ] Check whether there are architecture docs, ADRs, or deployment notes.

## Repository surface scan
- [ ] Review root files such as `README.md`, `Makefile`, `Taskfile.yml`, `Dockerfile`, `docker-compose.yml`, `.env.example`, and dependency manifests.
- [ ] Review CI configuration such as `.github/workflows/`.
- [ ] Review operational directories such as `docs/`, `deploy/`, `helm/`, `k8s/`, `scripts/`, or `configs/`.
- [ ] Note whether the repository appears mature, experimental, partially maintained, or legacy-heavy.

## Runtime and startup
- [ ] Identify the main local startup command.
- [ ] Identify required services such as database, cache, queue, object storage, or third-party APIs.
- [ ] Identify mandatory environment variables and config sources.
- [ ] Identify ports, health checks, smoke tests, or seed data requirements.
- [ ] Note startup blockers, missing instructions, or undocumented dependencies.

## Entry points and bootstrap
- [ ] Locate the real runtime entry point(s).
- [ ] Trace config loading.
- [ ] Trace dependency initialization.
- [ ] Trace route registration, command registration, or app bootstrap.
- [ ] Identify where external clients are created and wired.
- [ ] Decide whether a startup/bootstrap Mermaid diagram is useful.

## Module map
- [ ] Identify the API or UI layer.
- [ ] Identify the business logic layer.
- [ ] Identify the data access layer.
- [ ] Identify workers, schedulers, consumers, or async jobs.
- [ ] Identify auth, config, logging, shared utils, and third-party integration modules.
- [ ] Create a high-level module map.
- [ ] Decide whether a system overview Mermaid diagram is useful.

## Representative flow
- [ ] Choose one important end-to-end flow.
- [ ] Trace where the flow starts.
- [ ] Trace which handler/controller receives it.
- [ ] Trace which service/use-case handles it.
- [ ] Trace which repository/client is called.
- [ ] Trace where data is stored or sent.
- [ ] Trace error handling, logging, and metrics touchpoints.
- [ ] Check whether tests cover this path.
- [ ] Create a Mermaid execution flow diagram when it improves understanding.

## Data model and dependencies
- [ ] Identify core entities and major contracts.
- [ ] Review DB schema, migrations, ORM models, API specs, message formats, or shared DTOs.
- [ ] Identify internal vs external dependencies.
- [ ] Identify compatibility-sensitive areas.
- [ ] Optionally create a dependency/context Mermaid diagram.

## Tests, CI, and deployment
- [ ] Review unit, integration, and end-to-end tests.
- [ ] Review CI quality gates and required checks.
- [ ] Review build, packaging, and deployment flow.
- [ ] Review migration and rollback clues if present.
- [ ] Estimate test confidence and operational complexity.
- [ ] Optionally create a deployment Mermaid diagram.

## Risks and unknowns
- [ ] Note high-coupling areas.
- [ ] Note weak or missing test coverage.
- [ ] Note scattered configuration or hidden side effects.
- [ ] Note concurrency, transaction, retry, permission, or idempotency risks.
- [ ] Note legacy compatibility branches or unclear ownership.
- [ ] Record unknowns that block safe changes.
- [ ] Optionally create a small risk hotspot Mermaid diagram.

## Final onboarding output
- [ ] Summarize project purpose and runtime shape.
- [ ] Summarize stack and startup path.
- [ ] Summarize entry points and major modules.
- [ ] Summarize one representative flow.
- [ ] Summarize data model and external dependencies.
- [ ] Summarize testing and deployment approach.
- [ ] Summarize top risks and unknowns.
- [ ] List best next files or modules to inspect.
- [ ] Include Mermaid diagrams when they materially improve understanding.
- [ ] Ensure the result is concise, specific, and reusable for later work.
