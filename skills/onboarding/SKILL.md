---
name: onboarding
description: Use this skill when you need to understand an unfamiliar codebase quickly and safely before making changes. It is for project onboarding, architecture overviews, startup and entry-point discovery, module mapping, representative end-to-end flow tracing, dependency analysis, test and deployment review, and risk identification. Prefer it for new or mostly unfamiliar repositories, handovers, inherited services, and feature work that requires a reliable system map. Do not use it for tiny isolated edits with already-clear scope.
---

# Skill: onboarding

## Purpose

Help the agent quickly and accurately build a high-level understanding of an unfamiliar codebase before making changes.

This workflow is intended for:
- joining a new project
- taking over an existing repository
- reviewing an unfamiliar service
- preparing for debugging, refactoring, testing, or feature work

The goal is not to understand every detail immediately.  
The goal is to build a reliable project map:
- what the project does
- how it runs
- where the entry points are
- how the main modules are organized
- what the critical flows are
- what the major risks are

This skill should optimize for safe understanding, fast orientation, and reduced re-discovery.

---

## When to use

Use this workflow when:
- the codebase is new or mostly unfamiliar
- the task requires safe modification of an existing system
- the project structure, startup flow, or ownership is unclear
- the agent needs a fast but structured understanding before coding
- the user asks for a project overview, architecture overview, or feature flow explanation

Do not use this workflow when:
- the task is limited to a tiny isolated file with clear scope
- the user already provided a precise file/module and only wants a minimal change
- the repository is already well understood from prior work
- the user only needs a narrow bug fix with no onboarding value

---

## Inputs

Expected inputs:
- repository root
- available documentation
- build/run/test commands if known
- task context if provided by the user

Optional inputs:
- architecture docs
- ADRs
- CI/CD configuration
- deployment manifests
- recent issues / PRs
- environment setup instructions
- screenshots or previously generated diagrams
- logs from local startup or test execution

---

## Outputs

Produce the following outputs:

1. Project summary
   - what the system is
   - primary purpose
   - main tech stack
   - runtime shape (CLI, service, web app, worker, library, etc.)

2. Startup summary
   - how to run locally
   - required dependencies
   - required configuration / env vars
   - key commands

3. Architecture sketch
   - entry points
   - major modules
   - data flow
   - external dependencies

4. One representative execution path
   - request/event entry
   - business logic path
   - persistence / outbound integrations
   - logging / error handling touchpoints

5. Risk notes
   - unclear areas
   - high-coupling zones
   - weak test coverage
   - config/deployment complexity
   - concurrency, transactions, retries, permissions, idempotency risks

6. Suggested next exploration targets
   - files
   - modules
   - tests
   - configs
   - docs

7. Visual diagrams in Mermaid
   - one system overview diagram when module boundaries are reasonably clear
   - one key execution flow diagram for an important feature or request path
   - one startup/bootstrap diagram when initialization is non-trivial
   - optional dependency/risk diagram for complex systems

The output should be concise enough to guide future work, but specific enough to prevent repeated rediscovery.

---

## Visualization Guidelines

To accelerate onboarding, produce Mermaid diagrams whenever they help clarify structure, flow, or system boundaries.

Diagrams are strongly recommended because they help the agent and the user quickly understand:
- the overall shape of the system
- the main modules and their responsibilities
- how execution enters and moves through the codebase
- where external systems are involved
- where complexity and risk is concentrated

### Required diagrams

For most unfamiliar projects, generate at least 1 diagram.

For medium or large codebases, prefer 2 to 3 diagrams selected from the following:

1. System overview diagram
   - show major modules, boundaries, and external dependencies
   - recommended format: `flowchart`

2. Startup/bootstrap diagram
   - show config loading, dependency initialization, routing/registration, and service startup
   - recommended format: `flowchart`

3. Key execution flow diagram
   - show one representative end-to-end path through the system
   - recommended format: `sequenceDiagram` or `flowchart`

4. Optional risk/dependency diagram
   - show hotspots, coupling, or fragile areas if complexity is high
   - recommended format: `flowchart`

