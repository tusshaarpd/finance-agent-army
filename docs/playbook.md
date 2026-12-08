# Playbook: getting real value from the Finance Agent Army

This guide is for CFOs, controllers, FP&A and treasury leaders, and the transformation or
AI teams that support them. It covers where the army pays off, how to roll it out safely,
how to run it every month, and how to prove the value in numbers.

## 1. What it changes

A finance team spends most of its time collecting, reconciling and explaining numbers, and
little time on the decisions those numbers should drive. The army does the first pass of the
analytical work in hours, with evidence attached, so people spend their time on judgement,
conversations with the business and decisions.

| Today | With the army |
|---|---|
| Analysts sample a few journals at close | Every journal entry is screened; the top 25 risks come with reasons |
| Flux analysis is copy-paste commentary | Each variance above threshold is explained, or flagged as unexplained |
| Variance packs say "volume was lower" | Price, volume, mix, FX and timing are separated and tie to the total |
| Cash forecast is a monthly spreadsheet | A 13-week direct forecast, refreshed weekly, with the low point and the levers |
| Cost programmes are top-down % cuts | Savings come from the spend cube and profitability data, sized line by line |
| Business cases are approved on the sponsor's numbers | Every case is tested against history, comparables and sensitivities |
| Board pack takes a week of formatting | Board pack and deck are drafted from tied numbers; people edit the story |

## 2. Where to use it first (high-value use cases)

| # | Use case | Agents | Value lever | Typical measure |
|---|---|---|---|---|
| 1 | Month-end close review | controller | Fewer errors and post-close adjustments, faster close | Days to close; adjustments after close; audit adjustments |
| 2 | Monthly performance pack and variance commentary | fpa-analyst, cfo-review | Analyst hours, faster decisions | Hours per pack; days from close to pack |
| 3 | Rolling forecast | fpa-analyst | Better resource allocation | Forecast accuracy (MAPE) and bias |
| 4 | Cash crunch or covenant risk | treasury-analyst | Avoid a liquidity event | Days of warning before the low point |
| 5 | Working-capital release | treasury-analyst, cost-analyst | One-off cash | Cash released; change in DSO, DIO, DPO |
| 6 | Cost programme | cost-analyst | Run-rate EBITDA | Savings identified vs delivered |
| 7 | Customer and product profitability | cost-analyst | Pricing and portfolio decisions | Margin on repriced / exited segments |
| 8 | Capex committee and business cases | investment-analyst | Capital going to the best returns | Post-investment NPV vs plan |
| 9 | M&A screening | investment-analyst | Fewer bad deals, better price | Deals screened; walk-away discipline |
| 10 | Quarterly board pack | all, cfo-review | CFO time, board confidence | Prep hours; board follow-up questions |

**Start with use cases 1 and 4** if the books or cash are the worry; **2 and 6** if the
business is stable and wants margin. Each delivers visible value within one cycle.

## 3. Rollout in four phases

### Phase 0: Prepare (2 weeks)
1. Pick one use case and one business unit. Name a business owner (e.g. the group controller).
2. Agree data access: read-only extracts (trial balance, GL detail, AR / AP ageing, bank
   balances) in a secure project folder, or a read-only connector to the data warehouse.
3. Security and privacy review: where the model runs, what data leaves the machine (nothing
   by design), who can run it, how outputs are stored. Classify the data.
4. Write down the baseline: how long the task takes today, error rates, cost.

### Phase 1: Pilot side by side (one or two cycles, 4-8 weeks)
1. Run the army in parallel with the normal process. Do not change the official process yet.
2. Compare: did the agents find what the team found? What did they find that the team missed?
   What did they get wrong? Log every miss.
3. Tune: add the company's definitions, materiality, chart of accounts mapping and
   policies to the `reference/` files and to the project's `CLAUDE.md`.
4. Decide go / no-go on evidence: accuracy, hours saved, findings.

### Phase 2: Embed (3-6 months)
1. Make the army part of the calendar: close review on day 3, variance pack on day 5,
   13-week cash every Monday, cost tracker monthly.
2. Standardise the inputs: one extract script per data source, so every run starts the same.
3. Train the team to review agent output (what to check, how to challenge it), not to redo it.
4. Add use cases one at a time.

