# CLAUDE.md

## Solo-maintainer operating model

Plan maintainer-owned work for a single human operator unless the repository owner explicitly delegates a specific task. This does not change the contribution policy or any existing contributor's agreed scope. Do not assume a team, backup, contractor or other third party, or ask the owner to reconfirm that default.

Agents can still do authorized work. Do not involve third parties without explicit direction. If a requirement cannot be met by one person, state the constraint and propose a feasible alternative. This does not change existing access, review, merge, or deployment approvals.

## What this is

Ruby PORO DAG library targeting Roadmap v3.4. The kernel is the deterministic
runtime sketched in `Ruby DAG Project Roadmap v3.4.md`: an immutable workflow
definition runs through `DAG::Runner` against injected ports for storage,
event bus, clock, ids, fingerprint, and serialization. Zero runtime
dependencies; Ruby 3.4+.

## Source of truth

Two normative documents live in the repo root. See `ROADMAP.md` for the
full hierarchy.

**`Ruby DAG Project Roadmap v3.4.md`** is the contract source for kernel
architecture: the 4 pillars (§2), frozen decisions (§3), public contract
(§7), per-phase Output file obbligatori and DoD (§5–§6), anti-patterns
(§9), and the appendices (immutability, tagged types, ports, default
adapters, cops, test scenarios, public adapter signatures).

**`Delphi Ruby DAG Execution Plan.md` (v2.1-final)** is the contract
source for the effects work and the consumer boundary: effect-aware
semantics (§2–§3), the upstream PR sequence PR 0–PR 5 (§4), the SQLite
adapter shape (§5), the dispatcher / handler split (§6), and the
pinning rule (§4 PR 5).

Where the two documents touch the same topic, the execution plan v2.1
supersedes the v3.4 roadmap. The most visible difference is naming: the
consumer host is `Delphi` (project name) in repo `nexus`, branch
`delphi-v1`. The older `delphic` / `Delphic::Adapters::Sqlite` naming in
the v3.4 roadmap is retained there as historical context; new code, doc
edits, and configuration must use `Delphi` / `nexus` per execution-plan
§0 directive 1.

Hard rules:

- **Storage port shape (Appendix C / I) is canonical.** Any deviation is a
  documented extension with explicit justification — see "Port extensions"
  below.
- **Anti-patterns in §9.1 do not pass review.** No `Thread`/`Ractor`/
  `Mutex`/`Queue` anywhere (carve-out below); no `Process.fork`/`spawn`/
  `system` in `lib/dag/**`; no `attr_accessor` in `lib/dag/**`; no
  in-place mutation in pure-kernel files; no non-stdlib `require` at
  runtime; no AI/LLM terms in the kernel; no budget/approval inside
  `Runner`; no default-singleton injected dependencies on `Runner.new`
  (all 7 keyword args are required).
- **Single V1.3 carve-out.** `lib/dag/effects/dispatcher.rb` is the one
  file in `lib/dag/**` allowed to use the concurrency primitives needed
  to implement bounded parallel dispatch within a `Dispatcher#tick`:
  `Thread.new` and `Queue` (cop `Dag/NoThreadOrRactor`) for the worker
  pool — `Thread.start` and `Thread.fork` stay banned even here —
  plus `<<`, `pop`, and `[]=` mutating ops (cop
  `Dag/NoInPlaceMutation`) for queue feed, worker drain, and
  slot-indexed result writes. Both cops encode the same
  `dispatcher_relaxed_file?` carve-out. `Mutex`, `Monitor`,
  `SizedQueue`, `ConditionVariable`, `Fiber`,
  `Process.fork`/`spawn`/`daemon`, `Ractor`, and the other mutating
  ops (`merge!`, `update`, `delete`, `clear`, `shift`, `push`) remain
  banned even in this file. Every other file in `lib/dag/**` —
  including `Runner`, `Memory::Storage`, and the rest of
  `lib/dag/effects/**` — stays single-thread and pure-value.
