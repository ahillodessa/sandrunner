Confirmed: D36 to D45 are accepted as recommended. That means atomic capacity checks inside `create`, an audit record for jobs that never ran (via a library `record_unrun`), one atomic `complete`, record-first deletion, the store holding no paths or secrets, `Running` backfill by the `API`, restart turning every active job into `Failed: service_restarted`, the SQLite settings, the store-versus-audit crash gap documented as a limitation, and the atomic cancel of a queued job.

# `audit` domain requirements

`audit` is the append-only history of what ran, under which limits, with what outcome. It is a Rust crate that I propose to call `sandrunner-audit`, with a trait `AuditSink`. It is passive: only the `sandrunner` library calls it, and it never decides when a record is written. Open decisions are at the end.

---

# 1) General

## 1.1 Purpose

The `audit` domain keeps a durable, tamper-evident-where-possible record of every job. It owns the record format, the file it is written to, durability, rotation, retention, optional integrity chaining, and the ability to read records back. It does not know about jobs as live objects, queues, HTTP, or sandboxes.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Record schema and serialization | Deciding when to write (`sandrunner` library) |
| Appending to the audit file safely | Building the record from a result (`sandrunner` library) |
| Durability modes (`fsync` policy) | Job state (`jobs-store`) |
| Rotation and retention pruning | Exposing audit over HTTP (never, see 2.13) |
| Optional integrity chain and verification | Shipping logs to other systems (operators; the format is plain JSON Lines) |
| Reading, finding, and scanning records | Alerting or analysis |
| Health and writability checks | Rendering for the terminal (`CLI`, later) |

## 1.3 Callers and dependencies

| Caller | Uses |
|---|---|
| `sandrunner` library (write side) | `append`, `check_writable`, `contains`, `health` |
| `sandrunner` library (read side, later phase) | `find`, `scan`, `tail`, `verify`, exposed to the `CLI` as `audit` commands |

The domain depends on nothing in this project except shared types, and on no other service. The `CLI`, the `API`, and `jobs-store` never touch it directly.

## 1.4 Principles

1. **Append-only.** The service never edits or deletes a record. Only retention pruning removes whole rotated files, by age.
2. **Failures are never silent.** A failed write is reported to the caller and counted; it is never swallowed.
3. **Bounded.** Every record has a size cap, every file a rotation limit.
4. **Data minimization.** Hashes and sizes are recorded, never contents.
5. **Plain format.** One JSON object per line, readable with ordinary tools and shippable by any log collector.
6. **Passive.** No background decisions, no network, no knowledge of when jobs run.

## 1.5 Naming

| Item | Name |
|---|---|
| Crate | `sandrunner-audit` |
| Trait | `AuditSink` |
| Implementations | `FileAuditSink` (production), `MemorySink`, `NullSink`, `FailingSink` (tests) |
| Active file | `audit.jsonl` by default |
| Lock file (rotation and chain) | `<active file>.lock` |

---

# 2) Functional requirements

## 2.1 Record kinds

| Kind | Written when | Required |
|---|---|---|
| `job` | A job reaches its final verdict, including jobs that failed, were cancelled, or never ran | Yes, exactly one per job |
| `service` | The service starts or stops, the startup sweep or recovery runs, or the configuration is loaded | Yes, for `sandrunnerd` |
| `reject` | A submission was refused (`400`, `401`, `429`) | Off by default; optional security stream, later phase |

Bad CLI input (exit 2) produces no record, because no job exists (decision D22).

## 2.2 The `job` record

| Field | Type | Meaning |
|---|---|---|
| `schema` | int | Record format version (1) |
| `kind` | string | `job` |
| `id` | string | Job ID (also for CLI runs) |
| `ts` | string | Event time (RFC 3339 UTC, milliseconds): when the final verdict was reached |
| `written_at` | string | When the record was appended; later than `ts` for recovered records |
| `source` | string | `api` or `cli` |
| `client` | string | Token name or `local-cli` |
| `profile` | string | Profile name |
| `ran` | bool | False if the job never reached the library's `run` |
| `verdict` | string | `ok`, `timeout`, `memory_limit`, `runtime_error`, `policy_violation`, `output_limit`, `cancelled`, `compile_error`, `internal_error` |
| `reason` | string or null | `wall`, `cpu`, `stdout`, `stderr` from the core, or for jobs that did not run: `cancelled_queued`, `queue_timeout`, `shutdown`, `service_restarted` |
| `exit` | int or null | Program exit code |
| `signal` | string or null | Killing signal |
| `time_ms`, `cpu_ms`, `peak_mem_kb` | int or null | Metrics of the last executed step |
| `degraded` | bool | Ran without cgroups |
| `error_kind`, `error_step` | string or null | Library or core failure, if any |
| `argv_hash` | string or null | Hash of the program and arguments |
| `clamped` | list | `{field, requested, applied}` |
| `stdout_bytes`, `stderr_bytes` | int or null | Sizes only |
| `steps` | list | One entry per executed step (empty if the job did not run) |
| `versions` | object | `{sandrunner, core, contract}` |
| `recovered` | bool | Written later by recovery |
| `incomplete` | bool | Rebuilt from partial information (missing result files or metadata) |
| `prev_hash` | string or null | Integrity chain link (2.9) |

