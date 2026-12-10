## What and why

<!-- One topic. Title in Conventional Commits form: feat: / fix: / docs: / test: / ci: / build: / refactor: / perf: / chore: -->

## Tested

<!-- What you ran on a real device and what you saw. What you didn't test, and why. "Builds" is not "tested". -->

## Checklist

- [ ] One topic; no unrelated reformatting, renames or refactors
- [ ] Host tests added or updated for new behaviour (`sh test/host/run.sh`)
- [ ] Facts (pins, timings, paths, API behaviour) have a source, or are marked **(verify)**
- [ ] Board, driver or start-up change: power-cycled on the real board five times (all power off, not a reset), and the screen, touch and Signal K came up each time ([ADDING_A_BOARD.md](../docs/ADDING_A_BOARD.md), Power cycle)
- [ ] README / SPEC updated where they describe what changed
- [ ] New board: everything in [docs/ADDING_A_BOARD.md](../docs/ADDING_A_BOARD.md), with the results and screenshots below
