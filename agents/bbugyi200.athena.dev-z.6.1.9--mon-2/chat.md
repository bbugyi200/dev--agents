# Chat History - ace-run (dev-z.6.1.9--mon-2)

- **TIMESTAMP:** 2026-12-21 16:50:18 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** dev-z.6.1.9--mon-2

## Prompt

sase monitor start --command 'set -eu\nPRECOMMIT_SHA=a4b7b2e0c23cc640e14dbd8198c6b866d743962e\nREPO=bobs-org/bob-mac-capture\nSHA=$(git rev-parse HEAD)\necho "git status:"\ngit status -sb\necho "HEAD: $(git log -1 --oneline)"\necho "landed SHA $SHA"\nif [ "$SHA" = "$PRECOMMIT_SHA" ]; then\n  echo "HEAD is still the pre-commit SHA $PRECOMMIT_SHA; host commit did not land" >&2\n  exit 1\nfi\nRUN_ID=""\nwhile [ -z "$RUN_ID" ]; do\n  RUN_ID=$(gh run list --repo "$REPO" --commit "$SHA" --workflow ci.yml --limit 5 --json databaseId,event,status,conclusion,url,headBranch --jq \'[.[] | select(.event == "push")] | .[0].databaseId // empty\')\n  if [ -z "$RUN_ID" ]; then\n    RUN_ID=$(gh run list --repo "$REPO" --commit "$SHA" --workflow ci.yml --limit 5 --json databaseId --jq \'.[0].databaseId // empty\')\n  fi\n  if [ -n "$RUN_ID" ]; then\n    break\n  fi\n  echo "waiting for ci.yml run on $SHA"\n  sleep 10\ndone\necho "watching https://github.com/$REPO/actions/runs/$RUN_ID for landed SHA $SHA"\ngh run watch "$RUN_ID" --repo "$REPO" --exit-status\necho "macOS Build green for landed SHA $SHA run https://github.com/$REPO/actions/runs/$RUN_ID"' --reason 'Watch exact landed SHA macOS Build after grammar-53 capture commit'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
git status:
## [32mmaster[m...[31morigin/master[m
HEAD: 34b27d18 feat(capture): follow grammar-53 catalog and retired-tag teaching
landed SHA 34b27d1834922d2becbffafce3972a4e15a354fd
watching https://github.com/bobs-org/bob-mac-capture/actions/runs/50904114602 for landed SHA 34b27d1834922d2becbffafce3972a4e15a354fd
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push less than a minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 1 minute ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 2 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 3 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 4 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 5 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 6 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 7 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 8 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 9 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  * Set up job
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  * Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  * Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  * Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 10 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  * Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 11 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 12 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 13 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 14 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  * Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 15 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 16 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  * Test
  * Upload render fixtures
  * Upload test hang samples
  * Bundle
  * Verify plist and signature
  * Launch smoke test
  * Upload launch smoke test diagnostics
  * Install and reinstall
  * Post Check out repository
Refreshing run status every 3 seconds. Press Ctrl+C to quit.

* master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
* macOS 26 SwiftPM (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  X Test
  ✓ Upload render fixtures
  ✓ Upload test hang samples
  - Bundle
  - Verify plist and signature
  - Launch smoke test
  - Upload launch smoke test diagnostics
  - Install and reinstall
  ✓ Post Check out repository
  * Complete job
X master CI · 50904114602
Triggered via push about 17 minutes ago

JOBS
X macOS 26 SwiftPM in 7m35s (ID 157131817717)
  ✓ Set up job
  ✓ Check out repository
  ✓ Check scripts
  ✓ Show toolchain
  ✓ Lint Swift formatting
  ✓ Build
  X Test
  ✓ Upload render fixtures
  ✓ Upload test hang samples
  - Bundle
  - Verify plist and signature
  - Launch smoke test
  - Upload launch smoke test diagnostics
  - Install and reinstall
  ✓ Post Check out repository
  ✓ Complete job

