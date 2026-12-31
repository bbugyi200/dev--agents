# Session: dev-4z

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [dev-4z](../users/bbugyi200/machines/apollo/hoods/dev-4z/README.md) / dev-4z

Owner: `bbugyi200.apollo` · Hood: `dev-4z` · Members: 5 · Bead: [dev-4z](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4z/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-4z--gate [completed]"]
  n1["dev-4z--code [completed]"]
  n0 --> n1
  n2["dev-4z--plan [completed]"]
  n0 --> n2
  n3["dev-4z--review [completed]"]
  n0 --> n3
  n4["dev-4z--mon [failed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-gate"></a>gate | dev-4z--gate | completed | gpt-6.3-astra / codex | 2026-12-31T19:10:11.024348+00:00 → 2026-12-31T19:10:43.728059+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-4z--gate/chat.md) |
| <a id="member-code"></a>code | dev-4z--code | completed | opus / claude | 2026-12-31T19:18:18.995848+00:00 → 2026-12-31T20:16:17.272125+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-4z--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-4z--code/chat.md) |
| <a id="member-plan"></a>plan | dev-4z--plan | completed | opus / claude | 2026-12-31T18:47:05.573264+00:00 → 2026-12-31T19:09:18.535021+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-4z--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-4z--plan/chat.md) |
| <a id="member-review"></a>review | dev-4z--review | completed | gpt-6.3-astra / codex | 2026-12-31T19:00:18.148384+00:00 → 2026-12-31T19:09:18.535021+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-4z--review/chat.md) |
| <a id="member-mon"></a>mon | dev-4z--mon | failed | opus / claude | 2026-12-31T20:15:11.009790+00:00 → 2026-12-31T21:17:04.519679+00:00 | 0 | — | — |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Kept Ctrl+Shift+A and specified real keypress tests in both Vim modes because command invocation alone cannot catch a binding conflict., Made the walk hint respect an explicitly removed shortcut bec… |

#### grill_notes

**Role:** `review`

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

Values are truncated for display; see each member's agent meta.json for the full values.
