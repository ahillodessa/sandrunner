# `CLI` domain requirements

I assume two things from earlier turns: the `sandrunner` library is the only writer of audit records, and the CLI binary is called `sandrunner`. If either is wrong, say so and I will adjust. Open decisions are listed at the end.

---

# 1) General

## 1.1 Purpose

The `CLI` is the terminal front-end for `sandrunner`. It turns what a person types into a typed run request, hands it to the `sandrunner` library, and turns the returned outcome into terminal output and an exit code. It contains no sandboxing, no profile logic, and no job state.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Parsing commands, flags, and human units (`128M`, `2s`) | Resolving profiles, clamping to ceilings (the `sandrunner` library) |
| Reading stdin and collecting input files | Creating job workspaces (the `sandrunner` library) |
| Rendering results in human, JSON, and quiet modes | Spawning `sandrunner-core` (the `sandrunner` library) |
| Mapping outcomes to exit codes | Writing audit records (the `sandrunner` library) |
| Handling `Ctrl+C` and passing cancellation down | HTTP serving, queueing, job states (`API`, `jobs-store`) |
| Optional HTTP client commands for a running `API` | Anything inside the sandbox (`sandrunner-core`) |

## 1.3 Users

| User | Typical use |
|---|---|
| Developer | Try a snippet in a sandbox from the terminal |
| Judge or grader script | Run a submission per test case, read the exit code and JSON |
| Operator | Check whether the machine supports sandboxing (`probe`), inspect profiles |
| CI job | Run `sandrunner run --json` and parse the result |

## 1.4 Dependencies

| Depends on | For |
|---|---|
| `sandrunner` library | Everything about running a job (one call in, one outcome out) |
| `API` over HTTP (only `job` commands) | Remote submission and lookup |

The `CLI` does not depend on `sandrunner-core`, `jobs-store`, or `audit`.

## 1.5 Design principles

1. **Thin.** Every decision about security or policy lives below the CLI. The CLI only validates syntax and presents results.
2. **Separate channels.** In JSON mode, nothing but one JSON object is written to stdout.
3. **Untrusted output.** The sandboxed program's output is data. It is never interpreted, and it is made safe before reaching a terminal.
4. **Scriptable.** Exit codes are stable and documented; machine output is versioned.
5. **No silent downgrade.** Explicit flags only (`--no-cgroup`), and every degradation is visible in the output.

## 1.6 Naming

| Term | Meaning |
|---|---|
| `sandrunner` (code font) | The CLI binary |
| the `sandrunner` library | The orchestration domain (proposed crate `sandrunner-lib`) |
| `sandrunner-core` | The C++ back-end binary |

---

# 2) Functional requirements

## 2.1 Command list

| Command | Description | Phase |
|---|---|---|
| `sandrunner run [flags] -- <program> [args...]` | Runs one program in a sandbox locally and waits for the outcome | MVP |
| `sandrunner profiles list` | Lists profiles with description, default limits, and ceilings | MVP |
| `sandrunner profiles show <name>` | Prints one fully resolved profile (after `inherits`) | MVP |
| `sandrunner probe` | Checks whether this machine can run sandboxes and lists every failing check with its reason | MVP |
| `sandrunner version` | Prints versions of `sandrunner`, the `sandrunner` library, `sandrunner-core`, and the contract schema | MVP |
| `sandrunner completions <shell>` | Prints shell completion for `bash`, `zsh`, or `fish` | Later |
| `sandrunner serve [--listen ADDR] [--config FILE]` | Starts the `API` service in the foreground | Open decision D2 |
| `sandrunner job submit \| status \| result \| cancel` | Talks to a running `API` over HTTP | Later |
| `sandrunner audit tail \| show <id> \| verify` | Reads audit data | Open decision D3 |

Every command accepts `--help`, which prints usage and exits 0.

## 2.2 Flags of `run`

