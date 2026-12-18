# Changelog

All notable changes to the eval-first-design-gate skill.

## 1.1 — 2026-12-18

### Changed
- Model steps are re-checked on any Scorer change (model or prompt), not only a model change: editing the prompt makes a different step, just as swapping the model does.
- Deterministic steps are re-checked on every change to their code or config (a routing table is config), not only a code change.
- A code rule that replaces a judgement (e.g. a keyword list that assigns ticket categories) stays deterministic, but its outputs are checked against blind human labels on a sample before it is trusted, and again when the rule changes or the inputs drift.

## 1.0 — 2026-12-16

First public release.

### Added
- Classifies each step of a draft workflow as deterministic (D), extraction (E) or judgement (J), and marks which steps need evaluation.
- Specifies how each step will be checked, mapped onto the grader types in Anthropic's published eval guidance.
- Recommends design fixes, such as moving a step from a model into code when that makes it cheaper and more reliable to check.
- Specifies the day-zero data capture: only the data that cannot be recreated later.
- Produces a standalone Eval & Observability Requirements doc, with a reading guide so it can be shared.
- Includes a worked example in `references/`: a draft workflow and the doc the gate produces for it.

Earlier versions were private.
