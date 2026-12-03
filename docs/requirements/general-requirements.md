# Functional and technical requirements, with precise functional requirements

Functional requirements (**F**) are now concrete lists: every command, flag, endpoint, state, field, and verdict is enumerated and described. Technical requirements (**T**) stay short and keep their earlier IDs. Defaults such as "32 files" are starting values to make requirements testable, and you can change them.

---

# Step 1: User or client submits a job (Rust front-ends)

## 1.1 CLI parsing

### 1.1-F1: Command list for the `sandrun` binary

| Command | Description | Input | Output | Exit code |
|---|---|---|---|---|
| `sandrun run [flags] -- <program> [args...]` | Runs one program in a sandbox locally (no HTTP service needed) and waits for the result | Flags, stdin, program + args | Program output and verdict (human or JSON mode) | Depends on the verdict, see 1.1-F4 |
| `sandrun profiles list` | Lists available profiles | none | Table: name, description, default limits, ceilings | 0 |
| `sandrun profiles show <name>` | Prints one profile fully resolved (after `inherits`) | Profile name | Effective rootfs, limits, ceilings, network, syscall count | 0, or 2 if not found |
| `sandrun probe` | Checks whether this machine can run sandboxes (userns, AppArmor sysctl, cgroup v2, delegation, seccomp) | none | Checklist with pass/fail and the reason for each failure | 0 all ok, 5 unsupported |
| `sandrun serve [--listen ADDR] [--config FILE]` | Starts the HTTP job service (same as running `sandrund`) | Listen address, config path | Runs until stopped | 0 on clean shutdown |
| `sandrun job submit\|status\|result\|cancel` (optional client commands) | Talks to a running `sandrund` over HTTP | Server URL, token, job ID | JSON or human text from the API | 0 ok, 3 verdict not ok, 6 server error |
| `sandrun version` | Prints versions of `sandrun`, the `sandrun-core` it will call, and the contract schema | none | Version lines | 0 |

### 1.1-F2: Flags of `sandrun run`

| Flag | Value | Default | Validation | Meaning |
|---|---|---|---|---|
| `--profile <name>` | string | required | must exist in the profile dir | Selects the policy template |
| `--mem <size>` | `128M`, `1G`, `65536K`, bytes | profile default | 1 MiB ≤ value ≤ profile ceiling | Memory hard limit (`memory.max`) |
| `--time <dur>` | `2s`, `500ms`, `1m` | profile default | 10 ms ≤ value ≤ ceiling | Wall-clock timeout |
| `--cpu-time <dur>` | same | equals `--time` | ≤ `--time` × cores | CPU-time limit (separate from wall time) |
| `--pids <n>` | integer | profile default | 1 ≤ n ≤ ceiling | Max processes and threads in the sandbox |
| `--output <size>` | size | 1M | ≤ ceiling | Max bytes captured per stream (stdout and stderr each) |
| `--fsize <size>` | size | profile default | ≤ ceiling | Max size of any single file the program writes |
| `--workdir-size <size>` | size | 16M | ≤ ceiling | Size of the writable tmpfs |
| `--net <none\|loopback>` | enum | `none` | `host` is rejected | `none` = no interfaces; `loopback` = `lo` up only |
| `--stdin <path>` | file path | terminal stdin | must be a readable regular file | Input fed to the program |
| `--file <src>[:<dest>]` (repeatable) | path | none | see 1.3-F2 | Copies a file into the work directory |
| `--env KEY=VALUE` (repeatable) | string | profile env only | key matches `[A-Za-z_][A-Za-z0-9_]*`, max 32 vars | Adds an env var inside the sandbox |
| `--json` | flag | off | none | Machine-readable output (see 4.4-F1) |
| `--no-cgroup` | flag | off | must be given explicitly | Allows running without cgroups; result gets `degraded:true` |
| `--audit-log <path>` | path | config value | writable | Where the audit record is appended |

### 1.1-F3: Behavior rules for parsing

1. Everything after the first `--` is the program and its arguments, passed verbatim as separate argv entries.
2. A unit without a suffix is bytes (sizes) or milliseconds (durations).
3. Repeated non-repeatable flags are an error, not "last one wins".
4. Unknown flags, unknown profile, missing program, or value out of range produces a one-line error naming the flag and the allowed range, and exit code 2.
5. `--help` on any command prints usage and exits 0.

### 1.1-F4: CLI exit codes

