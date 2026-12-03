Yes, they are separate domains. I merged them into one lifeline in the diagrams only to save a column. In the design they should be two components with different owners, lifetimes, and failure rules.

## Why they are separate

| Property | Job store | Audit log |
|---|---|---|
| Purpose | Operational state: answers "where is job X now?" | Accountability: answers "what ran, under which limits, with what outcome?" |
| Mutability | Mutable: state changes, result attached | Append-only: records are never edited or deleted by the service |
| Lifetime | Short (retention, default 1 h after terminal state) | Long (default 90 days, rotated) |
| Readers | API handlers, runner, sweeper, metrics | Operators, security review, incident response |
| Used by | API path only | CLI path and API path |
| Content | State, timestamps, result, output file references | Effective limits, verdict, metrics, client identity, hashes |
| If it fails | The job cannot proceed (`503`) | Must never fail silently (see A6) |
| Deleting a job | Removes the store record and workspace | Leaves the audit record untouched |

## Part 1: Job store requirements

### S1: Record contents

| Field | Type | Meaning |
|---|---|---|
| `id` | string | 128-bit random job ID |
| `state` | enum | `Queued`, `Preparing`, `Running`, `Finished`, `Failed`, `Cancelled` |
| `state_history` | list of `{state, at}` | Timestamp of every transition |
| `client` | string | Token name that submitted the job |
| `profile` | string | Profile name |
| `effective_limits` | object | Limits after clamping |
| `clamped` | list | `{field, requested, applied}` entries |
| `workspace_path` | string | Job workspace directory |
| `result` | object or null | Validated launcher result (verdict, metrics) |
| `output_refs` | object | Paths of the `stdout` and `stderr` files, never the content itself |
| `error` | object or null | Service-side failure: `{step, message}` |
| `launcher_exit` | int or null | Exit code of `sandrun-core` |
| `cancel_requested` | bool | Set by `DELETE`, read by the runner |
| `audit_written` | bool | Set after the audit record is appended (see I2) |

### S2: Operations (the store's interface)

| Operation | Description | Failure case |
|---|---|---|
| `create(job)` | Insert a new record in `Queued` | Duplicate ID, store full |
| `get(id, client)` | Return a record | Unknown ID or another client's job: both return `404` |
| `transition(id, from, to)` | Move state only if the current state equals `from` | Illegal transition returns an error and changes nothing |
| `set_result(id, result)` | Attach the validated result | Only allowed while `Running` |
| `request_cancel(id)` | Set `cancel_requested` | Idempotent; no effect on terminal jobs |
| `list_by_state(states)` | Used by the sweeper and the queue | none |
| `counts()` | Jobs per state, for `/metrics` | none |
| `delete(id)` | Remove record and signal workspace removal | Refused for non-terminal jobs |

### S3: Rules

1. Transitions follow the state machine in 1.4-F2; every other transition is rejected.
2. Terminal states are immutable: no field changes after `Finished`, `Failed`, or `Cancelled`, except `audit_written`.
3. A transition and its timestamp are written together, atomically.
4. Cancelling twice, or cancelling a finished job, is a no-op, not an error.
5. Job access is scoped by `client`: another token's job ID looks like an unknown ID.

### S4: Capacity and retention

| Rule | Default |
|---|---|
| Max records held | 10 000 |
| Retention after terminal state | 1 h |
| When the max is reached | Evict the oldest terminal records first; if all are non-terminal, `POST /jobs` returns `429` |
| Running jobs | Never evicted or deleted |
| Deleting a record | Also deletes the workspace, in that order, so an orphan directory can exist but never an orphan record |

### S5: Persistence and restart behavior

| Phase | Storage | After a restart |
|---|---|---|
| Phase 1 | In-memory map | All records are lost; the startup sweeper removes orphan workspaces and stale cgroups; documented limitation |
| Phase 2 | SQLite, WAL mode | `Preparing` and `Running` jobs become `Failed` with reason `service_restarted`; `Queued` jobs become `Failed` with reason `service_restarted` by default (requeue is optional); terminal jobs stay readable until retention |

