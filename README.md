# Matter Update Assistant

An agentic AI prototype that turns fictional court notices and scheduling orders into evidence-cited, Clio-compatible calendar-entry candidates for a Lead Paralegal to review.

**[Open the live prototype](https://schultzetressa-rgb.github.io/matter-update-assistant/)**

## Why I built it

Legal operations teams spend significant time reading court communications, matching them to active matters, and manually entering hearings and filing deadlines. That work is repetitive, but mistakes can have serious consequences.

I designed the Matter Update Assistant to reduce the rekeying burden without handing consequential decisions to an agent. The prototype extracts only dates explicitly stated in the source, connects every proposed update to supporting evidence, independently verifies the result, and requires a human decision before any simulated record is created.

## What the prototype demonstrates

- A complete workflow from a routed communication to a reviewable Matter update
- Router, Processing, and independent Verification responsibilities
- Source citations for every proposed Court Event and Filing Deadline
- Matter matching and Matter-scoped duplicate detection
- Clear Ready for Review, Needs Attention, and Rejected states
- Entry-level editing and exclusion before approval
- A visible human approval gate and activity history
- Seven regression evals covering happy paths, ambiguity, duplicates, unsupported inputs, relative deadlines, and omission detection

## Try these demo paths

1. Open **Review Queue** and inspect `ORD-2001` for a preprocessed happy path with three verified entries.
2. Open `ORD-2008` to see a possible duplicate block approval until the reviewer resolves or excludes it.
3. Open `ORD-2016` to see an incorrectly routed consultation transcript rejected with no proposed Clio operation.
4. Open **Demo Inbox** and process a new fictional court communication.
5. Open **Evals** to review the test cases, results, iteration evidence, and known limitations.

## Product and safety decisions

- **Human-controlled execution:** the agent cannot approve or save updates autonomously.
- **Explicit dates only:** it never calculates legal deadlines from court rules or relative instructions.
- **Independent verification:** a second role rescans the complete source for unsupported values, conflicts, and omissions.
- **Evidence before trust:** each candidate includes an exact source excerpt.
- **Safe escalation:** unresolved Matter matches, possible duplicates, conflicts, and unclear dates remain ineligible for execution.
- **Synthetic data:** every person, firm, court, case, email, and record in the demo is fictional.

## Evaluation evidence

The prototype includes seven passing regression evals. These results follow exploratory testing that exposed and corrected decision-consistency, duplicate-handling, citation, parsing, and eval-wiring failures; they are not presented as flawless first-run performance.

One controlled eval deliberately gives Verification an incomplete Processing handoff. Verification finds and cites the omitted deadline and blocks execution. A separate dense-order test runs Processing normally across seven explicit dates and verifies completeness over five consecutive runs.

## How it works

```text
Demo Email Inbox
      ↓
Router / Orchestrator
      ↓
Court-Order Processing
      ↓
Independent Verification
      ↓
Lead Paralegal review
      ↓
Approved simulated Clio update
```

The prototype is a static browser application built with HTML, CSS, and JavaScript. Gmail intake and Clio reads and writes are simulated. A visitor can explore the preloaded cases and evaluation evidence without a key. Running a new model-powered extraction requires the visitor's own Anthropic API key, which is stored in that visitor's browser and sent directly to Anthropic.

## Known limitations

- Supports routed English court notices and orders only
- Reads email and plain-text attachments; no scanned PDFs, OCR, handwriting, or multilingual content
- Uses demo Matter and Calendar Entry records rather than live Gmail or Clio integrations
- Processes one communication at a time
- Does not calculate legal deadlines
- Has not undergone the privacy, security, compliance, reliability, or integration work required for a real legal-services pilot

## What this project shows about my work

This capstone demonstrates how I translate a high-stakes workflow into a bounded agentic product: narrowing scope, defining tool and human responsibilities, designing failure states, building a usable prototype, creating adversarial evals, iterating from failures, and communicating limitations honestly.

This is a portfolio prototype, not a production legal system, and it does not provide legal advice.
