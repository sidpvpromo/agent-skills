---
name: create-learning-plan
description: "Use this skill whenever creating a new structured, multi-session learning plan or course, or standardizing/retrofitting an existing one. Triggers include: 'create a learning plan for X', 'build a course on Y', 'standardize this learning track', 'apply the learning plan standard', or any request for chapter-based, multi-session domain learning. Do NOT trigger for single-session ad hoc explanations or quick lookups — those stay lightweight and use the learn skill instead. This skill defines general learning principles, evidence-grounded scoping, domain-adaptive concept-teaching lenses, diagnostic-first chapter architecture, epistemic tagging, and lightweight session-to-session continuity — deliberately avoiding a heavy multi-artifact system per track by reusing the existing session-notes skill rather than duplicating its job."
license: Apache-2.0
metadata:
  author: "Siddharth Shah"
  version: "1.3"
---

# Learning Plan Authoring Standard — Skill

## Why This Skill Exists

This skill was synthesized from comparing two working models: an evidence-grounded, diagnostic-first single-file learning plan against a heavier, multi-artifact course-authoring governance model. Neither alone was right. This skill keeps what each got right and discards what added overhead without adding value.

**Adopted from the multi-artifact model:** knowledge-debt/refactor awareness, a Concept Index for terminology discipline, a domain-adaptive multi-lens concept-teaching checklist, and extracting reusable frameworks separately from explanatory content.

**Deliberately declined:** a separate Handbook / Playbook / Knowledge Graph authored per track. These are real and valuable, but they are periodic *synthesis* jobs that run across accumulated session notes later — not something this skill authors live, chapter by chapter.

**Also out of scope, deliberately:** the two-tier federated Concept Index model (a domain-scoped index plus a shared common upper layer with a promotion rule). Some learners maintain that kind of system; this skill doesn't govern it.

**Kept from the evidence-grounded model:** honest Strong/Partial/Gap scoping against real evidence, an explicit Ownership Expectation tag (Own / Fluency / Peripheral) so "must understand deeply" is never conflated with "must personally execute," and a diagnostic-first live-teaching protocol where every module opens with a calibration probe and depth is decided in real time.

---

## Relationship to Other Skills in This Ecosystem

- **session-notes skill** — use unchanged, whenever the learner manually invokes it. It already owns concept-naming consistency and per-session correction/knowledge-debt logging (Section III misconceptions, Section V Knowledge Debt table, Section VIII Artifact Impact). This skill does not duplicate any of that, and does not auto-trigger it — see the note on manual triggering below.
- **learn skill** — remains the right tool for single-session, non-track explanations. This skill should not fire on those.

**On manual triggering:** session-notes generation and Course State updates are triggered by the learner, at a time of their choosing. This standard does not prescribe or auto-trigger an end-of-session workflow. When the learner does invoke session-notes generation, use the existing session-notes skill as-is.

---

## General Principles of Learning

These pedagogical commitments apply across every step below, independent of domain:

1. **Why before how.** Before presenting a definition, formula, or mechanism, build the learner's intuition for why the concept exists and why it matters. A learner who understands the motivating problem retains the mechanism far better than one who memorizes the mechanism first and is told the motivation afterward.
2. **Application-based recall, not memorization.** Every Must Have and review question should test whether the learner can *use* a concept in a new, unseen scenario — not whether they can recite its definition. Prefer "given scenario Y, would you reach for X or Z, and why" over "define X." Recall should be a byproduct of having applied the concept, not a memorization target in itself.
3. **One consistent example across the whole course, by default.** Introduce a single, sufficiently rich scenario at the start of the track and return to it across every chapter, rather than a new example per chapter or module. This removes the repeated cost of learning a new scenario's context before learning the concept itself, and lets the learner see how concepts interact within one coherent mental model over time. Deviate only when a specific module's concept genuinely cannot be illustrated within it — and even then, prefer extending the same running scenario over introducing an unrelated one.

