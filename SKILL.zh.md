---
name: agent-os-patterns
description: >
  设计 AI agent 产品时可复用的架构模式集。当你在设计或评审一个需要持久化状态、记忆、
  子 agent 编排、定时行为、主动出现、或 UI/运行时分离的 agent 系统时使用。涵盖
  filesystem-as-state（文件系统即状态）、memory-as-control-flags（记忆即行为开关）、
  sibling subagents（兄弟子 agent）、work-item triangle（任务三角）、
  three-gate proactive behavior（三门主动行为）、named failures（具名失败）、
  persona-by-examples（靠例子立人格）、UI/runtime sidecar split（UI 与运行时分离）。
  特别适合 chat agent、桌面 agent、OS-like agent、以及 Claude Code skill / harness 设计。
license: MIT
---

# Agent OS 设计模式集

一组从多个成熟 agent 系统（Claude Code、OpenClaw、几款商业桌面 agent 产品）中提炼出来的设计模式。当一个 agent 不只是 prompt——当它需要**状态、身份、记忆、子 agent、定时行为、和一种跨 session 延续的与用户的关系**——这些模式给你一套验证过的形状。

这些模式不是新发明，而是**最不令人意外的、能 work 的那一组选择**——从观察多个独立团队各自收敛到同样的形状中浮现出来的。

---

## 什么时候用这个 skill

当你（或对话中的用户）正在做以下任何一件事时激活：

- 从零设计一个 agent 产品，问"状态应该放在哪？"
- 给已有 agent 加持久化记忆或设置
- 决定如何处理需要委派的长任务（spawn 子 agent）
- 实现主动行为（agent 主动开口、定时 check-in、idle 时发消息）
- 讨论"这个 agent 该不该有人格？怎么强制人格？"
- 设计一个 Claude Code skill / mod / extension 的磁盘形态
- 评审 agent 架构的失败处理、可观测性、可扩展性

如果讨论纯属 prompting（一次性 completion，没有状态）—— **这个 skill 是大炮打蚊子**，跳过。

---

## 元模式：filesystem-as-state（文件系统即状态）

> 在读下面 7 个模式前，先内化这一条。其余都是它的推论。

agent 设计里**杠杆最大的单一选择**是：**把 agent 状态作为普通文件、放在用户 home 目录下的普通文件夹里**——而不是塞进不透明的数据库，也不是只放在云端。

为什么这条赢：

1. **可检查** —— 用户能 `ls` 和 `cat` 自己 agent 的"大脑"。没有"信我就行"的黑盒。
2. **可编辑** —— 用户能手改 memory、skills、mods。定制化几乎免费。
3. **可版本化** —— 整个目录树能 `git`、能备份、能用 Dropbox 同步。
4. **工具无关** —— 命令行工具、编辑器、搜索引擎全都已经能用。
5. **可移植** —— 换台机器就是 `rsync ~/.youragent/`。
6. **可恢复** —— agent 中途崩了，状态还在磁盘上；不需要"从日志里重建"。

具体地，一个成熟 agent 的 home 目录大概长这样：

```
~/.youragent/
├── mods/<name>/AGENT.md           # 人格（系统 prompt）作为可切换的 mod
├── resources/skills/<name>/       # skills，每个一个目录，含 SKILL.md
├── sessions/<scope>/              # 每个 session 的 transcript（jsonl）+ state.json
├── work-items/work_<id>.json      # 用户视角的任务 + checklist
├── outputs/<task-title>/          # 实际产出 artifacts；子 agent 的 cwd
├── memory/memory.md               # 全局记忆，markdown，可手编辑
├── memory/scopes/<scope>/         # 每 scope 的状态（时间戳、计数器等）
├── awareness/episodes/            # 主动出现的待发队列（被触发时排空）
├── awareness/notes/
├── attachments/<uuid>/            # 用户上传的文件，按 UUID 索引
├── logs/youragent-YYYY-MM-DD.log  # 每日应用日志
├── logs/trace-<sessionKey>.jsonl  # 每 session 的网络 trace
├── identity.json                  # 设备 id
├── auth.json, gateway-token       # 凭据
├── settings.json                  # 用户设置（建议加密存储）
└── chat-history.db                # SQLite，存需要查询的对话内容
```

