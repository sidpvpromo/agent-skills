<!-- ============================================================
     HOW TO USE THIS TEMPLATE  (delete this whole block when done)
     ============================================================
1. Copy this file into the new learning track's own folder (where its
   session notes are saved, or a parent of that folder), e.g. `<Domain>/`,
   and rename it to exactly:
        Concept_Index.md
   (The name must be exactly `Concept_Index.md` — the session-notes skill
    resolves the domain index by walking up the folder tree for that name.
    Do NOT put it in a folder shared by several domains — every domain
    below it would resolve to this index.)

2. Choose a short, lowercase namespace slug — {{namespace}} — e.g. `recsys`,
   `abtest`, `trading`, `psych`. IDs will read `{{namespace}}:kebab-case-slug`.

3. Replace every {{TOKEN}} below.

4. Populate the registry from the domain's CANONICAL session notes:
      - one row per tracked concept = each Section III "Concept:" module header;
      - "First" = the session it first appeared (S01, S02, …);
      - "Definition pointer" = `S0N §III: <module name>`;
      - "Aliases / Deprecated" = synonyms + any rejected/renamed terms
        (pull from Section IX glossary / notable formulations).
   Merge a concept that recurs across sessions into ONE row (note "deepened").

5. If you also keep a shared cross-domain index, register the new domain there.

6. Keep Section-VII learner-reasoning patterns OUT (those belong to the
   Thinking Evolution artifact, not the concept registry).

7. Delete this HOW-TO block and every *(guidance … — delete)* line, then
   delete any optional section you didn't use.
     ============================================================ -->

# {{DOMAIN_NAME}} — Concept Index (`{{namespace}}`)

**Status:** Active · **Domain namespace:** `{{namespace}}` · **Created:** {{YYYY-MM-DD}}

> **What this is.** The canonical terminology registry for the {{DOMAIN_NAME}} learning domain. It is the single source of truth for *concept names*. Every other artifact in this domain (Session Notes, Handbook, Playbook, Knowledge Graph) should use the **canonical label** and **stable ID** recorded here.
>
> **Why it exists.** To end recurring cross-session name reconciliation. Identity is carried by the **stable ID**, not the label — so a label can be renamed or an alias added without breaking references (identity ≠ label; the Wikidata pattern).
>
> **Federated model.** This is a *domain-scoped* index, not a global one. Each learning domain keeps its own `Concept_Index.md` co-located in its knowledge folder, because the same word can mean different things across domains. Genuinely cross-domain concepts, if you keep a shared upper-layer index for them, live there and are **referenced, not duplicated**. *(Grounded in library-science controlled vocabularies — MeSH vs LCSH — and modular ontology practice: domain modules + a thin upper layer, linked by crosswalks.)*
>
> **How it is resolved.** The session-notes skill locates this file by path — the nearest `Concept_Index.md` at or above the notes' output folder is the domain index. The folder location *is* the namespace; there is no central list of domains to maintain.
>
> **ID convention.** `{{namespace}}:kebab-case-slug`. IDs are permanent; labels and aliases may change.
>
> **Provenance.** Derived strictly from {{SOURCE — e.g. the canonical session notes S01–S0N}}. {{Optionally note any files deliberately NOT mined, e.g. older key-learnings drafts.}}
>
> **Maintenance.** Consulted and updated **before** authoring any session or chapter. Add a row when a new tracked concept is introduced; never silently rename — update the label and move the old name to *Aliases / Deprecated*.

---

<!-- OPTIONAL SECTION — keep only if the domain has an organizing framework,
     spine, or a hierarchy that evolved across sessions. Delete otherwise. -->

## Organizing framework / spine *(optional)*

*(guidance: if this domain has a canonical framework, pipeline, or reasoning hierarchy — especially one that changed across sessions — record it here, versioned, so downstream artifacts share one picture. Example pattern below; delete this whole section if not applicable.)*

- **Original form (S1–Sx):** {{… → … → …}}
- **Revised form (current):** {{… → … → …}}

---

## Concept registry

*(guidance: group concepts under thematic sub-headings that fit the domain — e.g. by chapter, layer, or topic cluster. Each row = one tracked concept. Keep the five columns exactly. Replace the example rows below.)*

### {{Theme group 1 — e.g. "Foundations"}}

| ID | Canonical label | Aliases / Deprecated | First | Definition pointer |
|---|---|---|---|---|
| `{{namespace}}:example-concept` | {{Canonical Label}} | {{synonyms}}; **deprecated:** {{old/rejected term}} | S01 | S01 §III: {{Module Name}} |
| `{{namespace}}:another-concept` | {{Canonical Label}} | — | S01 | S01 §III: {{Module Name}} |

### {{Theme group 2}}

| ID | Canonical label | Aliases / Deprecated | First | Definition pointer |
|---|---|---|---|---|
| `{{namespace}}:concept-recurring` | {{Canonical Label}} | {{alias}} | S02 | S02 §III: {{Module}}; deepened S03 §III: {{Module}} |

<!-- Add as many theme groups / rows as the domain needs. -->

<!-- OPTIONAL — relationship / distinction notes. Use when two concepts are
     easy to confuse, one was re-scoped, or a term is used at two levels.
     Delete if unused. -->

**{{Relationship note}} *(optional)*:** *(guidance: e.g. "Concept A ↔ Concept B are distinct, not synonyms — A answers X, B answers Y"; or "Term T was re-scoped: canonically it means …". State the relationship, don't restate the definitions.)*

### Notation & minor terms *(optional)*

*(guidance: sub-terms/symbols defined inside modules that aren't their own concepts but are worth a lookup. Delete if none.)*

| Symbol / term | Meaning | Where defined |
|---|---|---|
| {{symbol}} | {{one-line meaning}} | `{{namespace}}:{{concept-id}}` |

---

## Deferred / related

- **Promotion to a shared upper layer** *(only if you keep one)* — do **not** promote a concept to the cross-domain upper layer speculatively. A concept enters it only when it recurs across **≥2 domains with the same meaning**. *(List here any entries that are plausible future promotions — e.g. general concepts that a sibling domain might share — but leave them domain-scoped for now.)*
- **Knowledge-debt concepts** — {{topics named in the notes' Section V but not yet taught; do not register a concept until it is actually covered}}.
- **Metacognition** — learner-reasoning patterns (Section VII of the session notes) belong to the **Thinking Evolution** artifact, **not** this Concept Index, which registers domain concepts only.