### S6: Data-handling rules

- Store output as file references, never as blobs, so the store stays small.
- Cap the stored result at 64 KiB.
- The record may hold `argv` for debugging but never token values.
- Output content is untrusted bytes everywhere in the system (rule X-4).

### S7: Technical requirements

| ID | Requirement |
|---|---|
| S-T1 | One Rust trait `JobStore` with `InMemoryStore`, `SqliteStore`, and a test fake, so service logic is testable without a database |
| S-T2 | Concurrent-safe: per-job compare-and-set, no lost updates under parallel transitions |
| S-T3 | Reads never block writes for longer than a bounded time (no lock held across `await`) |
| S-T4 | Store errors map to `503`, not `500` with internals; details go to the log only |
| S-T5 | SQLite schema is versioned with a migration table |

## Part 2: Audit log requirements

### A1: When records are written

| Event | Record type | Required? |
|---|---|---|
| Job reached `Finished`, `Failed`, or `Cancelled` | `job` | Yes, exactly one per job |
| CLI run ended (any verdict, including setup failure) | `job` with `source:"cli"` | Yes |
| Service started, sweeper removed items, config loaded | `service` | Yes |
| Submission rejected (`400`, `401`, `429`) | `reject` | Off by default; optional security stream |
| Bad CLI input (exit 2) | none | No job exists |

### A2: Fields of a `job` record

| Field | Meaning |
|---|---|
| `schema` | Record format version (1) |
| `id` | Job ID (random ID for CLI runs too) |
| `ts` | UTC timestamp, RFC 3339 |
| `source` | `api` or `cli` |
| `client` | Token name, or `local-cli` |
| `profile` | Profile name |
| `argv_hash` | SHA-256 of the argv, not the argv itself |
| `policy_hash` | SHA-256 of the resolved policy, so exact limits can be verified |
| `limits` | Effective limits after clamping |
| `clamped` | Clamp entries |
| `verdict` | Final verdict |
| `launcher_exit` | Exit code of `sandrun-core` |
| `time_ms`, `cpu_ms`, `peak_mem_kb` | Metrics, null where unavailable |
| `degraded` | Whether it ran without full isolation |
| `error_step` | Failed setup step, or null |
| `stdout_bytes`, `stderr_bytes` | Sizes only |
| `versions` | `sandrun` and `sandrun-core` versions |

Never recorded: stdin, uploaded file contents, stdout, stderr, env values, bearer tokens.

### A3: Format and write rules

1. JSON Lines: one object per line, UTF-8, no raw newlines inside a record.
2. Maximum record size 4 KiB, so one `write()` call stays atomic on `O_APPEND`.
3. File opened with `O_APPEND | O_CLOEXEC`, mode `0600` (or `0640` with a group for operators).
4. The service never truncates, rewrites, or deletes records.
5. In `sandrund`, a single writer task receives records over a channel, so lines never interleave.
6. CLI processes may write concurrently to the same file; the 4 KiB single-write rule covers that.

### A4: Durability

| Setting | Behavior | Trade-off |
|---|---|---|
| `sync = "every"` | `fsync` after each record | Safest, slowest |
| `sync = "interval"` (default) | `fsync` every 1 s | A crash can lose up to 1 s of records |
| `sync = "none"` | OS decides | Fastest, weakest |

The chosen mode is documented in the operations guide.

### A5: Rotation and retention

| Rule | Default |
|---|---|
| Rotate when | 100 MiB or 24 h, whichever first |
| Rotated files kept | 30 |
| Rotation method | Rename the file, open a new one, no records lost during the switch |
| Audit retention | 90 days, independent of job-store retention |
| Deleting a job | Never removes its audit record |

### A6: Failure behavior (the important one)

