Confirmed: D1 to D7 are accepted as recommended. That means the library crate is `sandrunner-lib`, the CLI has no `serve` command (the service is the separate `sandrunnerd` binary), and audit and `job` client commands stay out of the MVP. It also means `Ctrl+C` exits with 130, there is no live output streaming, and there is no exit-code passthrough.

# `API` domain requirements

The `API` is the HTTP front-end and scheduler. It ships as the binary `sandrunnerd`, in a crate I propose to call `sandrunner-api`. Open decisions are listed at the end.

---

# 1) General

## 1.1 Purpose

The `API` lets programs submit untrusted code over HTTP, tracks each job from submission to a final state, and serves results. It owns everything about many jobs at once: authentication, queueing, concurrency, state, cancellation, and cleanup scheduling. It does not sandbox anything and it does not write audit records.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| HTTP endpoints, request validation, error format | Resolving profiles, clamping to ceilings, building the policy (`sandrunner` library) |
| Authentication, client identity, per-client visibility | Creating workspaces, spawning `sandrunner-core`, validating results (`sandrunner` library) |
| Bounded queue, concurrency cap, scheduling | Namespaces, seccomp, cgroups (`sandrunner-core`) |
| Job state machine decisions and cancellation | Storing records (`jobs-store` persists; `API` decides) |
| Startup checks, sweeper orchestration, graceful shutdown | Writing audit records (`sandrunner` library only) |
| Retention scheduling, metrics, health endpoints | Terminal rendering, flags (`CLI`) |

## 1.3 Clients

| Client | Typical use |
|---|---|
| Judge or grader backend | Submit a solution per test case, poll, read verdict |
| CI job | Submit untrusted test scripts, wait for the verdict |
| "Run snippet" web feature | Submit and display output safely |
| Operator | Check health and metrics, read effective profiles |

All clients are untrusted: any request field can be hostile.

## 1.4 Dependencies

| Depends on | For |
|---|---|
| `sandrunner` library | One call per job (`run`), plus workspace removal, sweeping, audit recovery, probe |
| `jobs-store` | Persisting job records and state history |

The `API` does not depend on `sandrunner-core` or `audit` directly.

## 1.5 Design principles

1. **Accept fast, run later.** `POST /v1/jobs` returns as soon as the job is recorded; running happens in the background.
2. **One authority per fact.** Limits are enforced by the core, policy by the library, state transitions by the store's compare-and-set; the `API` coordinates and never duplicates.
3. **Untrusted everywhere.** Request bodies, file names, and program output are data, never control.
4. **Fail closed at startup.** If the environment, the audit file, or the store is unusable, the service refuses to start.
5. **Bounded everything.** Body size, queue length, per-client queue share, output returned inline, and time spent in each phase all have caps.

## 1.6 Process and naming

| Item | Name |
|---|---|
| Binary | `sandrunnerd` |
| Crate | `sandrunner-api` (library plus thin `main`) |
| Config file | `sandrunnerd.toml` (the "service config") |
| Workspace settings | Section `[workspace]` of the service config |

---

# 2) Functional requirements

## 2.1 Endpoint list

All paths are under `/v1`.

| Method + Path | Auth | Description | Success | Errors |
|---|---|---|---|---|
| `POST /v1/jobs` | token | Submit a job | `202` + `Location` header | `400`, `401`, `413`, `415`, `422`, `429`, `503` |
| `GET /v1/jobs/{id}` | token | State, timestamps, queue position | `200` | `401`, `404` |
| `GET /v1/jobs/{id}/result` | token | Verdict, metrics, inline output | `200` | `401`, `404`, `409` |
| `GET /v1/jobs/{id}/output/{stdout\|stderr}` | token | Full captured stream as bytes | `200` | `401`, `404`, `409` |
| `DELETE /v1/jobs/{id}` | token | Cancel an active job, or delete a finished job's data | `200`, `202`, or `204` (2.7) | `401`, `404` |
| `GET /v1/profiles` | token | Profiles with defaults and ceilings | `200` | `401` |
| `GET /healthz` | none | Process is alive | `200` | none |
| `GET /readyz` | none | Ready to accept jobs; reasons visible only to an admin token | `200` or `503` | none |
| `GET /metrics` | admin token | Prometheus text | `200` | `401`, `403` |