| Code | Meaning |
|---|---|
| 0 | Verdict `ok` |
| 1 | Verdict is a sandbox outcome other than ok (`timeout`, `memory_limit`, `runtime_error`, `policy_violation`, `output_limit`, `compile_error`) |
| 2 | Usage error (bad flag, unknown profile) |
| 3 | Reserved for `job` client: API reported a failed job |
| 4 | `internal_error` (launcher crashed, setup failed, bad result) |
| 5 | Environment unsupported (userns blocked, no cgroup v2) |
| 6 | Cannot reach or authenticate with the service |

**T:** 1.1-T1 `clap`, typed unit parsing with overflow checks. 1.1-T2 argv is never joined into a string and never goes through a shell. 1.1-T3 the exit-code table above is a single enum in one module.

## 1.2 Profile resolution and policy building

### 1.2-F1: Profiles that must exist

| Profile | Purpose | Rootfs contents | Network | Writable | Default limits (time / mem / pids) | Ceilings |
|---|---|---|---|---|---|---|
| `shell` | Run `sh` scripts | busybox | none | tmpfs work dir | 2 s / 64 MB / 32 | 10 s / 256 MB / 64 |
| `python` | Run Python 3 scripts | Python stdlib, libc | none | tmpfs work dir | 2 s / 128 MB / 32 | 10 s / 512 MB / 128 |
| `cpp-compile` | Compile C/C++ source | gcc/g++, headers, libs | none | work dir (receives binary) | 10 s / 512 MB / 128 | 30 s / 1 GB / 256 |
| `cpp-run` | Run the compiled binary | libc only, no compiler | none | tmpfs work dir | 2 s / 128 MB / 32 | 10 s / 512 MB / 128 |
| `base` (abstract) | Common syscall allowlist and mounts, never runnable | n/a | n/a | n/a | n/a | n/a |

### 1.2-F2: Resolution algorithm (ordered, each step observable in tests)

1. Load the requested profile TOML.
2. Resolve `inherits` chain; a cycle or a missing parent is an error.
3. Merge: base values, then child values, then request overrides.
4. Clamp every limit to the profile's ceiling; record each clamp as `{field, requested, applied}`.
5. Validate the rootfs (exists, absolute path, not writable by the caller).
6. Emit the final `Policy` object.

### 1.2-F3: Clamp reporting

- CLI human mode prints a warning line per clamp: `warning: --mem 2G exceeds ceiling, using 512M`.
- JSON mode includes `"clamped":[{"field":"mem_bytes","requested":2147483648,"applied":536870912}]`.
- An option `--strict` turns any clamp into a usage error (exit 2) instead of a warning.

### 1.2-F4: Contents of the resolved Policy

`schema`, `rootfs`, `argv`, `env`, `cwd`, `limits{time_ms, cpu_ms, mem_bytes, pids, output_bytes, fsize_bytes, workdir_bytes, nofile}`, `network`, `seccomp{default, allow[], arg_rules[]}`, `mounts[]`, `stdin_path`, `stdout_path`, `stderr_path`, `degraded_ok`.

**T:** 1.2-T1 `serde` with `deny_unknown_fields`, cycle detection. 1.2-T2 pure merge/clamp function with property tests. 1.2-T3 rootfs checks. 1.2-T4 `Policy` type lives in the shared crate.

## 1.3 Workspace preparation

### 1.3-F1: Job directory layout (created per job)

| Path | Content |
|---|---|
| `<base>/<job_id>/` | Mode 0700, owned by the service user |
| `.../in/` | Uploaded or copied files (mounted into the sandbox work dir) |
| `.../stdin` | Input for the program (empty file if none) |
| `.../stdout`, `.../stderr` | Captured output, written by the launcher |
| `.../policy.json` | The resolved policy (for audit and debugging) |
| `.../result.json` | The launcher's result, after the run |

### 1.3-F2: File-name and upload rules (each is a rejection case with a test)

| Rule | Limit |
|---|---|
| No absolute paths, no `..` components, no NUL bytes | reject |
| Names limited to a safe character set (`[A-Za-z0-9._-/]`), no leading `-` | reject |
| Max length per path | 255 bytes |
| Max number of files | 32 |
| Max size per file | 1 MiB (profile-configurable) |
| Max total upload size | 8 MiB |
| Symlinks in uploads | rejected (a file is a regular file or nothing) |
| Duplicate names | reject |

### 1.3-F3: Job ID

