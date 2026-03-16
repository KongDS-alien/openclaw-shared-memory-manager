# openclaw-shared-memory-manager

[English](./README.md) | [简体中文](./README.zh-CN.md)

![Release](https://img.shields.io/github/v/release/KongDS-alien/openclaw-shared-memory-manager?label=release)
![License](https://img.shields.io/github/license/KongDS-alien/openclaw-shared-memory-manager)
![Tested](https://img.shields.io/badge/tested-Windows-blue)
![Embedding](https://img.shields.io/badge/embedding-Ollama%20%2B%20mxbai--embed--large-0ea5e9)
![定位](https://img.shields.io/badge/focus-共享记忆治理-111827)

> 一个偏隐私优先的 OpenClaw 共享记忆治理 skill。  
> 目标不是“把所有聊天永久存档”，而是“让团队记忆可检索、可协同、可长期维护”。

这个仓库不是通用型“无限长期记忆插件”，而是一个给 dispatcher agent 使用的治理层。通常由 `main` 负责，把跨下面这些场景的共享长期记忆管起来：

- 私聊
- 协同群
- 项目群
- 多个 specialist agent

## 一眼看懂

| 它是什么 | 它不是什么 |
| --- | --- |
| OpenClaw 的共享记忆治理层 | 原始聊天转录镜像 |
| dispatcher 主导的 canonical memory bridge | 每个 agent 私有记忆的替代品 |
| 建在现有 memory 之上的安全共享层 | 独立的 embedding 服务 |
| 很适合配合 `Ollama + mxbai-embed-large` | 强依赖云端向量数据库 |

## 快速导航

- [为什么需要它](#为什么需要它)
- [架构设计](#架构设计)
- [1 分钟安装](#1-分钟安装)
- [和 Ollama 的关系](#和-ollama-的关系)
- [和已有 memory 的关系](#和已有-memory-的关系)
- [如何安全试用和迁移](#如何安全试用和迁移)
- [完整工作流程](#完整工作流程)
- [仓库地图](#仓库地图)
- [兼容性](#兼容性)
- [安全模型](#安全模型)

## 为什么需要它

真实的多 agent 架构里，记忆天然会分成两层：

1. 每个 specialist agent 都需要自己的私有长期记忆。
2. 整个团队还需要一座统一的共享桥，用来沉淀项目事实、决策、派活状态和跨聊天上下文。

很多 memory 方案只解决了一半：

- 要么全都散落在各 agent 私有记忆里
- 要么全都堆进共享 transcript，最后变成“能搜，但很脏”

这个 skill 的作用，就是避免这两种失败方式。

## 架构设计

推荐运行方式：

- `main` 或其他 dispatcher agent 负责共享记忆治理
- 每个 specialist 继续维护自己工作区里的私有长期记忆
- 根工作区只保存 canonical shared notes

```mermaid
flowchart LR
    U[用户] --> M[main / dispatcher]
    M --> G[memory/groups]
    M --> P[memory/projects]
    M --> S[memory/system]
    M --> A1[Specialist A]
    M --> A2[Specialist B]
    M --> A3[Specialist C]
    A1 --> A1M[私有 memory]
    A2 --> A2M[私有 memory]
    A3 --> A3M[私有 memory]
    G --> R[memorySearch / retrieval]
    P --> R
    S --> R
```

典型根目录结构：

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

## 1 分钟安装

### 方式 A：Git clone

```bash
git clone https://github.com/KongDS-alien/openclaw-shared-memory-manager.git
```

然后把仓库复制或链接到：

```text
<workspace>/skills/shared-memory-manager/
```

### 方式 B：下载 ZIP

1. 从 GitHub 下载 ZIP。
2. 本地解压。
3. 把目录放到：

```text
<workspace>/skills/shared-memory-manager/
```

### 方式 C：只复制技能文件

如果你不想把 Git 元数据带进 OpenClaw 工作区，只复制：

- `SKILL.md`
- `agents/`
- `references/`
- `examples/`

## 它能给你什么

### 核心结果

- 每个长期群一份 canonical note
- 每个共享项目一份 canonical note
- dispatcher 到 specialist 的派活状态长期可追踪
- 私聊和群聊之间可以共享 durable facts
- 后续检索时不再被 transcript 噪音淹没

### 依赖关系

| 类型 | 状态 | 说明 |
| --- | --- | --- |
| OpenClaw skill loading | 必需 | 基础运行环境 |
| 可写根工作区 | 必需 | 用于放共享桥 |
| dispatcher agent | 必需 | 一般就是 `main` |
| `memorySearch` | 推荐 | 检索层 |
| `Ollama + mxbai-embed-large` | 推荐 | 本地 embedding |
| specialist 私有 memory | 推荐 | 保持私有上下文独立 |
| 云端向量数据库 | 非必需 | 可选而非必须 |

## 和 Ollama 的关系

`mxbai-embed-large` 本身就是 embedding 模型，而且很适合这套结构。

这个 skill 不直接调用 Ollama。正确分工应该是：

- Ollama 负责生成 embeddings
- `memorySearch` 或你自己的检索层负责索引和召回
- 这个 skill 负责治理“什么内容值得进入长期共享记忆”

embedding 基础设施和 memory governance 不是同一层，这一点非常关键。

## 和已有 memory 的关系

这个 skill 不要求你删掉现在的 memory 体系。

更合理的关系是：

- specialist 的现有私有 memory 不动
- 这个 skill 作为共享记忆治理层叠加上去
- dispatcher 只维护 `memory/groups/`、`memory/projects/`、`memory/system/` 里的 canonical notes

也就是说：

- 旧的私有记忆可以保留
- 原来的 embedding / 检索链路可以继续用
- 这个 skill 主要新增的是共享桥治理

## 如何安全试用和迁移

如果你想先试这个 skill，又不想把原来的记忆搞坏，建议按这个顺序：

1. 先备份当前 `memory/`。
2. 先装 skill，不要一上来就激进清理。
3. 第一轮只在 `memory/groups/`、`memory/projects/`、`memory/system/` 下新建 canonical files。
4. 不要第一轮就重写旧的 `MEMORY.md`。
5. 手工审核新生成的共享笔记。
6. 审核通过后，再逐步把旧共享内容摘要迁移到 canonical bridge。

最低风险方式：

- 先在独立 OpenClaw 工作区试
- 或者先对现有 `memory/` 做快照副本

迁移原则：

- 第一天不要批量删旧文件
- specialist 私有记忆继续留在私有侧
- 真正共享的内容再压缩进 canonical group/project note
- 一旦 canonical note 稳定，就停止把新 durable 状态写进旧的分散文件

## 完整工作流程

### 1. 识别共享范围事件

这些情况适合触发本 skill：

- 新出现一个长期群
- 某个项目开始跨私聊、跨群、跨多个 agent
- dispatcher 开始给 specialists 派活
- 某个 surface 的 durable 信息需要同步到另一个 surface
- 共享记忆文件需要清理或安全审查

### 2. 判断当前 surface 类型

把当前对话归类为：

- 协同群
- 项目群
- 仅私聊

只有当这个 surface 后面还会持续使用时，才创建 durable shared memory。

### 3. 写入前先读共享桥

优先检查：

- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- 已存在的 canonical group note 或 project note

### 4. 维护 canonical notes

需要维护：

- 每个长期群一份 canonical note
- 每个共享项目一份 canonical note

典型目标：

- `memory/groups/<group-slug>.md`
- `memory/projects/<project-slug>.md`

### 5. 只同步 durable facts

只有以下内容值得进入共享长期记忆：

- purpose
- scope
- decisions
- owners
- blockers
- next steps
- 影响多个 agent 的用户规则

### 6. 派活必须结构化

跨 agent 协作时，项目 note 应尽量固定写成：

- owner
- scope
- expected output
- status
- blocker
- next step

### 7. 返回最小可持续更新结果

一次更新完成后，dispatcher 应该明确返回：

- 新建了什么或更新了什么
- 哪些 canonical 文件承接了这次 durable state
- 哪些内容因为安全原因被刻意排除

## 仓库地图

| 路径 | 作用 |
| --- | --- |
| `SKILL.md` | 核心技能指令 |
| `agents/openai.yaml` | 技能发现 / UI 元数据 |
| `references/group-note-template.md` | 群 note 模板 |
| `references/project-note-template.md` | 项目 note 模板 |
| `references/system-files-template.md` | 系统治理文件模板 |
| `examples/root-memory/` | 根工作区共享桥示例 |
| `SECURITY.md` | 安全与隐私边界 |
| `README.md` | 英文版 README |

## 兼容性

| 项目 | 状态 |
| --- | --- |
| Windows | 已验证 |
| PowerShell 本地工作流 | 已验证 |
| OpenClaw 多 agent 工作区 | 已验证 |
| `Ollama + mxbai-embed-large` | 已验证 |
| macOS | 尚未验证 |
| Linux | 尚未验证 |

所以目前这份仓库只能明确说：在 Windows 环境下做过实际整理和验证。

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

如果某个文件已经很像 transcript mirror，应该把可索引副本替换成更紧凑的安全摘要。

更详细的边界请看 [SECURITY.md](./SECURITY.md)。

## 公开仓库边界

这个仓库刻意保持通用化，不应该包含：

- 用户自己的工作区路径
- 群 ID
- Feishu 运行态元数据
- app 凭据
- 私有记忆内容

如果你要二次开源，真实运行数据必须始终留在仓库外。

## 版本

- 当前版本：`v1.1.0`
- 许可证：`MIT`
- Release 页面：[v1.1.0](https://github.com/KongDS-alien/openclaw-shared-memory-manager/releases/tag/v1.1.0)