留意手感：**一个实体一个目录**、**一条记录一个文件**、**散文用 markdown，状态用 JSON，关系数据才用 SQLite**。除了 attachments 几乎没有二进制。

当 chat 客户端同时也是 chat **应用**时，数据库管对话日志。其余一切——记忆、任务、skills、mods、outputs——都是普通文件。

---

# 七个模式

按"可移植性"排，第 1 条最便宜也最普适。

## 模式 1 — 记忆里塞行为开关，不只是事实

### 观察

成熟 agent 把知识存成这样的 markdown：

```markdown
# Memory

## Knowledge
- 用户日常用中文聊天，写代码用英文。
- 用户在写一篇关于倍速听力理解的论文。

## Onboarding
- status: completed
- completed: 2025-04-26T04:38:45Z

## Guidance Hints
- active: true
- declined_count: 0

---

## Recent
- [2025-04-26 12:49] 用户调试时偏好简短回复。
```

`## Knowledge` 之后那两段不是**事实**——是**行为开关**。在 agent 主动建议什么之前，它先读 `## Guidance Hints`。如果 `active: false`，闭嘴。如果 `declined_count >= 3`，自己把 `active` 设成 `false`，从此不再开口。

### 为什么 work

- **不需要第二套配置系统。** 处理事实的 `memory_read` / `memory_write` 工具同时处理偏好。一套心智模型。
- **用户可编辑。** "别再建议了"就是 markdown 里改一行——不需要专门的 settings UI。
- **可内省。** agent 行为出乎意料时，解释就在磁盘上。
- **原子。** 写一个开关跟写一条事实是同一个操作，走同样的 memory 机制。

### 怎么抄

在你 Claude Code 项目的 `CLAUDE.md` 里加一段：

```markdown
## Behavior Flags
- suggestion_hints: active
- code_review_depth: deep
- proactive_test_running: off
```

然后写一条 feedback memory：*"在主动建议无关改进之前先看 `## Behavior Flags`。如果 `suggestion_hints: off`，闭嘴。用户拒绝建议 3 次之后，把 `suggestion_hints` 设为 `off`。"*

agent 每个 session 读自己的记忆，自己 gate 自己。

---

## 模式 2 — 子 agent 是兄弟 session，不是嵌套调用

### 观察

委派长任务时，成熟 agent 不去撑大父 agent 的上下文窗口。它们 spawn 一个**兄弟 session**——一个完全独立的 agent，有自己的 session 目录：

```
sessions/
  main-session/
    transcript.jsonl              # 400KB
    state.json
  main-session-subagent-6fc52721/  # 兄弟，不是子节点
    transcript.jsonl              # 3.6MB
    run.json                      # 通过元数据反向链接
```

两者之间靠**元数据连接**，不靠嵌套：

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

### 为什么 work

- **崩溃隔离。** 子 agent 写出 3MB transcript 或者死循环，不污染父 agent 的上下文。
- **独立保留策略。** 每个 session 自己定 cleanup 规则。有些保留，有些自动删。
- **统一工具链。** 读 session 的工具自动读子 agent session。同一个日志查看器、同一个 replay 工具。
- **父上下文干净。** 父 transcript 只存"发下去的任务简报 + 拿回来的总结"——子 agent 的每一次工具调用不会进父上下文。
- **可恢复。** 子 agent 崩了，整个 transcript 在磁盘上，可以拿来调试。

### 怎么抄

委派的时候：

1. 建一个新 session 目录 `sessions/<parent>-subagent-<hash>/`
2. 写一个 `run.json` 记录：父 session 引用、任务简报、超时配置、cleanup 策略
3. spawn 子 agent 进程，把这个目录作为它的 session 根
4. 父 session 只存 `subagent_session_key`、`linked_work_id`、最终总结
5. 完成后，子 agent 的完整 transcript 在磁盘上可调试——但**不在**父上下文里

Claude Code 的话：用 Agent 工具时，把 spawn 出来的 agent 当兄弟对待——它的工作通过 ID 引用，**不要**inline 进 transcript。

---

## 模式 3 — Work-item ↔ output-dir ↔ run 是个三角