(Note: this raises the earlier per-chapter default to a per-course default — one example for the whole track is now the baseline, per-chapter variation is the exception.)

---

## STEP 0: Scope & Trigger

Applies when building a NEW multi-session structured learning plan/course (a "track"), or standardizing an existing one. If genuinely unsure whether a request is a track vs. a one-off explanation, ask — don't default to the heavy path.

---

## STEP 1: Evidence-Grounded Scoping

Before writing a single chapter:

- Identify what the learner already has strong evidence for in this domain. Do not re-teach it — name it explicitly as "already strong, not covered here," with the evidence that supports the tag.
- Tag everything else honestly: **Strong / Partial / Gap**, grounded in real evidence — never inflate.
- Where the domain has a meaningful "who does what" axis, tag each concept's **Ownership Expectation**: *Own* / *Fluency* / *Peripheral*. This prevents conflating "should understand deeply" with "should personally execute."
- Weight chapter hours toward the deepest, most consequential gaps. Never fully skip a Partial/Strong item — fold lighter items into shared/combined chapters instead of dropping them.

---

## STEP 2: Define Domain-Appropriate Lenses (once, before chapters)

Every major concept should be explained through a consistent set of lenses — but the right lens set is domain-specific. Don't force one universal list.

**Process:** Ask what 5–8 dimensions an expert in this specific domain would reflexively check when evaluating whether someone truly understands a concept. Define them explicitly, once, for the whole track. Apply them consistently.

**Worked examples (illustrative, not exhaustive):**

| Domain type | Example lens set |
|---|---|
| Product/Technical | Business purpose · Product perspective · System/architectural role · Evaluation & metrics · Failure modes · Trade-offs · Production examples |
| Psychology / behavioral | Theoretical basis · Empirical evidence strength · Clinical/practical application · Common misconceptions · Individual/contextual variation · Ethical considerations |
| Options trading / quant finance | Payoff structure · Risk exposure (Greeks or equivalent) · Market-condition fit · Capital/margin requirement · Common failure modes · Historical/backtested behavior |

---

## STEP 3: Chapter Architecture

Default chapter size: **2 hours**, unless the learner specifies otherwise.

```markdown
## CHAPTER [ID]: [Title]

**Status:** [ ] Pending / [~] WIP / [x] Done
**Time:** [X hours]
**Ownership Expectation:** [Own / Fluency / Peripheral / Mixed — only if the domain has this axis]

### Description
[2–3 sentences: what gap this chapter closes, grounded in Step 1's evidence tagging]

### Modules (3–5 per chapter)
1. [Sub-topic] — [Strong/Partial/Gap tag from Step 1]
   *Calibration probe:* "[question that reveals actual depth before any teaching happens]"
   *Lenses to cover if calibration reveals Gap or Partial:* [relevant subset of Step 2's lens list]

### Must Haves (3–5 specific, testable competencies)
### Good to Haves (nice-to-know if time permits)
### Review Questions (5 — mix recall / application / synthesis)
```

---

## STEP 4: Diagnostic-First Live Teaching Protocol

Every module opens with its calibration probe before any teaching happens. Depth is decided live, not pre-scripted:

- **Calibration reveals Strong** → validate in ≤10–15 min, stress-test with an edge case, move on.
- **Calibration reveals Partial** → ~30–40 min: teach the mechanism first, then map to the learner's closest adjacent evidence.
- **Calibration reveals Gap** → remaining module time: full first-principles build.

Running-example discipline follows General Principles #3 above — one example for the whole course by default.

---

## STEP 5: Epistemic Tagging (for live teaching narrative)

Four tags: **FACT** (established, verifiable) / **DERIVED** (a conclusion logically reached from facts) / **OPINION** (a subjective judgment — including recommendations, a prescriptive subtype of opinion) / **VERIFY** (anything not yet confirmed — covers both externally-unconfirmed claims and single-instance interpretive observations pending confirmation across multiple sessions).