| Flag | Value | Default | Validation (CLI side) | Meaning |
|---|---|---|---|---|
| `--profile <name>` | string | required | non-empty, `[a-z0-9_-]+` | Profile to run under |
| `--mem <size>` | `128M`, `1G`, `65536K`, bytes | profile default | valid size, no overflow | Memory limit |
| `--time <dur>` | `2s`, `500ms`, `1m` | profile default | valid duration, ≥ 1 ms | Wall-clock limit |
| `--cpu-time <dur>` | same | equals `--time` | valid duration | CPU-time limit |
| `--pids <n>` | integer | profile default | 1 to 65535 | Max processes and threads |
| `--output <size>` | size | profile default | valid size | Max bytes captured per stream |
| `--fsize <size>` | size | profile default | valid size | Max size of a single written file |
| `--workdir-size <size>` | size | profile default | valid size | Size of the writable tmpfs |
| `--net <none\|loopback>` | enum | `none` | `host` and anything else rejected | Network mode |
| `--stdin <path\|->` | path or `-` | see 2.5 | readable regular file | Input for the program |
| `--stdin-max <size>` | size | 1M | valid size | Max stdin bytes accepted |
| `--file <src>[:<dest>]` (repeatable) | path | none | source is a regular file; `dest` per 2.6 | File copied into the sandbox work directory |
| `--env KEY=VALUE` (repeatable) | string | none | `KEY` matches `[A-Za-z_][A-Za-z0-9_]*`, max 32 vars | Environment variable inside the sandbox |
| `--no-cgroup` | flag | off | none | Allows running without cgroups; result becomes `degraded` |
| `--strict` | flag | off | none | Any clamp becomes a usage error |
| `--audit-log <path\|off>` | path or `off` | config value | path writable, or literal `off` | Where the audit record goes |
| `--strict-audit` | flag | off | none | Audit write failure turns the exit code into 4 |
| `--json` | flag | off | none | Machine-readable output |
| `--quiet` | flag | off | conflicts with `--json` | Only the exit code |
| `--raw` | flag | off | none | Disables terminal-safe output filtering (2.8) |
| `--config <file>` | path | none | readable | Config file location |

The CLI checks syntax and range sanity only. Whether `--mem 4G` is above a profile's ceiling is decided by the `sandrunner` library.

## 2.3 Parsing rules

1. Everything after the first `--` is the program and its arguments, passed verbatim as separate entries; nothing is joined, quoted, or expanded.
2. A size without suffix is bytes; a duration without suffix is milliseconds. Suffixes: sizes `K`, `M`, `G` (powers of 1024); durations `ms`, `s`, `m`.
3. Repeating a non-repeatable flag is an error, not "last one wins".
4. Unknown flags, missing `--profile`, missing program, or conflicting flags (`--json` with `--quiet`) give a one-line error and exit code 2.
5. Values are never read from the environment implicitly except those listed in 2.4.

## 2.4 Configuration precedence

Order, highest first: command-line flag, environment variable, config file, built-in default.

| Setting | Env var | Config key |
|---|---|---|
| Profile directory | `SANDRUNNER_PROFILE_DIR` | `profile_dir` |
| Path to `sandrunner-core` | `SANDRUNNER_CORE` | `core_path` |
| Audit log path | `SANDRUNNER_AUDIT_LOG` | `audit.path` |
| Config file | `SANDRUNNER_CONFIG` | n/a |
| Colored output off | `NO_COLOR` | n/a |

`--env` values are for the sandbox only; the CLI's own environment never flows into the sandbox.

## 2.5 Standard input

| Situation | Behavior |
|---|---|
| `--stdin <path>` | Read that file |
| `--stdin -` | Read the terminal or pipe until EOF |
| No flag, stdin is a pipe or file | Read until EOF |
| No flag, stdin is a terminal | Empty input; the CLI does not wait |
| Input exceeds `--stdin-max` | Usage error, exit 2, nothing runs |

Input is read fully before the program starts. There is no live interactive stdin.

## 2.6 Input files (`--file`)

| Rule | Limit |
|---|---|
| Source must be a regular file; symlinks are rejected | reject |
| Destination relative, no `..`, no NUL, no leading `-` | reject |
| Destination default | the source's base name |
| Max files | 32 |
| Max size per file / total | 1 MiB / 8 MiB (stricter limits come from the `sandrunner` library) |
| Duplicate destinations | reject |

Violations exit 2 before anything starts.

## 2.7 Command behaviors