### 观察

多步任务被拆成**三个独立实体**，相互交叉引用：

1. **Work item** —— `work-items/work_<id>.json`。用户视角的意图：title、description、带逐项状态的 checklist、关联到的 runs。
2. **Output 目录** —— `outputs/<task-title>/`。**就是**做这个任务的 agent 的 cwd。**它本身就是交付物。**
3. **Run** —— `sessions/<run-id>/run.json`。一次 agent 调用：sessionKey、linkedWorkId、status、usage、error。

每一个都持有指向另外两个的指针。从任意一点出发都能走完整个三角。

实例：一个"生成 PPT"任务先建 work item `work_xxx`，spawn 一个子 agent run，cwd 是 `outputs/我的论文 PPT/`。这个目录里：`package.json`、`node_modules/`、`generate.js`、16 张 slide JPG、最终 `.pptx`。**目录本身就是交付物，不是某一个文件**。

### 为什么 work

- **目录可浏览。** 用户 `cd outputs/我的论文 PPT && open .` 直接看到所有产物，包括中间脚本。
- **多向导航。** 从 work item → 看 runs 和 outputs。从 outputs 里某个文件 → 反查到哪个 work item 创建了它。从 run 日志 → 看是哪个任务。
- **可恢复。** run 崩了，部分产出还在目录里。
- **可审计。** "agent 给这个任务产了啥？" → 看目录。

### 怎么抄

任何多步任务都：

1. 在 `outputs/<sanitize-后的任务名>/` 下建工作目录
2. 写一个 JSON 记录意图 + checklist（`work_xxx.json`）
3. agent 的 `cwd` 设为这个目录；它写的一切都在里面
4. 交叉链接：work item 引 run id；run 引 work item id；两者都引目录

哪怕在 Claude Code 单 session 里，开始多步任务时只要 `mkdir ~/work/<task>/` 把它当交付物对待——以后你会感谢自己。

---

## 模式 4 — 主动行为 = 三个门 AND 在一起

### 观察

纯 cron（"每 4 小时 ping 一次用户"）会打断深度工作。纯 idle 触发（"用户 5 分钟不动就开口"）会在每次喝咖啡后刷屏。**真正能 work** 的形状：

```
要不要主动开口 = (
    idle_for >= IDLE_THRESHOLD       # 门 1：用户停下来了
  AND
    距上次主动开口 >= COOLDOWN          # 门 2：节流
  AND
    有真正的事情要说()                # 门 3：有真理由
)
```

实际实现的日志大概长这样：

```
[caring] idle timer started scope=desktop:local delay=300000ms
[caring] idle timer cancelled scope=desktop:local         (用户在打字)
[awareness-delivery] skip: reason=no_pending_notes        (门 3 没过)
[awareness-delivery] skip: reason=origin_not_user         (上一轮是系统不是用户)
```

**门 3 是最关键、也最常被跳过的一道。** 它的意思是：**就算"该开口了"，也别为了开口而制造话题。** 没有真正的未完事项就闭嘴——一个待跟进的任务、一条变得相关的记忆、一个真信号触发的 check-in。

### 为什么 work

- **尊重 flow。** 不打断 coding session。
- **不催。** 节流确保用户不会在 5 分钟内连吃两条主动消息。
- **不水。** 没有门 3，agent 会退化到"刚才的回答有帮助吗？"——人类全宇宙最讨厌的句式。
- **可观测。** 每个 skip reason 都打日志，策略可调试。

### 怎么抄

把主动功能写成一个有显式门、每次 skip 都打日志的函数：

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

`last_proactive_at` 存到 scope 目录里（如 `memory/scopes/<scope>/last-reach-out-at`）。重启后还在。

---

## 模式 5 — 失败有名字，不被吞掉

### 观察

成熟 agent 的失败附加在**失败实体本身**上，用人话写：

