# Session: dev-2v

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [dev-2v](../users/bbugyi200/machines/apollo/hoods/dev-2v/README.md) / dev-2v

Owner: `bbugyi200.apollo` · Hood: `dev-2v` · Members: 4 · Bead: [dev-2v](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2v/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-2v--plan [completed]"]
  n1["dev-2v--review [completed]"]
  n0 --> n1
  n2["dev-2v--code [completed]"]
  n0 --> n2
  n3["dev-2v--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | dev-2v--plan | completed | opus / claude | 2026-12-28T00:15:58.012252+00:00 → 2026-12-28T00:48:17.258429+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-2v--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-2v--plan/chat.md) |
| <a id="member-review"></a>review | dev-2v--review | completed | gpt-6.3-astra / codex | 2026-12-28T00:36:13.737600+00:00 → 2026-12-28T00:48:17.258429+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-2v--review/chat.md) |
| <a id="member-code"></a>code | dev-2v--code | completed | gpt-6.3-astra / codex | 2026-12-28T00:59:10.207037+00:00 → 2026-12-28T02:07:35.364860+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-2v--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-2v--code/chat.md) |
| <a id="member-gate"></a>gate | dev-2v--gate | completed | gpt-6.3-astra / codex | 2026-12-28T00:49:57.045732+00:00 → 2026-12-28T00:51:02.948406+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-2v--gate/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Restricted withdrawal to proven unused intake requests because note\_state can be cleared and triage can launch without a note., Added Bob note and bead checks on every withdrawal path because a cras… |

#### grill_notes

**Role:** `review`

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

Values are truncated for display; see each member's agent meta.json for the full values.
