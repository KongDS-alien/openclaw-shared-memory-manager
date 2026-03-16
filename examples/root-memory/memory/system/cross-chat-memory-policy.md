# Cross-Chat Memory Policy

## Goal
- Preserve useful context when the same topic moves across direct chats, the coordination group, and project groups.

## Memory layers
1. Session context: short-term only
2. Private agent memory: role-specific durable memory inside each agent workspace
3. Shared memory bridge: canonical cross-agent memory under the root workspace `memory/`

## Rule
- Sync only durable summaries into shared memory.
- Keep secrets and raw transcript dumps out of long-term memory.