- **Frozen decisions (§3) are not negotiable.** Ruby ≥ 3.4. Zero runtime
  deps. Test framework Minitest. Memory adapters single-process. SQLite
  for durable concurrency in S0. No Ractor anywhere.
- **Phase scope is enforced.** R1 must not implement R2/R3 features.
  Output files in §5 must exist by phase close, even as motivated stubs.
- When the implementation needs something the documented contract does not
  provide, prefer adding a documented port extension over silent drift.
  Justify the extension with a roadmap-level concern (DoD requirement,
  pillar invariant) and update CONTRACT.md.

## Code style and DRY discipline

Prefer small, explicit shared helpers for repeated boundary code instead of
copying the same validation, defensive-copy, or normalization logic across
value objects and adapters.

- Reuse `DAG::Validation` for primitive, instance, optional instance, enum,
  dependency, and collection-shape checks. Add a narrowly named helper there
  when the same validation shape appears in multiple files.
- Reuse `DAG.frozen_copy` at object boundaries instead of spelling
  `DAG.deep_freeze(DAG.deep_dup(...))` or `DAG.deep_freeze(array.dup)` inline.
- Keep public error messages stable. When tests or docs rely on wording, pass
  an explicit `message:` to the validation helper rather than changing the
  observed contract.
- Do not make DRYness abstract or magical. Avoid `method_missing`, broad
  metaprogramming, or generic "validate schema" layers in the kernel unless
  they remove substantial duplication without hiding control flow.
- One-off domain invariants should stay local when local code is clearer than
  a helper. DRY is a maintainability rule, not permission to erase intent.

## Port extensions

The original roadmap port (Appendix C) listed 15 methods. The current
effect-aware shape is split in two modules: `Ports::Storage` (workflow
rows, revisions, node states, attempts, event log) and
`Ports::EffectLedger` (effect listing, claim, mark, renew, release,
complete), with `Ports::Storage` including the ledger so existing
adapters are unchanged. The Dispatcher depends only on the ledger
subset plus `append_event`. Two methods ship port-level defaults:
`complete_effect_succeeded`/`complete_effect_failed` (composed
mark+release; not crash-atomic — durable adapters override atomically)
and `list_committed_results_for_predecessors` (composed
`load_node_states`+`list_attempts` via `DAG::AttemptOrder`; raises
`StaleStateError` on a committed predecessor with no committed attempt,
because the default cannot see carry-forward projections). There is no
reflection-based capability detection: extension behavior lives in
overridable defaults, and `thread_safe_for_dispatch?` is a documented
port method defaulting to `false`.

Documented extensions beyond the canonical roadmap list:
`append_revision_if_workflow_state` (workflow-state guard + revision
CAS in one boundary, used by `MutationService`),
`claim_ready_effects(only_workflow_id:)` (V1.4 per-workflow dispatch,
forwarded by `Dispatcher#tick(only_workflow_id:)`), and the ones
detailed below. Implementing R1's
`Runner#retry_workflow` per its DoD requires one operation that cannot be
expressed via the original primitives:

- **`prepare_workflow_retry(id:, from: :failed, to: :pending, event: nil)`**
  — atomically (a) verifies the workflow is still in `from`, (b) verifies
  `workflow_retry_count < max_workflow_retries`, (c) finds nodes in state
  `:failed` for the workflow's current revision, (d) marks each
  corresponding `:failed` attempt as `:aborted` so `count_attempts`
  excludes them and the per-node attempt budget restarts, (e) transitions
  those nodes back to `:pending`, (f) increments the workflow's retry-count
  tracking, (g) transitions the workflow row to `to`, and (h) optionally
  appends `event` in the same storage step. Returns
  `{id:, state:, reset: [node_id, ...], workflow_retry_count:, event:}`.

This is justified by R1 DoD line 586 which mandates
`Runner#retry_workflow` resets `:failed` nodes and "ricrea attempt nuovi";
with only the original primitives the budget restart and stale-read-safe
workflow retry budget check are not achievable.

