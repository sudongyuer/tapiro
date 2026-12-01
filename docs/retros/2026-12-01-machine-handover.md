---
branch: docs/machine-handover
date: 2026-12-01
topic: machine-handover
---

# Retro candidates: work that lived only on one Mac

- What happened: when the owner retired the release Mac, its main checkout still held the onboarding research, its
  retro and 18 MB of logo explorations, untracked since 2026-11-22; one agent worktree held an unpushed commit of
  Simulator evidence. `docs/status.md` still named 1.0.0 (20261121.1730) as the latest TestFlight build after two later
  builds (1732, 845) had passed beta review.
- Cost: none lost, because the owner asked before wiping; otherwise nine days of research and brand work were gone.
- Root-cause class: the release flow (`bun run testflight`) and the end of a session never check for uncommitted or
  unpushed work, and the status file's TestFlight entry is written by hand, so builds made from a detached release
  worktree never touched it.
- Tag: `local-only-state`
- Fix (landed): everything committed here, the evidence branch pushed as `archive/ui-audit-flow-minor-evidence`.
  Candidate for later: have `scripts/testflight.sh` print the status line to add after a build passes review.
