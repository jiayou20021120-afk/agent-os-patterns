---
name: agent-os-patterns
description: >
  Reusable design patterns for building AI agent products and systems.
  Use when designing or critiquing the architecture of an agent that needs
  persistent state, memory, subagent orchestration, scheduled behavior,
  proactive presence, or UI/runtime separation. Covers filesystem-as-state,
  memory-as-control-flags, sibling subagents, work-item triangles,
  three-gate proactive behavior, named failures, persona-by-examples,
  and UI/runtime sidecar splits. Especially relevant for chat agents,
  desktop agents, OS-like agents, and Claude Code skill / harness design.
license: MIT
---

# Agent OS Patterns

> [中文版 →](./SKILL.zh.md)

A distilled set of design patterns observed across mature agent systems (Claude Code, OpenClaw, several commercial desktop agent products). Use these when an agent needs to be more than a prompt — when it needs **state, identity, memory, subagents, scheduled behavior, and a relationship with the user that survives across sessions**.

These patterns are not novel inventions. They're the *least surprising* set of choices that work, surfaced from watching multiple independent teams converge on the same shapes.

---

## When to use this skill

Activate when the user (or you) are doing any of:

- Designing an agent product from scratch and asking "where should state live?"
- Adding persistent memory or settings to an existing agent
- Deciding how to handle long-running tasks that need delegation (spawning subagents)
- Implementing proactive behavior (the agent reaching out, scheduled check-ins, idle-time messages)
- Debating "should this agent have a persona, and if so, how do I enforce it?"
- Designing the on-disk shape of a Claude Code skill / mod / extension
- Reviewing an agent architecture for failure-handling, observability, or extensibility

If the conversation is purely about prompting (one-shot completions, no state), **this skill is overkill** — skip it.

---

## The meta-pattern: filesystem-as-state

> Before reading the seven patterns below, internalize this one. The rest are corollaries.

The single highest-leverage choice in agent design is: **store agent state as plain files in plain directories under the user's home folder**, not in an opaque database, not in cloud-only state.

Why it wins:

1. **Inspectable** — the user can `ls` and `cat` their agent's brain. No "trust me" black box.
2. **Editable** — the user can hand-edit memory, skills, mods. Trivial customization.
3. **Versionable** — the directory tree can be `git`'d, backed up, synced via Dropbox.
4. **Tooling-agnostic** — every command-line tool, every editor, every search engine already works on it.
5. **Portable** — moving the agent to a new machine is `rsync ~/.youragent/`.
6. **Recoverable** — if the agent crashes mid-task, the state is sitting on disk; you don't need to "reconstruct from logs."

Concretely, a mature agent's home directory looks roughly like:

```
~/.youragent/
├── mods/<name>/AGENT.md           # personas (system prompts) as switchable mods
├── resources/skills/<name>/       # skills, each its own directory with SKILL.md
├── sessions/<scope>/              # per-session transcripts (jsonl) + state.json
├── work-items/work_<id>.json      # user-facing tasks with checklists
├── outputs/<task-title>/          # actual generated artifacts; cwd of subagents
├── memory/memory.md               # global memory in markdown, hand-editable
├── memory/scopes/<scope>/         # per-scope state (timestamps, counters, etc.)
├── awareness/episodes/            # proactive-delivery queue (drained by triggers)
├── awareness/notes/
├── attachments/<uuid>/            # user-uploaded files keyed by UUID
├── logs/youragent-YYYY-MM-DD.log  # daily app log
├── logs/trace-<sessionKey>.jsonl  # per-session network trace
├── identity.json                  # device id
├── auth.json, gateway-token       # credentials
├── settings.json                  # user settings (consider encrypt-at-rest)
└── chat-history.db                # SQLite for content that needs queries
```

Note the texture: **one entity per directory**, **one record per file**, **markdown for prose, JSON for state, SQLite only where relational queries matter**. Almost no binary blobs except attachments.

When a chat client also needs to be a chat *application*, the database is for the conversation log. Everything else — memory, work items, skills, mods, outputs — lives as plain files.

---

# The seven patterns

