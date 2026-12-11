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
