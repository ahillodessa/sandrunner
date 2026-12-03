Confirmed: D24 to D35 are accepted as recommended. That means `kill_process` as the seccomp default with `clone3` returning `ENOSYS`, `execve` allowed, the kernel floor at 5.14 with optional `memory.peak`, the report pipe and `PDEATHSIG` on the launcher and shim, wall time counted from `STARTED`, the policy and result additions, the `/out` artifact bind with its disk caveat, exit code 73, the trial sandbox for AppArmor detection, the root-mode rule, `x86_64` first, and the process-free `cgroup_base`.

Designing `jobs-store` turned up one gap in earlier decisions: jobs that never reach the library (cancelled while queued, or timed out in the queue) have no audit record. It is listed in the decisions at the end (D37). Several other decisions correct the earlier store text and are marked.

# `jobs-store` domain requirements

`jobs-store` is the mutable operational state of API jobs. It is a Rust crate that I propose to call `sandrunner-jobs-store`, with a trait `JobStore` and two backends. Only the `API` uses it.

---

# 1) General

## 1.1 Purpose

`jobs-store` answers one question: where is job X now, and what was its outcome? It holds one record per job, enforces the legal state transitions atomically, enforces capacity limits, and keeps results available until retention expires. It makes no decisions about when to run, cancel, or delete anything; the `API` decides and the store only accepts or refuses.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Job records, state history, results, output references | Queueing and scheduling (`API`) |
| Atomic, validated state transitions | Deciding when to transition (`API`) |
| Capacity limits and eviction | Running jobs, workspaces (`sandrunner` library) |
| Per-client visibility | Authentication (`API`) |
| Cancel flag handling | Audit records (`audit`); the store only keeps audit status flags |
| Retention queries and deletion of records | Deleting workspaces (`API` asks the library) |
| Restart recovery of unfinished jobs | Metrics endpoints (`API`; the store supplies counts) |
| Health reporting | Program output bytes (never stored) |

## 1.3 Callers and dependencies

| Caller | Uses |
|---|---|
| `API` request handlers | `create`, `get`, `request_cancel`, `delete`, `queue_position` |
| `API` job tasks | `transition`, `complete`, `mark_audit` |
| `API` background tasks | `list_expired`, `delete`, `list_by_state`, `list_unwritten_audit`, `fail_incomplete`, `all_ids`, `counts`, `health` |

The store depends on no other domain. It uses the shared types crate (`JobId`, `JobState`, the transition table).

## 1.4 Principles

1. **One authority for state.** Nothing else decides the current state of a job.
2. **Atomic and strict.** Every state change is one compare-and-set; illegal or stale changes are refused, never applied.
3. **Data minimization.** The store never holds stdin, uploaded files, argv, environment values, tokens, or program output.
4. **Bounded.** Record count, field sizes, and history length all have caps.
5. **Swappable.** Service logic depends on the trait only, so tests use the in-memory backend or a fake.

## 1.5 Backends and phases

| Backend | Phase | Persistence |
|---|---|---|
| `InMemoryStore` | 1 (MVP) | None; all records are lost on restart |
| `SqliteStore` | 2 | Survives restarts |
| `FaultyStore` (wrapper) | tests | Injects failures into any backend |

## 1.6 Relation to `audit`

| Concern | `jobs-store` | `audit` |
|---|---|---|
| Question answered | What is the state now? | What happened, historically? |
| Mutability | Mutable | Append-only |
| Lifetime | Retention (default 1 h after terminal) | Audit retention (default 90 days) |
| Survives job deletion | No | Yes |
| Contents | State, result, output references, audit status flags | Hashes, effective limits, verdict, metrics |

---

# 2) Functional requirements

## 2.1 Data model

