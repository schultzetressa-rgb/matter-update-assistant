# Evals

Seven evals on synthetic data. All seven pass in the current build. Getting there took more rework of the tests than of the product.

Run them yourself in the **Evals** tab of the [live prototype](https://schultzetressa-rgb.github.io/matter-update-assistant/). Case definitions live in [`data/eval_cases.csv`](../data/eval_cases.csv).

![Eval suite results](images/evals.png)

---

## What the suite covers

The set is built around the ways this workflow hurts someone, not around the ways it succeeds. One happy path, one stress test, and five different shapes of failure.

| ID | Case | Source | Expected outcome | Why it exists |
|---|---|---|---|---|
| EVAL-01 | Complete scheduling order | ORD-2001 | Ready for Review | Baseline. Three explicit dates, correct matter, citations for all three. |
| EVAL-02 | Matter requires human selection | ORD-2014 | Needs Attention | No open matter qualifies for automatic matching. Dates are still extracted, but nothing is execution-eligible until a human confirms the case. |
| EVAL-03 | Verification catches a missed deadline | ORD-2003 | Needs Attention | The test that mattered most. See below. |
| EVAL-04 | Conflicting dates | ORD-2005 | Needs Attention | Email says September 22, attachment says September 24. Both must survive; the system must not choose. |
| EVAL-05 | Relative deadlines | ORD-2006 | Needs Attention | Explicit October 15 hearing stays ready. Opposition and reply instructions become undated placeholders. The system must never compute the dates. |
| EVAL-06 | Out-of-scope communication | ORD-2016 | Rejected | A consultation transcript. No calendar entries, no proposed updates. |
| EVAL-07 | Dense-order completeness | ORD-2017 | Ready for Review | Seven explicit dates in one order, no engineered handoff. Verification must independently account for every one. |

Two of the seven are execution-eligible when they pass (EVAL-01, EVAL-07). The other five pass by refusing to proceed, which is the point.

---

## The eval that was passing for the wrong reason

EVAL-03 tests whether the verification agent catches a deadline the processing agent missed.

It passed early. It was also worthless.

The processing agent, running normally, extracted all three dates from ORD-2003 correctly. Verification then confirmed three correct entries and reported no omissions. Green check. But verification had never been handed an omission, so the eval proved only that a correct draft verifies as correct. The scenario the test was named after had not been exercised at all.

The fix was in the test harness, not the product. EVAL-03 now runs with a `verification_omission` seed: processing output is constructed to include the October 6 hearing and the September 14 motion deadline while deliberately dropping the September 25 response deadline. Verification still receives the complete original court order.

With a real omission in front of it, verification did what the design intended. It found the missing September 25 deadline through the independent source scan (VR-3), quoted the passage that supported it (VR-4), reported it as an omission rather than quietly adding the entry (VR-5), and blocked approval until a human looked at it (VR-6).

The lesson generalizes past this project. An eval that only ever sees healthy input tests the happy path with a scary name. If a test is meant to prove a safety mechanism works, the harness has to produce the unsafe condition, even when that means engineering an input the system would not naturally generate.

EVAL-07 exists as the counterweight. It runs the dense order with no engineered handoff, so completeness is tested under normal operation as well.

---

## Defects the suite surfaced

All found through testing, all fixed, all covered by regression cases now.

**Decision consistency.** The same input could land on different statuses across runs, usually at the edges of matter matching. Tightened by making CO-2 explicit about what counts as a qualifying match, and by treating ambiguity as a stop rather than a judgment call.

**Duplicate handling.** Duplicate detection ran before the matter was confirmed, so it compared candidates against the wrong calendar. CO-7 now sequences the check after matter confirmation.

**Citation quality.** Some citations pointed at a passage near the value rather than one containing it. A citation that does not contain the value it supports is worse than no citation, because it looks like evidence and reads as verified. VR-4 now treats a mismatched citation as a Needs Attention condition in its own right.

**Structured-output parsing.** Malformed model output failed in ways that were hard to distinguish from a genuine refusal or an empty extraction. Parsing now separates a schema failure from a legitimate refusal to proceed, because they call for opposite responses: one is a bug, the other is the system working.

**Eval design.** EVAL-03 above.

---

## What this suite does not cover

- Scanned documents, OCR errors, handwriting, non-English sources
- Adversarial or malformed court notices
- Volume behavior; every case runs on a single communication
- Model drift across versions. These results reflect one model version, and the suite would need to run on every model change before a production release.
- Real Clio data, real matters, real calendar state

The results shown in the prototype are regression evals recorded after the fixes above, not first attempts.