**Step entry:** `{profile, verdict, time_ms, cpu_ms, peak_mem_kb, policy_hash, limits}`, where `limits` holds the effective limits after clamping: `time_ms`, `cpu_ms`, `mem_bytes`, `pids`, `output_bytes`, `fsize_bytes`, `workdir_bytes`.

**Jobs that did not run** (`ran: false`): `steps` is empty, `argv_hash` is null, the metrics are null, `verdict` is `cancelled` (for `cancelled_queued` and `shutdown`) or `internal_error` (for `queue_timeout` and `service_restarted`). Such records carry no hashes or limits, because resolution never happened.

**Incomplete records** (`incomplete: true`): rebuilt by recovery from whatever the workspace still holds. Missing facts are null, `verdict` is `internal_error`, `reason` is `service_restarted`.

## 2.3 Value rules

| Rule | Detail |
|---|---|
| Timestamps | RFC 3339, UTC, millisecond precision, always with `Z` |
| `argv_hash` | SHA-256, lowercase hex, over `u32 big-endian count`, then for each argument `u32 big-endian length` followed by its bytes, so `["a b"]` differs from `["a","b"]` |
| `policy_hash` | SHA-256 of the canonical JSON (keys sorted bytewise, no whitespace, integers in decimal, no floating point) of the job-independent policy part: `rootfs`, `limits`, `network`, `seccomp`, `mounts`, `on_output_limit`, `degraded_ok`. It excludes `argv`, `env`, all paths that name a job, and `job_id`, so two jobs with the same configuration have the same hash |
| Strings from clients | `client` and `profile` are validated (length, character set) before use; JSON escaping ensures no raw newline can appear |
| Never recorded | stdin, uploaded file contents, stdout, stderr, argv values, environment values, tokens, peer addresses (unless `log_peer` is on for `reject` records) |

## 2.4 The `service` record

| Field | Meaning |
|---|---|
| `schema`, `kind`, `ts`, `written_at` | As for `job` |
| `event` | `startup`, `shutdown`, `sweep`, `recovery`, `config` |
| `source` | `api` |
| `details` | Small object: versions and counts (swept cgroups, removed directories, recovered records, failed jobs), never secrets; capped at 2 KiB |

## 2.5 The `reject` record (optional)

`{schema, kind, ts, written_at, client_or_unauthenticated, code, http_status}`, plus `peer` only if `log_peer` is enabled. Off by default (`log_rejects = false`).

## 2.6 Appending

| Step | Rule |
|---|---|
| 1 | Validate the record against the schema and the size cap |
| 2 | Serialize to one line of UTF-8 JSON ending in `\n`, with no embedded newline |
| 3 | If the open file has been rotated (the open descriptor and the path no longer refer to the same file), reopen |
| 4 | If the file does not end with a newline (a torn record from an earlier crash), write a newline first |
| 5 | Write the whole line with a single `write` on a file opened for append |
| 6 | Apply the durability mode (2.7) |
| 7 | Return success, or a typed error |

| Limit | Value |
|---|---|
| Maximum record size | 8 KiB (including the newline). The record builder caps list lengths (steps 8, clamped 16), so the worst case stays below the limit, and a test proves it |
| Oversize record | Refused with `RecordTooLarge`; never truncated silently |

## 2.7 Durability modes

| Mode | Behavior | Trade-off |
|---|---|---|
| `every` | `fsync` after each record | Safest, slowest |
| `interval` | `fsync` at most once per second, if there are unsynced records | A machine crash can lose up to one second of records |
| `none` | The operating system decides | Fastest, weakest |