128-bit random, hex-encoded (e.g. `j_8f2a...`), never derived from user input.

**T:** 1.3-T1 `0700` dir, random ID. 1.3-T2 `openat` relative to dir fd with `O_NOFOLLOW`.

## 1.4 API submission (`sandrund`)

### 1.4-F1: Endpoint list

| Method + Path | Description | Request | Success response | Errors |
|---|---|---|---|---|
| `POST /jobs` | Submit a job | JSON: `profile`, `argv`, `files{name:content}` (or multipart), `stdin`, `limits` overrides, `env` | `202` `{"id","state":"queued"}` | `400` invalid input, `401` auth, `413` too large, `422` unknown profile, `429` queue full |
| `GET /jobs/{id}` | Job state and timestamps | none | `200` `{"id","state","created_at","started_at","finished_at"}` | `404` unknown ID |
| `GET /jobs/{id}/result` | Verdict, metrics, output | none | `200` result object (see 4.1-F1) | `404` unknown, `409` not finished |
| `GET /jobs/{id}/output/{stdout\|stderr}` | Raw captured stream | none | `200` bytes with `application/octet-stream` | `404`, `409` |
| `DELETE /jobs/{id}` | Cancel a queued or running job; delete a finished job's data | none | `200` `{"state":"cancelled"}` or `204` | `404` |
| `GET /profiles` | Profiles with defaults and ceilings | none | `200` list | none |
| `GET /healthz` | Process is alive | none | `200` | none |
| `GET /readyz` | Launcher exists, cgroup subtree writable, userns works | none | `200` or `503` with reasons | none |
| `GET /metrics` (optional) | Counters: queue depth, jobs per verdict, running count | none | Prometheus text | none |

### 1.4-F2: Job states and transitions

| From | To | Trigger |
|---|---|---|
| (none) | `Queued` | Accepted by `POST /jobs` |
| `Queued` | `Preparing` | A concurrency slot is free; workspace is being built |
| `Preparing` | `Running` | Launcher spawned |
| `Running` | `Finished` | Valid launcher result received (any verdict, including `timeout` etc.) |
| `Queued`/`Preparing`/`Running` | `Failed` | Service-side failure (workspace error, launcher crash, bad result) |
| `Queued`/`Preparing`/`Running` | `Cancelled` | `DELETE` or service shutdown |

All other transitions are illegal and must produce an error, not a state change. `Finished`, `Failed`, `Cancelled` are terminal.

### 1.4-F3: Backpressure and auth rules

- Queue capacity default 100; when full, `POST /jobs` returns `429` with a `Retry-After` header.
- Max concurrent sandboxes default = number of CPU cores (configurable).
- If a token is configured, every endpoint except `/healthz` requires `Authorization: Bearer <token>`; otherwise `401`.
- Error body is always `{"error":{"code":"<machine_code>","message":"<text>"}}`.

**T:** 1.4-T1 `axum` + body limit middleware. 1.4-T2 transition function with unit tests for every pair. 1.4-T3 bounded `mpsc` + `Semaphore`. 1.4-T4 unified error type.

---

# Step 2: Rust hands the job to the C++ launcher

## 2.1 Process spawn

### 2.1-F1: Launcher invocation forms

| Form | Used by | Description |
|---|---|---|
| `sandrun-core run --policy-fd 4 --result-fd 3` | `sandrun`, `sandrund` | Normal mode: policy via pipe, result via pipe |
| `sandrun-core run --policy-file <path> --result-file <path>` | Debugging, escape tests | Same behavior, files instead of fds |
| `sandrun-core run --mem 128M --time 2s --rootfs <dir> -- <prog>` | Humans, escape tests | Flag form, builds the policy internally |
| `sandrun-core probe` | `sandrun probe`, `/readyz` | Prints a JSON environment report, exits 0 or 72 |
| `sandrun-core --version` | `sandrun version` | Version and schema number |

### 2.1-F2: Process lifetime rules

- One launcher process per job; the compile-then-run flow uses two sequential launcher processes.
- If the parent (Rust) dies, the launcher kills its sandbox and exits.
- The launcher must never be started through a shell.

**T:** 2.1-T1 explicit argv, cleared env, `kill_on_drop`. 2.1-T2 `PDEATHSIG` in the launcher. 2.1-T3 `pre_exec` `close_range` keeps only fds 0, 1, 2, 3, 4.

## 2.2 Policy delivery

### 2.2-F1: Handshake sequence

