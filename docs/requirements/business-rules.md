# Business rules

Canonical rules extracted from PRD §6 unless noted. These apply to fictional Phase 1 fixtures where relevant and to subsequent product behavior. Financial meanings are not database definitions.

| ID | Rule |
| --- | --- |
| RULE-001 | Money uses exact decimal amounts with at most two fractional digits; reject invalid amounts. Display currency as INR (PRD §3). |
| RULE-002 | Financial periods use transaction date; time defaults use Asia/Kolkata. Initial periods are Indian calendar months (§3). |
| RULE-003 | Net expenses = confirmed expenses − confirmed refunds assigned to the selected period and category where known. |
| RULE-004 | Transfers between the user's own accounts are neither income nor expenses. |
| RULE-005 | Pending and failed payments are excluded until confirmed. |
| RULE-006 | Credit-card purchases are expenses; card-bill settlement is a transfer/liability payment, never a second expense. |
| RULE-007 | Estimated surplus = confirmed income − net expenses. It is an estimate, not a bank balance or confirmed savings. |
| RULE-008 | Remaining budget = monthly expense limit − net expenses; a negative result means exceeded. |
| RULE-009 | A goal is a target/plan, not evidence that money is separately held. |
| RULE-010 | Same date and amount can describe genuine distinct records; flag suspected duplicates for review, never delete automatically. |
| RULE-011 | Show the expense pie with a readable amount list. Use the list alone if any category is negative or total spending is zero (§5 Phase 1). |
| RULE-012 | Goal example: ₹1,80,000 target less ₹60,000 set aside needs ₹20,000/month over six months, or eight months at ₹15,000/month. Round required months up; zero contribution with a shortfall has no projected date (§5 Phase 2). |
| RULE-013 | Expected recurring bills do not enter posted expense totals; detected recurrence remains estimated until confirmed (§5 Phase 4). |
| RULE-014 | Comparison checkout costs and later rewards remain separate; applicability depends on available terms and equivalent purchase inputs (§5 Phase 5). |
| RULE-015 | Core totals, eligibility, comparisons and loan arithmetic come from tested application logic, never model-generated arithmetic (§9). |

## Proposed interpretations needing review

P-RULE-001: Treat a selected month as its full calendar-date range, inclusive of first and last dates. A refund uses its recorded financial date, rather than silently rewriting a purchase month. Unknown refund categories need an explicit allocation policy (OQ-004).

P-RULE-002: Category net amounts reconcile to total net expenses. For the Phase 1 sample, use only known categories. A negative total necessarily contains a negative category and therefore has no pie. Individual zero slices may be omitted from the pie while remaining in the list.

P-RULE-003: Sample amounts are nonnegative magnitudes; transaction type determines their effect. Do not decide future input sign conventions, rounding of derived fractions, or refund linkage without OQ-004/OQ-005 review.

[Phase 1 examples](phase-1-dashboard.md) exercise these rules. Proposed interpretations are not approved business requirements.