A second extension widens an existing canonical method:

- **`transition_workflow_state(id:, from:, to:, event: nil)`** — the
  roadmap signature is `(id:, from:, to:)` (Appendix C/I, line 2609). The
  optional `event:` kwarg is added so a workflow-level state transition
  can durably append the corresponding terminal event in the same atomic
  step. When `event:` is `nil` the behavior is identical to the canonical
  signature; the return value becomes `{id:, state:, event: stamped_or_nil}`.

  This is justified by R2's crash-resume durability invariant. Without the
  extension, `Runner#transition_and_emit_terminal` had to make two
  separate storage calls (`transition_workflow_state` then `append_event`),
  and a crash between them durably leaves the workflow row in a terminal
  state (`:completed` / `:failed` / `:waiting` / `:paused`) with no
  matching terminal event — a state from which `Runner#resume` cannot
  recover (`acquire_running` rejects terminal states). The same pattern
  already exists on `commit_attempt(event:)` and `append_revision(event:)`;
  this brings workflow-level transitions in line with attempt-level and
  revision-level ones.

R2 also clarifies the existing `abort_running_attempts(workflow_id:)` port
method: adapters must mark in-flight attempts as `:aborted` and reset
matching current-revision nodes still in `:running` back to `:pending`.
This is not a new method, but it is required so `Runner#resume` can
recompute eligibility after a process crash.

Effect PR2 adds the durable abstract effect ledger needed by Delphi without
putting concrete external systems in `ruby-dag`:

- **`commit_attempt(attempt_id:, result:, node_state:, event:, effects: [])`**
  widens the existing attempt atomic boundary. `effects` is an Array of
  `DAG::Effects::PreparedIntent`; adapters must commit attempt result,
  attempt state, node state, event, effect records, and attempt-effect links in
  one logical transaction. The default `[]` preserves all existing call sites.
- **`list_effects_for_node(workflow_id:, revision:, node_id:)`** and
  **`list_effects_for_attempt(attempt_id:)`** expose immutable
  `DAG::Effects::Record` snapshots linked through storage-owned
  attempt-effect links.
- **`claim_ready_effects(limit:, owner_id:, lease_ms:, now_ms:)`** atomically
  claims `:reserved`, due `:failed_retriable`, or expired `:dispatching`
  effects and assigns a lease.
- **`mark_effect_succeeded(effect_id:, owner_id:, result:, external_ref:,
  now_ms:)`** and **`mark_effect_failed(effect_id:, owner_id:, error:,
  retriable:, not_before_ms:, now_ms:)`** require the current non-expired
  lease owner, otherwise `DAG::Effects::StaleLeaseError`.
- **`release_nodes_satisfied_by_effect(effect_id:, now_ms:)`** resets a linked
  waiting node to `:pending` only when every blocking effect linked to that
  waiting attempt is terminal.

This is justified by the effect safety invariant from the Delphi execution
plan: `ruby-dag` must durably reserve abstract effect intents and enforce
idempotency on `(type, key)` plus `payload_fingerprint`, while concrete
handlers and exactly-once external-system guarantees remain in consumers.

V1.2 adds cooperative lease renewal so the dispatcher's default `lease_ms`
no longer has to absorb worst-case handler runtime:

- **`renew_effect_lease(effect_id:, owner_id:, until_ms:, now_ms:)`**
  applies the same lease CAS as `mark_effect_*` (status `:dispatching`,
  owner match, non-expired lease) and updates `lease_until_ms` plus
  `updated_at_ms` atomically. Renewal is monotonic: `until_ms` must exceed
  `now_ms` and must not shrink the existing `lease_until_ms`
  (`ArgumentError` otherwise). `until_ms == lease_until_ms` is a no-op
  success. A stale, foreign, or non-`:dispatching` lease raises
  `DAG::Effects::StaleLeaseError`.