1. Rust creates two pipes: policy (Rust writes, launcher reads) and result (launcher writes, Rust reads).
2. Rust spawns the launcher with those fds inherited.
3. Rust writes the complete policy JSON and closes the write end.
4. The launcher reads to EOF, validates, and only then starts setup.

### 2.2-F2: Rejection cases (launcher exit code 71, no sandbox created)

Policy missing a required field; unknown field; unknown `schema`; negative or zero limit; relative rootfs path; empty argv; argv entry containing NUL; policy larger than 1 MiB; `network` value other than `none`/`loopback`.

**T:** 2.2-T1 fd or file delivery. 2.2-T2 `"schema":1` check. 2.2-T3 size cap.

## 2.3 I/O wiring

### 2.3-F1: File descriptor table

| fd | Direction | Content | Visible to sandboxed program? |
|---|---|---|---|
| 0 (launcher) | in | Not used for stdin in service mode | no |
| 1, 2 (launcher) | out | Launcher diagnostics (human-readable log lines) | no |
| 3 | out | Result JSON (exactly one object) | **no** (closed before exec) |
| 4 | in | Policy JSON | **no** (closed after read) |
| 0 (target) | in | Content of the job's `stdin` file | yes |
| 1 (target) | out | Captured to `stdout` file, capped | yes |
| 2 (target) | out | Captured to `stderr` file, capped | yes |

### 2.3-F2: Capture rules

- Each stream is capped at `output_bytes`.
- On reaching the cap, the stream is marked truncated; policy decides between "truncate and continue" and "kill with `output_limit`" (default: kill).
- Program writing binary data must not break capture.

**T:** 2.3-T1 `O_CLOEXEC` on the result fd. 2.3-T2 launcher enforces caps, Rust re-checks. 2.3-T3 concurrent read and wait.

## 2.4 Outer backstop supervision

### 2.4-F1: Launcher exit-code interpretation (Rust side)

| Launcher exit | Result JSON present? | Meaning | Job outcome |
|---|---|---|---|
| 0 | valid | Normal run, verdict in JSON | `Finished` |
| 70 | valid `internal_error` | Setup step failed (error object says which) | `Failed` |
| 71 | valid or absent | Bad arguments or policy | `Failed` |
| 72 | valid | Environment unsupported | `Failed` |
| killed by signal / other code | any | Launcher crashed | `Failed` with `internal_error` |
| 0 but JSON missing or invalid | no | Contract violation | `Failed` with `internal_error` |
| exceeded outer timeout | n/a | Launcher hung | `SIGTERM`, then `SIGKILL`, then `Failed` |

Outer timeout = policy `time_ms` + 5000 ms.

**T:** 2.4-T1 timeout escalation. 2.4-T2 mapping implemented once. 2.4-T3 `Runner` trait with `FakeRunner`.

---

# Step 3: C++ launcher builds the sandbox and runs the program

The launcher executes these substeps in this fixed order. Failure at any substep stops the run and produces `internal_error` with the step name.

| Order | Substep | Step name in error object |
|---|---|---|
| 1 | Intake and validation | `intake` |
| 2 | Environment detection | `env_probe` |
| 3 | cgroup creation | `cgroup_create` |
| 4 | Namespace creation (`clone3`) | `clone3` |
| 5 | ID maps + sync | `idmap` |
| 6 | Filesystem isolation (in child) | `mount_*`, `pivot_root` |
| 7 | Privilege reduction (in child) | `caps`, `no_new_privs`, `rlimit` |
| 8 | Seccomp install (in child) | `seccomp` |
| 9 | Execute target | `execve` |
| 10 | Supervision (in parent) | `supervise` |
| 11 | Teardown and result | `teardown` |

## 3.1 Intake and validation

### 3.1-F1: Actions

1. Read and parse policy; validate per 2.2-F2.
2. Resolve the paths: rootfs exists and is a directory; stdin/stdout/stderr paths are accessible.
3. Refuse to start if running with unexpected privileges (e.g. launched as real root when root mode is not enabled), with a clear message.

**T:** 3.1-T1 `expected<T, SysError>` everywhere. 3.1-T2 dumpable off, PDEATHSIG, `O_CLOEXEC`. 3.1-T3 `SANDRUN_FAIL_AT` hook in test builds only.

## 3.2 Environment detection

### 3.2-F1: Checks and their error messages

