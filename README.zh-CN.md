# openclaw-shared-memory-manager

[English](./README.md) | [简体中文](./README.zh-CN.md)

这是一个偏隐私优先的 OpenClaw 共享记忆治理 skill。它的目标不是把所有聊天都永久存起来，而是让一个 dispatcher agent 安全地维护跨私聊、协同群、项目群和多个 specialist agent 的长期共享记忆桥。

## 版本

- 当前版本：`v1.1.0`
- 开源协议：`MIT`

## 测试环境

当前已验证环境：

- Windows
- 基于 PowerShell 的本地工作流
- OpenClaw 多 agent 工作区
- 本地 Ollama embedding，使用 `mxbai-embed-large`

当前未验证：

- macOS
- Linux

因此目前仓库只能明确说在 Windows 环境下实际整理和验证过。macOS 还没有测过，文件路径、换行风格和 OpenClaw 本地行为需要你自行验证。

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

### 方式 A：使用 Git 克隆

```bash
git clone https://github.com/KongDS-alien/openclaw-shared-memory-manager.git
```

然后把仓库复制或软链接到 OpenClaw 的 skills 目录下：

```text
<workspace>/skills/shared-memory-manager/
```

### 方式 B：下载 ZIP

1. 在 GitHub 下载仓库 ZIP。
2. 解压到本地。
3. 把解压后的目录复制到：

```text
<workspace>/skills/shared-memory-manager/
```

### 方式 C：只 vendoring 技能文件

如果你不想把 `.git` 元数据带进工作区，也可以只复制这些内容：

- `SKILL.md`
- `agents/`
- `references/`
- `examples/`

最后确保 dispatcher agent 能发现并触发这个 skill。

## 与已有 memory 的关系

这个 skill 不要求你删除或覆盖现在已经在用的记忆系统。

更合理的关系应该是：

- 现有 specialist 私有 memory 继续保留
- 这个 skill 作为共享记忆治理层叠加上去
- dispatcher 只维护 `memory/groups/`、`memory/projects/`、`memory/system/` 里的 canonical shared notes

也就是说：

- 旧的私有记忆可以不动
- 这个 skill 主要新增的是“共享桥治理”
- 你的 embedding 和 memory search 体系可以继续沿用

## 如何在不影响旧记忆的情况下试用

如果别人想先试这个 skill，又不想动坏已有记忆，建议按这个顺序：

1. 先备份当前 `memory/` 目录。
2. 先安装 skill，但不要一上来就启用自动清理。
3. 第一次测试时，只在下面这些目录新建 canonical files：
   `memory/groups/`、`memory/projects/`、`memory/system/`
4. 第一轮不要主动改写旧的 `MEMORY.md` 文件。
5. 手工审核新生成的共享笔记。
6. 审核通过后，再把旧共享笔记逐步摘要迁移进 canonical files。

最低风险做法：

- 先在独立 OpenClaw 工作区试
- 或者对当前 `memory/` 做一份快照副本再试

这个 skill 最安全的上线方式，是先“增量治理”，再“逐步清理”。

## 推荐使用方式

1. 把 skill 安装到根 OpenClaw 工作区。
2. 每个 specialist 的私有记忆继续放在各自工作区。
3. 由 dispatcher 统一维护 `memory/groups/`、`memory/projects/` 和 `memory/system/`。
4. 使用 `Ollama + mxbai-embed-large` 这类本地 embedding 方案做检索。
5. 永远优先更新 canonical note，而不是到处复制镜像文件。

## 迁移建议

如果你现在已经有一堆长期记忆文件：

- 第一天不要批量删
- 先区分哪些是 specialist 私有记忆，继续留在私有侧
- 再区分哪些是真正应该共享的内容，把它们压缩进 canonical group note 或 canonical project note
- 对已经没有持续价值的历史杂乱文件，不要继续让它们作为共享桥被检索

推荐迁移方式：

- 旧文件先保留备份
- 新建 canonical notes
- 把后续有效信息持续摘要写进 canonical notes
- 停止把新的 durable 状态继续写进旧的分散文件

## 仓库内容

- `SKILL.md`：可复用的技能指令
- `agents/openai.yaml`：供技能发现和 UI 展示使用的元数据
- `references/group-note-template.md`：共享群 note 模板
- `references/project-note-template.md`：共享项目 note 模板
- `references/system-files-template.md`：共享治理系统文件模板
- `examples/root-memory/`：最小化的根工作区共享记忆桥示例
- `SECURITY.md`：面向公开复用的隐私和安全规则

## 建议的 GitHub 仓库元信息

建议仓库描述：

```text
Privacy-first shared-memory governance skill for OpenClaw teams, with safe canonical notes for groups, projects, and dispatcher-led delegation.
```

建议 topics：

- `openclaw`
- `ai-agents`
- `multi-agent`
- `memory`
- `long-term-memory`
- `agent-memory`
- `ollama`
- `embeddings`
- `knowledge-management`
- `workflow`
- `feishu`
- `open-source`

建议主页展示语 / social preview 文案：

```text
Shared-memory governance for OpenClaw: keep private memory private, keep team memory canonical, and keep long-term memory safe.
```

## 建议的 GitHub Release Notes for v1.1.0

```md
## v1.1.0

This release upgrades the repository from an initial extracted skill to a more reusable public package.

### Added
- bilingual documentation in English and Simplified Chinese
- security and privacy guidance for public reuse
- UI-facing skill metadata in `agents/openai.yaml`
- clearer compatibility notes for local Ollama embeddings such as `mxbai-embed-large`

### Improved
- installation guidance for Git, ZIP download, and vendored skill usage
- end-to-end shared-memory workflow for dispatcher-led OpenClaw teams
- migration guidance for users who already have existing memory files
- safer explanation of how shared memory should coexist with specialist-private memory

### Safety
- clarified what must never enter long-term shared memory
- clarified how to trial the skill without damaging existing memory

### Notes
- verified in a Windows-based local environment
- macOS and Linux are not yet tested in this repository
```

## 面向公开仓库的隐私要求

这个仓库刻意保持通用化，不应该包含：

- 用户自己的工作区路径
- 群 ID
- 飞书元数据
- 应用凭证
- 私有记忆内容

如果你把它放在公开 GitHub 仓库里，真实运行数据应始终放在仓库外，仓库里只保留模板和规则。
