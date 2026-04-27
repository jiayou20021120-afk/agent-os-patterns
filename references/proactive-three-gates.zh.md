# 模式 4 完整实现：三门主动行为

> [English version →](./proactive-three-gates.md)

把模式 4 展开成具体的参考实现 + 让它在生产里能 work 的运维细节。

## 决策函数

```python
from dataclasses import dataclass
from pathlib import Path
from time import time
from typing import Optional, Callable, List

IDLE_THRESHOLD_S = 5 * 60       # 门 1：用户安静了 5 分钟
COOLDOWN_S       = 30 * 60      # 门 2：30 分钟内不再开口两次
# 门 3 没有常量 —— 它是"是否有真实的、非编造的事情要说"


@dataclass
class ProactiveDecision:
    will_reach_out: bool
    skip_reason: Optional[str]   # will_reach_out=False 时一定有
    reason_to_say: Optional[str] # will_reach_out=True 时一定有


def should_reach_out(
    *,
    now: float,
    last_user_input_at: float,
    last_proactive_at: float,
    pending_notes: List[str],
    last_turn_origin: str,         # "user" | "agent" | "system"
) -> ProactiveDecision:

    # 门 1：idle 够久了吗？
    if (now - last_user_input_at) < IDLE_THRESHOLD_S:
        return ProactiveDecision(False, "not_idle", None)

    # 门 2：冷却过了吗？
    if (now - last_proactive_at) < COOLDOWN_S:
        return ProactiveDecision(False, "cooldown", None)

    # 门 3a：别在自己的消息后面再开口一次
    if last_turn_origin != "user":
        return ProactiveDecision(False, "origin_not_user", None)

    # 门 3b：真的有事要说吗？
    if not pending_notes:
        return ProactiveDecision(False, "no_pending_notes", None)

    # 三门都过了。挑最相关的那条 pending note。
    return ProactiveDecision(True, None, pending_notes[0])
```

## 把冷却时间持久化到磁盘

`last_proactive_at` 必须挺过 agent 重启。存到 scope 目录下的小文件里：

```python
TIMESTAMP_FILE = Path.home() / ".myagent" / "memory" / "scopes" / "default" / "last-proactive-at"

def read_last_proactive() -> float:
    if not TIMESTAMP_FILE.exists(): return 0.0
    return float(TIMESTAMP_FILE.read_text().strip())

def write_last_proactive(ts: float) -> None:
    TIMESTAMP_FILE.parent.mkdir(parents=True, exist_ok=True)
    TIMESTAMP_FILE.write_text(str(ts))
```

（**不要**塞进主 memory.md——它变化太频繁，会制造噪音。）

## `pending_notes` 从哪来？

这是这个模式里**最容易被忽视**的一部分。合法的"要说的事"来源：

- **过往任务的跟进** —— "你上周四让我起草的报告好了"。利用任务三角：任何 `status: completed` 且 `announceDelivered: false` 的 work item 都是候选。
- **记忆观察** —— 记忆里出现了用户没被告知的新条目（"注意到你三次提到这个论文 deadline——要我帮你跟踪吗？"）。
- **定时任务结果** —— cron 触发的总结现在好了（"早间 briefing 备好了，你想看的时候喊我"）。
- **外部信号** —— 如果 agent 能访问邮件 / 日历 / 文件监听器，一个真事件（"15 分钟后有会，需要的文档你还没动"）。

什么**不是**合法来源：

- "好久没说话了"（这只是门 1，不是理由）
- "用户可能想知道我能做什么"（人为制造的 outreach —— 杀信任）
- "我应该问问需不需要帮忙"（宇宙级 anti-pattern）

如果你的 `pending_notes` 队列经常是空的，agent 就是没事说，**它就该闭嘴**。这是 feature，不是 bug。

## TypeScript 实现草图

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

## 运维规矩

### 永远记 skip reason

每次返回 `willReachOut: false` 都该打日志带 reason。**这是单个最有用的调试信号。** 用户抱怨"agent 不主动说话了"时，你 grep skip reason 立刻知道是 cooldown bug、idle 阈值太高、还是真没事。

```
[proactive] skip: not_idle           (last_user_input_at_age=42s)
[proactive] skip: cooldown            (last_proactive_at_age=8m)
[proactive] skip: no_pending_notes
[proactive] skip: origin_not_user     (last_turn=system)
[proactive] reach_out                 (reason="follow-up on work_xxx")
```

### 暴露成可调参数

把 `IDLE_THRESHOLD_S` 和 `COOLDOWN_S` 做成用户可配置，最好走 memory flag（模式 1）：

```markdown
## Behavior Flags
- proactive_idle_threshold_min: 5
- proactive_cooldown_min: 30
- proactive_active: true  # 整个功能的 kill switch
```

那个 kill switch（`proactive_active: false`）**不可妥协**。一部分用户喜欢这个功能；一部分觉得打扰。两种用户都得伺候。

### 送出后从队列里退役

`willReachOut: true` 发完消息后：

```python
write_last_proactive(now)
remove_from_queue(pending_notes[0])
log_delivery(...)
```

已经送过的 note 不该再次成为候选。（例外：跟进提醒，应该带延迟重排队。）

### 单测门的逻辑，跟 agent runtime 解耦

这是纯函数代码。**值得**独立于 agent runtime 写单测：

```python
def test_idle_gate():
    d = should_reach_out(
        now=1000,
        last_user_input_at=999,    # 1 秒前——没 idle
        last_proactive_at=0,
        pending_notes=["x"],
        last_turn_origin="user",
    )
    assert d.will_reach_out is False
    assert d.skip_reason == "not_idle"
```

覆盖 4 条 skip 路径 + 1 条成功路径，5 个测试。

## 常见错误

1. **跳过门 3。** 大多数团队建了门 1 + 门 2 就以为完事。**门 3 才是"温暖陪伴"和"粘人聊天机器人"的分水岭。**
2. **冷却基于"上次检查"而不是"上次成功送达"。** 应该比较**上次真正送出**的时间，不是上次 check 的时间。否则一个高频检查的 agent 永远不会真的送出。
3. **冷却只存在内存里。** 进程重启清零；用户连吃两条主动消息，信任崩塌。**永远持久化到磁盘。**
4. **没有日志信号。** 没有 skip reason 在日志里，上游某个东西崩了导致主动功能失效时你完全无法调试。
5. **没有 kill switch。** 一部分用户**讨厌**这整类功能。没有关闭开关，他们要么离开你产品、要么去社交媒体抱怨。memory flag、设置 UI 里露出来、内向用户群默认 *opt-in*。
