Confirmed: D80 to D84 are accepted. That means rule sets ship with each release, our own pattern lists come first, scanning job input files is opt-in, new rules start in shadow mode, and the parsing libraries are chosen when phase B begins.

This document is deliberately non-technical. It explains what each of the seven domains is for, what it is built with, and who it talks to.

# sandrunner in one page

`sandrunner` runs programs you do not trust inside a tightly closed room, watches what happens, and reports the outcome. Seven parts (domains) share the work. A useful picture is a testing laboratory:

| Domain | The role, in plain words | Written in |
|---|---|---|
| `CLI` | The window where you type commands | Rust |
| `API` | The reception desk that takes orders from other programs and keeps the queue | Rust |
| `sandrunner` library | The foreman who turns an order into a prepared job and checks the finished work | Rust |
| `sandrunner-core` | The sealed test room and its guard | C++ |
| `jobs-store` | The whiteboard showing where each job stands right now | Rust |
| `audit` | The logbook that records every job and is never edited | Rust |
| `analyze` | The inspector who studies results and files and reports what looks risky or unstable | Rust (plus an optional AI helper in Python or TypeScript) |

Two outside parties are involved but are not domains. The Linux kernel provides the actual locking mechanisms. The AI model service is used only by the optional AI helper.

There are two ways in. Typing `sandrunner run ...` runs one job right away on your machine. Sending a job to the service (`sandrunnerd`) queues it and tracks it over time. Both end up in the same foreman and the same test room.

---

# 1) `CLI`

**In plain words.** The CLI is the command you type in a terminal. You say what to run and under which limits, for example "run this Python script with 128 MB of memory and a 2-second limit". It checks what you typed, hands the work to the library, waits, then shows what the program printed plus a one-line verdict. It also ends with a number (an exit code) that scripts can read. Helper commands list the available runtimes, check whether your machine can run sandboxes, and later talk to a running service and analyze files.

**What it never does.** It never builds a sandbox itself, never queues work, and never keeps job state.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust; the program is called `sandrunner` |
| Main libraries | `clap` (reading commands), `tokio` (waiting and cancelling), `serde` (JSON), `reqwest` (only for the later service commands) |
| Shape | The library is built into the same program, so no extra process is started |

**Communication.**

| It talks to | How and why |
|---|---|
| `sandrunner` library | A direct call: "run this job"; gets back one outcome |
| `API` | Over HTTP, only for the later `job` commands |
| `analyze`, `audit` | Only through the library, for `analyze` and later `audit` commands |

It is called by you, or by your scripts.

---

# 2) `API`

**In plain words.** The API is a small web service for other programs: a grading system, a CI job, a "run this snippet" button. A client sends a job, gets a job number back immediately, and then asks later for the result. Behind the desk it checks who is asking, keeps a bounded queue, limits how many jobs run at once, tracks each job's state, handles cancellations, cleans up old jobs, and tidies leftovers after a restart. It also offers administrators a few extra views, such as analysis results and health.

**What it never does.** It never builds sandboxes, never writes the logbook directly, and never decides what a profile allows.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust; the program is called `sandrunnerd` |
| Main libraries | `axum` and `tower` (web), `tokio` (concurrency), `serde`, `tracing` (logs), a Prometheus client (metrics) |
| Shape | Runs as a long-lived service on loopback by default, behind a reverse proxy for remote use |

**Communication.**

| It talks to | How and why |
|---|---|
| `jobs-store` | Direct calls to record and change each job's state |
| `sandrunner` library | Direct calls: run a job, remove files, check the logbook, recover after a restart |
| `analyze` | Direct calls: deep analysis of a finished job, scheduled health checks, admin views |
| `audit` | Never directly; only through the library |

It is called by web clients over HTTP, and later by the CLI's `job` commands.

---

# 3) `sandrunner` library

**In plain words.** The library is the foreman. Given a request, it looks up the runtime's profile (the recipe: which files, which limits, which system calls are allowed), applies the requested limits but never beyond the profile's maximum, prepares a private working folder for the job, and starts the test room with a complete set of instructions. It watches the room from outside as a safety net, validates the result it gets back, asks `analyze` for a quick scan, writes the logbook entry, and hands one outcome back to the CLI or the API. For jobs with two stages, such as compile then run, it manages both stages.

