---
name: "eval-first-design-gate"
description: "Use when designing or finalizing a new multi-step workflow, pipeline, or agentic system before building it — a gate that classifies each step as deterministic, extraction or judgement and produces an eval & observability requirements spec, so only the data you can't recreate is captured on day zero."
license: Apache-2.0
metadata:
  author: "Siddharth Shah"
  version: "1.1"
---

# Eval-first design gate

A **design-review gate** at the **draft-workflow -> build** seam. It descends from two established disciplines: *design for testability* (software) and *observability / instrumentation-first* (ML and data systems). It **consumes** a workflow's design, **classifies** it, **recommends** fixes, and **produces an eval & observability requirements spec** — all **before** the design is frozen or any skill is built. Its recommendations are engineered so that each step can later be evaluated as Anthropic's published eval guidance recommends (see How each class is checked).

It is the LLM-workflow cousin of writing tests by default: you do **not** build the evals upfront. You design each step so it *can* be evaluated later, and you specify + capture the data you can't recreate.

**Segregation of concerns:** this gate does **not** design the workflow (upstream concern) and does **not** edit the design doc (the author owns that and decides what to incorporate). It classifies, recommends, and specifies.

**Comprehensive spec, minimal build (hold both):** the output doc should be *comprehensive* — fully specify everything you set up. What you set up on day zero is deliberately *minimal* (only the irreversible). Comprehensiveness is about the completeness of the spec, never about capturing or eval'ing everything.

## When to use / not use
- **Use:** designing or finalizing any new multi-step workflow, pipeline, or agentic system, before building it.
- **Don't use:** single-step or one-off tasks. Running this ceremony on a trivial task is itself over-engineering.

## Guardrails (non-negotiable)
- Simple, not simplistic; elegance and efficiency over completeness of what you *build*.
- No over-engineering in what you build: minimal day-zero capture, evals on demand.
- The gate recommends; the author disposes. Recommendations are tracked to closure, not silently applied.