| Field | Type | Meaning |
|---|---|---|
| `id` | `JobId` | `j_` plus 32 hex digits, unique |
| `seq` | u64 | Strictly increasing creation number; never reused, also across restarts in SQLite |
| `state` | enum | `Queued`, `Preparing`, `Running`, `Finished`, `Failed`, `Cancelled` |
| `client` | string | Token name that submitted the job (max 64 bytes) |
| `profile` | string | Profile name (max 64 bytes) |
| `created_at` | timestamp | Entered `Queued` |
| `dispatched_at` | timestamp or null | Entered `Preparing` |
| `started_at` | timestamp or null | Entered `Running` |
| `finished_at` | timestamp or null | Entered a terminal state |
| `state_history` | list of `{state, at}` | One entry per transition, timestamps never decreasing |
| `cancel_requested` | bool | Set by `request_cancel` |
| `cancel_requested_at` | timestamp or null | When it was set |
| `cancel_reason` | enum or null | `client` or `shutdown`; set for `Cancelled` |
| `fail_reason` | enum or null | `unsupported`, `internal`, `queue_timeout`, `service_restarted`; set for `Failed` |
| `error` | object or null | `{kind, step, message}` from the library, message capped at 1 KiB |
| `result` | JSON or null | Validated core result (up to 64 KiB); set for `Finished`, optionally for `Cancelled` |
| `steps` | list | Step summaries from the library (max 8) |
| `clamped` | list | `{field, requested, applied}` (max 16) |
| `stdout_ref`, `stderr_ref` | object or null | `{path, size, truncated}`, opaque strings owned by the library |
| `audit_written` | bool | False until the audit record is confirmed written |
| `audit_error` | string or null | Reason when the write failed or was disabled |
| `audit_recovered` | bool | True when the record was written later by recovery |

Not stored: workspace path (the layout is internal to the library, and the workspace is found by job ID), argv, env, stdin, uploaded files, tokens, and launcher exit codes.

## 2.2 States and transitions

| From | To | Operation | Notes |
|---|---|---|---|
| (none) | `Queued` | `create` | |
| `Queued` | `Preparing` | `transition` | Slot acquired |
| `Preparing` | `Running` | `transition` | Library reported the phase |
| `Running` | `Finished` | `complete` | Valid core result received |
| `Queued`, `Preparing`, `Running` | `Failed` | `complete` | Needs `fail_reason` |
| `Queued`, `Preparing`, `Running` | `Cancelled` | `complete` | Needs `cancel_reason`; for `Queued` also via `request_cancel` |

Every other change is `Illegal`: same state, backward moves, skipping a state (for example `Queued` to `Running` or `Preparing` to `Finished`), and anything from a terminal state. `Finished`, `Failed`, and `Cancelled` are terminal.

## 2.3 Operations

| Operation | Input | Result | Errors |
|---|---|---|---|
| `create(job, caps)` | New job (ID, client, profile), capacity caps | `Created{record, evicted: [JobId]}` | `DuplicateId`, `QueueFull`, `ClientQueueFull`, `StoreFull`, `Unavailable` |
| `get(id, scope)` | Job ID and scope (2.7) | The full record | `NotFound`, `Unavailable` |
| `transition(id, from, to)` | Expected current state and target (non-terminal moves only) | Updated timestamps | `NotFound`, `WrongState{current}`, `Illegal`, `Unavailable` |
| `complete(id, from, to, final)` | Expected state, a terminal target, final data | The updated record | `NotFound`, `WrongState{current}`, `Illegal`, `InvalidFinal`, `TooLarge{field}`, `Unavailable` |
| `request_cancel(id, scope)` | Job ID and scope | `CancelledQueued`, `FlagSet{state}`, or `AlreadyTerminal{state}` | `NotFound`, `Unavailable` |
| `mark_audit(id, status)` | `{written, error, recovered}` | Nothing | `NotFound`, `Unavailable` |
| `queue_position(id)` | Job ID | Position (starting at 1) or none if not `Queued` | `NotFound`, `Unavailable` |
| `list_by_state(states, limit)` | States and a limit | Summaries `{id, state, seq, client, created_at}` ordered by `seq` | `Unavailable` |
| `list_expired(older_than, limit)` | Cutoff time and limit | IDs of terminal jobs finished before the cutoff, oldest first | `Unavailable` |
| `list_unwritten_audit(limit)` | Limit | IDs of terminal jobs with `audit_written = false` | `Unavailable` |
| `fail_incomplete(reason)` | A failure reason | IDs of all jobs moved from a non-terminal state to `Failed` | `Unavailable` |
| `delete(id, scope)` | Job ID and scope | Nothing | `NotFound`, `NotTerminal`, `Unavailable` |
| `all_ids()` | none | The set of all job IDs | `Unavailable` |
| `counts()` | none | Number of jobs per state | `Unavailable` |
| `health()` | none | Ok, or a reason | `Unavailable` |

