# Agent Skills

Skills I have built for Claude and other AI agents, published in the open [Agent Skills](https://agentskills.io) format.

A skill is a folder with a `SKILL.md` file: a short description that tells the agent when to use it, followed by the instructions it follows. Each skill here came out of a workflow I ran repeatedly and then wrote down so the agent does it the same way every time.

## Skills

| Skill | What it does |
|---|---|
| [session-notes](skills/session-notes/SKILL.md) | Turns a learning conversation — a one-off chat or one session of a longer plan — into a complete, structured record: every concept in its own module, the learner's misconceptions and how they were corrected, how their reasoning changed, open questions and, when the notes feed a handbook or study guide, what needs updating there. Built for preservation, not summary. |
| [create-learning-plan](skills/create-learning-plan/SKILL.md) | A standard for authoring structured, multi-session learning plans: evidence-grounded scoping, domain-specific teaching lenses, chapters whose modules each open with a calibration question, and a lightweight resume file between sessions. Works alongside session-notes, and ships a Concept Index template for consistent terminology. |
| [create-tradingview-watchlist](skills/create-tradingview-watchlist/SKILL.md) | Converts a list of NSE stocks with TradingView symbols (.xlsx, .xls or .csv), such as a TradingView stock-screener export, into a `.txt` watchlist that TradingView can import: exchange-prefixed, comma-separated, duplicates removed, source order kept, and split into parts above TradingView's 1,000-symbol limit. Includes a sample input. |
| [eval-first-design-gate](skills/eval-first-design-gate/SKILL.md) | A design-review gate for multi-step AI workflows, run before anything is built: classifies each step as deterministic, extraction or judgement, specifies how each will be checked (mapped onto the grader types in Anthropic's published eval guidance), recommends design fixes, and lists the only data to capture on day zero: the data that can't be recreated later. Includes a worked example. |

## Using a skill

- **Claude (claude.ai or the desktop app):** download the skill's folder and zip it so the folder itself is the top level of the archive (for example `session-notes/SKILL.md`). Then upload it under **Customize > Skills**.
- **Claude Code:** copy the skill's folder into `~/.claude/skills/` to use it in all your projects, or into a project's `.claude/skills/` folder.
- **Other agents:** any agent that supports the Agent Skills format can load the folder as it is.

## Feedback

Suggestions and bug reports are welcome as [issues](https://github.com/sidpvpromo/agent-skills/issues). I don't merge pull requests: these skills are maintained elsewhere and published here, so direct edits would be overwritten.

## License

[Apache License 2.0](LICENSE).
