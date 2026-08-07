# Matter Update Assistant

Matter Update Assistant is an AI prototype for legal operations teams. It reads fictional court notices and prepares calendar updates for a Lead Paralegal to review.

**[Try the live prototype](https://schultzetressa-rgb.github.io/matter-update-assistant/)**

## The problem

Paralegals spend time reading court notices, finding the right matter, and entering hearings and filing dates by hand. This work is repetitive, and a missed or incorrect date can have serious consequences.

## What I built

The prototype:

- Reads a court notice or scheduling order
- Matches it to a fictional open matter
- Finds dates that are clearly written in the source
- Prepares calendar entries with supporting quotes
- Checks the work a second time for errors or missed dates
- Flags unclear, conflicting, or duplicate information
- Requires a person to review everything before any simulated update

## Try the demo

Open the **Review Queue** and choose:

- `ORD-2001` for a completed happy path that is ready for review
- `ORD-2008` for a possible duplicate that needs a human decision
- `ORD-2016` for an unsupported item that is rejected safely

You can also open **Demo Inbox** to process a new fictional order and **Evals** to see how the prototype was tested.

## Important safety choices

- The assistant never approves its own work.
- It only uses dates clearly stated in the source.
- It does not calculate legal deadlines.
- Every proposed entry includes a supporting quote.
- Unclear or risky items are blocked until a person resolves them.
- All names, cases, courts, emails, and records are fictional.

## How I tested it

The prototype includes seven passing test cases. They cover a normal order, a missing matter match, a missed deadline, conflicting dates, relative deadlines, a possible duplicate, and an unsupported communication.

Testing found problems with decision consistency, duplicate handling, citations, parsing, and test setup. I fixed those issues and reran the tests. The results shown in the prototype are regression results, not flawless first attempts.

## What this project shows

This project shows how I:

- Turn a high-risk workflow into a focused product
- Decide what AI should do and what people must control
- Design clear review, refusal, and error states
- Build a working prototype
- Test important edge cases and improve the product from failures
- Explain limitations honestly

## Prototype limits

This is a portfolio prototype, not a production legal system. Gmail and Clio are simulated, all data is fictional, and it does not provide legal advice. It supports English text only and does not read scanned PDFs, handwriting, or other languages.

The preloaded demo works without an API key. Running a new AI extraction requires the visitor's own Anthropic API key, which is saved in that visitor's browser and sent directly to Anthropic.