**`complete` final data by target state:**

| Target | Required | Allowed | Forbidden |
|---|---|---|---|
| `Finished` | `result`, `audit` status | `steps`, `clamped`, `stdout_ref`, `stderr_ref` | `fail_reason`, `cancel_reason`, `error` |
| `Failed` | `fail_reason` | `error`, `audit` status, `steps`, `clamped` | `result` |
| `Cancelled` | `cancel_reason` | `result` (partial), `audit` status, `steps`, `clamped`, `stdout_ref`, `stderr_ref` | `fail_reason` |

A violation returns `InvalidFinal` and changes nothing.

## 2.4 Rules and invariants

1. A transition and its timestamp and history entry are written together, atomically.
2. The state check is a compare-and-set: the change applies only if the current state equals `from`. A stale caller gets `WrongState` with the real state.
3. Terminal records are immutable, with one exception: `mark_audit` may update the three audit fields at any time.
4. `request_cancel` on a `Queued` job performs `Queued` to `Cancelled` itself, atomically, with `cancel_reason = client` and `cancel_requested = true`. This makes a later `transition(Queued, Preparing)` by the dispatcher fail with `WrongState`, so a cancelled job is never dispatched.
5. `request_cancel` on a `Preparing` or `Running` job only sets `cancel_requested`; the `API` signals the running job and later calls `complete`. Calling it twice is not an error and changes nothing the second time.
6. `request_cancel` on a terminal job reports `AlreadyTerminal{state}` and changes nothing.
7. Timestamps in `state_history` never decrease: a transition stamped earlier than the previous one (clock step back) is stamped with the previous value.
8. `seq` is strictly increasing, and `queue_position` is derived from it.
9. Fields over their size caps (2.13) are refused with `TooLarge`, never silently truncated, except `error.message`, which is truncated with a visible marker.

## 2.5 Capacity and eviction

`create` enforces all of these atomically, in the same step that inserts the record, so there is no gap between a check and the insert:

| Cap | Default | Failure |
|---|---|---|
| Jobs in `Queued` (global) | 100 | `QueueFull` |
| Jobs in `Queued` per client | 20 | `ClientQueueFull` |
| Total records | 10 000 | Evict, else `StoreFull` |

**Eviction:** when the record limit is reached, the oldest terminal records (by `finished_at`) are removed first. Their IDs are returned in `Created.evicted` so the `API` can ask the library to remove their workspaces. If every record is non-terminal, nothing is evicted and `create` fails with `StoreFull`. Running jobs are never evicted.

The `API` maps `QueueFull`, `ClientQueueFull`, and `StoreFull` to `429` (`queue_full`, `token_queue_full`, `queue_full`).

## 2.6 Retention and deletion

| Rule | Behavior |
|---|---|
| Expiry | A terminal job is expired when `finished_at` is older than the cutoff passed to `list_expired` (the `API` passes now minus `retention_secs`, default 1 h) |
| Order | Oldest first, bounded by `limit`, so a backlog is cleared in batches |
| Deletion | `delete` removes the record and its history in one step; refused for non-terminal jobs with `NotTerminal` |
| Order of cleanup | The record is deleted first, then the workspace (the `API` calls the library afterward). A crash in between leaves an orphan directory, never an orphan record, and orphan directories are removed by the next sweep |
| Audit | Deleting a record never touches audit |

## 2.7 Visibility

`get`, `request_cancel`, and `delete` take a scope:

