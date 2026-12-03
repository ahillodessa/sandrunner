Confirmed: D8 to D14 are accepted as recommended. That means the `/v1` prefix, `Phase` events from the library, the three `DELETE` outcomes (`200`, `202`, `204`), JSON-only uploads for now, an admin token, the 10-minute queue timeout, and idempotency keys deferred.

# `sandrunner` library domain requirements

This domain is the shared orchestration layer in the crate `sandrunner-lib`. Both the `CLI` and the `API` call it, and it is the only caller of `sandrunner-core` and the only writer of audit records. Open decisions are at the end. Some of them correct wording in the earlier `CLI` and `API` sections, and I flag each one.

---

# 1) General

## 1.1 Purpose

The library turns one validated request into one finished sandbox run. It resolves the profile into a policy, prepares a job workspace, starts `sandrunner-core` with the policy, supervises it from outside, validates the result, writes the audit record, and returns an outcome. It knows nothing about terminals, HTTP, queues, or job states.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Loading and validating profiles; inheritance, merging, clamping | Parsing flags or HTTP bodies (`CLI`, `API`) |
| Building the policy | Queueing, concurrency limits, job states (`API`) |
| Job IDs, job workspaces, input files, workspace removal | Persisting job records (`jobs-store`) |
| Spawning `sandrunner-core` and the policy and result channels | Anything inside the sandbox (`sandrunner-core`) |
| Outer supervision: backstop timeout, cancellation, fallback cleanup | Audit file format, rotation, integrity (`audit`) |
| Validating the core's result and classifying failures | Rendering output (`CLI`, `API`) |
| Compile-and-run flows | |
| Building and appending the audit record | |
| Probe, startup sweep, audit recovery | |

## 1.3 Callers

| Caller | Uses |
|---|---|
| `CLI` | `run` (ephemeral workspace), `list_profiles`, `show_profile`, `probe`, `versions` |
| `API` | `run` (retained workspace, phase events), `remove_workspace`, `startup_sweep`, `recover_audit`, `check_audit_writable`, `probe` |

## 1.4 Dependencies

| Depends on | For |
|---|---|
| `sandrunner-core` | Process contract only: policy in, result out, exit codes 0, 70, 71, 72 |
| `audit` | `append(record)` and `check_writable()` through a trait |
| `sandrunner-types` and `sandrunner-profiles` crates | Shared types, TOML parsing, pure merge and clamp functions |

The library does not use `jobs-store`.

## 1.5 Principles

1. **One entry point per job.** One call in, one outcome or one error out.
2. **Pure core, impure edges.** Resolution, clamping, hashing, and classification are pure functions with property tests; process, file, and audit work sit at the edges.
3. **Single source of truth.** The same code serves the `CLI` and the `API`, so behavior cannot drift.
4. **Fail closed.** Any failure before the core starts means the target never runs; any ambiguity after is an error, never a guessed verdict.
5. **Untrusted data.** Core output, file names, and program output are data, never control.
6. **Exactly one audit record per job** once the job exists.

## 1.6 The job boundary

A **job exists** from the moment validation and profile resolution pass and a job ID is assigned.

| Before the boundary | After the boundary |
|---|---|
| Failures return `RunError::Usage` | Every outcome, including failures, produces one audit record |
| No ID, no workspace, no audit record | ID, workspace, audit record |

## 1.7 Crate map

| Crate | Content |
|---|---|
| `sandrunner-types` | `JobId`, `Policy`, `Limits`, `LauncherResult`, `Verdict`, `Clamp`, `Phase`, `AuditStatus` |
| `sandrunner-profiles` | TOML schema, `inherits`, merge, clamp (pure) |
| `sandrunner-lib` | Everything else in this document |
| `sandrunner-audit` | The `audit` domain (separate document) |

---

# 2) Functional requirements

## 2.1 Operations

| Operation | Description | Used by |
|---|---|---|
| `Sandrunner::new(config)` | Loads and validates all profiles and paths once | both |
| `run(request, cancel, phases)` | Runs one job or flow to a verdict | both |
| `list_profiles()` | Summaries: name, description, defaults, ceilings | `CLI`, `API` |
| `show_profile(name)` | One fully resolved profile | `CLI` |
| `probe()` | Environment and configuration checks | both |
| `versions()` | Versions of `sandrunner-lib`, `sandrunner-core`, contract schema | `CLI` |
| `remove_workspace(job_id)` | Deletes one workspace | `API` |
| `startup_sweep(live_ids)` | Removes stale cgroups and workspaces | `API` |
| `recover_audit(job_ids)` | Writes audit records that were never written | `API` |
| `check_audit_writable()` | Verifies the audit target before accepting jobs | `API` |

