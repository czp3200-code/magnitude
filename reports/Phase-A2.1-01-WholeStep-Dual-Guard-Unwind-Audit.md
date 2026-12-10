# Phase A-2.1-01 — WholeStep Dual-Guard Panic / Unwind Audit

## Audit identity

- Production fork: `czp3200-code/magnitude`
- Frozen production branch: `production/phase-a2-dual-guard`
- Frozen production commit audited: `4204b9fd60f29e57ce923616be6265fe9e7fa899`
- Audit branch: `audit/phase-a2-1-unwind-4204`
- Audit branch base: exactly the frozen production commit above
- Scope: `WholeStepCallerGuard` × `BackendIssuedGuard`, issuance-state transitions, unwind order, and adjacent RAII drops
- Status: **source audit in progress; no panic-injection tests have been run in this workstream**

The production branch and frozen commit were not modified. This report is evidence and test design only.

## Verified source map

| Responsibility | Source | Relevant lines |
|---|---|---:|
| WholeStep runtime permit and host guard | `inference/seismic/runtime/src/driver.rs` | 459–570 |
| Backend issuance phase enum/state | `inference/seismic/backends/cuda/src/direct.rs` | 300–365 |
| Backend-side issued-resource guard | `inference/seismic/backends/cuda/src/direct.rs` | 368–420 |
| Backend whole-step launch and fence handoff | `inference/seismic/backends/cuda/src/direct.rs` | 2782–2895 |
| Caller-side guard and runtime handoff | `inference/seismic/runtime/src/native/graph.rs` | 8678–8838 |
| Direct submission terminal Drop | `inference/seismic/backends/cuda/src/direct.rs` | 3040–3165 |
| Existing issuance-only tests | `inference/seismic/backends/cuda/src/direct.rs` | 4340–4396 |
| Existing unfenced quarantine tests | `inference/seismic/runtime/src/driver.rs` | 2470–2660 |

## Findings

### F1 — A panic after backend success but before caller handoff can enter synchronizing Drop

**Evidence**

1. `CompiledWholeStep::launch` receives `Ok(committed)` from `launch_whole_step_no_sync`.
2. It then calls `record_whole_step_replay()`, constructs `NativeSubmission::from_cuda_direct(...)`, obtains `submission.completion()`, and only then calls `caller_guard.finish_ok(...)`.
3. `WholeStepCallerGuard` does not own the newly returned submission. Its Drop only quarantines the permit and retained owner based on the issuance phase.
4. `NativeSubmission::drop` calls `route.retire()`; the CUDA `DirectSubmission::drop` synchronizes its end event unless already marked complete.
5. The caller already documents that this submission Drop may synchronize a stream parked behind a host gate, and explicitly calls `mem::forget(submission)` only when `finish_ok` returns false.

**Risk**

If unwind occurs after the local submission is constructed but before the explicit failed-handoff `mem::forget` branch, local-variable destruction can invoke the synchronizing Drop before `WholeStepCallerGuard::drop` runs. For a still-parked host-gated graph this is a liveness/deadlock risk during unwind. The source trace establishes the hazardous destruction order; a deterministic injection test is still required to prove the runtime manifestation.

**Required correction direction**

Introduce an unwind-safe pending-submission owner that takes responsibility for the backend submission immediately after successful return. While caller ownership handoff is not committed, its Drop must quarantine/leak the submission rather than synchronously retire it. Disarm it only after `finish_ok` and `HandedOff` are both established. The implementation must also cover the narrow conversion interval from `DirectSubmission` into `NativeSubmission`, not merely the later `.completion()` call.

### F2 — Frozen commit 4204 decodes Prepared as SubmittingUnknown

At this exact frozen commit, `WholeStepIssuance::phase()` handles raw phases 1–5 and maps every other value to `SubmittingUnknown`; the default phase is 0 (`Prepared`). Consequently, a backend guard dropped before `mark_submitting_unknown()` treats the still-prepared launch as possibly submitted and quarantines its executable and owned event/flight guards.

