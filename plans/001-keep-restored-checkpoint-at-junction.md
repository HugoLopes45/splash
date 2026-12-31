# 001: Keep the restored checkpoint when a junction is the first state after a restore

**Commit:** f34f610b
**Status:** APPLIED to `local/improve`, uncommitted. CPU engine binary: `engine: 597 passed, 0 failed`. `make check` not run. Correction to the scope below: `docs/internals.md` does have a Junctions bullet, and it was updated.

## Why this matters

A request that resumes from a cached checkpoint and then publishes a junction as its first state retires the checkpoint it resumed from. A later prompt that matches one KV page (32 tokens) less than that junction then finds no state below it and prefills from token 0. Coding agents that rewrite the tail of a long prompt can hit this and pay the whole prefill again. Upstream reports it as paperniuk/splash#205 and proposes the fix in incoai/splash#1532 (open, not merged). This plan ports that fix to this fork's test style.

## Context

**Files in scope:**
- `runtime/engine/Engine.cpp`
- `dev/tests/engine/engine_checkpoints_test.cpp`

**Files explicitly out of scope:** everything else, including `runtime/engine/EngineMemory.cpp` (it calls `keepsCheckpoint` and must keep doing so unchanged), `docs/` (the fork's `docs/internals.md` has no paragraph on junction retirement at this commit: a search for `junction` in that file returns nothing), and any file under `runtime/model/`, `runtime/ane/`, `install/`, `server/`.

**Exemplar to follow:** `dev/tests/engine/engine_checkpoints_test.cpp`, `TEST(SecondConversationResumesFromTheLastCheckpoint)`: tests are declared with `TEST(Name)`, build a `test::EngineHarness h({...})`, unpack `auto [resources, executor, events, engine] = h.parts();`, run a request to completion with `h.serve(request(id, tokens))`, and assert with `require(condition, "message")`.

**Conventions (CONTRIBUTING.md):** one rule for every case, no flags or special cases; tests assert behaviour; comments give the rule and its reason and cite nothing outside the repository (no issue or PR numbers in code).

## Current state

`runtime/engine/Engine.cpp:843-845`

```cpp
bool Engine::keepsCheckpoint(const Request &active, Request::StateBoundary boundary) noexcept {
  return isReplayPoint(active, boundary) || (!boundary.disposable && boundary.tokens == headBoundary(active));
}
```

`runtime/engine/Engine.cpp:1389-1395`

```cpp
    // The replay point and the head's state take the checkpoint's buffers only when refused their own.
    if (fromLane) {
      // A write in flight keeps its source's buffers.
      const uint64_t held = active.latestCheckpoint.kvBlock;
      const bool gives = cache_.stateResident(held) && !cache_.stateWriting(held);
      if (!keeps && gives)
        static_cast<void>(retireCheckpoint(active));
```

`dev/tests/engine/engine_checkpoints_test.cpp:849-856` (inside `TEST(RetryRetiresCheckpointAtDeeperJunction)`, which starts at line 830)

```cpp
  require(h.tickAt(1) && h.tickAt(2) && events.starts.back() == 16384 &&
              engine.snapshot().junctionMaterializations == 1 && resources.snapshot().stateCache.entries == 2 &&
              resources.snapshot().stateCache.checkpointEntries == 0,
          "retry kept an earlier recovery point after publishing its junction");
  // Past the junction it checkpoints at 24576, the last before its replay boundary, which stays.
  h.runUntilIdle();
  require(resources.snapshot().stateCache.entries == 4 && resources.snapshot().stateCache.checkpointEntries == 1,
          "retry did not retain its junction, its replay state and its last checkpoint");
```

`dev/tests/engine/engine_checkpoints_test.cpp:1204-1206` and `1234-1236` (inside `TEST(SecondConversationResumesFromTheLastCheckpoint)`)

```cpp
// Of conversations sharing a long system prompt the second resumes from the first's kept last checkpoint and pins a
// junction where they part, which retires that checkpoint; the third resumes at the junction.
TEST(SecondConversationResumesFromTheLastCheckpoint) {
```

```cpp
  require(counters.resources.stateCache.checkpointEntries == 0 &&
              counters.resources.stateCache.checkpointRetirements == 2 && counters.resources.stateCache.entries == 3,
          "the junction did not retire the checkpoint it supersedes");
```

## Steps

1. Establish the baseline before any edit.
   - Run: `make build/engine-tests/engine` then `build/engine-tests/engine` from the repository root.
   - Verify: the binary exits 0. Record its last output lines. If it does not exit 0 before any edit, STOP (see Escape hatches).

2. In `runtime/engine/Engine.cpp`, replace the body of `Engine::keepsCheckpoint` with:

   ```cpp
   bool Engine::keepsCheckpoint(const Request &active, Request::StateBoundary boundary) noexcept {
     // At the first boundary the lane's checkpoint is the one it restored. A sibling can miss the new junction by one
     // KV page and still need that checkpoint, so it stays, disposable like the one before a head.
     const bool firstAfterRestore = active.latestCheckpoint && !active.stateBoundaries.empty() &&
                                    boundary.tokens == active.stateBoundaries.front().tokens;
     return isReplayPoint(active, boundary) ||
            (!boundary.disposable && (boundary.tokens == headBoundary(active) || firstAfterRestore));
   }
   ```

   - If `active.latestCheckpoint` has no boolean conversion or `stateBoundaries` has another name or element type in this checkout, read `runtime/engine/Request.hpp` (or wherever `Request` is declared) and use the equivalent "the lane holds a checkpoint" test already used elsewhere in `Engine.cpp`. Do not add a new member.

3. In the same file, change the comment at line 1389 to: `// A state that keeps the checkpoint takes its buffers only when refused its own.`

4. In `dev/tests/engine/engine_checkpoints_test.cpp`:
   - Rename `TEST(RetryRetiresCheckpointAtDeeperJunction)` to `TEST(RetryKeepsRestoredCheckpointAtDeeperJunction)`. Search the repository for the old name and update any other mention.
   - In it, the expected counters become (expected from the upstream change, not yet observed here): first `require`: `entries == 3` and `checkpointEntries == 1`, message `"retry retired the checkpoint it restored when publishing its junction"`; second `require`: `entries == 5` and `checkpointEntries == 2`, message `"retry did not retain the restored and last checkpoints on either side of the junction"`.
   - In `TEST(SecondConversationResumesFromTheLastCheckpoint)`, replace the two comment lines above it with: `// The second conversation resumes from the first's last checkpoint. The third prefers their deeper junction, even` / `// while the checkpoint is still available for shorter matches.` and change the `require` at 1234-1236 to expect `checkpointEntries == 1`, `checkpointRetirements == 1`, `entries == 4`, message `"the junction retired the checkpoint it restored"`.
   - If a run shows different counter values than the ones above, do not adjust the numbers to make the test pass. STOP and report the observed values.

5. Add a new test right after `TEST(SecondConversationResumesFromTheLastCheckpoint)`:

   ```cpp
   // A and B part at 15776. C shares one fewer KV page, so it needs the checkpoint B restored, not B's junction.
   TEST(SiblingOnePageBeforeJunctionRestoresCheckpoint) {
     test::EngineHarness h({.pages = 1024, .lanes = 1});
     auto [resources, executor, events, engine] = h.parts();
     constexpr uint32_t junction = 15776;
     constexpr uint32_t checkpoint = 12288;
     const std::vector<uint32_t> a(15827, 1);
     std::vector<uint32_t> b(a.begin(), a.begin() + junction);
     b.resize(a.size(), 2);
     std::vector<uint32_t> c(a.begin(), a.begin() + junction - KvCache::pageTokens);
     c.resize(15825, 3);

     h.serve(request(1, a));
     h.serve(request(2, b));
     require(events.starts.back() == checkpoint && engine.snapshot().junctionMaterializations == 1 &&
                 resources.lookup(c, {}).kvBoundary == junction - KvCache::pageTokens,
             "fixture did not leave the third prompt one page short of the junction");

     const uint32_t computed = executor.prefillRows;
     h.serve(request(3, c));
     require(events.starts.back() == checkpoint && executor.prefillRows - computed == c.size() - checkpoint &&
                 events.completedCount == 3 && events.failedCount == 0,
             "the shorter match recomputed the prefix below the restored checkpoint");
   }
   ```

   - This test must FAIL if step 2 is reverted. Prove it once: temporarily restore the old one-line body, rebuild, run, confirm this test fails with its message, then put step 2 back. Report the observed failure line.

6. Rebuild and run: `make build/engine-tests/engine` then `build/engine-tests/engine`.
   - Verify: exit 0.

## Done criteria

- [ ] `build/engine-tests/engine` exits 0 after the change (command taken from `make -n test-engine-cpu`).
- [ ] `TEST(SiblingOnePageBeforeJunctionRestoresCheckpoint)` fails on the old predicate and passes on the new one; both runs observed and reported.
- [ ] `git status --short` lists only `runtime/engine/Engine.cpp` and `dev/tests/engine/engine_checkpoints_test.cpp`.
- [ ] Repository gate `make check` (CONTRIBUTING.md): NOT to be run by the executor (it runs Metal tests on a GPU that is in use). Report it as not run. The reviewer owns this gate.

## Test plan

Covered by step 4 (two characterization tests updated to the new rule) and step 5 (the regression test). Do not delete or weaken any other test in the file. `TEST(JunctionRetiresEarlierProgressPoint)` must keep passing unchanged: a junction still retires a checkpoint made on the way to it.

## Maintenance note

The kept checkpoint stays disposable, so reclaim can take it before the junction under memory pressure. `EngineMemory.cpp` reserves captures through the same predicate; if a later change plans more than one state before the first boundary, re-check that `stateBoundaries.front()` is still "the first boundary after the restore".

## Escape hatches

- If the baseline in step 1 fails, STOP and report the output.
- If the counters in step 4 differ from the expected values, STOP and report observed values.
- If the new test passes on the old predicate, STOP: the fixture does not reproduce the defect here.
- Do not commit, push, or run any server, model download, or Metal/GPU test. Do not touch files outside the two in scope.
