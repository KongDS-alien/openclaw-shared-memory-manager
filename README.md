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

## Status

First public extraction from a real-world multi-agent OpenClaw deployment, sanitized for privacy and portability.