| Check | Failure message (exit 72) |
|---|---|
| `user.max_user_namespaces` > 0 | "User namespaces are disabled (user.max_user_namespaces=0)" |
| `kernel.unprivileged_userns_clone` = 1 (if the sysctl exists) | "Unprivileged user namespaces are disabled by the kernel" |
| `kernel.apparmor_restrict_unprivileged_userns` = 0 | "AppArmor restricts unprivileged user namespaces; see docs/DOCKER.md" |
| cgroup v2 mounted at `/sys/fs/cgroup` | "cgroup v2 is not mounted (cgroup v1 is not supported)" |
| Own cgroup subtree writable with `memory`, `pids`, `cpu` controllers | "cgroup subtree not delegated; use systemd Delegate=yes or --no-cgroup" |
| Seccomp available | "Kernel lacks seccomp filter support" |
| Kernel ≥ 5.14 (for `cgroup.kill`) | "Kernel too old; need 5.14+" |

`sandrun-core probe` runs all checks and reports each one, not just the first failure.

## 3.3 Namespace creation

### 3.3-F1: Namespaces and their observable effect

| Namespace | Effect the program observes |
|---|---|
| user | Its uid/gid are mapped; it has no capabilities on the host |
| PID | `getpid()` of the init shim is 1; host processes are invisible in `/proc` |
| mount | Own mount table; host mounts not visible after `pivot_root` |
| network | No network interfaces (or only `lo` with `--net loopback`) |
| IPC | No access to host SysV IPC or POSIX message queues |
| UTS | Hostname is `sandbox`, independent from host |

### 3.3-F2: Init shim (PID 1 inside the sandbox)

1. Starts as the child of `clone3`.
2. Performs substeps 3.6-3.8 setup.
3. Forks the target program; the target is PID 2 inside the namespace.
4. Reaps any orphaned children for the whole lifetime.
5. Exits with the target's status once the target is gone and all children are reaped.

**T:** 3.3-T1 `clone3` flag set. 3.3-T2 shim implemented in the launcher binary. 3.3-T3 loopback bring-up via netlink.

## 3.4 ID maps and synchronization

### 3.4-F1: Handshake sequence between parent and child

1. Parent calls `clone3`; the child immediately blocks reading the sync pipe.
2. Parent writes `deny` to `/proc/<pid>/setgroups`, then `gid_map`, then `uid_map`.
3. Parent places the child in the cgroup (unless `CLONE_INTO_CGROUP` already did).
4. Parent writes one byte "go" to the sync pipe.
5. If the parent fails at any of 2-3, it kills the child; if the child dies early, the parent notices via pidfd and reports the failure.

### 3.4-F2: Identity mapping (default)

Inside the sandbox the program sees uid/gid 1000, mapped to the caller's real uid/gid on the host; no other ids exist. `id` inside prints `uid=1000 gid=1000`. Files owned by anything else show as `nobody`.

**T:** 3.4-T1 write order. 3.4-T2 sync pipe or `eventfd`.

## 3.5 cgroup v2 limits

### 3.5-F1: Files written and what each guarantees

| File | Value | Guarantee |
|---|---|---|
| `memory.max` | `mem_bytes` | Allocation beyond this triggers an OOM kill inside the group |
| `memory.swap.max` | `0` | No swap use |
| `memory.oom.group` | `1` | The whole group is killed together on OOM |
| `pids.max` | `pids` | `fork`/`clone` beyond the limit fails with `EAGAIN` |
| `cpu.max` | `<quota> <period>` | CPU share cap (default 100% of one core) |
| `io.max` (optional) | per device | I/O bandwidth cap |

### 3.5-F2: Counters read after exit

`memory.peak` (peak memory), `memory.events` (`oom_kill`, `max`), `pids.events` (`max`), `cpu.stat` (`usage_usec`, `throttled_usec`).

### 3.5-F3: No-cgroup mode

Without `--no-cgroup`, a missing cgroup is a hard error (exit 72). With it, the run proceeds using rlimits only, memory/pids/CPU counters are `null`, and the result carries `"degraded":true`.

**T:** 3.5-T1 leaf cgroup `sandrun-<jobid>`. 3.5-T2 placement before user code. 3.5-T3 explicit degraded flag.

## 3.6 Filesystem isolation

### 3.6-F1: What the program sees (the sandbox filesystem)

