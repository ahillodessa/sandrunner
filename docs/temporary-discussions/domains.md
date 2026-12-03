Your split is mostly consistent with the design. One item needs your confirmation: what exactly the `sandrunner` domain contains. Here is my reading, with that gap flagged.

## Renames

| Before | After |
|---|---|
| project `sandrun` | `sandrunner` |
| `sandrun-core` | `sandrunner-core` |
| `Store`, "job store" | `jobs-store` |
| cgroup prefix `sandrun-<jobid>` | `sandrunner-<jobid>` |
| `SANDRUN_FAIL_AT` | `SANDRUNNER_FAIL_AT` |
| `/var/lib/sandrun`, `$XDG_STATE_HOME/sandrun` | `/var/lib/sandrunner`, `$XDG_STATE_HOME/sandrunner` |

## Six domains

| Domain | Language | What it is | It owns | It does not do |
|---|---|---|---|---|
| `CLI` | Rust | Terminal front-end | Flag parsing, human and JSON output, exit codes, `probe`/`profiles`/`version` commands | Sandboxing, queuing, storing state |
| `API` | Rust | HTTP front-end (the job service) | Endpoints, auth, request limits, queue, concurrency cap, job state machine, cancellation, startup sweeper | Building the policy, spawning the core, writing audit records itself |
| `sandrunner` | Rust | Shared orchestration library that both front-ends call (my assumption, see below) | Profile resolution and clamping, policy building, workspace creation, spawning `sandrunner-core`, handoff fds, result validation, outer timeout, audit call | Any HTTP or terminal I/O, job states, queueing |
| `sandrunner-core` | C++ | Single-job sandbox engine | Namespaces, mounts, caps, seccomp, cgroups, supervision, verdict, result JSON | Profiles, TOML, queues, audit |
| `jobs-store` | Rust | Mutable state of API jobs | Records, state history, results, output references, cancel flag, retention | Audit history, sandboxing |
| `audit` | Rust | Append-only history | Audit records, rotation, durability, integrity chain | Operational state, job lookup |

## Dependencies

```
CLI ─────────► sandrunner ─────► sandrunner-core ─────► kernel
                   │  ▲
API ───────────────┘  │
 │                    └── audit  (called by sandrunner, used by both paths)
 └──────► jobs-store          (API only)
```

Rules that follow from this:

- `CLI` and `API` never talk to `sandrunner-core` directly; both go through `sandrunner`. This is what removes the duplicated logic.
- `jobs-store` is used only by `API`, so the CLI never touches job states.
- `audit` is shared and appended once per job on both paths.
- `sandrunner-core` depends on nothing in Rust. The only contract is policy in, result out.

## What I'm assuming, and one thing to confirm

I treated the `sandrunner` domain as the shared Rust orchestration layer, which earlier I called the "Runner" or "shared runner". If you meant something else (for example, the umbrella name for the whole project, or the CLI's binary), the table above changes.

If I'm right, there is a naming collision to settle. `sandrunner` is now both a domain and the obvious name for the CLI binary. My proposal is:

| Thing | Name |
|---|---|
| Domain `CLI` | binary `sandrunner` |
| Domain `API` | binary `sandrunnerd` |
| Domain `sandrunner` (orchestration) | Rust crate `sandrunner-lib` (no binary) |
| Domain `sandrunner-core` | C++ binary `sandrunner-core` |
| Domain `jobs-store` | crate `sandrunner-jobs-store` |
| Domain `audit` | crate `sandrunner-audit` |

In docs I would write "the sandrunner library" for the domain and `sandrunner` in code font only for the binary.

## One design decision to confirm

Who writes the audit record on the API path? My assumption is that `sandrunner` appends it at the end of every run, so the CLI and API share one code path. Then `API` only updates `jobs-store` afterward, including the `audit_written` flag. The earlier ordering (result in store first, audit second) would change slightly: `sandrunner` returns the result together with an audit status, and `API` stores both.

## Effect on earlier material

| Earlier term | Now |
|---|---|
| "Rust front-end" | `CLI` + `API` (plus the shared `sandrunner` library underneath) |
| "C++ back-end" | `sandrunner-core` |
| "Runner" (trait with real and fake implementations) | lives in `sandrunner`; `FakeRunner` still replaces the core in tests |
| "Store + audit" lifeline | two lifelines: `jobs-store` and `audit` |

If this matches your intent, I can update the glossary, requirements, and the four sequence diagrams with the six domains as actors.