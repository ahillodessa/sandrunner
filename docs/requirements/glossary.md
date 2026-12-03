# Glossary of key terms for `sandrun`

I first pin down your five terms, since a few clash with earlier wording, then list the remaining terms grouped by area.

## Part 1: Your five terms, defined

| Term | Definition | Maps to | Note |
|---|---|---|---|
| **Rust front-end** | Everything the user or client touches: input parsing, profile resolution, queueing, result delivery. It never sandboxes anything. | `sandrun` (CLI) + `sandrund` (HTTP service) + shared crates | It has two parts: the Rust CLI and the Rust service |
| **C++ back-end** | The single-job sandbox engine. It builds the isolated environment, runs the program, supervises it, and reports. | `sandrun-core` (the launcher) | Earlier I called it "launcher" or "core"; use "C++ back-end" and `sandrun-core` as the binary name |
| **Rust CLI** | The terminal tool the user types commands into. Part of the Rust front-end. | `sandrun run`, `profiles`, `probe`, `serve`, `job`, `version` | It calls `sandrun-core` directly for local runs, or talks to `sandrund` over HTTP via `sandrun job` |
| **workspace** | The per-job directory on the host holding that job's input files, stdin, captured output, policy, and result. | `<base>/<job_id>/` | **Name clash:** a Cargo workspace (a multi-crate Rust project) is a different thing. Use **job workspace** for the directory and **Cargo workspace** for the Rust project |
| **workspace settings** | The configuration of how job workspaces are created and limited: base path, permissions, file and size caps, retention. | Service config file, section `[workspace]` | Not the same as the sandbox's `/work` directory (see below) |

Suggested `[workspace]` settings, so the term has concrete content:

| Setting | Default | Meaning |
|---|---|---|
| `base_dir` | `/var/lib/sandrun/jobs` | Where job workspaces are created |
| `dir_mode` | `0700` | Permissions of each job workspace |
| `max_files` | 32 | Max uploaded files per job |
| `max_file_bytes` | 1 MiB | Max size per file |
| `max_total_bytes` | 8 MiB | Max total upload size |
| `retention_secs` | 3600 | How long a finished job's workspace is kept |
| `allowed_name_chars` | `[A-Za-z0-9._-/]` | Safe file-name set |

---

## Part 2: What is left

### A. Components and binaries

| Term | Definition |
|---|---|
| **`sandrun`** | The Rust CLI binary |
| **`sandrund`** | The Rust HTTP job service binary (what `sandrun serve` starts) |
| **`sandrun-core`** | The C++ back-end binary |
| **Shared crates** | Rust libraries used by both CLI and service: `sandrun-types`, `sandrun-profiles` |
| **Runner** | The Rust component (trait) that starts `sandrun-core` for one job; has real and fake implementations |
| **Job service** | The `sandrund` process as a whole: API, queue, state machine, workspaces, audit |

### B. Job lifecycle terms

| Term | Definition |
|---|---|
| **Job** | One request to run one program under one policy; has an ID and a state |
| **Job ID** | Random 128-bit identifier, never user-derived |
| **Job state** | `Queued`, `Preparing`, `Running`, `Finished`, `Failed`, `Cancelled` |
| **Terminal state** | A state with no further transitions (`Finished`, `Failed`, `Cancelled`) |
| **Queue** | Bounded waiting line of submitted jobs |
| **Concurrency cap** | Max sandboxes running at once (semaphore) |
| **Backpressure** | Rejecting new jobs (`429`) when the queue is full |
| **Compile-and-run flow** | Two sequential jobs sharing one job workspace: compile, then run |
| **Cancellation** | Stopping a job on request (`DELETE` or `SIGTERM` to the launcher) |

### C. Configuration terms

| Term | Definition |
|---|---|
| **Profile** | A TOML file describing a runtime: rootfs, default limits, ceilings, network, syscall additions |
| **Base profile** | Abstract profile with the common allowlist and mounts; other profiles inherit from it |
| **Inheritance** | A profile reusing another's values (`inherits = "base"`) |
| **Override** | A per-request value that replaces a profile default |
| **Ceiling** | The maximum a request may raise a limit to |
| **Clamping** | Reducing a requested value to the ceiling and reporting it |
| **Policy** | The fully resolved, final instruction set sent to `sandrun-core` for one run |
| **Limits** | The resource caps in a policy: time, CPU time, memory, pids, output, file size, work-dir size |
| **Service config** | The `sandrund` configuration file (listen address, token, queue size, workspace settings, paths) |
| **Schema version** | The integer in policy and result JSON that identifies the contract revision |

### D. Contract and communication terms

