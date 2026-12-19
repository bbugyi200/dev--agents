#fork:dev-q.8
%model:gpt-6.3-astra
%effort:xhigh

%macros_enabled:false
# Gate answered

**Decision:** Go live 3: Install Bob Mac Capture with Snipstop on Mac

| | |
| --- | --- |
| **Outcome** | ANSWERED — Install when ready or defer if locked or offline |
| **Answered via** | tui |
| **Opened** | 2026-12-19T01:02:21Z |
| **Answered** | 2026-12-19T01:03:52Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-62e6c639-4517-4421-9c8b-753ec68e1dc3 |

## Results

### approve — `commands/install`

```json
{
  "carry_to": "dev-q.9",
  "exit_code": 77,
  "installed": false,
  "status": "keychain_locked"
}
```

## Your next action

Continue the Go live 3 decision. For keychain_locked (77/78) or deferred_mac_offline (255), record the gate result as structured deferral for rollout-finish dev-q.9 on dev-q.8, with the pending signed install, fallback and signpost checks. No live mutation or second approval is needed for deferral. Close the phase with the deferral. For installed_pending_latency the gate already ran the isolated binary-aside fallback, installed via Scripts/install.sh, and verified the commit and signature. Verify the gate evidence. Use /sase_repo to open gh:bobs-org/bob-mac-capture and Scripts/capture-perf-report --input with only fresh Mac signposts from the installed process after the verified_epoch, never raw user content. Require nonempty warm snippet-tab <=16 ms, snippet-picker-open <=100 ms and keystroke-to-paint p95 <=50 ms and <=120% baseline (gate's baseline, or the recorded prior 23-sample p95 83.595 ms if absent). No stale or missing samples count as passing. If additional live use is needed stage a focused verification gate or a monitor for fresh measurements, preserving the user's draft. Only on verified live success send one ✅ via /sase_notify ending “Try: open Capture, press Ctrl-G S, and expand a snippet with Tab + ⌘Z” and close. Re-read dev-q.8 including notes with sase bead read -r and read the umbrella plan via sase artifact read. Use only aggregate counts, commit IDs and digest prefixes. Check exact macOS 26 CI for f81cf855258d28ad07d3d722ababccb6abad1178 (run 50420958564, Build passed, tested tree c8f7d131). Use /sase_monitor for a still-running CI watch. Only close dev-q.8. Run sase bead epic-symbols dev-q.8 immediately before sase bead close dev-q.8 --note with the verified outcome. Do not close ancestors, create beads or edit memory/chezmoi. If unable to close, arm a gate or monitor with continuation, then /sase_final.
%macros_enabled:true