| Command | Behavior | Output | Exit |
|---|---|---|---|
| `profiles list` | One row per profile: name, description, default and ceiling for time, memory, pids | Table (human) or JSON array (`--json`) | 0 |
| `profiles show <name>` | Effective rootfs, limits, ceilings, network, seccomp rule count | Text or JSON | 0, or 2 if unknown |
| `probe` | Runs every environment check and prints each as pass or fail with a reason; never stops at the first failure | Checklist or JSON | 0 all pass, 5 any fail |
| `version` | Four version lines | Text or JSON | 0 |

## 2.8 Output modes of `run`

| Mode | stdout | stderr |
|---|---|---|
| Human (default) | The program's captured stdout | The program's captured stderr, then one summary line: `verdict: memory_limit (412 ms, 128 MB peak)` and warnings (clamps, degraded, audit failure) |
| `--json` | Exactly one JSON object (below) | Empty, except fatal CLI errors |
| `--quiet` | Empty | Empty, except fatal CLI errors |

Program output appears after the run finishes (it is captured to files first), not live.

**Terminal safety.** When stdout or stderr is a terminal and `--raw` is absent, bytes other than printable text, newline, and tab are shown as visible escapes (for example `\x1b`), so the program cannot send escape sequences to the user's terminal. When output is redirected to a file or pipe, bytes pass through unchanged.

**JSON object (`--json`):**

| Field | Meaning |
|---|---|
| `schema` | Output format version (1) |
| `result` | The validated result from `sandrunner-core` (verdict, exit, signal, time, memory, flags) |
| `stdout`, `stderr` | Captured output as text, or base64 |
| `encoding` | `utf8` or `base64` |
| `truncated` | Per-stream truncation flags |
| `clamped` | List of `{field, requested, applied}` |
| `audit` | `{id, written, error}` |
| `cli` | `{exit_code}` the CLI will return |

## 2.9 Clamp, degraded, and audit reporting

| Condition | Human mode | JSON mode |
|---|---|---|
| A limit was clamped | `warning: --mem 2G exceeds ceiling, using 512M` per clamp | `clamped` list |
| `--strict` and a clamp occurred | Usage error, nothing runs, exit 2 | Error object, exit 2 |
| `--no-cgroup` used | `warning: running degraded, no cgroup limits` | `result.degraded: true` |
| Audit record not written | `warning: audit record not written: <reason>` | `audit.written: false` |
| Audit failure with `--strict-audit` | Same warning, exit code 4 | Same, `cli.exit_code: 4` |

## 2.10 Exit codes

| Code | Meaning |
|---|---|
| 0 | Verdict `ok` |
| 1 | Sandbox outcome other than ok (`timeout`, `memory_limit`, `runtime_error`, `policy_violation`, `output_limit`, `compile_error`) |
| 2 | Usage error (bad flag, unknown profile, input over limit, `--strict` clamp) |
| 3 | `job` commands: the `API` reported a failed job |
| 4 | `internal_error`, or `--strict-audit` with a failed audit write |
| 5 | Environment unsupported (userns blocked, no cgroup v2, no delegation) |
| 6 | `job` commands: cannot reach or authenticate with the `API` |
| 130 | Run cancelled by `Ctrl+C` (verdict `cancelled`) |

The program's own exit code is never returned directly; it is available in `result.exit`.

## 2.11 Cancellation

| Event | Behavior |
|---|---|
| First `Ctrl+C` (`SIGINT`) or `SIGTERM` | Ask the `sandrunner` library to cancel; wait for the outcome; print the summary with verdict `cancelled`; exit 130 |
| Second `Ctrl+C` during cancellation | Print `cancellation in progress, press again to abort`; a third press exits immediately with 130 without waiting |
| `SIGPIPE` on closed stdout | Stop writing, still finish cleanup, exit with the normal code |

## 2.12 Error messages

Every CLI error is one line on stderr in this form: `error: <what went wrong> (<flag or step>); hint: <how to fix>`. Examples: `error: --mem 12X is not a valid size (--mem); hint: use K, M, or G suffix`. Internal details (paths, stack traces) appear only with `--verbose`.

---

# 3) Technical requirements

## 3.1 Code structure

