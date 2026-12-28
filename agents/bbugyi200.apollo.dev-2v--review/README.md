# Agent: dev-2v--review

[Agent Hoods](../../README.md) / [bbugyi200](../../users/bbugyi200/README.md) / [apollo](../../users/bbugyi200/machines/apollo/README.md) / [dev-2v](../../users/bbugyi200/machines/apollo/hoods/dev-2v/README.md) / [dev-2v](../../sessions/bbugyi200.apollo.dev-2v.md) / dev-2v--review

**Global name:** `bbugyi200.apollo.dev-2v--review` · **State:** completed · **Source run:** `run-7b7ff75122e573e06722e77eb18bea36`

**Owner:** `bbugyi200.apollo` · **Project:** dev · **Hood:** dev-2v

## Summary

- Bead: [dev-2v](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2v/README.md)
- Model: gpt-6.3-astra
- Provider: codex
- Timing: 2026-12-28T00:36:13.737600+00:00 → 2026-12-28T00:48:17.258429+00:00
- Commits: 0
- Variables: [1](#variables)

## Files

[Chat](chat.md)

## Variables

| Variable | Value |
|---|---|
| `grill_notes` | \[Restricted withdrawal to proven unused intake requests because note\_state can be cleared and triage can launch without a note., Added Bob note and bead checks on every withdrawal path because a cras… |

#### grill_notes

```yaml
- Restricted withdrawal to proven unused intake requests because note_state can be cleared and triage can launch without a note.
- Added Bob note and bead checks on every withdrawal path because a crash can leave a claim without a link and a draft ID can be reassigned.
- Required guarded, retryable closure before replacement so a failed close cannot leave two runnable beads.
- Rechecked old task-changed holds and conflicting reads so unchanged lines cannot keep starting generations or silently change audiences.
- Added direct checks for missing tags on held requests because forgetting the observation alone leaves stale work headed to triage.
- Separated the ledger predecessor from the prior claimed link so re-tags and hand claims work after withdrawals without bypassing a lost link.
- Corrected warnings and preview coverage because a revoked request without a bead never reaches triage.
- Extended crash and retry tests, kept unrelated redo failures out of scope, and qualified recovery advice to avoid a duplicate launch.
```

Values are truncated for display; see [meta.json](meta.json) for the full values.