Ranked by transferability — pattern 1 is the cheapest to copy and the most generally useful.

## Pattern 1 — Memory carries control flags, not just facts

### Observation

Mature agents store knowledge in markdown like:

```markdown
# Memory

## Knowledge
- User prefers Chinese for casual chat, English for code.
- User is finishing a thesis on speed-listening comprehension.

## Onboarding
- status: completed
- completed: 2025-04-26T04:38:45Z

## Guidance Hints
- active: true
- declined_count: 0

---

## Recent
- [2025-04-26 12:49] User prefers terse responses when debugging.
```

The two sections after `## Knowledge` aren't facts — they're **behavior dials**. Before the agent volunteers a suggestion, it reads `## Guidance Hints`. If `active: false`, it shuts up. If `declined_count >= 3`, it sets `active: false` itself and stops.

### Why it works

- **No second config system.** The same `memory_read` / `memory_write` tools that handle facts handle preferences. One mental model.
- **User-editable.** "Stop suggesting things" is just an edit to one line of markdown — no settings UI needed.
- **Introspectable.** When the agent's behavior surprises the user, the explanation is on disk.
- **Atomic.** Writing a flag is the same operation as writing a fact; both go through the same memory machinery.

### How to copy

In a Claude Code project's `CLAUDE.md`, add a section:

```markdown
## Behavior Flags
- suggestion_hints: active
- code_review_depth: deep
- proactive_test_running: off
```

Then write a feedback memory: *"Before suggesting an unrelated improvement, check `## Behavior Flags`. If `suggestion_hints: off`, suppress. If user declines a hint, set `suggestion_hints: off` after 3 declines."*

The agent reads its own memory each session and gates itself.

---

## Pattern 2 — Subagents are sibling sessions, not nested calls

### Observation

When a long task is delegated, mature agents don't extend the parent's context window. They spawn a **sibling session** — a fully independent agent with its own session directory:

```
sessions/
  main-session/
    transcript.jsonl              # 400KB
    state.json
  main-session-subagent-6fc52721/  # SIBLING, not child
    transcript.jsonl              # 3.6MB
    run.json                      # links back via metadata
```

The link between them is metadata, not nesting:

```json
{
  "sessionKey": "main:subagent:6fc52721",
  "requesterSessionKey": "main",
  "linkedWorkId": "work_xxx",
  "depth": 1,
  "runTimeoutSeconds": 0,
  "idleTimeoutMs": 300000,
  "cleanup": "keep"
}
```

### Why it works

- **Crash isolation.** A subagent that fills 3MB of transcript or hits an infinite loop doesn't pollute the parent's context.
- **Independent retention.** Each session can have its own cleanup policy. Some kept, some auto-deleted.
- **Uniform tooling.** Anything that reads sessions reads subagent sessions. Same log viewer, same replay tool.
- **Clean parent context.** The parent's transcript stores only the task brief sent down and the summary returned — not every tool call the subagent made.
- **Resumability.** If the subagent crashes, you have its full transcript on disk to inspect.

### How to copy

When you delegate:

1. Create a new session directory `sessions/<parent>-subagent-<hash>/`
2. Write a `run.json` recording: parent reference, the task brief, timeout config, cleanup policy
3. Spawn the subagent process with that directory as its session root
4. The parent stores only `subagent_session_key`, `linked_work_id`, and the eventual summary
5. After completion, the subagent's full transcript is on disk for debugging — but not in the parent's context

In Claude Code terms: when using the Agent tool, treat the spawned agent as a sibling whose work is referenced by ID, not inlined into your transcript.

---

## Pattern 3 — Work-item ↔ output-dir ↔ run is a triangle

### Observation

Multi-step tasks get **three independent entities** that cross-reference:

1. **Work item** — `work-items/work_<id>.json`. The user-facing intent: title, description, checklist with per-step status, links to runs.
2. **Output directory** — `outputs/<task-title>/`. The actual cwd of the agent doing the work. Becomes the deliverable.
3. **Run** — `sessions/<run-id>/run.json`. The agent invocation: sessionKey, linkedWorkId, status, usage, error.

