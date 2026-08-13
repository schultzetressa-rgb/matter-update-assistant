# Product decisions

The calls I made building this, the alternatives I passed on, and what I would want to learn before building it for real.

Scope note: this is a prototype built on synthetic data. There are no customers behind these decisions and no usage data. What follows is reasoning and tradeoffs, not validated findings.

---

## 1. Scope the product to the boring half of the job

**Decision.** The assistant reads notices and proposes entries. It does not calculate deadlines, assess cases, create matters, or offer legal advice.

**The alternative.** Deadline calculation is the obvious next feature and the one a demo audience asks for first. Court rules are largely mechanical: opposition due 14 days before the hearing, reply 7 days after that. A model can do that arithmetic.

**Why I passed.** The arithmetic is easy; knowing which rule applies is not. Rules vary by jurisdiction, court, and case type, they shift when a holiday lands in the window, and getting one wrong produces a plausible date on the calendar that nobody questions. That is malpractice territory, and it is a different product with a different liability profile and a different buyer conversation.

Rule CO-3 encodes the line: extract what the source states, preserve relative instructions as undated placeholders, never compute. EVAL-05 tests it.

**The tradeoff.** The product is less impressive in a demo and leaves real work on the table. I took that over a feature whose failure mode is a confident wrong date.

---

## 2. Two agents, because one agent cannot check itself

**Decision.** Processing and verification are separate roles. Verification reads the original source, not the processing output, and cannot silently edit what it reviews.

**The alternative.** A single agent with a self-check step. Cheaper, faster, one less thing to maintain.

**Why I passed.** A self-check inherits the mistake. If the extraction missed the September 25 deadline because the model skimmed a dense paragraph, asking that same model to review its own output on the same context will confirm the same three entries. The check has to come from a fresh read of the source or it is not a check.

EVAL-03 is the proof, and it is also where I learned my test was not testing this. The first version of that eval never gave verification a real omission to find. See [evals.md](evals.md).

**The tradeoff.** Roughly double the inference cost and latency per communication. Worth it here because the cost of a missed deadline dwarfs the cost of a second pass. In a lower-stakes workflow I would not spend it.

---

## 3. Verification reports, it does not repair

**Decision.** When verification finds a discrepancy, it returns the finding next to the processing output. It never patches the draft.

**The alternative.** Auto-correct the entry and show the human a clean result. Better-looking output, fewer flags, faster review.

**Why I passed.** This one is about the human, not the model. If the system always presents clean output, the reviewer learns within a week that approving without reading is safe, and the human-in-the-loop step becomes a button. The moment that happens, every safety property in the design evaporates, because the whole architecture rests on a person actually looking.

Showing both outputs keeps the reviewer's attention pointed at the places where the system disagreed with itself, which is exactly where a human is worth the interruption.

**The tradeoff.** More visible friction and a review that takes longer. This is the decision I am least sure about and the first thing I would test with real paralegals. There is a version of this where the flag volume is high enough that reviewers start rubber-stamping the flags themselves, which would be the same failure by a different route.

---

## 4. Blocking gates instead of warnings

**Decision.** Anything unresolved leaves the item ineligible for execution. The approve button is disabled until every flagged item is resolved or excluded.

**The alternative.** Warn and allow. Trust the professional to make the call.

**Why I passed.** A warning beside an enabled button is a warning that gets clicked past under time pressure, and time pressure is the normal operating condition for the person doing this job. If the system has genuinely detected something it cannot resolve, the correct interface is a stop, not a note.

Excluding an item is always available, which keeps the human in control. It just requires an explicit action rather than inattention.

**The tradeoff.** A rushed user hits a wall instead of a nudge. Acceptable here given what is on the other side of a wrong date.

---

## 5. Policy as versioned files

**Decision.** Processing and verification rules live in `policies/` as markdown with stable IDs, visible in the running product.

**The alternative.** Encode the rules in the system prompt, which is where they usually end up.

**Why I passed.** Legal software gets bought by people who need to explain it to a risk committee. "What stops this from calculating a deadline" needs an answer that is a readable file, not a paragraph buried in a prompt string. It also makes a rule change a reviewable diff instead of an invisible edit.

**The tradeoff.** Some duplication between the policy files and agent behavior, which has to stay in sync. Worth it. This is the piece of the design I would keep unchanged in production.

---

## 6. Citations sit next to the value, not behind a link

**Decision.** Every proposed value displays the exact source excerpt inline.

**The alternative.** A link back to the source document, or a confidence score.

**Why I passed.** Confidence scores push the judgment back onto the user without giving them anything to judge with. A paralegal cannot act on 0.87. They can act on the sentence the date came from, in about two seconds, which is faster than opening the original and hunting for it.

VR-4 treats a citation that does not contain the value as a failure in its own right, because a wrong citation is worse than none. It carries the appearance of evidence.

**The tradeoff.** More screen real estate per entry and a denser interface. Fine, since the review screen is the product.

---

## 7. Three status fields instead of one

**Decision.** Each candidate tracks `source_verification_status`, `matter_link_status`, and `duplicate_check_status` separately.

**Why.** The three questions fail independently, and the reviewer's next action differs completely depending on which one failed. A perfectly extracted, correctly cited entry attached to the wrong matter needs a matter fix, not a re-read of the source. A single "verified" flag would hide which check failed and make the human do the diagnosis the system already did.

---

## What I would want to learn before building this for real

The open questions, in rough priority order.

1. **What is the flag rate on real notices, and where does rubber-stamping start?** The entire design rests on reviewers reading the flags. If real-world documents flag at 40%, the review burden may exceed the manual work being replaced, and decisions 3 and 4 both need revisiting.
2. **Does the citation-inline pattern actually speed up review?** Measurable directly: time to approve, with and against the current manual process.
3. **Where do paralegals disagree with the system's stops?** Every disputed stop is either a rule that is too tight or a genuine edge the rules missed. Both are useful; they lead to opposite fixes.
4. **What breaks with OCR in the path?** Real notices are scanned. Once the text layer is imperfect, citation quality becomes a harder problem and VR-4 needs to point at page coordinates rather than text.
5. **Who is the buyer, and does the safety story sell?** Everything in this design trades capability for defensibility. That is the right trade if firms buy on risk. If they buy on time saved per matter, a competitor that calculates deadlines wins the demo, and the wedge has to be argued differently.
