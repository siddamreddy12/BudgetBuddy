# Functional requirement register

This is the canonical high-level register for Phases 0 and 2–7. Detailed Phase 1 requirements live only in [phase-1-dashboard.md](phase-1-dashboard.md). Every row derives from PRD §5 under the corresponding phase unless another section is named. IDs are stable; grouped capabilities will receive child IDs when their phase is specified. Do not treat this register as detailed future acceptance criteria.

| ID | Requirement | Business trace |
| --- | --- | --- |
| FR-P0-001 | Review terms, users, account privacy, journeys, screen sketches, conceptual data definitions and acceptance criteria before implementation; track research decisions | BR-006 |
| FR-P2-001 | Provide individual sign-in, sign-out and supported recovery | BR-004 |
| FR-P2-002 | Add, view, edit and delete income/expense records with multiple income sources, categories, payment methods and dates | BR-001 |
| FR-P2-003 | Filter history by month, date range and category; inspect category transactions (§7) | BR-001 |
| FR-P2-004 | Set monthly expense budgets and savings goals, including bike deadline/contribution planning | BR-002 |
| FR-P2-005 | Show totals, category spending, budget/goal progress and previous recorded-month comparison; label incomplete data | BR-001, BR-002 |
| FR-P2-006 | Enforce backend ownership for every record request | BR-004 |
| FR-P2-007 | Provide record export and deletion (§8); format and account-deletion scope require review | BR-005 |
| FR-P3-001 | Support one verified XLSX/CSV layout with browser preview and approved-field mapping | BR-001, BR-005 |
| FR-P3-002 | Permit category corrections, refund/transfer marking, exclusions and duplicate review | BR-001, BR-005 |
| FR-P3-003 | Validate minimized candidate records, require final batch confirmation, and make retries safe | BR-001, BR-005 |
| FR-P3-004 | Explain unsupported, malformed and oversized-file rejection | BR-005 |
| FR-P4-001 | Add manual autopay schedules; show expected bills, subscriptions and recurring income separately from posted expenses | BR-001 |
| FR-P4-002 | Detect likely recurrence with evidence; let users confirm/correct and mark active, paused or cancelled | BR-001, BR-005 |
| FR-P4-003 | Explain spending changes and next-month flexible-spending/goal-shortfall scenarios; optional consented OpenAI explanations | BR-002, BR-007 |
| FR-P4-004 | Record services such as mobile plans for later comparison | BR-003 |
| FR-P5-001 | Record product names and benefit usage, distinguishing unknown from unused | BR-003 |
| FR-P5-002 | Compare keeping/switching cards/accounts and mobile plans using spending, fees, balance requirements, caps, usage and included services | BR-003 |
| FR-P5-003 | Compare equivalent baskets, shows/seats and product variants; separate checkout costs from later rewards | BR-003 |
| FR-P5-004 | Start with manual terms; pilot dated-document RAG and read-only offer tools; cite terms and calculate eligibility in code | BR-003, BR-007 |
| FR-P5-005 | Accept purchase questions and product/service links; evaluate available minimum spends, caps, exclusions, expiry and fees | BR-003 |
| FR-P5-006 | Show source/freshness and unverifiable outcomes; request checkout figures if needed | BR-003 |
| FR-P6-001 | Accept principal, rate, fees, tenure and frequency; calculate EMI, repayment and interest | BR-003 |
| FR-P6-002 | Compare tenures/lenders and existing-loan continuation versus pre-closure using outstanding amount and applicable terms | BR-003 |
| FR-P6-003 | Show sourced or user-provided fees, lock-in and prepayment terms with last-checked dates | BR-003 |
| FR-P7-001 | Answer read-only questions on recorded totals, budgets, goals, recurring items and comparisons, using periods and figures | BR-001, BR-002, BR-003 |
| FR-P7-002 | Clarify ambiguous intent/incomplete records; preview and consent to limited summary; disable AI until configured; return calculated results on failure | BR-005, BR-007 |
| FR-P7-003 | Allow only approved ownership-checked read-only tools; keep user changes in direct app flows (§9; conflict tracked as OQ-002) | BR-004, BR-005 |

Supporting constraints: [business rules](business-rules.md), [quality requirements](non-functional-requirements.md), [privacy](../security/privacy-requirements.md), [security](../security/security-requirements.md), [AI guardrails](../ai/ai-guardrails.md).