| Term | Definition |
|---|---|
| **Contract** | The agreed interface between Rust and C++: policy in, result out, exit codes |
| **Policy channel** | The pipe fd (or file) carrying the policy from Rust to C++ |
| **Result channel** | The reserved pipe fd (or file) carrying the single result JSON from C++ to Rust |
| **Launcher exit code** | `0` result produced, `70` setup failed, `71` bad arguments, `72` environment unsupported |
| **Result** | The JSON object describing what happened (status, metrics, error) |
| **Verdict** | The classified outcome in `status`: `ok`, `timeout`, `memory_limit`, `runtime_error`, `policy_violation`, `output_limit`, `compile_error`, `cancelled`, `internal_error` |
| **Verdict precedence** | The ordered rules deciding which verdict wins when several conditions apply |
| **Captured output** | The sandboxed program's stdout and stderr, stored in files with size caps |
| **Truncation** | Cutting a stream at its cap and flagging it |
| **Synthesized result** | An `internal_error` result Rust creates when the launcher produced no valid one |
| **Audit log** | Append-only JSON-lines record of every job |

### E. Sandbox terms (inside the C++ back-end)

| Term | Definition |
|---|---|
| **Sandbox** | The isolated environment the target program runs in |
| **Target** | The untrusted program being run |
| **Init shim** | The tiny PID 1 inside the sandbox that forks the target and reaps zombies |
| **Namespaces** | Kernel isolation of views: user, PID, mount, network, IPC, UTS |
| **ID map** | The `uid_map`/`gid_map` translation between sandbox ids and host ids |
| **Rootfs** | The directory tree providing the program's runtime files (read-only) |
| **`/work` (sandbox work directory)** | The writable tmpfs inside the sandbox where the program runs; filled from the job workspace's `in/` directory. **Not** the same as the job workspace |
| **`pivot_root`** | Switching the process's root to the new minimal filesystem |
| **Mount propagation** | How mounts spread between namespaces; set to private to prevent leaks |
| **Capabilities** | Fine-grained root privileges; all dropped |
| **`no_new_privs`** | Flag preventing privilege gain through `exec` |
| **Seccomp filter** | Syscall allowlist enforced by the kernel |
| **Allowlist** | The permitted syscalls; everything else is denied |
| **Trap action** | Delivering `SIGSYS` on a denied syscall so it can be classified |
| **cgroup v2** | Kernel resource-control tree used for memory, pids, CPU limits |
| **Delegation** | Granting a non-root user control of a cgroup subtree |
| **Rlimits** | Per-process resource limits, used as backstops |
| **Supervision** | The launcher's event loop: timeouts, output caps, kill, wait |
| **`pidfd`** | A file descriptor referring to the target process, used to wait without PID races |
| **`cgroup.kill`** | Writing `1` to kill every process in the job's cgroup |
| **Teardown** | Cleanup after a run: cgroup removal, fds closed |

### F. Modes and flags

| Term | Definition |
|---|---|
| **Degraded mode** | Running without cgroups, only by explicit `--no-cgroup`; marked `degraded:true` |
| **Fail closed** | If any isolation step fails, the target does not run |
| **Strict mode** | `--strict`: any clamp becomes an error |
| **Human mode / JSON mode** | The two CLI output formats |
| **Probe** | Environment check reporting whether sandboxing is possible here |

### G. Testing and operations terms

| Term | Definition |
|---|---|
| **Escape suite** | Bash tests that attack the sandbox and assert the attacks fail |
| **Attacker program** | A small program written to attempt one specific escape or abuse |
| **Post-condition check** | Verifying nothing leaked (processes, cgroups, mounts, files) after a test |
| **Canary** | A secret host file; any appearance of its token in output fails the suite |
| **Negative control** | Running the suite against an unsandboxed stub to prove it can fail |
| **Failure injection** | `SANDRUN_FAIL_AT=<step>` forcing a setup failure to prove fail-closed behavior |
| **Fake runner** | A Rust test double returning canned results without a kernel sandbox |
| **Sweeper** | Startup task removing stale cgroups and orphan workspaces |
| **Retention** | How long finished-job data is kept |
| **Threat model** | Document of assets, attackers, trust boundaries, mitigations |
| **Limitations** | Document of what the sandbox does *not* protect against |
| **Traceability** | Mapping each requirement ID to a test |

### H. Deployment terms

| Term | Definition |
|---|---|
| **Runner image** | The Docker image containing the binaries and rootfs directories |
| **Nested namespaces** | Creating sandbox namespaces inside a container |
| **Outer container** | The Docker container hosting `sandrun` itself |
| **AppArmor userns restriction** | Ubuntu 24.04 setting that can block unprivileged user namespaces |

---

## Part 3: Naming rules

1. Say **job workspace** for the host directory and **sandbox work directory (`/work`)** for the tmpfs inside; never plain "workspace" in a spec without the qualifier.
2. Say **Cargo workspace** for the Rust multi-crate project.
3. Say **policy** for the resolved per-run instructions, **profile** for the reusable template, and **service config** for `sandrund`'s settings; "workspace settings" is one section of the service config.
4. Say **verdict** for the classified outcome and **result** for the whole JSON object.
5. Say **C++ back-end** for the role and `sandrun-core` for the binary; avoid "launcher" except in historical text.

I can also fold these terms into a `docs/GLOSSARY.md` with cross-links to the requirement IDs, or rename the terms throughout the requirements document for consistency.