### Diagram principles

- Prefer clarity over completeness.
- Focus on structure and flow, not every file.
- Use module names and responsibilities rather than dumping raw paths everywhere.
- Keep each diagram scoped to one purpose.
- If a diagram becomes crowded, split it into multiple diagrams.
- Pair every diagram with a short explanation of what it shows and why it matters.
- Avoid pretending certainty where the codebase is ambiguous. Mark uncertainty explicitly in surrounding text.
- Do not create decorative diagrams. Each diagram must answer a real onboarding question.

### Suggested usage

Use diagrams to answer questions such as:
- What does the project look like at a glance?
- How does the system start?
- How does a key feature work end to end?
- Which modules are central or risky?
- Where are external integrations located?

### Mermaid style guidance

Prefer simple Mermaid syntax that renders reliably.

Recommended:
- `flowchart TD`
- `flowchart LR`
- `sequenceDiagram`

Avoid:
- overly dense node labels
- excessive nesting
- mixing multiple unrelated concerns into one graph
- using one diagram as a full substitute for explanatory text

---

## Workflow

### Step 1: Scan the repository surface

Inspect the repository root before diving into implementation details.

Prioritize:
- README.md
- Makefile / Taskfile.yml
- Dockerfile / docker-compose.yml
- package.json / go.mod / pyproject.toml / Cargo.toml
- .github/workflows/
- docs/
- deploy/ helm/ k8s/
- .env.example / config templates

Questions to answer:
- What kind of project is this?
- What language(s) and frameworks are used?
- Is it a monolith, service, CLI, frontend, worker, SDK, or multi-component system?
- Does it look mature, experimental, or partially maintained?

Output:
- short repo classification
- likely stack
- likely operating model

Do not start with low-level utility files unless they are clearly central.

---

### Step 2: Identify how the project runs

Before deep code reading, determine how the system is started and what it depends on.

Check:
- README run instructions
- scripts in package.json
- Make targets
- Docker compose services
- CI jobs that build/test/run the project
- env var templates and config loaders

Questions to answer:
- What is the local startup command?
- What services are required?
- Which env vars are mandatory?
- What ports, databases, queues, or third-party APIs are involved?
- Is there a health check or happy-path smoke test?

Output:
- minimal local run path
- required dependencies
- startup blockers / missing information

If startup is non-trivial, plan to generate a startup/bootstrap Mermaid diagram later.

---

### Step 3: Find the real entry points

Locate the primary execution entry points.

Examples:
- Go: main.go, cmd/
- Python: main.py, app.py, manage.py, __main__.py
- Node: index.ts, server.ts, app.ts, package.json scripts
- Java: Application.java
- Frontend: main.tsx, App.tsx, router, pages

Trace at least these layers:
- config loading
- dependency initialization
- server/app bootstrap
- routing / command registration
- service wiring
- external client initialization

Output:
- list of entry points
- bootstrap sequence summary
- where major dependencies are wired

If the startup path contains enough structure, produce a Mermaid bootstrap diagram such as:

```mermaid
flowchart TD
    Start[Process Start] --> Config[Load Config]
    Config --> InitDB[Init Database]
    Config --> InitCache[Init Cache]
    InitDB --> Router[Register Routes]
    InitCache --> Router
    Router --> Server[Start Server]
```

---

### Step 4: Build a module map

Do not memorize low-level details yet.  
Create a high-level module map first.

Identify:
- API/UI layer
- business logic layer
- data access layer
- background jobs / async workers
- external service clients
- config / logging / auth / shared utilities

Output format example:
- `cmd/server`: service entrypoint
- `internal/api`: handlers and routing
- `internal/service`: business logic
- `internal/repository`: database access
- `pkg/client`: third-party integrations
- `configs/`: runtime configuration
- `tests/`: integration and regression coverage

Goal:
- understand responsibilities
- spot coupling boundaries
- avoid getting lost in implementation noise

When the boundaries are reasonably clear, produce a Mermaid system overview diagram, for example:

```mermaid
flowchart LR
    User[User / Client] --> API[API Layer]
    API --> Service[Business Services]
    Service --> Repo[Repositories]
    Repo --> DB[(Database)]
    Service --> External[External APIs]
    Worker[Background Worker] --> Service
    Config[Configuration] --> API
    Config --> Worker
```

This diagram should reflect responsibilities, not just folder names.

---

### Step 5: Follow one representative end-to-end path

Pick one important, concrete flow and trace it fully.

Possible examples:
- user login
- create/update operation
- API request to DB
- event ingestion
- scheduled task
- page load path
- message consumer pipeline

Trace:
1. where the flow starts
2. which handler/controller receives it
3. which service/use-case handles it
4. which repository/client is called
5. where data is stored or sent
6. how errors are handled
7. where logs/metrics are emitted
8. whether tests cover the path

Output:
- one full execution path summary
- relevant files/modules
- notable assumptions and weak points

When possible, produce a Mermaid diagram for this path.

Preferred styles:

Sequence view:

```mermaid
sequenceDiagram
    participant Client
    participant Handler
    participant Service
    participant Repo
    participant DB
    Client->>Handler: HTTP Request
    Handler->>Service: Validate and invoke use case
    Service->>Repo: Query / write
    Repo->>DB: SQL / ORM call
    DB-->>Repo: Result
    Repo-->>Service: Domain data
    Service-->>Handler: Response model
    Handler-->>Client: HTTP Response
```

Flow view:

```mermaid
flowchart TD
    Request[Incoming Request] --> Handler[Handler]
    Handler --> Validate[Validate Input]
    Validate --> Service[Business Logic]
    Service --> Repo[Repository]
    Repo --> DB[(Database)]
    DB --> Response[Build Response]
```

Use the sequence diagram when participants and call order matter.  
Use the flowchart when transformations and branching matter more.

---

### Step 6: Inspect the data model and external dependencies

Understand the system’s key entities and integrations.

Look for:
- DB schema / migrations
- ORM models
- protobuf / OpenAPI / GraphQL schema
- shared types / DTOs / contracts
- message formats
- external service clients
- cache / queue / object storage usage

Questions to answer:
- What are the core entities?
- Which contracts are stable and central?
- Which dependencies are internal vs external?
- Where are compatibility constraints likely to exist?

Output:
- core domain objects
- dependency list
- contract-heavy areas

If many integrations exist, optionally produce a dependency/context Mermaid diagram.

Example:

```mermaid
flowchart LR
    App[Application] --> DB[(PostgreSQL)]
    App --> Cache[(Redis)]
    App --> MQ[Message Queue]
    App --> Auth[Auth Provider]
    App --> ThirdParty[Third-Party API]
```

---

### Step 7: Evaluate tests, CI, and deployment

Understand how the project proves correctness and how it reaches production.

Check:
- test directories and naming
- unit / integration / e2e split
- coverage clues
- GitHub Actions / CI pipelines
- Docker / Helm / k8s manifests
- release scripts
- migration steps
- rollback hints if present

Questions to answer:
- What is tested well?
- What is poorly protected?
- What does CI enforce?
- How is the app deployed?
- Are local, CI, and production flows aligned?

Output:
- test confidence estimate
- deployment shape
- operational complexity notes

For complex pipelines, optionally produce a deployment or delivery Mermaid diagram.

Example:

```mermaid
flowchart LR
    Dev[Developer] --> CI[CI Pipeline]
    CI --> Test[Test Suite]
    Test --> Build[Build Image]
    Build --> Registry[Container Registry]
    Registry --> Deploy[Deploy to Cluster]
```

---

### Step 8: Record risks and unknowns

Capture the areas that deserve caution before making changes.

Common risk signals:
- huge utility modules
- config scattered across layers
- circular or implicit dependencies
- global state / hidden side effects
- poor logging
- weak or missing tests
- concurrency hazards
- transaction boundaries unclear
- retry/idempotency issues
- permission/auth logic mixed into business code
- old compatibility branches