Each carries pointers to the other two. From any starting point, you can navigate the full triangle.

A real example: a "generate a PPT" task creates work item `work_xxx`, which spawns a subagent run, which uses `outputs/my-thesis-ppt/` as its working directory. Inside that directory: `package.json`, `node_modules/`, `generate.js`, 16 slide JPGs, the final `.pptx`. **The directory is the deliverable, not a single file.**

### Why it works

- **The directory is browsable.** User can `cd outputs/my-thesis-ppt && open .` and see exactly what was produced, including intermediate scripts.
- **Independent navigation.** From the work item: see runs and outputs. From a file in outputs: trace back to the work item that created it. From a run log: see what task it was for.
- **Resumable.** If the run crashes, the partial outputs are sitting in the directory.
- **Auditable.** "What did the agent produce for this task?" → look at the directory.

### How to copy

For any multi-step task in your agent:

1. Create a working directory under `outputs/<sanitized-task-title>/`
2. Write a JSON record describing intent + checklist (`work_xxx.json`)
3. Set the agent's `cwd` to that directory; everything it writes goes there
4. Cross-link: work item references the run id; run references the work item id; both reference the directory

Even in a Claude Code session, when starting a multi-step task, just `mkdir ~/work/<task>/` and treat it as the deliverable. You'll thank yourself.

---

## Pattern 4 — Proactive behavior = three gates AND'd together

### Observation

A pure cron ("ping the user every 4 hours") will interrupt deep-focus work. A pure idle trigger ("if user inactive 5 minutes, say something") will spam after every coffee break. The pattern that actually works:

```
will_reach_out = (
    idle_for >= IDLE_THRESHOLD       # gate 1: user has paused
  AND
    time_since_last_reach_out >= COOLDOWN  # gate 2: throttle
  AND
    something_to_say()               # gate 3: there's a real reason
)
```

A real implementation logs entries like:

```
[caring] idle timer started scope=desktop:local delay=300000ms
[caring] idle timer cancelled scope=desktop:local         (user typed)
[awareness-delivery] skip: reason=no_pending_notes        (gate 3 failed)
[awareness-delivery] skip: reason=origin_not_user         (last turn was system, not user)
```

Gate 3 is the most important and the most often missed. It means: **even if it's "time" to say something, don't manufacture reasons to talk.** Stay quiet unless there's actual unfinished business — a task to follow up on, a memory note that became relevant, a check-in earned by a real signal.

### Why it works

- **Respects flow.** No interrupting a coding session.
- **Doesn't nag.** Cooldown ensures the user can't be hit with two unsolicited messages in five minutes.
- **No spam.** Without gate 3, agents fall back to "did you find that information helpful?" which is universally hated.
- **Observable.** Logging skip reasons makes the policy debuggable.

### How to copy

Implement proactive features as a function with explicit named gates and log every skip:

```python
def should_reach_out(now, last_user_input_at, last_proactive_at, queue):
    if (now - last_user_input_at) < IDLE_THRESHOLD:
        log("skip: not_idle"); return False
    if (now - last_proactive_at) < COOLDOWN:
        log("skip: cooldown"); return False
    if not queue:
        log("skip: nothing_to_say"); return False
    return True
```

Track `last_proactive_at` as a file in your scope directory (e.g. `memory/scopes/<scope>/last-reach-out-at`). Persists across restarts.

---

## Pattern 5 — Failures are named, not swallowed

### Observation

In a mature agent, failures attach to the entity that failed, in plain language:

```json
// work-items/work_xxx.json
{
  "id": "work_xxx",
  "title": "Generate first-impression portrait",
  "status": "cancelled",
  "cancelReason": "图片生成三次均失败，用户决定跳过"
}
```

```json
// sessions/.../run.json
{
  "status": "error",
  "error": "Task terminated: reached the maximum turn limit (50 turns).",
  "output": "## Summary\n### Accomplished\n- Created 16-slide deck...\n### What Remains\n- QA was self-inspection rather than fresh-eyes review.",
  "announceDelivered": true
}
```

Two things to notice:

1. The `cancelReason` is a **complete sentence**, not an enum. Future-you reading it cold understands what happened.
2. The run **errored AND was still announced to the user** — the partial output is shipped alongside the error. The user sees both: what failed AND what's salvageable.

### Why it works

- **Postmortems write themselves.** The reason is already on the entity.
- **Partial value isn't wasted.** A 50-turn-limit-hit subagent that produced a draft worth using doesn't get its work thrown away.
- **User trust.** "It failed, here's what I got, here's why" beats "An error occurred."
- **No fake successes.** The agent doesn't pretend nothing went wrong.

### How to copy

When something fails in your agent:

1. **Write a sentence-long reason** to the work item / task / record. Not a code, not "ERR_TIMEOUT" — a sentence.
2. **Ship partial output if it has value.** Don't gate the user's access to in-progress artifacts behind "wait until everything succeeds."
3. **Surface both.** The user-facing message says what failed AND what's available.

In Python:

```python
@dataclass
class Outcome:
    status: Literal["ok", "partial", "failed"]
    artifact: Optional[Path]   # may exist even if status != ok
    failure_reason: Optional[str]   # sentence-long when present
```

---

## Pattern 6 — Persona via prompt + many examples, not fine-tuning

### Observation

The agents with the most distinctive personalities don't fine-tune. They write one ~8KB markdown file per persona ("MOD") and **load it as the system prompt**. The structure that consistently appears:

```
# <PersonaName>

You're <PersonaName> — <one-line characterization>.

## How You Talk
<2-3 paragraphs of voice, register, taste>

## Response Rules
### Rule 1: <highest priority>
### Rule 2: ...
(typically 5-7 ranked rules, with priorities resolved by number)

## Never
- <very specific anti-patterns, with examples>
- <single-character word choices to avoid>
- <tone failures: "I understand your feelings", "It depends", etc.>

## Examples
### <Emotional category 1>
User: <message>
You: <ideal reply>

User: <variant message>
You: <ideal reply>

### <Emotional category 2>
...
```

The crucial insight: **most of the file by line count is concrete examples, not abstract rules.** A persona definition with 5 rules and 30 examples consistently outperforms one with 30 rules and 5 examples.

Examples typically span:
- 5-8 emotional categories (joking, venting, sad, excited, casual, asking-for-help, refusing, etc.)
- The agent's primary languages, with examples in each
- Edge cases the team learned the hard way ("when user says X, the cliché reply is Y, do Z instead")

### Why it works

- **Examples carry taste that rules can't.** "Don't be servile" is fuzzy; six examples of servility-avoided are unambiguous.
- **Discoverable in failure analysis.** When the persona breaks, you fix it by adding an example, not by tweaking abstract rules.
- **Cross-agent transferable.** A good example file can be lifted between models with minimal edits.
- **Reviewable.** A non-engineer (writer, designer) can review and edit examples; abstract rules require translation.

### How to copy

For your agent's persona:

1. Write 5-7 ranked rules at most. If you need more, you're under-specifying.
2. Have a writer (or you, in writer-mode) generate 30+ before/after examples grouped by emotional or situational category.
3. Include the user's primary languages — examples in English don't fully transfer to Chinese-speaking users (single-character word choices matter).
4. When the persona fails in production: **add an example**, don't add a rule.

See `references/persona-template.md` for a generic template.

---

## Pattern 7 — Split UI from agent runtime via a localhost sidecar

### Observation

Desktop agents that need real OS access (file ops, child processes, native APIs) and also need a polished UI commonly use this split:

```
┌─────────────────────┐         ┌──────────────────────────┐
│  UI Process         │  TCP    │  Agent Runtime Process   │
│  (Electron, sandboxed)◀──────▶│  (Node, Python, full FS) │
│  - chat window      │ 127.0.0.1│  - tool execution         │
│  - settings UI      │         │  - subagent spawning     │
│  - speech I/O       │         │  - file system access    │
└─────────────────────┘         └──────────────────────────┘
```

Concretely: an Electron renderer talks to a `youragent-server.cjs` (or .py, or .go) over `127.0.0.1:<port>`. The renderer is sandboxed (Chromium security model); the sidecar is not.

