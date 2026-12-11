# Phase A-2.1 — P3 Final Audit (Acceptance Blocked)

## 1. Decision

**P3 is NOT ACCEPTED. P4 MUST NOT START.**

The P3 source and test harness are present on the audit branch, and the failure-path teardown has been strengthened. However, no GitHub Actions run or commit status exists for the latest P3 commit. A successful CI run for an earlier SHA is not evidence for the current test source. Compilation and test execution of the latest P3 tests therefore remain unverified.

This report records the final audit disposition from the evidence currently available; it does not certify P3 acceptance.

## 2. Immutable baseline and current refs

- Repository: `czp3200-code/magnitude`
- Frozen production baseline: `4204b9fd60f29e57ce923616be6265fe9e7fa899`
- Production branch: `production/phase-a2-dual-guard`
- Verified production HEAD: `99a77ff7ed72f7fd99a59975e71928618e07f25b`
- Audit branch: `audit/phase-a2-1-panic-matrix-daa0be`
- Audit HEAD at report preparation: `6515627899c08e5f76bac408808ae6b3f5222681`
- PR #1: Open / Draft / Unmerged; base is the production branch.

The production branch still points to `99a77ff7ed72f7fd99a59975e71928618e07f25b`, whose parent is the frozen commit. No production ref update or frozen-commit mutation was made in this work. PR #1 was not merged.

## 3. P3 implementation inspected

The P3 test exercises the production-used `BackendIssuedResources` ownership implementation, not a test-only mirror of its `Drop` decision. The host-gated case obtains a real `HostGatedFlightGuard` from `StackGrowth::begin_host_gated_flight_for_test`; the waiter calls the real `StackGrowth::changing_memory` path through its `#[cfg(test)]` wrapper.

The test sequence is:

1. Acquire the real host-gated flight permit and construct `BackendIssuedResources`.
2. Start a real waiter and observe the MemoryGate waiter counter, proving it reached the production wait path.
3. Advance issuance to `SubmittingUnknown`, then inject a deterministic panic before the graph-launch section.
4. Verify the issuance phase, quarantine sentinel, retained resource sentinels, and that the waiter has not acquired the memory-change guard.
5. Run test-only teardown to release the intentionally retained permit and join the worker and waiter.

### Test-only teardown hardening

Commits `11116c4232e7a45cb8f79c5bf787f92448906231` and `6515627899c08e5f76bac408808ae6b3f5222681` add `P3TestTeardown` in the test module.

- The worker rendezvous is channel-owned by the teardown guard rather than relying on a coordinator-only barrier release.
- The waiter handle is transferred to the teardown owner immediately after spawn, before fallible start/wait assertions.
- Cleanup releases the worker rendezvous, joins the worker, retires the intentionally forgotten permit through a `#[cfg(test)]` helper, and joins the waiter.
- `Drop` provides best-effort cleanup during assertion unwinding; the normal path asserts the cleanup result.
- The test-only permit release is not production behavior and is not counted as production release of the permit.

The production `BackendIssuedResources::drop` behavior was not changed by these teardown commits.

## 4. Evidence limits

The `launch_calls` and `synchronize_attempts` counters are test-local control-flow sentinels. Their zero values show that the injected panic path did not execute the corresponding sentinel increments in this harness. They are not CUDA driver-call instrumentation, GPU telemetry, or a global proof that no launch/synchronization occurred elsewhere.

The real waiter and MemoryGate state provide stronger evidence for the host-gated blocking/retention behavior, but the harness remains CPU-only and does not exercise a physical CUDA context or prove device-level execution behavior.

## 5. CI trigger investigation and exact evidence

The active workflow `.github/workflows/phase-a2-production.yml` listens for both push events on the audit branch and pull-request events targeting the production branch. It has no `paths` filter excluding `direct.rs`. The PR base and audit head branch names match its configured filters.

`.github/workflows/release-checks.yml` includes `inference/**` in its pull-request path filter. `.github/workflows/integrations.yml` does not include CUDA inference source paths, so it is not the Rust P3 validation workflow.

### Historical run — not valid for latest P3

