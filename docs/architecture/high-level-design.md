# High-level design

Status: proposals for review. The repository currently contains documentation only; none of the components below exists yet. The PRD §10 proposes React/TypeScript, Java/Spring Boot, PostgreSQL and optional server-side OpenAI. The task additionally asks to consider Spring Security, Docker, CI/CD and observability; these remain proposals, not installed technology or finalized contracts.

## System context

```mermaid
flowchart LR
  U[Individual user] --> BB[BudgetBuddy]
  F[Statement on user device] --> B[Browser-only parser: Phase 3]
  B -->|Confirmed minimized records| BB
  BB -->|Consented summary: Phase 4 onward| AI[External OpenAI provider]
  S[Verified terms or user-provided sources: Phase 5 onward] --> BB
```

## Component boundaries

```mermaid
flowchart TB
  subgraph Device[User device]
    WEB[React and TypeScript web: Phase 1]
    PARSE[Browser parser and preview: Phase 3]
    PARSE --> WEB
  end
  WEB -->|Selected month / later authenticated requests| API[Spring Boot API: Phase 1]
  API --> CALC[Deterministic financial logic: Phase 1]
  API --> SAMPLE[Fictional fixtures: Phase 1]
  API --> AUTH[Spring Security: proposed Phase 2]
  API --> DB[(Private PostgreSQL: Phase 2)]
  API --> GATE[Consent and minimization gate: Phase 4]
  GATE --> MODEL[OpenAI adapter: Phase 4]
  API --> RET[Retrieval and read-only tools: Phase 5 onward]
```

P-ARCH-001: Begin with a single repository and two applications, a web client and one modular backend. Keep calculation, records and later AI responsibilities separable within the backend; separate services would add deployment overhead before they have demonstrated value.

P-ARCH-002: In Phase 1 return fictional fixtures from the API and compute authoritative totals in deterministic backend logic. The browser renders returned figures and chart values. No PostgreSQL, identity provider or model connection is needed for this local slice. API details and internal models are deferred to reviewed Phase 1 design.

P-ARCH-003: Phase 2 adds private PostgreSQL persistence and Spring Security for backend enforcement. Identity provisioning, session design and recovery remain OQ-007. Client-supplied identity never establishes ownership. Do not choose a password-storage or token design in this document.

P-ARCH-004: Phase 3 isolates parsing/preview on the device; the backend exposes only minimized-record workflows, never raw-statement upload. A parser choice needs compatibility and hostile-file handling research. See [data flows](data-flow.md).

P-ARCH-005: Phase 4 adds a server-side provider adapter behind consent and minimization. Phase 5 can add a small retrieval module; vector storage technology is not selected. Phase 7 tools reuse ownership-checked domain operations. A full agent platform or dedicated vector service is not assumed necessary.

## Deployment proposal

```mermaid
flowchart LR
  DEV[Reviewed repository change] --> CI[CI: checks and build]
  CI --> ART[Versioned artifacts / optional Docker images]
  ART --> LOCAL[Phase 1 local execution]
  ART --> STAGE[Phase 2 fictional-data staging]
  STAGE --> GATE[Release review and rollback readiness]
  GATE --> WEB[Private-use cloud web over HTTPS]
  GATE --> API[Cloud API over HTTPS]
  WEB --> API
  API --> DB[(Private managed PostgreSQL)]
  DB --> BACKUP[Encrypted backups]
  API --> OBS[Filtered operational monitoring]
  SECRET[Managed secrets] --> API
```

Docker is a proposed reproducibility option, not a Phase 1 prerequisite. Cloud provider, region, operating budget and packaging are undecided. Propose CI checks for relevant unit/integration/UI checks and documentation integrity, followed by controlled staging and release. Propose monitoring error rate, request latency, job outcomes and model availability using identifiers that do not reveal financial contents. No statement payloads or raw prompts enter telemetry. Alert thresholds, retention, backup frequency, recovery objectives and rollback mechanics require review before real data.

[Decision log](../decisions/decision-log.md) records proposal status. [Security](../security/security-requirements.md) owns controls; this document assigns responsibilities without defining schemas, endpoints or infrastructure.
