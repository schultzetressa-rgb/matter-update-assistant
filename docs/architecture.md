# Architecture

How the Matter Update Assistant is put together, and why each boundary sits where it does.

---

## The design constraint

The workflow has an asymmetric cost profile. Getting a date right saves a paralegal two minutes. Getting one wrong can blow a filing deadline, lose a client their case, and put an attorney's license at risk.

That asymmetry drives the whole architecture. A single agent that reads a notice and writes to the calendar would be simpler, faster, and cheaper to run. It would also be unusable, because no firm accepts a system whose worst case is a silent wrong date on a live calendar.

The system is built so that its failure mode is stopping, not guessing.

---

## Three roles, separated on purpose

```mermaid
flowchart TD
    subgraph Router
        R1[Classify the communication]
        R2{Is this a court<br/>notice or order?}
    end
    subgraph Processing
        P1[Read source text]
        P2[Match to an open matter]
        P3[Extract explicit dates only]
        P4[Attach a citation to every value]
        P5[Emit structured candidates]
    end
    subgraph Verification
        V1[Re-read the ORIGINAL source]
        V2[Check each proposed value]
        V3[Independent omission scan]
        V4[Check citation quality]
        V5[Report discrepancies separately]
    end
    subgraph Human
        H1[Resolve or exclude<br/>each flagged item]
        H2[Approve]
    end

    R1 --> R2
    R2 -->|No| X[Reject. No records proposed.]
    R2 -->|Yes| P1
    P1 --> P2 --> P3 --> P4 --> P5
    P5 --> V1
    V1 --> V2 --> V3 --> V4 --> V5
    V5 --> H1 --> H2 --> W[Simulated write to Clio]

    style X fill:#fee2e2,stroke:#dc2626
    style H2 fill:#dbeafe,stroke:#2563eb
    style W fill:#dcfce7,stroke:#16a34a
```

### Router

Decides whether the workflow applies at all. A consultation transcript, a client email, or a billing notice gets rejected outright with no records proposed. Scope enforcement happens before any extraction, so an out-of-scope document never produces a candidate that somebody might approve by reflex.

### Processing

Reads the source, finds the matter, and proposes calendar entries. It operates under eight rules in [`policies/court_order_rules.md`](../policies/court_order_rules.md), each with an ID that agent behavior cites directly.

The load-bearing ones:

- **CO-3, explicit dates only.** A dated candidate exists only when the source states the calendar date outright. The system never computes a deadline from a rule, an interval, or a hearing date. A relative instruction like "opposition due 14 days before the hearing" is preserved as an undated placeholder for a human to complete or drop. Computing that date is legal judgment wearing the costume of arithmetic.
- **CO-5, evidence.** Every proposed value carries an exact source excerpt sufficient to check the date, time, classification, and location.
- **CO-6, conflicts.** When the email says September 22 and the attachment says September 24, both excerpts are preserved and the item is flagged. The system does not pick. Picking would erase exactly the signal the human needed.
- **CO-8, prohibited work.** No legal advice, no case assessment, no deadline calculation, no matter creation, no automatic save.

### Verification

A separate role with its own eight rules in [`policies/verification_rules.md`](../policies/verification_rules.md). Three properties matter:

**It reads the original, not the draft (VR-1).** Verification pulls the complete original email and attachment. It does not treat the processing agent's output or self-check as evidence of anything. A checker that reads a summary can only confirm the summary is internally consistent, which is worthless when the failure is an omission.

**It scans independently for omissions (VR-3).** Rather than confirming the entries it was handed, verification sweeps the source for every explicitly stated court event and filing deadline and accounts for each one. A missed deadline is a cited omission, and it blocks.

**It never silently repairs (VR-5).** Discrepancies, conflicts, and omissions come back as a separate report next to the original output. Verification is not allowed to quietly patch the draft. If it did, the reviewer would eventually learn that the output is always clean and stop reading it, and the human-in-the-loop step would become theater.

One more rule earns its keep: **VR-7, human edits go stale.** When a reviewer edits a value, the prior verification no longer applies to it, and the edited value gets re-verified against the original source before it can become execution-eligible. Otherwise a human typo inherits the system's verified badge.

