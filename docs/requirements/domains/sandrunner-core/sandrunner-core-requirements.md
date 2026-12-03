Confirmed: D15 to D23 are accepted as recommended. That means flows as profiles with a `steps` array in the audit record, the `Sandrunner` handle, `Ok` for every sandbox verdict and `Err` only when the sandbox did not run, `Phase::Running` at core spawn, an optional `job_id` in the request, one audited `unsafe` module, ephemeral and retained workspaces, no audit record for usage errors, and an internal workspace layout.

Going straight to `sandrunner-core` is fine. It depends on nothing else in the project except the contract. A few decisions below correct earlier text (the seccomp default action, "execve once", and two kernel details), and each is marked as a correction.

# `sandrunner-core` domain requirements

`sandrunner-core` is the C++ back-end: one binary that sandboxes exactly one program per invocation. Open decisions are at the end.

---

# 1) General

## 1.1 Purpose

The core builds an isolated environment from a policy, runs one untrusted program in it, enforces hard limits, observes what happened, classifies the outcome, reports exactly one JSON result, and removes everything it created. It does not know about profiles, queues, HTTP, audit, or job states.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Parsing and validating the policy | Building the policy, profiles, clamping (`sandrunner` library) |
| Environment checks and the `probe` command | Deciding which environments are acceptable to the operator |
| Namespaces, id maps, mounts, `pivot_root` | Creating job workspaces and input files (`sandrunner` library) |
| Capabilities, `no_new_privs`, rlimits, seccomp | Choosing the syscall allowlist (comes in the policy) |
| cgroup v2 creation, limits, counters, kill | Delegating cgroups (operator, systemd) |
| stdin feeding, stdout and stderr capture with caps | Rendering or interpreting program output |
| Wall, CPU, and output limits; cancellation | Backstop timeout around the core (library) |
| Verdict classification and the result JSON | `compile_error` and flows (library) |
| Cleanup of everything it created | Audit records (library, `audit`) |

## 1.3 Callers and trust

| Party | Trust |
|---|---|
| `sandrunner` library | Trusted to build policies, but its policy is validated defensively; it also supplies the pipes |
| Target program | Fully hostile |
| Operator | Trusted to configure cgroup delegation and rootfs trees |

The core never trusts anything the target produces: output bytes, exit codes, file names it creates, and signals it sends are all data.

## 1.4 Dependencies

| Depends on | For |
|---|---|
| Linux kernel 5.14+ | `clone3`, `CLONE_INTO_CGROUP`, `pidfd`, `cgroup.kill`, `close_range` |
| libseccomp 2.5+ | Building the BPF filter |
| A JSON library | Parsing the policy and writing the result |

No Rust code, no network, no other services.

## 1.5 Security properties the core must provide

| # | Property | Verified by |
|---|---|---|
| G1 | If any isolation step fails, the target never runs | Failure-injection sweep |
| G2 | The target sees no host file except the profile's read-only rootfs binds | Escape suite, mountinfo checks |
| G3 | The target has no capabilities and cannot gain any | Capability and `no_new_privs` checks |
| G4 | The target can only use allowlisted syscalls | Attacker programs per denied syscall |
| G5 | The target cannot exceed memory, process, CPU, wall, output, or file-size limits | Resource attackers |
| G6 | No process created by the target survives the job | Double-fork and `setsid` attackers |
| G7 | The target cannot forge or read the result or policy channel | fd-leak test, forged-JSON test |
| G8 | No mount, fd, cgroup, or process created by the core outlives the run | Post-condition checks |
| G9 | Exactly one result is emitted per run | Contract tests |

## 1.6 Design principles

1. **Fail closed.** Never run the target with weaker isolation than the policy asks for, except in explicitly requested degraded mode.
2. **Mechanism, not policy.** The core applies what the policy says; it contains no profile knowledge and no default allowlist.
3. **Small and auditable.** One binary, single-threaded, no network code, minimal dependencies.
4. **Every syscall checked.** Errors carry a step name and errno.
5. **Containment by namespace, accounting by cgroup.** Killing the PID namespace's init kills everything inside it; cgroups provide limits and counters.

## 1.7 Processes inside one run

| Process | Where | Role |
|---|---|---|
| Launcher | Host PID namespace, unprivileged | Reads policy, creates the cgroup, clones the shim, writes id maps, supervises, collects counters, emits the result, cleans up |
| Init shim | PID 1 of the new PID namespace | Builds the filesystem, forks the target, then reaps children, reports status, and exits |
| Target | PID 2 in the namespace | Applies its own restrictions and calls `execve` on the program |

The launcher is single-threaded by requirement (1.6, and see 3.4).

## 1.8 Naming

Binary `sandrunner-core`. Cgroup directories are `sandrunner-<job_id>`. The test-only environment variable is `SANDRUNNER_FAIL_AT`.

---

# 2) Functional requirements

## 2.1 Invocation forms

| Form | Used by | Behavior |
|---|---|---|
| `sandrunner-core run --policy-fd N --result-fd M` | `sandrunner` library | Normal: policy from a pipe, result to a pipe (the library uses 4 and 3) |
| `sandrunner-core run --policy-file P --result-file R` | Debugging, tests | Same, with files; the result file is written to a temp name and renamed |
| `sandrunner-core run --rootfs D --time T --mem M ... -- prog args` | Humans, escape tests | Builds the policy from flags (below) |
| `sandrunner-core probe [--json] [--cgroup-base P] [--rootfs D]` | Library `probe()` | Environment report (2.5) |
| `sandrunner-core --version` | Library `versions()` | `sandrunner-core <semver> schema=<n>` |

**Flag form flags:** `--rootfs`, `--time`, `--cpu-time`, `--mem`, `--pids`, `--output`, `--fsize`, `--workdir-size`, `--net none|loopback`, `--env K=V` (repeatable), `--stdin-file`, `--stdout-file`, `--stderr-file` (defaults `./stdout.out` and `./stderr.out`, created exclusively), `--seccomp-file P` (required, a JSON `seccomp` object), `--cgroup-base`, `--no-cgroup`, `--result-file` (default: stdout), `--inputs-dir`, `--log-level error|info|debug`.

