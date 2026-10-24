# 37 Bot Asset Handover

Source: docs/design/37-bot-asset-handover.md

## Status: designed, not implemented (D88)

User says “hand X to Y”. Flow: `inspect_bot_assets` → `propose_handover` card (can “create Bot and take over”) → one confirm → host runs deterministic adapters (`bot_handovers` / items). Unattended does not auto-approve.

## Semantics

| Asset | Action |
|---|---|
| Mail / schedules / watches | Transfer (grant B then revoke A) |
| Connected apps / MCP | Share by default |
| Memory / wiki / skills / widgets | Copy |
| Auth grants, login state, network policy, chat history | **Not** transferred |

Responsibilities text rewritten; both sides leave traces. Distinct from delegation ([[27-Butler-and-Delegation]]).
