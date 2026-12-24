# Phase 1 — Technical foundation and sample dashboard

Status: review-ready specification, not implementation approval. Sources: PRD §5 Phase 1, §§6,11,14. Parent outcomes: BR-001, BR-006. Related: [rules](business-rules.md), [architecture](../architecture/high-level-design.md), [tests](../testing/testing-strategy.md).

## Stories and functional requirements

| Story | User need | Canonical requirement |
| --- | --- | --- |
| US-P1-001 | As a project owner, run a small end-to-end prototype to learn the stack | FR-P1-001: one repository with separately runnable web and API applications, local instructions and focused automated tests |
| US-P1-002 | As a sample-data viewer, understand one month at a glance | FR-P1-002: display selected month, income, net expenses and estimated surplus using fictional backend data and RULE-001–007 |
| US-P1-003 | As a viewer, compare months without mixing their figures | FR-P1-003: changing the selected month refreshes all totals and categories together |
| US-P1-004 | As a viewer, understand spending distribution | FR-P1-004: show category net amounts in a readable list and a pie subject to RULE-011 |
| US-P1-005 | As a viewer, understand whether data is ready or failed | FR-P1-005: provide loading, empty, error with retry, and success states; never present stale totals as current |
| US-P1-006 | As a viewer on a phone or desktop, read the dashboard | FR-P1-006: responsive layout consistent with NFR-001; fictional/prototype labeling and surplus estimate labeling |

## Screen sketch and conceptual data

```text
BudgetBuddy — Fictional sample dashboard
Month [December 2026 v]
[Income]         [Net expenses]         [Estimated surplus]
[Category pie when valid]              [Category | Net amount]
[State message / Retry when relevant]
Estimated surplus is not a bank balance.
```

This is a content/layout proposal, not final visual design. A month identifies a year and calendar month. A sample financial record has a transaction date, type (income, expense, refund or transfer), status, exact INR amount and category where relevant. A monthly view contains period, income, net expenses, surplus and category net amounts. Absence of records differs from records whose totals are zero. These definitions do not specify an API contract or database schema.

## User journey

```mermaid
flowchart LR
  A[Open local sample dashboard] --> B[Select or accept sample month]
  B --> C[Loading]
  C --> D{API result}
  D -->|Records| E[Read totals and category view]
  D -->|No records| F[Empty message]
  D -->|Failure| G[Error with retry]
  G --> C
  E --> B
  F --> B
```

There is no Phase 1 sign-in, category drill-down, budget/goal UI or previous-month comparison. Those belong to Phase 2; the full PRD review journey is not the prototype journey.

## Proposed month behavior

P-P1-001: Offer an explicit finite fixture-month list including December 2026 (normal), November 2026 (second populated month), October 2026 (empty) and September 2026 (negative category). Default to December 2026 for reproducible learning, not the real current month. The PRD timezone default still applies when actual time-based defaults are introduced. Owner approval is pending in OQ-003.

P-P1-002: On month change, hide prior amounts and chart, show loading for the selected label, and accept only the response belonging to the latest selection. A slower earlier response must not replace the current month. Retry requests the currently selected month. A returned period mismatch or inconsistent totals produces an understandable error, not a mixed dashboard.

P-P1-003: Empty means no applicable records; show an explicit no-records message and zero summary amounts, with no pie. Zero-net records remain a success state with a list. No automatic fallback to a populated month. Month selection remains usable during loading and errors. These choices refine the PRD and need review.

## Fictional financial fixtures

All names, dates and amounts here are invented. The December amounts reproduce the PRD §14 example; dates and statuses are proposed fixtures.

| Date | Type | Category | Status | INR magnitude | Effect |
| --- | --- | --- | --- | ---: | --- |
| 2026-12-01 | Income | Salary | Confirmed | 80,000.00 | Income |
| 2026-12-02 | Expense | Rent | Confirmed | 30,000.00 | Expense |
| 2026-12-05 | Expense | Food | Confirmed | 12,500.00 | Expense |
| 2026-12-08 | Refund | Food | Confirmed | 500.00 | Reduces Food |
| 2026-12-10 | Expense | Transport | Confirmed | 10,000.00 | Expense |
| 2026-12-12 | Transfer | Own accounts | Confirmed | 5,000.00 | Excluded |