```json
// work-items/work_xxx.json
{
  "id": "work_xxx",
  "title": "生成第一印象画像",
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

注意两件事：

1. `cancelReason` 是**完整的句子**，不是 enum。未来的你冷启动读一眼就懂发生了啥。
2. 这次 run **errored 了，但仍然 announce 给了用户**——部分产出和错误信息一起送出。用户同时看到：失败了什么 + 还能用什么。

### 为什么 work

- **postmortem 自己写好了。** reason 已经在实体上。
- **部分价值不浪费。** 50 turn 超限的子 agent 产出了能用的草稿，不该被丢掉。
- **用户信任。** "失败了，这是我做出来的，这是为啥失败的"远胜过"发生错误"。
- **不假装成功。** agent 不会把翻车包装成胜利。

### 怎么抄

agent 失败时：

1. **写一个完整的句子作为 reason** 到 work item / task / record。不是错误码、不是 "ERR_TIMEOUT"——一个**句子**。
2. **如果部分产出有价值就 ship 出去。** 别让用户被"等全部成功"门槛挡住，看不到正在进行的产物。
3. **两者一起 surface。** 给用户的消息说"失败了什么 + 现有什么"。

Python：

```python
@dataclass
class Outcome:
    status: Literal["ok", "partial", "failed"]
    artifact: Optional[Path]   # 即使 status != ok 也可能有
    failure_reason: Optional[str]   # 有的话必须是句子
```

---

## 模式 6 — 人格靠 prompt + 大量例子，不靠 fine-tune

### 观察

人格最鲜明的那些 agent **没有** fine-tune。它们每个人格写一个 ~8KB 的 markdown 文件（"MOD"），**作为系统 prompt 加载**。反复出现的结构：

```
# <角色名>

You're <角色名> — <一句话定调>。

## How You Talk
<2-3 段：腔调、register、品味>

## Response Rules
### Rule 1: <最高优先级>
### Rule 2: ...
（通常 5-7 条按数字排优先级的规则）

## Never
- <非常具体的反模式，附例子>
- <要避开的字词选择>
- <腔调失误："I understand your feelings"、"It depends" 等>

## Examples
### <情绪类别 1>
User: <消息>
You: <理想回复>

User: <变体>
You: <理想回复>

### <情绪类别 2>
...
```

关键洞察：**这个文件按行数算大头是具体例子，不是抽象规则。** 一个有 5 条规则 + 30 个例子的人格定义，**始终**比 30 条规则 + 5 个例子的强。

例子覆盖：

- 5-8 个情绪类别（开玩笑、吐槽、丧、兴奋、闲聊、求助、拒绝等）
- agent 的所有主要语言，每种都有例子
- 团队**踩坑学到**的边缘情况（"用户说 X 时，俗套回复是 Y，请改用 Z"）

### 为什么 work

- **例子带 taste，规则带不了。** "别 servile" 是模糊的；6 个"避开 servile"的例子是清晰的。
- **失败分析时可发现。** 人格翻车时，你加例子修，不是改抽象规则。
- **跨模型可移植。** 写得好的例子文件换模型时只需小改。
- **可评审。** 非工程师（编辑、设计师）能 review、改例子；抽象规则要先翻译。

### 怎么抄

设计 agent 人格时：

1. 最多 5-7 条排序的规则。需要更多就是欠定义。
2. 让一个写手（或你进入写手模式）按情绪/情境分类，生成 30+ 对"用户说 X / 你说 Y"的例子。
3. 包含用户的主要语言——英文例子不会自动迁移到中文用户（单字选词差别巨大）。
4. 生产环境人格翻车时：**加例子，不要加规则**。

详见 `references/persona-template.zh.md`，是个通用填空模板。

---

## 模式 7 — 用 localhost sidecar 把 UI 和 agent 运行时分开

### 观察

需要真实 OS 访问（文件操作、子进程、native API）同时也要 polished UI 的桌面 agent，常见这种切分：

```
┌────────────────────┐         ┌──────────────────────────┐
│  UI 进程             │  TCP    │  Agent 运行时进程             │
│ （Electron, sandbox）◀──────▶│ （Node, Python, 全 FS 权限）  │
│  - chat 窗口         │127.0.0.1│  - 工具执行                  │
│  - 设置 UI           │         │  - spawn 子 agent           │
│  - 语音 IO            │         │  - 文件系统访问                │
└────────────────────┘         └──────────────────────────┘
```

具体地：Electron renderer 跟 `youragent-server.cjs`（或 .py、或 .go）走 `127.0.0.1:<port>`。renderer 在 sandbox 里（Chromium 的安全模型）；sidecar 不在。

### 为什么 work

- **崩溃隔离。** UI 卡死不杀 agent run，反之亦然。
- **能力分离。** UI 拿标准 browser sandbox；sidecar 能做用户自己能做的所有事（subprocess、fs、网络）。
- **独立重启。** 热重载 UI 不丢 agent 状态。
- **升级路径清晰。** sidecar 升级跟 UI 升级解耦。
- **多客户端选项。** sidecar 一旦讲 localhost 协议，你可以同时有 CLI、桌面 app、tray 三个客户端共用一个 agent。

### 为啥不直接 Electron 一个进程搞定？

可以。但你会跟 sandbox 永久打架，UI 线程会被工具执行 block，agent 里任何未捕获的 rejection 都会崩 chat 窗口。sidecar 切分付出的成本是 ~200 行 bridge 代码，回报是永久的。

### 怎么抄

最小 sidecar 设置：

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
  // 把 port 写到一个 UI 能读的发现文件
  require('fs').writeFileSync(`${process.env.HOME}/.youragent/server.port`, String(port));
});
```