**Global flags:** `--allow-root`, `--map-uid N`, `--map-gid N` (2.19).

## 2.2 Exit codes

| Code | Meaning |
|---|---|
| 0 | A result was produced and delivered (any verdict except setup failure) |
| 70 | A setup step failed; an `internal_error` result was emitted if possible |
| 71 | Bad arguments or policy; no sandbox was created |
| 72 | The environment is unsupported; the result names the cause |
| 73 | A result was produced but could not be delivered (the reader disappeared) |

The target's exit code is never used as the core's exit code. Exit code 0 pairs with a valid result whose status is not `internal_error`; 70, 71, and 72 pair with `internal_error` (71 may have no result).

## 2.3 Policy

**Fields (JSON, `schema: 1`, unknown fields rejected):**

| Field | Type | Meaning |
|---|---|---|
| `schema` | int | Must be 1 |
| `job_id` | string | `j_` plus 32 hex digits; names the cgroup |
| `rootfs` | path | Read-only runtime tree (absolute) |
| `argv` | string array | Program and arguments |
| `env` | object | Exact environment for the target |
| `cwd` | string | Must be `/work` |
| `limits` | object | `time_ms`, `cpu_ms`, `mem_bytes`, `pids`, `output_bytes`, `fsize_bytes`, `workdir_bytes`, `nofile` |
| `network` | string | `none` or `loopback` |
| `seccomp` | object | `default`, `allow[]`, `errno_syscalls[]`, `arg_rules[]` |
| `mounts` | array | Extra read-only binds: `{source, target}` |
| `inputs_dir` | path | Directory whose files are copied into `/work` |
| `scratch_dir` | path | Empty directory used as the mount point of the new root |
| `outputs_dir`, `artifacts` | path, string array | Optional, for flow artifacts (2.15) |
| `stdin_path`, `stdout_path`, `stderr_path` | paths | Host files for input and captured output |
| `cgroup_base` | path | Delegated cgroup directory under which the job cgroup is created |
| `on_output_limit` | string | `kill` (default) or `truncate` |
| `degraded_ok` | bool | Allows running without cgroups |

**Seccomp object:**

| Key | Meaning |
|---|---|
| `default` | Action for everything not allowed: `kill_process` (default) or `trap` |
| `allow` | Syscall names that are always allowed |
| `errno_syscalls` | `{name, errno}`: syscalls that fail with that errno instead of killing (used for `clone3`) |
| `arg_rules` | `{syscall, args:[{index, op, value, mask?}]}`: the syscall is allowed only if all conditions hold; several rules for one syscall are OR-ed; `op` is `eq`, `ne`, `lt`, `ge`, or `masked_eq` |

**Limit ranges:** `time_ms` 10 to 3 600 000; `cpu_ms` 10 to 3 600 000; `mem_bytes` 1 MiB to 64 GiB; `pids` 1 to 65 535; `output_bytes` 1 KiB to 1 GiB; `fsize_bytes` 1 to 8 GiB; `workdir_bytes` 4 KiB to `mem_bytes`; `nofile` 16 to 4096.

**Rejection cases (exit 71, no sandbox created):**

| Condition |
|---|
| Missing required field, unknown field, or `schema` other than 1 |
| Policy over 1 MiB, nesting deeper than 16, or invalid UTF-8 |
| Any limit outside its range, or `workdir_bytes` above `mem_bytes` |
| `rootfs`, `inputs_dir`, `scratch_dir`, or any host path not absolute, or not an existing directory of the right type |
| `scratch_dir` not empty |
| Empty `argv`, an entry containing NUL, more than 64 entries, or an entry over 4 KiB |
| `env` over 32 entries, a bad name, or a NUL in name or value |
| `network` not `none` or `loopback` |
| `cwd` other than `/work` |
| A mount `target` that is relative, contains `..`, or lies under `/proc`, `/dev`, `/work`, `/tmp`, `/out`, or `/etc` |
| Unknown syscall name in `allow`, `errno_syscalls`, or `arg_rules`; a duplicate in `allow` |
| `outputs_dir` without `artifacts`, or an artifact name that is absolute, has `..`, or contains `/` |
| `job_id` not matching `^j_[0-9a-f]{32}$` |

## 2.4 Execution steps

The core executes these steps in this order. Each has a name used in the error object and by `SANDRUNNER_FAIL_AT`. Failure at any step stops the run, tears down, and reports (exit 70 unless noted).