This is conservative against premature destruction, but can permanently retain resources on a pre-submit unwind. The later commit `99a77ff7ed72f7fd99a59975e71928618e07f25b` adds the explicit `0 => Prepared` arm. Run #12 is attached to that later commit, not evidence that frozen commit 4204 contains the correction. Keep this version distinction explicit in every test result.

### F3 — WholeStepHostGuard::drop can panic while unwinding

`WholeStepHostGuard::drop` uses `Mutex::lock().expect("whole-step hazard lock poisoned")`, followed by a checked decrement with `expect`. If the mutex is poisoned before this guard drops during an existing unwind, this Drop can panic again and abort the process. By contrast, `WholeStepLaunchPermit::drop`, `finish_ok`, and `quarantine_unfenced` recover poisoned state with `PoisonError::into_inner`.

This is an adjacent guard finding, not yet classified as a failure of the two primary whole-step launch guards. Add explicit poison/unwind coverage and choose a deliberate policy: recover only if invariants can be revalidated, otherwise fail closed without a second panic.

### F4 — Existing tests do not implement the requested panic matrix

The frozen source has:
- issuance transition tests for ordered state changes, pre-issue failure, and unknown phase values;
- runtime tests for unfenced quarantine, blocked host access, cross-queue refusal, and unrelated-graph progress;
- a post-launch event-record failure injection.

The inspected test modules do not provide a `catch_unwind` matrix over the two guards, nor do they inject panics between backend success and caller ownership handoff. These existing tests must remain intact; they are not substitutes for the requested matrix.

## Required deterministic injection matrix

Each case must assert issuance phase, tracker encoding/quarantine state, retained-owner liveness, backend executable/event disposition, waiter completion, and whether any Drop attempted synchronization.

| Case | Injection boundary | Required invariant |
|---|---|---|
| P0 | After runtime permit acquisition, before caller guard construction | Permit Drop balances encoding exactly once; no quarantine when no issue was possible |
| P1 | After caller guard construction while phase is Prepared | Caller guard releases ordinary retained ownership; backend guard must not misclassify Prepared |
| P2 | After backend guard construction, before `mark_submitting_unknown` | No GPU issue; no unnecessary permanent quarantine |
| P3 | Immediately after `mark_submitting_unknown`, before GraphLaunch | Treat as outcome-unknown; retain executable, events, host-gated permit, and caller backing |
| P4 | During GraphLaunch call / after driver may have accepted launch but before phase update | Treat as outcome-unknown; never return resources to reusable pools |
| P5 | After `IssuedUnfenced`, before done/end event record | Both backend and caller sides quarantine; no stream synchronization in Drop |
| P6 | After event record but before flush succeeds | Still unfenced unless all completion evidence is established |
| P7 | After host-gated `release_when`, before `FencedInFlight` | Deferred flight completion owner remains valid; end event and executable remain retained |
| P8 | After `FencedInFlight`, before backend returns DirectSubmission | Backend guard quarantines rather than dropping in-flight resources |
| P9 | Immediately after backend returns success, before runtime wraps the submission | Submission must not be synchronously dropped during unwind |
| P10 | After NativeSubmission construction, before caller `finish_ok` | Submission is retained/quarantined; caller guard quarantines the tracker |
| P11 | Between `permit.finish_ok` and `mark_handed_off` | Caller guard closes the tracker as quarantined; submission Drop must not block |
| P12 | After successful `HandedOff`, before returning NativeGraphCompletion | Completion fence remains installed; any Drop behavior is explicit and bounded |

For P3–P8, test both host-gated and non-host-gated graphs. For all applicable cases, run with and without a pending host waiter. Use barriers/channels rather than sleeps for ordering. A bounded timeout is a failure, not a skip.

## Test implementation requirements