| Item | Requirement |
|---|---|
| Crate | `sandrunner-cli`, binary name `sandrunner` |
| Modules | `args` (clap definitions), `units` (size and duration parsing), `input` (stdin and files), `render` (human and JSON output), `exit` (exit-code enum), `signals`, `commands/{run,profiles,probe,version,job}` |
| Exit codes | One enum in `exit`, the only place numbers appear (see 2.10) |
| Features | `client` (HTTP commands, pulls in `reqwest`), off by default in the minimal build |
| Unsafe code | Forbidden (`#![forbid(unsafe_code)]`) |

## 3.2 Interface to the `sandrunner` library

The CLI calls one entry point per command and never touches processes, cgroups, or the audit file.

```rust
pub struct RunRequest {
    pub profile: String,
    pub argv: Vec<OsString>,
    pub overrides: Overrides,         // typed: bytes, Duration, counts
    pub stdin: StdinSource,           // Empty | File(PathBuf) | Bytes(Vec<u8>)
    pub files: Vec<InputFile>,
    pub env: Vec<(String, String)>,
    pub net: NetMode,
    pub flags: Flags,                 // no_cgroup, strict
    pub client: ClientId,             // LocalCli
    pub audit: AuditTarget,           // Default | Path(PathBuf) | Off
}

pub struct RunOutcome {
    pub result: LauncherResult,       // or synthesized internal_error
    pub clamped: Vec<Clamp>,
    pub stdout: OutputRef,            // file path + size, never inlined
    pub stderr: OutputRef,
    pub audit: AuditStatus,           // { id, written, error }
}

pub async fn run(req: RunRequest, cancel: CancellationToken)
    -> Result<RunOutcome, RunError>;  // RunError: Usage | Unsupported | Internal
```

Also `list_profiles()`, `show_profile(name)`, `probe()`, and `versions()`.

## 3.3 Parsing

| ID | Requirement |
|---|---|
| CLI-T1 | `clap` derive API; `--help` and `completions` generated from the same definitions |
| CLI-T2 | Units parsed by one pure function each (`parse_size`, `parse_duration`) with overflow checks and no floating point |
| CLI-T3 | argv and paths kept as `OsString`/`PathBuf`; no lossy UTF-8 conversion of program arguments |
| CLI-T4 | `--env` and `--file` values validated with explicit rules, not regex shortcuts that accept edge cases |

## 3.4 Input handling

| ID | Requirement |
|---|---|
| CLI-T5 | stdin read with a hard byte cap (`--stdin-max`); the cap is checked while reading, not after |
| CLI-T6 | `isatty` check decides the no-flag stdin behavior (2.5) |
| CLI-T7 | `--file` sources opened with `O_NOFOLLOW` and checked with `fstat` on the open descriptor, never `stat` then `open` |

## 3.5 Output handling

| ID | Requirement |
|---|---|
| CLI-T8 | Captured output is read from the files referenced by `OutputRef`, in chunks, with a size re-check against `result.stdout_bytes` |
| CLI-T9 | UTF-8 validity decides `encoding` (`utf8` or `base64`) in JSON mode |
| CLI-T10 | Terminal-safe filtering (2.8) is a single function with unit tests covering ANSI sequences, OSC, backspace, carriage return, and NUL |
| CLI-T11 | In JSON mode the CLI writes one buffered object to stdout; nothing else may write to stdout (enforced by a test that greps for stray prints) |
| CLI-T12 | Colored output only when stderr is a terminal and `NO_COLOR` is unset |

## 3.6 Runtime and signals

| ID | Requirement |
|---|---|
| CLI-T13 | `tokio` current-thread runtime, built only for commands that need async (`run`, `probe`, `job`) |
| CLI-T14 | `tokio::signal` for `SIGINT`/`SIGTERM`, converted into a `CancellationToken` passed to `run` |
| CLI-T15 | Cancellation counter implements the three-press behavior of 2.11 |
| CLI-T16 | `SIGPIPE` handled explicitly; broken-pipe write errors end output quietly |

## 3.7 Errors and exit mapping

| ID | Requirement |
|---|---|
| CLI-T17 | `RunError` and verdict map to exit codes in one function; unit-tested for every combination |
| CLI-T18 | Panics are caught at `main`, reported as `internal_error`, and exit 4; no panic reaches the user as a raw backtrace |
| CLI-T19 | Library error text is shown as-is; the CLI adds only the flag name and hint |

## 3.8 Configuration

