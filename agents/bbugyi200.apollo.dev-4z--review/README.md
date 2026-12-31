# Agent: dev-4z--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [dev-4z](../../users/bbugyi200/machines/apollo/hoods/dev-4z/README.md) / [dev-4z](../../sessions/bbugyi200.apollo.dev-4z.md) / dev-4z--review

**Global name:** `bbugyi200.apollo.dev-4z--review` · **State:** completed · **Source run:** `run-ccb15c612978bcf6fdf5150e783e7d0e`

**Owner:** `bbugyi200.apollo` · **Project:** dev · **Hood:** dev-4z

## Summary

- Bead: [dev-4z](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4z/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-31T19:00:18.148384+00:00 → 2026-12-31T19:09:18.535021+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Kept Ctrl+Shift+A and specified real keypress tests in both Vim modes because command invocation alone cannot catch a binding conflict., Made the walk hint respect an explicitly removed shortcut bec… |

#### grill_notes

```yaml
- Kept Ctrl+Shift+A and specified real keypress tests in both Vim modes because command invocation alone cannot catch a binding conflict.
- Made the walk hint respect an explicitly removed shortcut because the existing lookup otherwise shows the default.
- Used Markdown parents, fence ranges and stamped log entries so examples, old runs and text beyond a heading cannot redirect the shortcut to the wrong agent.
- Checked requirements before Task Links because a link-only checkbox matches both and Space already picks the requirement owner.
- Separated closed headlines from closed link targets because the former retain a read-only stage and the regular link picker rejects the latter.
- Clarified the taskAgents API, tie and stopping rules, and stale lookup guards so a delayed result cannot override a later selection.
- Kept gateway eligibility intact and placed the gate ahead of evidence even when the run has no summary.
- Scoped parsing to managed Evidence rows and bounded placeholders because saved recipes can mimic rows and the count can disagree with the note.
- Applied bob-cli URL checks to both suffixes and plain URLs because a suffix in a note does not authenticate its destination.
- Limited copied commands to canonical indexed file IDs and made the host a hint because local_only provides no hosted URL or proof of availability.
- Guarded focused evidence controls from Accept and Stop and log because both handlers can capture Enter before native activation.
- Added the governing bob-cli decision IDs so the worker can find the ownership and keyboard rules.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