| Situation | Behavior |
|---|---|
| Audit file not writable at startup | `sandrund` refuses to start, with the reason |
| Audit becomes unwritable while running | `/readyz` returns `503`, new `POST /jobs` returns `503`, running jobs finish |
| A single write fails | Retry once, then log an error, increment a metric, and mark the job `audit_written=false`; the result is still delivered |
| Config `audit.required = false` | Writes may fail with a loud log line, but startup is allowed |
| CLI cannot write the audit log | Warning on stderr; exit code unchanged unless `--strict-audit` is given (then exit 4) |

The rule is that failures are never silent. The check happens before accepting a job, so the usual failure never happens after a job already ran.

### A7: Access and exposure

- The audit file lives outside every job workspace and outside every sandbox rootfs, so the sandboxed program can never read it.
- No API endpoint exposes the audit log to job clients.
- Optional operator commands: `sandrun audit tail`, `sandrun audit show <id>`, `sandrun audit verify`.

### A8: Integrity (stretch goal)

Each record carries `prev_hash`, the SHA-256 of the previous line, forming a hash chain. `sandrun audit verify` walks the chain and reports the first broken link. This detects edits and deletions, but only if the latest hash is also stored somewhere the attacker cannot reach.

### A9: CLI-path specifics

| Item | Requirement |
|---|---|
| Default path | `$XDG_STATE_HOME/sandrun/audit.jsonl` |
| Override | `--audit-log <path>` or config |
| Disable | `--audit-log off`, explicit only |
| `client` field | `local-cli` |
| Job store | Not used |

### A10: Technical requirements

| ID | Requirement |
|---|---|
| A-T1 | Rust trait `AuditSink` with `FileAuditSink`, an in-memory test sink, and a null sink, used by both `sandrun` and `sandrund` through the shared crate |
| A-T2 | The record is built from the validated result and the resolved policy, never from sandboxed output |
| A-T3 | Hashing uses SHA-256 with a documented encoding of argv (length-prefixed, so `["a b"]` differs from `["a","b"]`) |
| A-T4 | A record-schema test fails if a field is added without a version decision |

## Part 3: How the two interact

For an API job ending in a terminal state, the order is:

1. The runner calls `store.transition(..., terminal)` and `set_result`.
2. The audit sink appends the `job` record.
3. The runner calls `store.mark_audit_written(id)`.

The result is already readable after step 1, since a client should not wait on disk syncs. If the service crashes between steps 1 and 3 and the store is SQLite, the startup sweeper finds terminal jobs with `audit_written=false` and writes their records with `"recovered": true`. With the in-memory store this cannot be done, which is one reason to move to SQLite.

| Concern | Store | Audit |
|---|---|---|
| Source of truth for "what is the state now" | Yes | No |
| Source of truth for "what happened historically" | No | Yes |
| Survives job deletion | No | Yes |
| Contains outputs | References only | Sizes only |
| Written by | State machine and runner | Runner at terminal state |

## Tests for these requirements

| Requirement | Test |
|---|---|
| S3 (illegal transitions) | Unit test over every state pair |
| S2 (compare-and-set) | Concurrency test: 100 racing cancel and finish calls, final state is valid and history has no gaps |
| S4 (eviction) | Fill the store; oldest terminal job goes first, running jobs stay |
| S5 (restart) | Kill `sandrund` mid-job on SQLite; after restart the job is `Failed: service_restarted` |
| A1 (one record per job) | Run 200 jobs with mixed outcomes; audit has exactly 200 `job` lines with unique IDs |
| A2 (no secrets) | Submit a job with a token-like env value and stdout; grep the audit file for both and expect no match |
| A3 (no interleaving) | 50 parallel CLI runs; every line parses as valid JSON |
| A6 (failure) | Make the audit file read-only; `sandrund` refuses to start, or `/readyz` goes `503` |
| Interaction | Crash between steps 1 and 3; the recovered record appears after restart |

## Next steps

Updating the diagrams to match means splitting the last lifeline into two actors. Messages like `state: Queued` and `state: Failed` would go to the job store, and `result + audit line` would be split into a store update and an audit append. I can redraw the two API diagrams that way, or write the SQLite schema and the audit record JSON schema.