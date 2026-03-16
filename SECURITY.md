# Security and Privacy

## Design goal

This repository is designed to help OpenClaw agents maintain shared long-term memory without turning that memory into a privacy leak.

## Threat model

The main failure mode is not model quality. It is memory sprawl:

- raw transcripts copied into indexed memory
- secrets accidentally written into durable notes
- duplicate files that drift out of sync
- specialist-private details leaking into team-visible shared memory

## What this skill should store

- durable summaries
- project scope
- ownership
- blockers
- next steps
- shared user rules
- canonical links between groups, projects, and responsible agents

## What this skill should not store

- secrets
- API keys
- app credentials
- raw metadata dumps
- long verbatim chat transcripts
- private operational details that do not matter cross-agent
- temporary noise with no durable value

## Recommended operating model

- specialists keep private durable memory in their own workspaces
- the dispatcher maintains the canonical shared bridge
- only durable summaries are synchronized into shared memory
- public repositories store templates and policy only, never live memory contents

## Safe rollout for existing memory

- back up the current `memory/` directory before rollout
- introduce this skill as an additive shared-memory layer first
- avoid rewriting historical memory files until the new canonical notes have been reviewed
- migrate by summarizing old shared content into canonical notes, not by mass-moving raw files

## If unsafe memory is found

- archive the original file only if retention is genuinely needed
- remove or replace the indexed unsafe copy
- write back a safe summary instead of a transcript mirror
- keep canonical shared notes compact and structured

## Public repository guidance

Before publishing this skill or derivative work, verify that the repository does not contain:

- workspace-specific filesystem paths
- group IDs or chat IDs
- Feishu metadata
- internal app IDs
- internal tokens or secrets
- real user memory data