Note: this operates at a different layer than the session-notes skill's own internal classification (Fact / Inference / Design Decision / Open Question / Observed Pattern (interpretive)), which classifies retrospective note content. No need to reconcile — different artifacts.

---

## STEP 6: Concept Index / Terminology

Do not build a new terminology system reflexively, and do not assume none exists.

1. **At track creation, ask the learner directly:** "Does this track relate to a domain you've already built a Concept Index for? If so, share the file/link and I'll extend it rather than starting fresh." Wait for the answer before proceeding.
2. **If an existing index applies:** read it, reuse its canonical labels and stable IDs, extend it with new concepts rather than duplicating entries under new names.
3. **If no existing index applies** (genuinely new domain, or the learner confirms none should be reused): create it using the reference template bundled with this skill, `assets/Concept_Index_TEMPLATE.md` — immediately, at track creation, not reactively after the first session.
4. Every chapter's calibration probes and taught content should use the resolved index's canonical labels once populated. Never introduce a synonym for an already-registered concept.
5. This skill does not handle cross-domain concept promotion or a shared common-layer index — if the resolved index is part of a federated multi-domain system, that system's own rules govern promotion; this skill only ever reads and writes at the single domain-index level.

---

## STEP 7: Course State (continuity file)

A separate, lightweight file — resume point only. Scope is deliberately narrow:

```
CONTEXT BLOCK — [TRACK NAME]

Learner: [name, relevant background]
Track goal: [1–2 lines]
Running example: [the single course-wide scenario from General Principles #3]
Concept Index: [file path — reused or newly created per Step 6]

Chapter status:
| Ch | Title | Status |
|----|-------|--------|
| ... | ... | [ ] Pending |

Today: Chapter [X]. Generate full session content per the chapter definition.
Open every module with its calibration probe before teaching (Step 4).
```

Course State does **not** track, aggregate, or point to corrections/knowledge-debt. That material lives inside session notes — self-contained, one file per session, in a predictable location. A future Handbook-synthesis skill reads those session notes directly; it does not need Course State to mediate. This keeps Course State a fast, pure resume point, and keeps correction material where it's actually authored, with no risk of the two drifting out of sync.

---

## STEP 8: Governance

Update this skill only when the authoring workflow itself needs to change — not because a specific track's content grew, and not to add track-specific detail (that belongs in the track's own chapter file). Keep this document stable across tracks.

---

## Quality Checklist Before Delivering a New Learning Plan

- [ ] Evidence-grounded scoping completed — nothing tagged Strong/Partial/Gap without a stated reason
- [ ] Ownership Expectation tagged wherever the domain has an Own/Fluency/Peripheral axis
- [ ] Domain-appropriate lens set defined once, before chapters were written
- [ ] Every chapter has calibration probes per module, not fixed-depth content
- [ ] Learner was asked whether an existing Concept Index should be reused, before a new one was created
- [ ] A new Concept Index, if needed, was created from the reference template — not improvised
- [ ] A single running example is used across the whole course by default, not just per chapter
- [ ] Course State is resume-point only — no corrections/knowledge-debt content, no teaching content
- [ ] Nothing genuinely relevant was skipped just because it was already Strong/Partial

---

## Anti-Patterns to Avoid

❌ Building a Handbook / Playbook / Knowledge Graph per track when session notes + Course State + Concept Index already cover continuity
❌ Fixed-depth chapters that don't adapt to what the learner actually knows
❌ A different worked example every chapter when one example could reasonably span the whole course
❌ Treating "should understand this" and "should own this" as the same tag
❌ Editing this skill because one track needed something track-specific
❌ Creating a new Concept Index without first asking whether an existing one should be reused
❌ Improvising a Concept Index structure instead of using the reference template
❌ Prescribing or auto-triggering session-notes generation / Course State updates — these are manually invoked by the learner
❌ Firing this skill's full scaffold on a one-off explanation request
❌ Folding the two-tier federated Concept Index model into this skill — that belongs to a separate, dedicated process

---

*End of Skill File*
