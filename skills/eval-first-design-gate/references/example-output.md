# Support-ticket triage MVP — Eval & Observability Requirements (v1, 2026-12-16)

*Illustrative example: what the eval-first-design-gate emits for `example-workflow.md`. Planned parameters only: nothing here has been measured, and no metric has been computed.*

## How to read this document
- **Step classes.** **D** (deterministic): code runs a fixed rule, so the same input always gives the same output. **E** (extraction): a model finds a value that has one right answer. **J** (judgement): a model makes a call that careful people could disagree on. A **composite** step mixes classes.
- **Eval surface:** the steps that need checks against blind human labels: J steps and the J parts of composite steps. Each gets an **atom**, its own eval from inputs to verdict. E steps get a lighter **E check**; D steps get a unit test.
- **Scorer:** the model + prompt a step uses. **Rulebook:** the step's written decision criteria. **Verdict:** the step's structured output. **The triple:** Scorer + Rulebook versions, **stamped** on every Verdict so a result can be reproduced and a change traced.
- **Fixture:** a frozen snapshot of a step's inputs, with answers removed, used to re-run the step later. **Gold:** the golden answer, i.e. the reference output a step's output is compared with.
- **Reliability:** does the step give the same verdict when re-run N times on the same input? **Validity:** does its verdict match Gold? Reliability is checked first, but a step can be consistently wrong, so validity must follow. **Adjudication:** walking each disagreement with Gold to decide whether the Rulebook has a gap or the model made an error (**faithfulness**: did the verdict follow what the Rulebook says?).
- **Metrics named.** **Flip rate:** share of items whose re-runs gave more than one verdict. **Fleiss' κ:** agreement among the re-runs beyond chance. **Agreement %:** share of items whose most frequent verdict (the **mode**) equals Gold. **Confusion matrix:** counts of each (Gold, step) verdict pair, showing which verdicts get swapped. **Cohen's κ:** agreement with Gold beyond chance. **Accuracy:** share of outputs equal to the golden answer. **Precision:** share of returned values that are right. **Recall:** share of the values really there that were found. κ: 1 is perfect, 0 is no better than chance.
- **Status words.** `present` (exists), `missing` (a design fix is needed), `deferred` (to build later, on purpose), `blocked` (cannot be built until its Rulebook is written). An atom's rollup (e.g. `not-started`, `reliability-done`, `validity-done`) summarises its parts.
- **Type.** *Fix in design*: a requirement on the step itself, for the team to add to the design. *Build later*: eval apparatus to build once data exists; build order 1, 2, 3 is the suggested sequence.

## 0. Eval coverage (workflow rollup)
3 eval-surface atoms (step 3; step 4, severity part; step 6) — 0 validity-done · 0 reliability-only · 1 blocked (step 6), 2 not started; E checks: 1 (step 2), not started; end-to-end atom: not started.

## 1. Step classification
The flowchart is in `example-workflow.md`; it is not redrawn here.

| # | Step | Class | Eval surface? | Intent (1 line) | Output (type + verdict vocabulary) |
|---|---|---|---|---|---|
| 1 | Capture ticket | D | N | Keep the ticket as received | captured fact: ticket ID, channel, raw text, sender, time |
| 2 | Extract order ID | E (in-product channel: promote to D, §5) | N (E check) | Find the order the ticket is about | captured fact: order ID or `none found` |
| 3 | Classify category | J | Y | Decide what kind of problem it is | verdict: billing / bug / how-to / account-access / `unclear` |
| 4 | Set priority | composite: `D + J + D` (read plan tier · assess severity · look up priority) | Y (severity part) | Decide how urgent it is | verdict: P1 / P2 / P3 / `unclear`; severity (high / medium / low / `unclear`) is not output (§6) |
| 5 | Route | D | N | Send the ticket to auto-reply or a human | verdict: `auto` / `human` |
| 6 | Draft KB reply | J | Y | Answer the customer on the auto path | free-form output: reply + cited KB article |
| 7 | Create records | D | N | Give the customer a reference and the team a tracker ticket | captured fact: customer ticket reference, tracker ticket |

