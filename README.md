# openclaw-shared-memory-manager

A privacy-first OpenClaw skill for managing shared long-term memory across direct chats, coordination groups, project groups, and multiple specialist agents.

## What it does

- Keeps private-chat and group context connected without mirroring raw chat logs
- Creates and maintains canonical shared notes for groups and projects
- Helps a dispatcher agent assign work to specialists and keep task state durable
- Enforces memory hygiene: summaries in, secrets out

## Intended use

This skill is designed for multi-agent OpenClaw setups where:
- one agent acts as dispatcher / housekeeper
- specialist agents keep private durable memory in their own workspaces
- shared facts live in a canonical bridge under `memory/groups/`, `memory/projects/`, and `memory/system/`

## Repository layout

- `SKILL.md`: the skill itself
- `references/group-note-template.md`: template for durable shared group notes
- `references/project-note-template.md`: template for durable shared project notes
- `references/system-files-template.md`: suggested shared system files
- `examples/root-memory/`: example shared-memory bridge files for a root OpenClaw workspace
- `LICENSE`: repository license

## Privacy and safety

This skill explicitly avoids storing:
- secrets
- API keys
- app credentials
- raw metadata dumps
- long verbatim chat transcripts

It is meant to support long-term memory with curated summaries, decisions, ownership, blockers, and next steps.

## Suggested companion architecture

- Private memory per specialist agent
- Shared bridge at the root workspace
- One dispatcher agent responsible for routing and shared-memory governance

## Installation

Copy this skill into your OpenClaw workspace skills directory, for example:

```text
<workspace>/skills/shared-memory-manager/
```

Then make sure the dispatcher agent can discover and trigger it when:
- a new long-lived group appears
- a project spans multiple chats or agents
- shared memory files need to be updated or cleaned

## Suggested companion files

This skill works best when the root workspace also maintains:

- `memory/groups/GROUP_INDEX.md`
- `memory/projects/PROJECT_INDEX.md`
- `memory/system/cross-chat-memory-policy.md`
- `memory/system/dispatch-and-delegation-protocol.md`
- `memory/system/memory-safety-rules.md`

See `examples/root-memory/` for a minimal starting point.

## Privacy model

Recommended pattern:

- each specialist agent keeps its own private durable memory in its own workspace
- the root workspace keeps the canonical shared bridge
- the dispatcher agent syncs only durable summaries into the shared bridge

This avoids turning long-term memory into a raw transcript dump.

## Status

First public extraction from a real-world multi-agent OpenClaw deployment, sanitized for privacy and portability.