| # | Step name | Process | Action |
|---|---|---|---|
| 1 | `intake` | Launcher | Parse arguments, read and validate the policy (exit 71 on failure) |
| 2 | `env_check` | Launcher | Fast checks: euid rule, `cgroup_base` writable, files readable (exit 72 on environment failure) |
| 3 | `cgroup_create` | Launcher | Create `<cgroup_base>/sandrunner-<job_id>`, write limits, open its directory descriptor |
| 4 | `pipes` | Launcher | Create the sync, report, stdin, stdout, and stderr pipes |
| 5 | `clone3` | Launcher | Clone the shim into new namespaces and the cgroup |
| 6 | `idmap` | Launcher | Write `setgroups`, `gid_map`, `uid_map` |
| 7 | `sync_go` | Launcher | Release the shim |
| 8 | `sync_wait` | Shim | Wait for release; an abort byte means exit quietly |
| 9 | `uts` | Shim | Set hostname `sandbox` |
| 10 | `mount_private` | Shim | Make all mounts recursively private |
| 11 | `mount_root` | Shim | Mount a size-limited tmpfs on `scratch_dir`, create the directory skeleton |
| 12 | `mount_binds` | Shim | Read-only binds of the rootfs and extra mounts |
| 13 | `mount_work` | Shim | Mount `/work`, `/tmp`, optional `/out`; copy `inputs_dir` into `/work` |
| 14 | `mount_proc` | Shim | Mount procfs for the new PID namespace |
| 15 | `mount_dev` | Shim | Create the minimal `/dev` |
| 16 | `mount_etc` | Shim | Write the generated `/etc` files |
| 17 | `mount_mask` | Shim | Mask and read-only sensitive `/proc` paths |
| 18 | `loopback` | Shim | Bring up `lo` if `network` is `loopback` |
| 19 | `limit_ns` | Shim | Lower nested namespace limits (hardening, failure is not fatal) |
| 20 | `pivot_root` | Shim | Switch root, detach and remove the old root, remount root read-only |
| 21 | `no_new_privs` | Shim | Set `no_new_privs` |
| 22 | `fork_target` | Shim | Fork the target, then drop the shim's own capabilities and make it non-dumpable |
| 23 | `stdio` | Target | Attach pipes to fds 0, 1, 2; `chdir("/work")`; new session |
| 24 | `rlimit` | Target | Apply rlimits |
| 25 | `caps` | Target | Securebits, bounding set, ambient set, `capset` to empty |
| 26 | `close_fds` | Target | `close_range` everything above 2 |
| 27 | `seccomp` | Target | Install the filter (the last restriction) |
| 28 | `execve` | Target | Execute the program; failure is reported through a close-on-exec pipe |
| 29 | `supervise` | Launcher | Event loop (2.12) |
| 30 | `collect` | Launcher | Read cgroup counters, verify artifacts |
| 31 | `teardown` | Launcher | Remove the cgroup, close fds |
| 32 | `result` | Launcher | Emit the one result |

Failures that are not isolation failures: an `execve` error such as `ENOENT` is a user-caused `runtime_error`, not an `internal_error` (2.11).

**Errno to exit code 72 mapping** (anything else is 70):

| Step | Errno | Message |
|---|---|---|
| `clone3` | `EPERM`, `EACCES`, `ENOSPC`, `EINVAL` | User namespaces unavailable or limit reached |
| `idmap` | `EPERM` | Not allowed to write id maps |
| `mount_private` (first mount) | `EPERM` | Namespace capabilities denied; likely `kernel.apparmor_restrict_unprivileged_userns` or another LSM; see the operations guide |
| `cgroup_create` | `EACCES`, `EROFS`, `ENOENT` | cgroup base not delegated or missing (unless `degraded_ok`) |

## 2.5 Environment checks and `probe`

`probe` runs every check, never stops at the first failure, and prints one report. It exits 0 if no required check failed, otherwise 72.

| Check | Required | Pass condition |
|---|---|---|
| `kernel_version` | yes | 5.14 or newer |
| `userns_max` | yes | `user.max_user_namespaces` above 0 |
| `userns_clone_sysctl` | yes, if the sysctl exists | `kernel.unprivileged_userns_clone` equals 1 |
| `apparmor_userns_sysctl` | info | Reports the value of `kernel.apparmor_restrict_unprivileged_userns`; a value of 1 is not itself a failure (the trial decides) |
| `seccomp_available` | yes | `prctl(PR_GET_SECCOMP)` works |
| `cgroup_v2_mounted` | yes | cgroup2 at `/sys/fs/cgroup` |
| `cgroup_base_writable` | yes (unless degraded allowed) | A trial directory `sandrunner-probe-<pid>` can be created and removed under `cgroup_base` |
| `cgroup_controllers` | yes (unless degraded allowed) | `memory`, `pids`, `cpu` are available and enabled in `cgroup.subtree_control` of the base |
| `cgroup_kill_file` | yes (unless degraded allowed) | `cgroup.kill` exists |
| `cgroup_memory_peak` | warn | `memory.peak` exists (kernel 5.19+); otherwise `peak_mem_kb` is `null` |
| `clone3_available` | warn | `clone3` works; on `ENOSYS` the fallback path is used (2.6) |
| `pidfd_available` | yes | `pidfd_open` works |
| `trial_sandbox` | yes | A real trial succeeds: new user, PID, mount, network, IPC, UTS namespaces, tmpfs, procfs, `pivot_root`, dropping caps, installing a filter, exiting |
| `rootfs_present` | only with `--rootfs` | Directory exists and is not writable by this user |

Each check yields `status` (`pass`, `fail`, `warn`, `skip`), a `message`, and a `remedy` text for failures. The JSON report is `{schema, ok, core_version, kernel, arch, cgroup_base, checks[]}`.

## 2.6 Namespaces and identity

| Item | Requirement |
|---|---|
| Namespaces | `clone3` flags `CLONE_NEWUSER`, `NEWPID`, `NEWNS`, `NEWNET`, `NEWIPC`, `NEWUTS`, `CLONE_PIDFD`, `CLONE_INTO_CGROUP` (when a cgroup is used) |
| Fallback | If `clone3` returns `ENOSYS` (an old container profile), use `clone`, and place the child into the cgroup by writing `cgroup.procs` while it waits on the sync pipe; the result records nothing different, and `probe` warns |
| Id map | Inside uid and gid are 1000, mapped to the caller's real ids; one id each; `setgroups` is written as `deny` before `gid_map` |
| Network | A fresh network namespace with no interfaces up; `loopback` brings up only `lo` |
| Hostname | `sandbox` |
| PID view | The shim is PID 1; host processes are invisible |

What each namespace gives the target:

| Namespace | Observable effect |
|---|---|
| user | Its ids are mapped; it holds no host capabilities |
| PID | `getpid()` of the shim is 1; no host pids in `/proc` |
| mount | Own mount table; host mounts gone after `pivot_root` |
| network | No interfaces, or only `lo` |
| IPC | No host SysV IPC or POSIX queues |
| UTS | Own hostname |

## 2.7 cgroup