## 2.2 `POST /v1/jobs`

**Request** (`Content-Type: application/json`, anything else gives `415`):

| Field | Type | Required | Rules |
|---|---|---|---|
| `profile` | string | yes | Must exist, else `422` |
| `argv` | string array | no | Defaults to the profile's `argv_default`; no NUL; max 64 entries, 4 KiB each |
| `files` | object | no | Map of `name` to `{"text": "..."}` or `{"base64": "..."}`; names per 2.2.1 |
| `stdin` | object | no | `{"text": "..."}` or `{"base64": "..."}`; max `stdin_max` |
| `limits` | object | no | Optional overrides: `time_ms`, `cpu_ms`, `mem_bytes`, `pids`, `output_bytes`, `fsize_bytes`, `workdir_bytes` |
| `env` | object | no | Max 32 vars; names `[A-Za-z_][A-Za-z0-9_]*` |
| `net` | string | no | `none` or `loopback`; anything else is `422` |
| `strict_limits` | bool | no | If true, a clamp makes the request `422` instead of a warning |

Unknown fields are rejected with `400`. There is no field to enable degraded mode; degraded runs are an operator setting (2.12), never a client choice.

**Response `202`:** `{"id":"j_…","state":"queued","links":{"self":"/v1/jobs/j_…","result":"/v1/jobs/j_…/result"}}` plus header `Location: /v1/jobs/j_…`.

### 2.2.1 Input checks done by the API

| Check | Limit | Failure |
|---|---|---|
| Body size | `max_body_bytes` (default 12 MiB) | `413` |
| File count | 32 | `400` |
| Per file / total size | 1 MiB / 8 MiB | `413` |
| File names: relative, no `..`, no NUL, no leading `-`, max 255 bytes, safe charset, no duplicates | n/a | `400` |
| JSON depth and string length | bounded (depth 8) | `400` |

These are cheap early checks. The `sandrunner` library repeats them and is the final authority.

## 2.3 `GET /v1/jobs/{id}`

Returns `id`, `state`, `profile`, `created_at`, `started_at`, `finished_at`, `state_history`, `cancel_requested`, and `queue_position` (only while `queued`). Another client's job ID returns `404`, the same as an unknown ID.

## 2.4 `GET /v1/jobs/{id}/result`

| Job state | Response |
|---|---|
| `queued`, `preparing`, `running` | `409` with the current state |
| `finished` | `200` with the result object below |
| `failed` | `200`, `result` is `null`, `error` filled |
| `cancelled` | `200`, `result` may carry partial metrics, `state` is `cancelled` |

**Result object:**

| Field | Meaning |
|---|---|
| `id`, `state` | Job ID and final state |
| `result` | Validated result: `status` (verdict), `exit`, `signal`, `time_ms`, `cpu_ms`, `peak_mem_kb`, `oom_killed`, `degraded`, truncation flags |
| `error` | Service-side failure: `{step, message}`, otherwise `null` |
| `clamped` | List of `{field, requested, applied}` |
| `stdout`, `stderr` | Inline content, up to `inline_output_bytes` (default 64 KiB) each |
| `encoding` | `utf8` or `base64` |
| `output_truncated_inline` | True if more exists at the `output` endpoint |
| `audit` | `{id, written}` |
| `state_history` | Transitions with timestamps |

## 2.5 `GET /v1/jobs/{id}/output/{stdout|stderr}`

Returns raw captured bytes, `Content-Type: application/octet-stream`, `Content-Disposition: attachment`, and `X-Content-Type-Options: nosniff`, so a browser never renders hostile output as a page. `409` until the job is terminal.

## 2.6 Job states and transitions