## 2.2 Run request

| Field | Type | Rules |
|---|---|---|
| `job_id` | optional ID | The `API` passes the ID it already created; the `CLI` passes none and the library generates one. A given ID must match `j_` plus 32 hex digits and must not already have a workspace |
| `source` | `Cli` or `Api` | Recorded in the audit record |
| `client` | string | `local-cli` or the token name |
| `profile` | string | Must exist and be runnable (not abstract) |
| `argv` | list of OS strings | Defaults to the profile's `argv_default`; non-empty; no NUL; max 64 entries, 4 KiB each |
| `overrides` | optional typed limits | `time`, `cpu_time`, `mem`, `pids`, `output`, `fsize`, `workdir`; `None` means profile default |
| `stdin` | `Empty`, `File(path)`, or `Bytes` | Max `stdin_max` (default 1 MiB) |
| `files` | list of `{dest, source}` | Rules in 2.6 |
| `env` | list of pairs | Max 32; names `[A-Za-z_][A-Za-z0-9_]*`; no NUL |
| `net` | `None_` or `Loopback` | Anything else is not representable |
| `strict_limits` | bool | A clamp becomes `Usage` |
| `no_cgroup` | bool | Honored only if `allow_degraded = true` in the library config, else `Usage` |
| `audit` | `Default`, `Path`, or `Off` | `Off` is honored only for `source = Cli` |
| `workspace` | `Ephemeral` or `Retained` | See 2.6 |

## 2.3 Profiles

**Schema (TOML, `deny_unknown_fields`):**

| Key | Meaning |
|---|---|
| `name`, `description` | Identification |
| `kind` | `single` (default), `abstract`, or `flow` |
| `inherits` | Parent profile name |
| `rootfs` | Absolute path of the read-only runtime tree |
| `argv_default` | Default program and arguments |
| `env` | Default environment |
| `network` | `none` or `loopback` |
| `[limits]` | Defaults: `time_ms`, `cpu_ms`, `mem_bytes`, `pids`, `output_bytes`, `fsize_bytes`, `workdir_bytes` |
| `[ceiling]` | Maximum for each limit |
| `[seccomp]` | `allow_extra` (added to the `base` allowlist), `arg_rules` |
| `steps` | Flow only: ordered list of single profiles |
| `artifacts` | Single profile in a flow: files passed to the next step |

**Required profiles:**

| Profile | Kind | Defaults (time / mem / pids) | Ceilings |
|---|---|---|---|
| `base` | abstract | n/a | n/a |
| `shell` | single | 2 s / 64 MB / 32 | 10 s / 256 MB / 64 |
| `python` | single | 2 s / 128 MB / 32 | 10 s / 512 MB / 128 |
| `cpp-compile` | single | 10 s / 512 MB / 128 | 30 s / 1 GB / 256 |
| `cpp-run` | single | 2 s / 128 MB / 32 | 10 s / 512 MB / 128 |
| `cpp` | flow | steps `cpp-compile`, `cpp-run` | per step |

**Load-time validation** (any failure makes `Sandrunner::new` fail with the reason):
inheritance cycles and missing parents; unknown keys; a runnable profile whose `rootfs` is missing, relative, or writable by the service user; a ceiling below a default; a flow with a non-single step; network value `host`.

## 2.4 Resolution algorithm

Ordered steps; each is a pure function with its own test:

1. Validate request fields (2.2); failure gives `Usage`.
2. Load the profile; reject abstract profiles.
3. Resolve `inherits`: base values, then child values.
4. Apply request overrides.
5. **Floor check:** below the minimum (time under 10 ms, memory under 1 MiB, pids under 1, output under 1 KiB) gives `Usage` `below_minimum`. Floors are rejected, not raised.
6. **Clamp:** a value above its ceiling is set to the ceiling and recorded as `{field, requested, applied}`. With `strict_limits`, any clamp gives `Usage` `limit_clamped_strict`.
7. Assign or validate the job ID (the job boundary is crossed here).
8. Build the policy (2.5).