| File | Value | Guarantee |
|---|---|---|
| `memory.max` | `mem_bytes` | Allocation beyond triggers an OOM kill inside the group |
| `memory.swap.max` | `0` | No swap |
| `memory.oom.group` | `1` | The whole group dies together on OOM |
| `pids.max` | `pids` | `fork`/`clone` beyond the limit fails with `EAGAIN` |
| `cpu.max` | `<quota> <period>` | Share cap; default 100% of one core (`100000 100000`) |
| `io.max` | per device | Optional, later phase |

Counters read at the end: `memory.peak` (if present), `memory.events` (`oom_kill`), `pids.events` (`max`), `cpu.stat` (`usage_usec`). The CPU reading at `STARTED` is recorded, and `cpu_ms` is the difference, so setup work is excluded. `memory.peak` includes setup (the copied inputs count).

Because tmpfs pages are charged to the cgroup, the usable memory is `mem_bytes` minus current tmpfs usage. This is documented and is why `workdir_bytes` cannot exceed `mem_bytes`.

`cgroup_base` must be a cgroup that holds no processes and has the controllers enabled. The core never moves existing processes or rearranges the hierarchy; `probe` explains what is missing.

Without a cgroup (`degraded_ok` and no usable base), the core runs with rlimits only: `RLIMIT_AS` equal to `mem_bytes` and a best-effort `RLIMIT_NPROC` equal to `pids`. Counters are `null` and the result has `degraded: true`. The absence of a cgroup is never silent.

## 2.8 Filesystem

**What the target sees:**

| Path | Source | Mode | Notes |
|---|---|---|---|
| `/` | tmpfs, assembled by the shim | read-only after setup | Skeleton only |
| `/usr`, `/lib`, `/lib64`, `/bin` | Binds from `rootfs` | read-only, `nosuid`, `nodev` | Runtime and libraries |
| extra `mounts` | Binds from the policy | read-only | Targets validated (2.3) |
| `/work` | tmpfs, `size=workdir_bytes`, `nr_inodes=8192`, owned by uid 1000 | read-write, `nosuid`, `nodev`, executable | Inputs copied here; working directory |
| `/tmp` | tmpfs, 16 MiB, `nr_inodes=1024` | read-write, `nosuid`, `nodev`, `noexec` | Scratch |
| `/out` | bind of `outputs_dir` | read-write, `nosuid`, `nodev`, `noexec` | Only for flow compile steps |
| `/proc` | New procfs | read-only paths masked (below) | |
| `/dev` | tmpfs with `null`, `zero`, `urandom`, `random`, `full` bound from the host; symlinks `fd`, `stdin`, `stdout`, `stderr` | | No `tty`, no `pts`, no `shm` |
| `/etc` | Generated: `passwd`, `group`, `hosts`, empty `resolv.conf` | read-only | No host `/etc` |
| `/sys` | absent | n/a | Never mounted |

**Rules:**

1. Mount propagation is made recursively private before anything else.
2. Read-only binds use two steps (bind, then remount read-only). The remount must carry over the flags already locked on the source mount (`nosuid`, `nodev`, `noexec`, `relatime`), or the kernel refuses it in a user namespace.
3. Mounts are built under `scratch_dir`, `pivot_root` switches to it, the old root is detached and removed, and the root is remounted read-only.
4. Bind sources are opened as `O_PATH` descriptors, verified with `fstat` (directory, not a symlink), and bound through the descriptor path, so a path swap cannot redirect them.
5. Input files are copied with `openat` relative to directory descriptors: regular files only, symlinks and special files refused.
6. All mounts exist only in the shim's mount namespace. No mount is ever visible on the host, so none needs cleaning.

**Masked `/proc` paths** (the same set as the OCI runtime defaults): masked with an empty bind: `/proc/asound`, `/proc/acpi`, `/proc/kcore`, `/proc/keys`, `/proc/latency_stats`, `/proc/timer_list`, `/proc/timer_stats`, `/proc/sched_debug`, `/proc/scsi`; read-only: `/proc/bus`, `/proc/fs`, `/proc/irq`, `/proc/sys`, `/proc/sysrq-trigger`.

**Verifiable outcomes:** listing `/` shows only the entries above; `/etc/shadow` and `/root` do not exist; writing under `/usr` returns `EROFS`; the program cannot open `/proc/1/exe` (the shim is non-dumpable); `/proc/self/mountinfo` shows host paths only for the intended read-only binds.

## 2.9 Privilege reduction

| Action | Where | Observable outcome |
|---|---|---|
| `no_new_privs` | Shim, inherited | `NoNewPrivs: 1` in `/proc/self/status` |
| Securebits (`NOROOT`, `NO_SETUID_FIXUP`, `KEEP_CAPS`, `NO_CAP_AMBIENT_RAISE`, all locked) | Target | Capabilities cannot be regained through uid 0 semantics |
| Bounding set cleared | Target | `CapBnd: 0000000000000000` |
| Ambient, effective, permitted, inheritable cleared | Target | `CapAmb`, `CapEff`, `CapPrm`, `CapInh` all zero |
| Shim drops its own capabilities and sets `PR_SET_DUMPABLE=0` | Shim, after forking the target | The target cannot read or trace PID 1 |
| Inherited fds closed | Target | `/proc/self/fd` lists only 0, 1, 2 |

| Rlimit | Value |
|---|---|
| `RLIMIT_CPU` | `cpu_ms` rounded up to seconds, plus 1 (backstop) |
| `RLIMIT_FSIZE` | `fsize_bytes` |
| `RLIMIT_NOFILE` | `limits.nofile` |
| `RLIMIT_CORE` | 0 |
| `RLIMIT_STACK` | 8 MiB |
| `RLIMIT_MEMLOCK`, `RLIMIT_MSGQUEUE` | 0 |
| `RLIMIT_AS` | off by default; only in degraded mode |

## 2.10 Seccomp