### Phase 3: Scale (6-12 months)
1. Roll out to other business units and entities.
2. Connect to systems through read-only connectors (data warehouse, BI, document stores).
3. Feed the other armies: audit findings into the controller's checks, process redesigns
   from the process re-engineering army, strategy questions to the consulting army.
4. Review the operating model: which roles change, which skills the team needs next.

## 4. Operating model

| Role | Responsibility |
|---|---|
| CFO (sponsor) | Sets priorities, owns Gate 2 decisions, champions adoption |
| Use-case owner (controller, FP&A head, treasurer) | Owns inputs, reviews outputs, accepts or rejects findings |
| Finance analyst (reviewer) | Runs the army, checks evidence, challenges conclusions, edits the story |
| Finance systems / data | Extracts, connectors, data quality |
| AI or digital team | Installation, updates, prompt and reference maintenance, monitoring |
| Internal audit (independent) | Reviews how the army is used and controlled; uses the audit army separately |

Cadence: weekly cash run, monthly close and pack, quarterly board pack and cost review,
half-yearly review of the army's accuracy and value.

## 5. Guardrails (non-negotiable)

1. **Read-only.** Agents never post journals, approve payments, move money or change master data.
2. **Humans decide.** Two gates in every run: scope and data before work starts, acceptance before anything is used.
3. **Evidence or it does not count.** Every finding cites the file, account, amount and period.
4. **Data stays inside.** No financial data in web searches; personal data (salaries, individual customers) anonymised.
5. **Qualified sign-off.** Accounting judgements and statutory matters are signed off by qualified accountants; the army advises.
6. **Audit trail.** All outputs are files; keep them in version control or a document system with access control.
7. **Know the limits.** Language models can be wrong with confidence. Reviewers check every number that drives a decision.

## 6. Measuring value

Track a small scorecard from the first pilot:

| Measure | How to calculate |
|---|---|
| Hours saved | (Baseline hours - hours with the army incl. review) x runs per year |
| Speed | Days to close, days from close to pack, days of warning before a cash low point |
| Quality | Errors found before close; post-close and audit adjustments; forecast MAPE |
| Cash | Working capital released, measured in DSO / DIO / DPO change x daily revenue or COGS |
| EBITDA | Savings delivered (in the P&L, not just identified); margin from pricing decisions |
| Capital | NPV of projects stopped or re-scoped after review |

**Worked example (illustrative numbers):** a 1,200 Cr revenue company runs the treasury
and cost missions. Working capital release of 40 Cr (realised, out of 100 Cr identified) at
a 10% cost of debt saves 4 Cr of interest a year; 15 Cr of delivered run-rate savings; and
1,200 analyst hours a year are freed for higher-value work (about 0.15 Cr at a loaded cost of
25 lakh a year per analyst, 2,000 hours each). The cash and EBITDA levers dwarf the time
saving, which is why the scorecard leads with them. Running costs (model usage, setup and
review time) are small next to this, but measure your own: value is the realised number,
not the identified one.

## 7. Maturity path

| Level | What it looks like |
|---|---|
| 1. Assisted | Analysts run single agents for one-off questions |
| 2. Repeatable | The army runs on the calendar for one use case with standard inputs |
| 3. Integrated | Several missions, read-only connectors, outputs feed the board pack |
| 4. Continuous | Daily or weekly monitoring (journals, cash, spend) with exceptions routed to owners |

## 8. Pitfalls to avoid

1. Starting with the hardest problem or messy data: start with a use case where the data is clean.
2. Skipping the side-by-side pilot: trust comes from seeing the army match and beat the team.
3. Measuring "insights found" instead of value realised.
4. Letting agent output go to the board without the CFO review and a human edit.
5. Forgetting change management: involve the analysts; their job moves from building to judging.

## 9. Works with the other armies

- **Audit Agent Army:** independent testing of the controls the controller relies on.
- **Process Re-engineering Army:** redesigns the processes behind slow closes, poor collections or high cost to serve.
- **Consulting Agent Army:** strategy questions (where to grow, which business to exit) that the finance numbers raise.
- **SDLC Agent Army:** builds the dashboards, extract scripts and automations the finance team decides it needs.