| Path | Source | Mode | Notes |
|---|---|---|---|
| `/` | tmpfs, assembled by launcher | read-only | Just a mount skeleton |
| `/usr`, `/lib`, `/bin`, `/lib64` | Bind mount from the profile's rootfs | read-only | Runtime and libraries |
| `/work` | tmpfs, size = `workdir_bytes` | read-write, `nosuid,nodev` | Uploaded files appear here; working directory |
| `/tmp` | tmpfs, small | read-write, `nosuid,nodev,noexec` | Scratch space |
| `/proc` | New procfs for the PID ns | read-only | Sensitive entries masked (`kcore`, `sysrq-trigger`, `sys`) |
| `/dev/null`, `zero`, `urandom`, `full` | Bind from host | read-write devices | Nothing else in `/dev` |
| `/etc` | Minimal generated (`passwd`, `group`, `hosts`, `resolv.conf` empty) | read-only | No host `/etc` |
| `/sys` | **absent** | n/a | Not mounted |

### 3.6-F2: Sequence

1. Make all mounts private (no propagation to or from host).
2. Build the new root under a temporary directory.
3. `pivot_root` into it; unmount and remove the old root.
4. Working directory becomes `/work`.

### 3.6-F3: Verifiable outcomes

Listing `/` shows only the entries above; `/etc/shadow` and `/root` do not exist; writing under `/usr` returns `EROFS`; `/proc/self/mountinfo` lists no host paths other than the intended read-only binds.

**T:** 3.6-T1 `MS_REC|MS_PRIVATE` first. 3.6-T2 two-step read-only bind. 3.6-T3 minimal `/dev`, masked `/proc`. 3.6-T4 `pivot_root` and detach.

## 3.7 Privilege reduction

### 3.7-F1: Actions and outcomes

| Action | Observable outcome inside |
|---|---|
| `no_new_privs` set | `/proc/self/status` shows `NoNewPrivs: 1`; setuid binaries do not elevate |
| Bounding set cleared | `CapBnd: 0000000000000000` |
| Effective, permitted, inheritable, ambient cleared | `CapEff`, `CapPrm`, `CapInh`, `CapAmb` all zero |
| Securebits locked | Capabilities cannot be regained via uid 0 semantics |
| Rlimits applied | See table below |
| Inherited fds closed | `/proc/self/fd` shows only 0, 1, 2 (plus the one for directory listing) |

| Rlimit | Value |
|---|---|
| `RLIMIT_CPU` | `cpu_ms` rounded up (backstop) |
| `RLIMIT_FSIZE` | `fsize_bytes` |
| `RLIMIT_NOFILE` | 256 |
| `RLIMIT_CORE` | 0 |
| `RLIMIT_STACK` | 8 MiB |
| `RLIMIT_AS` | off by default (profile-optional) |

**T:** 3.7-T1 to T4 as before (`PR_SET_NO_NEW_PRIVS`, `PR_CAPBSET_DROP`, `capset`, securebits, `close_range`).

## 3.8 Seccomp

### 3.8-F1: Syscall policy categories

| Category | Examples | Decision |
|---|---|---|
| Basic I/O and memory | `read`, `write`, `openat`, `close`, `mmap`, `munmap`, `brk`, `fstat` | allow |
| Process basics | `execve` (once), `exit_group`, `futex`, `clock_gettime`, `getpid` | allow |
| Thread/process creation | `clone` with only thread flags, `fork`, `vfork` | allow, argument-filtered (no namespace flags) |
| Network | `socket`, `connect`, `bind` | deny (profile may allow `AF_UNIX` only) |
| Debug/inspection | `ptrace`, `process_vm_readv/writev` | deny |
| Mount and root changes | `mount`, `umount2`, `pivot_root`, `chroot` | deny |
| Namespace manipulation | `unshare`, `setns` | deny |
| Kernel interfaces | `bpf`, `perf_event_open`, `userfaultfd`, `keyctl`, `add_key`, `io_uring_*` | deny |
| System control | `reboot`, `kexec_load`, `init_module`, `finit_module`, `swapon` | deny |
| Foreign ABI | 32-bit and x32 syscalls | deny |

### 3.8-F2: Violation behavior

A denied syscall delivers `SIGSYS` to the process (action `TRAP`); the launcher recognizes it and sets the `policy_violation` verdict. The result JSON includes `"signal":"SIGSYS"` (and, as a stretch goal, `"syscall":"ptrace"`).

### 3.8-F3: Profile layering