| Category | Examples | Decision |
|---|---|---|
| Basic I/O and memory | `read`, `write`, `openat`, `close`, `mmap`, `munmap`, `brk`, `fstat` | allow, from the policy |
| Process basics | `execve`, `execveat`, `exit_group`, `futex`, `clock_gettime`, `getpid` | allow |
| Process creation | `clone` with only thread or fork flags, `fork`, `vfork` | allow, with an argument rule that forbids every `CLONE_NEW*` flag |
| `clone3` | | fail with `ENOSYS` (`errno_syscalls`); glibc then falls back to `clone`, whose flags can be checked |
| Network | `socket`, `connect`, `bind` | deny; a profile may allow `socket` with `AF_UNIX` only |
| `ioctl`, `prctl`, `personality` | | allow only the request codes the profile lists |
| Debug and inspection | `ptrace`, `process_vm_readv`, `process_vm_writev` | deny |
| Mounts and roots | `mount`, `umount2`, `pivot_root`, `chroot`, `fsopen`, `fsmount`, `fsconfig`, `move_mount`, `open_tree`, `mount_setattr` | deny |
| Namespaces | `unshare`, `setns` | deny |
| Kernel interfaces | `bpf`, `perf_event_open`, `userfaultfd`, `keyctl`, `add_key`, `request_key`, `io_uring_*`, `open_by_handle_at`, `name_to_handle_at`, `quotactl` | deny |
| System control | `reboot`, `kexec_load`, `kexec_file_load`, `init_module`, `finit_module`, `delete_module`, `swapon`, `swapoff`, `settimeofday`, `clock_settime`, `adjtimex`, `sethostname`, `setdomainname`, `acct`, `mknod`, `mknodat` | deny |
| Foreign ABIs | 32-bit and x32 syscalls | deny by the architecture check |

**Rules:**

1. The allowlist comes from the policy; the core has no built-in list and rejects unknown names (2.3).
2. The filter begins with an architecture check, so a call through another ABI (`int 0x80`, or a syscall number with the x32 bit set) is killed.
3. The default action is `kill_process`: the program dies with `SIGSYS` and cannot catch it, so the verdict stays `policy_violation`. The alternative `trap` is for development.
4. `execve` is allowed in every profile, because the filter cannot count calls or read the path; the filter is inherited by everything the target starts.
5. The filter is installed last, immediately before `execve`.
6. Supported architectures: `x86_64` first, `aarch64` later.

## 2.11 Running the target

| Item | Rule |
|---|---|
| Descriptors | fd 0 is the stdin pipe, fd 1 and 2 are the stdout and stderr pipes, nothing else |
| Working directory | `/work` |
| Environment | Exactly the policy's `env`; the core adds nothing and the host environment is never inherited |
| Program path | An absolute `argv[0]` is used as given; otherwise it is searched using the `PATH` value from the policy `env` (default `/usr/bin:/bin`), inside the sandbox only |
| `execve` failure | The target writes the errno to a close-on-exec pipe; the shim relays `EXEC_FAILED`; the verdict is `runtime_error` with `error: {step: "execve", errno, message}`; for `ENOENT` the message is "program not found in sandbox" |
| Session | The target calls `setsid`, so it has no controlling terminal |

## 2.12 Supervision

**Time rules:**

| Item | Rule |
|---|---|
| Setup deadline | 5 s from `clone3`; exceeding it is `internal_error` with step `setup_timeout` |
| Wall deadline | `time_ms` counted from `STARTED` (`execve` succeeded) |
| `time_ms` in the result | From `STARTED` to the moment the exit is observed |
| `setup_ms` | From `clone3` to `STARTED` |
| CPU deadline | `cpu_ms` against `cpu.stat` minus its reading at `STARTED`, polled every 50 ms |

**Events and reactions:**

| Event | Reaction | Flag |
|---|---|---|
| Target exits | Collect status and rusage, drain pipes until EOF (bounded) | none |
| Wall deadline reached | Kill (below) | `timed_out`, reason `wall` |
| CPU deadline reached | Kill | `timed_out`, reason `cpu` |
| A stream reaches `output_bytes` | `kill`: kill; `truncate`: keep reading and discard | `output_exceeded` (stream), or only the truncation flag |
| `memory.events` shows `oom_kill` above 0 | Record | `oom_killed` |
| Killed by `SIGSYS` | Record | `sigsys` |
| `SIGTERM`, `SIGINT`, `SIGHUP` received | Kill | `cancelled` |
| The result channel reader closes (`POLLERR` on the result fd) | Kill, clean up, exit 73 | none |
| Stdin reader closes early (`EPIPE`) | Ignore | none |
| `SETUP_ERROR` or `EXEC_FAILED` from the shim | Handle per 2.4 and 2.11 | none |

If the exit and a deadline are ready in the same loop iteration, the exit wins (the deadline flag is set only if the target had not yet been observed exiting).

**Kill procedure:**

1. In cgroup mode, write `1` to `cgroup.kill`; otherwise send `SIGKILL` to the shim through the pidfd (which tears down the whole PID namespace).
2. Wait for the shim to exit and for `cgroup.events` to show `populated 0`, bounded at 5 s.
3. If the cgroup stays populated, report `internal_error` step `kill`, keep the cgroup for the library's sweeper, and exit 70.

**Output capture:** the launcher reads the stdout and stderr pipes (non-blocking) and appends to `stdout_path` and `stderr_path`, opened exclusively with no symlink following. It counts bytes per stream. Binary data is passed through unchanged. After the target exits, remaining data is drained until EOF, because anything still in the pipe belongs to the program.

**Stdin:** the launcher writes the content of `stdin_path` into the stdin pipe from the same loop, then closes it. A closed read end is ignored.

**Orphans:** when the target exits, the shim exits as well, and the kernel kills every other process in the PID namespace. Nothing the program started survives (G6).

## 2.13 Verdict classification

The first matching row wins:

| # | Status | Condition |
|---|---|---|
| 1 | `internal_error` | A setup step failed or a supervision failure occurred (never produced by the target) |
| 2 | `cancelled` | The `cancelled` flag is set |
| 3 | `timeout` | `timed_out` is set (reason `wall` or `cpu`) |
| 4 | `memory_limit` | `oom_killed` is set |
| 5 | `output_limit` | `output_exceeded` is set |
| 6 | `policy_violation` | The target was killed by `SIGSYS` |
| 7 | `runtime_error` | Any other signal, a non-zero exit, or `execve` failed |
| 8 | `ok` | Exit code 0 and no flags |

A program that sends itself `SIGSYS` is reported as `policy_violation`; this is accepted as harmless. `compile_error` does not exist in the core.

## 2.14 Result object

| Field | Type | Meaning |
|---|---|---|
| `schema` | int | 1 |
| `status` | string | Verdict from 2.13 |
| `reason` | string or null | `wall`, `cpu`, `stdout`, `stderr` for timeouts and output limits |
| `exit` | int or null | Exit code; null when killed or never started |
| `signal` | string or null | Name of the killing signal |
| `time_ms` | int | Wall time from `STARTED` |
| `cpu_ms` | int or null | CPU time (cgroup delta, or rusage in degraded mode) |
| `setup_ms` | int | Sandbox setup time |
| `peak_mem_kb` | int or null | From `memory.peak` |
| `oom_killed` | bool | |
| `pids_limit_hit` | bool | `pids.events` shows `max` above 0 (informational) |
| `stdout_bytes`, `stderr_bytes` | int | Bytes captured |
| `stdout_truncated`, `stderr_truncated` | bool | |
| `degraded` | bool | Ran without cgroups |
| `artifacts` | array | `{name, size}` for accepted artifacts |
| `error` | object or null | `{step, errno, message}` for setup failures and `execve` failure |
| `core_version` | string | |

The result is written once as a single JSON object to the result channel, which is then closed. Writing to a file target uses a temporary name and a rename.

## 2.15 Artifacts

| Rule | Behavior |
|---|---|
| Export | `outputs_dir` is bound read-write at `/out` in the sandbox |
| Verification after the run | The directory may contain only regular files named in `artifacts`, each at most `fsize_bytes`; anything else is deleted |
| Accepted | Listed in the result's `artifacts` |
| Violation | Extra or oversized entries are removed and the status becomes `output_limit` |

The disk used inside `outputs_dir` is bounded per file by `RLIMIT_FSIZE` but not by file count or total; operators should place the workspace base on a size-limited filesystem (see the limitations document).

## 2.16 Teardown and cleanup

After every outcome, including failures, the core removes the cgroup directory (after the group is empty), closes every descriptor, and leaves the workspace files for the library. No mounts need removal, because they existed only in the namespace. The exit paths are covered by scope guards (3.3).

## 2.17 Diagnostics

| Rule | Behavior |
|---|---|
| Log levels | `error` (default), `info`, `debug` via `--log-level` |
| Destination | The launcher's stderr as single lines `core: <level>: <message>`, at most 16 KiB per run |
| Never logged | Environment values, argv values, program output, and file contents |

## 2.18 Failure injection (test builds)

With the CMake option `SANDRUNNER_TEST_HOOKS`, `SANDRUNNER_FAIL_AT=<step name>` makes that step fail with a synthetic errno (default `EIO`, overridable with `SANDRUNNER_FAIL_ERRNO`). Test builds also accept `SANDRUNNER_TEST_NO_SECCOMP=1` for running under sanitizers. Production builds contain neither hook, and a test verifies that the production binary ignores both variables.

## 2.19 Privilege mode

| Situation | Behavior |
|---|---|
| Effective uid is not 0 | Normal rootless operation |
| Effective uid is 0, no `--allow-root` | Refuse, exit 72, with a clear message |
| Effective uid is 0 with `--allow-root` | Same flow; the inside id 1000 maps to `--map-uid` and `--map-gid` (default 65534), never to host root |

---

# 3) Technical requirements

## 3.1 Build and stack

| Item | Requirement |
|---|---|
| Language and build | C++20, CMake, GCC 12+ or Clang 15+ |
| Libraries | libseccomp 2.5+, one JSON library, a unit-test framework (doctest or Catch2); nothing else |
| Hardening flags | `-Wall -Wextra -Werror`, `-fstack-protector-strong`, `-D_FORTIFY_SOURCE=2`, PIE, `-Wl,-z,relro,-z,now` |
| Linking | Static for the C++ runtime; libseccomp static or bundled for the container image |
| Banned | `system()`, shell invocation, `strcpy`-family functions, `sprintf` |

## 3.2 Module layout

`main`, `args`, `policy` (parse and validate), `errors`, `sys` (syscall wrappers and RAII descriptors), `probe`, `cgroup`, `userns` (clone and id maps), `shim`, `mounts`, `caps`, `rlimits`, `seccomp`, `target`, `report` (the internal protocol), `supervise`, `verdict` (pure), `result`, `teardown`.

## 3.3 Error handling

| ID | Requirement |
|---|---|
| CORE-T1 | Every syscall goes through a wrapper returning `expected<T, SysError>` with the step name and errno; no unchecked call anywhere |
| CORE-T2 | Exceptions are confined to JSON parsing and caught at one boundary (exit 71); the rest of the code does not throw |
| CORE-T3 | Resources (descriptors, the cgroup directory, the shim pid) are owned by RAII guards so every error path cleans up |
| CORE-T4 | The errno-to-exit mapping (2.4) is one table in one place |

## 3.3a Process model and internal protocol