This is justified by the effect safety invariant: without renewal,
admission control (worker-death detection) and handler execution time are
conflated into the same `lease_ms` knob, so consumers either accept retry
storms on legitimately long handlers or pay a longer worker-death MTTR.
The dispatcher does not yet emit a durable event when it observes a stale
lease; that diagnostic and the consumer-side heartbeat helper remain
out-of-scope for V1.2 and require their own design pass.

Effect PR4 adds the abstract dispatcher boundary on top of those storage
methods:

- **`DAG::Effects::Dispatcher#tick(limit:, only_workflow_id: nil)`** claims
  ready records, calls the handler registered for each effect type, completes
  each effect through the canonical `complete_effect_*` storage methods
  (which release waiting nodes when the effect is terminal), and returns an
  immutable `DAG::Effects::DispatchReport`.
- Handlers implement **`#call(DAG::Effects::Record) ->
  DAG::Effects::HandlerResult`**. Handler exceptions and invalid return values
  become retriable failures; unknown effect types default to terminal failure
  unless `unknown_handler_policy: :raise` is selected.
- When a dispatch worker raises an unexpected exception (storage failure,
  or unknown type under `:raise`), `tick` raises
  `DAG::Effects::DispatchAbortedError` after all workers have joined; the
  error carries the partial `DispatchReport` via `#report` and the original
  exception via `#cause`. Non-`StandardError` exceptions propagate
  unwrapped.
- When the dispatcher catches `DAG::Effects::StaleLeaseError` after a
  handler returns (the handler ran longer than `lease_ms`, so the mark
  cannot be applied), it appends a durable
  `:effect_dispatch_stale_lease` event via `storage.append_event` before
  recording the error in `DispatchReport#errors`. This makes the failure
  mode visible in the workflow event log instead of only in the in-memory
  `DispatchReport`.

This keeps concrete external integrations in Delphi while `ruby-dag` supplies
the lease-aware, deterministic coordination contract.

All other R1/R2/R3 work uses the documented methods.

## Commands

```bash
bundle exec rake          # test + standardrb (the actual gate)
bundle exec rake test     # tests only
bundle exec rubocop       # custom DAG cops (NoThreadOrRactor, NoMutableAccessors,
                          # NoInPlaceMutation, NoExternalRequires)
```

## Architecture

Two layers, in order of dependency:

- **Graph** (`lib/dag/graph.rb`) — pure DAG. Nodes are Symbols, edges are
  `Edge = Data.define(:from, :to, :metadata)`. Acyclicity is enforced on every
  `add_edge` via an O(V+E) reachability walk. `each_node` and `each_edge` are
  the ONLY iteration entry points (no `Enumerable` mixin). Frozen graphs
  eagerly cache layers, sort, roots, leaves, and edges. Topological sort is
  deterministic with `id.to_s` ASCII tie-break at every Kahn frontier.
  R1-specific helpers: `descendants_of`, `exclusive_descendants_of`,
  `shared_descendants_of`, `topological_order`, canonical sorted `to_h`.
