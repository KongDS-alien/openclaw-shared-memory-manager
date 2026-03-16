# openclaw-shared-memory-manager

[English](./README.md) | [简体中文](./README.zh-CN.md)

Privacy-first shared-memory governance for OpenClaw teams. This skill helps one dispatcher agent manage durable shared memory across direct chats, coordination groups, project groups, and multiple specialist agents without turning memory into a raw transcript dump.

## Release

- Current version: `v1.1.0`
- License: `MIT`

## Why this skill exists

In a real multi-agent setup, memory usually splits in two directions:

- each specialist agent needs private durable memory for its own work
- the team still needs one shared bridge for project facts, cross-chat context, and delegated tasks

This skill defines that bridge and keeps it safe.

## What v1.1.0 adds

- clearer end-to-end workflow for dispatcher-driven memory updates
- explicit dependency guidance, including local embeddings
- output contract for what a successful memory update should return
- stronger privacy and cleanup rules
- bilingual repository docs for public reuse

## Architecture

Recommended operating model:

- `main` or another dispatcher agent owns shared-memory governance
- each specialist keeps private durable memory in its own workspace
- the root workspace stores only canonical shared notes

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

## Dependency model

Required:

- OpenClaw with skill loading enabled
- a writable root workspace
- shared memory directories under `memory/`
- a dispatcher agent that can discover and trigger this skill

Recommended:

- OpenClaw native `memorySearch`
- a local embedding provider such as `Ollama + mxbai-embed-large`
- specialist agents with their own private `MEMORY.md` and local `memory/`

Not required:

- cloud memory sync
- full transcript indexing
- external vector databases

## Ollama compatibility

`mxbai-embed-large` is an embedding model and fits this architecture well. The skill itself does not call Ollama directly; instead, it assumes your OpenClaw memory layer can index and retrieve the canonical shared notes. In that setup:

- Ollama provides embeddings
- `memorySearch` or your memory retrieval layer finds relevant notes
- this skill governs what should be written into durable shared memory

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

For cross-agent work, project notes should prefer these fields:

- owner
- scope
- expected output
- status
- blocker
- next step

This lets specialists recover task state through memory retrieval later.

### 7. Return a minimal durable update

After the memory update, the dispatcher should report:

- what was created or updated
- which canonical files now hold the durable state
- what was intentionally excluded for safety

## Safety model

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

If a file already looks like a transcript mirror, archive it if necessary and replace the indexed copy with a compact safe summary.

## Installation

Copy this repository into your OpenClaw skills directory:

```text
<workspace>/skills/shared-memory-manager/
```

Then make sure the dispatcher agent can discover and trigger it.

## Suggested usage pattern

1. Install the skill into the root OpenClaw workspace.
2. Keep specialist-private memory inside each specialist workspace.
3. Let the dispatcher own `memory/groups/`, `memory/projects/`, and `memory/system/`.
4. Use local embeddings such as `Ollama + mxbai-embed-large` for retrieval.
5. Update only canonical notes, not duplicate mirrors.

## Repository contents

- `SKILL.md`: the reusable skill instructions
- `agents/openai.yaml`: UI-facing metadata for skill discovery
- `references/group-note-template.md`: template for shared group notes
- `references/project-note-template.md`: template for shared project notes
- `references/system-files-template.md`: template for shared system governance files
- `examples/root-memory/`: minimal example of a root shared-memory bridge
- `SECURITY.md`: privacy and safety rules for public reuse

## Privacy and public-repo safety

This repository is intentionally generic. It should not contain:

- user-specific workspace paths
- group IDs
- Feishu metadata
- app credentials
- private memory contents

If you reuse it in a public repository, keep your real deployment data outside the repo and commit templates only.

