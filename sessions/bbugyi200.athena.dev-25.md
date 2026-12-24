# Session: dev-25

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [dev-25](../users/bbugyi200/machines/athena/hoods/dev-25/README.md) / dev-25

Owner: `bbugyi200.athena` · Hood: `dev-25` · Members: 4 · Bead: [dev-25](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-25/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-25--plan [completed]"]
  n1["dev-25--code [completed]"]
  n0 --> n1
  n2["dev-25--1 [completed]"]
  n0 --> n2
  n3["dev-25--gate [completed]"]
  n0 --> n3
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | dev-25--plan | completed | opus / claude | 2026-12-24T12:48:54.910699+00:00 → 2026-12-24T13:07:26.125527+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.dev-25--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.dev-25--plan/chat.md) |
| <a id="member-code"></a>code | dev-25--code | completed | opus / claude | 2026-12-24T13:23:57.632146+00:00 → 2026-12-24T15:24:51.098527+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.dev-25--code/prompt.md) | [Chat](../agents/bbugyi200.athena.dev-25--code/chat.md) |
| <a id="member-1"></a>1 | dev-25--1 | completed | gpt-6.3-astra / codex | 2026-12-24T12:59:33.794828+00:00 → 2026-12-24T13:07:26.125527+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-25--1/chat.md) |
| <a id="member-gate"></a>gate | dev-25--gate | completed | gpt-6.3-astra / codex | 2026-12-24T13:22:48.586436+00:00 → 2026-12-24T13:23:24.773171+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-25--gate/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `grill_notes` | \[Added the requirement and an authored note to the example because tidy only files loose notes on requirement owners and the screenshot shows both., Scoped split and Ctrl+\] handling to direct warning… |

#### grill_notes

**Role:** `1`

```yaml
- Added the requirement and an authored note to the example because tidy only files loose notes on requirement owners and the screenshot shows both.
- Scoped split and Ctrl+] handling to direct warnings and prevented toggles from creating cleanup targets, so deeper authored notes keep their ordinary behavior.
- Limited legacy cleanup to live leaves in a direct Notes drawer with Bob’s dash, reason and fix format so a marker alone cannot delete prose.
- Separated filed copies from direct replacement slots because edit_rows replaces the first supplied index in place, which can leave the warning inside Notes.
- Distinguished edit ownership from digest scope and added nested-task coverage because cleaning a child must preserve both intent digests without letting a parent edit the child.
- Aligned snapshot notes, ordered rows and image positions with the filed-copy filter because a missing role can leak a continuation or shift image ownership.
- Made automatic cleanup conditional on a changed observation or the next set or clear because intake skips an unchanged refusal with the same reason.
- Added queued set, clear, replay and edit-conflict checks because the server projects a change before the enrolled machine checks and applies it.
- Added the refusal command help and JSON snapshot reference because they describe the old cleanup scope and exclusions.
- Specified the open-line check by child kind because warnings share their layout zone with loose notes.
- Added the JavaScript recurrence classifier and a shared spawn case because it counts kept notes independently of Rust’s anatomy roles.
- Moved docs generation after manifest bumps and pointed it at the opened plugin checkout so the checked version inventory is regenerated there.
- Added explicit anatomy fixture comparisons because the anatomy driver searches ancestors and can skip these copies despite BOB_CLI_DIR.
- Isolated the direct-write regression with a scratch writer configuration because server settings can queue the write or reject its owner.
- Moved plugin sync verification to a separate non-Git scratch vault to respect the live-vault restriction and avoid the deployment stamp guard.
- Corrected the rollout order and verification timing because mixed digest versions can hold queued writes and Mac installs may select an earlier CI build.
- Added the required --plugin marker to bob-host-currency because --commit alone exits with a usage error.
```

Values are truncated for display; see each member's agent meta.json for the full values.