- **Kernel runtime** (R1) — built on top of Graph, ports, and tagged types:
  - `DAG::Workflow::Definition` — immutable, chainable. `add_node(id, type:,
    config: {})` and `add_edge(from, to, **meta)` return new frozen instances.
    `revision` starts at 1; `fingerprint(via: port)` defers to
    `Ports::Fingerprint`.
  - `DAG::PlanVersion` — immutable `{workflow_id, revision}` coordinate.
    Runner evaluates one plan version at a time. When mutation carries a
    preserved node forward as `:committed`, storage must materialize an
    explicit committed-result projection for the new revision; do not
    synthesize attempts or look up arbitrary older revision attempts at run
    time.
  - `DAG::ExecutionContext` — deep-frozen copy-on-write hash wrapper.
    `merge` returns a new context; `to_h` returns a fresh deep-dup.
  - `DAG::Step::Base` + `DAG::StepProtocol` — steps return
    `Success | Waiting | Failure`. Subclasses freeze themselves at
    construction.
  - `DAG::StepTypeRegistry` — `register(name:, klass:, fingerprint_payload:,
    config: {})`. Re-registering the same name with a different payload
    raises `FingerprintMismatchError`. `freeze!` after registration is
    complete; lookup of an unknown type raises `UnknownStepTypeError`.
  - Built-ins: `DAG::BuiltinSteps::{Noop, Passthrough}`. `:branch` is
    deferred to a later phase.
  - `DAG::Runner` — frozen kernel. `#call(workflow_id)` runs the layered
    algorithm; `#retry_workflow(workflow_id)` delegates the failed-to-pending
    retry boundary to storage, then calls the workflow again. The storage
    port enforces `max_workflow_retries` and raises
    `WorkflowRetryExhaustedError` when the budget is spent. The Runner also
    prepares effect intents returned by `Success` / `Waiting`, computes their
    payload fingerprints via the injected fingerprint port, and passes
    `PreparedIntent` values to storage inside `commit_attempt`.

## Key files

