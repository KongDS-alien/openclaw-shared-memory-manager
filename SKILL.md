---
name: shared-memory-manager
description: Manage shared long-term memory across direct chats, coordination groups, and project groups in OpenClaw. Use when a new long-lived group is created, when private-chat and group context must stay connected, when a dispatcher agent assigns work to specialists, or when shared group/project memory files need to be created, updated, cleaned, or made safe.
---

# Shared Memory Manager

Use this skill mainly for the dispatcher / housekeeper agent in a multi-agent OpenClaw setup.

## Goal

Keep cross-chat memory usable when work moves between:
- direct chats
- a coordination group
- project groups
- multiple specialist agents

This skill manages the canonical shared bridge under:
- `memory/groups/`
- `memory/projects/`
- `memory/system/`

## When to use

Use this skill when any of these happen:
- The user creates or mentions a new long-lived group
- A project starts spanning multiple chats or agents
- The dispatcher assigns work to one or more specialist agents
- A private-chat update now matters to a group or another agent
- A group decision now matters to later private chats
- Shared memory files need cleanup, consolidation, or safety review

## Core rules

- Shared memory stores durable summaries, not raw chat mirrors
- Keep one canonical note per long-lived group
- Keep one canonical note per shared project
- Record owner, status, blocker, and next step for shared assignments
- Keep specialist-private details in the specialist workspace when they are not useful cross-agent
- Never store secrets, API keys, app credentials, or raw metadata dumps in long-term memory

## Workflow

### 1. Read the shared bridge first

Inspect the relevant shared files before making changes:
- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- the relevant existing group/project note, if any

### 2. Classify the chat surface

Classify the chat as one of:
- Coordination group
- Project group
- Direct chat only

If it is a new long-lived project group, create both:
- `memory/groups/<group-slug>.md`
- `memory/projects/<project-slug>.md`

If it is only a short-lived temporary group, do not create durable memory unless the user clearly intends ongoing use.

### 3. Decide what belongs in shared memory

Write to shared memory only if the fact may matter:
- across agents
- across chats
- across future sessions

Typical shared items:
- Group purpose
- Project scope
- Assignments
- Decisions
- Blockers
- Next steps
- User rules affecting multiple agents

Do not include:
- one-off chatter
- noisy debug output
- long verbatim chat logs
- secrets

### 4. Maintain canonical files

For a new group:
- Add or update an entry in `memory/groups/GROUP_INDEX.md`
- Create `memory/groups/<group-slug>.md`

For a new shared project:
- Add or update an entry in `memory/projects/PROJECT_INDEX.md`
- Create `memory/projects/<project-slug>.md`

For cross-agent work:
- Update the relevant project note with owner, status, blocker, and next step

### 5. Sync across private and group chats

If a private chat creates durable facts needed elsewhere:
- summarize them into the relevant shared group/project note

If a group creates durable facts needed later in private chats:
- summarize them into the relevant shared group/project note

If a specialist reports progress:
- fold the durable summary into the shared project note

### 6. Keep delegation explicit

When the dispatcher assigns work, shared project notes should prefer this structure:
- Owner
- Scope
- Expected output
- Status
- Blocker
- Next step

This lets specialist agents recover task state later from memory search.

## Recommended note shapes

Read the templates in `references/` when creating or standardizing notes:
- `references/group-note-template.md`
- `references/project-note-template.md`
- `references/system-files-template.md`

## Safety and cleanup

When reviewing shared memory:
- compress overlapping notes
- delete or archive noisy or unsafe files
- replace transcript-like files with curated summaries
- prefer updating canonical notes over creating duplicates

If a file contains secrets or raw transcript dumps:
- back it up to an archive path if needed
- replace the indexed copy with a safe summary

## Dynamic groups

Because future groups are created dynamically:
- do not hardcode an exhaustive group list
- create durable notes only when a group becomes ongoing or project-relevant
- if the user has not provided a stable name yet, use a temporary slug and refine later
- if the group purpose is unclear, ask only for the minimum missing detail needed to name and classify it safely