| From | To | Trigger | Decided by |
|---|---|---|---|
| (none) | `queued` | `POST` accepted and recorded | `API` |
| `queued` | `preparing` | Concurrency slot acquired | scheduler |
| `preparing` | `running` | The `sandrunner` library reports phase `Running` | `API`, on library event |
| `running` | `finished` | Outcome returned with a valid result (any verdict) | `API` |
| `queued`, `preparing`, `running` | `failed` | Library error, queue timeout, or restart recovery | `API` |
| `queued`, `preparing`, `running` | `cancelled` | `DELETE` or shutdown | `API` |

`finished`, `failed`, and `cancelled` are terminal. The transition table lives in a shared types crate; `API` requests each transition, and `jobs-store` accepts it only if the current state matches (compare-and-set). Any other transition is rejected.

## 2.7 `DELETE /v1/jobs/{id}`

| Job state | Behavior | Response |
|---|---|---|
| `queued` | Remove from the queue, transition to `cancelled` | `200` with the new state |
| `preparing`, `running` | Set `cancel_requested`, signal cancellation, return immediately; the final state appears by polling | `202` with `cancel_requested: true` |
| Terminal | Delete the record and workspace (the audit record stays) | `204` |

Cancelling twice is not an error: the second call returns the same `202` or `200`.

## 2.8 Queue and concurrency

| Rule | Default |
|---|---|
| Queue is FIFO | yes |
| Queue capacity | 100 jobs in `queued` |
| Concurrent running jobs | number of CPU cores (`concurrency`) |
| Per-token queued jobs | 20 (`token_queue_limit`) |
| Global queue full | `429`, code `queue_full`, header `Retry-After: 5` |
| Per-token limit hit | `429`, code `token_queue_full` |
| Max time in queue | 10 minutes; then `failed` with reason `queue_timeout` |
| Queue position | exposed on `GET /v1/jobs/{id}` |

## 2.9 Authentication and visibility

| Rule | Behavior |
|---|---|
| Scheme | `Authorization: Bearer <token>` |
| Token source | Service config lists tokens as `name`, SHA-256 hash, `role` (`client` or `admin`), optional per-token queue limit |
| Missing or wrong token | `401` with code `unauthorized`, no hint about which part failed |
| Visibility | A `client` token sees only its own jobs; an `admin` token sees all |
| `client` identity | Token `name`, passed to the `sandrunner` library for the audit record |
| No tokens configured | Refuses to start, unless `auth.disabled = true` **and** the listen address is loopback |
| Unauthenticated endpoints | `/healthz` and `/readyz` only |

## 2.10 Error format

Every error body is `{"error":{"code":"<machine_code>","message":"<text>","request_id":"<id>"}}`.

| HTTP | Codes |
|---|---|
| `400` | `invalid_json`, `unknown_field`, `invalid_file_name`, `too_many_files`, `invalid_value` |
| `401` | `unauthorized` |
| `404` | `not_found` |
| `409` | `not_finished` |
| `413` | `body_too_large`, `file_too_large` |
| `415` | `unsupported_media_type` |
| `422` | `unknown_profile`, `limit_clamped_strict`, `invalid_net` |
| `429` | `queue_full`, `token_queue_full` |
| `503` | `not_ready`, `store_unavailable`, `audit_unavailable`, `shutting_down` |
| `500` | `internal` (no internals in the message; details only in the log) |

## 2.11 Startup, shutdown, and recovery

**Startup order** (any failure: log the reason, exit with a non-zero code, never serve):

1. Load and validate the service config.
2. Ask the `sandrunner` library to probe the environment (core binary exists, user namespaces, cgroup delegation).
3. Ask the library to check that the audit file is writable.
4. Open `jobs-store`.
5. Sweep: jobs left in `queued`, `preparing`, or `running` from a previous run become `failed` with reason `service_restarted`; the library removes stale `sandrunner-*` cgroups and workspaces that belong to no live job; the library writes audit records for terminal jobs flagged `audit_written = false`.
6. Start the scheduler and retention task.
7. Bind the listener.