## 2.5 Policy contents

`schema`, `rootfs`, `argv`, `env`, `cwd` (`/work`), `limits{time_ms, cpu_ms, mem_bytes, pids, output_bytes, fsize_bytes, workdir_bytes, nofile}`, `network`, `seccomp{default, allow[], arg_rules[]}`, `mounts[]`, `stdin_path`, `stdout_path`, `stderr_path`, `outputs_dir` (flows only), `degraded_ok`, `job_id`.

`nofile` is fixed at 256. The policy for each step is written to the workspace and hashed for the audit record (`policy_hash`).

## 2.6 Job workspace

**Layout** (internal; callers see only output references):

| Path | Content |
|---|---|
| `<base>/<job_id>/` | Mode 0700, owned by the service user |
| `in/` | Input files |
| `stdin` | Input for the program (empty if none) |
| `meta.json` | `{id, created_at, source, client, profile, argv_hash, workspace_mode}` |
| `steps/<n>/` | Per step: `policy.json`, `stdout`, `stderr`, `result.json`, and for flows `outputs/` |

**Rules:**

| Rule | Limit |
|---|---|
| File names: relative, no `..`, no NUL, no leading `-`, max 255 bytes, safe charset, no duplicates | reject (`Usage`) |
| Max files / per file / total | 32 / 1 MiB / 8 MiB |
| Symlinks, devices, and directories as sources | reject |
| Directory creation | Fails if it already exists |
| Files written relative to the directory descriptor, never following symlinks | always |

**Modes:**

| Mode | Used by | Behavior |
|---|---|---|
| `Retained` | `API` | The workspace stays until `remove_workspace` or the sweeper |
| `Ephemeral` | `CLI` | The workspace is removed when the `RunOutcome` is dropped; output references stay valid until then |

At the start of an ephemeral run, the library removes leftover ephemeral workspaces whose recorded process no longer exists (best effort, never fatal).

## 2.7 Starting `sandrunner-core`

**Invocation:** `sandrunner-core run --policy-fd 4 --result-fd 3`, no shell, explicit absolute path, cleared environment.

| fd | Direction | Content |
|---|---|---|
| 0 | in | `/dev/null` |
| 1, 2 | out | Core diagnostics, captured to a bounded buffer for the log |
| 3 | out | Result JSON (exactly one object) |
| 4 | in | Policy JSON |
| all others | none | Closed before `exec` |

**Handshake:**

1. Create the policy and result pipes.
2. Spawn the core with the pipes mapped to fds 3 and 4.
3. Write the full policy and close fd 4, while concurrently reading fd 3 and waiting for exit (so a core that exits early cannot cause a deadlock).
4. Emit `Phase::Running` once the policy has been delivered.

## 2.8 Phase events

| Event | Emitted when |
|---|---|
| `Preparing` | After the job boundary, before the workspace is created |
| `Running` | After the core is spawned and the policy is delivered |

`Running` is an approximation: it includes the core's own sandbox setup time. Events are best-effort; a full or closed channel never blocks a run.

## 2.9 Outer supervision

| Rule | Value |
|---|---|
| Backstop timeout | policy `time_ms` + `outer_margin_ms` (default 5000) |
| On backstop expiry | `SIGTERM`, wait 2 s, then `SIGKILL`; failure kind `core_hung` |
| On cancellation | `SIGTERM` to the core; wait up to `cancel_grace_ms` (default 5000) for its `cancelled` result; then `SIGKILL` |
| After any `SIGKILL` | Fallback cleanup: write `1` to the job's `cgroup.kill`, wait for `populated 0` (bounded), remove the cgroup |
| Cancellation before the core is spawned | No core is started; the outcome is `cancelled` with a synthesized result |

## 2.10 Interpreting the core

| Core exit | Result JSON | Meaning | Library result |
|---|---|---|---|
| 0 | valid | Normal run, verdict inside | `Ok(RunOutcome)` |
| 70 | valid `internal_error` | A setup step failed | `Err(Internal)` with the step |
| 71 | valid or absent | Bad arguments or policy | `Err(Internal)` (a library bug) |
| 72 | valid | Environment unsupported | `Err(Unsupported)` |
| Killed by signal, other code | any | Core crashed | `Err(Internal)`, kind `core_crash` |
| 0 | missing or invalid | Contract violation | `Err(Internal)`, kind `contract_violation` |
| Backstop expired | n/a | Core hung | `Err(Internal)`, kind `core_hung` |

