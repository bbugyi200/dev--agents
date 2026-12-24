# Session: dev-1u

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [dev-1u](../users/bbugyi200/machines/apollo/hoods/dev-1u/README.md) / dev-1u

Owner: `bbugyi200.apollo` · Hood: `dev-1u` · Members: 8 · Bead: [dev-1u](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1u/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-1u--review [completed]"]
  n1["dev-1u--plan [completed]"]
  n0 --> n1
  n2["dev-1u--1 [completed]"]
  n0 --> n2
  n3["dev-1u--gate [completed]"]
  n0 --> n3
  n4["dev-1u--gate-0 [completed]"]
  n0 --> n4
  n5["dev-1u--gate-1 [completed]"]
  n0 --> n5
  n6["dev-1u--2 [completed]"]
  n0 --> n6
  n7["dev-1u--code [completed]"]
  n0 --> n7
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | dev-1u--review | completed | gpt-6.3-astra / codex | 2026-12-23T20:32:06.238197+00:00 → 2026-12-23T20:41:29.888359+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-1u--review/chat.md) |
| <a id="member-plan"></a>plan | dev-1u--plan | completed | opus / claude | 2026-12-23T20:20:21.954513+00:00 → 2026-12-23T20:41:29.888359+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-1u--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-1u--plan/chat.md) |
| <a id="member-1"></a>1 | dev-1u--1 | completed | opus / claude | 2026-12-23T21:13:10.282829+00:00 → 2026-12-23T21:17:25.237045+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-1u--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-1u--1/chat.md) |
| <a id="member-gate"></a>gate | dev-1u--gate | completed | gpt-6.3-astra / codex | 2026-12-23T20:41:19.109372+00:00 → 2026-12-23T20:47:48.782585+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-1u--gate/chat.md) |
| <a id="member-gate-0"></a>gate-0 | dev-1u--gate-0 | completed | opus / claude | 2026-12-23T21:10:43.352234+00:00 → 2026-12-23T21:11:44.252479+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-1u--gate-0/chat.md) |
| <a id="member-gate-1"></a>gate-1 | dev-1u--gate-1 | completed | opus / claude | 2026-12-23T21:18:07.304956+00:00 → 2026-12-23T21:19:05.907094+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-1u--gate-1/chat.md) |
| <a id="member-2"></a>2 | dev-1u--2 | completed | opus / claude | 2026-12-23T21:20:34.734656+00:00 → 2026-12-24T01:01:46.855921+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-1u--2/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-1u--2/chat.md) |
| <a id="member-code"></a>code | dev-1u--code | completed | opus / claude | 2026-12-23T20:54:07.555464+00:00 → 2026-12-23T21:03:07.331992+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-1u--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-1u--code/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 2 | `artifacts` | \[{kind: image, label: Machine tags on tasks and task links (light), path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261223161904/agent-machine-tags-light-b8f65a1b9d4c.png, ref: file:expl… |
| review | `grill_notes` | \[Required a full, coalesced card repaint and color comparison because a normal paint skips Live Preview without a server and hue-only edits kept stale colors., Kept local badges working with the lang… |

#### artifacts

**Role:** `2`

```yaml
- kind: image
  label: Machine tags on tasks and task links (light)
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261223161904/agent-machine-tags-light-b8f65a1b9d4c.png
  ref: file:explicit:db41f67cb7bcfc6e905e863d
  source_path: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws13-261223_161904/dev1u/agent-machine-tags-light.png
- kind: image
  label: Machine tags on tasks and task links (dark)
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261223161904/agent-machine-tags-dark-8d8fc2395c02.png
  ref: file:explicit:231113d1623b9b4434b24dde
  source_path: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws13-261223_161904/dev1u/agent-machine-tags-dark.png
```

#### grill_notes

**Role:** `review`

```yaml
- Required a full, coalesced card repaint and color comparison because a normal paint skips Live Preview without a server and hue-only edits kept stale colors.
- Kept local badges working with the language server disabled and suppressed misleading unknown-machine warnings when the machine list is broken.
- Reused the existing fence validator and guarded the opener pill because invalid blocks could still display a destination and empty named blocks are valid.
- Aligned default recipe pills with live request tags because the current matcher accepts retired tags and code examples. Preserved the capsule’s case-sensitive contract.
- Specified both TODO store inputs and an independent refresh before the TODO early exits because machine-only edits leave the TODO signature unchanged.
- Corrected four link mark callers to five and passed the block ID explicitly because the resolved hit lacks it. Kept same-note edits live and closed targets excluded.
- Covered pip-free rendering and transitions back to a request because both DOM helpers reject missing pips and reused hosts can retain the robot or its actions.
- Preserved Reading view mappings while marks are off because enabling them later has no section context.
- Limited optional manual host labels to readable bind notes because an observed host does not assign dispatch ownership or grant card actions.
- Updated the link contracts under either manual-bind choice and scoped glossary wording to Obsidian because other surfaces use different notation.
- Required the performance fixture to exercise the store, isolated the two-machine app test and paired the docs check with both edited trees to avoid false passes.
```

Values are truncated for display; see each member's agent meta.json for the full values.
