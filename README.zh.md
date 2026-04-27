# agent-os-patterns

> [English version →](./README.md)

一个 Claude Code skill，把构建 AI agent 产品时反复出现的 **7 个可复用设计模式**沉淀下来——从观察多个成熟 agent 代码库（Claude Code、OpenClaw、几款商业桌面 agent 产品）中提炼。

如果你正在设计一个需要**状态、记忆、子 agent、定时行为、人格、主动出现**的 agent，这个 skill 给每个组件一个验证过的形状。

## 仓库里有什么

| 文件 | 内容 |
|---|---|
| [`SKILL.md`](./SKILL.md) / [`SKILL.zh.md`](./SKILL.zh.md) | 主 skill：元模式（filesystem-as-state） + 7 个模式 + anti-pattern |
| [`references/persona-template.md`](./references/persona-template.md) / [`.zh.md`](./references/persona-template.zh.md) | 模式 6（人格靠例子）的填空模板 |
| [`references/work-item-schema.json`](./references/work-item-schema.json) | 模式 3（任务三角）的 JSON Schema |
| [`references/proactive-three-gates.md`](./references/proactive-three-gates.md) / [`.zh.md`](./references/proactive-three-gates.zh.md) | 模式 4（三门主动行为）的 Python + TypeScript 完整实现 |

## 七个模式速览

| # | 模式 | 一句话 |
|---|---|---|
| 1 | **记忆里塞行为开关，不只是事实** | 行为开关跟事实存在同一个 markdown 文件里。agent 读自己的记忆来 gate 自己的行为。 |
| 2 | **子 agent 是兄弟 session，不是嵌套调用** | 委派的任务有自己的 session 目录。父上下文保持干净；崩溃保持隔离。 |
| 3 | **Work-item ↔ output-dir ↔ run 是三角** | 三个独立实体相互交叉引用。**目录本身是交付物**，不是某一个文件。 |
| 4 | **主动行为 = 三个门 AND 在一起** | idle 阈值 AND 冷却 AND 真有事说。**第三个门**是大多数团队跳过的那个。 |
| 5 | **失败有名字，不被吞掉** | 失败用一个完整句子附在失败实体上。部分产出和错误一起送出。 |
| 6 | **人格靠 prompt + 大量例子，不靠 fine-tune** | 一个人格一个 markdown 文件。大头是具体对话例子，不是抽象规则。 |
| 7 | **用 localhost sidecar 把 UI 和 agent 运行时分开** | UI 进程 + agent 进程通过 `127.0.0.1` 通信。崩溃隔离、能力分离、升级简单。 |

让上面这些都能 work 的最高杠杆选择：**把 agent 状态作为普通文件、放在用户 home 目录下的普通文件夹里。** 读 7 个模式之前先在 `SKILL.md` 里读元模式。

## 作为 Claude Code skill 安装

把整个目录 clone 进本地 Claude Code skills 目录：

```bash
git clone https://github.com/jiayou20021120-afk/agent-os-patterns.git ~/.claude/skills/agent-os-patterns
```

Claude Code 会自动发现这个 skill，在你讨论 agent 架构、多步任务委派、记忆设计、人格写作、主动行为时把它带出来。无需额外配置。

## 应该激活这个 skill 的场景

- "这个 agent 的状态该放哪？"
- "skills/personas/memory 都放哪？"
- "我应该 spawn 子 agent 还是把这个任务接到当前 session？"
- "为什么我的 agent 感觉 servile / 啰嗦 / 不一致？"
- "怎么让 agent 主动出现但又不烦人？"
- "帮我设计这个 agent 系统的失败处理。"

如果对话纯属 prompting（一次性 completion，没有持久化状态）—— 这个 skill 是大炮打蚊子，跳过。

## **不**应该激活的场景

- 纯 prompt engineering，不涉及持久状态
- ML 训练 / fine-tune 问题
- 跟 agent 架构无关的 deployment / DevOps
- 库特定的 debug

## 当文档读（不当 skill 用）

不是必须当 skill 用。`SKILL.md` 和 `references/` 直接当文档读也成。设计或评审 agent 系统时浏览 `SKILL.md` 里的 7 个模式；对那个你想真的去实现的模式，深入读 `references/` 里对应的文件。

## 贡献

模式只在**跨产品观察到 3 次以上**时才进。Anti-pattern 加入时必须附带它会产生的具体症状。欢迎 PR——请说明你在哪些 agent 产品里观察到（脱敏后说也行），以及它产生了什么症状或改进。

## License

MIT。详见 [LICENSE](./LICENSE)。

## 致谢

这个 skill 是个综合，模式不是原创——它们是**最不令人意外、能 work 的那一组选择**——从观察多个独立团队各自收敛到同样形状中浮现。功劳归原系统的构建者；提炼里的错误归我。