Defaults: `sandrunnerd` uses `interval`; the `CLI` uses `every`, because a short-lived process has no timer to flush later. A process crash alone never loses records already written, only a machine crash can lose unsynced ones.

## 2.8 Rotation and retention

| Rule | Default |
|---|---|
| Rotate when the active file reaches | 100 MiB, or 24 h since it was created, whichever comes first |
| Rotated file name | `audit-<UTC timestamp>.jsonl`, for example `audit-20261203T120000Z.jsonl`, so concurrent processes never fight over a number |
| Method | Under the lock: rename the active file, create a new active file (mode as configured), fsync the directory; no record is lost or interleaved |
| Retention | Rotated files older than `retention_days` (default 90) are deleted at rotation time |
| Optional size cap | `max_total_bytes` for all audit files; unset by default; oldest rotated files go first |
| Active file | Never deleted by pruning |

The writer that performs a rotation also performs the pruning, so no background task is needed. Other writers (several `CLI` processes, or the service) notice the rotation through the descriptor-versus-path check of 2.6 step 3.

## 2.9 Integrity chain (optional)

| Item | Behavior |
|---|---|
| Setting | `integrity = "none"` (default) or `"chain"` |
| Link | Each record carries `prev_hash`, the SHA-256 of the previous line's exact bytes (without the newline); the first record of a rotated file continues from the last hash of the previous file |
| Concurrency | With the chain on, writers take an exclusive lock on the lock file around "read the last hash, append, update the head"; the head hash is kept in `<active file>.head` |
| Verification | `verify` walks the files in order, recomputes every hash, and reports the first break, with the line number |
| What it detects | Edits, deletions, and insertions in the middle of the history |
| What it cannot detect alone | Truncation of the tail; this needs the latest hash stored somewhere the attacker cannot reach (an external anchor, passed to `verify` as an expected value) |

## 2.10 Failure behavior

| Situation | Behavior |
|---|---|
| Write fails (`ENOSPC`, I/O error) | The sink writes a newline before the retry if bytes may have been written, retries once, and if it fails again returns `WriteFailed`; the library reports `written = false` (decision D31 of the library text) |
| Torn record after a crash | The next writer starts a new line (2.6 step 4); readers skip lines that are not valid records and count them |
| Audit file not writable at startup | `check_writable` fails; the `API` refuses to start when `required = true`, otherwise it starts with a loud warning |
| Becomes unwritable while running | `health` reports `consecutive_failures > 0`; the `API` marks `/readyz` as `503` and refuses new jobs with `audit_unavailable` |
| Path on a network file system (NFS, SMB, CIFS) | Refused at startup, because append atomicity is not reliable there; override with `allow_network_fs = true` |
| Record too large | `RecordTooLarge`, nothing written |
| Directory missing | Created with mode `0700` (or `0750` with a group), if its parent exists |

`health` returns `{last_ok, last_error, last_error_at, consecutive_failures}`.

## 2.11 Operations

| Operation | Description | Phase |
|---|---|---|
| `append(record)` | Writes one record (2.6) | MVP |
| `check_writable()` | Opens the active file for append, verifies mode, owner, location, and file system type, writes nothing | MVP |
| `contains(id)` | True if a `job` record with this ID exists in the active file and the newest rotated file (a bounded scan, at most 50 MiB) | MVP |
| `health()` | Returns the health summary | MVP |
| `find(id)` | Returns the records for an ID across all files | Later |
| `scan(filter, range)` | Iterates records by time range, client, verdict, or kind | Later |
| `tail(n, follow)` | Last `n` records, optionally following new ones | Later |
| `verify(anchor?)` | Verifies the chain (2.9) | Later |

The later operations are exposed through the library to the `CLI` as `sandrunner audit tail`, `show <id>`, and `verify`. They are never exposed through the HTTP `API`.

## 2.12 Duplicates and recovery

| Rule | Behavior |
|---|---|
| Aim | One `job` record per job |
| Recovery check | Before the library writes a recovered record, it calls `contains(id)`; if the record exists, the library reports `AlreadyWritten` and writes nothing |
| Crash window | A crash after an append but before the store learns of it can still lead to a duplicate if the record falls outside the bounded scan |
| Reader rule | Readers deduplicate by `(kind, id)` and keep the first occurrence; later ones are counted and ignored |
| Recovered record | `recovered: true`; `ts` is the original event time if known, otherwise `written_at` |

