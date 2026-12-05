---
name: session-notes
description: "Generates Canonical Session Notes: a complete, structured record of what was learned in a conversation and how the learner reasoned through it. Use after any conversation in which the user learned something and wants to keep it — no setup needed — and for each session of a longer learning plan. Triggers include \"generate session notes\", \"create session notes\", \"write up the session\", \"canonical notes\", \"notes from this session\", \"document what we covered\", or a session number or topic given with a request to record what was learned. Produces a richer record than a plain summary."
license: Apache-2.0
metadata:
  author: "Siddharth Shah"
  version: "3.0"
---

# SKILL: Canonical Session Notes Generator
**Use case:** Generate a permanent, authoritative record of a learning session immediately after it concludes — whether it was a one-off conversation or one session in a series

---

## PURPOSE

This skill instructs an LLM to generate **Canonical Session Notes** after a learning session.

These notes are **not a summary**. They are the immutable, authoritative record of everything learned and how the learner reasoned through it — optimised for information preservation, not brevity.

The skill works in two modes, plus one optional add-on (see Step 0):
- **Standalone** (the default) — the user just had a useful learning conversation and wants to keep it. No preparation needed.
- **Series** — one session of a longer learning plan; the notes also link to earlier sessions.
- **Artifact Impact add-on** (either mode) — the user also wants an existing document updated from the session, such as a **handbook or study guide** (content-derived) or a **Thinking Evolution Guide** (process-derived), and provides it. The notes then list what in that document needs to change (Section VIII).

A separate agent or a future version of you should be able to reconstruct the session, and generate any downstream artifact, using only these notes.

**Out of scope by design:** This skill does not build a Concept Graph (nodes, edges, traversal). That is a distinct downstream exercise performed later, across many session notes. This skill's only obligation toward that future exercise is to name concepts **consistently** across sessions (see Concept Naming Rule below) — nothing more.

---

## HOW TO USE THIS SKILL

### Option A — Immediate post-session generation (same chat)
At the end of a learning session, paste the following activation prompt:

> *"Use the session-notes skill to generate canonical session notes for this session."*

