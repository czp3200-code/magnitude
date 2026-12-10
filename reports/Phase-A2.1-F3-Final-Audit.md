# Phase A-2.1 — F3 Final Audit: WholeStepHostGuard double-panic characterization

## Audit identity and immutable boundaries

- Repository: `czp3200-code/magnitude`
- Production branch: `production/phase-a2-dual-guard`
- Frozen production source baseline: `4204b9fd60f29e57ce923616be6265fe9e7fa899`
- Audit branch: `audit/phase-a2-1-panic-matrix-daa0be`
- Audit HEAD verified for this report: `67565ae2f826de7c535efd259c3ff26a66bd1a30`
- Draft PR: [#1](https://github.com/czp3200-code/magnitude/pull/1), Open / Draft / not merged.
- Scope: characterize the second-panic process-abort behavior caused by the real `WholeStepHostGuard::drop` when its tracker mutex is poisoned during an active unwind.
- Production code was not changed by the F3 test commit or this report.

### Branch identity discrepancy (must remain visible)

At verification time, the remote production branch HEAD was `99a77ff7ed72f7fd99a59975e71928618e07f25b`, not the frozen source SHA above. GitHub commit comparison establishes that this is exactly one commit ahead of the frozen SHA, with no commits behind. The additional commit is `fix(cuda): decode prepared whole-step issuance phase`; its only file change is one added match arm (`0 => WholeStepIssuancePhase::Prepared`) in `inference/seismic/backends/cuda/src/direct.rs`.

This discrepancy is recorded, not silently normalized. No attempt was made to reset, move, or otherwise modify the production branch. The audit source remains based on the frozen SHA and the audit branch remains 24 commits ahead of that SHA at the verified HEAD.

## Finding and production path

`inference/seismic/runtime/src/driver.rs` contains `WholeStepHostGuard::drop`. The Drop path locks the tracker state with:

```rust
self.state.lock().expect("whole-step hazard lock poisoned")
```

The test deliberately poisons that exact mutex while retaining a real `WholeStepHostGuard`, then triggers a primary panic. During unwinding, the real guard Drop encounters the poisoned mutex and panics again. Rust's double-panic behavior aborts the child process.

This is a characterization of the existing failure mode. It is not a production fix and does not establish a preferred future Drop policy.

## Subprocess test design

The audit branch contains `phase_a2_1_f3_subprocess_tests` in `driver.rs`:

1. The child-only test is gated by `MAGNITUDE_F3_DOUBLE_PANIC_CHILD=1`.
2. The child creates a real `WholeStepTracker` and obtains a real host guard through `acquire_host(false, false)`.
3. It poisons the tracker's actual mutex under `catch_unwind`, preserving the acquired host guard.
4. It triggers the primary panic while the guard remains live. The real `WholeStepHostGuard::drop` executes during unwind and triggers the second panic.
5. The parent invokes only that child test via the current test executable and `--exact`, captures stdout/stderr, and prints both streams into the parent test log.
6. The parent asserts the child is unsuccessful; on Unix it additionally requires signal 6 (SIGABRT).
7. The parent asserts stderr contains:
   - `stack backtrace:`
   - the real `WholeStepHostGuard::drop` frame
   - `F3 injected mutex poison`
   - `F3 primary panic while WholeStepHostGuard is live`
   - `whole-step hazard lock poisoned`

The test intentionally does not attempt to catch the double panic in the parent process. The Unix signal assertion is exercised by the Ubuntu CI runner.

## CI evidence for exact audit HEAD

GitHub Actions returned three completed workflow runs for audit commit `67565ae2f826de7c535efd259c3ff26a66bd1a30`, all with conclusion `success`:

| Workflow | Run | Conclusion | Job evidence |
|---|---:|---|---|
| Phase A-2 production Rust validation | [#42](https://github.com/czp3200-code/magnitude/actions/runs/48584914586) | Success | `rust-production` completed successfully; patch whitespace check, production crate compilation, and production crate tests all completed successfully. |
| Integration checks | [#8](https://github.com/czp3200-code/magnitude/actions/runs/48584911248) | Success | `integrations` job completed successfully. |
| Release checks | [#8](https://github.com/czp3200-code/magnitude/actions/runs/48584911107) | Success | `integrations` and `static` jobs succeeded. |

### Release-check skips and cleanup warning

Release checks #8 had two skipped jobs: `macos-cpu-inference` and `release-build`. The workflow conclusion is successful, but those two jobs did not execute. This report does not describe them as tested or passed.

The Post Checkout submodule cleanup warning was identified in the workflow logs. It occurred in post-job cleanup, not in the compile/test steps, and must not be misclassified as a Rust test failure. It remains a workflow hygiene issue and is not claimed fixed by this audit.

### Evidence limits

- The GitHub Actions API job summaries establish successful job/workflow conclusions and successful step completion; this report does not invent per-test counts from those summaries.
- The F3 parent test's success in Rust validation, together with its explicit assertions, is evidence that the child termination and stderr checks passed on the Ubuntu runner.
- This proves the characterized subprocess path under the CI environment. It does not prove every platform's panic runtime, every mutex-poison interleaving, or behavior under all allocator/OS failures.
- A passing characterization test is not a production remediation.

## Disposition

- F3 source-level failure path identified: complete.
- Real-guard child-process characterization test: implemented.
- Parent-side child exit / SIGABRT / stderr assertions: implemented.
- Rust validation on exact audit HEAD #42: success.
- Integration checks #8: success.
- Release checks #8: success, with two jobs skipped.
- Post Checkout submodule cleanup warning: known, non-test cleanup warning; unresolved hygiene item.
- Production remediation: intentionally not performed in this characterization phase.
- Production frozen SHA: remains the declared audit baseline; remote production branch currently points to its one-commit descendant `99a77ff7ed72f7fd99a59975e71928618e07f25b`. No branch mutation was performed.
- Draft PR #1: Open / Draft / not merged.

## Next gate: P2–P12

Continue the deterministic panic/ownership matrix on the audit branch only. For each case, record the exact production-used seam, injection boundary, expected issuance phase, resource disposition, test name, exact commit, and CI run. A plan or source inspection is not a test result. Do not advance a case to PASS without executable assertions and successful validation. Do not merge PR #1.
