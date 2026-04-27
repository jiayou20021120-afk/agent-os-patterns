# agent-os-patterns

> [中文版 →](./README.zh.md)

A Claude Code skill that codifies seven reusable design patterns for building AI agent products and systems — distilled from observing several mature agent codebases (Claude Code, OpenClaw, and a handful of commercial desktop agent products).

If you're designing an agent that needs **state, memory, subagents, scheduled behavior, persona, or proactive presence**, this skill gives you a vetted shape for each piece.

## What's in here

| File | What it is |
|---|---|
| [`SKILL.md`](./SKILL.md) | The main skill — meta-pattern (filesystem-as-state) + seven patterns + anti-patterns |
| [`references/persona-template.md`](./references/persona-template.md) | A fill-in-the-blanks template for Pattern 6 (persona via prompt + examples) |
| [`references/work-item-schema.json`](./references/work-item-schema.json) | JSON Schema for Pattern 3 (work-item triangle) |
| [`references/proactive-three-gates.md`](./references/proactive-three-gates.md) | Worked Python + TypeScript implementation for Pattern 4 |

## The seven patterns at a glance

| # | Pattern | One-line takeaway |
|---|---|---|
| 1 | **Memory carries control flags, not just facts** | Behavior dials live in the same markdown file as facts. The agent reads its own memory to gate itself. |
| 2 | **Subagents are sibling sessions, not nested calls** | Delegated tasks get their own session directory. Parent context stays clean; crashes stay isolated. |
| 3 | **Work-item ↔ output-dir ↔ run is a triangle** | Three independent entities cross-reference. The output directory becomes the deliverable, not a single file. |
| 4 | **Proactive behavior = three gates AND'd together** | Idle threshold AND cooldown AND something-real-to-say. The third gate is what most teams skip. |
| 5 | **Failures are named, not swallowed** | A sentence-long reason attached to the entity that failed. Partial output ships alongside errors. |
| 6 | **Persona via prompt + many examples, not fine-tuning** | One markdown file per persona. Most lines are concrete dialogue examples, not abstract rules. |
| 7 | **Split UI from agent runtime via a localhost sidecar** | UI process + agent process talking over `127.0.0.1`. Crash isolation, capability separation, easy upgrade. |

The single highest-leverage choice that makes all of these work: **store agent state as plain files in plain directories under the user's home folder.** Read the meta-pattern in `SKILL.md` before the seven.

## Install as a Claude Code skill

Drop the directory into your local Claude Code skills folder:

```bash
git clone https://github.com/jiayou20021120-afk/agent-os-patterns.git ~/.claude/skills/agent-os-patterns
```

Claude Code will auto-discover the skill and surface it whenever you're discussing agent architecture, multi-step task delegation, memory design, persona writing, or proactive behavior. No further configuration required.

## When this skill should activate

- "How should I store this agent's state?"
- "Where do skills/personas/memory live?"
- "Should I spawn a subagent for this task or extend the current one?"
- "Why does my agent feel servile / chatty / inconsistent?"
- "How do I make my agent reach out without being annoying?"
- "Help me design the failure-handling for this agent system."

If your conversation is purely about prompting (one-shot completions, no state), this skill is overkill — skip it.

## When this skill should NOT activate

- Pure prompt engineering with no persistent state
- ML training / fine-tuning questions
- Deployment / DevOps questions unrelated to agent architecture
- Library-specific debugging

## Using as documentation (without Claude Code)

You don't have to use this as a skill. The `SKILL.md` and `references/` files read fine as straight documentation. Skim the seven patterns in `SKILL.md` if you're designing or reviewing an agent system; deep-dive into `references/` for the patterns you actually want to implement.

## Contributing

Patterns are added only after **3 independent observations** across different agent products. Anti-patterns are added with a named symptom they produce. PRs welcome — please include the agent products you observed the pattern in (anonymized is fine), and what symptom or improvement they produce.

## License

MIT. See [LICENSE](./LICENSE).

## Acknowledgements

This skill is a synthesis. The patterns are not original inventions — they are the *least surprising* set of choices that work, surfaced from watching multiple independent teams converge on the same shapes. Credit goes to the teams who built the systems being studied; any errors in distillation are mine.