`base` allowlist + per-profile `allow_extra`, e.g. `python` adds `getrandom`, `sched_yield`; `cpp-compile` adds `fork`, `wait4`, `pipe2`, `unlink`; `cpp-run` adds nothing beyond base.

**T:** 3.8-T1 libseccomp `TRAP`, arch check. 3.8-T2 arg filters. 3.8-T3 install last, snapshot test.

## 3.9 Execute target

### 3.9-F1: Actions

1. Set up fds 0, 1, 2 from the policy paths.
2. Set the working directory to `/work`.
3. `execve` with the exact argv and env from the policy; the program path is resolved inside the sandbox root only.
4. If `execve` fails (e.g. `ENOENT`), the verdict is `runtime_error` with `"error":{"step":"execve",...}` and the message "program not found in sandbox", because this is a user-caused failure, not a launcher failure.

**T:** 3.9-T1 explicit argv/env. 3.9-T2 any pre-exec failure means the target never ran.

## 3.10 Supervision

### 3.10-F1: Events the launcher reacts to

| Event | Reaction | Resulting flag |
|---|---|---|
| Target exits | Collect status; drain remaining output | none |
| Wall-clock deadline reached | Kill the cgroup | `timed_out=true` |
| CPU time (from `cpu.stat`) exceeds `cpu_ms` | Kill the cgroup | `timed_out=true`, `reason=cpu` |
| stdout or stderr reaches cap | Kill (or truncate, per policy) | `output_exceeded=true` |
| `memory.events` shows `oom_kill>0` | Record | `oom_killed=true` |
| `SIGSYS` kills the target | Record | `sigsys=true` |
| `SIGTERM`/`SIGINT` sent to launcher | Kill the cgroup, emit a result with status `cancelled` | `cancelled=true` |
| Stdin reader closes early (`EPIPE`) | Ignore | none |

After any kill, the launcher waits until the cgroup reports `populated 0` before moving on.

**T:** 3.10-T1 single non-blocking `poll` loop. 3.10-T2 `cgroup.kill`. 3.10-T3 signal handling.

## 3.11 Teardown

### 3.11-F1: Guaranteed cleanup (on success and on every failure path)

Unmount sandbox mounts (they die with the mount namespace); remove the cgroup directory; close all fds; leave job files (`stdout`, `stderr`) for Rust. After the launcher exits, there must be no process, cgroup, mount, or temp file attributable to the job except the job directory.

**T:** 3.11-T1 ordering. 3.11-T2 RAII guards verified by failure injection.

---

# Step 4: Result returns to Rust and then to the user

## 4.1 Result emission

### 4.1-F1: Result object fields

| Field | Type | Meaning |
|---|---|---|
| `schema` | int | Contract version (1) |
| `status` | string | One of the verdicts in 4.2-F1 |
| `exit` | int or null | Target's exit code; null if killed by signal or never ran |
| `signal` | string or null | Killing signal name (`SIGKILL`, `SIGSYS`, ...) |
| `time_ms` | int | Wall time |
| `cpu_ms` | int or null | CPU time (user + system) |
| `peak_mem_kb` | int or null | Peak memory from the cgroup |
| `oom_killed` | bool | OOM event occurred |
| `stdout_bytes`, `stderr_bytes` | int | Bytes captured |
| `stdout_truncated`, `stderr_truncated` | bool | Cap reached |
| `degraded` | bool | Ran without full isolation (only with `--no-cgroup`) |
| `error` | object or null | `{step, errno, message}` for setup failures |

Example: `{"schema":1,"status":"memory_limit","exit":null,"signal":"SIGKILL","time_ms":412,"cpu_ms":390,"peak_mem_kb":131072,"oom_killed":true,...}`.

### 4.1-F2: Emission rules

The result is written exactly once, as a single JSON object, then the fd is closed. If the launcher cannot produce a result (it crashes), Rust synthesizes `internal_error`; the launcher never emits two results.

**T:** 4.1-T1 write once to the result fd. 4.1-T2 exit codes 0/70/71/72 independent from the target.

## 4.2 Verdict classification

### 4.2-F1: Verdict table (in precedence order, first match wins)