| ID | Requirement |
|---|---|
| CLI-T20 | Config file is TOML with `deny_unknown_fields`; unknown keys are a usage error |
| CLI-T21 | Precedence resolved in one function (flag, env, file, default), tested as a table |
| CLI-T22 | The config file path and permissions are checked: a world-writable config is refused when it sets `core_path` |

## 3.9 Security

| ID | Requirement |
|---|---|
| CLI-T23 | The CLI never builds a shell command; the only process it starts is through the library |
| CLI-T24 | The CLI's own environment is not forwarded to the sandbox |
| CLI-T25 | Tokens for `job` commands are read from env or a file, never from a flag (avoids appearing in `ps`) |
| CLI-T26 | No secrets, stdin contents, or program output are written to logs |

## 3.10 Non-functional

| ID | Requirement |
|---|---|
| CLI-T27 | `version`, `profiles`, and `--help` respond in under 100 ms on a typical machine |
| CLI-T28 | Linux only; the CLI exits 5 with a clear message on other operating systems |
| CLI-T29 | Output formats (`--json` schema, exit codes) are versioned and documented; changing them requires a schema bump |

## 3.11 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | `parse_size`, `parse_duration`, flag validation, exit mapping, terminal-safe filter, precedence | `cargo test`, `proptest` for units |
| Snapshot | `--help` text, human output, JSON output for each verdict | `insta` |
| Binary-level | Every exit code reproduced through the real binary | `assert_cmd`, with `SANDRUNNER_CORE` pointing to a stub script or fake |
| Component | `run` against a fake `sandrunner` library implementation (canned outcomes) | trait injection |
| Signal | `Ctrl+C` once, twice, three times during a long run | test harness sending signals |
| Stdout hygiene | JSON mode emits exactly one object even when the program prints fake JSON | integration test |
| Terminal safety | A program printing `\x1b[2J` does not reach the terminal raw | integration test |
| Fuzz (stretch) | Argument parser and unit parsers do not panic | `cargo-fuzz` |

## 3.12 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.3 rule 1 | `run -- sh -c 'a b'` passes `["sh","-c","a b"]` unchanged |
| 2.5 | A terminal stdin run does not block; an oversized pipe exits 2 |
| 2.8 JSON | A program printing `{"status":"ok"}` does not change `result.status` |
| 2.10 | One test per exit code, table-driven |
| 2.11 | Three `Ctrl+C` presses end the CLI and leave no cgroup (checked via `probe` helper) |

---

# 4) Sequence diagram

One diagram is enough for the `CLI` boundary: the `run` command, and the `Ctrl+C` branch. It shows only the `CLI` and the actors it talks to directly. Everything the `sandrunner` library does internally (core, kernel, audit) is hidden on purpose, because those belong to later domains.

The diagram shows only the boundary. The CLI has two exchanges with the library: `run(request, cancel)` going down, and one `outcome` coming back. Validation, rendering, and signal handling stay inside the CLI.

---

# Open decisions for this domain

| # | Question | My recommendation |
|---|---|---|
| D1 | Name of the library crate | `sandrunner-lib`; in documents say "the `sandrunner` library" |
| D2 | Does the CLI have `serve`, or only the separate `sandrunnerd` binary? | Only `sandrunnerd`. A `serve` command couples the CLI to the whole `API` dependency tree (axum, queue, store). Add it later as a thin wrapper if wanted |
| D3 | Does the CLI include `audit tail \| show \| verify`? (This is the question about reading audit data.) | Not in the MVP; add after the `audit` domain is specified, and route it through the `sandrunner` library |
| D4 | Are `job` client commands (HTTP) part of the MVP? | No. They need a stable `API` first; keep behind the `client` feature |
| D5 | Exit code for `Ctrl+C` | 130, the shell convention; it is also a distinct code for scripts |
| D6 | Live output streaming | Deferred. The core captures to files, so live output would need a streaming channel from the `sandrunner` library and a core change |
| D7 | Should the program's own exit code be propagatable (`--propagate-exit`)? | Skip for now; `result.exit` in JSON covers judge-style scripts |

Next in your list is the `API` domain. I can write it in the same four-part format (general, functional, technical, sequence diagram) once you confirm or change the decisions above, mainly D2 and D4, since they decide how much of the `API` is reachable from the CLI.