# Phase A-2.1 — Resource Lifecycle Interleaving & Exception-Safety Audit

## Status

- Phase: **A-2.1 — audit plan / source-mapping in progress**
- Production repository: `czp3200-code/magnitude`
- Frozen production branch: `production/phase-a2-dual-guard`
- Frozen production HEAD: `99a77ff7ed72f7fd99a59975e71928618e07f25b`
- Upstream baseline: `d55e0b301857fac8f44dfac7db367a4d32c02b81`
- Production CI: Run #12, `48475534100`, conclusion **success**
- Audit branch: `audit/phase-a2-1-resource-lifecycle`
- Audit branch was created directly from the frozen production HEAD above.

This phase does not move, amend, reset, or otherwise modify the production branch. No merge or completion claim is authorized by this plan.

## Objective

Establish evidence for resource ownership and lifecycle correctness across unwind, reservation rollback, concurrent eviction, deferred destruction, host-gated flights, and cross-pool interleavings. A green production CI is necessary baseline evidence, not a proof of these properties.

## Non-negotiable invariants

1. **No premature destruction:** a graph, event, stream, backing allocation, or host-visible record cannot be destroyed while any launch, reservation, host gate, or completion path can still access it.
2. **Exactly-once terminalization:** every acquired permit/reservation and every deferred-destroy item reaches one terminal outcome; no double release, duplicate destruction, or permanently stranded pending state.
3. **Rollback is complete:** panic/unwind and all early-return paths restore or quarantine every resource acquired before the failure, including partially acquired multi-resource reservations.
4. **Unknown submission is conservative:** once device submission may have occurred, lack of a successful completion fence must not be treated as proof that work was not issued.
5. **Cross-pool ordering is deadlock-safe:** GraphPool and EventPool lock/ownership transitions have a documented order; no cycle, lost wakeup, or indefinite wait is permitted.
6. **No accounting drift:** live, held, pending-drop, deferred-destroy, and quarantined counts/bytes reconcile after every test reaches quiescence.
7. **Tests preserve production semantics:** no weakened assertions, skipped failure cases, test-only behavior that masks production behavior, or relaxed CI criteria.

## Workstream order and acceptance criteria

### A2.1-01 — WholeStep dual-Guard Panic / Unwind injection

Inject panics at each meaningful boundary, not only at the outer call:
- after the first guard is acquired;
- after the second guard is acquired;
- after reservation/permit acquisition but before submission;
- during the submission transition where the outcome may be unknown;
- after a launch may have been issued but before its completion fence is safely recorded;
- during cleanup / terminalization.

For each injection point, assert:
- both guards are dropped or transferred to quarantine exactly once;
- no resource is returned to a reusable pool while device use may remain in flight;
- unwind does not strand counters, waiters, or reservations;
- a subsequent valid operation either succeeds safely or receives a deterministic refusal;
- panic propagation behavior is explicit (caught only by the test harness where appropriate).

Use `catch_unwind(AssertUnwindSafe(...))` only as an injection harness; do not use it to conceal a production panic or convert an unsafe state into success. Where the production build uses `panic=abort`, separately document that unwind injection validates Rust unwind builds and does not claim abort recovery.

### A2.1-02 — WholeStepLaunchPermit × GraphHold Reservation closure

Model the complete acquisition-to-terminal path:
- GraphHold reservation acquired;
- WholeStepLaunchPermit acquired;
- pre-submit cancellation / error;
- submission definitely not issued;
- submission outcome unknown;
- issued and completion-fenced;
- issued but fence/event creation or observation fails;
- normal completion and drop.

Assert every state has exactly one legal terminal transition. Check reverse-order rollback for partial acquisition and ensure a permit cannot outlive the reservation it protects. Verify that a successful permit terminalization cannot leave a GraphHold reservation leaked, and a reservation cannot be released while a permit still authorizes launch/use.

### A2.1-03 — GraphPool pending_drop with multiple Graphs

Exercise at least two distinct graphs under simultaneous eviction pressure:
- graph A and graph B independently become eviction candidates;
- one graph remains in flight while another becomes idle;
- repeated eviction requests race with completion;
- pending-drop entries are revisited while another graph is inserted/reused;
- cancellation, allocation failure, and pool shutdown occur during pending eviction.

Assert graph identity is preserved (no index/key aliasing), each graph is destroyed at most once, in-flight graphs remain retained, pending entries are neither lost nor duplicated, and all pending state drains after the final fence.

### A2.1-04 — EventPool deferred_destroy × Host-Gated Flight

Race deferred event destruction against:
- a host reader waiting for a gate;
- a flight holding the gate;
- completion notification;
- event query / synchronization failure;
- event-pool reuse and teardown.

Assert an event cannot be recycled or destroyed while any host-gated flight can observe/use it. Verify wakeups under success and failure, poison recovery policy, and no lost notification. Explicitly test event identity/generation to prevent ABA-style reuse.

### A2.1-05 — GraphPool × EventPool interleaving stress

Build deterministic barrier-controlled schedules first, then bounded randomized stress:
- graph acquire → event acquire → submit → completion;
- graph eviction request concurrent with event deferred destruction;
- host gate held while graph becomes an eviction candidate;
- event failure while graph is pending-drop;
- teardown racing with outstanding flights;
- multiple graphs and events with mixed completion order.

Use barriers/channels and bounded timeouts for deterministic reproduction. Stress runs must report seed, iteration, graph/event identities, and final accounting. A timeout is a failure, not a skipped test.

## Evidence required per workstream

For each case retain:
- exact source locations and ownership/lock graph;
- state-transition table;
- deterministic test name and injection point;
- expected versus observed resource counters;
- test output and failure reproduction seed;
- explanation of why the assertion would fail for the unsafe implementation;
- production-equivalent regression coverage.

## Exit gates

Phase A-2.1 cannot be marked complete until:
- all five workstreams have source-backed ownership traces;
- all deterministic failure-injection tests pass;
- stress tests complete without timeout, leak, double-drop, premature reuse, or accounting drift;
- the full production crate test suite passes unchanged;
- CI is green on the audit branch;
- any discovered defect is fixed in a separate, reviewable audit commit and covered by a regression test;
- the production branch remains unchanged until an explicit later decision.

## Current evidence boundary

Run #12 proves the production workflow's compile and crate-test steps passed at the frozen HEAD. It does **not** yet prove the five workstreams above. This document is a plan and evidence ledger, not a claim that those tests have already been implemented or executed.

## Initial source-mapping checklist

- [ ] Locate the concrete WholeStep dual-Guard implementation and all acquisition/drop paths.
- [ ] Locate WholeStepLaunchPermit state transitions and GraphHold reservation owner.
- [ ] Locate GraphPool pending-drop data structure and eviction/drain loop.
- [ ] Locate EventPool deferred-destroy queue and Host-Gated Flight synchronization.
- [ ] Draw the cross-pool lock order and identify all callbacks/wakeups under locks.
- [ ] Map each proposed injection point to a production-equivalent test seam.