| # | Verdict | Condition | Example |
|---|---|---|---|
| 1 | `internal_error` | Setup failed before the target ran, or the launcher failed | `pivot_root` returned `EINVAL` |
| 2 | `cancelled` | Launcher received `SIGTERM`/`SIGINT` | User ran `DELETE /jobs/{id}` |
| 3 | `timeout` | `timed_out` flag set | `while True: pass` with 2 s limit |
| 4 | `memory_limit` | `oom_killed` set | `bytearray(10**9)` with 128 MB |
| 5 | `output_limit` | `output_exceeded` set | Printing in an infinite loop |
| 6 | `policy_violation` | Killed by `SIGSYS` | Calling `ptrace` |
| 7 | `runtime_error` | Killed by any other signal, or non-zero exit, or `execve` failed | Segfault, `exit(1)`, uncaught exception |
| 8 | `ok` | Exit code 0, no flags | Normal program |
| (Rust only) | `compile_error` | Compile step of `cpp` flow returned non-zero | Syntax error in `main.cpp` |

Why this order: a timeout kill arrives as `SIGKILL`, and without precedence it would look like a plain runtime error.

**T:** 4.2-T1 pure function. 4.2-T2 ≥30 table-driven cases (the table above, combined with flag combinations).

## 4.3 Result ingestion (Rust)

### 4.3-F1: Validation checks (each produces `internal_error` on failure)

1. Result is valid JSON of at most 64 KiB.
2. `schema` equals the supported version.
3. All required fields present and typed; no unknown fields.
4. Cross-check: launcher exit 0 requires a non-`internal_error` status; launcher exit 70 requires `internal_error`.
5. `stdout_bytes`/`stderr_bytes` match the real file sizes.
6. Output files are read with a cap; the content is never parsed as control data.

### 4.3-F2: Output presentation

stdout/stderr are returned as UTF-8 if valid, otherwise base64, with an `encoding` field (`"utf8"` or `"base64"`) so clients know which.

**T:** 4.3-T1 to T3 as before.

## 4.4 Delivery

### 4.4-F1: Terminal output modes (`sandrun run`)

| Mode | Behavior |
|---|---|
| Human (default) | Program stdout goes to the terminal's stdout, stderr to stderr; after it, a summary line on stderr: `verdict: memory_limit (412 ms, 128 MB peak)` |
| `--json` | Nothing else on stdout; one JSON object `{"result":{...},"stdout":"...","stderr":"...","encoding":"utf8","clamped":[...]}` |
| `--quiet` | Only the exit code |

### 4.4-F2: API delivery

After the launcher result is validated, the job becomes `Finished` (or `Failed`), and `GET /jobs/{id}/result` returns the result object plus `stdout`, `stderr`, `encoding`, and the `state_history` with timestamps.

**T:** 4.4-T1 no interleaving in JSON mode. 4.4-T2 timestamps per transition.

## 4.5 Audit and cleanup

### 4.5-F1: Audit record (one JSON line per job, appended after the terminal state)

`id`, `timestamp`, `client` (token name or `local-cli`), `profile`, `argv_hash` (not the full argv, to avoid logging secrets), `limits` (effective, after clamping), `clamped`, `verdict`, `time_ms`, `cpu_ms`, `peak_mem_kb`, `degraded`, `launcher_exit`, `error_step`.

### 4.5-F2: Cleanup rules

| What | When | How |
|---|---|---|
| Job directory | Retention period after terminal state (default 1 h) | Retention task deletes it |
| Stale cgroups | At service startup | Kill processes, `rmdir` every `sandrun-*` not belonging to a known running job |
| Orphan job dirs | At service startup | Delete dirs absent from the store |
| Startup failure | If the sweeper cannot clean | Service refuses to start, with the reason |

**T:** 4.5-T1 append-only JSONL, fsync and rotation documented. 4.5-T2 retention task. 4.5-T3 startup sweeper.

---

# Cross-cutting requirements (unchanged, now with precise meaning)

| ID | Requirement | How a tester checks it |
|---|---|---|
| X-1 | Fail closed | With `SANDRUN_FAIL_AT=<each step>`: exit 70, `internal_error`, target never ran |
| X-2 | No silent downgrade | Without `--no-cgroup` on a non-delegated host: exit 72, not a run |
| X-3 | Single source of enforcement | Disable Rust's outer timeout; the launcher still kills at the deadline |
| X-4 | Untrusted data rule | A program printing a fake result JSON does not change the verdict |
| X-5 | Testability | Every F ID maps to ≥1 test (traceability table) |
| X-6 | Portability | Kernel < 5.14 or cgroup v1 gives exit 72 with the reason |

I can now produce the traceability table (requirement ID → test case → roadmap phase) or the `CONTRACT.md` with the formal JSON schemas for policy and result.