Class census: D ×3 (steps 1, 5, 7) · E ×1 (step 2) · J ×2 (steps 3, 6) · composite ×1 (step 4: D + J + D; counted once, as composite) · eval surface = 3 (steps 3 and 6, and step 4's J part) · E checks = 1 (step 2).

Step 5 is D: its check is a unit test of the routing table, and its correctness rests on steps 3 and 4. The eval effort goes there.

## 2. Per-atom inventory

### Atom: Step 3 Classify category — class J (label) — rollup not-started
| Part | Type | This step | Status |
|---|---|---|---|
| Fixture — frozen, answer-stripped Inputs | Build later (from captured inputs) | ticket text (support tool, by ticket ID) + order status as of ticket time (§4) + chosen category (in-product) | deferred |
| Scorer stamping — model + prompt pinned on the Verdict (the triple) | Fix in design | not stamped in the draft | missing (§6) |
| Rulebook — criteria exist + snapshot/hash | Fix in design | Category guide v1 | present |
| Verdict — structured; output type + verdict vocabulary (incl. abstain) | Fix in design | billing / bug / how-to / account-access / `unclear` | present |
| Gold — blind human labels using the Rulebook (plan: who, how many; representative or stratified) | Build later (before validity) | several labellers, blind to the step's verdicts, using Category guide v1; sample size: team to set (enough items per category to fill the confusion matrix); representative or stratified: team to choose (the choice changes κ) | deferred |
| Reliability — re-run N×: flip rate + Fleiss' κ (no labels) | Build later (order 1) | N: team to set (enough re-runs to see whether verdicts flip) | deferred |
| Validity — mode vs Gold: agreement % + confusion matrix + Cohen's κ | Build later (order 2) | compared by code | deferred |
| Adjudication — walk gaps; faithfulness sorts rulebook-gap vs model-error | Build later (order 3) | owner: team to name | deferred |
- Inputs: ticket text (graded); order status (context); in-product: the customer's chosen category (graded hint, not the answer).  Eval question: does step 3 give the category that careful labellers give with Category guide v1?  Re-check when: Scorer change (model or prompt) → re-run · Rulebook change → re-snapshot + re-run · input drift → refresh the Fixture.

### Atom: Step 4, severity part (Assess severity) — class J (score) — rollup not-started
| Part | Type | This step | Status |
|---|---|---|---|
| Fixture — frozen, answer-stripped Inputs | Build later (from captured inputs) | ticket text (support tool, by ticket ID) | deferred |
| Scorer stamping — model + prompt pinned on the Verdict (the triple) | Fix in design | not stamped in the draft | missing (§6) |
| Rulebook — criteria exist + snapshot/hash | Fix in design | Severity rubric v1 | present |
| Verdict — structured; output type + verdict vocabulary (incl. abstain) | Fix in design | high / medium / low / `unclear` is defined, but severity is not output or stored: only priority is | missing (§6) |
| Gold — blind human labels using the Rulebook (plan: who, how many; representative or stratified) | Build later (before validity) | several labellers, blind to the step's verdicts, using Severity rubric v1; sample size: team to set (enough items per severity level to fill the confusion matrix); representative or stratified: team to choose (the choice changes κ) | deferred |
| Reliability — re-run N×: flip rate + Fleiss' κ (no labels) | Build later (order 1) | N: team to set (enough re-runs to see whether verdicts flip) | deferred |
| Validity — mode vs Gold: agreement % + confusion matrix + Cohen's κ | Build later (order 2) | compared by code | deferred |
| Adjudication — walk gaps; faithfulness sorts rulebook-gap vs model-error | Build later (order 3) | owner: team to name | deferred |
- Inputs: ticket text (graded).  Eval question: does the step rate severity as careful labellers do with Severity rubric v1?  Re-check when: Scorer change (model or prompt) → re-run · Rulebook change → re-snapshot + re-run · input drift → refresh the Fixture.
- The D parts of step 4 (reading the plan tier; the severity × plan-tier lookup) take a unit test, re-run on every change to their code or config. The plan tier as of ticket time is captured (§4).

### Atom: Step 6 Draft KB reply — class J (free-form) — rollup blocked
| Part | Type | This step | Status |
|---|---|---|---|
| Fixture — frozen, answer-stripped Inputs | Build later (from captured inputs) | ticket text (support tool, by ticket ID) + the cited KB article ID + version (§4) | deferred |
| Scorer stamping — model + prompt pinned on the Verdict (the triple) | Fix in design | not stamped in the draft | missing (§6) |
| Rulebook — criteria exist + snapshot/hash | Fix in design | none written yet | blocked |
| Verdict — structured; output type + verdict vocabulary (incl. abstain) | Fix in design | free-form reply + cited KB article; the grader's verdict vocabulary can only be defined with the Rulebook | blocked |
| Rubric grader — output → verdict; calibrated against blind human grades | Build later | needs the Rulebook | blocked |
| Gold — blind human grades on a sample, using the Rulebook (plan: who, how many) | Build later (before validity) | needs the Rulebook | blocked |
| Reliability — re-run N×: flip rate + Fleiss' κ, on the grader's verdicts | Build later (order 1) | needs the grader | blocked |
| Validity — mode vs Gold: agreement % + confusion matrix + Cohen's κ | Build later (order 2) | needs the grader and Gold | blocked |
| Adjudication — walk gaps; faithfulness sorts rulebook-gap vs model-error | Build later (order 3) | needs the Rulebook | blocked |
- Inputs: ticket text (graded); KB articles (graded).  Eval question: does the reply meet the reply criteria, once they are written?  Re-check when: Scorer change (model or prompt) → re-run · Rulebook change → re-snapshot + re-run · input drift → refresh the Fixture.

### E checks
| Step | Inputs (role) | WHAT (metric, why) | REFERENCE BY | COMPARED BY | WHEN | Status |
|---|---|---|---|---|---|---|
| 2 Extract order ID (email channel; the in-product channel too, until it is promoted, §5) | email body (graded); in-product Order ID field (graded) | accuracy, plus precision + recall because `none found` is a valid answer; weigh precision: a wrong order number is costly, a missed one is cheap | one careful person, or the order system | code | Scorer change (model or prompt) → re-run · input drift → refresh the Fixture | deferred |

## 3. End-to-end atom
A few whole tickets, run through steps 1–7, are graded on whether the final category, priority and route are right. Fixture: a few whole-chain tickets (how many: team to set). Rulebook: Category guide v1, Severity rubric v1, the severity × plan-tier table and the routing table. Gold: final category, priority and route, labelled blind. Reliability + Validity on the final output; Adjudication on end-to-end gaps. Status: not started (deferred). Re-check when: as for J. The reply (step 6) joins once its Rulebook exists.

## 4. Day-Zero capture spec
Irreversible: capture now. Every record links to the support tool's ticket ID (the planned data model); no new ID is created.

| Item | Why irreversible | Record schema (mandatory unless marked) | Store | Idempotency key | Stamping | Retention |
|---|---|---|---|---|---|---|
| Step 3 verdict | a model's output at the time cannot be regenerated | ticket_id (str, FK), category (enum incl. `unclear`), model, prompt_version, rulebook_version, created_at (timestamp) | append-only JSONL `traces/step3.jsonl`; single writer: step 3 | ticket_id | the triple: model + prompt version + Category guide version | the ticket's retention period (PII) |
| Step 4 verdicts | as above | ticket_id, severity (enum incl. `unclear`), priority (enum incl. `unclear`), model, prompt_version, rulebook_version, table_version, created_at | `traces/step4.jsonl`; single writer: step 4 | ticket_id | the triple: model + prompt version + Severity rubric version | as above |
| Step 6 verdict | as above | ticket_id, reply (text), kb_article_id, kb_article_version, model, prompt_version, rulebook_version (optional until a rulebook exists), created_at | `traces/step6.jsonl`; single writer: step 6 | ticket_id | the triple: model + prompt version (+ rulebook version once written) | as above |
| Plan tier as of ticket time | the CRM shows only the current plan | ticket_id, plan_tier, read_at | `snapshots/plan_tier.jsonl`; single writer: step 4 | ticket_id | none (not a verdict) | as above |
| Order status as of ticket time | the order system shows only the current status | ticket_id, order_id (optional), order_status, read_at | `snapshots/order_status.jsonl`; single writer: step 3 | ticket_id | none (not a verdict) | as above |

The KB article ID + version the reply cited is captured in the step 6 record.

Reversible: pointer only. The raw ticket is kept by the support tool as received, so it is referenced by its support-tool ticket ID; no copy is stored.

Deferred (reversible, buildable later from the above): the Fixtures, Gold labels, the rubric grader, the reliability and validity harness, the end-to-end set, dashboards and metrics.

## 5. Promote / tighten recommendations
- **Promote step 2's in-product channel to D:** read the Order ID field with code. Frequent (every in-product ticket with the field filled), cleanly specifiable (a structured field), high blast-radius (a wrong order number is costly), and the field holds the answer itself. The email channel is free text: it stays E, with its E check.
- **Not a candidate:** the category the customer picks in step 3. It is the customer's guess at the answer, not the answer, so it stays a graded hint to a J step.
- **Tighten J:** no recommendation yet. Adjudication on steps 3 and 4 will show where Category guide v1 or Severity rubric v1 need clearer criteria.

## 6. Design-change checklist
- [ ] open — Stamp the verdicts of steps 3, 4 and 6 with the triple (model + prompt version + rulebook version), and carry the stamps into step 7's tracker ticket.
- [ ] open — Step 4: Recommend splitting into 4a Assess severity (J) and 4b Compute priority (D). Either way, severity must be stored as its own stamped verdict.
- [ ] open — Snapshot the plan tier and the order status as of ticket time (§4).
- [ ] open — Key every trace and snapshot by the support tool's ticket ID (the planned data model).

## 7. Known limitations
- **Step 6 is blocked:** it has no rulebook, so no rubric grader, no Gold and no checks can be built for it. Its replies are sent automatically, so until then they go out unevaluated.
- Out of scope, per the design notes: legal threats and escalation requests. The router (step 5) cannot see such a signal. Adding it means a new judgement, either as its own step feeding the router or as a criterion in Severity rubric v1, and that judgement would join the eval surface.
- Small-n caveat: results from small Gold samples and few re-runs are directional; state the sample sizes beside every result.
