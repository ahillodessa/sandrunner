# sandrunner

Run untrusted programs inside a tightly restricted Linux sandbox and get a precise, machine-readable report of what happened.

> **Status: design phase.** All seven domains are specified (see [Documentation](#documentation)). Commands and endpoints in this README describe the planned interface. The roadmap table at the end shows what is implemented.

## Why

Online judges, CI systems, teaching platforms, and "run this snippet" features all execute code they do not trust. A plain `subprocess.run` gives you an exit code and nothing else: the code can read your files, call the network, fork without limit, and fill your memory.

`sandrunner` runs one program in an isolated environment, enforces hard limits, and reports a classified verdict with measurements:

```json
{"status":"memory_limit","time_ms":412,"peak_mem_kb":131072,"exit":null}
```

It is a small, auditable, purpose-built alternative to running containers for short disposable jobs. Similar tools worth studying: bubblewrap, nsjail, firejail, isolate.

## Features

- Namespaces: user, PID, mount, network (empty by default), IPC, UTS
- Minimal read-only root filesystem with a size-limited writable tmpfs work directory
- Dropped capabilities, `no_new_privs`, and a seccomp syscall allowlist generated from profile files
- cgroup v2 limits for memory, processes, and CPU
- Wall-clock, CPU, output-size, and file-size limits
- Classified verdicts: `ok`, `timeout`, `memory_limit`, `runtime_error`, `policy_violation`, `output_limit`, `cancelled`, `compile_error`, `internal_error`
- Captured stdin, stdout, and stderr with size caps
- Profiles for common runtimes (shell, Python, C/C++ compile and run)
- HTTP job service: submit, poll, fetch result, cancel
- Job queue with a concurrency cap and cleanup of leftovers after a crash
- Append-only audit log of every job with its limits and verdict
- Optional static analysis of results and files (risk and stability findings)
- Fail-closed design: if any isolation step fails, the program does not run

## How it works

```
 terminal ──► sandrunner (CLI) ──┐
                                 ├─► sandrunner library ──► sandrunner-core ──► Linux kernel
 HTTP ─────► sandrunnerd (API) ──┘      │     │     │        (namespaces, cgroups v2, seccomp)
                    │                   │     │     └─► analyze  (findings)
                jobs-store              │     └─► audit    (append-only log)
                                        └─► profiles (TOML)
```

Seven domains share the work:

| Domain | Role | Language |
|---|---|---|
| `CLI` | The terminal front-end (`sandrunner`) | Rust |
| `API` | The HTTP service (`sandrunnerd`): auth, queue, job states | Rust |
| `sandrunner` library | Turns a request into a prepared job, runs it through the core, checks the result | Rust |
| `sandrunner-core` | Builds the sandbox, runs one program, enforces limits, reports one result | C++ |
| `jobs-store` | Current state of service jobs (in memory first, SQLite later) | Rust |
| `audit` | Append-only log files: writing, rotation, retention | Rust |
| `analyze` | Findings about security risks and stability; optional AI assessments | Rust (+ optional Python) |

The core never trusts the program, and the library never trusts the core's output blindly: results are validated, and anything the program prints is treated as data, never as control.

## Requirements

| Item | Requirement |
|---|---|
| Supported OS | Ubuntu 24.04 (developed and tested here). Other Linux distributions may work but are untested |
| Kernel | Developed against Ubuntu 24.04's kernel. The features used need Linux 5.14 or newer; older kernels are not verified |
| Architecture | `x86_64` (`aarch64` later) |
| cgroups | cgroup v2 with a delegated, process-free subtree that has `memory`, `pids`, and `cpu` enabled |
| Namespaces | Unprivileged user namespaces, allowed to the core through an AppArmor profile (see below) |
| Libraries | libseccomp 2.5 or newer |
| Build | CMake, GCC 12+ or Clang 15+ (C++20), stable Rust toolchain |

Run `sandrunner probe` to check a machine. It reports every missing prerequisite, not just the first one, and runs a real trial sandbox.

### Ubuntu 24.04 and user namespaces

Ubuntu 24.04 sets `kernel.apparmor_restrict_unprivileged_userns=1` by default. A program without an AppArmor profile that allows user namespaces runs in a restricted one, and the core cannot build its sandbox. Two ways to deal with it:

| Option | Effect |
|---|---|
| A profile for the core binary (recommended) | Only that binary may use user namespaces |
| `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` | Lifts the restriction for every program until reboot; acceptable for a quick experiment only |

A profile of this shape works for the installed binary (check Ubuntu's documentation for the exact syntax on your AppArmor version):

```
abi <abi/4.0>,
include <tunables/global>

profile sandrunner-core /usr/local/libexec/sandrunner/sandrunner-core flags=(unconfined) {
  userns,
}
```

Save it as `/etc/apparmor.d/sandrunner-core` and load it with `sudo apparmor_parser -r /etc/apparmor.d/sandrunner-core`. The profile matches the binary's path, so always run the installed copy.

### Compatibility

Development, CI, and support target Ubuntu 24.04. Container images for Debian 12, Fedora, and Ubuntu 22.04 check that the userland (libc, shell, Python, toolchains) works. These images share the host kernel, so they say nothing about other kernels, other security modules, or other init systems. The GitHub Actions `ubuntu-24.04` runner provides a second real machine with its own kernel build.

## Development setup (Ubuntu 24.04)

Run tests as a normal user, never as root.

1. Install the tools. Package names may differ slightly, so check with `apt search`:
   a C++ compiler and CMake, `clang-format`, `clang-tidy`, `libseccomp-dev`, `pkg-config`, `strace`, `busybox-static`, `bubblewrap` (for comparison testing), Docker, and a Rust toolchain through `rustup`.
2. Check the basics: `uname -r` and `stat -fc %T /sys/fs/cgroup` (it should print `cgroup2fs`).
3. Install the AppArmor profile from the previous section. `scripts/dev-install-core.sh` copies the built core to the fixed path the profile covers.
4. Work inside a delegated user scope with outer limits, so a runaway test cannot take down your session:

   ```bash
   systemd-run --user --scope -p Delegate=yes -p MemoryMax=4G -p MemorySwapMax=0 -p TasksMax=2000 bash
   ```

   Inside it, check that `memory`, `pids`, and `cpu` appear in `cgroup.controllers`. The core's `cgroup_base` must hold no processes, so `scripts/dev-cgroup.sh` moves the test runner into a child group and leaves the parent for job cgroups.
5. Until the resource limits are proven (roadmap milestone 6), keep test programs harmless; add hostile cases afterwards.

## Build

```bash
# C++ core
cmake -S core -B build/core -DCMAKE_BUILD_TYPE=Release
cmake --build build/core

# Rust workspace
cargo build --release
```

Build the minimal root filesystems for the profiles with the scripts in `rootfs/` (details in the operations guide).

## Quick start

### Run one program locally

```bash
sandrunner run --profile python --mem 128M --time 2s --pids 32 -- python3 solution.py < input.txt
```

The program's output appears first, followed by a summary line such as `verdict: ok (38 ms, 9 MB peak)`. Add `--json` for one machine-readable object instead.

### Run the service

Create a token and store only its SHA-256 digest:

```bash
printf %s "$TOKEN" | sha256sum
```

Minimal `sandrunnerd.toml`:

```toml
[server]
listen = "127.0.0.1:8080"

[auth]
tokens = [{ name = "ci", sha256 = "<hex digest>", role = "client" }]

[queue]
capacity = 100
concurrency = 4

[store]
backend = "memory"

[audit]
path = "/var/log/sandrunner/audit.jsonl"
required = true

[workspace]
base_dir = "/var/lib/sandrunner/jobs"
retention_secs = 3600
```

Start it and submit a job:

```bash
sandrunnerd --config sandrunnerd.toml

curl -s -X POST http://127.0.0.1:8080/v1/jobs \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"profile":"python","files":{"main.py":{"text":"print(42)"}}}'
# {"id":"j_...","state":"queued", ...}

curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8080/v1/jobs/$ID/result
```

| Endpoint | Purpose |
|---|---|
| `POST /v1/jobs` | Submit a job |
| `GET /v1/jobs/{id}` | State and timestamps |
| `GET /v1/jobs/{id}/result` | Verdict, metrics, output |
| `GET /v1/jobs/{id}/output/{stdout\|stderr}` | Full captured stream |
| `DELETE /v1/jobs/{id}` | Cancel, or delete a finished job's data |
| `GET /v1/profiles` | Profiles with defaults and ceilings |
| `GET /healthz`, `GET /readyz` | Liveness and readiness |

Service jobs go to a bounded queue; when it is full, `POST` returns `429`. A client sees only its own jobs.

## Profiles

A profile is a TOML file describing a runtime: its root filesystem, default limits, hard ceilings, network mode, and syscall additions. A request may override limits but is clamped to the ceiling, and every clamp is reported.

| Profile | Purpose |
|---|---|
| `shell` | Run `sh` scripts |
| `python` | Run Python 3 scripts |
| `cpp` | Compile C or C++ with a compile profile, then run the binary under a stricter run profile |

## Exit codes (CLI)

| Code | Meaning |
|---|---|
| 0 | Verdict `ok` |
| 1 | Any other sandbox verdict |
| 2 | Usage error |
| 3 | The service reported a failed job |
| 4 | Internal error |
| 5 | Environment unsupported |
| 6 | Cannot reach the service |
| 130 | Cancelled with Ctrl+C |

The program's own exit code is available in the JSON result, not as the CLI's exit code.

## Security model

### What it protects against

| Threat | Mitigation |
|---|---|
| Reading host files, secrets, SSH keys | Minimal root built with `pivot_root`; host files do not exist inside |
| Modifying the system | Read-only root; only a size-limited tmpfs is writable |
| Privilege escalation | No capabilities, `no_new_privs`, single mapped user id |
| Dangerous syscalls (`mount`, `ptrace`, `bpf`, `unshare`, ...) | Seccomp allowlist; a violation ends the program with `policy_violation` |
| Network access, scanning, data exfiltration | Empty network namespace by default |
| Fork bombs, memory hogs, infinite loops, output floods | cgroup limits, timeouts, output caps |
| Leftover processes | Killing the PID namespace's init removes everything inside it |
| Forged results | The result travels on a private channel the program cannot reach |

Every setup step fails closed, and a missing cgroup is an error unless degraded mode is explicitly requested, in which case the result says so.

### What it does not protect against

- Kernel vulnerabilities reachable through allowed syscalls. All isolation shares the host kernel. For hostile multi-tenant workloads, add stronger isolation (for example gVisor or Firecracker microVMs).
- Side channels between co-located jobs.
- Wrong answers: `sandrunner` tells you how a program ended, not whether its output is correct.
- Resources a profile deliberately allows, such as a large tmpfs or network access.
- Disk use in artifact directories beyond per-file limits; place the workspace on a size-limited filesystem.
- Platforms other than Ubuntu 24.04, and kernels older than the one it ships with.

See `docs/THREAT_MODEL.md` and `docs/LIMITATIONS.md`.

## Analysis (optional)

The `analyze` domain studies recorded facts and files and reports findings such as "this binary can reach the network", "a hard-coded key pattern was found", "memory grew steadily until the limit", or "the audit disk will be full in five days". It can examine a program without its source code and analyze a core dump you supply:

```bash
sandrunner analyze ./program
sandrunner analyze --core core.1234 --binary ./program
```

Analysis is static and advisory: it never re-runs a program, never changes a verdict, and never blocks a job. Findings never contain matched secrets, only types, counts, and fingerprints, and they are visible to administrators by default.

An optional AI helper (a separate Python service using Anthropic's SDKs) can write assessments on top of the findings. It is off by default, sees only redacted, bounded extracts, has no shell or file access, and cannot override any non-AI finding.

## Running in Docker

Docker serves two purposes here: deploying the service, and checking that the userland works on other distributions. A container shares the host's kernel, so it cannot test kernel or security-module differences.

Nested namespaces need extra container settings. Each loosens the outer container, so grant only what you need:

| Need | Setting | Trade-off |
|---|---|---|
| Nested user namespaces blocked by the default profile | A custom seccomp profile allowing only the needed calls (`clone`, `unshare`, `mount`, ...) | Widens the container's own kernel attack surface; avoid `seccomp=unconfined` |
| AppArmor blocks `mount` | A custom AppArmor profile | Removes a protection layer from the outer container |
| `/proc` is masked, so a fresh `/proc` cannot be mounted | `--security-opt systempaths=unconfined` | Exposes sensitive `/proc` and `/sys` paths to the outer container |
| cgroup writes needed | A private cgroup namespace and a delegated writable subtree | The container manages its own subtree; a bug can starve siblings |
| Last resort | `--privileged` | Defeats the purpose; do not use |

Run as a non-root user, with a read-only container filesystem and a tmpfs for job directories. See `docs/DOCKER.md`.

## Testing

| Layer | What it proves |
|---|---|
| Unit tests (C++ and Rust) | Parsers, profile merge and clamping, verdict classification, state machine |
| Component tests | API behavior with a fake core, no kernel features needed |
| Integration tests | Each isolation mechanism works; skipped with a visible reason when the environment cannot run them |
| Escape suite (Bash and attacker programs) | At least 50 attacks fail: fork bomb, memory hog, `ptrace`, mounting, network access, reading `/etc/shadow`, writing outside the sandbox, and more; each case also checks that nothing leaked |
| Failure injection | Every setup step, forced to fail in test builds, leaves the program unrun and nothing behind |
| Negative control | The escape suite is run against an unsandboxed stub to prove it can fail |
| Fuzzing | Policy, argument, TOML, and file parsers do not crash |
| Soak runs | Thousands of jobs leave no leaked processes, cgroups, mounts, or directories |
| Docker matrix | Userland compatibility on other distributions (shares the host kernel) |

The failure-injection hook (`SANDRUNNER_FAIL_AT`) exists only in test builds.

## Continuous integration

GitHub Actions jobs on `ubuntu-24.04`: build and lint (`clippy`, `rustfmt`, `clang-format`), unit tests, an environment probe, integration tests, the escape suite as its own job, a Docker smoke test and userland matrix, sanitizers, a short fuzz run, and scheduled dependency audits.

The probe job loads the AppArmor profile for the core, or marks the integration jobs as skipped with a visible warning, never green.

## Repository layout

```
sandrunner/
├── core/                      # C++ sandbox core (sandrunner-core)
├── crates/                    # Rust workspace
│   ├── sandrunner-types/      # shared types
│   ├── sandrunner-profiles/   # profile parsing, merge, clamping
│   ├── sandrunner-lib/        # the library
│   ├── sandrunner-cli/        # binary: sandrunner
│   ├── sandrunner-api/        # binary: sandrunnerd
│   ├── sandrunner-jobs-store/
│   ├── sandrunner-audit/
│   ├── sandrunner-analyze/
│   └── sandrunner-inspect/    # sandboxed file parser used by analyze
├── analyst/                   # optional AI helper (Python)
├── profiles/                  # python.toml, shell.toml, cpp-*.toml
├── rootfs/                    # scripts building minimal runtime roots
├── packaging/                 # AppArmor profile, systemd unit, config templates
├── tests/                     # escape/, e2e/, fuzz/, fixtures/
├── docker/                    # Dockerfile, seccomp profile, per-distribution test images
├── scripts/                   # probe, dev-install-core.sh, dev-cgroup.sh, demos
├── docs/
└── .github/workflows/
```

## Documentation

| Document | Content |
|---|---|
| `docs/ROADMAP.md` | Step-by-step plan linked to the documents below |
| `docs/DECISIONS.md` | The decision log |
| `docs/TRACEABILITY.md` | Requirement to test to milestone |
| `docs/DESIGN.md` | Decisions, job life cycle, why each syscall is in the base allowlist |
| `docs/CONTRACT.md` | JSON schemas for the policy, core result, audit records, findings, and API bodies |
| `docs/THREAT_MODEL.md` | Assets, attackers, trust boundaries, mitigations mapped to tests |
| `docs/LIMITATIONS.md` | What is not protected, and known gaps |
| `docs/DOCKER.md` | Container flags and the trade-off of each |
| `docs/OPERATIONS.md` | Prerequisites, cgroup delegation, AppArmor, reading the audit log, incident response |
| `docs/GLOSSARY.md` | Terms used across the project |
| `docs/domains/*.md` | Requirements for each of the seven domains |

## Roadmap

The detailed plan is in `docs/ROADMAP.md`.

| Milestone | Content | Status |
|---|---|---|
| 0 | Development machine, repository, documentation baseline, AppArmor profile, cgroup scope | planned |
| 1 | Contract and core skeleton | planned |
| 2 | Namespaces and identity | planned |
| 3 | Filesystem isolation | planned |
| 4 | Privilege reduction | planned |
| 5 | Seccomp | planned |
| 6 | cgroups | planned |
| 7 | Supervision, output, verdicts | planned |
| 8 | Probe, hardening, core freeze | planned |
| 9 | Escape suite | planned |
| 10 | Profiles and the library | planned |
| 11 | Audit | planned |
| 12 | CLI (release 0.1) | planned |
| 13 | jobs-store | planned |
| 14 | API | planned |
| 15 | Service hardening (SQLite, restart recovery, `job` commands) | planned |
| 16 | Docker, CI, packaging (release 0.5) | planned |
| 17 | Audit integrity chain and read side | planned |
| 18 | Documentation and release 1.0 | planned |
| 19 to 22 | Analyze: run and host findings, static binary analysis, supplied core dumps, optional AI assessments | planned |

## Contributing

- Every bug becomes a permanent test case.
- Every security claim links to at least one test.
- Changes that touch the core need a failure-injection case.
- Report security issues privately (contact to be added in `SECURITY.md`).

## License

To be decided before the first release.