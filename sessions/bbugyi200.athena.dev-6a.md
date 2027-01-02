# Session: dev-6a

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [dev-6a](../users/bbugyi200/machines/athena/hoods/dev-6a/README.md) / dev-6a

Owner: `bbugyi200.athena` · Hood: `dev-6a` · Members: 5 · Bead: [dev-6a](https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-6a/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-6a--plan [active]"]
  n1["dev-6a--review [active]"]
  n0 --> n1
  n2["dev-6a--mon [completed]"]
  n0 --> n2
  n3["dev-6a--gate [completed]"]
  n0 --> n3
  n4["dev-6a--review_2 [completed]"]
  n0 --> n4
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-plan"></a>plan | dev-6a--plan | active | opus / claude | 2027-01-02T02:39:17.534684+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.dev-6a--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.dev-6a--plan/chat.md) |
| <a id="member-review"></a>review | dev-6a--review | active | gpt-6.3-astra / codex | 2027-01-02T03:01:01.936996+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-6a--review/chat.md) |
| <a id="member-mon"></a>mon | dev-6a--mon | completed | gemini-4-neon-xhigh / agy | 2027-01-02T12:06:50.829675+00:00 → 2027-01-02T12:10:55.139828+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-6a--mon/chat.md) |
| <a id="member-gate"></a>gate | dev-6a--gate | completed | gemini-4-neon-xhigh / agy | 2027-01-02T12:06:27.569906+00:00 → 2027-01-02T12:06:57.754231+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-6a--gate/chat.md) |
| <a id="member-review_2"></a>review\_2 | dev-6a--review\_2 | completed | gemini-4-neon-xhigh / agy | 2027-01-02T03:10:31.830695+00:00 → 2027-01-02T03:22:21.603450+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-6a--review_2/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| review | `grill_notes` | \[Required both reviewers in order and human approval, since #plan alone permits an unreviewed proposal., Included tagged drafts in PyPI checks because SASE publishes its GitHub release only after PyP… |
| review\_2 | `grill_notes` | \[Excluded pull\_request runs from main-branch CI checks so fork PRs on master cannot falsely trigger a blocker while manual dispatches still count., Required complete unyanked PyPI uploads (including… |

#### grill_notes

**Role:** `review`

```yaml
- Required both reviewers in order and human approval, since #plan alone permits an unreviewed proposal.
- Included tagged drafts in PyPI checks because SASE publishes its GitHub release only after PyPI confirmation.
- Kept set-aside findings visible and identified the original items in Bob evidence so SASE can judge the right repair.
- Scoped the lookup change to scheduled reviews and covered pending redos and later matches to prevent duplicate Bob tasks.
- Kept publish approval explicit and tied rehearsal and publication to the same commit, as the release runbook requires.
- Made rollout and verification follow the selected jobs, with live proof marked pending if no real run is due.
- Cited the standing tasks guide for the weekly release gap and read-only checks, and fixed the log fallback to include an audit reason.
```

#### grill_notes

**Role:** `review_2`

```yaml
- Excluded pull_request runs from main-branch CI checks so fork PRs on master cannot falsely trigger a blocker while manual dispatches still count.
- Required complete unyanked PyPI uploads (including sase-core-rs EXPECTED_DIST_SUFFIXES and un-drafted sase releases), explicit abandoned-draft detection, and created_at fallback when published_at is null.
- Scoped the undecided grace period to unjudged done runs, inlined the exact plan_macros value in blockers (and enforced it if set on release_watch), and omitted the standing log hint during pre-creation dry runs.
- Tightened sase-bob review-skip matching to review/review_thin notes with no pending/superseded redo or stopping runs so declined or still-running tasks are never skipped.
- Added a derives-from guard in sase standing_reviewed.py so a redo on an older Bob task is never judged against a newer run's items.
- Specified vars.standing_key, an explicit chezmoi commit declaration in /sase_final before the rollout gate, and sase standing new -y so non-interactive rollout pulls the new config and creates the standing tasks cleanly.
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [dev-6a.1.1](../agents/bbugyi200.athena.dev-6a.1.1/README.md) | descendant | completed |
| [dev-6a.1.2](../agents/bbugyi200.athena.dev-6a.1.2/README.md) | descendant | waiting |
| [dev-6a.1.3](../agents/bbugyi200.athena.dev-6a.1.3/README.md) | descendant | active |
| [dev-6a.1.4](../agents/bbugyi200.athena.dev-6a.1.4/README.md) | descendant | waiting |
| [dev-6a.1.land](../agents/bbugyi200.athena.dev-6a.1.land/README.md) | descendant | waiting |