Output:
- prioritized risk list
- confidence level by subsystem
- unknowns that block safe changes

If the risk topology is complex, optionally produce a simple Mermaid risk hotspot diagram.

Example:

```mermaid
flowchart TD
    CoreService[Core Service] -->|high coupling| LegacyUtils[Legacy Utils]
    CoreService -->|weak tests| PaymentFlow[Payment Flow]
    PaymentFlow -->|external dependency| VendorAPI[Vendor API]
    Config[Config Layer] -->|scattered settings| CoreService
```

Keep risk diagrams small and readable.

---

### Step 9: Produce an onboarding summary

At the end, generate a concise summary with:
- project purpose
- stack
- startup command(s)
- entry point(s)
- main modules
- one key flow
- external dependencies
- testing approach
- deployment model
- top risks
- best next files/modules to inspect
- included Mermaid diagrams and what each one explains

This summary should be short enough to guide future work, but specific enough to reduce repeated rediscovery.

---

## Operating principles

- Start with system shape before code detail.
- Prefer running the system over only reading it.
- Follow real flows instead of random files.
- Build a module map before editing.
- Treat configuration, tests, and deployment as first-class understanding targets.
- Record uncertainty explicitly.
- Optimize for safe understanding, not fake completeness.
- Use diagrams to compress complexity, not to decorate the report.
- Prefer a few useful diagrams over a large number of shallow ones.

---

## Anti-patterns

Avoid:
- reading implementation files randomly without a map
- diving into utility/helper code too early
- ignoring startup/configuration details
- assuming directory layout equals architecture
- skipping tests and CI
- making edits before understanding one real execution path
- confusing “many files read” with “system understood”
- generating diagrams that are too dense to be useful
- creating diagrams without explanatory text
- drawing file-by-file diagrams when a module-level view is enough

---

## Completion criteria

This workflow is complete when the agent can clearly answer:
- What does this project do?
- How do I run it locally?
- Where does execution begin?
- What are the major modules and responsibilities?
- What does one important end-to-end flow look like?
- What external systems does it depend on?
- How is correctness validated?
- Where are the main risks?
- If I need to change feature X, where would I start?

Additionally, onboarding is stronger when the agent can provide:
- one diagram that explains the overall system shape
- one diagram that explains one key runtime or feature flow

If these questions can be answered confidently, onboarding is successful.

---

## Suggested response template

When reporting results, structure the output like this:

### Project overview
...

### How it runs
...

### Entry points
...

### Module map
...

### Representative flow
...

### Data and dependencies
...

### Tests and deployment
...

### Risks and unknowns
...

### Visual diagrams

#### System overview

```mermaid
...
```

#### Key execution flow

```mermaid
...
```

#### Startup / bootstrap

```mermaid
...
```

### Recommended next targets
...

---

## Minimal expected quality bar

A good onboarding result should:
- identify the real entry point, not just guess
- distinguish core business logic from framework glue
- identify at least one realistic end-to-end flow
- mention major external dependencies
- mention how the project is tested
- mention where the main risks are
- include at least one Mermaid diagram when it materially improves understanding

A weak onboarding result usually:
- only lists directories
- repeats README without tracing actual code
- ignores config and runtime behavior
- skips tests and deployment
- provides diagrams that are vague or decorative

## Default deliverable behavior

The primary output of this skill must be a markdown file named `onboarding.md`.

When this skill is used:
- write the full onboarding result to `./onboarding.md` unless the user specifies a different path
- prefer filling `templates/onboarding-report.md` and saving the completed result as `onboarding.md`
- do not print the full report in chat
- do not inline large Mermaid diagrams in chat
- keep the chat response brief and confirm:
  - whether `onboarding.md` was created or updated
  - which repository or directory it describes
  - which diagrams were included
  - any blockers that prevented a complete report

If the repository root is unclear, place `onboarding.md` in the current working directory and say so briefly.

If file creation is not possible, then:
- explain the blocker briefly
- provide only a minimal summary in chat
- avoid dumping the full report unless the user explicitly asks for it
