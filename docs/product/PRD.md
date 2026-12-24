# BudgetBuddy — Product Requirements Document

**Version:** 2.1  
**Status:** Product vision and phased plan for review  
**Audience:** Product owners, developers, and reviewers  
**Primary market:** India  
**Product type:** Private personal finance web application

## 1. Product summary

BudgetBuddy is a personal finance assistant that helps people understand their monthly money, plan savings goals, and compare everyday financial choices. It brings income and spending into a clear dashboard, supports private statement imports, and can later help users review recurring bills, card benefits, shopping offers, and loan options.

The long-term product is broad. The first useful release should stay focused on secure manual tracking, a monthly dashboard, budgets, and savings goals. Later capabilities depend on trusted external information and should be added only after the financial records and calculations are dependable.

## 2. Product vision and outcomes

BudgetBuddy should help a user answer three questions:

1. Where did my money go?
2. Am I on track for the goal I care about?
3. What could I consider changing or comparing next?

The product should make financial information easier to understand, show the figures behind its summaries, and leave decisions and control of money with the user.

### Success measures

- A user can enter or import records and understand their monthly income, spending, and estimated surplus.
- A user can set a budget and savings goal and see progress for the selected month.
- Totals remain correct when records are edited, refunded, transferred, duplicated, or excluded.
- Users can access their own data across supported devices after signing in.
- AI explanations and later comparisons are optional, explain their inputs, and do not make unsupported claims.

## 3. Users and assumptions

### Initial users

The first users are the two project owners. Each person has an individual account and private financial records. Shared household finances may be considered later.

### Product assumptions

- The initial product uses INR and Indian calendar months.
- Time-based defaults use Asia/Kolkata.
- Users may enter records manually before statement import is available.
- A downloaded XLSX or CSV statement is processed in the browser for the import feature.
- The user confirms records before they are saved to the hosted service.
- The app does not need bank credentials or live bank connectivity for the initial releases.

## 4. Product principles

- **Clarity:** Show understandable totals, periods, categories, and assumptions.
- **User control:** Users review records and approve changes or sharing.
- **Privacy by design:** Collect and send only the information needed for a feature.
- **Traceable guidance:** Show the amounts, dates, terms, or sources behind suggestions.
- **Safe calculations:** Use application logic for financial arithmetic. Use AI to explain or organize information, not as the source of truth for totals.
- **Incremental delivery:** Complete and review one usable phase before expanding the scope.

## 5. Product scope and phased roadmap

Keep this document at docs/product/PRD.md. It covers the full roadmap. Write detailed requirements for the next feature as it approaches development.

### Phase 0 — Requirements and design

**Purpose:** Agree on product behavior before implementation.

- Confirm the meaning of income, expense, refund, transfer, estimated savings, and budget remaining.
- Confirm the first users, sign-in approach, and account privacy expectations.
- Create user journeys, screen sketches, data definitions, and acceptance criteria.
- Maintain a backlog for later features and list decisions that require research.

**Ready when:** The owners agree on Phase 1 and Phase 2 scope, terms, and acceptance criteria.

### Phase 1 — Technical foundation and sample dashboard

**Purpose:** Build a small end-to-end slice for learning and design feedback.

- Create a single repository for the web frontend and API.
- Build a responsive dashboard with fictional data returned by the backend.
- Display selected month, income, net expenses, estimated surplus, and category totals.
- Show a category pie chart with a readable list of amounts. When a category is negative or total spending is zero, use the list alone.
- Include loading, empty, error, and success states.
- Add local setup instructions and focused automated tests.

**Ready when:** The app runs locally, the dashboard receives sample data from the API, and the displayed figures match known examples.

**Data rule:** Phase 1 is a prototype. Use fictional data only and do not expose it as a public finance service.

### Phase 2 — Secure personal finance MVP

**Purpose:** Make the app useful for private, manually maintained records.