| ID | Requirement |
|---|---|
| CORE-T5 | The launcher is single-threaded, so `PR_SET_PDEATHSIG` semantics and code between `clone3` and `execve` are safe |
| CORE-T6 | The launcher and the shim each set `PR_SET_PDEATHSIG(SIGKILL)` and re-check `getppid()` after setting it; if the library dies, the launcher dies, the shim dies, and the namespace is torn down |
| CORE-T7 | Launcher to shim: a sync pipe carrying `GO` or `ABORT` |
| CORE-T8 | Shim to launcher: a report pipe with fixed binary messages: `STARTED`, `SETUP_ERROR{step, errno}`, `EXEC_FAILED{errno}`, `EXITED{code}`, `SIGNALED{signal}`, followed by a rusage block `{utime_us, stime_us, maxrss_kb}` of the reaped descendants |
| CORE-T9 | The shim reports the target's status through this pipe rather than through its own exit code, because exit codes lose signals and values above 255 |
| CORE-T10 | Exec failure detection uses a pipe marked close-on-exec: end-of-file means the `execve` succeeded |
| CORE-T11 | The launcher keeps no descriptor open to the target except the three stdio pipes' own ends |

## 3.4 Kernel features

| Feature | Minimum kernel | Use |
|---|---|---|
| `clone3`, `CLONE_PIDFD` | 5.3 | Namespaces and a pidfd for the shim |
| `CLONE_INTO_CGROUP` | 5.7 | Race-free placement |
| `close_range` | 5.9 | Closing inherited descriptors |
| `cgroup.kill` | 5.14 | Killing a whole group (the overall minimum) |
| `memory.peak` | 5.19 | Optional peak memory |
| `openat2` | 5.6 | Safe path resolution |

## 3.5 Path and descriptor hygiene

| ID | Requirement |
|---|---|
| CORE-T12 | Host paths from the policy are opened once; later operations use the descriptors |
| CORE-T13 | `openat2` with `RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS | RESOLVE_NO_MAGICLINKS` (or `openat` with `O_NOFOLLOW` where unavailable) for any path under a directory the target could influence |
| CORE-T14 | All descriptors are close-on-exec unless explicitly inherited; `close_range` runs in the target before the filter is installed |
| CORE-T15 | Output files are created with `O_CREAT | O_EXCL | O_NOFOLLOW`, mode 0600 |

## 3.6 Seccomp implementation

| ID | Requirement |
|---|---|
| CORE-T16 | The filter is built with libseccomp from the policy; the default action is `SCMP_ACT_KILL_PROCESS`; `errno_syscalls` become `SCMP_ACT_ERRNO` rules |
| CORE-T17 | `SCMP_FLTATR_CTL_OPTIMIZE` enabled; the native architecture only |
| CORE-T18 | A snapshot test exports the generated filter (`seccomp_export_pfc`) for every shipped test policy and fails on unreviewed change |
| CORE-T19 | A test confirms that an `int 0x80` call and a syscall with the x32 bit are killed |

## 3.7 Supervision implementation

| ID | Requirement |
|---|---|
| CORE-T20 | One `poll` loop over: the shim pidfd, the report pipe, stdout and stderr pipes, the stdin pipe (while pending), a wall `timerfd`, a 50 ms CPU `timerfd`, a `signalfd` (`SIGTERM`, `SIGINT`, `SIGHUP`), the result fd (`POLLERR`), and `cgroup.events` (`POLLPRI`) after a kill |
| CORE-T21 | All descriptors non-blocking; `SIGPIPE` ignored; the signals above blocked and read through the `signalfd` |
| CORE-T22 | The verdict is a pure function of a facts struct (flags, exit kind, code, signal, setup error), table-tested |
| CORE-T23 | Monotonic clock only for all times |

## 3.8 Mount implementation notes

| ID | Requirement |
|---|---|
| CORE-T24 | `mount(NULL, "/", NULL, MS_REC | MS_PRIVATE, NULL)` is the first mount call in the shim |
| CORE-T25 | Remounting read-only first reads the source mount's flags with `statvfs` and ORs them in |
| CORE-T26 | `limit_ns` writes `0` to the `user.max_*_namespaces` sysctls inside the new user namespace before `/proc/sys` is made read-only; failure is logged, not fatal |
| CORE-T27 | tmpfs mounts set `mode`, `uid`, `gid`, `size`, and `nr_inodes` explicitly |

## 3.9 JSON

| ID | Requirement |
|---|---|
| CORE-T28 | The policy parser rejects unknown fields and enforces the 1 MiB and depth limits before building objects |
| CORE-T29 | The result is serialized with a fixed field order and written with one `write` loop |
| CORE-T30 | The parser is fuzzed (libFuzzer) with no crashes or hangs |

## 3.10 Non-functional

| ID | Requirement |
|---|---|
| CORE-T31 | Sandbox setup (`clone3` to `STARTED`) p95 under 30 ms for a Python rootfs and a small input set on a typical machine |
| CORE-T32 | Launcher memory under 8 MiB resident, no allocation proportional to program output |
| CORE-T33 | 50 launcher instances in parallel on one host do not interfere (distinct cgroups, no shared files) |
| CORE-T34 | The core never takes locks or writes shared state outside its own cgroup and output files |

## 3.11 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Policy validation (each rejection in 2.3), verdict table (30+ cases), errno-to-exit mapping, id-map strings, mount option math, rule builder | doctest or Catch2 |
| Integration, isolation | Each row of 2.8 to 2.10 checked from inside, using small static attacker programs and a busybox rootfs | test harness |
| Resource | Fork bomb, memory hog, stack blow-out, CPU spin, sleeper, disk fill, file-size, output flood, fd exhaustion | attacker programs |
| Failure injection | One run per step name with `SANDRUNNER_FAIL_AT`: expected exit code, valid result, target never ran, nothing left behind | harness |
| fd hygiene | The target lists `/proc/self/fd` and expects only 0, 1, 2 | attacker |
| Result forgery | A target printing a valid-looking JSON object does not change the result | attacker |
| Leak checks | After 1000 sequential runs: no `sandrunner-*` cgroups, no stray processes, host `mountinfo` unchanged | script |
| Supervision | Cancel, timeout, reader-disappears (exit 73), OOM, output cap (both modes) | integration |
| Sanitizers | ASan and UBSan on unit tests and on a run under `SANDRUNNER_TEST_NO_SECCOMP` | CI job |
| Fuzzing | Policy parser, argument parser | libFuzzer |
| Compatibility | Ubuntu 22.04 and 24.04, Debian 12, Fedora, rootless, and inside Docker | CI matrix |

