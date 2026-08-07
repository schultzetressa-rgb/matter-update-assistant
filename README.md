# Matter Update Assistant

Matter Update Assistant is an agentic AI orchestration prototype for law firms. It reads fictional court notices and prepares calendar updates for a Paralegal to review.

**[Try the live prototype](https://schultzetressa-rgb.github.io/matter-update-assistant/)**

## The problem

Paralegals spend time reading court notices, finding the right matter, and entering hearings and filing dates by hand. This work is repetitive, and a missed or incorrect date can have serious consequences for clients and attorneys, including disbarement.

## What I built

The prototype:

- Reads a court notice or scheduling order
- Matches it to a fictional open matter in Clio (legal practice management system)
- Finds dates that are clearly written in the source
- Produces structured calendar entries with source citations
- Uses independent verification to check for errors and missed dates
- Follows clear guardrails and escalation paths for unclear, conflicting, or duplicate information
- Uses a human-in-the-loop approval step before any simulated update

The workflow uses agent orchestration: a Router selects the supported path, a Processing role prepares the result, and a separate Verification role checks the original source before the work reaches a person.

## Try the demo

Open the **Review Queue** and choose:

- `ORD-2001` for a completed happy path that is ready for review
- `ORD-2008` for a possible duplicate that needs a human decision
- `ORD-2016` for an unsupported item that is rejected safely

You can also open **Demo Inbox** to process a new fictional order (after entering your own Anthropic API key) and **Evals** to see how the prototype was tested.

## Important safety choices

- The assistant never approves its own work.
- It only uses dates clearly stated in the source.
- It does not calculate legal deadlines.
- Every proposed entry includes a supporting quote.
- Unclear or risky items are blocked until a person resolves them.
- All names, cases, courts, emails, and records are fictional.

## How I tested it

The prototype includes seven passing evals using synthetic data. They cover a normal order, a missing matter match, a missed deadline, conflicting dates, relative deadlines, a possible duplicate, and an unsupported communication.

Testing found problems with decision consistency, duplicate handling, citations, structured-output parsing, and eval setup. I fixed those issues and reran the test set. The results shown in the prototype are regression evals, not flawless first attempts.

## What this project shows

This project shows how I:

- Turn a high-risk workflow into a focused product
- Design an agentic workflow with clear roles and tool boundaries
- Decide what AI should do and where human-in-the-loop control is required
- Create guardrails, escalation paths, and clear failure states
- Build a working prototype
- Create evals for happy paths, edge cases, and safety boundaries
- Improve the product through failure analysis and regression testing
- Explain limitations honestly

## Prototype limits

This is a portfolio prototype, not a production legal system. Gmail and Clio are simulated, all data is fictional, and it does not provide legal advice. It supports English text only and does not read scanned PDFs, handwriting, or other languages.

The preloaded Review Queue, audit records, and eval evidence work without an API key. An optional live extraction requires the visitor's own Anthropic API key. The key is held in memory for the current tab only, sent directly to Anthropic, and removed when the page is refreshed or closed. A real product would use a secure backend rather than handle API credentials in browser code.