```
lib/dag.rb                                # require entry point (no I/O)
lib/dag/version.rb                        # DAG::VERSION
lib/dag/errors.rb                         # Exception hierarchy (DAG::Error base)
lib/dag/edge.rb                           # Edge = Data.define(:from, :to, :metadata)
lib/dag/graph.rb                          # Graph class
lib/dag/graph/builder.rb                  # Builder.build { |b| ... } -> frozen Graph
lib/dag/graph/validator.rb                # Structural validation -> Validator::Report
lib/dag/result.rb                         # DAG::Result marker + Result.try / exception_failure / from_h
lib/dag/validation.rb                     # shared primitive/instance/enum validation helpers
lib/dag/attempt_order.rb                  # canonical committed-attempt ordering (better?/key)
lib/dag/event_publishing.rb               # best-effort EventBus publish (swallow-all)
lib/dag/snapshot.rb                       # indifferent-key fetch for from_h deserialization
lib/dag/plan_version.rb                   # PlanVersion[workflow_id:, revision:]
lib/dag/success.rb                        # Success(value:, context_patch:, proposed_mutations:, proposed_effects:, metadata:)
lib/dag/failure.rb                        # Failure(error:, retriable:, metadata:)
lib/dag/types.rb                          # Loads tagged types
lib/dag/step_input.rb                     # StepInput[context:, node_id:, attempt_number:, metadata:]
lib/dag/waiting.rb                        # Waiting[reason:, resume_token:, not_before_ms:, proposed_effects:, metadata:]
lib/dag/proposed_mutation.rb              # ProposedMutation[kind:, target_node_id:, replacement_graph:, ...]
lib/dag/replacement_graph.rb              # ReplacementGraph[graph:, entry_node_ids:, exit_node_ids:]
lib/dag/runtime_profile.rb                # RuntimeProfile[durability:, max_attempts_per_node:, max_workflow_retries:, event_bus_kind:, metadata:]
lib/dag/run_result.rb                     # RunResult(state:, last_event_seq:, outcome:, metadata:)
lib/dag/event.rb                          # Event[seq:, type:, workflow_id:, revision:, ...]; TYPES is closed
lib/dag/effects.rb                        # DAG::Effects namespace, status sets, helpers
lib/dag/effects/intent.rb                 # abstract effect intent
lib/dag/effects/prepared_intent.rb        # kernel-enriched effect intent for storage commit
lib/dag/effects/record.rb                 # durable effect snapshot
lib/dag/effects/handler_result.rb         # abstract dispatcher handler result
lib/dag/effects/dispatch_report.rb        # immutable dispatcher tick report
lib/dag/effects/dispatcher.rb             # abstract effect dispatcher
lib/dag/effects/dispatch_aborted_error.rb # tick abort error carrying the partial report
lib/dag/effects/await.rb                  # monadic Waiting/Failure/Success composition helper
lib/dag/immutability.rb                   # deep_freeze, deep_dup, json_safe!
lib/dag/ports/effect_ledger.rb            # Ports::EffectLedger (effect surface + complete_* defaults)
lib/dag/ports/storage.rb                  # Ports::Storage interface (includes EffectLedger)
lib/dag/ports/event_bus.rb                # Ports::EventBus interface
lib/dag/ports/fingerprint.rb              # Ports::Fingerprint interface
lib/dag/ports/clock.rb                    # Ports::Clock interface
lib/dag/ports/id_generator.rb             # Ports::IdGenerator interface
lib/dag/ports/serializer.rb               # Ports::Serializer interface
lib/dag/execution_context.rb              # DAG::ExecutionContext (deep-frozen CoW)
lib/dag/step_protocol.rb                  # DAG::StepProtocol.valid_result? (boundary type guard)
lib/dag/step/base.rb                      # DAG::Step::Base (freezes self + config)
lib/dag/step_type_registry.rb             # DAG::StepTypeRegistry
lib/dag/builtin_steps/noop.rb             # :noop -> Success(nil, {})
lib/dag/builtin_steps/passthrough.rb      # :passthrough -> Success(context, context)
lib/dag/workflow/definition.rb            # DAG::Workflow::Definition (immutable, chainable)
lib/dag/workflow/definition/builder.rb    # bulk builder (mutable until build; use for large graphs)
lib/dag/runner.rb                         # DAG::Runner kernel + private RunContext carrier
lib/dag/mutation_service.rb               # durable structural mutations (R3)
lib/dag/definition_editor.rb              # pure mutation planning -> PlanResult
lib/dag/plan_result.rb                    # mutation plan value
lib/dag/apply_result.rb                   # mutation apply receipt
lib/dag/diagnostics.rb                    # storage-derived diagnostics facade
lib/dag/node_diagnostic.rb                # immutable per-node diagnostic value
lib/dag/trace_record.rb                   # normalized event trace value
lib/dag/runtime_snapshot.rb               # public step-side runtime boundary
lib/dag/toolkit.rb                        # in-memory kit factory for examples/tests
lib/dag/testing/storage_contract.rb       # shareable storage adapter contract suite (+ storage_contract/)
lib/dag/adapters/stdlib/clock.rb          # wall + monotonic ms
lib/dag/adapters/stdlib/id_generator.rb   # SecureRandom.uuid
lib/dag/adapters/stdlib/fingerprint.rb    # JSON-canonical SHA256
lib/dag/adapters/stdlib/serializer.rb     # JSON wrapper enforcing json_safe!
lib/dag/adapters/null/event_bus.rb        # drops everything; optional logger
lib/dag/adapters/memory/event_bus.rb      # bounded ring buffer + subscribers
lib/dag/adapters/memory/storage.rb        # facade; deep-dup-freezes returns
lib/dag/adapters/memory/storage_state.rb  # mutable bookkeeping (only spot in lib/dag/** allowed to mutate)
lib/dag/adapters/memory/crashable_storage.rb # crash-injection test adapter
```

Tests live in `spec/r0/` (R0 invariants), `spec/r1/` (R1 DoD), `spec/r2/`
(R2 DoD), and `spec/r3/` (R3 mutations + hardening). Roadmap paths written
as `test/r*/...` map to this repo's `spec/r*/...` layout. Shared helpers
under `spec/support/` are auto-included into `Minitest::Test` by
`spec/test_helper.rb`. CI runs `bundle exec rake` with `COVERAGE=1`, which
enforces the SimpleCov gate (100% line / 90% branch) from
`spec/test_helper.rb`.

## Error hierarchy

All errors inherit from `DAG::Error < StandardError`:

- `CycleError` — adding edge would create a cycle (message names the
  offending edge)