## Vocabulary (the spine)
One nomenclature across the design doc, this gate, and the evals built later, so nothing needs translating at build time. Every term is defined here once; later sections use it.
- **Layer A — the module under test** (the live production step; the eval **observes** it, never rebuilds it): **Inputs · Scorer** (= model + prompt) **· Rulebook** (the step's written decision criteria) **· Verdict** (the step's structured output).
- **Layer B — the evaluator** (read-only; this is what gets **built**): **Gold** (the golden answer: the reference output a step's output is compared with) **· Reliability** (consistency: does the step agree with itself on identical input?) **· Validity** (agreement with Gold: does it agree with the truth?) **· Adjudication** (walking each disagreement with Gold), plus the **Fixture** (a frozen, answer-stripped snapshot of Inputs).
- **The triple** = **Scorer (model + prompt) + Rulebook** — pinned and **stamped on every Verdict** so a result is reproducible and any drift is attributable.
- **Eval surface** = the steps that need blind-label checks: **J** steps and the **J parts** of composite steps (classes: Classifying steps).
- **Atom** = one eval-surface step's eval, end to end (Layer B observing Layer A on a Fixture).
- **Checks and metrics** (who makes Gold per class, what is compared, when to re-check): defined once, in How each class is checked.

## Classifying steps — classes, boundary rule, examples, levers

The only place the classes are defined. The classes are this skill's own; how each is checked is in How each class is checked.

### The classes
1. Is the step a fixed transform **executed by code**? → **D**.
2. If not, a model does it: does a single right answer exist that careful people would agree on? Yes → **E**; no → **J**.

| Class | Who does the work | One right answer? | Output can be |
|---|---|---|---|
| **D** (deterministic) | code | yes, by construction | anything |
| **E** (extraction) | model | yes | a value, a label |
| **J** (judgement) | model | no | a label, a score, free-form output |

- D needs well-defined rules **and** execution by code; a crisp rule applied by a model is E. D means reproducible, not correct.
- A D rule can replace a judgement (e.g. a keyword list that assigns ticket categories). It stays D, but its unit test checks only that the code follows the rule, never whether the rule gives the answers careful people would give: before trusting it, check its outputs against blind human labels on a sample, and again when the rule changes or the inputs drift.
- Output format (value, label, score, free-form) is a separate axis: it picks the metric, not the class.
- A J step is itself an LLM judge running in production.

**Boundary rule:** classify the **operation** by how it runs, not by the label on the box or how the spec reads. **D only if code executes a fixed, specified transform** (a formula, a pinned field mapping, a schema'd API read, a lookup table); if the model infers / parses / matches at runtime, it is E or J, however crisp the rule. Copying a customer-entered value as-is is D, and copies its errors too. **Composite** steps (e.g. a D read, a J judgement and a D lookup in one box): decompose and classify each part; the gate recommends a split, never mandates one.

**Examples (a support-ticket workflow).** D: store the ticket as received; read the plan from the CRM through its API; look up priority in a severity × plan-tier table; route by a routing table. E and J: the table below, which also shows that output type does not decide the class.

| Output type | E (one right answer) | J (careful people disagree) |
|---|---|---|
| A value | the order number written in the email | a one-line summary of the customer's problem |
| A label | which language the email is in | the ticket's category |
| A score / grade | — | severity high / medium / low |
| Free-form | — | the drafted reply |

### Two levers
- **Promote E → D:** move an E step's rule into code, so the cheapest check applies. Only E steps qualify.
- **Tighten J:** clearer criteria in its Rulebook; the step stays J.

**Promote-to-D decision rule** (for step 3 of the pass; E steps only): promote an E step to D only when it is **(high-frequency) AND (cleanly specifiable — a structured source, not free text) AND (error-prone OR high blast-radius)**, and the structured value is the answer itself, not someone's guess at it (an order number typed into a field qualifies; a category the customer picked from a list does not). A high-volume structured-source read that corrupts a source-of-truth is the strongest candidate; a free-text read (an email body) cannot be made deterministic and stays E — check it instead.

## Required inputs (halt if any are missing)
1. A **step-level flowchart** of the proposed workflow.
2. The workflow's **design doc / spec** — so the gate evaluates the design holistically, not just the boxes.
3. A **per-step I/O contract** — **one line per step is enough** (not a high-fidelity spec). This is the material the gate classifies against, so without it the pass is guesswork:
   - **Intent** — the one decision or output the step exists to produce.
   - **Inputs** — the data source(s), and for each, its **role**: **graded** (the verdict may depend on it) or **context** (recorded-only, must never move the verdict). *Role is the author's design intent — distinct from, and an input to, the gate's own D/E/J classification.*
   - **Output(s), typed** — a **verdict** (a label or score from a fixed set: binary, categorical or ordinal; give its **verdict vocabulary**, the exact allowed values including the abstain value, e.g. `unclear`, and when it fires), a **captured fact** (a recorded value), or a **free-form output** (open text, e.g. a drafted reply).
   - For each **J** step: the **rulebook / decision criteria** it applies, or an explicit **"none written yet."** A rulebook is required for every J step.
4. If a **data model / schema** is already planned, that too — so capture specs reuse existing IDs instead of forking a parallel schema.

**Halting rule — push back, don't guess.** If a step's **intent, inputs, or outputs** are missing or too vague to classify, ask the author for that one-line contract and **halt — no partial pass**: the gate cannot honestly classify a step or mark its eval surface without them. A missing **rulebook is accepted gracefully** ("none yet") → the step is still classified (J), and its status is **`blocked`** (class and status are separate axes); it routes to **Known limitations** as not-yet-evaluable, never a hard halt. Keep every ask proportionate — one line per step — so the gate stays cheap enough to actually get used.

## The pass
1. **Validate** the inputs are present.
2. **Classify** each step: D / E / J (Classifying steps), reading each step's I/O contract as the basis. Decompose composite steps and classify each part. *(The author supplies intent + input roles + output type; the D / E / J class is the gate's own call.)*
3. **Promote / tighten** (the two levers): for each E step, can it be promoted to D (decision rule above)? For each J step, can its criteria be tightened? Prefer *eliminating* an eval surface over eval'ing it forever.
4. **Mark the eval surface** (Vocabulary): only **J** steps and the **J parts** of composite steps need the (expensive) blind-label machinery: one atom each. **E** steps get an **E check** (accuracy against a golden answer); **D** steps a unit test. Don't eval D; don't build blind-label machinery for E.
5. **Evaluability check** per eval-surface step: is its **Verdict** **structured**, **stamped** with the **triple** (`model` + `prompt`/`rulebook version`), with a defined **verdict vocabulary** (or, for free-form output, a rubric to grade against)? If not, that's a design fix to recommend. For each, capture: the **question its eval answers**, its **Gold** source, and its **check** from How each class is checked. Reliability before validity.
6. **Day-Zero capture, by the reversibility test:** capture now *only* the irreversible; defer the reversible. Specify each capture concretely in the output (schema, store, linkage — see Output).
   - **Irreversible -> capture now:** any input value **no existing system keeps as it was** (e.g. a record showing only its current value: snapshot it at run time), and each eval-surface step's **Verdict** stamped with the **triple**. Append-only, single-writer per store. If a system keeps the value as received, store its ID, not a copy.
   - **Reversible -> defer:** the eval harness, **Gold** labels, dashboards, metrics. Buildable later from captured inputs; building them day zero is the over-engineering to avoid.

## How each class is checked

The only place the checks and metrics are defined; the output template takes each step's check from here. They map onto the grader types in Anthropic's published eval guidance.

### The two questions, in order
Every check answers reliability, validity or both (Vocabulary), in that order. Reliability gates validity: a step that changes its answer gives no stable output to compare. It is never sufficient: consistent ≠ correct, and a consistently wrong step is caught only by validity.

**Who compares** (Anthropic's grader families): **code-based** (exact or string match, unit tests: fast, cheap, reproducible, but rigid); **model-based** (an LLM grades against a rubric; handles free-form output; must itself be calibrated against human grades); **human** (most flexible, slow and expensive; makes Gold and calibrates model-based graders). Sources: Anthropic, *Demystifying evals for AI agents*; Anthropic docs, *Define success criteria and build evaluations* (develop tests).

**Cheapest-check rule (every step):** "choose the fastest, most reliable, most scalable method" (Anthropic docs): code before model before human, as long as the check can actually judge the step.

### Check table
| Class | Reliability: what is re-run · metric | Validity: reference by · compared by · metric | Re-check when |
|---|---|---|---|
| **D** | none (code is reproducible) | the spec · code · unit test pass/fail; a rule that replaces a judgement: also blind human labels on a sample | every change to its code or config (that case: also input drift) |
| **E** | optional diagnostic: repeat runs (random vs systematic errors) | one careful person or a system of record · code · accuracy; precision + recall when "nothing found" is valid or several values can be returned | Scorer change (model or prompt) → re-run · input drift → refresh the Fixture |
| **J**, label or score | **first:** the step, N× on identical inputs · flip rate + Fleiss' κ (no reference needed) | Gold: several blind labellers using the Rulebook · code · agreement % + confusion matrix + Cohen's κ (each item's mode verdict vs Gold); then adjudication | Scorer change (model or prompt) → re-run · Rulebook change → re-snapshot + re-run · input drift → refresh the Fixture |
| **J**, free-form | as above, on the grader's verdicts | blind human grades on a sample · a rubric grader, calibrated against those grades, turns each output into a verdict · the same metrics | as above |

- **J starts with reliability** because its Gold is expensive and a reliability check needs no labels: a cheap first filter, never a sufficient one. Validity must follow.
- **E goes straight to accuracy:** per-run accuracy against a definite reference already includes the run-to-run noise.
- **Faithfulness**, used in adjudication: does the verdict follow what the Rulebook says for that case? It sorts a rulebook gap (fix the Rulebook) from a model error (fix the prompt or model).
- **Gold plan (J):** who labels; how many (enough items per verdict class to fill the confusion matrix); representative (mirrors production) or stratified (enough of each class to see confusions), a choice that changes κ. **N re-runs:** enough to see whether verdicts flip. The team sets the numbers.
- In the worked example, step 3 (a label) is compared by code with Gold; step 6 (free-form) is first graded against its rubric, then the same metrics apply.

### Metrics
One line each: what it answers · what it misses (and which metric covers that). Never report a raw number alone, or its chance-corrected version alone.

*Reliability (J):*
- **Flip rate** (share of items whose N runs gave more than one verdict): did the step waver? · misses how far it wavered (Fleiss' κ) and whether it is right (validity).
- **Fleiss' κ** (agreement among the N runs beyond chance): how steady is it, net of chance? · misses which verdicts it flips between, and correctness (validity).

*κ (kappa), defined once:* (observed agreement − chance agreement) ÷ (1 − chance agreement); 1 perfect, 0 no better than chance. Fleiss' κ treats the N runs as raters; Cohen's κ compares two raters, here the mode verdict and Gold. κ moves with the class mix of the sample.

*Validity (J):*
- **Agreement %** (share of items whose mode verdict, the most frequent of its N runs, equals Gold): how often is it right? · misses free wins from a common class (Cohen's κ) and which verdicts get confused (confusion matrix). The mode reflects a single production run only once the flip rate is low; that is why reliability gates validity.
- **Confusion matrix** (counts of each Gold × step verdict pair): which verdicts get swapped? · gives no single score (agreement %, Cohen's κ); sparse with few items.
- **Cohen's κ** (agreement with Gold beyond chance): is the agreement skill rather than a common class? · misses which errors occur (confusion matrix).

*Extraction (E):*
- **Accuracy** (share of outputs equal to the golden answer): is it right? · misses which kind of miss when "nothing found" is valid or several values can be returned (precision, recall).
- **Precision** (share of returned values that are right): is what it returns right? · misses values it failed to find (recall).
- **Recall** (share of the values really there that it found): did it find them? · misses wrong values it returned (precision).

Flip rate and agreement % have no single source. κ: Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37–46. doi:10.1177/001316446002000104 · Fleiss, J. L. (1971). Measuring nominal scale agreement among many raters. *Psychological Bulletin*, 76(5), 378–382. doi:10.1037/h0031619

## Output — the Eval & Observability Requirements doc (emit in the template below)

Produce **one standalone, trackable, dated doc**, **co-located with the workflow's design doc** (beside it / in the project's briefs area; a global folder only if the workflow has no project), written **separately** from the design doc (segregation). Use the Vocabulary spine terms, and define every term the doc uses in its reading guide, so the doc stands alone when forwarded to readers who have not seen this skill.

**Two rules that shape the whole doc:**
- **Fix in design vs build later (Layer A vs Layer B).** In the doc, label Layer-A lines *Fix in design* and Layer-B lines *Build later*. Layer-A lines are **requirements/checks on the existing step** (design fixes — is it stamped? is the verdict vocabulary defined?), **not** things the eval builds. Layer-B lines are the **buildable** eval apparatus. "What's missing" that needs *building* is almost all Layer B.
- **Status vocabulary** — every inventory line carries exactly one: **`present` · `missing` · `deferred` · `blocked`** (`blocked` = its rulebook/criteria aren't written yet). Status is recorded at the **part** level and rolls up: **part → atom (per step) → workflow**.

**Build-order** (cheapest & minimal first — this is the default priority when the author picks what to build; it is the reversibility + reliability-first rule, not a preference): **irreversible capture → reliability → validity → adjudication → end-to-end → dashboards.**

The gate **specifies** checks; it does not compute them: name each metric and the data that makes it computable later (N re-runs, the Gold plan, trace fields), never metric values or made-up results.

Emit the doc in this shape (**adaptive**: only eval-surface steps (J steps and J parts) get an atom table, and E steps one line each in the E-checks block; a workflow with no eval surface says so honestly rather than printing empty forms):

```
# <workflow> — Eval & Observability Requirements (v<n>, <date>)

## How to read this document
<one line each, in plain words, for every term this doc uses: the step classes (D / E / J); eval surface; atom; Fixture; Scorer, Rulebook, Verdict, the triple (stamping); Gold; reliability, validity, adjudication; each metric named; the status words and rollups; Fix in design vs Build later.>

## 0. Eval coverage (workflow rollup)
<one line: N eval-surface atoms — x validity-done · y reliability-only · z blocked; E checks: m; end-to-end atom: <status>.>

## 1. Step classification  (one row per step — a structured census, not the flowchart re-drawn)
From the input flowchart; one row per step so classes can be counted and the eval surface filtered.
| # | Step | Class | Eval surface? | Intent (1 line) | Output (type + verdict vocabulary) |
|---|---|---|---|---|---|
| 1 | <step> | D / E / J (composites: name the parts, e.g. `D + J + D`) | Y if J or has a J part | <intent> | verdict <vocab> / captured fact / free-form output |
<Class census: D ×_ · E ×_ · J ×_ · composite ×_ (a composite counts once, as composite; its parts are named in its row) · eval surface (J steps + J parts) = _ · E checks = _. Per-step input roles (graded/context) live in each atom and E check (§2), not here.>

## 2. Per-atom inventory  (eval-surface only — J steps and J parts; one atom each)
### Atom: <step> — class J (<label|score|free-form>) — rollup <not-started|traces-captured|reliability-done|validity-done|adjudicated|blocked>
| Part | Type | This step | Status |
|---|---|---|---|
| Fixture — frozen, answer-stripped Inputs | Build later (from captured inputs) | <source> | <status> |
| Scorer stamping — model + prompt pinned on the Verdict (the triple) | Fix in design | <stamped?> | <status> |
| Rulebook — criteria exist + snapshot/hash | Fix in design | <doc / "none yet"> | <status> |
| Verdict — structured; output type + verdict vocabulary (incl. abstain) | Fix in design | <vocab> | <status> |
| Gold — blind human labels using the Rulebook (plan: who, how many; representative or stratified) | Build later (before validity) | <plan> | <status> |
| Reliability — re-run N×: flip rate + Fleiss' κ (no labels) | Build later (order 1) | <N: plan> | <status> |
| Validity — mode vs Gold: agreement % + confusion matrix + Cohen's κ | Build later (order 2) | — | <status> |
| Adjudication — walk gaps; faithfulness sorts rulebook-gap vs model-error | Build later (order 3) | <owner> | <status> |
- Inputs: <each input + role (graded / context)>.  Eval question: <one line>.  Re-check when: <from the check table>.
- Free-form output: add a row *Rubric grader — output → verdict; calibrated against blind human grades* (Build later), before Reliability.
### Atom: <next eval-surface step> …
### E checks  (E steps only; one line each)
| Step | Inputs (role) | WHAT (metric, why) | REFERENCE BY | COMPARED BY | WHEN | Status |
|---|---|---|---|---|---|---|
| <step> | <inputs> | <accuracy / + precision & recall> | <person / system of record> | code | <triggers> | <status> |

## 3. End-to-end atom  (the composed workflow — ONE atom over the whole chain)
A thin eval that runs a few real cases through **all** steps and grades the **final** output against a final **Gold** verdict — it catches error-compounding that per-step atoms miss. Same part structure as a step-atom (Fixture = a few whole-chain cases; Rulebook = the final-decision criteria; Gold = final-verdict labels; Reliability + Validity on the final output; Adjudication on end-to-end gaps). Status + re-check triggers as above.

## 4. Day-Zero capture spec  (the irreversible only)
<for each irreversible item — input values no existing system keeps as they were, and each eval-surface step's stamped Verdict trace — specify: record schema (fields + types, mandatory/optional); store (path, append-only JSONL, single-writer owner); idempotency key; linkage to the existing data model (reuse IDs/foreign keys); stamping = the triple (model + prompt/rulebook version); retention.>
<for inputs an existing system keeps as received: the pointer (its ID) only, no copy.>
<then list what is explicitly DEFERRED (the reversible: harness, Gold, dashboards), so scope is honest.>

## 5. Promote / tighten recommendations
<E steps worth promoting to D, each with its frequency × specifiability × stakes rationale and the answer-not-guess check; J steps whose criteria should be tightened.>

## 6. Design-change checklist  (Fix in design; open → closed)
<missing triple-stamps, unstructured Verdicts, undefined verdict vocabulary, undefined input roles, composite steps whose J part is not recorded as its own verdict (recommend a split; never mandate one), schema linkages — tracked open → closed (closed = incorporated into the design doc).>

## 7. Known limitations
<blocked atoms (no rulebook yet) and why; steps not yet evaluable; small-n caveats.>
```

The author decides what to incorporate and where — this is an **inventory**, not a mandate; the build-order above is the suggested priority, anchored to "cheapest & minimal to get a signal first."

## Worked example
`references/example-workflow.md` is an illustrative support-ticket triage draft submitted to the gate; `references/example-output.md` is what the gate emits for it.

## Why it works
Labels and harnesses are reversible — buildable any time from captured inputs. Ephemeral inputs and a given model's outputs-at-the-time are **not** — skip them at the start and they can never be regenerated. So the gate forces only the irreversible capture upfront, fully specified; everything else waits for a real reason and enough data to eval.