- Phase A-2 production Rust validation Run #54: [48666885668](https://github.com/czp3200-code/magnitude/actions/runs/48666885668)
- Run head SHA: `520e4ce9d6683fe272e06763fef87238a73ee920`
- Job steps for patch whitespace, `cargo check`, and `cargo test`: success.
- The run was created before the P3 waiter-test commit `4818134519711010f15f3150a648c8cd93947623`, and before the teardown commits recorded above.

Run #54 is historical evidence only. It does not compile or test the latest P3 source.

### Latest P3 SHA — no CI evidence

For `6515627899c08e5f76bac408808ae6b3f5222681`:

- Pull-request workflow-run lookup: empty.
- Combined commit status: empty.
- No run exists whose head SHA is the latest P3 commit.
- Release checks Run #14 [48666885823](https://github.com/czp3200-code/magnitude/actions/runs/48666885823) remains queued with zero jobs and uses the older SHA `520e4ce9d6683fe272e06763fef87238a73ee920`.

The branch/path filters in the Phase A-2 Rust workflow do not explain the missing latest run. The observed failure is at event/run creation: the latest audit-branch commits updated the PR head, but no corresponding Actions run or status was created. This is consistent with a workflow-suppressing write credential/event path (for example, a push made using `GITHUB_TOKEN`), but the GitHub API metadata available in this audit does not expose the credential class. Therefore the exact token identity cannot honestly be claimed as proven. A new push/PR synchronization event from a credential that is permitted to trigger Actions is still required.

## 6. Acceptance matrix

| Requirement | Evidence | Result |
|---|---|---|
| Production branch read-only | Production HEAD re-read as `99a77ff7...` | PASS |
| Frozen commit unchanged | Production HEAD parent remains `4204b9fd...` | PASS |
| PR #1 remains Open/Draft/Unmerged | PR metadata re-read | PASS |
| Real production MemoryGate waiter | Source inspection; test present | Implemented, CI unverified |
| Test-only teardown failure cleanup | RAII teardown commits `11116c4`, `6515627` | Implemented, CI unverified |
| Latest P3 compile | No run/status for latest SHA | BLOCKED |
| Latest P3 tests | No run/status for latest SHA | BLOCKED |
| Final P3 acceptance | Requires latest-source CI evidence | NOT ACCEPTED |
| Start P4 | Requires P3 acceptance | PROHIBITED |

## 7. Required next gate

Obtain a fresh Phase A-2 production Rust validation run whose checked-out commit is exactly `6515627899c08e5f76bac408808ae6b3f5222681` or a later reviewed P3-only audit commit. The run must complete both:

- `cargo check --manifest-path inference/Cargo.toml -p seismic-cuda -p seismic-runtime --locked`
- `cargo test --manifest-path inference/Cargo.toml -p seismic-cuda -p seismic-runtime --locked --no-fail-fast`

Inspect the actual job steps and logs, not merely the PR's current head metadata. If the workflow still does not trigger, resolve the event/credential suppression and then obtain the fresh run.

Only after the latest-source compile and tests succeed and the source/evidence review is complete may P3 be marked accepted. Until then, keep PR #1 Open and Draft, keep production read-only, and do not begin P4.


## 8. CI revalidation addendum (2026-12-11)

### Re-read remote refs and PR

- Audit branch: `audit/phase-a2-1-panic-matrix-daa0be`
- PR #1 head SHA at revalidation start: `00e2a9c90f8ecf78053152c6021befcb565f215f`
- PR #1 base: `production/phase-a2-dual-guard`
- PR #1 state: Open / Draft / Unmerged; mergeable metadata: true.
- Production base SHA: `99a77ff7ed72f7fd99a59975e71928618e07f25b`
- Frozen production baseline remains `4204b9fd60f29e57ce923616be6265fe9e7fa899`.

The PR head has advanced beyond the P3 teardown commit because the P3 audit report itself was committed at `00e2a9c90f8ecf78053152c6021befcb565f215f`. Therefore validation must be associated with the current PR head (or a later audit-only commit containing the same reviewed P3 source), not merely the earlier teardown SHA.

### Fresh API evidence

Fresh GitHub API lookups for `00e2a9c90f8ecf78053152c6021befcb565f215f` returned:
- Push workflow runs: none.
- Pull-request workflow runs: none.
- Combined commit statuses: none.