**Graceful shutdown** (`SIGTERM`, `SIGINT`):

1. Stop accepting new jobs (`503 shutting_down`); `/readyz` goes `503`.
2. Queued jobs become `cancelled` (reason `shutdown`).
3. Running jobs get `shutdown_grace` (default 30 s) to finish; after that they receive cancellation.
4. Wait for all outcomes, then exit 0.

**Process exit codes:** `0` clean shutdown, `2` invalid config or arguments, `4` startup check failed, `5` environment unsupported.

## 2.12 Service config

| Section | Key | Default | Meaning |
|---|---|---|---|
| `[server]` | `listen` | `127.0.0.1:8080` | Address or `unix:/path` |
| | `max_body_bytes` | 12 MiB | Request cap |
| | `request_timeout_secs` | 10 | Per-request handler limit (not the job time) |
| | `shutdown_grace_secs` | 30 | See 2.11 |
| `[auth]` | `tokens` | none | List of `{name, sha256, role, queue_limit}` |
| | `disabled` | false | Only allowed on loopback |
| `[queue]` | `capacity` | 100 | Global |
| | `concurrency` | CPU cores | Running jobs |
| | `token_queue_limit` | 20 | Per token |
| | `max_wait_secs` | 600 | Queue timeout |
| `[results]` | `inline_output_bytes` | 65536 | Per stream in the result object |
| `[workspace]` | `base_dir`, `dir_mode`, `max_files`, `max_file_bytes`, `max_total_bytes`, `retention_secs` | see earlier workspace settings | Passed to the library |
| `[audit]` | `path`, `required`, `sync` | `required = true` | Passed to the library |
| `[runtime]` | `core_path`, `profile_dir`, `allow_degraded` | `allow_degraded = false` | Passed to the library |

`sandrunnerd` also accepts `--config <file>` (required), `--listen <addr>` (override), `--check-config` (validate and exit), and `--version`.

## 2.13 Retention

A background task every minute removes terminal jobs older than `retention_secs` (default 1 h): it asks the library to delete the workspace first, then deletes the record from `jobs-store`. Audit records are never touched. Running jobs are never removed.

## 2.14 Observability

| Item | Requirement |
|---|---|
| Logs | Structured JSON via `tracing`, every line in a request or job span carries `request_id` and `job_id`; never log tokens, stdin, uploaded files, or program output |
| Request ID | Taken from `X-Request-Id` if valid, otherwise generated; echoed in the response header and error body |
| Metrics | `sandrunner_jobs_total{verdict}`, `sandrunner_jobs_in_state{state}`, `sandrunner_queue_depth`, `sandrunner_running`, `sandrunner_submit_seconds`, `sandrunner_run_seconds`, `sandrunner_audit_write_failures_total`, `sandrunner_http_requests_total{route,status}` |

## 2.15 Readiness

`/readyz` returns `200` only when: startup checks passed, audit last write succeeded, `jobs-store` responds, and the service is not shutting down. On `503`, only an admin token receives the failing reasons in the body.

---

# 3) Technical requirements

## 3.1 Code structure

| Item | Requirement |
|---|---|
| Crate | `sandrunner-api` (library) with a thin `main` producing the binary `sandrunnerd` |
| Modules | `config`, `auth`, `routes/{jobs,profiles,health,metrics}`, `middleware`, `scheduler`, `lifecycle` (startup, shutdown, sweeper), `retention`, `error`, `state` (shared application state) |
| Frameworks | `axum`, `tokio`, `tower`, `tower-http`, `serde`, `tracing`, a Prometheus client crate |
| Unsafe code | Forbidden |

## 3.2 Interface to the `sandrunner` library

```rust
pub enum Phase { Preparing, Running }

pub async fn run(
    req: RunRequest,
    cancel: CancellationToken,
    phases: mpsc::Sender<Phase>,   // library reports when the core has been spawned
) -> Result<RunOutcome, RunError>;

pub async fn remove_workspace(job_id: &JobId) -> Result<(), WorkspaceError>;
pub async fn startup_sweep(live: &HashSet<JobId>) -> SweepReport;
pub async fn recover_audit(unwritten: &[JobId]) -> Vec<RecoveryResult>;
pub async fn check_audit_writable() -> Result<(), AuditError>;
pub async fn probe() -> ProbeReport;
```

