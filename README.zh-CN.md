# baton

**让上下文比会话活得更久。** 这个 skill 把长线项目的规矩、授权、进展、决策和踩过的坑，放进仓库里几份短小的文档。任何 agent（Claude Code、Codex、Cursor、Gemini CLI）或同事接手时，都能从上一位停下的地方继续。

## 为什么需要

一个跑几周的项目会经历几十个 agent 会话。每个新会话都从零开始，而最容易丢的恰恰是最贵的东西：用户定过什么、为什么；什么绝对不能做；哪些共享资源能用到什么时候；上次在哪里出过事。baton 把这些放在固定位置、用固定格式记录，再用几条规则让它保持简短、准确。

它来自几个月由 agent 主导的科研项目（在共享 GPU 集群上训练模型、赶论文截稿），同样适用于产品开发、运维和其他长线任务。

## 文档结构

```
AGENTS.md          硬性规矩 + 当前授权（带到期时间）；第一行指向 docs/README.md
CLAUDE.md          只有一行：@AGENTS.md
docs/
  README.md        目标、阅读顺序、位置速查              （只留当前版本，≤ 60 行）
  STATUS.md        当前状态、进行中的任务及负责人、日期、下一步（只留当前版本，≤ 80 行）
  DECISIONS.md     D1…Dn：决定 / 为什么 / 影响 / 用户原话  （只追加）
  PITFALLS.md      P1…Pn：现象 → 原因 → 规避              （只追加）
  LOG.md           按日期的历史和更正                    （只追加）
```

核心规则：

- **只留一个当前版本。** 状态文档只写现在成立的事，更正和来龙去脉进 LOG。
- **记用户原话。** 决策和授权都记下用户的原话和日期。
- **标出证据位置。** 每条状态都能查证；旧文档里的数字先核实再引用。
- **授权会到期。** 长任务在授权结束前自己停下。
- **多个 agent 可以同时工作。** 每个进行中的任务都写明负责人。

## 用法

只有三句话要记，而且平时基本用不到：

| 说 | 效果 |
|---|---|
| `baton init` | 建立文档结构；已有文档的仓库会先给出迁移方案，等你同意 |
| `baton sync` | 更新状态、日志、决策和坑。agent 在完成一件事、你做出决定、会话结束前也会自己执行 |
| `baton pause` | 封档：东西在哪、删了什么、怎样恢复 |

新 agent 不需要任何指令：`AGENTS.md` 会告诉它先读什么。

填好的示例见 [`examples/ledger-api`](examples/ledger-api)。

## 安装

Claude Code：

```bash
git clone https://github.com/Moviw/baton && cp -r baton/skills/baton ~/.claude/skills/
```

Codex：

```bash
git clone https://github.com/Moviw/baton && cp -r baton/skills/baton ~/.codex/skills/
```

其他 agent：把 `skills/baton/references/templates/` 拷进仓库，agent 会读 `AGENTS.md`。如果你的 agent 不支持 skill，把 `skills/baton/SKILL.md` 里的写入规则贴进 `AGENTS.md`。

## 许可证

MIT
