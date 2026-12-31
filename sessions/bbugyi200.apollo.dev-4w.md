# Session: dev-4w

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [dev-4w](../users/bbugyi200/machines/apollo/hoods/dev-4w/README.md) / dev-4w

Owner: `bbugyi200.apollo` · Hood: `dev-4w` · Members: 7 · Bead: [dev-4w](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4w/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-4w--1 [completed]"]
  n1["dev-4w--code [completed]"]
  n0 --> n1
  n2["dev-4w--plan [completed]"]
  n0 --> n2
  n3["dev-4w--review [completed]"]
  n0 --> n3
  n4["dev-4w--gate [completed]"]
  n0 --> n4
  n5["dev-4w--mon-0 [completed]"]
  n0 --> n5
  n6["dev-4w--mon [completed]"]
  n0 --> n6
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-1"></a>1 | dev-4w--1 | completed | opus / claude | 2026-12-31T16:16:37.485627+00:00 → 2026-12-31T16:22:24.641671+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-4w--1/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-4w--1/chat.md) |
| <a id="member-code"></a>code | dev-4w--code | completed | opus / claude | 2026-12-31T14:30:56.355166+00:00 → 2026-12-31T14:52:44.246709+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-4w--code/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-4w--code/chat.md) |
| <a id="member-plan"></a>plan | dev-4w--plan | completed | opus / claude | 2026-12-31T14:13:21.689596+00:00 → 2026-12-31T14:29:50.199810+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-4w--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-4w--plan/chat.md) |
| <a id="member-review"></a>review | dev-4w--review | completed | gpt-6.3-astra / codex | 2026-12-31T14:22:23.567022+00:00 → 2026-12-31T14:29:50.199810+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-4w--review/chat.md) |
| <a id="member-gate"></a>gate | dev-4w--gate | completed | gpt-6.3-astra / codex | 2026-12-31T14:30:21.430385+00:00 → 2026-12-31T14:30:46.451550+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-4w--gate/chat.md) |
| <a id="member-mon-0"></a>mon-0 | dev-4w--mon-0 | completed | opus / claude | 2026-12-31T16:21:26.241356+00:00 → 2026-12-31T17:14:42.746942+00:00 | 0 | — | — |
| <a id="member-mon"></a>mon | dev-4w--mon | completed | opus / claude | 2026-12-31T14:52:09.427459+00:00 → 2026-12-31T16:16:37.675296+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-4w--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{bead: dev-4w, kind: image, label: Capture title capacity mockup, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261231091307/capture\_title\_capacity\_mockup-e4531441d28a.png, ref: file:… |
| review | `grill_notes` | \[Count skipped machine rows as missing so a partial reading cannot look like the whole fleet., Exclude negative usage, guard against unusable totals and omit incomplete queue counts to avoid false ze… |

#### artifacts

**Role:** `plan`

```yaml
- bead: dev-4w
  kind: image
  label: Capture title capacity mockup
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261231091307/capture_title_capacity_mockup-e4531441d28a.png
  ref: file:explicit:a8c493a1181a50e905a54a4c
  source_path: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws11-261231_091307/dev4w_mock/capture_title_capacity_mockup.png
```

#### grill_notes

**Role:** `review`

```yaml
- Count skipped machine rows as missing so a partial reading cannot look like the whole fleet.
- Exclude negative usage, guard against unusable totals and omit incomplete queue counts to avoid false zeros or understated queues.
- Tie the total to the store’s per-machine deadlines and spell out fixture results so failures and expiry cannot leave stale numbers on screen.
- Name both Settings callers and separate the visible heading from NSPanel.title so capacity updates preserve Copy Versions and the window title.
- Wire both stores into the title tests and check rounding, the nearly full badge and wide names so the tests exercise the intended display.
- Specify the docs checkout overrides, Settings images and in-use fields so verification uses the right sources and compares the right numbers.
```

Values are truncated for display; see each member's agent meta.json for the full values.