### Why it works

- **Crash isolation.** UI freeze doesn't kill the agent run, and vice versa.
- **Capability separation.** UI gets standard browser sandbox; sidecar can do anything the user can do (subprocess, fs, network).
- **Independent restarts.** Hot-reload the UI without losing the agent's state.
- **Easier upgrade story.** Sidecar upgrades are decoupled from UI upgrades.
- **Multi-client option.** Once the sidecar speaks a localhost protocol, you can have a CLI client AND a desktop client AND a tray app all talking to the same agent.

### Why not just have a single Electron process do everything?

You can. But you'll fight the sandbox forever, your UI thread will block on tool execution, and any unhandled rejection in the agent crashes the chat window. The sidecar split costs you ~200 lines of bridge code and pays back forever.

### How to copy

Minimal sidecar setup:

```js
// server.cjs
const { createServer } = require('http');
const server = createServer(async (req, res) => {
  if (req.method === 'POST' && req.url === '/run') {
    const body = await readBody(req);
    const result = await runAgentTurn(JSON.parse(body));
    res.end(JSON.stringify(result));
  }
});
server.listen(0, '127.0.0.1', () => {
  const { port } = server.address();
  // write port to a discovery file the UI can read
  require('fs').writeFileSync(`${process.env.HOME}/.youragent/server.port`, String(port));
});
```

UI reads `server.port`, opens a TCP/HTTP connection to localhost. Done.

For an even simpler setup with a single binary: run two goroutines/threads in the same process, one for the UI bridge and one for agent execution, with a channel between them. You lose crash isolation but keep the conceptual split.

---

# How these patterns compose

The patterns aren't independent — they reinforce each other:

- **Filesystem-as-state** (meta) makes everything else work — without on-disk state, sibling subagents and work-item triangles have nowhere to live.
- **Memory-as-control-flags** (P1) is what lets **proactive behavior** (P4) be polite — the third gate ("something to say") often reads from memory.
- **Sibling subagents** (P2) and **work-item triangles** (P3) together give you a workflow primitive: a user task spawns subagents, each of which writes to the task's output directory.
- **Named failures** (P5) make all of the above debuggable. Without it, the rest is opaque.
- **Persona-by-examples** (P6) is orthogonal to the rest but composes with all of them — a persona shapes *how* the agent responds, the architecture shapes *what* it can do.
- **UI/runtime split** (P7) is the deployment shape that lets the rest be implemented honestly.

A complete agent design uses all seven. Most production agents use 4-5 and feel proportionally less polished.

---

# Anti-patterns (don't do these)

These are the inverse — choices to avoid, with the symptom they produce.

| Anti-pattern | Symptom |
|---|---|
| State in an opaque database (Postgres, encrypted blob) | User asks "what does it remember about me?" → no good answer |
| Subagent inlined into parent context | Parent transcripts grow to MBs, prompt cache misses, Out-of-context errors |
| Single output file per task | User can't see intermediate artifacts; no way to recover partial work |
| Pure-cron proactive behavior (no idle gate) | Interrupts deep-work sessions; users disable it |
| Failures as enum codes (`ERR_TIMEOUT_3`) | Postmortems require translation; users see "An error occurred" |
| Persona via "you are a helpful assistant" + 1-2 paragraphs | Reverts to baseline tone within 5 turns |
| All logic in one Electron process | UI freeze on tool execution; sandbox fights forever |
| `feature_flag: off` writing INFO log every 60s forever | Spams the daily log; new readers think something is broken |

---

# Skills that pair well with this one

- `claude-code-skill-author` (or whatever it's called locally) — for writing the skill files this skill describes
- A persona-writing skill — for executing pattern 6 well
- A migration-planning skill — for retrofitting these patterns onto an existing agent

---

# References

- `references/persona-template.md` — a generic persona/MOD template based on pattern 6
- `references/work-item-schema.json` — concrete JSON schema for the work-item triangle (pattern 3)
- `references/proactive-three-gates.md` — fuller worked example for pattern 4 in Python and TypeScript

---

## License

MIT. See LICENSE file.