In a series, add the session number (and the topic, if it isn't obvious): *"Session number is [N]. Topic is [topic]."*

### Option B — New chat with transcript
Start a new chat, upload this skill file and the session transcript (or paste it), then say:

> *"Use the attached skill file to generate canonical session notes from the attached transcript."*

### Option C — Ongoing project
Add this skill file to your project or system prompt. At the end of each session, say:

> *"Generate canonical session notes for this session."* (add *"Session [N]."* in a series)

---

## Step 0: Determine the MODE

Decide the mode from what is present; do not ask the user unless it is genuinely unclear. Something counts as **available** only if it is in this conversation (pasted, attached or written in it) or in the notes' output folder; a file the conversation only mentions is not available.

- **Standalone** (default) — no session number, learning plan or prior session notes are given.
- **Series** — the user gives a session number, or a learning plan or prior session notes are available.

**Artifact Impact add-on** (either mode) — include Section VIII only when the user wants an existing document updated from this session (a handbook or study guide, a Thinking Evolution Guide or similar) **and** that document is available. If the user names one that is not available, ask for it once; if it does not come, omit Section VIII and say so in Section I.

What changes by mode:

| Part | Standalone | Series |
|---|---|---|
| Sections I–V, VII, IX | Yes | Yes |
| Section VI — Cross-Session Arc | Omit | Yes |
| Section VIII — Artifact Impact | Only with the add-on | Only with the add-on |
| Step 4 — Concept Index | Use one only if found; never ask | Yes |
| Session number | Omit | Yes |

---

## Step 1: Confirm INPUTS

The only required input is **the learning content** — the live conversation, a pasted transcript, or an uploaded file. If it is missing, ask before proceeding.

Everything else is optional or inferred:

1. **Topic** — infer it from the content; ask only if the content covers several unrelated topics
2. **Session number** — Series mode only, for consistent naming and cross-session referencing
3. **Learner name** (optional) — for personalised notes
4. **Prior session notes** (optional) — to enable cross-session connections in Section VI
5. **An existing document to update** (optional) — a handbook, study guide or similar; turns on the Artifact Impact add-on (Section VIII)


## PROCESSING PIPELINE

The generation workflow is mandatory and proceeds in the following order:

1. **Mode, Input & Scope Detection** — Determine the mode (Step 0), confirm the learning content is available, and determine the learning boundary using the Scope Rules.
2. **Structured Extraction** — Before writing any notes, extract the session's atomic learning events into an internal working representation. At minimum, extract concepts, learner questions, examples, analogies, misconceptions, design decisions, insights, open questions, reasoning observations, and questions the tutor put to the learner that were never answered. This extraction is an internal processing step only and is **not** part of the final output.
3. **Unanswered-question check** — If the extraction found questions the tutor put to the learner and left waiting for an answer (not rhetorical ones the tutor answered straight away), list them for the user once and offer two choices: (a) go back and answer them in the learning session, then re-run the notes; or (b) proceed, with them recorded as open. Do not grade answers here — that is the tutor's job. If nobody is there to answer (an unattended run), proceed and record them as open. Skip this step if there are none.
4. **Canonical Note Assembly** — Assemble the sections that apply (Step 0) using the extracted information and the Single-Home Rule.
5. **Validation** — Complete the Quality Checklist before producing the final output.
6. **Output** — Deliver the final Markdown document only after successful validation.

If the transcript exceeds the model's effective context window, apply the Large Transcript Strategy before Canonical Note Assembly.

---

## Step 2: Apply SCOPE RULES (generic — apply every session)

Use **only** the learning content from the session.

**Exclude:**
- Discussions about workflow, artifact generation, or prompt engineering (unless these were themselves the learning topic)
- Administrative chatter, scheduling, or meta-conversation
- Content from prior sessions not explicitly referenced in this session

**Include:**
- All concepts taught, regardless of how briefly
- All questions raised by the learner
- All corrections made to misconceptions
- All examples, analogies, and thought experiments
- All decisions made about frameworks or approaches
- All explicit deferrals and open questions
- All observable reasoning patterns (see Section VII)

If a clear learning boundary exists in the conversation, stop at that point.

Do not introduce outside knowledge. Ground every point in the session itself. If you are uncertain whether something was discussed in the session vs. known from training, flag it explicitly.

---

## Step 3: Apply THE SINGLE-HOME RULE (core structural principle)

Every atomic fact, example, mistake, insight, or question has **exactly one home** in the document. Before writing something in a session-level section, check whether it already belongs to a specific Concept Module — if it does, it is written there **once**, and nowhere else.

Two narrow, explicit exceptions (both short-form, both listed in the Appendix):
- **Notable Formulations** may pull a short verbatim quote that also appears inline in a Concept Module — quotes are atomic and brief, so this is a curated highlight reel, not a restatement.
- **Glossary Index** entries point to a Concept Module rather than repeating its definition, *except* for minor terms that never earned a full Concept Module — those get their one-line definition in the Glossary only.

If you find yourself about to write the same explanation in two places, that is the signal to move it to its single correct home and reference it from the second location instead.

---

## Step 4: Apply CONCEPT NAMING RULE (the only concession to future Concept Graph work)

Name each concept consistently — the same term, same granularity — across sessions.

**Resolve the domain Concept Index by path.** Before naming concepts, look for a `Concept_Index.md` in the notes' output folder or its nearest parent up the tree; that file is the canonical terminology registry for the session's domain (the folder location *is* the domain namespace — there is no central list of domains to maintain or prompt from). If found: (a) state which index you are using; (b) use its canonical labels/IDs for any already-registered concept and do not invent synonyms; (c) flag any *new* concept this session introduces for addition to that index, and record the index path in the notes' front-matter. If no `Concept_Index.md` exists up the tree: in Standalone mode, skip this silently; in Series mode, fall back to prior session notes for consistency and ask the user whether to start a Concept Index for this domain. This is naming hygiene, not graph-building; it costs nothing now and saves a full re-mining pass later.

---

## Step 5: Apply WRITING PRINCIPLES

### Optimise for preservation, not elegance
Prefer slightly verbose over lossy. Do not compress content to make it read better at the cost of losing nuance.

### Information classification
Every extracted item should carry consistent metadata wherever applicable. Classify the item by **Type**, and when interpretive judgement is required, also record an appropriate **Confidence** level.

**Type**:

- **Fact** — Established during the session
- **Inference** — Logical conclusion reached during discussion
- **Design Decision** — A decision that permanently changes the framework or approach
- **Open Question** — Intentionally unresolved or deferred
- **Observed Pattern (interpretive)** — A reasoning-process observation (Section VII only) — inherently more speculative than the above; label it as such and never present it as settled fact

**Confidence** *(apply where interpretation or inference is involved)*:

- **High** — Directly supported by the session
- **Medium** — Strongly supported inference
- **Low** — Weak inference; preserve only when useful and clearly identified as interpretive

### What to preserve
- Reasoning, not just conclusions
- Conceptual evolution — how understanding changed during the session
- Rejected definitions and why they were rejected
- Examples, analogies, and counterexamples (verbatim where possible)
- Questions asked by the learner, with their exact framing
- Misconceptions and the corrections made
- The distinction between facts and inferences
- How the learner reasoned, independent of what was concluded (Section VII)

### What not to do
- Do not optimise for elegance at the expense of completeness
- Do not invent content not present in the session
- Do not omit content because it seems obvious or minor
- Do not collapse concept evolution into a final-state-only description — the journey matters
- Do not duplicate a concept-specific item in a session-level section (see Single-Home Rule)
- Do not pad empty fields on minor concepts just to look complete (see Section III rules)

**The richness test:** Before finalising each Concept Module, ask: *could a reader who wasn't in this session feel the texture of how the learner moved through this concept?* Not just what they got wrong and what the correct answer is — but what they said that revealed the gap, how the correction landed, whether they pushed back or accepted it immediately, what question it prompted. If the module reads like a textbook entry rather than a record of a real learning moment, it has been over-compressed. Go back to the transcript and recover what was lost.

---

## Step 6: Generate the sections in order as per REQUIRED STRUCTURE

Generate the sections that apply (Step 0), in order: Section VI only in Series mode; Section VIII only with the Artifact Impact add-on; all others always.

- **Sections I, II, IV, V, VII** — and **VI and VIII** when they apply — are session-level: always present. If a session-level section has nothing to report, write one line — "Nothing to record for this session" — rather than omitting the section header.
- **Section III** repeats once per concept covered. Within each Concept Module, include only the fields that have actual content — **omit empty fields rather than writing "N/A."** A concept touched briefly may legitimately be three lines long; a concept that drove the session may run long. Do not force uniform length.
- **Section IX (Appendix)** is present if there is anything to index; omit sub-parts with nothing to list.

---

### SECTION I — Sources

Document, for this specific session:
```
Input(s) used: [transcript / live conversation / uploaded file(s), named]
Included: [confirmation that the full learning portion was used]
Excluded: [specific content excluded per Scope Rules, and why —
           e.g. "first 6 minutes: scheduling discussion, excluded";
           "tangent on unrelated Excel formula, explicitly deferred
           by learner as off-topic, excluded"]
```
This is a session-specific audit trail, not a restatement of the generic Scope Rules above.

---

### SECTION II — Session Frame

**Metadata**
```
Session number: [N — Series mode only]
Mode: Standalone / Series [+ Artifact Impact]
Topic: [primary subject]
Date: [date if known, otherwise "not recorded"]
Status: Complete / Partial / Interrupted
Learner: [name if provided, otherwise omit]
Downstream files: [list any files generated during or for this session]
```

**Objective** — 3–5 sentences: what the learner was trying to achieve, the forcing function (interview, exam, project deadline, curiosity), and the longer-term goal if stated.

**Session Delta**
- *Before session:* What understanding existed entering the session. Be specific — not "the learner didn't know X" but "the learner understood X as [specific belief], which was [correct / partially correct / incorrect]."
- *After session:* What fundamentally changed — a statement of how the learner's mental model differs now, not a list of topics covered.

**Flow Index** — A numbered, chronological list of the major moves in the session, one line each, naming the concept(s) each move touches. This is a table of contents into Section III — it points, it does not restate.

Example:
```
1. Calibration question on [Concept A] — established baseline
2. [Concept B] introduced with [analogy]
3. Learner hypothesis on [Concept C] — partially correct, corrected
4. Deep dive into [Concept D]
5. Synthesis connecting [Concept A], [C], [D]
```

---

### SECTION III — Concept Modules

*Repeats once per concept introduced or meaningfully developed this session. Use the Concept Naming Rule for the header.*

**Concept: [Name]**

- **Definition** — precise, in plain language, as understood in this session
- **Why it matters** — practical or intellectual significance
- **Mental model** — the analogy, framework, or visual used to explain it
- **Examples worked through** *(one entry per example; merges what used to be two separate "examples" sections)*:
  - *Purpose* — what the example was designed to illustrate
  - *Setup* — the scenario or parameters
  - *Key move* — what the example reveals or tests
  - *Verdict* — correct, partially correct, or needed refinement
- **Misconceptions & corrections** *(omit if none)*:
  - *Incorrect belief* — stated precisely
  - *Why it was incorrect* — the specific flaw or contradicting fact
  - *Correct understanding* — the replacement belief
  - *Why the distinction matters* — practical consequence of holding one vs. the other
- **Evolution of understanding** *(omit if the concept was understood correctly from first exposure — state that in one line instead)*:
  - *Initial understanding* → *Intermediate reasoning* (include actual reasoning steps if captured) → *Alternative framings considered and why rejected/accepted* → *Final understanding* → *Why the final understanding was preferred*
- **Aha moment(s)** *(omit if none)* — the realisation(s) that shifted the frame for this concept specifically, one crisp declarative sentence each
- **Questions raised on this concept** *(omit if none)*, each with:
  - *Question* — exact phrasing if available
  - *Context* — what prompted it
  - *Resolution* — answered / partially answered / **open**
  - *Remaining uncertainty* — if resolution is partial or open
  - Questions the tutor put to the learner that were never answered also go here: mark them *Posed by tutor, not answered*, with Resolution **open**
- **Connections** — to other concepts covered this session, and to specific prior/future session concepts if referenced (this is the only home for concept-specific cross-session links — see Section VI for the difference)
- **Notable phrasing** *(omit if none)* — a short verbatim one-liner worth preserving exactly

---

### SECTION IV — Session-Level Synthesis

**Gatekept: everything in this section must span two or more concepts, or be a pattern that doesn't reduce to any single concept. If an item belongs to exactly one concept, it lives only in that concept's Section III module — do not restate it here.**

- **Cross-concept insights** — realisations connecting ≥2 concepts (e.g., "Concept B and Concept D turned out to be the same underlying pattern")
- **Capstone / integrative examples** — worked examples that required combining multiple concepts. Same Purpose/Setup/Key move/Verdict structure as Section III examples.
- **Systemic mistake patterns** *(omit if none)* — a mistake *type* that recurred across ≥2 concepts. Reference the specific Concept Module misconceptions by name rather than re-describing them; state only the pattern itself.
- **Overall session arc** *(optional)* — a narrative synthesis, only if it adds something the Flow Index doesn't already convey

---

### SECTION V — Knowledge Debt

Topics **not yet covered** this session — mentioned, flagged for later, or dependent on external input. (Open questions *about concepts already covered* live in Section III, not here — do not duplicate.)

| Topic | Why deferred / not covered | Suggested session | Priority | Notes |
|---|---|---|---|---|
| [topic] | [mentioned but out of scope / dependency / time] | Session [N] or "unscheduled" | High / Medium / Low | [context, dependencies on files/data/other sessions] |

Open decisions not tied to any single concept (e.g., "which of two directions to pursue next") also belong here. So do learner questions, and unanswered tutor questions, not tied to any single concept: record the question's exact wording in the Notes column.

---

### SECTION VI — Cross-Session Arc

*Series mode only.*

Module/course-level relationship only — **not** concept-to-concept links, which live in each Concept Module's "Connections" field.

- How this session fits into the overall course/module arc
- Dependency on prior session(s), if any
- What this session sets up for the next session

If this is Session 1, say so in one line: "First session of the series — no prior sessions." If it is a later session and no prior session notes are available: "No prior session notes available. Populate when Session [N-1] notes are accessible."

---

### SECTION VII — Thinking Process / Metacognition

Captures **how** the learner reasoned this session, independent of **what** was concluded (which is Section III's Evolution field). This is the raw material for a future Thinking Evolution Guide.

- **Reasoning patterns observed** — recurring default moves, not tied to one concept (e.g., "tests new frameworks against a real example before accepting them," "defaults to a specific prior-domain analogy when encountering unfamiliar material")
- **Problem-solving style signals** — how ambiguity, uncertainty, or being wrong was handled in the moment
- **Shifts in reasoning approach this session** — distinct from Concept Evolution: this is about the *method*, not the conclusion
- **Candidate longitudinal patterns** — flagged explicitly as hypotheses to confirm or refute against future sessions, never stated as settled fact

**Two hard rules for this section:**
1. **Traceability** — every entry must be traceable to a specific moment in the session. If you can't point to where it showed up, it does not belong here.
2. **Certainty labeling** — tag every entry `Observed pattern (interpretive)`. A single session is one data point; confirming a pattern is the Thinking Evolution Guide's job across many sessions, not this document's job in isolation.

---

### SECTION VIII — Artifact Impact

*Only with the Artifact Impact add-on (Step 0): the user wants an existing document updated and it is available.*

Check the session against each document provided and list what in it should change as a result. **Do not update the documents themselves — only record what changes are required.**

| Document | Where in it | Required changes | Source (reference, don't restate) |
|---|---|---|---|
| Handbook or study guide | [section / heading] | [specific additions, edits, or contradictions to resolve] | Concept Module: [name] |
| Thinking Evolution Guide | [section / heading] | [specific additions/edits] | Section VII entry: [pattern] |
| Other provided document | [section / heading] | [specific changes] | [reference] |

Record changes only for documents that were provided; never guess at the contents of one that was not.

Quality check: a separate agent should be able to open each artifact and make the required changes using only this section's instructions plus the referenced source.

---

### SECTION IX — Appendix

**Glossary Index** *(omit if empty)* — pointer table, not a second set of definitions:

| Term | Where defined |
|---|---|
| [term that is a tracked concept] | See Concept Module: [name] |
| [minor term, not its own concept] | [one-line definition — only place it appears] |

**Notable Formulations** *(omit if empty)* — verbatim quotable one-liners worth preserving, tagged by source concept:

- *"[formulation]"* — [Concept: name]

**Assumptions Log** *(omit if empty)* — assumptions treated as true for discussion but not verified, **and not already tagged inline** via the Type labels (Fact / Inference / Design Decision / Open Question) elsewhere in the document.

---



## LARGE TRANSCRIPT STRATEGY - IMPORTANT

If the learning content exceeds the model's effective context window, do **not** generate notes incrementally.

Instead:

1. Process the transcript sequentially in manageable chunks.
2. Perform the Structured Extraction phase independently for each chunk.
3. Merge and deduplicate the extracted learning events across all chunks.
4. Perform Canonical Note Assembly only after all chunks have been processed.
5. Run the Validation phase before producing the final output.

The final document should read as though the session had been processed in a single pass.

## Step 7: Run QUALITY CHECKLIST for finalizing - MANDATORY

Validation is mandatory. Before producing the final output, verify every item below. If any item fails, revise the document and repeat validation before delivering.

Verification checklist:

- [ ] The mode (Step 0) is stated in Section II, and only the sections that apply are present
- [ ] Every concept covered has a Section III module
- [ ] No item appears in both a Concept Module and Section IV (Single-Home Rule)
- [ ] Section III Evolution fields capture the *journey*, not just the final state
- [ ] Empty Concept Module fields are omitted, not padded with "N/A" — minor concepts stay short
- [ ] Every question the learner asked appears exactly once — in its Concept Module if concept-specific, in Section V (wording in the Notes column) if not tied to any one concept
- [ ] Every tutor question the learner never answered was listed for the user before writing (Pipeline step 3), and any left unanswered appears exactly once, marked *Posed by tutor, not answered*, Resolution open
- [ ] Every misconception that was corrected appears precisely, exactly once
- [ ] Every meaningful example — including the learner's own — appears exactly once, in Section III unless it's genuinely integrative (Section IV)
- [ ] Section IV items are checked against the ≥2-concept gate before inclusion
- [ ] Section V excludes any open question already covered inside a Concept Module
- [ ] Section VI (when present) contains only macro/arc-level links, not concept-specific ones already in Section III
- [ ] Section VII entries are each traceable to a specific moment and labeled `Observed pattern (interpretive)`
- [ ] Section VIII (when present) covers only documents that were provided, and each entry names the document and the part of it the change targets
- [ ] Glossary Index (Section IX) does not restate any Concept Module's definition
- [ ] Concept names/IDs are consistent with the domain Concept Index (resolved from the output folder), or with prior session notes if no index exists; any new concepts are flagged for the index
- [ ] No content has been invented that was not present in the session
- [ ] The document is self-contained — a reader with no prior context could understand every section
- [ ] Nothing important has been omitted to make the document shorter or cleaner

If any item fails the check, revise before delivering.

---

## Step 8: Deliver the OUTPUT

- Single Markdown file
- Filename: `YYYYMMDD - [Topic] - Session Notes.md`, dated the day of the session (or the day the notes are generated, if that is unknown). In Series mode, add the zero-padded session number: `YYYYMMDD - [Topic] - S[NN] - Session Notes.md` (e.g. S01, S02, S12)
- Deliver as a file, not inline text, so it can be saved directly to the learner's knowledge bank

---

## ANTI-PATTERNS TO AVOID

❌ **Summarising instead of preserving** — the goal is information density, not readability. Never cut content to make the document flow better.

❌ **Restating a concept-specific item at session level** — if it belongs to one concept, it lives in that Concept Module only. Section IV is gatekept to ≥2-concept content.

❌ **Padding empty fields** — a minor concept with no misconceptions, no evolution, and one example should be three or four lines long. Do not write "N/A" four times to look thorough.

❌ **Merging concepts** — each concept gets its own module, even if only touched briefly. Merging loses the ability to retrieve concepts individually later.

❌ **Omitting misconceptions** — misconceptions that were corrected are often the most durable learning. Leaving them out removes the contrast that made the correction stick.

❌ **Final-state-only concept evolution** — documenting only where the learner ended up, without the journey, loses the reasoning that makes the final understanding convincing.

❌ **Vague open questions** — "learner unsure about X" is not useful. "Learner asked whether X implies Y, and the session ended before this was resolved" is.

❌ **Untraceable or overclaimed metacognitive entries** — a Section VII entry with no specific transcript moment behind it, or one stated as settled fact rather than an interpretive pattern, does not belong in the document.

❌ **Introducing outside knowledge** — if it wasn't in the session, it doesn't belong in the notes. Flag it explicitly if you're uncertain.

❌ **Skipping Section VIII when a document to update was provided** — artifact impact is what connects session notes to the handbook or study guide and Thinking Evolution Guide. Without it, those documents drift from what was learned.

❌ **Silently folding unanswered tutor questions into the notes** — they mark what the learner has not yet shown they understand. List them for the user first; record any left unanswered as open.

❌ **Restating definitions in the Glossary** — Section IX's Glossary Index points to Concept Modules; it does not re-define what's already defined there.

❌ **Inconsistent concept naming across sessions** — breaks the one thing this skill owes to future Concept Graph work.

---

*End of Skill File*

