# openclaw-shared-memory-manager

[English](./README.md) | [简体中文](./README.zh-CN.md)

这是一个偏隐私优先的 OpenClaw 共享记忆治理 skill。它的目标不是把所有聊天都永久存起来，而是让一个 dispatcher agent 安全地维护跨私聊、协同群、项目群和多个 specialist agent 的长期共享记忆桥。

## 版本

- 当前版本：`v1.1.0`
- 开源协议：`MIT`

## 这个 skill 解决什么问题

真实的多 agent 架构里，记忆通常会自然分成两层：

- 每个 specialist agent 需要自己的私有长期记忆
- 整个团队还需要一个统一的共享桥，用来沉淀项目事实、跨聊天上下文和派活状态

这个 skill 就是用来定义和治理这座桥的。

## v1.1.0 增加了什么

- 更清晰的 dispatcher 驱动型完整流程
- 更明确的依赖说明，包括本地 embedding 方案
- 更完整的输出约定，说明一次成功更新应产出什么
- 更强的隐私、安全与清理规则
- 面向公开复用的中英文双语仓库文档

## 架构建议

推荐的运行方式：

- 由 `main` 或其他 dispatcher agent 负责共享记忆治理
- 每个 specialist 只维护自己工作区里的私有长期记忆
- 根工作区只存统一的 canonical shared notes

典型目录结构：

```text
memory/
  groups/
    GROUP_INDEX.md
    <group-slug>.md
  projects/
    PROJECT_INDEX.md
    <project-slug>.md
  system/
    cross-chat-memory-policy.md
    dispatch-and-delegation-protocol.md
    memory-safety-rules.md
```

## 依赖模型

必需：

- 支持 skill 加载的 OpenClaw
- 一个可写的根工作区
- `memory/` 下的共享记忆目录
- 一个能够发现并触发本 skill 的 dispatcher agent

推荐：

- OpenClaw 原生 `memorySearch`
- 本地 embedding 提供者，例如 `Ollama + mxbai-embed-large`
- 每个 specialist agent 都有自己的 `MEMORY.md` 和本地 `memory/`

不需要：

- 云端记忆同步
- 全量聊天转录索引
- 外部向量数据库

## 与 Ollama 的关系

`mxbai-embed-large` 本身就是 embedding 模型，适合这套方案。这个 skill 不会直接调用 Ollama，它默认你的 OpenClaw 记忆层已经具备索引和检索能力。在这种分工下：

- Ollama 负责提供 embeddings
- `memorySearch` 或你的检索层负责找回相关笔记
- 这个 skill 负责治理“什么内容应该被写入长期共享记忆”

## 完整流程

### 1. 识别共享范围事件

下面这些情况适合触发本 skill：

- 新出现一个会长期存在的群
- 某个项目开始跨私聊、跨群、跨多个 agent
- dispatcher 开始给 specialists 派活
- 某个 surface 里的 durable 信息需要同步到另一个 surface
- 共享记忆文件需要清理或安全审查

### 2. 判断当前 surface 类型

把当前对话归类为：

- 协同群
- 项目群
- 仅私聊

只有当这个 surface 是长期的、后面还会持续使用时，才创建 durable shared memory。

### 3. 写入前先读共享桥

优先检查这些共享文件：

- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- 已存在的 canonical group note 或 project note

### 4. 维护 canonical notes

需要维护：

- 每个长期群一份 canonical note
- 每个共享项目一份 canonical note

典型目标文件：

- `memory/groups/<group-slug>.md`
- `memory/projects/<project-slug>.md`

### 5. 只同步 durable facts

只有这些可能跨时间、跨聊天、跨 agent 持续有价值的信息，才应该进入共享记忆：

- purpose
- scope
- decisions
- owners
- blockers
- next steps
- 影响多个 agent 的用户规则

### 6. 派活必须结构化

跨 agent 协作时，项目 note 最好固定写成下面这些字段：

- owner
- scope
- expected output
- status
- blocker
- next step

这样 specialist 之后可以通过记忆检索直接恢复任务状态。

### 7. 返回最小可持续更新结果

一次完成的共享记忆更新，dispatcher 应该能明确返回：

- 创建了什么或更新了什么
- 哪些 canonical 文件现在保存着这次的 durable 状态
- 哪些内容因为安全原因被刻意排除

## 安全模型

应该存：

- durable summaries
- project scope
- ownership
- blockers
- next steps
- shared user rules

不应该存：

- secrets
- API keys
- app credentials
- 原始 metadata dump
- 长段逐字聊天转录
- 一次性噪音内容

如果某个文件已经很像“聊天镜像”，应在必要时先归档原件，再把可索引版本替换成紧凑的安全摘要。

## 安装方式

把这个仓库复制到 OpenClaw 的 skills 目录下：

```text
<workspace>/skills/shared-memory-manager/
```

然后确保 dispatcher agent 能发现并触发它。

## 推荐使用方式

1. 把 skill 安装到根 OpenClaw 工作区。
2. 每个 specialist 的私有记忆继续放在各自工作区。
3. 由 dispatcher 统一维护 `memory/groups/`、`memory/projects/` 和 `memory/system/`。
4. 使用 `Ollama + mxbai-embed-large` 这类本地 embedding 方案做检索。
5. 永远优先更新 canonical note，而不是到处复制镜像文件。

## 仓库内容

- `SKILL.md`：可复用的技能指令
- `agents/openai.yaml`：供技能发现和 UI 展示使用的元数据
- `references/group-note-template.md`：共享群 note 模板
- `references/project-note-template.md`：共享项目 note 模板
- `references/system-files-template.md`：共享治理系统文件模板
- `examples/root-memory/`：最小化的根工作区共享记忆桥示例
- `SECURITY.md`：面向公开复用的隐私和安全规则

## 面向公开仓库的隐私要求

这个仓库刻意保持通用化，不应该包含：

- 用户自己的工作区路径
- 群 ID
- 飞书元数据
- 应用凭证
- 私有记忆内容

如果你把它放在公开 GitHub 仓库里，真实运行数据应始终放在仓库外，仓库里只保留模板和规则。