This requires the `sandrunner` library to emit phase events; `API` cannot know the moment the core starts otherwise (open decision D9).

## 3.3 Interface to `jobs-store`

| ID | Requirement |
|---|---|
| API-T1 | `API` depends on the `JobStore` trait only; `InMemoryStore`, `SqliteStore`, and a test fake are injected at startup |
| API-T2 | Every transition is a store call `transition(id, from, to)`; the `API` never writes state any other way |
| API-T3 | No lock or store transaction is held across an `await` of the library call |
| API-T4 | Store errors map to `503 store_unavailable`, with details only in the log |

## 3.4 Request pipeline

| ID | Requirement |
|---|---|
| API-T5 | `tower` layer order: request ID, tracing, body-size limit, timeout, authentication, routing |
| API-T6 | JSON extractors use `deny_unknown_fields`; a custom rejection converts every extractor failure into the standard error body |
| API-T7 | Token comparison uses constant-time equality on SHA-256 digests; the config stores digests, never plaintext tokens |
| API-T8 | File names validated by a shared function used for both the early check and tests |
| API-T9 | Base64 decoding checks the decoded size limit before allocating |

## 3.5 Scheduler

| ID | Requirement |
|---|---|
| API-T10 | A bounded `mpsc` queue feeds a dispatcher task; a `tokio::sync::Semaphore` with `concurrency` permits limits running jobs |
| API-T11 | One tokio task per running job owns: its permit, its `CancellationToken`, its phase receiver, and the final transition |
| API-T12 | A shared map `job_id → CancellationToken` (behind a short-lived lock) lets `DELETE` signal a running job |
| API-T13 | A queued job cancelled before dispatch is removed from the queue and never receives a permit |
| API-T14 | The terminal transition is attempted exactly once per job; a race between `DELETE` and completion is resolved by the store's compare-and-set, and the loser's request returns the current state |
| API-T15 | A panic inside a job task is caught, the job becomes `failed` with reason `internal`, and the permit is released (permits are held by RAII guards) |

## 3.6 Lifecycle

| ID | Requirement |
|---|---|
| API-T16 | Startup follows 2.11 as one sequential function; each step returns a typed error mapped to the process exit codes |
| API-T17 | Shutdown uses `axum`'s graceful shutdown for the listener plus a shutdown token shared by the scheduler |
| API-T18 | Retention and queue-timeout watchers are tasks tied to the shutdown token |

## 3.7 Security

| ID | Requirement |
|---|---|
| API-T19 | Default listen address is loopback; binding a non-loopback address with `auth.disabled = true` is a config error |
| API-T20 | TLS is not terminated by `sandrunnerd`; the documentation requires a reverse proxy or loopback or a Unix socket for any remote use |
| API-T21 | Output endpoints always send `nosniff` and `attachment`; no endpoint reflects client input into HTML |
| API-T22 | Error messages never include file system paths, token names of other clients, or launcher internals |
| API-T23 | The service runs as a dedicated non-root user; it needs write access only to the job base directory, the audit file, and its cgroup subtree |
| API-T24 | Per-token queue limits and the global capacity bound memory used by pending requests |

## 3.8 Non-functional

| ID | Requirement |
|---|---|
| API-T25 | `POST /v1/jobs` p95 latency under 50 ms for a 100 KiB body with an idle store (excluding queue wait) |
| API-T26 | Memory is bounded by queue capacity times maximum request size, documented in the operations guide |
| API-T27 | Behavior under load is deterministic: when full, reject with `429`, never block the accept loop |
| API-T28 | The HTTP schema is documented in an OpenAPI file kept in sync by a test that compares it with the routes |

