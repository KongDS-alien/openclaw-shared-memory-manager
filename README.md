# openclaw-shared-memory-manager

[English](./README.md) | [简体中文](./README.zh-CN.md)

![Release](https://img.shields.io/github/v/release/KongDS-alien/openclaw-shared-memory-manager?label=release)
![License](https://img.shields.io/github/license/KongDS-alien/openclaw-shared-memory-manager)
![Tested](https://img.shields.io/badge/tested-Windows-blue)
![Embedding](https://img.shields.io/badge/embedding-Ollama%20%2B%20mxbai--embed--large-0ea5e9)
![Model](https://img.shields.io/badge/focus-shared%20memory%20governance-111827)

> Privacy-first shared-memory governance for OpenClaw teams.
> Keep private memory private, keep team memory canonical, and keep long-term memory safe.

This repository is not a generic "store everything forever" memory plugin. It is a governance skill for one dispatcher agent, usually `main`, to keep long-term shared memory usable across:

- direct chats
- coordination groups
- project groups
- specialist agents

## At a glance

| What it is | What it is not |
| --- | --- |
| Canonical shared-memory bridge for OpenClaw | Raw transcript mirroring |
| Dispatcher-oriented memory governance skill | Per-agent memory replacement |
| Safe coordination layer above existing memory | Cloud vector database |
| Works well with `Ollama + mxbai-embed-large` | A standalone embedding service |

## Quick Navigation

- [Why this exists](#why-this-exists)
- [Architecture](#architecture)
- [1-minute quickstart](#1-minute-quickstart)
- [How it works with Ollama](#how-it-works-with-ollama)
- [How it coexists with existing memory](#how-it-coexists-with-existing-memory)
- [Safe trial and migration](#safe-trial-and-migration)
- [Full workflow](#full-workflow)
- [Repository map](#repository-map)
- [Compatibility](#compatibility)
- [Security model](#security-model)

## Why this exists

In a real multi-agent setup, memory naturally splits in two directions:

1. Each specialist agent needs private durable memory for its own work.
2. The team still needs one stable shared bridge for projects, decisions, delegation, and cross-chat continuity.

Most memory setups get one side right and the other side wrong:

- either everything is fragmented into private notes
- or everything gets dumped into a noisy shared transcript archive

This skill exists to avoid both failure modes.

## Architecture

Recommended operating model:

- `main` or another dispatcher agent owns shared-memory governance
- each specialist keeps private durable memory in its own workspace
- the root workspace stores only canonical shared notes

```mermaid
flowchart LR
    U[User] --> M[main / dispatcher]
    M --> G[memory/groups]
    M --> P[memory/projects]
    M --> S[memory/system]
    M --> A1[Specialist A]
    M --> A2[Specialist B]
    M --> A3[Specialist C]
    A1 --> A1M[private memory]
    A2 --> A2M[private memory]
    A3 --> A3M[private memory]
    G --> R[memorySearch / retrieval]
    P --> R
    S --> R
```

Typical root layout:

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

## 1-minute quickstart

### Option A: clone with Git

```bash
git clone https://github.com/KongDS-alien/openclaw-shared-memory-manager.git
```

Copy or link the repository into:

```text
<workspace>/skills/shared-memory-manager/
```

### Option B: download as ZIP

1. Download the ZIP from GitHub.
2. Extract it locally.
3. Place the folder at:

```text
<workspace>/skills/shared-memory-manager/
```

### Option C: vendor only the skill files

If you do not want Git metadata in your OpenClaw workspace, copy only:

- `SKILL.md`
- `agents/`
- `references/`
- `examples/`

## What you get

### Core outcomes

- one canonical note per long-lived group
- one canonical note per shared project
- explicit dispatcher-to-specialist delegation state
- cross-chat continuity without transcript dumping
- cleaner memory retrieval for future sessions

### Recommended dependencies

| Type | Status | Notes |
| --- | --- | --- |
| OpenClaw with skill loading | Required | Base runtime |
| Writable root workspace | Required | Holds canonical bridge |
| Dispatcher agent | Required | Usually `main` |
| `memorySearch` | Recommended | Native retrieval layer |
| `Ollama + mxbai-embed-large` | Recommended | Local embeddings for retrieval |
| Specialist private memory | Recommended | Keeps per-agent context separate |
| Cloud vector DB | Not required | Optional only |

## How it works with Ollama

`mxbai-embed-large` is an embedding model, and it fits this architecture well.

This skill does not call Ollama directly. The intended split is:

- Ollama generates embeddings
- `memorySearch` or your retrieval layer indexes and recalls notes
- this skill decides what deserves to enter durable shared memory

That separation is important. Embedding infrastructure and memory governance are not the same thing.

## How it coexists with existing memory

This skill does not require you to delete or overwrite your current memory setup.

Recommended relationship:

- keep existing specialist-private memory as-is
- add this skill as a shared-memory governance layer on top
- let the dispatcher maintain only canonical shared notes under `memory/groups/`, `memory/projects/`, and `memory/system/`

In practice:

- old private memory can stay where it is
- retrieval can keep using your current embedding stack
- this skill mainly introduces a safer shared bridge

## Safe trial and migration

If you want to try this skill without damaging existing memory, use this rollout order:

1. Back up the current `memory/` directory.
2. Install the skill without turning on aggressive cleanup.
3. Create only new canonical files under `memory/groups/`, `memory/projects/`, and `memory/system/`.
4. Do not rewrite old `MEMORY.md` files on the first pass.
5. Review the generated shared notes manually.
6. Only after review, summarize older shared notes into the canonical bridge.

Lowest-risk approach:

- test in a separate OpenClaw workspace first
- or test against a copied snapshot of your current memory directory

Migration guidance:

- do not bulk-delete long-term memory files on day one
- keep specialist-private notes private
- condense truly shared facts into canonical group/project notes
- stop writing new durable state into scattered legacy files once canonical notes are in place

## Full workflow

### 1. Detect a shared-scope event

Use the skill when any of these happen:

- a new long-lived group appears
- a project starts spanning private chats, groups, or multiple agents
- the dispatcher assigns work to specialists
- durable facts from one surface now matter on another surface
- shared memory files need cleanup or safety review

### 2. Classify the surface

Classify the current conversation as:

- coordination group
- project group
- direct chat only

Only create durable shared memory when the surface is ongoing and likely to matter later.

### 3. Read the bridge before writing

Review the relevant shared files first:

- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- the existing canonical group or project note, if it already exists

### 4. Maintain canonical notes

Create or update:

- one canonical note per long-lived group
- one canonical note per shared project

Typical targets:

- `memory/groups/<group-slug>.md`
- `memory/projects/<project-slug>.md`

### 5. Sync only durable facts

Write only information that may matter:

- across agents
- across chats
- across future sessions

Typical shared facts:

- purpose
- scope
- decisions
- owners
- blockers
- next steps
- user rules affecting multiple agents

### 6. Keep delegation explicit

For cross-agent work, project notes should prefer:

- owner
- scope
- expected output
- status
- blocker
- next step

### 7. Return the smallest useful durable update

After the memory update, the dispatcher should report:

- what was created or updated
- which canonical files now hold the durable state
- what was intentionally excluded for safety

## Repository map

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Core skill instructions |
| `agents/openai.yaml` | UI-facing skill metadata |
| `references/group-note-template.md` | Shared group note template |
| `references/project-note-template.md` | Shared project note template |
| `references/system-files-template.md` | Shared governance file template |
| `examples/root-memory/` | Example root shared-memory bridge |
| `SECURITY.md` | Privacy and safety rules |
| `README.zh-CN.md` | Chinese companion README |

## Compatibility

| Item | Status |
| --- | --- |
| Windows | Verified |
| PowerShell-based local workflow | Verified |
| OpenClaw multi-agent workspace | Verified |
| `Ollama + mxbai-embed-large` | Verified in this repository context |
| macOS | Not verified yet |
| Linux | Not verified yet |

Treat non-Windows environments as unverified until you test path layout, line endings, and local OpenClaw behavior yourself.

## Security model

Store:

- durable summaries
- project scope
- ownership
- blockers
- next steps
- shared user rules

Do not store:

- secrets
- API keys
- app credentials
- raw metadata dumps
- long verbatim chat transcripts
- one-off noisy chatter

If a file already looks like a transcript mirror, archive it if needed and replace the indexed copy with a compact safe summary.

See [SECURITY.md](./SECURITY.md) for the stricter operational guidance.

## Public-repo safety

This repository is intentionally generic. It should not contain:

- user-specific workspace paths
- group IDs
- Feishu runtime metadata
- app credentials
- real private memory contents

If you reuse it in a public repository, keep live deployment data outside the repo and commit templates only.

## Release

- Current version: `v1.1.0`
- License: `MIT`
- Release page: [v1.1.0](https://github.com/KongDS-alien/openclaw-shared-memory-manager/releases/tag/v1.1.0)