| Scope | Sees |
|---|---|
| `Client(name)` | Only jobs whose `client` equals `name` |
| `Admin` | All jobs |
| `Internal` | All jobs; used by background tasks |

A job that belongs to another client returns `NotFound`, identical to an unknown ID, with no difference in timing that the store controls beyond a constant-time lookup path.

## 2.8 Ordering and queue position

`queue_position(id)` is the number of `Queued` jobs with a smaller `seq`, plus one. The result is a snapshot and can change immediately. `list_by_state` is ordered by `seq` ascending, which is first-in-first-out order for `Queued`.

## 2.9 Audit status interaction

| Situation | Store content |
|---|---|
| Job finished and the audit record was written | `audit_written = true` (passed in `complete`) |
| Audit write failed after retry | `audit_written = false`, `audit_error` set; the job appears in `list_unwritten_audit` |
| Audit disabled for this run | `audit_written = false`, `audit_error = disabled`; not recoverable, so excluded from `list_unwritten_audit` |
| Recovery wrote the record later | `mark_audit(written = true, recovered = true)` |
| Job failed by `fail_incomplete` | `audit_written = false`; the `API` then asks the library to write a record |

`list_unwritten_audit` returns terminal jobs with `audit_written = false` and `audit_error` not equal to `disabled`.

## 2.10 Restart and persistence

| Backend | After a restart |
|---|---|
| `InMemoryStore` | Empty; there is nothing to recover; the startup sweep removes orphan workspaces and cgroups |
| `SqliteStore` | Every record is back; the `API` calls `fail_incomplete(service_restarted)`, which moves all `Queued`, `Preparing`, and `Running` jobs to `Failed` (no requeue in the MVP) and leaves them with `audit_written = false`; terminal jobs stay readable until retention |