UI 读 `server.port`，开 TCP/HTTP 连本地。完事。

更简单的单二进制设置：同进程跑两个 goroutine/线程，一个跑 UI bridge，一个跑 agent 执行，中间一个 channel。失去崩溃隔离，但保留概念上的切分。

---

# 这些模式怎么组合

模式之间不是独立的——它们互相强化：

- **filesystem-as-state**（元）让其余一切成为可能——没有磁盘状态，兄弟子 agent 和任务三角无处安放。
- **memory-as-control-flags**（模式 1）是让**主动行为**（模式 4）变得礼貌的关键——第三个门"有事说"通常从记忆里读。
- **兄弟子 agent**（模式 2）和**任务三角**（模式 3）合起来给你工作流的基础：用户任务 spawn 子 agent，每个子 agent 写到任务的 output 目录。
- **具名失败**（模式 5）让上面这一切可调试。没有它，其余都是黑盒。
- **靠例子立人格**（模式 6）跟其他正交，但跟其他都搭——人格塑造 agent **怎么**回应，架构决定它**能**做什么。
- **UI/runtime split**（模式 7）是部署形态，是上面一切能被诚实实现的前提。

完整 agent 设计用全部 7 条。大多数生产 agent 用 4-5 条，相应感觉就少几分 polish。

---

# Anti-pattern（千万别做）

下面是反过来的——会产生哪种症状的选择：

| Anti-pattern | 症状 |
|---|---|
| 状态藏在不透明数据库（Postgres、加密 blob） | 用户问"它都记住我啥了"→ 没有好答案 |
| 子 agent 直接 inline 进父上下文 | 父 transcript 涨到 MB 级，prompt cache miss，OOM |
| 一个任务一个文件 | 用户看不到中间产物；部分产出无法恢复 |
| 纯 cron 主动行为（没有 idle gate） | 打断深度工作；用户禁用功能 |
| 失败用 enum 码（`ERR_TIMEOUT_3`） | postmortem 要翻译；用户看到"发生错误" |
| 人格用"you are a helpful assistant" + 1-2 段 | 5 轮内回退到 baseline 腔调 |
| 全部逻辑塞 Electron 一个进程 | 工具执行卡 UI；永久跟 sandbox 打架 |
| `feature_flag: off` 但每 60s 写 INFO 日志 | 刷爆每日 log；新读日志的人以为出问题了 |

---

# 跟这个 skill 搭得起来的其他 skills

- `claude-code-skill-author`（或本地叫别的名字）—— 写本 skill 描述的那种 skill 文件
- 一个写人格的 skill —— 把模式 6 落到实处
- 一个迁移规划 skill —— 把这些模式回溯改造到已有 agent 上

---

# References

- `references/persona-template.zh.md` —— 模式 6 的通用人格/MOD 模板
- `references/work-item-schema.json` —— 模式 3 的具体 JSON schema
- `references/proactive-three-gates.zh.md` —— 模式 4 的 Python + TS 完整实现

---

## License

MIT。详见 LICENSE 文件。