1. Add production-equivalent injection seams at the exact state transitions; do not make the test skip the actual guard Drop implementations.
2. Use `catch_unwind(AssertUnwindSafe(...))` only in the test harness.
3. Track Drop counts for each mock owner and assert exactly-once terminalization.
4. For host-gated cases, assert that unwinding never calls a blocking stream synchronization while the gate remains unsignaled.
5. Poison-lock tests must prove that a second panic is impossible or explicitly classify process abort as the chosen fail-closed policy.
6. Preserve existing tests and assertions unchanged.
7. Run targeted tests first, then the full production crate suite and CI on this audit branch. Record the exact tested commit and run URL.

## Current disposition

- F1: source-backed high-priority liveness risk; not yet reproduced by an injected test.
- F2: source-backed conservative-retention defect at frozen commit 4204; later fix exists in commit 99a77ff, but must not be silently attributed to 4204.
- F3: source-backed double-panic risk in adjacent host guard Drop; not yet reproduced.
- F4: verified test-coverage gap.
- No fix has been applied.
- No test has been run or claimed passing for A2.1-01.
- A2.1-02 through A2.1-05 remain pending.


## Live GitHub verification — 2026-12-10

### Branch and commit identity

- Repository visibility: public.
- Audit branch HEAD observed: `554966a605cf89e64a20e47fb4f80038a6f09a99`.
- Audit commit parent observed: `4204b9fd60f29e57ce923616be6265fe9e7fa899`.
- Production branch HEAD observed during this audit: `99a77ff7ed72f7fd99a59975e71928618e07f25b`, not the declared frozen commit `4204b9f...`.
- No branch ref was changed by this audit session. Treat `4204b9f...` as the immutable source-under-test identity for A2.1-01; treat `99a77ff...` as a later production-branch revision.

### CI evidence observed

| Run | Commit | Workflow result | Job detail | Interpretation |
|---|---|---|---|---|
| [Run #11](https://github.com/czp3200-code/magnitude/actions/runs/48465470766) | `4204b9fd60f29e57ce923616be6265fe9e7fa899` | failure | `cargo check` passed; production crate tests failed | Frozen 4204 CI is not green. Failure logs were not available through the retrieved job-step summary, so the failing test is not inferred here. |
| [Run #12](https://github.com/czp3200-code/magnitude/actions/runs/48475534100) | `99a77ff7ed72f7fd99a59975e71928618e07f25b` | success | `cargo check` passed; production crate tests passed | Evidence applies to 99a77 only, which includes the Prepared decode correction. It does not validate 4204 or the A2.1 panic matrix. |
| Audit branch push | `554966a605cf89e64a20e47fb4f80038a6f09a99` | no matching push run returned | Existing `phase-a2-production.yml` push filter only includes `production/phase-a2-dual-guard` | The current workflow does not execute on pushes to the audit branch. |

The workflow's test command is:
`cargo test --manifest-path inference/Cargo.toml -p seismic-cuda -p seismic-runtime --locked --no-fail-fast`.

### Test status — do not overstate

- P0–P12 deterministic panic/unwind injection: **not yet implemented or run**.
- F1 handoff-window reproduction: **not yet run**.
- F2 Prepared decode: source-level defect confirmed on 4204; corrected source-level mapping confirmed on 99a77; no A2.1 regression test yet.
- F3 poisoned-lock / double-panic injection: **not yet implemented or run**.
- Full A2.1 CI evidence: **not yet available**.

### Next implementation gate

Before claiming A2.1-01 complete:
1. Add test-only injection seams that preserve the real guard Drop paths.
2. Implement P0–P12 with barrier/channel ordering and bounded timeouts; cover host-gated and non-host-gated variants where specified.
3. Add a CPU-only regression for the Prepared phase mapping against the exact tested source revision.
4. Add a subprocess-based poison/double-panic test where process-abort behavior must be observed safely.
5. Ensure CI can test the exact audit branch/source revision. The currently inspected workflow only pushes on the production branch; do not move or overwrite the production ref to work around this.
6. Record exact commit, run URL, job result, and test names after execution.