---

## Policy as versioned files, not prompt text

The processing and verification rules live in `policies/` as markdown with stable IDs, and the running prototype exposes them in the UI.

Rules buried inside a prompt string are invisible to everyone who is not reading the code. When a firm's compliance lead asks "what stops this thing from calculating a deadline," the answer should be a file they can read, not a paragraph somewhere in a system prompt. It also means a rule change is a reviewable diff.

This is the part of the design I would carry into a production build unchanged.

---

## The candidate schema

Every proposed calendar entry conforms to [`data/calendar_entry_schema.json`](../data/calendar_entry_schema.json):

```
candidate_id, matter_id, event_type, summary, date, time, all_day,
court_or_location, exact_citation, source_verification_status,
matter_link_status, duplicate_check_status, status
```

Three separate status fields rather than one overall verdict, because the three questions fail independently:

- `source_verification_status`: is this value supported by the source?
- `matter_link_status`: is this attached to the right case?
- `duplicate_check_status`: does this already exist on the calendar?

An entry can be perfectly extracted and correctly cited while attached to the wrong matter. Collapsing that into a single "verified" flag would hide which check failed, and the reviewer's next action depends entirely on which one it was.

`status` takes one value of `Ready for Review`, `Needs Attention`, or `Excluded`. The execution rule is written into the schema itself: a candidate is execution-eligible only after independent verification passes, every Needs Attention item is resolved or excluded, and the paralegal approves.

---

## State machine

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Rejected: Router says out of scope
    Received --> Processing: Supported source
    Processing --> Verifying: Candidates drafted
    Verifying --> NeedsAttention: Omission, conflict,<br/>duplicate, bad citation,<br/>or no matter match
    Verifying --> ReadyForReview: All findings supported
    NeedsAttention --> ReadyForReview: Human resolves<br/>or excludes each item
    ReadyForReview --> Verifying: Human edits a value<br/>(VR-7: verification is stale)
    ReadyForReview --> Approved: Paralegal approves
    Approved --> [*]: Simulated Clio write
    Rejected --> [*]
```

`Needs Attention` is a hard gate, not a warning label. The approve button stays disabled until every flagged item is resolved or excluded. A warning that sits next to a working button is a warning that gets clicked past.

---

## What is real and what is simulated

| Component | Status |
|---|---|
| Agent orchestration and role separation | Real |
| Policy rules and their enforcement | Real |
| Structured output parsing and validation | Real |
| Eval suite and runner | Real |
| Claude extraction on the Demo Inbox path | Real, using the visitor's own API key |
| Preloaded Review Queue results | Recorded from real runs |
| Gmail routing | Simulated |
| Clio records and writes | Simulated |
| All matters, orders, courts, names | Fictional |

---

## What a production build would change

Honest list, since the prototype cuts corners a real product cannot.

**API key handling.** The browser holds the visitor's key in memory for the current tab. A real product puts inference behind a backend and never lets a credential near client-side code. This was a deliberate tradeoff to keep the demo hosted on GitHub Pages with no server.

**Sequential processing.** Communications process one at a time so each completes verification before the next starts. Fine for a demo, wrong for an inbox with a few hundred notices. Production needs a queue with per-item isolation, and verification failures must not block unrelated items.

**Input coverage.** English plain text only. Real court notices arrive as scanned PDFs, faxes, and images. OCR is the first thing to add, and it introduces a new failure class: the extraction is only as good as the character recognition beneath it, which means citations must point at page and coordinates, not just text.

**Duplicate detection.** Currently compares against the demo calendar entries after the matter is confirmed. Production needs fuzzy matching across a real calendar and a rule for near-duplicates, such as the same hearing moved by one day.

**Audit trail.** The demo shows an activity feed. A production legal system needs an immutable record of who approved what, on which evidence, at what time, retained for the life of the matter.

**Model drift.** Seven evals passing on one model version says nothing about the next one. Production needs the suite running on every model change, with the regression cases from this build as the floor.