The same fresh lookups for teardown SHA `6515627899c08e5f76bac408808ae6b3f5222681` returned no push runs and no combined statuses. Thus no evidence has appeared that the latest P3 source was compiled or tested.

### Trigger configuration cross-check

The workflow file on the production base branch, `.github/workflows/phase-a2-production.yml`, has:
- `push.branches: production/phase-a2-dual-guard`
- `pull_request.branches: production/phase-a2-dual-guard`
- no `paths` / `paths-ignore` filter.

PR #1 targets exactly `production/phase-a2-dual-guard`. Its target-branch filter therefore matches, and the Rust workflow has no path filter that could exclude the P3 source. The audit-branch copy additionally lists the audit branch under push and pull_request branch filters. Release-checks and Integration checks are separate workflows and do not substitute for the dedicated Rust validation job.

The repository metadata reports default branch `main`; the dedicated Rust workflow file was not found at `.github/workflows/phase-a2-production.yml` on `main`. The production-base copy does exist. This is recorded as a repository workflow-layout fact, not asserted as the proven cause of the missing pull-request run.

### Credential/event suppression hypothesis — not proven

GitHub's documented Actions behavior states that events generated by a workflow using the repository's `GITHUB_TOKEN` generally do not trigger new workflow runs; `pull_request` opened/synchronize/reopened events generated with that token may instead create runs requiring approval. The GitHub commit metadata identifies the commit author/committer account but does not expose the credential used to create or push the commit. The current API evidence therefore cannot identify the credential class or prove that this is the exact cause.

The confirmed finding is narrower: branch/path filters match, but no run or status was created for the latest audit head. A fresh event from a credential permitted to trigger Actions, or a supported manual workflow dispatch, is required to distinguish token suppression from repository Actions policy / approval settings. The connected GitHub action surface used for this revalidation exposes run lookup and job-log retrieval but no workflow-dispatch action, so no manual dispatch is claimed.

### Updated disposition

- P3: NOT ACCEPTED.
- Latest-source `cargo check`: NOT VERIFIED.
- Latest-source `cargo test`: NOT VERIFIED.
- P4: MUST NOT START.
- Production branch: remain read-only.
- Frozen commit: unchanged.
- PR #1: remain Open / Draft / Unmerged.
- No old run is promoted to evidence for the latest P3 source.

