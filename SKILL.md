---
name: shared-memory-manager
description: Manage shared long-term memory across direct chats, coordination groups, and project groups in OpenClaw. Use when a new long-lived group is created, when private-chat and group context must stay connected, when a dispatcher agent assigns work to specialists, or when shared group/project memory files need to be created, updated, cleaned, or made safe.
---

# Shared Memory Manager

Use this skill mainly for the dispatcher or housekeeper agent in a multi-agent OpenClaw setup.

## Dependency assumptions

Required:

- OpenClaw with skill loading enabled
- a writable root workspace
- shared memory directories under `memory/`
- a dispatcher agent that can maintain canonical shared notes

Recommended:

- OpenClaw native `memorySearch`
- local embeddings such as `Ollama + mxbai-embed-large`
- specialist agents with private durable memory in their own workspaces

Avoid assuming:

- full transcript indexing
- cloud sync
- external vector databases
- one global memory file for every agent

## Goal

Keep cross-chat memory usable when work moves between:

- direct chats
- a coordination group
- project groups
- multiple specialist agents

This skill governs the canonical shared bridge under:

- `memory/groups/`
- `memory/projects/`
- `memory/system/`

Treat this as a governance skill, not a transcript capture skill.

## Core rules

- store durable summaries, not raw chat mirrors
- keep one canonical note per long-lived group
- keep one canonical note per shared project
- keep private specialist details inside the specialist workspace unless they matter cross-agent
- record owner, status, blocker, and next step for delegated work
- never store secrets, API keys, app credentials, or raw metadata dumps in long-term memory

## Workflow

### 1. Read the shared bridge first

Inspect the relevant shared files before changing anything:

- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- `memory/system/memory-safety-rules.md`
- the relevant canonical group or project note, if it already exists

### 2. Classify the active surface

Classify the conversation as one of:

- coordination group
- project group
- direct chat only

If the group is short-lived or operationally trivial, do not create durable shared memory unless the user clearly intends ongoing reuse.

### 3. Decide whether the fact belongs in shared memory

Write to shared memory only if the information may matter:

- across agents
- across chats
- across future sessions

Typical shared facts:

- group purpose
- project scope
- assignments
- decisions
- blockers
- next steps
- user rules affecting multiple agents

Do not include:

- one-off chatter
- noisy debug output
- long verbatim chat logs
- secrets

### 4. Maintain canonical files

For a new long-lived group:

- add or update an entry in `memory/groups/GROUP_INDEX.md`
- create or update `memory/groups/<group-slug>.md`

For a new shared project:

- add or update an entry in `memory/projects/PROJECT_INDEX.md`
- create or update `memory/projects/<project-slug>.md`

If a project group and a project are the same durable surface, keep both files aligned without duplicating raw history.

### 5. Sync between private and group contexts

If a private chat produces durable facts needed elsewhere:

- summarize them into the relevant shared group or project note

If a group produces durable facts needed later in private chats:

- summarize them into the relevant shared group or project note

If a specialist reports progress:

- fold the durable summary into the shared project note

### 6. Keep delegation explicit

When the dispatcher assigns work, project notes should prefer this structure:

- owner
- scope
- expected output
- status
- blocker
- next step

This allows specialists to recover task state later through memory retrieval.

### 7. Return the minimal durable update

After updating shared memory, return a concise summary that states:

- what was created or updated
- which canonical files now hold the durable state
- whether anything was intentionally excluded for safety

## Recommended note shapes

Read these references when creating or standardizing notes:

- `references/group-note-template.md`
- `references/project-note-template.md`
- `references/system-files-template.md`

## Output contract

When this skill is used successfully, the result should usually include:

- the canonical group note path, if a group was registered
- the canonical project note path, if a project was registered
- a concise summary of the durable facts recorded
- any safety exclusions, if unsafe content was intentionally not stored

## Safety and cleanup

When reviewing shared memory:

- compress overlapping notes
- archive or delete noisy files that do not deserve retrieval
- replace transcript-like files with curated summaries
- prefer updating canonical notes over creating duplicates

If a file contains secrets or raw transcript dumps:

- archive the original only if retention is operationally required
- remove the indexed unsafe copy
- replace it with a short safe summary if future retrieval is still needed

## Dynamic groups

Because future groups are created dynamically:

- do not hardcode an exhaustive group list
- create durable notes only when a group becomes ongoing or project-relevant
- if the user has not provided a stable name yet, use a temporary slug and refine it later
- if the group purpose is unclear, ask only for the minimum missing detail needed to name and classify it safely

## Dispatcher ownership model

Prefer this separation of responsibility:

- dispatcher owns shared-memory governance
- specialists own private working memory
- shared notes store durable coordination state only

Do not introduce a separate memory-manager agent unless the dispatcher is overloaded enough that memory governance must become an independent operational role.

## Version

- `v1.1.0`: adds clearer dependency assumptions, stronger safety rules, explicit dispatcher ownership, and a public-reuse workflow

