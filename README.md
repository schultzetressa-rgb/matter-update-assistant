# Matter Update Assistant

An agentic AI prototype for law firms. It reads fictional court notices, proposes calendar entries with source citations, verifies its own work through a second independent agent, and stops for human approval before anything is written.

Built end to end by a product manager: problem framing, agent design, policy rules, the working prototype, and the eval suite.

**[Try the live prototype](https://schultzetressa-rgb.github.io/matter-update-assistant/)** · **[Architecture](docs/architecture.md)** · **[Eval results](docs/evals.md)** · **[Product decisions](docs/product-decisions.md)**

---

## Watch the demo

[![Watch the demo on Loom](docs/images/review-queue.png)](https://www.loom.com/share/da556147d3cd4dbfb3ac5230bb1b7b1f)

*Agentic AI orchestration walkthrough. Click to watch on Loom.*

---

## The problem

Paralegals read court notices by hand, find the matching case file, and type hearing dates and filing deadlines into a calendar. It is repetitive work with an expensive tail risk: a missed or mistyped date can cost a client their case and cost the attorney their license.

The obvious AI answer is to extract the dates automatically. That answer is wrong on its own. Extraction accuracy of 95% sounds good until you notice that the 5% is where disbarment lives, and that a confident wrong date is worse than no date at all, because nobody double checks a filled-in field.

So the product question is not "can a model read a court order." It is "what has to be true before a firm would let a model near their calendar."

## What I built

A working prototype where the assistant does the reading and a human keeps the decision.

- Reads a court notice or scheduling order
- Matches it to an open matter in Clio, the legal practice management system
- Extracts only dates the source states outright
- Produces structured calendar entries, each carrying the quote that supports it
- Runs a separate verification agent against the original source to catch errors and omissions
- Blocks approval on anything unclear, conflicting, duplicated, or unsupported
- Requires a paralegal to approve before any simulated write

### How the workflow runs

```mermaid
flowchart LR
    A[Court notice<br/>arrives] --> B{Router}
    B -->|Not a court notice| R[Rejected<br/>no records proposed]
    B -->|Supported| C[Processing agent]
    C -->|Reads source<br/>extracts explicit dates<br/>cites every value| D[Draft entries]
    D --> E[Verification agent]
    E -->|Re-reads original source<br/>independent omission scan<br/>checks every citation| F{All findings<br/>supported?}
    F -->|Discrepancy, omission,<br/>conflict, or duplicate| G[Needs Attention<br/>execution blocked]
    F -->|Clean| H[Ready for Review]
    G --> I[Lead paralegal<br/>resolves or excludes]
    H --> I
    I --> J[Human approval]
    J --> K[Simulated Clio write]

    style G fill:#fef3c7,stroke:#d97706
    style R fill:#fee2e2,stroke:#dc2626
    style J fill:#dbeafe,stroke:#2563eb
    style K fill:#dcfce7,stroke:#16a34a
```

Verification never edits the processing agent's output. It reports discrepancies alongside the original so the reviewer sees both and decides. An agent that silently fixes its own mistakes teaches the reviewer to stop reading.

Full detail in [docs/architecture.md](docs/architecture.md).

## Try the demo

Open the **Review Queue** and pick a case:

| Case | What it shows |
|---|---|
| `ORD-2001` | Happy path. Three verified entries with citations, ready for review. |
| `ORD-2008` | Possible duplicate. Blocked pending a human decision. |
| `ORD-2016` | A consultation transcript, not a court notice. Rejected with no records proposed. |

**Demo Inbox** processes a new fictional order using your own Anthropic API key. **Evals** shows the test suite and its results. Both the queue and the eval evidence work without a key.

![Case detail with verified entries and source citations](docs/images/case-detail.png)

## Safety choices, and why each one exists

| Choice | Reason |
|---|---|
| The assistant never approves its own work | A system that can both propose and commit has no failure boundary |
| Only explicitly stated dates are extracted | Calculating a deadline from a rule is legal judgment, not data entry |
| Every proposed value carries a source quote | Verification takes seconds when the evidence sits next to the claim |
| Conflicts are preserved, never resolved | Picking between two dates hides the conflict the human needed to see |
| Verification reads the original, not the draft | Checking a summary against itself finds nothing |
| Unclear items block approval rather than warn | A warning next to an enabled button is a warning nobody reads |

## How I tested it

Seven evals on synthetic data covering a normal order, a missing matter match, a missed deadline, conflicting dates, relative deadlines, a possible duplicate, and an out-of-scope communication.

![Eval suite showing seven passing evals and the before and after for the missed-deadline case](docs/images/evals.png)

The suite currently passes seven of seven. It did not start there. Testing surfaced real defects in decision consistency, duplicate handling, citation quality, structured-output parsing, and in the eval design itself.

The most useful failure: the missed-deadline eval passed for the wrong reason. The processing agent extracted every date, so the verification agent never faced an actual omission. The test proved nothing. I rewrote it to hand verification a draft with the September 25 deadline deliberately removed, which is when verification started earning its place: it found the missing deadline, cited it, and blocked approval.

Results in the prototype are regression evals, not first attempts. Full write-up in [docs/evals.md](docs/evals.md).

## What this project shows

- Turning a high-risk manual workflow into a scoped product
- Designing an agentic system with separated roles and real tool boundaries
- Deciding where AI acts and where a human must stay in the loop
- Writing policy as versioned rules rather than burying them in prompts
- Building the working prototype, not a slide about one
- Writing evals that cover happy paths, edge cases, and safety boundaries
- Finding a test that passed for the wrong reason and fixing the test
- Stating limits plainly

## Limits

A portfolio prototype, not a production legal system. Gmail and Clio are simulated. Every name, case, court, and record is fictional. It gives no legal advice, calculates no deadlines, reads English text only, and does not handle scanned PDFs, handwriting, or other languages. Communications process sequentially.

The optional live extraction uses the visitor's own Anthropic API key, held in memory for the current tab, sent directly to Anthropic, and dropped on refresh. A production build would put that behind a backend rather than handling credentials in browser code.

## Repository contents

| Path | What it holds |
|---|---|
| `index.html` | The full prototype: UI, agent orchestration, and eval runner |
| `policies/court_order_rules.md` | The eight processing rules, cited by ID in agent behavior |
| `policies/verification_rules.md` | The eight independent verification rules |
| `data/` | Fictional matters, court orders, calendar entries, schema, eval cases |
| `design/` | Design tokens and skin definitions |
| `docs/` | Architecture, eval results, and product decisions |
