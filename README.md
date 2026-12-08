# Finance Agent Army

**Six AI agents that work like a CFO office: a controller who checks the books, FP&A that explains variances and forecasts, treasury that watches cash, a cost and profitability lead, an investment analyst, and a CFO who ties it all together into a board pack and deck.**

Built as a [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin: plain Markdown agents, one orchestrator command, a reference library and a tested deck builder. Read-only by design: the agents analyse, people decide.

![agents](https://img.shields.io/badge/agents-6-00A862)
![license](https://img.shields.io/badge/license-MIT-blue)

**New here? Read the [playbook](docs/playbook.md): use cases, rollout plan, operating model, guardrails and how to measure value.**

---

## The army

| # | Agent | Plays the role of | What it produces | Model |
|---|---|---|---|---|
| 1 | [`controller`](agents/controller.md) | Group financial controller, 30 years (Big 4, listed companies) | Tie-outs, reconciliation status and ageing, **full-population journal-entry screening** (top 25 risky entries), flux analysis, cut-off and accruals, revenue recognition and lease checks, close-process findings. Verdict `BOOKS: RELIABLE / ISSUES` | Opus |
| 2 | [`fpa-analyst`](agents/fpa-analyst.md) | Head of FP&A, 30 years | KPI and driver tree, **budget vs actual with price-volume-mix-FX**, driver-based rolling forecast (base / upside / downside), **forecast accuracy (MAPE, bias)**, sensitivities, management pack | Opus |
| 3 | [`treasury-analyst`](agents/treasury-analyst.md) | Group treasurer, 30 years | **13-week direct cash forecast**, liquidity and runway, **working-capital release (DSO, DIO, DPO)**, collections and terms levers (MSME-safe), covenant headroom, funding options, FX and rate exposure | Opus |
| 4 | [`cost-analyst`](agents/cost-analyst.md) | Cost transformation lead, 30 years | **Spend cube**, product / customer / channel profitability (CM1-CM3, ABC), whale curve, cost-to-serve, zero-based view, sized savings initiatives without double counting | Opus |
| 5 | [`investment-analyst`](agents/investment-analyst.md) | Corporate development / PE, 30 years | Incremental cash flows, **WACC, NPV, IRR, payback**, sensitivities, reality checks against history and comparables, capex ranking, DCF and multiples, synergies, post-investment reviews | Opus |
| 6 | [`cfo-review`](agents/cfo-review.md) | Group CFO and board member, 30+ years | **Ties every number** across all work, challenges it like an audit committee, writes the **board pack**, builds the **PowerPoint deck**. Verdict `CFO: APPROVED / REWORK` | Opus |

## How it flows

```mermaid
flowchart LR
    Q[Finance question] --> T[Triage into missions<br/>A close, B forecast, C cash,<br/>D cost, E capital, F health check]
    T --> G1{{GATE 1<br/>Approve missions<br/>and data request}}
    G1 --> C[Controller<br/>books first]
    C -- issues --> U[User: fix data<br/>or proceed with caveats]
    C --> S[Specialists in parallel<br/>FP&A, treasury, cost, investment]
    U --> S
    S --> R[CFO review<br/>tie-out, board pack, deck]
    R -- REWORK --> S
    R --> G2{{GATE 2<br/>CFO accepts}}
```

Only the agents a mission needs are run: a cash question does not trigger a capex review.

| File | Written by |
|---|---|
| `cfo/00-status.md` | orchestrator |
| `cfo/01-controllership.md` | controller |
| `cfo/02-fpa.md` + `model/` | fpa-analyst |
| `cfo/03-treasury.md` | treasury-analyst |
| `cfo/04-cost-profitability.md` | cost-analyst |
| `cfo/05-investment.md` | investment-analyst |
| `cfo/06-board-pack.md`, `06-deck.pptx`, `07-cfo-review.md` | cfo-review |

## What the board deck looks like

An 8-slide sample for a **fictional** manufacturer with made-up numbers ([spec](examples/sample-deck.json), [pptx](examples/sample-deck.pptx)):

| | |
|---|---|
| ![Executive summary](docs/preview/slide-02.png) | ![EBITDA bridge](docs/preview/slide-04.png) |
| ![13-week cash](docs/preview/slide-05.png) | ![Working capital](docs/preview/slide-06.png) |

## Install

**As a plugin**
```
/plugin marketplace add tusshaarpd/finance-agent-army
/plugin install finance-agent-army@finance-agent-army
```
Then `pip install python-pptx`.

**Or copy into a project or your user config**
```bash
git clone https://github.com/tusshaarpd/finance-agent-army
bash finance-agent-army/scripts/install.sh --user
```
```powershell
.\finance-agent-army\scripts\install.ps1 -User
```

## Use

Put extracts in `cfo/inputs/` (trial balance, GL detail, AR / AP ageing, bank balances, budget, spend data) or connect a read-only data source, then:
```
/finance March close review and a re-forecast; cash looks tight in Q2
/finance Which customers and products actually make money? We need 8% cost out
/finance Business case for a 120 Cr new plant: should we approve it?
```
Or call one agent:
```
Use the treasury-analyst agent to build a 13-week cash forecast from cfo/inputs/
Use the controller agent to screen all March journal entries
```

## Guardrails

1. Read-only: no posting, payments, bank contact or system changes.
2. Two human gates; nothing is final until the CFO accepts it.
3. Every finding cites file, account, amount and period; numbers must tie across all outputs.
4. Financial data never leaves the machine; personal data is anonymised.
5. Accounting judgements are flagged for qualified sign-off. This is decision support, not an audit opinion or investment advice.

## Repository layout

```
agents/          controller  fpa-analyst  treasury-analyst  cost-analyst  investment-analyst  cfo-review
commands/        finance.md                 (the /finance orchestrator)
reference/       finance-definitions.md  close-checklist.md  slide-standards.md
scripts/         build_deck.py  validate.py  install.sh  install.ps1
examples/        sample-deck.json  sample-deck.pptx   (fictional data)
docs/            playbook.md  preview/
```

`python scripts/validate.py` checks agents, the command, references, manifests, and builds the sample deck with a clean lint. The sample deck was rendered in Microsoft PowerPoint and checked slide by slide.

## The agent armies

| Army | For |
|---|---|
| [Consulting](https://github.com/tusshaarpd/consulting-agent-army) | Strategy problems: research, first-principles diagnosis, recommendation and deck |
| **Finance** (this repo) | CFO office: close, forecast, cash, cost, capital, board pack |
| [Process Re-engineering](https://github.com/tusshaarpd/process-reengineering-army) | Redesign and automate end-to-end processes |
| [Audit](https://github.com/tusshaarpd/audit-agent-army) | Risk-based internal audit, controls testing, analytics, ITGC, fraud |
| [SDLC](https://github.com/tusshaarpd/sdlc-agent-army) | Build software: PM, architect, data engineer, developer, QA, DevOps, security |

## Author

**Tushar Prasad**, AI product leader. [GitHub](https://github.com/tusshaarpd) · [LinkedIn](https://linkedin.com/in/tusharprasad6a15315a)

MIT licensed. Independent project; not financial, accounting, tax or investment advice.