- Provide individual account sign-in, sign-out, and a supported account recovery process.
- Add, view, edit, and delete income and expense records.
- Support multiple income sources, categories, payment methods, and transaction dates.
- Allow filtering history by month, date range, and category.
- Let a user set a monthly expense budget and a savings goal.
- Plan a bike purchase by deadline or monthly contribution. For a fictional ₹1,80,000 target with ₹60,000 set aside, six months requires ₹20,000 per month. At ₹15,000 per month it takes eight months. Round months up. If contributions are zero and money is still needed, show no projected date.
- Show income, net expenses, estimated surplus, category spending, and budget progress.
- Compare with the previous recorded month and label incomplete data.
- Enforce record ownership in the backend on every request.

**Ready when:** Two test accounts cannot read or change each other’s records, and changes to a record correctly update the dashboard.

### Phase 3 — Private statement import

**Purpose:** Reduce manual entry while protecting statement details.

- Support one verified bank or payment-app XLSX/CSV layout at first.
- Read the selected file in the browser and show a preview before saving.
- Map only approved fields, such as date, amount, transaction type, category, and payment method.
- Remove account numbers, UPI IDs, phone numbers, and other unnecessary identifiers.
- Let users correct categories, mark transfers/refunds, exclude rows, and review possible duplicates.
- Send minimized candidate records to the backend for validation.
- Require explicit confirmation before saving the batch.
- Make retries safe so a failed or repeated import does not silently double-count records.
- Reject unsupported, malformed, or oversized files with a clear message.

**Ready when:** Network inspection shows that the original file is not uploaded, import cases pass, and a repeated import is safely detected.

### Phase 4 — Recurring payments and practical spending guidance

**Purpose:** Help users notice regular obligations and plan around them.

- Let users manually add autopay schedules. Keep expected bills separate from posted expenses.
- Detect likely recurring transactions from saved records and let users confirm or correct them.
- Show upcoming or expected bills, subscriptions, and recurring income based on user records.
- Allow users to mark an item active, paused, or cancelled.
- Identify spending changes and explain them with the dates, categories, and amounts used.
- Show next-month scenarios based on flexible spending and the goal shortfall. Offer optional OpenAI explanations using only a consented summary. Keep calculated scenarios available offline from the model.
- Allow users to record a service such as a mobile plan and compare alternatives in a later phase.

**Ready when:** The app labels recurring items as estimates until confirmed and shows the transactions behind each detected pattern.

### Phase 5 — Card, account, and deal comparison

**Purpose:** Help users compare offers and understand how their existing payment products fit their spending.

- Record card and account product names and benefit usage. Never request card numbers, CVVs, PINs or bank credentials. Distinguish unknown usage from unused benefits.
- Compare keeping versus switching cards or bank accounts using spending history, annual fees, balance requirements and reward caps. Compare mobile plans such as Airtel postpaid against usage and included services.
- Compare the same food basket across apps, the same movie show and seats across booking sites, or the same product variant across stores. Show checkout cost including fees separately from later rewards.
- Start with manually entered terms. Pilot retrieval-augmented generation (RAG) over dated benefit documents and read-only tools for offer lookup. Cite relevant terms and calculate eligibility in application code. Treat external text as untrusted. If details are unavailable, request checkout figures.
- Support questions such as which listed card or food-ordering app appears to give the lowest final cost for a stated purchase.
- Compare offer value against fees, minimum spend, caps, exclusions, and expiry dates when those details are available.
- Let a user paste a product or service link for a comparison workflow.
- Show the source and last-checked date for time-sensitive offer information.
- Provide a clear result when offer terms cannot be verified.

**Ready when:** A comparison displays its assumptions and final-cost calculation, and does not present expired or unverified terms as current.

**Scope note:** External offer coverage and card-benefit data sources are open design decisions. Begin with user-entered details or a small verified source set before promising broad coverage.

### Phase 6 — Loan planning and comparison

**Purpose:** Help users understand loan costs and repayment scenarios.

- Let users enter a target loan amount, interest rate, fees, tenure, and repayment frequency.
- Calculate estimated EMI, total repayment, and total interest using tested financial formulas.
- Compare multiple scenarios, including different tenures and lenders.
- Let users enter an existing loan’s outstanding amount, rate, remaining tenure, and pre-closure terms.
- Estimate the cost of continuing versus pre-closing when the required inputs are available.
- Display fees, lock-in periods, and prepayment terms with their source and last-checked date.

**Ready when:** Calculations pass known examples, assumptions are visible, and current lender terms are linked to a reliable source or clearly marked as user-provided.

