# TPI — Next Sprint

Seeded 2026-12-03 from the TPI lines of the home memory `next_sprint.md`. Every open ruling is in `~/.claude/reports/away/2026-11-29-parked.md`.

## Now: waiting on Jose

- JOSE: rule D2, D6, D7, D8, D9 so dependency sessions B1–B4 can start (`chore/tpi-deps`, worktree `~/worktrees/tpi-deps`, tip `6ef612c`, Session A done).
- JOSE: decide the 3 known-failing e2e groups (guest-flow, planner-trust, visual-baseline): `docs/superpowers/reviews/2026-11-30-tpi-A-baseline-judgment.md` (on branch `chore/tpi-deps`).
- JOSE: the 6 blocking Atlas rulings before roadmap Task 0.1 (`docs/atlas-alignment-roadmap`, tip `db4ccd6`).
- JOSE: run the read-only VPS probe `! bash /home/jarvis/scripts/tpi-vps-runtime-probe.sh` and rule the server Node target (needed by dependency Session C).
- JOSE: picomatch GHSA-fc5q-39xc-vjpf (no fix released): accept as a recorded open risk?

## Known issues

- Atlas prod chat is dead while `/api/assistant/health` reports healthy.
- `tpi-schedule-runner.timer` disabled since 2026-09-13; re-enable only via the slice-4 script.

## Unpushed branches

`chore/tpi-deps` · `docs/atlas-alignment-roadmap` · `docs/curator-archive-2026-11-29` · `fix/bootstrap-modal-close` · `docs/tpi-claude-md` (this file).
