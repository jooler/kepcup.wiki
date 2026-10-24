# 38 Conversational Settings

Source: docs/design/38-conversational-settings.md

## Status: P0 implemented (2026-10-13); review closure pending (D89)

Single **settings catalog** (`packages/shared` settings-catalog) is the source of truth (~60 items). Tools:

1. `settings_search`  
2. `settings_read`  
3. `settings_change`  

Host computes `effectiveMode` (direct / confirm / form / user-only / link) — **only tightens**, never loosens. Setting cards in the message stream (`setting_card`) with CAS, supersede, per-run caps, rejection backoff, 7-day expiry. Apply/dismiss each wakes the Bot once. Secrets never via model values. ACP pack `settings` (when agents exist) defaults to search/read only.