**Scope note:** BudgetBuddy supports comparison and planning. It does not approve loans, apply on a user’s behalf, or guarantee eligibility or savings.

### Phase 7 — AI finance assistant

**Purpose:** Make approved information easier to explore through natural language.

- Answer read-only questions about the user’s recorded monthly totals, budgets, goals, recurring payments, and comparisons.
- Explain calculated changes using supplied figures and periods.
- Ask for clarification when records are incomplete or an intent is ambiguous.
- Show the limited data summary before sending it to an external model and request consent.
- Keep AI disabled until the provider and data-sharing settings are configured.
- Return calculated results when AI is unavailable.

**Future agent behavior:** The assistant may call approved read-only tools, such as retrieving monthly totals or comparing saved scenarios. Every tool call must check user ownership. Any action that changes a budget or record requires explicit confirmation. The assistant cannot transfer money, change bank accounts, cancel a service, or accept a loan offer.

**Ready when:** AI evaluations show that answers use the supplied figures, acknowledge missing data, and do not invent causes or terms.

## 6. Core business rules

- Store money as exact decimal amounts with at most two fractional digits. Reject invalid amounts.
- Use the transaction date as the financial date and Asia/Kolkata for time-based defaults.
- Net expenses for a selected period equal confirmed expenses minus confirmed refunds assigned to that period and category where known.
- Transfers between a user’s own accounts are not income or spending.
- Pending or failed payments are excluded until their status is confirmed.
- Credit card purchases count as expenses. Paying the credit card bill is a transfer or liability payment and must not count as a second expense.
- Estimated surplus equals confirmed income minus net expenses for the selected period. Label this as an estimate, not a bank balance.
- Remaining budget equals the monthly expense limit minus net expenses. A negative result means the budget was exceeded.
- A savings goal is a target and plan. The app must not claim that the goal’s money is actually held in a separate account unless the user has linked or recorded that information.
- Two transactions with the same date and amount can both be genuine. Flag possible duplicates for review rather than deleting them automatically.

## 7. Main user journeys

### Review a month

1. Sign in and select a month.
2. Review income, net expenses, estimated surplus, category totals, budget progress, and goal progress.
3. Open a category to inspect its transactions.
4. Compare with the previous recorded month when available.

### Plan a savings goal

1. Enter a goal name, target amount, and desired date.
2. View an estimated monthly contribution based on the amount remaining and time available.
3. Review example scenarios that adjust the target date or contribution.
4. Choose and maintain a plan. BudgetBuddy does not move money automatically.

### Import a statement

1. Select a supported statement file from the device.
2. Review the browser-generated preview and remove or correct uncertain rows.
3. Request duplicate checking.
4. Review possible matches and approve the final batch.
5. See the import result and refreshed dashboard.

### Compare a purchase or offer

1. Enter a purchase or paste a product/service link.
2. Select the cards or account benefits the user wants considered.
3. Review available offers, conditions, expiry, fees, and final-cost calculation.
4. Choose independently whether to use an offer.

### Compare a loan

1. Enter a loan amount and known lender terms.
2. Compare monthly payment and total cost for several tenures or offers.
3. Add any pre-closure fees and compare a payoff scenario.
4. Review sources and assumptions before making an independent decision.

## 8. Privacy and security requirements

- Use secure sessions, HTTPS, safe password handling, rate limits, session expiry, and protected recovery.
- Enforce authorization and per-user record ownership in the backend. Never trust a user ID supplied by the browser as proof of ownership.
- Keep databases private. Encrypt stored financial data and backups. Store credentials and provider secrets outside source code.
- Keep bank files, sensitive descriptions, account identifiers, credentials, and raw prompts out of logs, analytics, test fixtures, and coding-assistant prompts.
- Limit imported fields and file sizes. Do not execute spreadsheet formulas, macros, or external links.
- The backend accepts minimized records only and validates all fields. It rejects raw statement-file uploads.
- Provide record export and deletion. Define retention and backup-expiry behavior before real-data production use.
- Show the exact summary to be shared with AI and obtain consent for each enabled sharing flow.
- Use fictional data in development and staging. Complete account-isolation, recovery, backup, and restore checks before real-data production use.