## 3.12 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.4 (fail closed) | For each step name: exit 70 (or 72), a valid `internal_error`, the marker file the program would write is absent |
| 2.8 | `/etc/shadow` absent, write under `/usr` gives `EROFS`, `/proc/1/exe` unreadable |
| 2.9 | `/proc/self/status` shows zero capability sets and `NoNewPrivs: 1` |
| 2.10 | An attacker calls each denied syscall; each ends with `signal: SIGSYS` and `policy_violation`; `clone3` returns `ENOSYS`; a `clone` with `CLONE_NEWUSER` is killed |
| 2.12 | A double-forking daemon is gone after the run; a flood is cut at the cap |
| 2.12 (reader gone) | Closing the result pipe mid-run: the cgroup is removed and the exit code is 73 |
| 2.13 | Table test covering every flag combination and its expected verdict |
| 2.18 | The production binary ignores `SANDRUNNER_FAIL_AT` |

---

# 4) Sequence diagrams

The core has three internal actors, shown on separate lifelines: the launcher, the init shim, and the target. The first diagram is the normal run from policy to result.

The third diagram covers the failures that occur before or at program start: a setup failure inside the sandbox, a program that cannot be executed, the `probe` command, and a rejected policy.

---

# Open decisions for this domain

Items marked "Correction" change something I wrote earlier.

| # | Question | My recommendation |
|---|---|---|
| D24 | Correction: the seccomp default action is `kill_process`, not `TRAP`. With `TRAP` a program can install a `SIGSYS` handler and keep running, which hides the violation from classification. `kill_process` cannot be caught and still ends with `SIGSYS`. `clone3` returns `ENOSYS` so glibc falls back to `clone`, whose flags the filter can check | Yes. `trap` stays available for development |
| D25 | Correction: `execve` is allowed, not "allowed once". Classic seccomp cannot count calls or read the path argument, and the filter is inherited by every child | Yes, and document it |
| D26 | Correction: the kernel floor stays 5.14, but `memory.peak` needs 5.19. Below that, `peak_mem_kb` is `null` and `probe` warns (the result field is already nullable) | Yes. Raising the floor to 5.19 would exclude Ubuntu 22.04's default kernel |
| D27 | The shim reports the target's status through a report pipe, not through its own exit code (exit codes lose signals and values above 255). The launcher and shim both use `PR_SET_PDEATHSIG` | Yes |
| D28 | Wall time starts at `STARTED` (`execve` succeeded), CPU time is a delta from that point, and setup time is reported separately as `setup_ms` with a 5 s setup deadline | Yes |
| D29 | Policy additions: `job_id`, `inputs_dir`, `scratch_dir`, `cgroup_base`, `artifacts`, `on_output_limit`, `seccomp.errno_syscalls`. Result additions: `reason`, `setup_ms`, `pids_limit_hit`, `artifacts`, `core_version` | Yes. None are frozen yet, so the library must adopt them |
| D30 | Flow artifacts leave the sandbox through a read-write `/out` bind and post-run verification. Disk use inside `outputs_dir` is bounded per file but not in total | Yes for now. Operators should put the workspace base on a size-limited filesystem; this goes into the limitations document |
| D31 | If the result reader disappears (`POLLERR` on the result fd), the core kills the cgroup, cleans up, and exits 73. This is belt and braces with `PDEATHSIG` | Yes |
| D32 | AppArmor detection: the sysctl alone is not conclusive. The authoritative check is the `trial_sandbox` probe, plus mapping `EPERM` at `clone3` or at the first mount to exit 72 with a remedy | Yes |
| D33 | Root mode: refuse to run as euid 0 unless `--allow-root`; the inside id maps to 65534, never to host root | Yes |
| D34 | Architectures: `x86_64` first, `aarch64` later; other ABIs are killed by the architecture check | Yes |
| D35 | `cgroup_base` must be a process-free cgroup with the controllers enabled; the core never moves processes (systemd's `DelegateSubgroup=` is the documented way to get this) | Yes |

# What this creates for other domains

| Domain | Requirement |
|---|---|
| `sandrunner` library | Policy builder must set `job_id`, `inputs_dir`, `scratch_dir` (an empty directory per step), `cgroup_base`, `artifacts`, `on_output_limit`, `errno_syscalls`; it must guarantee `workdir_bytes` is at most `mem_bytes`; the result validator must accept the new fields (`reason`, `setup_ms`, `pids_limit_hit`, `artifacts`, `core_version`) and treat exit code 73 as a core failure |
| `sandrunner` library | Spawn the core from a runtime worker thread, never a blocking-pool thread: `PDEATHSIG` fires when the spawning thread exits, so a pool thread timing out could kill a healthy core |
| `sandrunner` library | Seccomp allowlists in profiles must include `execve` and `execveat`, and must list `clone3` under `errno_syscalls` rather than `allow` |
| Docker document | Document `clone3` blocked by the default container profile (the fallback path works but `probe` warns), masked `/proc` breaking the trial mount, and delegated cgroups |
| Limitations document | Disk use in `outputs_dir`, `/proc/self/cgroup` revealing the host cgroup path, `/proc/self/mountinfo` revealing host rootfs paths, and the `SIGSYS` self-signal case |

After you confirm or change D24 to D35, the remaining domains are `jobs-store` and `audit`. Both are small compared to the core, and `audit` still carries the open point about the audit schema (`steps`, `source`, `recovered`, `incomplete`).