## 2.13 Access and security

| Rule | Detail |
|---|---|
| Location | The audit directory is outside every job workspace, sandbox rootfs, and profile directory; the sink refuses a path inside the workspace base |
| Never visible to the sandbox | The directory is never mounted into a sandbox, and the descriptor is close-on-exec |
| Permissions | File mode `0600`, directory `0700`; with `group` configured, `0640` and `0750` |
| Symlinks | The file is opened without following a final symlink; the directory must be owned by the service user and not writable by group or others (unless `group` is set) |
| HTTP | No `API` endpoint returns audit records to job clients |
| Hardening (operations guide) | `chattr +a` on the active file where available, and a separate volume for the audit directory |

## 2.14 Configuration (`[audit]`)

| Key | Default | Meaning |
|---|---|---|
| `path` | `/var/log/sandrunner/audit.jsonl` (service), `$XDG_STATE_HOME/sandrunner/audit.jsonl` (CLI) | Active file |
| `required` | `true` | Whether failures at startup stop the service |
| `sync` | `interval` (service), `every` (CLI) | Durability mode |
| `rotate_bytes` | 104857600 | Size threshold |
| `rotate_hours` | 24 | Age threshold |
| `retention_days` | 90 | Pruning age |
| `max_total_bytes` | unset | Optional total cap |
| `group` | unset | Group that may read the files |
| `integrity` | `none` | `none` or `chain` |
| `log_rejects` | `false` | Write `reject` records |
| `log_peer` | `false` | Include the peer address in `reject` records |
| `allow_network_fs` | `false` | Permit NFS and similar |

The `CLI` may set the path with `--audit-log <path>` or switch recording off with `--audit-log off` (decision D17 of the library text allows `Off` only for `source = cli`).

## 2.15 Observability

| Item | Requirement |
|---|---|
| Metrics (exposed by the `API`) | `sandrunner_audit_write_failures_total`, `sandrunner_audit_append_seconds`, `sandrunner_audit_rotations_total`, `sandrunner_audit_bytes` |
| Logging | Write failures with the error kind and the job ID; never record contents |

## 2.16 Schema evolution

| Rule | Detail |
|---|---|
| Version | `schema` is an integer; writers always write the current version |
| New fields | Adding a field requires an explicit schema decision, enforced by a snapshot test (3.9) |
| Readers | Accept records of any schema up to the known one, ignore unknown fields, and report records with a newer schema instead of failing |
| Files | Records of different schema versions may share a file |

---

# 3) Technical requirements

## 3.1 Crate and types

| Item | Requirement |
|---|---|
| Crate | `sandrunner-audit`; modules `record`, `sink`, `file`, `rotate`, `chain`, `read`, `error` |
| Record types | `AuditRecord` (an enum of `Job`, `Service`, `Reject`) with `serde`; `to_line()` produces the single-line form |
| Unsafe code | Forbidden, except none expected; file I/O uses `rustix` or `std` |

## 3.2 Trait

```rust
#[async_trait]
pub trait AuditSink: Send + Sync + 'static {
    async fn append(&self, record: &AuditRecord) -> Result<(), AuditError>;
    async fn check_writable(&self) -> Result<(), AuditError>;
    async fn contains(&self, id: &JobId) -> Result<bool, AuditError>;
    async fn health(&self) -> AuditHealth;
}
```

The library calls it only through this trait.

## 3.3 Writing

| ID | Requirement |
|---|---|
| AUD-T1 | `FileAuditSink` runs a single writer task fed by a bounded channel; `append` waits for the acknowledgement, so records from many job tasks never interleave inside one process |
| AUD-T2 | The file is opened with `O_APPEND | O_CLOEXEC | O_NOFOLLOW | O_CREAT`; the mode is applied with `fchmod` after open |
| AUD-T3 | One `write` call per record; a short write or `EINTR` is looped to completion; any other error is returned |
| AUD-T4 | Rotation detection compares `fstat` of the open descriptor with `stat` of the path (device and inode) before each append |
| AUD-T5 | The `interval` mode uses a timer in the writer task, which runs `fsync` only when there are unsynced records; `every` runs it inline |
| AUD-T6 | After a rotation rename or file creation, the parent directory is fsynced |
| AUD-T7 | A file system type check (`statfs`) refuses NFS, SMB, and CIFS unless allowed by configuration |

## 3.4 Locking, rotation, and chain