## 9. AI requirements

AI is optional. Core totals, comparisons, loan formulas, and budget status must be calculated by tested application code.

When enabled, AI may explain a result, summarize a spending pattern, or help the user navigate approved read-only information. It must:

- Use only the approved input provided for the request.
- Identify the period and amounts behind a factual explanation.
- State when the app lacks enough data to explain a cause.
- Avoid presenting an estimate as a guaranteed outcome.
- Keep assistant tools read-only. Users make changes directly in the app.
- Keep provider keys on the server and avoid placing sensitive data in prompts.

The app must remain useful with AI disabled or unavailable.

## 10. Proposed architecture

- **Web application:** React and TypeScript. It hosts the dashboard and runs statement parsing in the user’s browser.
- **Backend API:** Java and Spring Boot. It enforces account access, validates records, calculates totals, and stores approved data.
- **Database:** PostgreSQL with ownership linked to the authenticated account.
- **AI service:** Optional server-side integration with OpenAI after explicit consent and data minimization.
- **Hosting:** Cloud-hosted web and API with a private managed database, HTTPS, backups, monitoring, and controlled deployments. Provider and region are open decisions.

Keep frontend and backend code in one repository if that helps the project workflow. They remain separate applications with their own run and test commands.

## 11. Quality and acceptance expectations

- The interface works on common desktop and mobile browser sizes.
- Screens include clear loading, empty, error, and success states.
- Forms provide validation and understandable error messages.
- Financial calculations use decimal-safe arithmetic and have automated unit tests.
- APIs have tests for validation, authorization, and account isolation.
- Import tests cover supported formats, malformed files, refunds, transfers, duplicates, and safe retry.
- AI evaluations cover correct grounding, missing information, consent, and failure fallback.
- Offer and lender comparisons show sources, assumptions, and freshness.
- The app has local setup, test, and deployment documentation.

## 12. AI SDLC working method

Use this loop for every feature:

1. **Requirements:** agree on user problem, scope, and acceptance criteria.
2. **Spec-driven design:** define the screen flow, data shape, API behavior, and edge cases.
3. **Context engineering:** keep the PRD, feature specs, and decisions in the repository and ask the assistant to read them.
4. **Harness engineering:** provide project commands, coding conventions, safe test data, and tool access needed for the task.
5. **Testing and evaluations:** run focused tests and review AI outputs against known cases.
6. **Safety and security:** review privacy, access control, external data sources, and failure behavior.

Use Codex for implementation and code explanations. Use Antigravity for interface exploration and a separate review pass. Keep one assistant responsible for editing a change while the other reviews it.

## 13. Decisions to confirm before relevant phases

- Which exact statement layout will Phase 3 support first?
- How will the two initial accounts be provisioned and recovered?
- Which hosting provider, region, retention period, and operating budget will be used?
- Which AI requests may send a minimized summary externally?
- Which sources can provide current Indian offers and card terms?
- Which sources can provide current Indian loan rates, fees, and pre-closure terms?
- Will comparisons use user-entered information, external integrations, or both?
- What evidence and freshness window are required before showing a recommendation?

## 14. Phase 0 review and handoff

Gautham and Sudheer review the proposed scope together. Record unresolved questions with the phase they affect. Defer implementation until the dashboard requirements and design have been reviewed.

### Fictional Phase 1 acceptance example

| Input or result | INR |
| --- | ---: |
| Confirmed salary | 80,000 |
| Rent | 30,000 |
| Food purchases | 12,500 |
| Food refund | 500 |
| Transport | 10,000 |
| Transfer between own accounts, excluded | 5,000 |
| Expected net expenses | 52,000 |
| Expected estimated surplus | 28,000 |

The chart and list must agree on rent ₹30,000, food ₹12,000 and transport ₹10,000. Switching months refreshes all figures together. An empty month shows a clear message. A failed request offers retry without presenting old totals as current.

### Release path

Phase 1 runs locally with fictional data. For Phase 2, deploy to staging with fictional records, verify account isolation, recovery, backup restoration and rollback, then release privately with monitoring. Require MFA or passkeys before personal use. Repeat relevant checks for each subsequent release.