- `DuplicateNodeError`, `UnknownNodeError`
- `ValidationError` (has `.errors` array), `SerializationError`
- `PortNotImplementedError`
- `StaleStateError`, `StaleRevisionError`, `ConcurrentMutationError`
- `FingerprintMismatchError`
- `UnknownStepTypeError`, `UnknownWorkflowError`
- `DuplicateWorkflowError`, `UnknownAttemptError`
- `WorkflowRetryExhaustedError`
- `DAG::Effects::IdempotencyConflictError`
- `DAG::Effects::StaleLeaseError`
- `DAG::Effects::UnknownEffectError`
- `DAG::Effects::UnknownHandlerError`
- `DAG::Effects::DispatchAbortedError` (carries `#report`, the partial
  `DispatchReport`; original exception on `#cause`)

Adding a duplicate edge is **not** an error — `add_edge` is idempotent.

## File-per-class convention

One class, module, or `Data.define` per file is the project default — it
makes navigation predictable: a name `Foo::Bar` lives at
`lib/dag/foo/bar.rb`, no exceptions to remember.

The single exception: **private internal data carriers stay inline in
their consumer's file.** A `Data.define` that exists only to suppress
parameter sprawl inside one other class, that is never imported
elsewhere, that has no validation logic, and that would be deleted if
its consumer were deleted, lives at the top of the consumer's file. The
test for inlining is: *"if I delete the consumer, does this carrier die
with it?"* If yes, inline. If no (it's reusable, public, validated,
exposed in `CONTRACT.md`), give it a file.

This keeps the convention's value (predictable navigation for the
public surface) without paying ceremony for private scaffolding.

## R1 conventions

- Tests use Minitest in `spec/`, named `*_test.rb`. Helpers in
  `spec/support/` are auto-included.
- All graph nodes are symbols internally (`.to_sym` on input).
- Step inputs flow through `DAG::StepInput[context: ec, node_id:,
  attempt_number:, metadata: {workflow_id:, revision:, effects:}]` where
  `ec` is an `ExecutionContext`. `input.context` is always an
  `ExecutionContext`. `metadata[:effects]` is a JSON-safe Hash keyed by
  effect `ref`, scoped to the current workflow revision and node. It excludes
  effect lease fields and storage timestamps.
- Effective context for a node = `initial_context` + each predecessor's
  committed-attempt `context_patch`, applied in `id.to_s` ASCII order
  over predecessors. Later predecessor wins on key collision. Bit-identical
  across runs (verified by 100-run fingerprint stability test).
- Steps return one of `Success | Waiting | Failure`. Anything else is
  caught at the Runner boundary as
  `Failure[error: {code: :step_bad_return, ...}, retriable: false]`.
- `StandardError` raised in `#call` is converted to
  `Failure[error: {code: :step_raised, message:, error_class:},
  retriable: false]` via `DAG::Result.exception_failure`. Rescued
  exceptions always travel under the `error_class:` key across the
  kernel. `NoMemoryError`, `SystemExit`, and `Interrupt` propagate.
- `count_attempts` excludes `:aborted` attempts.
  `Storage#prepare_workflow_retry` marks failed attempts as `:aborted` so
  the per-node attempt budget resets across workflow retries, and owns the
  atomic workflow retry-count guard.
- `Memory::Storage` is single-process only. The mutable bookkeeping lives
  in `DAG::Adapters::Memory::StorageState`, which is the ONLY spot under
  `lib/dag/**` allowed to mutate hashes in place. The
  `Dag/NoInPlaceMutation` cop scopes only the pure-kernel files
  (`event.rb`, `proposed_mutation.rb`, `replacement_graph.rb`,
  `run_result.rb`, `runtime_profile.rb`, `step_input.rb`, `types.rb`,
  `waiting.rb`) plus everything under `lib/dag/ports/`. Memory adapters
  and the immutability primitives are excluded.
- The Runner is frozen after `initialize` and never holds mutable state.
  All state lives behind the storage port.