**What it never does.** It never talks to a terminal or a network client, never keeps job states, and never relaxes the room's rules: if preparing the room fails, nothing runs.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust (crate `sandrunner-lib`, plus shared crates `sandrunner-types` and `sandrunner-profiles`) |
| Main libraries | `tokio` (processes, pipes, cancellation), `serde` and `toml` (profiles and results), `sha2` (fingerprints), `rustix` (safe file and signal operations), `thiserror`, `tracing` |
| Shape | A library linked into both the CLI and the API; contains one small, audited block of low-level code for passing pipes to the test room |

**Communication.**

| It talks to | How and why |
|---|---|
| `sandrunner-core` | Starts it as a separate program; sends the instructions through one pipe and receives one result through another |
| `audit` | Direct call to write one logbook entry per job |
| `analyze` | Direct call for the quick scan; also runs the analyzer's own jobs through the same machinery |

It is called by the CLI and the API, and by `analyze` when it needs to run an inspector job.

---

# 4) `sandrunner-core`

**In plain words.** The core is the sealed test room and its guard. For one program it builds a closed environment: its own view of files (only read-only runtime files and a small scratch area), no network, no view of other processes, no special privileges, and a strict list of allowed system calls. It places hard limits on memory, process count, CPU, running time, and output size, then runs the program and supervises it. At the end it decides what happened (finished, too slow, out of memory, forbidden action, crash), reports it as one structured result, and removes everything it created. It never trusts the program: if the room cannot be built perfectly, it refuses to run.

**What it never does.** It knows nothing about profiles, queues, users, or logbooks. It reports only through its own result channel, so the program cannot fake a result.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | C++20; the program is called `sandrunner-core` |
| Main libraries | `libseccomp` 2.5+ (system-call filter), one JSON library, a unit-test framework (`doctest` or Catch2) |
| Kernel features | Namespaces, cgroups v2, seccomp, `pidfd`, `clone3` (Linux 5.14 or newer) |
| Shape | A small single-threaded program, started once per job and gone when the job ends |

**Communication.**

| It talks to | How and why |
|---|---|
| Linux kernel | Asks for the closed room, the limits, and the filter |
| `sandrunner` library | Reads its instructions from a pipe; writes exactly one result to another pipe; reports problems through a small set of exit codes |

It is called only by the library.

---

# 5) `jobs-store`

**In plain words.** The jobs store is the whiteboard of the service. It holds one line per job: who sent it, which runtime, where it stands (queued, preparing, running, finished, failed, cancelled), the result, and where the output files are. It enforces the rules of the board: a job can only move forward in allowed steps, the queue has a maximum size, one client sees only its own jobs, and finished jobs expire after an hour. After a restart, jobs that were still unfinished are marked failed instead of being forgotten. It never decides anything; it accepts or refuses what the API asks.