**Result validation** (any failure becomes `contract_violation`):

1. Valid JSON, at most 64 KiB, exactly one object.
2. `schema` equals the supported version.
3. All required fields present and typed; no unknown fields.
4. Core exit 0 requires a status other than `internal_error`; exit 70 requires `internal_error`.
5. `stdout_bytes` and `stderr_bytes` match the real file sizes.
6. Output files are never parsed as control data.

## 2.11 Compile-and-run flows

For a `flow` profile (for example `cpp`):

1. Run step 1 (`cpp-compile`) with the request's files and an `outputs/` directory the core binds for artifacts.
2. If step 1 returns any verdict other than `ok`, skip step 2 and set the flow verdict: `compile_error` for `runtime_error`, `timeout`, `memory_limit`, `output_limit`, and `policy_violation`; `cancelled` stays `cancelled`; setup failures stay errors.
3. If step 1 is `ok`, copy only the artifacts named in `artifacts` into step 2's input.
4. Run step 2 (`cpp-run`) with the original stdin and argv.
5. The flow's final verdict is step 2's verdict.

Each step has its own policy, limits, and output files. `RunOutcome.steps` lists every executed step. The audit record covers the whole job (one record, with a `steps` array).

## 2.12 Run outcome

| Field | Meaning |
|---|---|
| `job_id` | The job ID |
| `result` | The last executed step's validated result; `status` may be `compile_error` |
| `steps` | List of `{profile, verdict, time_ms, cpu_ms, peak_mem_kb}` |
| `clamped` | List of clamps from resolution |
| `stdout`, `stderr` | Output references (`path`, `size`, `truncated`) of the last executed step |
| `audit` | `{id, written, error, recovered}` |

Errors after the boundary carry the same `job_id` and `audit` fields, plus `{kind, step, message}`.

## 2.13 Audit duties

| Rule | Behavior |
|---|---|
| When | Once per job, after the verdict is final (success, error, or cancellation) |
| Not for | `Usage` errors (no job exists) |
| Source of fields | The validated result, the policies, and the request, never program output |
| Content | As specified for `audit` (hashes of argv and policy, effective limits, clamps, verdict, metrics, versions, source, client, steps) |
| Never recorded | stdin, file contents, program output, environment values, tokens |
| Write failure | Retry once; if it still fails, return `audit.written = false` with the reason; the run result is unaffected |
| `audit = Off` | No record; `audit.written = false`, `error = disabled` |
| Required audit unwritable at `run` start | Not checked per run; `check_audit_writable` is the caller's startup check |

## 2.14 Error model

| Variant | When | Carries | `CLI` maps to | `API` maps to |
|---|---|---|---|---|
| `Usage` | Before the job boundary | `code`, `field`, `message` | exit 2 | `400` or `422` |
| `Unsupported` | Core exit 72 | `job_id`, `audit`, `step`, `message` | exit 5 | job `failed` |
| `Internal` | Core exit 70 or 71, crash, hang, contract violation, workspace error | `job_id`, `audit`, `kind`, `step`, `message` | exit 4 | job `failed` |

Cancellations and every verdict from the sandbox are `Ok(RunOutcome)`, never errors.

**Usage codes:** `unknown_profile`, `profile_not_runnable`, `invalid_argv`, `invalid_env`, `invalid_file`, `input_too_large`, `below_minimum`, `limit_clamped_strict`, `degraded_not_allowed`, `audit_off_not_allowed`.

## 2.15 Probe, sweep, recovery, removal

| Operation | Behavior |
|---|---|
| `probe()` | Runs `sandrunner-core probe` and adds library checks: profile directory loads, every runnable profile's `rootfs` exists, workspace base is writable, audit target is writable; reports every check, never stops at the first failure |
| `startup_sweep(live)` | For each `sandrunner-*` cgroup not in `live`: kill, wait for `populated 0` (bounded), remove. For each job directory not in `live`: remove. Returns counts and failures; any failure to clean returns an error, and the `API` then refuses to start |
| `recover_audit(ids)` | For each ID, rebuild the record from `meta.json`, `policy.json`, and `result.json` in the workspace, mark it `recovered: true`; if files are missing, write a record marked `incomplete: true`; return a result per ID |
| `remove_workspace(id)` | Validates the ID format, removes the directory without following symlinks; removing a missing directory succeeds |