| ID | Requirement |
|---|---|
| AUD-T8 | Rotation and the integrity chain use an exclusive `flock` on `<active file>.lock`; plain appends with the chain off take no lock |
| AUD-T9 | The lock is held only for the duration of a rotation or a chained append (milliseconds), never across `fsync` waits in `interval` mode |
| AUD-T10 | A writer that finds the file rotated by another process reopens it and continues; no record is dropped or duplicated by the switch |
| AUD-T11 | Pruning deletes only files that match the timestamped rotation name pattern, never anything else in the directory |
| AUD-T12 | The head hash file is written with a temporary name and a rename |

## 3.5 Serialization and hashing

| ID | Requirement |
|---|---|
| AUD-T13 | `serde_json` with a fixed field order; no pretty printing; `\n` appended by `to_line()` |
| AUD-T14 | `argv_hash` and `policy_hash` follow 2.3 exactly, implemented once in this crate (the library calls the functions, so they cannot drift), with test vectors in the documentation |
| AUD-T15 | A canonical JSON function (sorted keys, no whitespace, decimal integers, errors on floats) used only for `policy_hash` |
| AUD-T16 | `sha2` for hashing; timestamps from an injected `Clock` trait |

## 3.6 Reading

| ID | Requirement |
|---|---|
| AUD-T17 | Readers process files in chronological order by their timestamped names, then the active file |
| AUD-T18 | Reading is streaming with bounded memory; a line over the size cap is skipped and counted |
| AUD-T19 | `contains` scans backward from the end of the newest files and stops at the byte bound |
| AUD-T20 | Malformed lines are skipped, counted, and reported with their file and line number |

## 3.7 Security

| ID | Requirement |
|---|---|
| AUD-T21 | The path checks of 2.13 (location, ownership, mode, symlink) run in `check_writable` and again on every reopen |
| AUD-T22 | The record builder in the library is the only place that fills a record; a test confirms that a planted token, argv value, environment value, and output text appear nowhere in the file |
| AUD-T23 | `reject` and `service` records use fixed code strings, never client-supplied free text |

## 3.8 Non-functional

| ID | Requirement |
|---|---|
| AUD-T24 | An append takes under 1 ms at the 95th percentile excluding `fsync`, for a record of about 2 KiB |
| AUD-T25 | At least 1000 appends per second sustained in `interval` mode |
| AUD-T26 | Memory use independent of file size (streaming reads, bounded channel) |
| AUD-T27 | Rotation of a 100 MiB file completes in under 100 ms (a rename and a create) |

## 3.9 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Record validation, size cap, hash functions against fixed vectors, canonical JSON, rotation name parsing | `cargo test` |
| Schema | Snapshot of the record's field list: a new field fails the test until a schema decision is made | `insta` |
| Worst case | The largest possible record (8 steps, 16 clamps, long strings at their limits) stays under 8 KiB | unit |
| Data hygiene | A planted token, argv value, environment value, and output text never appear in the file | integration |
| Concurrency | 50 processes appending 100 records each: every line is valid JSON, the count is exact, no interleaving | integration |
| Crash | `SIGKILL` during an append loop: at most one torn line, the next append starts a clean line, all earlier records readable | integration |
| Rotation | Writers keep appending during rotation: no loss, no duplicate, correct file contents; pruning removes only expired rotated files | integration |
| Chain | Edit, delete, insert, and reorder a record each break `verify` at the right line; chain continues across rotation | integration |
| Disk full | A small tmpfs fills up: `append` returns `WriteFailed`, `health` shows failures, recovery works after space returns | integration |
| Permissions | Wrong mode, wrong owner, symlinked file, path in the workspace, network file system: each refused | integration |
| Duplicates | `contains` after an append; readers deduplicate by `(kind, id)` | component |
| Reading | Torn lines, newer schema, oversize lines are skipped and reported | component |
| Performance | The latency and throughput targets of 3.8 | benchmark |

## 3.10 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.2 (one record per job) | 200 mixed jobs through the library: exactly 200 `job` lines with unique IDs |
| 2.3 (no secrets) | Submit a job with a token-like env value and output text; grep the audit files for both |
| 2.6 step 4 | Truncate the last line in half; the next append writes a newline first |
| 2.8 | A manual clock moved 91 days: the next rotation removes files older than 90 days and nothing else |
| 2.9 | Change one byte in the middle of a rotated file: `verify` reports that line |
| 2.10 | Read-only file: `check_writable` fails with the reason; the `API` refuses to start |
| 2.12 | Recovery with an existing record: `contains` is true and nothing is written |

