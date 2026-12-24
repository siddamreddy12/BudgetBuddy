# Data flows and trust boundaries

Status: conceptual proposals implementing the [PRD](../product/PRD.md); no API or storage schemas. The [Phase 1 journey](../requirements/phase-1-dashboard.md) defines the prototype interaction. Controls are canonical in [privacy](../security/privacy-requirements.md), [security](../security/security-requirements.md) and [AI guardrails](../ai/ai-guardrails.md).

## Statement import — Phase 3

```mermaid
flowchart TD
  FILE[Local XLSX or CSV] --> CHECK[Browser checks layout and limits]
  CHECK -->|Unsupported or unsafe| ERR[Clear local error]
  CHECK --> PARSE[Parse without executing formulas, macros or links]
  PARSE --> FILTER[Allowlist fields and remove identifiers locally]
  FILTER --> PREVIEW[User corrects, excludes and marks rows]
  PREVIEW --> CAND[Minimized candidate records only]
  CAND --> VALID[Authenticated backend validation and duplicate check]
  VALID --> REVIEW[Browser shows matches and final batch]
  REVIEW --> CONFIRM{Explicit user confirmation}
  CONFIRM -->|Yes| SAVE[Ownership-checked retry-safe save]
  CONFIRM -->|No| HOLD[Do not save]
  SAVE --> RESULT[Batch result and refreshed dashboard]
```

The original file stays on the device; neither the backend, AI provider nor analytics receives it. Candidate submission for duplicate checking precedes final save confirmation and must be clearly communicated in the preview. Candidate retention and retry/partial-failure semantics require OQ-010/OQ-011; do not imply temporary candidates are already approved permanent records. Local field minimization is followed by server-side validation, not trusted blindly.

## Financial data

```mermaid
flowchart LR
  FIX[Fictional fixtures: Phase 1] --> CALC[Exact deterministic calculations]
  MAN[Manual records: Phase 2] --> AUTH[Identity and ownership validation]
  IMP[Confirmed minimized imports: Phase 3] --> AUTH
  AUTH --> DB[(User-owned records)]
  DB --> CALC
  CALC --> PERIOD[Period totals and category amounts]
  PERIOD --> VIEW[Dashboard / budgets / goals as phase permits]
  EXPECT[Expected recurring schedules: Phase 4] --> SEPARATE[Separate estimates view]
```

The calculation boundary applies RULE-001–015 from [business rules](../requirements/business-rules.md). The user chooses a financial period; transactions use their financial dates. Phase 1 has no database requirement. Expected schedules remain separate from posted totals.

## Future AI integration

```mermaid
flowchart TD
  ASK[User requests explanation] --> SETTINGS{Provider and sharing enabled?}
  SETTINGS -->|No| BASE[Deterministic result / configuration guidance]
  SETTINGS -->|Yes| DOMAIN[Authenticated ownership-checked domain reads]
  DOMAIN --> SUMMARY[Minimized exact summary and period]
  SUMMARY --> PREVIEW[Show exact external summary]
  PREVIEW --> CONSENT{Consent for this sharing flow}
  CONSENT -->|No| BASE
  CONSENT -->|Yes| ADAPTER[Server-side provider adapter]
  DOC[Approved dated documents: Phase 5] --> RET[Retrieve relevant terms as untrusted data]
  RET --> ADAPTER
  ADAPTER --> PROVIDER[External model]
  PROVIDER --> CHECK[Validate structured response and grounding]
  CHECK -->|Valid| SHOW[Explanation with figures and sources]
  CHECK -->|Invalid or unavailable| BASE
  PROVIDER -->|Proposed read-tool request: Phase 7| TOOL[Allowlist, validate arguments, check ownership]
  TOOL --> DOMAIN
```

The loop is bounded in the proposed design (limits TBD). A tool result that expands externally shared personal information must pass summary/consent checks again; prior consent is not permission to disclose arbitrary new data. External documents cannot change system instructions or authorize tools. Retrieved terms and model output are not financial truth; application logic determines costs and eligibility. OQ-012 defines permitted summary fields, provider settings and consent lifetime.