- `Runner.new` requires every keyword argument (`storage:, event_bus:,
  registry:, clock:, id_generator:, fingerprint:, serializer:`); a
  missing or `nil` keyword raises `ArgumentError`.
- No `Thread`, `Mutex`, `Queue`, `Ractor`, `Monitor`, or `ConditionVariable`
  anywhere in `lib/dag/**`, with the single carve-out for `Thread` + `Queue`
  in `lib/dag/effects/dispatcher.rb` (V1.3+, see "Hard rules" above).
  `Mutex`, `Monitor`, `SizedQueue`, `ConditionVariable`, and `Ractor`
  remain banned even in the dispatcher. The `Dag/NoThreadOrRactor` cop
  encodes both the global ban and the carve-out.
- Event types are the closed set in `DAG::Event::TYPES`. The Runner
  emits `:workflow_started` once per workflow (idempotent via event log
  inspection), `:node_started` / `:node_committed` / `:node_waiting` /
  `:node_failed` per attempt, one terminal
  `:workflow_completed` / `:workflow_waiting` / `:workflow_paused` /
  `:workflow_failed`, and `:workflow_retrying` durably inside
  `prepare_workflow_retry` on every `Runner#retry_workflow`.
- `Memory::Storage` events get a monotonic `seq`; `read_events(after_seq:,
  limit:)` filters by it. `EventBus#publish` sees the same stamped event
  the storage appended.
- **`Runner#call` finalization** follows Roadmap v3.4 §R1 line 565: if
  the per-layer loop exits with no eligible nodes and the workflow is
  not complete, the workflow transitions to `:failed` with event
  payload `{diagnostic: :no_eligible_but_incomplete}`. It does NOT
  fall back to `:waiting` — `:waiting` only fires when at least one
  node is in state `:waiting`.
- **`begin_attempt` is a pure writer.** The Runner computes
  `attempt_number = storage.count_attempts(...) + 1` before calling
  `storage.begin_attempt(..., attempt_number:)` (Roadmap §R1 lines
  522-525). The storage adapter does not own the numbering rule —
  this matters when SQLite arrives in S0 because the count and the
  insert can share one transaction.
- **`workflow_started` is emitted once per workflow lifetime**, not per
  `Runner#call`. The Runner detects prior emission by scanning the
  event log via `Storage#read_events`. After `Runner#retry_workflow`
  the workflow goes back to `:pending` and `#call` runs again, but
  `workflow_started` is not re-emitted.
- Hot-path graph iteration uses `each_predecessor` / `each_successor`
  rather than `predecessors` / `successors`, which dup the internal
  Set every call. The Runner's `build_run_context` precomputes
  `predecessors_by_node` once per `Runner#call` so per-node lookups
  are O(1) Hash reads.

## Roadmap board hygiene

Issues live on GitHub Project #2 (`ruby-dag Roadmap v3.4`,
`PVT_kwHOAAsSz84BVsbw`). The `Roadmap Status` field
(`PVTSSF_lAHOAAsSz84BVsbwzhRGfOs`) has options
`Backlog | Ready | In Progress | Blocked | Done`. **Update at every
transition** — it is the source of truth for what's in progress, ready,
blocked, or done.

- New issues triaged but not scheduled → `Backlog` (`92bab679`).
- Issue reviewed and a plan written → `Ready` (`cbe5fa16`).
- PR opened or work actively in progress → `In Progress` (`17602557`).
- Work paused on an external dependency → `Blocked` (`77d114c8`).
- PR merged → `Done` (`0372fd32`).

Update via:

```bash
gh project item-edit \
  --id <ITEM_ID> \
  --field-id PVTSSF_lAHOAAsSz84BVsbwzhRGfOs \
  --project-id PVT_kwHOAAsSz84BVsbw \
  --single-select-option-id <OPT_ID>
```

Look up `ITEM_ID` with
`gh project item-list 2 --owner duncanita --format json | jq '.items[] | select(.content.number == <N>) | .id'`.