The next required action is a user-originated push/synchronize event using a credential authorized to trigger Actions (or a manual dispatch performed through GitHub's supported UI/API). The resulting run must identify the exact latest audit head and its job must execute both commands listed in Section 7. Inspect the job steps and full logs before changing this disposition.



## 9. P3 teardown bounded-join hardening (2026-12-11)

### Source change

- Commit `132d152a38706bdb2d87ed22f0feae85120fd411` introduced bounded completion waits for the P3 teardown worker and waiter.
- Commit `6586d09618a15f0ec164fc5499b2f51655c9b0bd` corrected the completion channel's scope so it belongs to the P3 worker (not the preceding P2 test helper).
- Changed file: `inference/seismic/backends/cuda/src/direct.rs` only.
- The change is confined to the test-only `P3TestTeardown` harness; production permit ownership and production `Drop` behavior are unchanged.

### Failure-path behavior after the change

1. The P3 worker sends a completion signal only after its panic is caught and the worker wrapper reaches its terminal point.
2. Teardown waits at most two seconds for that signal before joining the worker. If the signal does not arrive, it drops the `JoinHandle` (detaches the thread) and reports cleanup failure instead of blocking forever.
3. The deliberately retained test permit is retired only after the worker has completed successfully.
4. The waiter is joined only after its acquired/completion signal arrives. If permit retirement fails or the waiter does not complete within two seconds, teardown drops the handle and reports failure rather than performing an unbounded join.
5. `Drop` remains best-effort and does not panic during an existing unwind.

This prevents an unbounded `JoinHandle::join()` from hanging the test process. In the exceptional timeout case, a detached thread may remain alive until process exit; this is an explicit bounded-failure tradeoff, not proof that every possible failure can be synchronously reclaimed.

### CI state for the corrected source

Latest reviewed source commit at this addendum: `6586d09618a15f0ec164fc5499b2f51655c9b0bd`.

Fresh GitHub lookups for this exact SHA returned:
- Push workflow runs: none.
- Pull-request workflow runs: none.
- Combined commit statuses: none.

Therefore the bounded-join correction is source-reviewed but **not compiled or executed by CI**. It must not be described as test-passing.

### CI trigger investigation — refined finding

Rechecked facts:
- PR #1 is same-repository, Open / Draft / Unmerged, and reports mergeable.
- Its base is `production/phase-a2-dual-guard`.
- The workflow file exists on that base branch, listens to `pull_request` targeting that base, and has no path filter excluding the changed CUDA source.
- The repository default branch is `main`; the dedicated Phase A-2 workflow file is absent there. This fact alone does **not** explain the missing `pull_request` run: GitHub's event reference describes the `pull_request` trigger separately and does not impose the default-branch-only note that applies to selected event types such as `workflow_dispatch`.
- PR #1's mergeable metadata means a merge-conflict suppression is not indicated.
- The audit branch is in the same repository, so fork-PR first-time-contributor approval is not the explanation.

GitHub documents that PR events created or updated by a workflow using `GITHUB_TOKEN` can require approval, while most other events generated by that token do not create workflow runs. This makes token/event suppression a plausible explanation for the observed no-run pattern, but commit author/committer metadata does not reveal the credential used for the write. The connected GitHub interface does not expose webhook delivery payloads, Actions approval state, repository Actions policy, or a workflow-dispatch operation. Consequently the exact trigger root cause remains **unproven**.

Required external evidence to close this issue: inspect the PR's Actions page / pending approval state and the event's pusher/credential provenance, or create a fresh PR synchronize event using an authorized user/App credential known to trigger Actions. Do not change PR #1 from Draft and do not merge it merely to provoke CI.

### Updated disposition

- Teardown bounded-join source hardening: implemented; CI unverified.
- CI trigger root cause: narrowed; exact credential/policy cause unproven.
- Latest-source compile: NOT VERIFIED.
- Latest-source tests: NOT VERIFIED.
- P3: NOT ACCEPTED.
- P4: PROHIBITED.
- Production branch: read-only.
- Frozen production commit: unchanged.
- PR #1: keep Open / Draft / Unmerged.



## 10. CI trigger cross-check and source-comment correction (2026-12-11)

### Current PR / workflow metadata

- Current PR #1 head before this report update: `03b95789c303a756a35c0ad53f5e642830b43611`.
- PR remains Open / Draft / Unmerged and targets `production/phase-a2-dual-guard`.
- A fresh PR metadata read reports `mergeable: true`; a preceding read briefly returned false, but the subsequent diff/metadata read returned true. Therefore a merge conflict is not supported as the cause of the missing run.
- GitHub's workflow endpoint identifies workflow ID `447784143`, name `Phase A-2 production Rust validation`, state `active`. A disabled workflow is therefore not supported by the available metadata.
- The workflow file on the PR base branch contains the matching `pull_request` base-branch filter and no path filter.
- The workflow-run lookup and combined-status lookup for the source correction commit `03b95789c303a756a35c0ad53f5e642830b43611` returned no PR runs, no push runs, and no statuses.

### Root-cause status

The following candidate explanations are now ruled out or materially weakened by evidence:
- Ordinary base-branch filter mismatch: ruled out by the actual PR base and workflow configuration.
- Path filtering: ruled out; the workflow has no `paths` / `paths-ignore`.
- Workflow disabled: ruled out by workflow state `active`.
- PR merge conflict: not supported; latest PR metadata reports mergeable true.
- Fork-only first-time approval: ruled out; PR head and base are in the same repository.

GitHub's official `pull_request` event documentation says events created/updated by a workflow using `GITHUB_TOKEN` can require approval; other events generated by that token generally do not create runs (except `workflow_dispatch` and `repository_dispatch`). This is a concrete, documented mechanism consistent with event suppression, but it is not proof that the GitHub write used that credential. The available commit metadata does not identify the credential or pusher. No webhook-delivery or repository Actions-approval evidence is exposed through the connected interface.

Accordingly, the true cause is narrowed to the event-generation / credential / approval path, but **not yet proven**. The next decisive evidence must come from the PR Actions page's pending-approval state or the actual event/pusher credential provenance. Do not change PR draft state or merge it to force a run.

### Bounded teardown comment

Commit `03b95789c303a756a35c0ad53f5e642830b43611` updates the P3 teardown comment to accurately describe bounded joins and detach-on-timeout behavior. No production code changed.

### Gate

Latest reviewed source HEAD: `03b95789c303a756a35c0ad53f5e642830b43611` (followed by this report-only commit). Exact-head CI remains mandatory. P3 remains NOT ACCEPTED and P4 remains PROHIBITED until fresh compile and test evidence is obtained for the final audit HEAD.


## 11. Latest-head revalidation and Run #54 exit-128 classification (2026-12-11)

### Re-read refs and PR

- PR #1: Open / Draft / Unmerged; base `production/phase-a2-dual-guard`; head `audit/phase-a2-1-panic-matrix-daa0be`.
- PR head at this revalidation: `a7d197e40d4a1915c73af4321d43359c27144eab`.
- Production base SHA: `99a77ff7ed72f7fd99a59975e71928618e07f25b`.
- Frozen production baseline: `4204b9fd60f29e57ce923616be6265fe9e7fa899`.
- A direct compare from frozen baseline to production HEAD reports exactly one commit ahead, zero behind, and the sole changed file is `inference/seismic/backends/cuda/src/direct.rs`. No production ref was updated.

### Run #54 exit code 128: confirmed cleanup-stage warning

The fetched Run #54 job log identifies the Git exit code 128 during the post-job cleanup of `actions/checkout`, after the production compile and test steps had completed:

```text
git submodule foreach ... core.sshCommand ...
fatal: No url found for submodule path 'inference/native/llama-cpp-rs' in .gitmodules
The process '/usr/bin/git' failed with exit code 128
```

The same job reports conclusion `success`; its patch-whitespace, compile, and test steps all completed successfully. The test log includes `380 passed; 0 failed; 13 ignored` for one test binary and the compile-fail test also passed. Therefore the exit 128 is classified as a checkout post-job submodule-cleanup/configuration warning, not as a failed Rust compile or test command. This does not upgrade Run #54 into evidence for the current P3 HEAD: its tested SHA remains the historical `520e4ce9d6683fe272e06763fef87238a73ee920`, predating the P3 waiter and teardown changes.

### Latest HEAD CI evidence

Fresh lookups for exact PR head `a7d197e40d4a1915c73af4321d43359c27144eab` returned:
- Push workflow runs: none.
- Pull-request workflow runs: none.
- Combined commit statuses: none.

The production-base workflow file has a matching `pull_request` base-branch filter and no path filter excluding the CUDA source. The PR remains same-repository and mergeable. The available GitHub connector exposes workflow-run lookup and job-log retrieval but no workflow-dispatch action; no authorized push/synchronize event can be generated from this session. The precise event credential/approval cause remains unproven. This limitation is recorded rather than claiming a run was triggered.

### P3 source / teardown inspection

The audit-branch source contains the real waiter test and `P3TestTeardown` failure-path owner. The waiter enters the `changing_memory_for_test()` path and the test waits for the production MemoryGate waiter counter before releasing the worker. Teardown releases the worker rendezvous, waits a bounded two seconds for worker completion before joining, retires the deliberately retained test permit only after worker completion, and waits for the waiter completion signal before joining. On timeout it detaches the affected thread and returns cleanup failure rather than hanging indefinitely; `Drop` is best-effort and does not panic during an existing unwind. These are source-inspection findings only: because no workflow run exists for the latest audit HEAD, the updated P3 tests remain uncompiled and unexecuted by CI.

### Updated disposition

- Run #54: Rust compile/test steps passed on historical SHA; exit 128 came from post-checkout submodule cleanup.
- Latest P3 HEAD compile: NOT VERIFIED.
- Latest P3 HEAD tests: NOT VERIFIED.
- P3: NOT ACCEPTED.
- P4: PROHIBITED.
- Production branch: READ-ONLY.
- Frozen production commit: UNCHANGED.
- PR #1: KEEP OPEN / DRAFT / UNMERGED.

The next gate remains a real, authorized Actions-triggering event for the reviewed P3 source, followed by inspection of the exact-head job steps and logs for both required Rust commands. Do not treat Run #54 as current evidence.