Startup order for the store: open, migrate, integrity check, `fail_incomplete`, `all_ids` (the live set for the library's sweep, which keeps workspaces of every record), recovery of unwritten audit records.

## 2.11 Failure behavior and health

| Situation | Behavior |
|---|---|
| Backend cannot be opened, is corrupt, or has a newer schema than the code | The `API` refuses to start; the store reports a typed error with the reason |
| Operation fails at runtime (`Unavailable`) | The change is not applied; no partial state is visible |
| `health()` | Performs a cheap read and a no-op check of the backend; `Unavailable` makes `/readyz` fail |
| `create` fails | No record exists; the `API` returns an error and runs nothing |
| `complete` fails after a run | The `API` retries (bounded), then logs `store_write_failed` with the job ID; the job stays `Running` until the next restart turns it into `Failed: service_restarted` |

## 2.12 Consistency guarantees

| Guarantee | Meaning |
|---|---|
| Atomic operations | Each operation is all-or-nothing |
| Linearizable per job | Operations on one job behave as if applied one at a time in a single order |
| Read your writes | A `get` after a successful write sees it |
| No lost update | Two racing completions result in exactly one success; the loser gets `WrongState` |

## 2.13 Stored data limits

| Item | Limit |
|---|---|
| `result` | 64 KiB |
| `error.message` | 1 KiB (truncated with a marker) |
| `client`, `profile` | 64 bytes each |
| `steps` | 8 entries |
| `clamped` | 16 entries |
| `state_history` | 8 entries (fixed by the state machine) |
| Output references | Path strings up to 1 KiB |

## 2.14 Configuration (`[store]` in the service config)

| Key | Default | Meaning |
|---|---|---|
| `backend` | `memory` | `memory` or `sqlite` |
| `path` | `/var/lib/sandrunner/jobs.db` | SQLite file; must be outside every workspace and sandbox rootfs |
| `max_records` | 10 000 | Record cap |
| `synchronous` | `normal` | SQLite durability: `normal` or `full` |
| `busy_timeout_ms` | 5000 | Time to wait on a locked database |

The queue caps (100 queued, 20 per client) and the retention cutoff come from the `API`'s `[queue]` and `[workspace]` sections and are passed to the store on each call.

## 2.15 Observability

| Item | Requirement |
|---|---|
| `counts()` | Feeds the `sandrunner_jobs_in_state{state}` gauge |
| Logging | Only IDs, states, and error kinds; never client names with results, outputs, or file references beyond the ID |
| Slow operations | An operation over 100 ms is logged with its name |

---

# 3) Technical requirements

## 3.1 Crate and types

| Item | Requirement |
|---|---|
| Crate | `sandrunner-jobs-store` |
| Shared types | `JobId`, `JobState`, the transition table, and `FailReason` in `sandrunner-types`, so the `API` and the store use one definition |
| Unsafe code | Forbidden |

## 3.2 Trait

```rust
#[async_trait]
pub trait JobStore: Send + Sync + 'static {
    async fn create(&self, job: NewJob, caps: CreateCaps) -> Result<Created, CreateError>;
    async fn get(&self, id: &JobId, scope: &Scope) -> Result<JobRecord, GetError>;
    async fn transition(&self, id: &JobId, from: JobState, to: JobState)
        -> Result<TransitionInfo, TransitionError>;
    async fn complete(&self, id: &JobId, from: JobState, to: JobState, fin: FinalData)
        -> Result<JobRecord, TransitionError>;
    async fn request_cancel(&self, id: &JobId, scope: &Scope) -> Result<CancelOutcome, GetError>;
    async fn mark_audit(&self, id: &JobId, audit: AuditStatus) -> Result<(), GetError>;
    async fn queue_position(&self, id: &JobId) -> Result<Option<u32>, GetError>;
    async fn list_by_state(&self, states: &[JobState], limit: u32) -> Result<Vec<JobSummary>, StoreError>;
    async fn list_expired(&self, older_than: SystemTime, limit: u32) -> Result<Vec<JobId>, StoreError>;
    async fn list_unwritten_audit(&self, limit: u32) -> Result<Vec<JobId>, StoreError>;
    async fn fail_incomplete(&self, reason: FailReason) -> Result<Vec<JobId>, StoreError>;
    async fn delete(&self, id: &JobId, scope: &Scope) -> Result<(), DeleteError>;
    async fn all_ids(&self) -> Result<HashSet<JobId>, StoreError>;
    async fn counts(&self) -> Result<StateCounts, StoreError>;
    async fn health(&self) -> Result<(), StoreError>;
}
```

The `API` holds an `Arc<dyn JobStore>`.

## 3.3 General implementation rules

| ID | Requirement |
|---|---|
| JS-T1 | Errors use `thiserror`, one enum per operation family, with typed variants rather than strings |
| JS-T2 | No lock, transaction, or database connection is held across an `await` that calls anything outside the store |
| JS-T3 | The clock is an injected `Clock` trait (system and manual implementations) so retention and ordering are testable |
| JS-T4 | Timestamps are stored as UTC milliseconds since the epoch; the `API` formats them as RFC 3339 |
| JS-T5 | `JobId` is validated against `^j_[0-9a-f]{32}$` before it is used in any query |
| JS-T6 | Transition legality comes from the shared table, checked in one function used by both backends |
| JS-T7 | A shared conformance test suite runs against every backend, so the backends cannot drift |

## 3.4 `InMemoryStore`

| ID | Requirement |
|---|---|
| JS-T8 | One mutex around a struct holding a map by ID plus ordered indexes (by `seq`, by `(client, state)`, by `finished_at`), updated together |
| JS-T9 | Compare-and-set, cap checks, and eviction happen inside one critical section |
| JS-T10 | `seq` is a counter in the same struct |

## 3.5 `SqliteStore`

| ID | Requirement |
|---|---|
| JS-T11 | `rusqlite` with one dedicated writer thread (actor) fed by a channel; reads may use separate read-only connections |
| JS-T12 | Pragmas: `journal_mode = WAL`, `synchronous` from config, `foreign_keys = ON`, `busy_timeout` from config |
| JS-T13 | Tables: `jobs` (one row per job with the scalar fields of 2.1 and JSON columns for `result`, `steps`, `clamped`, `error`, and the two output references) and `job_history` (job ID, order, state, time) |
| JS-T14 | Constraints: primary key on `id`, unique `seq`, `CHECK` on state and reason values, history deleted with its job (`ON DELETE CASCADE`) |
| JS-T15 | Indexes: `(state, seq)`, `(client, state)`, `(finished_at)` for terminal rows, and a partial index on unwritten audit |
| JS-T16 | Compare-and-set is one statement of the form `UPDATE ... WHERE id = ? AND state = ?`; the affected row count decides success; the history row is inserted in the same transaction |
| JS-T17 | `create` runs the cap checks and the insert in one immediate transaction |
| JS-T18 | Parameterized statements only; no SQL built from request data |
| JS-T19 | `PRAGMA user_version` tracks the schema; migrations are numbered and run at startup in a transaction; opening a database with a higher version than the code knows is a startup error |
| JS-T20 | `PRAGMA quick_check` runs at startup; failure refuses startup |
| JS-T21 | The WAL is checkpointed and truncated on graceful shutdown |
| JS-T22 | The database file is created with mode `0600` in a directory with mode `0700` |

## 3.6 Security

| ID | Requirement |
|---|---|
| JS-T23 | The store holds none of the data listed as "not stored" in 2.1, and a test greps the database for planted secrets |
| JS-T24 | Record fields that come from clients (client name, profile) are validated for length and character set before storage |
| JS-T25 | The database path is refused if it lies inside the workspace base directory or any profile rootfs |
| JS-T26 | Errors never include other clients' data |

## 3.7 Non-functional

| ID | Requirement |
|---|---|
| JS-T27 | p95 latency for `get`, `transition`, and `create` under 2 ms (memory) and under 10 ms (SQLite, `synchronous = normal`) at 100 concurrent callers |
| JS-T28 | At least 1000 operations per second sustained on SQLite with `synchronous = normal` |
| JS-T29 | Memory use is bounded by `max_records` times the maximum record size (about 70 KiB), documented in the operations guide |
| JS-T30 | No unbounded queries: every list operation takes a limit |

## 3.8 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Transition table (every state pair, legal and illegal), `complete` final-data rules, size caps, ID validation | `cargo test` |
| Conformance | One suite for every operation in 2.3, run against `InMemoryStore` and `SqliteStore` | shared macro |
| Model-based | Random operation sequences compared against a simple reference model | `proptest` |
| Concurrency | 100 racing `request_cancel` and `complete` calls on one job: exactly one terminal state, history has no gaps; 1000 concurrent `create` calls: caps never exceeded | tokio test |
| Capacity | Fill the store: oldest terminal evicted first, running jobs kept, `evicted` returned, `StoreFull` only when all are active | integration |
| Retention | With a manual clock: expiry boundaries, batch limits, deletion order | integration |
| Visibility | Another client's ID behaves exactly like an unknown ID | component |
| Restart (SQLite) | Kill the process mid-run (`SIGKILL`); after reopen: records intact, active jobs become `Failed: service_restarted` and appear in `list_unwritten_audit` | integration |
| Corruption and migration | Truncated file, wrong `user_version`, newer schema: startup refuses with the right error | integration |
| Faults | `FaultyStore` makes each operation fail: no partial state, `API` maps to `503` | component |
| Data hygiene | Plant a token-like string in a request; it appears nowhere in the database file | integration |
| Performance | Latency and throughput targets of 3.7 | benchmark |

## 3.9 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.2 | `transition(Queued, Running)` returns `Illegal`; nothing changes |
| 2.4 rule 4 | Cancel a `Queued` job, then dispatch it: `transition(Queued, Preparing)` returns `WrongState{Cancelled}` |
| 2.4 rule 2 | `complete` called twice: the second returns `WrongState` with the first call's terminal state |
| 2.5 | 1000 parallel `create` calls with a global cap of 100: exactly 100 succeed |
| 2.5 eviction | At `max_records`, a new `create` returns the oldest terminal ID in `evicted` |
| 2.7 | `get` with `Client("a")` on a job of client `b` equals the result for a random ID |
| 2.10 | After a kill and reopen, no job is in a non-terminal state once `fail_incomplete` has run |
| 3.5 JS-T23 | A planted secret in argv, env, and a file name is absent from the database bytes |

---

# 4) Sequence diagrams

The diagrams show the store from the `API`'s side. The `API` appears as two kinds of caller: request handlers (the HTTP side) and tasks (the scheduler, job tasks, and background work). The first diagram is the normal life of one job.

The third diagram covers the two background flows: startup recovery after a restart, and retention cleanup. Here the `API` task also talks to the `sandrunner` library.

The startup order matters. `all_ids` comes after `fail_incomplete`, so the library's sweep keeps the workspaces of the jobs just failed. Those workspaces are what lets `recover_audit` rebuild their audit records afterward.

---

# Open decisions for this domain

Items marked "Correction" change earlier text.

| # | Question | My recommendation |
|---|---|---|
| D36 | Capacity checks (global queued cap, per-client queued cap, max records) happen atomically inside `create`, and `create` returns the evicted IDs for the `API` to clean up. This replaces the earlier idea that the `API`'s channel and semaphore enforce the limits | Yes. It removes the gap between checking and inserting |
| D37 | Jobs that never reach the library (cancelled while queued, `queue_timeout`, shutdown) have no audit record today, because only the library writes audit and it was never called. The library would need `record_unrun(job_id, client, profile, reason)`, and the audit schema a field such as `ran: false` | Yes. "Every job is audited" was a stated requirement; these records have no hashes or limits |
| D38 | Correction: the terminal change is one atomic `complete(from, to, final)`, replacing the separate `set_result` plus `transition` in the earlier S2. `mark_audit` is the only write allowed on a terminal record | Yes |
| D39 | Correction: delete the record first, then the workspace. This replaces "workspace first" in the earlier `API` retention text and the earlier S4. A crash in between leaves an orphan directory, which the next sweep removes, never an orphan record | Yes |
| D40 | The store holds no workspace path, argv, env, stdin, files, tokens, or launcher exit code. `fail_reason` is a fixed enum | Yes. This follows D23, where the layout is internal to the library |
| D41 | The store stays strict: `Preparing` to `Finished` is `Illegal`. If the library's phase event was lost (D18 allows this), the `API` must first call `transition(Preparing, Running)` and then `complete` | Yes |
| D42 | After a restart, every `Queued`, `Preparing`, and `Running` job becomes `Failed: service_restarted` (no requeue) and is left audit-unwritten, so recovery writes an `incomplete` record | Yes for the MVP |
| D43 | SQLite via `rusqlite`, one writer actor, WAL mode, `synchronous = normal` by default (`full` configurable), file mode `0600`, refuse to start on corruption or a newer schema | Yes |
| D44 | Known gap: if the service crashes after the library finishes a run but before `complete`, the store says `Failed: service_restarted` while the audit log holds the real verdict. The audit log is the source of truth for history | Yes, and document it in the limitations document |
| D45 | `request_cancel` on a `Queued` job performs `Queued → Cancelled` itself, atomically | Yes. It makes "cancelled but still dispatched" impossible |

# What this creates for other domains

| Domain | Requirement |
|---|---|
| `API` | Use `complete` and `mark_audit` as described; handle `evicted` IDs (remove those workspaces); backfill `Running` before `complete` if the phase event was lost; map store errors (`QueueFull`, `ClientQueueFull`, `StoreFull` to `429`; `Unavailable` to `503`); delete the record before the workspace; retry `complete` a bounded number of times and log `store_write_failed` |
| `sandrunner` library | Add `record_unrun(...)` (D37); `recover_audit` must accept a job with no workspace by taking the metadata from the caller |
| `audit` | Schema needs `ran` plus the existing `steps`, `source`, `recovered`, `incomplete` fields |
| Limitations document | The store-versus-audit mismatch window (D44) |