**What it never does.** It never keeps program output, uploaded files, command arguments, or tokens, and it never keeps history longer than the retention time (that is the logbook's job).

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust (crate `sandrunner-jobs-store`) |
| Main libraries | `rusqlite` (SQLite) for the persistent version, `async-trait`, `thiserror`, `proptest` (tests) |
| Shape | Two interchangeable versions: an in-memory one (first release) and a SQLite file one (later), behind one interface |

**Communication.**

| It talks to | How and why |
|---|---|
| Nobody | It only answers calls |

It is called only by the API.

---

# 6) `audit`

**In plain words.** The audit domain is the logbook. Every finished job adds one line saying when it ended, who asked, which runtime, how it ended and why, which limits really applied, how much time and memory it used, and a fingerprint of the command. It does not keep the code, the input, the output, or any secret. Lines are never edited. The file is rotated when it grows large, old files are removed after the retention time (90 days by default), and an optional chain of fingerprints makes tampering detectable. Reports, later, can read it back. It is two roles in one place: the writer of the log lines and the manager of the log files.

**What it never does.** It never decides when to write or what to write; the library does that. It is never shown to ordinary clients.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust (crate `sandrunner-audit`) |
| Main libraries | `serde_json`, `sha2`, `rustix` (file locking and file system checks), `async-trait` |
| Shape | Plain JSON Lines text files that any log tool can read |

**Communication.**

| It talks to | How and why |
|---|---|
| Nobody | It writes and reads its own files |

It is called only by the library.

---

# 7) `analyze`

**In plain words.** The analyzer is the inspector. It reads what the system already knows (the run result, how memory and CPU behaved, the tail of the output, files a job produced, files you hand it, the state of the host, and the logbook's history) and reports findings: short coded notes such as "this program can reach the network", "this looks like a hard-coded key", "memory grew steadily until the limit", or "the disk holding the logbook will be full in five days". It can examine a program without its source code, and it can read a crash file (core dump) that you supply. It only studies; it never re-runs a program, never changes a verdict, and never blocks a job. An optional AI helper can write a short assessment on top of the findings, but it cannot override them.

**What it never does.** It never executes anything it analyzes, never copies secrets into its findings, and never lets its AI helper touch the system.

**Technical notes.**

| Item | Detail |
|---|---|
| Language | Rust (crate `sandrunner-analyze`); a small separate program `sandrunner-inspect` does the risky file parsing inside a sandbox; the optional AI helper `sandrunner-analyst` is a separate service in Python or TypeScript |
| Main libraries | `regex` and `aho-corasick` (fast, safe matching); libraries for reading program files and disassembly (to be chosen when phase B starts); for the AI helper, Anthropic's SDKs: the Agent SDK is available in Python and TypeScript, and its Python package needs Python 3.10 or newer |
| Shape | Quick checks run inside the library; deep checks run as ordinary sandboxed jobs; scheduled checks run inside the service |

**Communication.**

| It talks to | How and why |
|---|---|
| `sandrunner` library | Asks it to run inspector jobs, which use the same sandbox as any job |
| `audit` (reading) | Reads the logbook for history reports, in a later phase |
| Host and service | Reads disk space, store counts, logbook health, and the periodic environment check |
| AI helper (optional) | Over a private local socket; the helper alone talks to the AI model service |

It is called by the library (quick scan), the API (deep analysis, schedules, admin views), and the CLI (`analyze` commands).

---

# Who talks to whom

| Domain | Calls | Is called by |
|---|---|---|
| `CLI` | library; API (later) | You, scripts |
| `API` | `jobs-store`, library, `analyze` | Web clients, CLI (later) |
| `sandrunner` library | `sandrunner-core`, `audit`, `analyze` | CLI, API, `analyze` |
| `sandrunner-core` | Linux kernel | Library only |
| `jobs-store` | nobody | API only |
| `audit` | nobody | Library only |
| `analyze` | library, `audit` (reading), AI helper | Library, API, CLI |

---

# The whole life cycle

The diagram follows one job through all seven domains, with each domain on its own line. It uses the CLI's service commands (the later `job` commands) so that CLI, API, and store all take part. The drawing follows.

![Full life cycle](./sandrunner_whole_lifecycle_sequence.svg)

## How to read the diagram

Each name in the header is a domain, and none are merged. `Store` is `jobs-store`, `Library` is the `sandrunner` library, `Core` is `sandrunner-core`, and `Analyze` is `sandrunner-analyze`. Solid arrows are requests, dashed arrows are replies, and the centered lines are work a domain does by itself.

The life cycle has four phases:

| Phase | What happens |
|---|---|
| Submit and run | The CLI sends the job to the API. The API records it in the store, answers with a job number, waits for a slot, and asks the library to run it. The library prepares the job and starts the core, which builds the sandbox and runs the program. The library checks the result, gets a quick scan from the analyzer, writes the logbook entry, and returns one outcome. The API then completes the job in the store |
| Deep analysis | Later, on an admin request or a schedule, the analyzer asks the library to run an inspector job through the same core. The analyzer validates the report and the API saves the findings |
| Read the result | The user asks the CLI for the result. The CLI asks the API, which reads the record from the store |
| Cleanup | After the retention time, the API deletes the record and asks the library to remove the files. The logbook entry stays |

## Three things the diagram leaves out

1. The CLI's own `sandrunner run` command skips the API and the store. The path is User, CLI, Library, Core, with the quick scan and the logbook entry as above. I used the later `job` commands in the diagram so that all seven domains take part.
2. The deep-analysis job is an ordinary job, so the library also writes a logbook entry for it (client `system:analyze`). That entry is not drawn, to keep the picture readable.
3. The optional AI helper and the audit reports are not shown. They sit beside the analyzer and read the logbook; neither changes the life cycle.