Expected income = ₹80,000.00. Net expenses = ₹30,000 + ₹12,500 − ₹500 + ₹10,000 = **₹52,000.00**. Estimated surplus = ₹80,000 − ₹52,000 = **₹28,000.00**. Category list: Rent ₹30,000; Food ₹12,000; Transport ₹10,000. Pie proportions derive from these exact amounts; rounded displayed percentages, if added, must not become calculation inputs.

Additional proposed fixtures:

| Month / isolated case | Inputs, all confirmed unless stated | Expected result |
| --- | --- | --- |
| November 2026 | Income ₹50,000; Rent ₹20,000; Food ₹5,000 | Expenses ₹25,000; surplus ₹25,000; two categories |
| October 2026 | No records | Empty; zeros; no pie |
| September 2026 | Income ₹10,000; Rent ₹3,000; Food expense ₹100; Food refund ₹200 | Food −₹100; expenses ₹2,900; surplus ₹7,100; list only |
| Zero-net case | Food expense ₹500; Food refund ₹500; no income | Success; zero expenses/surplus; list only |
| Overspend case | Income ₹100; expense ₹150 | Surplus −₹50; retain sign |
| Status case | Income ₹100; pending expense ₹20; failed expense ₹30 | Expenses zero; surplus ₹100 |
| Card case | Card purchase ₹100; card settlement ₹100 | Expenses ₹100, not ₹200 |
| Decimal case | Expenses ₹0.10 and ₹0.20 | Expenses exactly ₹0.30 |

## Acceptance criteria

All criteria are proposed tests of the stated requirements; fixture and interaction refinements remain subject to review.

| ID | Trace | Given / When / Then |
| --- | --- | --- |
| AC-P1-001 | FR-P1-001 | Given documented local prerequisites, when both applications start, then the web dashboard obtains fictional data from the API and focused checks can be run using documented commands. |
| AC-P1-002 | FR-P1-002 | Given December's fixture, when it loads, then income is ₹80,000, expenses ₹52,000 and estimated surplus ₹28,000, with the selected period and estimate label visible. |
| AC-P1-003 | FR-P1-004 | Given December's fixture, when categories render, then list amounts are ₹30,000, ₹12,000 and ₹10,000 and pie slices use the same values. |
| AC-P1-004 | FR-P1-003 | Given December is shown, when November is selected, then loading refers to November and all completed figures switch together to ₹50,000/₹25,000/₹25,000 and November categories. |
| AC-P1-005 | FR-P1-003, FR-P1-005 | Given two month requests overlap, when the older response arrives last, then the latest selected month and its figures remain unchanged. |
| AC-P1-006 | FR-P1-005 | Given October has no records, when loaded, then a clear empty message and zero summaries appear without a pie or stale values. |
| AC-P1-007 | FR-P1-005 | Given a request fails, when the error appears, then current-month totals are not asserted and retry is available; when retry succeeds, then the current selected month renders. |
| AC-P1-008 | FR-P1-004 | Given September's negative Food category, when loaded, then all signed category amounts remain visible and no pie is shown. |
| AC-P1-009 | FR-P1-004, FR-P1-005 | Given equal expense and refund records, when loaded, then success shows a zero-net list without a pie and is distinguishable from no records. |
| AC-P1-010 | FR-P1-002 | Given pending, failed, transfer or card-settlement fixture records, when calculated, then RULE-004–006 prevent inclusion/double counting. |
| AC-P1-011 | FR-P1-002 | Given the decimal and overspend cases, when calculated, then ₹0.30 is exact and −₹50 is displayed without clamping. |
| AC-P1-012 | FR-P1-006 | Given agreed phone and desktop sizes, when reading or selecting a month, then totals, labels, category list and controls remain usable without clipped content. |
| AC-P1-013 | FR-P1-003 | Given records on a month's first/last date and the next month's first date, when selecting that month, then only the first two belong to it under P-RULE-001. |
| AC-P1-014 | FR-P1-005 | Given inconsistent categories/totals or a mismatched response month, when received, then the UI reports an error and does not label that response as successful current data. |
| AC-P1-015 | FR-P1-002 | Given an invalid amount with more than two fractional digits, when validating sample records, then it is rejected under RULE-001 rather than silently rounded. |

## Scope exclusions and unresolved edges

No real data, public hosting, persistence requirement, account implementation, imports, record editing, budgets, goals, offer/loan integrations or runtime AI. No frontend/backend initialization in Phase 0. Future cross-month refunds, uncategorized refunds, amount sign conventions and supported browser targets remain [open questions](../decisions/open-questions.md); Phase 1 known-category fixtures do not settle them.