## 3.9 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Config parsing and validation, token hashing, name validation, error mapping, transition table | `cargo test` |
| Property | Name validator never accepts `..`, absolute, or NUL; limits in the request never produce a panic | `proptest` |
| Component | Every route and every error code, using a fake `sandrunner` library and `InMemoryStore` | `tower::ServiceExt::oneshot` |
| Concurrency | 200 submissions with `concurrency = 4`: never more than 4 running at once (counted inside the fake), all reach terminal states | tokio test |
| Race | `DELETE` racing with completion, repeated 1000 times, final state always valid, history has no gaps | tokio test |
| Lifecycle | Kill and restart with the SQLite store: active jobs become `failed: service_restarted` | integration |
| Startup | Unwritable audit file, missing core, unsupported environment: each refuses to start with the right exit code | integration |
| Security | Wrong token, another client's job ID, oversized body, hostile file names, program output that looks like HTML | component |
| Integration | Real `sandrunner` library and core, skipped with a visible reason if the environment is unsupported | integration |
| Contract | OpenAPI file matches the routes | test |

## 3.10 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.2 unknown field | Body with `{"profil":"python"}` returns `400 unknown_field` |
| 2.8 queue full | Fill the queue with a blocking fake; the next `POST` returns `429` with `Retry-After` |
| 2.9 visibility | Client A requests client B's job ID and gets `404`, byte-identical to a random ID |
| 2.7 cancel running | `DELETE` returns `202`; polling reaches `cancelled`; the fake saw the cancellation signal |
| 2.11 shutdown | `SIGTERM` with 3 running and 5 queued: queued become `cancelled`, running finish or are cancelled after the grace period |
| 3.5 API-T14 | Race test above |

---

# 4) Sequence diagrams

Two diagrams cover the `API` boundary. They show only the domains the `API` talks to directly: the client, `jobs-store`, and the `sandrunner` library. The core, kernel, and audit stay hidden inside the library.

The first diagram is the normal flow, from submission to reading the result.

The second diagram covers the alternative paths: queue full, cancel while queued, cancel while running, and a library error.

Case C deserves a note. `DELETE` on a running job answers before the job has actually stopped, so a client that needs certainty must poll until a terminal state appears.

---

# Open decisions for this domain

| # | Question | My recommendation |
|---|---|---|
| D8 | Version prefix `/v1` on all paths (this changes the earlier unprefixed endpoint table) | Yes. It is cheap now and expensive to add later |
| D9 | The `sandrunner` library emits `Phase` events (`Preparing`, `Running`) so `API` can record `preparing → running` accurately | Yes, via an `mpsc` channel passed to `run`. Without it, `API` can only guess when the core started |
| D10 | `DELETE` semantics: `200` for queued, `202` asynchronous for active, `204` deletes a terminal job's data | Yes. One verb with three outcomes is simple, but it needs clear documentation |
| D11 | Multipart uploads in the MVP | No. JSON with `text` or `base64` file content first; add multipart later if clients need it |
| D12 | Admin token sees all jobs and the `/readyz` failure reasons; `/healthz` and `/readyz` stay unauthenticated | Yes |
| D13 | Queue timeout (10 min) turns a waiting job into `failed: queue_timeout` | Yes. Without it, a stuck queue keeps jobs waiting forever |
| D14 | Idempotency (`Idempotency-Key` header to make retried `POST`s safe) | Later. Worth adding once real clients appear, but it needs a keyed record in `jobs-store` |

## Two requirements this creates for other domains

| Domain | Requirement |
|---|---|
| `sandrunner` library | Must expose `run` with a phase channel, `remove_workspace`, `startup_sweep`, `recover_audit`, `check_audit_writable`, and `probe` |
| `jobs-store` | Must support compare-and-set transitions, the `cancel_requested` flag, listing by state, and an `audit_written` flag (these were already in S1 to S3, now confirmed as `API` needs) |

When you confirm or change D8 to D14, I can move on to the `sandrunner` library domain in the same format. That domain carries the most logic, so it is the natural next step before `sandrunner-core`.