## 2.16 Library configuration

| Key | Default | Meaning |
|---|---|---|
| `profile_dir` | `/etc/sandrunner/profiles` | Where profiles live |
| `core_path` | `/usr/libexec/sandrunner-core` | Absolute path of the core |
| `workspace.base_dir` | `/var/lib/sandrunner/jobs` (service), `$XDG_RUNTIME_DIR/sandrunner` (CLI) | Workspace parent |
| `workspace.dir_mode` | `0700` | Permissions |
| `workspace.max_files`, `max_file_bytes`, `max_total_bytes` | 32, 1 MiB, 8 MiB | Upload caps |
| `stdin_max` | 1 MiB | Stdin cap |
| `cgroup_base` | auto-detect via `probe` | Delegated cgroup subtree |
| `outer_margin_ms` | 5000 | Backstop margin |
| `cancel_grace_ms` | 5000 | Wait for the core's cancel result |
| `result_max_bytes` | 65536 | Result JSON cap |
| `policy_max_bytes` | 1 MiB | Policy cap |
| `allow_degraded` | false | Whether `no_cgroup` may be honored |
| `audit.path`, `audit.sync`, `audit.required` | per `audit` domain | Passed through |

## 2.17 Output handling

An output reference is `{path, size, truncated}`. The library never reads program output into memory itself, except to check sizes. Callers read the files in chunks. Output is untrusted bytes: any decision based on it (verdict, state, audit) is forbidden.

---

# 3) Technical requirements

## 3.1 Structure

| Item | Requirement |
|---|---|
| Crate | `sandrunner-lib`; modules `config`, `request`, `resolve`, `workspace`, `spawn`, `supervise`, `validate`, `flow`, `audit_record`, `sweep`, `probe`, `error` |
| Handle | `Sandrunner` is `Send + Sync`, cheap to clone (`Arc` inside), holds loaded profiles and config; no global mutable state |
| Async | `tokio`; filesystem work that can block uses `spawn_blocking` |

## 3.2 Public interface

```rust
impl Sandrunner {
    pub fn new(cfg: LibConfig) -> Result<Self, InitError>;
    pub async fn run(&self, req: RunRequest, cancel: CancellationToken,
                     phases: Option<mpsc::Sender<Phase>>) -> Result<RunOutcome, RunError>;
    pub fn list_profiles(&self) -> Vec<ProfileSummary>;
    pub fn show_profile(&self, name: &str) -> Result<ProfileView, UsageError>;
    pub async fn probe(&self) -> ProbeReport;
    pub fn versions(&self) -> Versions;
    pub async fn remove_workspace(&self, id: &JobId) -> Result<(), WorkspaceError>;
    pub async fn startup_sweep(&self, live: &HashSet<JobId>) -> Result<SweepReport, SweepError>;
    pub async fn recover_audit(&self, ids: &[JobId]) -> Vec<RecoveryResult>;
    pub async fn check_audit_writable(&self) -> Result<(), AuditError>;
}
```

The free functions in the earlier `API` text are methods on this handle.

## 3.3 Resolution and hashing

| ID | Requirement |
|---|---|
| LIB-T1 | `sandrunner-profiles` holds merge, clamp, floor check, and inheritance as pure functions with property tests (merged limits never exceed ceilings; inheritance cycles never loop; unknown keys are rejected) |
| LIB-T2 | TOML parsed with `serde` and `deny_unknown_fields` |
| LIB-T3 | `argv_hash` uses SHA-256 over a length-prefixed encoding (`["a b"]` differs from `["a","b"]`); `policy_hash` uses SHA-256 over a canonical (sorted-key) JSON encoding |
| LIB-T4 | The verdict classification for flows is a pure function with a table test |

## 3.4 Workspace safety

| ID | Requirement |
|---|---|
| LIB-T5 | All workspace file operations use directory descriptors and `O_NOFOLLOW` (through `rustix` or `cap-std`); no path string is joined and trusted |
| LIB-T6 | Input sources are checked with `fstat` on the opened descriptor, not `stat` followed by `open` |
| LIB-T7 | `remove_workspace` validates the ID against `^j_[0-9a-f]{32}$` before touching the filesystem and never follows symlinks |
| LIB-T8 | Ephemeral cleanup runs in `Drop` of the outcome and is also covered by a scope guard on every error path |

## 3.5 Spawning

| ID | Requirement |
|---|---|
| LIB-T9 | A `CoreRunner` trait wraps process control; `ProcessCoreRunner` is the real implementation and `FakeCoreRunner` returns canned exits and results |
| LIB-T10 | `tokio::process::Command` with explicit argv, cleared environment, `kill_on_drop(true)`, no shell |
| LIB-T11 | Pipes use `tokio::net::unix::pipe` (async, no `unsafe`) for the policy and result channels |
| LIB-T12 | Mapping the pipes to fds 3 and 4 and closing every other fd uses `pre_exec` with only async-signal-safe calls (`dup2`, `close_range`). This is the **only** `unsafe` code in the crate, in the `spawn` module, with a written safety argument |
| LIB-T13 | The crate uses `#![deny(unsafe_code)]`, with a single `#[allow]` on that module |
| LIB-T14 | Policy writing, result reading (capped at `result_max_bytes` + 1), and waiting run in one `tokio::select!` so no step can block the others |

## 3.6 Supervision and cancellation

| ID | Requirement |
|---|---|
| LIB-T15 | Backstop timer, cancellation token, and process exit are raced in a single `select!` |
| LIB-T16 | `SIGTERM` is sent through a safe signal wrapper (`rustix`); `SIGKILL` through `Child::start_kill` |
| LIB-T17 | Fallback cleanup (`cgroup.kill`, wait, `rmdir`) is bounded in time and reports failure in the error rather than hanging |
| LIB-T18 | A cancellation received while resolving or preparing is checked at each phase boundary |

## 3.7 Validation and errors

| ID | Requirement |
|---|---|
| LIB-T19 | Result parsing uses `serde` with `deny_unknown_fields` and a schema check; the 64 KiB cap is enforced while reading |
| LIB-T20 | Errors use `thiserror`, one enum per category, no `String`-typed error codes inside the library |
| LIB-T21 | Error text never contains file system paths from outside the workspace or content from program output |

## 3.8 Audit integration

| ID | Requirement |
|---|---|
| LIB-T22 | The library depends on an `AuditSink` trait with `append`, `check_writable`; production uses the `audit` domain implementation, tests use an in-memory and a failing sink |
| LIB-T23 | The audit record is built by one function from the validated result, policies, and request fields; a snapshot test fails if a field is added without a schema decision |

## 3.9 Observability

| ID | Requirement |
|---|---|
| LIB-T24 | `tracing` spans carry `job_id`, `profile`, and `step`; never log stdin, file contents, program output, argv values, or environment values |
| LIB-T25 | Core diagnostics from fds 1 and 2 are captured up to 16 KiB and logged only at `debug` level |

## 3.10 Non-functional

| ID | Requirement |
|---|---|
| LIB-T26 | Library overhead per job (resolution, workspace, validation, audit), excluding the core, under 20 ms on a typical machine |
| LIB-T27 | Many concurrent `run` calls are safe; no shared mutable state except through the audit sink |
| LIB-T28 | No blocking filesystem call on an async worker thread |

## 3.11 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Merge, clamp, floor, file-name validation, hashing, flow verdicts, exit interpretation | `cargo test` |
| Property | Merged limits never exceed ceilings; validators never accept `..`, absolute paths, or NUL | `proptest` |
| Component | `run` against `FakeCoreRunner` for each row of 2.10 | tokio test |
| Spawn mechanics | A stub core script verifies fds: only 0, 1, 2, 3, 4 are open; the result channel is separate | integration |
| Contract | Stub core emits malformed, oversized, duplicate, and mismatched results; each becomes `contract_violation` | integration |
| Cancellation | Cancel before spawn, during setup, during run; core ignoring `SIGTERM` is killed after the grace period | integration |
| Audit | Failing sink: retry once, then `written = false`; exactly one record per job over 200 mixed runs | component |
| Recovery and sweep | Workspaces and fake cgroup directories left behind by a "crashed" run are cleaned or recovered | integration |
| Flow | Compile ok, compile error, compile timeout, artifact copy rules | component |
| Real core | The same suite against the real core, skipped with a visible reason if unsupported | integration |

