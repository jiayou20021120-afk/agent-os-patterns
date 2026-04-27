# Pattern 4 worked example: proactive behavior with three gates

> [中文版 →](./proactive-three-gates.zh.md)

This file expands Pattern 4 with concrete reference implementations and the operational details that make it work in production.

## The decision function

```python
from dataclasses import dataclass
from pathlib import Path
from time import time
from typing import Optional, Callable, List

IDLE_THRESHOLD_S = 5 * 60       # gate 1: user has been quiet for 5 min
COOLDOWN_S       = 30 * 60      # gate 2: don't reach out twice within 30 min
# gate 3 has no constant — it's "is there real, non-manufactured business?"


@dataclass
class ProactiveDecision:
    will_reach_out: bool
    skip_reason: Optional[str]   # always set when will_reach_out is False
    reason_to_say: Optional[str] # set when will_reach_out is True


def should_reach_out(
    *,
    now: float,
    last_user_input_at: float,
    last_proactive_at: float,
    pending_notes: List[str],
    last_turn_origin: str,         # "user" | "agent" | "system"
) -> ProactiveDecision:

    # Gate 1: idle long enough?
    if (now - last_user_input_at) < IDLE_THRESHOLD_S:
        return ProactiveDecision(False, "not_idle", None)

    # Gate 2: cooldown elapsed?
    if (now - last_proactive_at) < COOLDOWN_S:
        return ProactiveDecision(False, "cooldown", None)

    # Gate 3a: don't proactively follow your own messages
    if last_turn_origin != "user":
        return ProactiveDecision(False, "origin_not_user", None)

    # Gate 3b: is there actually something to say?
    if not pending_notes:
        return ProactiveDecision(False, "no_pending_notes", None)

    # All three gates passed. Pick the most relevant pending note.
    return ProactiveDecision(True, None, pending_notes[0])
```

## Persisting the cooldown across restarts

`last_proactive_at` must survive the agent restarting. Store as a single timestamp in a tiny file under your scope's directory:

```python
TIMESTAMP_FILE = Path.home() / ".myagent" / "memory" / "scopes" / "default" / "last-proactive-at"

def read_last_proactive() -> float:
    if not TIMESTAMP_FILE.exists(): return 0.0
    return float(TIMESTAMP_FILE.read_text().strip())

def write_last_proactive(ts: float) -> None:
    TIMESTAMP_FILE.parent.mkdir(parents=True, exist_ok=True)
    TIMESTAMP_FILE.write_text(str(ts))
```

(Don't put this in your main memory.md — it changes too often and would create churn.)

## Where do `pending_notes` come from?

This is the most-overlooked part of the pattern. Sources of legitimate "things to say":

- **Follow-ups on past tasks** — "the report you asked me to draft last Thursday is ready." Use the work-item triangle: any work item with `status: completed` whose `announceDelivered: false` is a candidate.
- **Memory observations** — when memory acquires a new entry that the user hasn't been told about ("noticed you've mentioned this thesis deadline three times — want me to track it?").
- **Scheduled task results** — a cron-fired summary that's now ready ("your morning briefing is queued whenever you want it").
- **External signal** — if the agent has access to email / calendar / file watchers, a real event ("you have a meeting in 15 min and the doc you need is still untouched").

What is **not** a legitimate source:

- "It's been a while since I said anything" (that's just gate 1, not a reason)
- "The user might want to know what I can do" (manufactured outreach — kills trust)
- "I should ask if they need help" (the universal anti-pattern)

If your `pending_notes` queue is consistently empty, your agent has nothing to proactively say, and it should stay quiet. That's a feature, not a bug.

## TypeScript implementation sketch

```typescript
type ProactiveDecision =
  | { willReachOut: true; reason: string }
  | { willReachOut: false; skipReason: SkipReason };

type SkipReason = "not_idle" | "cooldown" | "origin_not_user" | "no_pending_notes";

function shouldReachOut(input: {
  now: number;
  lastUserInputAt: number;
  lastProactiveAt: number;
  pendingNotes: string[];
  lastTurnOrigin: "user" | "agent" | "system";
}): ProactiveDecision {
  const { now, lastUserInputAt, lastProactiveAt, pendingNotes, lastTurnOrigin } = input;
  if ((now - lastUserInputAt) < IDLE_THRESHOLD_MS)   return { willReachOut: false, skipReason: "not_idle" };
  if ((now - lastProactiveAt) < COOLDOWN_MS)          return { willReachOut: false, skipReason: "cooldown" };
  if (lastTurnOrigin !== "user")                      return { willReachOut: false, skipReason: "origin_not_user" };
  if (pendingNotes.length === 0)                      return { willReachOut: false, skipReason: "no_pending_notes" };
  return { willReachOut: true, reason: pendingNotes[0] };
}
```

## Operational rules

### Always log skip reasons

Every check that returns `willReachOut: false` should log the skip reason. This is the single most useful debug signal. When a user complains "the agent never reaches out anymore," you grep the log for skip reasons and immediately see whether it's cooldown bug, idle threshold too high, or genuinely no notes pending.

```
[proactive] skip: not_idle           (last_user_input_at_age=42s)
[proactive] skip: cooldown            (last_proactive_at_age=8m)
[proactive] skip: no_pending_notes
[proactive] skip: origin_not_user     (last_turn=system)
[proactive] reach_out                 (reason="follow-up on work_xxx")
```

### Tunables to expose

Make `IDLE_THRESHOLD_S` and `COOLDOWN_S` user-configurable, ideally via memory flags (Pattern 1):

```markdown
## Behavior Flags
- proactive_idle_threshold_min: 5
- proactive_cooldown_min: 30
- proactive_active: true  # kill-switch for the whole feature
```

The kill switch (`proactive_active: false`) is non-negotiable. Some users want this feature; others find it intrusive. Both must be served.

### Retire the queue entry after delivery

When `willReachOut: true`, after sending the message:

```python
write_last_proactive(now)
remove_from_queue(pending_notes[0])
log_delivery(...)
```

A note that was delivered should not be candidate again. (Exception: follow-up reminders, which should re-queue with a delay.)

### Test the gate logic in isolation

This is pure-function code. It deserves unit tests independent of the agent runtime:

```python
def test_idle_gate():
    d = should_reach_out(
        now=1000,
        last_user_input_at=999,    # 1s ago — not idle
        last_proactive_at=0,
        pending_notes=["x"],
        last_turn_origin="user",
    )
    assert d.will_reach_out is False
    assert d.skip_reason == "not_idle"
```

Cover all four skip paths plus the success path. Five tests.

## Common mistakes

1. **Skipping gate 3.** Most teams build gates 1 + 2 and call it done. Gate 3 is what separates "warm presence" from "needy chatbot."
2. **Cooldown that resets on every check.** The cooldown should compare against the last *successful* outreach, not the last *check*. Otherwise a busy agent that checks every second never sends.
3. **Cooldown stored only in memory.** Process restart resets it; user gets two messages in a row and trust is broken. Always persist to disk.
4. **No log signal.** Without skip reasons in the log, you can't debug why proactive features stopped working when something upstream broke.
5. **No kill switch.** Some users hate this entire feature class. They will leave your product if there's no off switch — or worse, complain on social media. Memory flag, exposed in settings UI, default to *opt-in* if your audience skews introverted.