---

# 4) Sequence diagrams

The diagrams show `audit` with the library as its only caller and the audit file as its backing store. The first diagram is a normal append.

The second diagram covers failure and recovery: a write that fails twice, and the two outcomes of the duplicate check during recovery.

The third diagram covers rotation, which is triggered by an append, and chain verification, which belongs to the later read-side phase.

Rotation is triggered by an append, not by a timer, so a quiet service keeps one file open until the next record arrives. Rotation and pruning therefore need no background task and run only when something is written.

---

# Open decisions for this domain

Items marked "Correction" change earlier text.

| # | Question | My recommendation |
|---|---|---|
| D46 | Correction: the maximum record size is 8 KiB, not 4 KiB, because flows add a `steps` array. The builder caps list lengths so the worst case fits, and a test proves it | Yes |
| D47 | Correction: the earlier "keep 30 files" and "90 days retention" conflicted (30 daily files is about 30 days). Retention is now time-based (`retention_days`, default 90) with an optional `max_total_bytes`, and rotated files have timestamped names | Yes |
| D48 | Three record kinds: `job`, `service`, and the optional `reject`. `service` and `reject` records are written only through the library, which gets a `record_event` method | Yes |
| D49 | The job record gains `ran`, `reason`, `steps`, `recovered`, `incomplete`, `written_at`, and `versions`; `limits` and `policy_hash` move into each step entry; jobs that never ran carry no hashes or limits. This settles D37 | Yes |
| D50 | Duplicate prevention: `contains(id)` does a bounded scan before recovery writes, and readers deduplicate by `(kind, id)` keeping the first record | Yes. Exactly-once cannot be guaranteed across a crash, so this is best effort |
| D51 | The integrity chain is optional and off by default; it needs a lock file; tail truncation is detectable only with an external anchor | Yes |
| D52 | Durability defaults: `interval` (1 s) for the service, `every` for the `CLI` | Yes |
| D53 | A writer starts a new line if the file does not end with a newline (torn tail from a crash); readers skip and count malformed lines | Yes |
| D54 | Refuse network file systems (NFS, SMB, CIFS) for the audit path unless `allow_network_fs` is set, because append atomicity is not reliable there | Yes |
| D55 | The read side (`find`, `scan`, `tail`, `verify`) lives in this crate but is exposed through the library to the `CLI` as `audit` commands in a later phase; it is never exposed over HTTP. This resolves D3 | Yes |
| D56 | Hash encodings are fixed: `argv_hash` is length-prefixed with a count; `policy_hash` covers only the job-independent part of the policy (rootfs, limits, network, seccomp, mounts, `on_output_limit`, `degraded_ok`) so identical configurations share a hash; SHA-256 in lowercase hex | Yes |

# What this creates for other domains

| Domain | Requirement |
|---|---|
| `sandrunner` library | Add `record_unrun(job_id, client, profile, reason)` and `record_event(kind, details)`; call `contains` inside `recover_audit`; build the record per 2.2 using the hash functions from this crate; expose `health()` for the `API` |
| `API` | Use `check_writable` at startup (refuse to start if `required`), report audit health in `/readyz`, write `service` records through `record_event`, call `record_unrun` for jobs cancelled while queued, timed out in the queue, or cancelled at shutdown |
| `CLI` | Keep `--audit-log` and `--strict-audit`; later add `audit tail`, `show`, `verify` |
| Operations and Docker documents | Place the audit directory on a volume outside every sandbox; consider `chattr +a`; no `logrotate` needed (the sink rotates itself); log shippers can follow the active file by inode |
| Limitations document | Tail truncation without an anchor, no exactly-once across crashes, wall-clock timestamps and clock steps, the store-versus-audit mismatch window (D44), network file systems |

# All domains are now specified

| Domain | Status |
|---|---|
| `CLI` | Specified, decisions D1 to D7 confirmed |
| `API` | Specified, decisions D8 to D14 confirmed |
| `sandrunner` library | Specified, decisions D15 to D23 confirmed |
| `sandrunner-core` | Specified, decisions D24 to D35 confirmed |
| `jobs-store` | Specified, decisions D36 to D45 confirmed |
| `audit` | Specified, decisions D46 to D56 awaiting your confirmation |

Once you confirm D46 to D56, the design is complete. The natural next deliverables are: