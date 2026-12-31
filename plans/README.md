# Plans

Written against commit `f34f610b` (branch `local/improve`). Each plan is self-contained and is run by an executor in its own git worktree.

## Order and status

| Plan | Title | Depends on | Status |
|---|---|---|---|
| [001](001-keep-restored-checkpoint-at-junction.md) | Keep the restored checkpoint when a junction is the first state after a restore | none | APPLIED, uncommitted; CPU engine binary 597 passed, 0 failed; `make check` not run |
| [002](002-thinking-off-means-budget-zero.md) | A request that turns thinking off gets a thinking budget of 0 where the template cannot turn it off | none | REJECTED: contradicts 10 existing assertions; nothing applied |

## Repository gates

`make check` (CONTRIBUTING.md) is the repository's gate. It runs Metal tests and needs an idle GPU. It has not completed on this machine (one run timed out at 40 minutes, one was stopped because a server was using the GPU). Until it completes, no plan is verified DONE.

## Findings not planned

- **Start-up calibrations measured on a busy Mac are stored as measured** (`runtime/model/Runtime.cpp`, `warmupDecodeBatch`; `runtime/engine/AneFfnStartup.cpp`). Needs a measurement of its real cost before a design; upstream issue incoai/splash#1548 is still a design discussion.
- **`dev/tests/install/test_suggested_models.py` fails on this fork** (`IndexError` at line 24: `README.md` has no `## Models` heading). Renaming the heading in the test is not enough: the port's table puts model names in the second column with prose, four of its names ("Muse Glimmer 1.5 30B", "Qwen3.8-27B as GGUF", "a smaller GGUF quant", "Ternary Bonsai 2") are not names the engine's refusal lists, and its Bonsai ID differs from `install/suggested-models.tsv:34`. Needs an owner decision on the README before a plan.
- **The app's update feed URL is upstream's**, inert only because the Sparkle key is empty (`dev/tools/package_app.py:24-31`). Hardening is small; not selected.

## Considered and dismissed

- incoai#1639, #1611, #1636, #1620: do not reach Muse Glimmer on Apple7 GPUs (independent review, read-only).
- incoai#1618: does not apply to this tree.