## 3.12 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.4 step 5 | `--mem 100K` gives `Usage` `below_minimum`, not a raised value |
| 2.4 step 6 | Request 2 GB against a 512 MB ceiling: clamp recorded; with `strict_limits`, `Usage` |
| 2.6 | A file named `../x` is rejected; no file appears outside the workspace |
| 2.10 | Stub core exits 0 with an empty result: `Err(Internal)`, kind `contract_violation`, an audit record exists |
| 2.9 | Stub core sleeps forever: `core_hung` after `time_ms` + margin, no cgroup left |
| 2.13 | Failing sink: outcome still returned, `audit.written = false` |
| 3.5 LIB-T12 | A test reads `/proc/self/fd` inside the stub and expects exactly the fds in 2.7 |

---

# 4) Sequence diagrams

The diagrams show the library with its three neighbors: the caller (`CLI` or `API`), `sandrunner-core`, and `audit`. The filesystem steps (workspace, resolution) are shown as steps on the library's own lifeline.

The first diagram is the normal single-step run.

The second diagram covers three cases where the run stops early or fails: a usage error before the job exists, a core that hangs, and an audit write that fails.

The third diagram covers the special flows: cancellation during a run, a successful compile-and-run flow, and a compile error.

The key rule in these diagrams is that `Ok` means the sandbox ran the program and reached a verdict, while `Err` means it did not. Cancellations and `compile_error` are `Ok`. A core that hangs or crashes is an `Err`, but it still gets an audit record.

---

# Open decisions for this domain

| # | Question | My recommendation |
|---|---|---|
| D15 | Compile-and-run is a `flow` profile (`kind = "flow"`, `steps`, `artifacts`); the audit record becomes one per job with a `steps` array | Yes. This adds a `steps` field to the audit schema, which the `audit` domain must include |
| D16 | The library exposes a handle `Sandrunner` created once (loads profiles eagerly, an invalid profile directory fails startup) instead of free functions | Yes. This replaces the free-function signatures I wrote in the `API` text |
| D17 | Error model: `Ok(RunOutcome)` for every sandbox verdict, `Err(Usage \| Unsupported \| Internal)` when the sandbox did not run. Errors after the job boundary carry `job_id` and `audit` | Yes. This corrects my `CLI` text, which said the outcome might contain a synthesized `internal_error`; it will not |
| D18 | `Phase::Running` is emitted when the core is spawned and the policy delivered, so it includes the core's setup time | Yes for now. A precise signal would need a second event channel from the core |
| D19 | `RunRequest.job_id` is optional: the `API` supplies the ID it created at `Queued`, the `CLI` lets the library generate one | Yes. Otherwise the `API` could not create the store record before running |
| D20 | One `unsafe` module (`pre_exec` fd mapping) in an otherwise `#![deny(unsafe_code)]` crate | Yes, with a written safety argument and the fd-leak test in 3.11 |
| D21 | Workspace modes: `Ephemeral` (CLI, removed on drop) and `Retained` (API); CLI start also removes ephemeral workspaces of dead processes | Yes |
| D22 | No audit record for `Usage` errors; audit starts at the job boundary | Yes. It matches the earlier decision that bad CLI input and `429` produce no job record |
| D23 | The workspace file layout is internal (`steps/<n>/...`), callers see only output references | Yes. It changes the flat layout from the earlier requirements |

## What this creates for other domains

| Domain | Requirement |
|---|---|
| `sandrunner-core` | Must support `--policy-fd` and `--result-fd`; a `probe` subcommand returning JSON; a writable `outputs_dir` bind for flow artifacts; `SIGTERM` handling that kills the cgroup and returns a `cancelled` result; and the exit codes 0, 70, 71, 72 |
| `audit` | Must provide `append`, `check_writable`, and a record schema with `steps`, `source`, `recovered`, and `incomplete` fields |
| `jobs-store` | No new requirements from this domain (the library never touches it) |
| `CLI`, `API` | Align with D16, D17, and D19 (handle, error model, optional job ID) |

