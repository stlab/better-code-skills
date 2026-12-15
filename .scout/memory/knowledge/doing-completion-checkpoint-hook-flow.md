---
title: "Doing completion checkpoint hook flow"
entity_type: observation
confidence: 0.99
created: 2026-11-18T17:14:17Z
last_accessed: 2026-12-15T01:03:59Z
last_reinforced: 2026-12-15T01:03:59Z
access_count: 6
sources:
  - "hooks/hooks.json:14"
  - "hooks/doing-stop.cjs:9"
  - "hooks/doing-stop.cjs:13"
  - "hooks/doing-stop.cjs:33"
  - "skills/doing/scripts/doing.py:344"
  - "hooks/doing.cjs:15"
  - "skills/doing/scripts/doing.py:373"
  - "https://github.com/stlab/better-code-skills/blob/42bc776ae301ee11768f2be3102f7a854072995a/hooks/hooks.json#L14-L33"
  - "https://github.com/stlab/better-code-skills/blob/42bc776ae301ee11768f2be3102f7a854072995a/hooks/doing-stop.cjs#L13-L61"
  - "https://github.com/stlab/better-code-skills/blob/42bc776ae301ee11768f2be3102f7a854072995a/skills/doing/scripts/doing.py#L373"
  - "https://github.com/stlab/better-code-skills/blob/42bc776ae301ee11768f2be3102f7a854072995a/skills/doing/SKILL.md#L67-L83"
relationships:
  - type: extends
    target: "Architecture Overview"
  - type: relates_to
    target: "Doing ledger delegated ownership lives inside the opaque session field"
tags: ["doing", "hooks", "stop", "subagentstop", "checkpoint"]
tier: knowledge
source: verified-source
---

# Doing completion checkpoint hook flow

`Stop` and `SubagentStop` run `hooks/doing-stop.cjs` (`hooks/hooks.json:14-33`). The hook is read-only: it never marks tasks done, writes the ledger, or reads prompts/transcripts.

`checkpoint()` returns `{}` immediately when `stop_hook_active` is true. It selects `agent_id` for `SubagentStop` and `session_id` otherwise, rejects a missing/blank identity, and queries `doing.py show --json --session-id ID` (`hooks/doing-stop.cjs:13-32`). That helper scope includes both directly owned tasks and linked delegates (`skills/doing/scripts/doing.py:373`).

No open entries returns `{}`. Open entries return `decision: "block"` with one reminder naming the JSON-escaped identity and directing the agent to the Doing skill (`hooks/doing-stop.cjs:41-46`). Task IDs, descriptions, and other ledger metadata are not embedded in the reminder. The skill's completion checkpoint retrieves details through the helper as needed and keeps incomplete work open (`skills/doing/SKILL.md:67-83`). Reminder size depends on identity length, not task count or description length; this does not hide the host's displayed hook message.

Helper failure or nonzero exit still blocks with the explicit error (`hooks/doing-stop.cjs:33-40`). Invalid hook input exits nonzero with `doing:` on stderr (`hooks/doing-stop.cjs:50-61`). Only agent-invoked `doing.py task`/`done` changes the ledger. The separate `SessionStart`/`UserPromptSubmit` hook emits tracking context.

Verified against commit 42bc776ae301ee11768f2be3102f7a854072995a. This supersedes the older description that said open task records were included as JSON.
