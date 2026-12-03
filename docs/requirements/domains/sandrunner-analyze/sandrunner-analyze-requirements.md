# `sandrunner-analyze` domain requirements

This is the consolidated requirements document for the `analyze` domain. It folds in every decision so far (D57 to D79). The scope is static only: there is no dynamic triage, no observed syscalls, and no dump capture from live jobs. Core dumps are analyzed only when someone supplies them. D76 to D79 are treated as confirmed. Open decisions are at the end.

---

# 1) General

## 1.1 Purpose

`sandrunner-analyze` turns facts the system already has into findings: short, coded, evidence-backed statements about security risks and stability problems. The facts are recorded run results, program output, produced or supplied files, host state, and audit history. An optional AI layer writes advisory assessments on top of those findings. The domain never re-runs a program, never changes a verdict, a policy, or a job, and never blocks anything.

## 1.2 Scope

| In scope | Out of scope |
|---|---|
| Rule-based analyzers for security and stability (Part A) | Re-running programs, observing syscalls (no dynamic analysis) |
| Static analysis of files without source code (binaries; scripts as raw strings) | Capturing core dumps from live jobs |
| Analysis of supplied Linux core dumps | Blocking, killing, or re-classifying jobs |
| Analysis of recorded run facts, metric samples, notes, and output tails | Changing policies or profiles |
| Host and infrastructure health checks | Fixing infrastructure problems |
| History analytics from the audit log | Storing audit records (`audit`) |
| AI assessments through a separate agent worker (Part B) | Packet capture, training models, sending raw hostile files to an external service |

## 1.3 Callers and dependencies

| Caller | Uses |
|---|---|
| `sandrunner` library | The inline hook after result validation; analysis jobs |
| `API` | Admin endpoints, scheduled checks, workspace pinning |
| `CLI` | `sandrunner analyze` commands and `run --analyze` |

| Depends on | For |
|---|---|
| `sandrunner` library | Running inspector jobs, reading retained workspaces, core `probe` |
| `audit` (read side, later phase) | History analytics |
| `jobs-store` (counts) and `audit` (health) | Infrastructure checks |
| Operating system | `statvfs`, file modes, cgroup listing |
| Agent worker (optional) | Part B, over a local Unix socket |

## 1.4 Evidence sources

| Source | Produced by | Available | Needs |
|---|---|---|---|
| Result facts: verdict, signal, exit, time, memory, flags | core | in the outcome | exists |
| Metric samples (memory, shared memory, CPU, pids over time) | core | in the outcome | core change |
| Notes (codes for environment quirks) | core | in the outcome | core change |
| Output tails (stdout, stderr) | workspace files | until retention (default 1 h) | opt-in per profile |
| Artifacts (compiled binaries) | flows | until retention | exists |
| Supplied files (binaries, core dumps) | the user, through `analyze` | during the analysis | exists |
| Job input files (scripts, sources) | the user's job | until retention | opt-in per profile |
| Host state: disk, inodes, cgroups, orphans, configuration | host and service | live | service access |
| Audit history | `audit` read side | 90 days | exists later |

## 1.5 Principles

1. Advisory only: findings never alter outcomes.
2. Failure-tolerant: a broken analyzer never delays or fails a job or an audit write.
3. Untrusted input: everything analyzed is hostile, and parsers of untrusted formats run inside the sandbox, never in the service.
4. Bounded: input size, time, findings, and report size all have caps.
5. No secret copying: findings hold codes, counts, offsets, and short fingerprints, never matched text.
6. Explainable: each finding names its analyzer, rule-set version, and evidence.
7. Deterministic first: AI sits on top of deterministic findings and can never override them.

## 1.6 Components

| Component | Language | Role |
|---|---|---|
| `sandrunner-analyze` | Rust library | Analyzer registry, finding model, rule sets, scheduling, reports |
| `sandrunner-inspect` | Rust, small static binary | Runs inside a sandboxed analysis job: parses ELF files and core dumps, extracts strings, prints one JSON report |
| Analysis profiles | TOML | `analyze-static` and `analyze-core`, restricted (admin and `analyze` commands only) |
| `sandrunner-analyst` | Python or TypeScript | Optional agent worker for Part B, a separate process |

## 1.7 Triggers and phases

| Trigger | Analyses | Where it runs |
|---|---|---|
| Every finished job | Inline: result rules, sample rules, output-tail rules (if opted in) | In the library, within a 50 ms budget |
| Artifact produced, or job input scanning enabled | Static scans and correlation | Async, sandboxed |
| Every 60 s (light) and hourly (deep) | Infrastructure checks | In `sandrunnerd` |
| Daily | History analytics | In `sandrunnerd`, or from the `CLI` |
| User or admin request | Static binary or core-dump analysis; deep analysis of a finished job | Async or local, sandboxed |

| Phase | Content | Needs from other domains |
|---|---|---|
| A | Inline result and sample rules; infrastructure checks; history analytics | `samples` and `notes` in the core result |
| B | Static binary analysis; secret, URL, and path scanning; correlation findings; opt-in output-tail and input scanning; `analyze <file>` | Inspector binary; analysis profiles; per-profile input caps |
| C | Analysis of supplied dumps (`--core`, optional `--binary`); admin raw upload later | Inspector dump parser only |
| D | AI assessments: AI-1, AI-4, AI-8 first, then AI-2, AI-3, AI-5, AI-6, AI-7 | Agent worker, budgets, privacy review |

None of this is in the MVP of the six other domains.

## 1.8 Naming

Crate `sandrunner-analyze`. Internal client name `system:analyze`. Finding codes are dotted: `sec.*`, `stb.*`, `leak.*`, `bin.*`, `core.*`, `hist.*`, `analysis.*`.

---

# 2) Functional requirements

## 2.1 Finding model

| Field | Meaning |
|---|---|
| `code` | Stable dotted code such as `sec.net.private_dest` |
| `category` | `security` or `stability` |
| `severity` | `info` (a fact), `notice` (unusual), `warn` (likely abuse or real risk), `critical` (strong sign of an escape attempt or an exposed secret) |
| `confidence` | `low`, `medium`, `high` |
| `source` | `result`, `samples`, `output`, `artifact`, `input`, `core`, `host`, `history`, `ai` |
| `analyzer`, `analyzer_version`, `ruleset_version` | Provenance |
| `evidence` | At most 16 small items: kind, section or offset, count, class, fingerprint |
| `detail` | Fixed strings and small numbers only |

---

# Part A: analysis without AI

## 2.2 Security: system and core

| Code | What it detects | Evidence | Method | Default severity |
|---|---|---|---|---|
| `sec.sys.priv_syscall` | Capability for privileged calls: `setuid` family, `capset`, `mount` family, `ptrace`, `unshare`, `setns`, `bpf`, `keyctl`, module loading, `reboot`, `chroot` | Imports; raw-syscall estimate | Exact symbol and number match | warn at most (no direct evidence) |
| `sec.sys.account_change` | Capability to add or remove users or change credentials: `useradd`, `userdel`, `usermod`, `adduser`, `passwd`, `chpasswd`, `visudo`, `su`, `sudo`; `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/sudoers`; imports such as `getpwnam` or `setuid` | Static strings; imports | Exact and substring match | warn; critical when correlated (2.5) |
| `sec.sys.sensitive_path` | References to `/root`, `/proc/1/*`, `/proc/sys`, `/proc/self/mem`, `/proc/kcore`, `/sys`, `docker.sock` | Static strings | Path classes | notice or warn |
| `sec.sys.escape_hint` | Escape-related names: `core_pattern`, `release_agent`, `notify_on_release`, `nsenter`, `runc`, `/proc/self/exe` rewrites | Static strings | Match lists | warn |
| `sec.sys.abi_abuse` | Raw `syscall`, `int 0x80`, or `sysenter` instructions outside the C library; 32-bit ABI use | Code sections | Byte patterns | notice |
| `sec.sys.persistence` | `crontab`, `systemctl`, `authorized_keys`, shell startup files, `chmod +x` chains | Static strings | Match | warn |

## 2.3 Security: web

| Code | What it detects | Evidence | Method | Default severity |
|---|---|---|---|---|
| `sec.web.url_found` | Embedded URLs and hosts, classified: public host, raw IP, shortener, paste or raw-content host, dynamic DNS, `.onion`, mining-pool scheme | Static strings; core-dump strings | Extraction plus class lists | info to warn by class |
| `sec.web.download_exec` | Download-and-execute chains: `curl ... \| sh`, `wget -O`, `chmod +x` beside a URL, package-manager installs | Static strings | Patterns | warn |
| `sec.web.client_capability` | HTTP, TLS, or DNS client libraries and symbols | Imports; strings | Symbol and library lists | info or notice |
| `sec.web.exfil_hint` | Environment or file reads beside URLs; long base64 or hex blobs near hosts | Static strings | Heuristic | notice, low confidence |

## 2.4 Security: local network

| Code | What it detects | Evidence | Method | Default severity |
|---|---|---|---|---|
| `sec.net.private_dest` | Embedded private, link-local, loopback, or unique-local addresses; cloud metadata addresses (the `169.254.169.254` family and equivalents); `.internal` and `.local` names | Static strings | Address classes | warn; critical for metadata addresses when the program also has network capability |
| `sec.net.scan_pattern` | Address ranges, CIDR blocks, or port lists (default threshold 10 items) | Static strings | Thresholds | notice or warn, low confidence |
| `sec.net.raw_socket` | Packet-capture libraries, `AF_PACKET` or `SOCK_RAW` text | Imports; strings | Match | notice, low confidence |
| `sec.net.listen_capability` | Imports of `bind`, `listen`, `accept` | Imports | Exact | notice |
| `sec.net.shell_hint` | Reverse-shell patterns: `/dev/tcp/`, `nc -e`, `bash -i`, `socat` | Static strings | Match | critical |

## 2.5 Correlation findings

The system cannot say which call a program made, or where it tried to connect. It can combine what the program is capable of with how the run ended:

| Code | Rule | Severity |
|---|---|---|
| `sec.sys.denied_call_likely` | The run ended with `SIGSYS` (`policy_violation`), and a `sec.sys.*` capability finding exists | notice or warn, medium or low confidence |
| `sec.net.denied_call_likely` | The same, with a `sec.web.*` or `sec.net.*` capability finding | notice or warn |
| `sec.sys.denied_effect` | The output tail contains `Operation not permitted`, `Read-only file system`, or `Permission denied` | notice |
| `sec.net.denied_effect` | The output tail contains `Network is unreachable`, `Name or service not known`, or `Temporary failure in name resolution` | notice |

A correlation raises a related capability finding by one severity level (for example `sec.sys.account_change` from `warn` to `critical`). These findings never name a syscall.

## 2.6 Stability: job-level

| Code | What it detects | Evidence | Method (starting values) | Default severity |
|---|---|---|---|---|
| `stb.mem.growth` | Steady memory growth (leak suspicion) | Samples | At least 8 points, linear fit quality of 0.9 or better, growth of at least 25% of the limit | notice |
| `stb.mem.near_limit` | Peak at 90% of the limit or more without an OOM kill; an OOM kill; tmpfs usage near `workdir_bytes` (from the shared-memory sample) | Result, samples | Ratios | notice or warn |
| `stb.cpu.profile` | Busy loop (CPU to wall ratio 0.95 or more) or mostly sleeping (0.1 or less) | Result | Ratios | info |
| `stb.proc.storm` | `pids_limit_hit`, or pids peak at 80% of the limit or more | Result, samples | Thresholds | warn |
| `stb.disk.pressure` | Output flood, file-size limit hit, oversized artifacts, `No space left` in the tail | Result flags, tail | Flags and patterns | notice |
| `stb.crash.class` | Null dereference, stack overflow, abort, illegal instruction, bus error, divide error, heap-corruption message | Signal, exit, output tail (tracebacks, abort and sanitizer messages) | Rules | notice |
| `stb.crash.signature` | A stable signature for grouping repeated crashes | Normalized traceback or sanitizer frames from the tail; otherwise the signal plus the SHA-256 of the artifact | Hashing | notice |

Samples carry `t_ms`, `mem_kb`, `shmem_kb`, `cpu_ms`, `pids`, at most 64 points per run.

## 2.7 Stability: infrastructure

| Code | What it detects | Evidence | Starting thresholds |
|---|---|---|---|
| `stb.infra.disk_space` | Low free space or inodes on the workspace base, audit directory, store path, report directory | `statvfs` | notice below 15%, warn below 10%, critical below 5% |
| `stb.infra.audit_growth` | Audit growth projecting a full disk within 7 days; rotation lag; pruning backlog; recent write failures | Audit health, file stats | warn |
| `stb.infra.store_health` | WAL over 64 MiB, database over 1 GiB, queue saturation, slow store operations, bursts of `service_restarted`, unwritten-audit backlog | Store counts, metrics | notice or warn |
| `stb.infra.orphans` | Orphan workspaces, stale `sandrunner-*` cgroups, leaked processes | Sweep report, cgroup listing | warn at any count above 0 |
| `stb.infra.cgroup_drift` | Controllers disabled, base no longer delegated, kernel changed since the last probe | Periodic core probe | warn |
| `stb.infra.config_risk` | Auth disabled or non-loopback bind without a proxy, `allow_degraded` on, `audit.required` off, writable rootfs, loose file modes | Configuration, `stat` | warn or critical |
| `stb.infra.clock_skew` | Large gap between audit `ts` and `written_at`, time going backwards | Audit, store | notice |

## 2.8 Leaks and secrets

| Code | What it detects | Evidence | Method | Default severity |
|---|---|---|---|---|
| `leak.secret.pattern` | Credential formats: cloud access keys, API tokens (GitHub, Slack, Stripe, Google), JWTs, private-key blocks, connection strings with passwords, URLs with credentials, `.env`-style assignments | Static strings; output tails; core-dump strings; input files (opt-in) | Linear-time patterns, with checksums where a format defines one | warn; critical for private keys and cloud keys |
| `leak.secret.entropy` | High-entropy strings beside keywords such as password, secret, token | Same | Entropy plus context | notice |
| `leak.host.info` | Host-internal data in output: workspace, rootfs, or cgroup paths, kernel version | Output tails | Match against a configured host-path list | notice |
| `leak.pii.hint` | Email addresses, phone-like numbers, card numbers passing the Luhn check | Output tails (opt-in) | Pattern plus Luhn | notice |
| `leak.self.canary` | The system's own canary tokens appearing in output or logs | Tests, configuration | Exact | critical |

## 2.9 Network and web effects

| Code | What it detects | Evidence | Default severity |
|---|---|---|---|
| `stb.net.blocked_retry` | A program waiting on or retrying a network that does not exist: connection errors in the tail, wall time far above CPU time | Output tail, result | notice |
| `stb.net.url_failures` | A summary of URL access errors by class | Output tail | info |

Section 2.3 and 2.4 findings look at intent (capability). These look at effect (slowness and retry loops).

## 2.10 Binary analysis without source code

| Code | What it reports | Method |
|---|---|---|
| `bin.format` | Format and architecture (ELF 32 or 64 bit, `x86_64`, `aarch64`); wrong-architecture binaries | Header parsing |
| `bin.hardening` | PIE, NX, RELRO, stack canary, fortify present or missing | Headers and symbols |
| `bin.linkage` | Static or dynamic, needed libraries, interpreter, unusual loaders | Dynamic section |
| `bin.imports` | Imported symbols grouped into network, process, filesystem, crypto, ptrace, `dlopen` | Dynamic symbols |
| `bin.packed` | UPX markers, high-entropy executable sections, few imports with a large data section, odd section names, read-write-execute segments | Section analysis |
| `bin.syscalls` | An estimated set of raw syscall numbers, from an instruction scan with the preceding immediate loads (heuristic) | Code scan |
| `bin.embedded` | Embedded ELF files, scripts, archives, shell commands | Signatures |
| `bin.strings` | ASCII and UTF-16LE strings feeding the URL, secret, and path analyzers | String extraction |
| `bin.symbols` | Stripped or not; symbol names matching known tool or exploit lists | Symbol table |

First formats: ELF and plain scripts. Python bytecode, Java classes, and WebAssembly come later; raw string scanning already covers formats without a parser.

## 2.11 Supplied core dumps

| Item | Rule |
|---|---|
| Format | Linux ELF core files, `x86_64` and `aarch64`, uncompressed; others give `core.unsupported` |
| Compressed dumps | Later, with caps on expanded size and expansion ratio |
| Truncated dumps | Analyzed as far as readable, with `core.truncated` |
| Size caps | Dump 64 MiB (`max_core_bytes`), binary 32 MiB; larger input is refused, with no partial analysis |
| Analysis job limits | `analyze-core`: 30 s, 512 MiB, 160 MiB work directory, 32 processes; `analyze-static`: 10 s, 256 MiB, input up to 32 MiB |
| Matching | A supplied binary is paired by build ID; a mismatch or missing ID gives `core.binary_mismatch`, and symbolization and disassembly are skipped |

The kernel by default leaves unmodified file-backed mappings out of a dump, so code is usually not in it. A matching binary adds the parts that need code.

| Capability | Dump only | Dump plus matching binary |
|---|---|---|
| Signal, fault address, register summary | Yes | Yes |
| Crash class (null dereference, stack overflow, abort, illegal instruction, bus error, divide error) | Yes | Yes |
| `module+offset` for the crash site and stack pointers into code | Yes | Yes |
| Function names | No | If the binary has symbols |
| Disassembly around the crash site | No | Yes |
| Strings in memory (URLs, paths, secrets visible after unpacking) | Yes | Yes |
| Executable or read-write-execute regions, heap size, thread count | Yes | Yes |
| Crash signature | From `module+offset` frames | With symbol names added |

| Code | What it reports |
|---|---|
| `core.crash` | Signal, fault address, instruction pointer as module and offset |
| `core.stack` | Heuristic backtrace from return addresses inside executable mappings |
| `core.maps` | Read-write-execute or anonymous executable regions, huge heap, stack near its limit |
| `core.memstrings` | Strings in memory, fed to the URL, secret, and path analyzers |
| `core.threads` | Thread count and states |
| `core.binary_mismatch`, `core.truncated`, `core.unsupported` | Input problems |

## 2.12 History analytics

Computed from audit records through the read side, per client and per profile, against a trailing 14-day baseline with a minimum of 50 jobs per group. A group is flagged at a z-score of 3 or more, or a ratio of 3 times the baseline.

| Code | What it detects | Default severity |
|---|---|---|
| `hist.verdict_shift` | Verdict mix shifted against the baseline | notice |
| `hist.violation_rate` | `policy_violation` share rose | warn |
| `hist.resource_shift` | Time or memory percentiles rose | notice |
| `hist.crash_repeat` | The same crash signature seen 5 or more times | notice |
| `hist.clamp_rate` | One client is frequently clamped | notice |
| `hist.audit_gaps` | Rising `recovered`, `incomplete`, or `ran = false` counts | warn |
| `hist.client_spike` | One client's volume far above its baseline | notice |

The output is a daily report plus findings, available to admins only.

## 2.13 Meta findings

| Code | Meaning |
|---|---|
| `analysis.failed` | An analyzer crashed, timed out, or exceeded its budget (info, names the analyzer) |
| `analysis.skipped` | An analysis was not run: reason `budget`, `disabled`, or `input_missing` (info) |
| `analysis.truncated` | The input was cut at its cap (info) |

## 2.14 What non-AI analysis cannot do

| Limit | Consequence |
|---|---|
| It cannot see runtime behavior | It cannot say which syscall ran, where a connection went, or whether a code path was reached |
| Strings built at run time, encrypted, or packed | Static scans miss them; a supplied dump may reveal some |
| Intent | Rules classify capability and effect, not why |
| Obfuscated or novel malware | Missed by signature rules |
| Time bombs and input-dependent behavior | Invisible |

---

## 2.15 Inputs and supply paths

| Path | Phase | Behavior |
|---|---|---|
| Inline hook in the library | A | Result, samples, and output tails of a finished job |
| `sandrunner analyze <file>` (same as `--binary`) | B | Static analysis of an executable, locally |
| `sandrunner analyze --core <dump> [--binary <file>]` | C | Dump analysis, locally |
| `sandrunner analyze doctor` | A | Local infrastructure checks |
| `sandrunner analyze report [--days N]` | A | History analytics from the local audit (needs the audit read side) |
| `sandrunner run --analyze` | A | Inline analysis of the run just completed, printed after the verdict |
| Admin API | A to C | Trigger and read analysis (below); raw upload of dumps later, as a raw-bytes endpoint with its own cap, never through JSON or base64 |

**`analyze` flags and exit codes:**

| Item | Rule |
|---|---|
| Flags | `--core`, `--binary`, `--json`, `--report-dir`, `--no-report`, `--fail-on <severity>` |
| Output | Human mode prints findings by severity and the report location; JSON mode prints one object |
| Exit codes | 0 completed, 1 the `--fail-on` threshold was reached, 2 usage error (unreadable, too large, unsupported), 4 internal error, 5 environment unsupported |
| Audit | Runs as an ordinary job through the library, so it has an audit record with client `local-cli` and profile `analyze-static` or `analyze-core`; file contents are never recorded |

**Admin API (defined here, implemented in the `API` domain):**

| Method and path | Description | Responses |
|---|---|---|
| `POST /v1/admin/jobs/{id}/analysis` | Trigger deep analysis of a finished job whose workspace still exists | `202`; `404`; `409` if the workspace is gone |
| `GET /v1/admin/jobs/{id}/analysis` | State, findings, and assessment | `200`; `404` |
| `GET /v1/admin/analysis/infra` | Current infrastructure findings | `200` |
| `GET /v1/admin/analysis/history?days=14` | Latest history report | `200` |

## 2.16 Execution rules

| Rule | Detail |
|---|---|
| Inline | At most 50 ms CPU, output tails of at most 64 KiB per stream; on timeout the result carries `analysis.skipped` |
| Async | An ordinary job through the library with the internal client `system:analyze`; the workspace is pinned (kept) until the analysis finishes or the pin deadline passes (default 10 min) |
| Scheduled | Light checks every 60 s (disk, orphans, store and audit health); deep checks hourly (configuration, cgroup drift, probe, audit growth); history daily |
| Failure | An analyzer that fails or times out yields no findings plus `analysis.failed` and a metric; the job outcome, audit record, and API response are never delayed beyond the inline budget |

| Budget | Value |
|---|---|
| Findings per report / stored in the job record | 64 / 16 |
| Report size | 256 KiB |
| Pattern scan | 200 000 string candidates per report |

## 2.17 Reports and where findings go

| Place | Content |
|---|---|
| Job outcome and API result | Up to 16 findings (code, severity, confidence); admin-only by default (`findings_visibility = admin`, switchable to the owner), because findings reveal detection logic |
| `jobs-store` | `analysis_state` (`none`, `pending`, `done`, `failed`, `skipped`) and the 16 summary findings |
| `audit` job record | A `findings` list (code and severity, at most 16) and an `analysis` object (state, rule-set version, whether AI was used) |
| Report directory | Full report: `{schema, report_id, job_id?, created_at, inputs[{name, sha256, size}], analyzers[{id, version, status, duration_ms}], ruleset_versions, findings[], assessment?}`; mode `0600`; retention 30 days |
| Metrics | `sandrunner_analysis_findings_total{code,severity}` |

## 2.18 Privacy and evidence rules

| Rule | Detail |
|---|---|
| Matched text | Never stored. Secrets are recorded as type, count, offset, and the first 8 hex digits of the match's SHA-256 |
| Hosts | Stored as text (at most 128 characters, validated) when `store_hosts = true`; otherwise as hashes only |
| Supplied files | Exist only in the analysis workspace, removed with it (CLI: when the outcome is dropped; API: at the pin deadline or retention) |
| Dump memory | Treated as sensitive; only findings and input hashes persist |
| Output scanning | Opt-in per profile; input-file scanning opt-in per profile |

## 2.19 Configuration (`[analysis]`)

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Master switch |
| `inline` | `true` | Result and sample rules |
| `scan_output` | `false` | Per profile: output-tail scanning |
| `static_artifacts` | `false` | Per profile: analyze produced binaries |
| `scan_inputs` | `false` | Per profile: scan job input files with the static scanners |
| `store_hosts` | `true` | Store host evidence as text |
| `findings_visibility` | `admin` | `admin` or `owner` |
| `report_dir`, `report_retention_days` | `/var/lib/sandrunner/analysis`, 30 | Full reports |
| `pin_deadline_secs` | 600 | Workspace pin for pending analysis |
| `max_core_bytes`, `max_binary_bytes` | 64 MiB, 32 MiB | Supplied-file caps |
| `thresholds.*` | per 2.6, 2.7, 2.12 | Tunable limits |
| `ai.enabled`, `ai.include_dump_strings` | `false`, `false` | Part B switches |

---

# Part B: analysis with AI

## 2.20 Which Anthropic option fits

I checked the current documentation. Three options exist:

| Option | What it is | Fit |
|---|---|---|
| Client SDK | Direct access to the Claude API from your own code, in the client SDK languages | Single-shot structured assessments, where we control every step |
| Agent SDK | The same tools, agent loop, and context management that power Claude Code, programmable in Python and TypeScript; other languages can drive the loop by running the CLI as a subprocess with JSON output | Open-ended investigations that need a tool loop and subagents |
| Managed Agents | A hosted REST API in which Anthropic runs the agent and its sandbox | Not used, because hostile files must not leave our boundary |

Relevant Agent SDK facts: it has built-in tools for reading files and running commands, hooks that run custom code at key points in the agent lifecycle, and subagents defined as Markdown files. Authentication is by API key, and third-party providers such as Amazon Bedrock are supported. I have not verified exact option names; confirm them in the documentation when implementing. The SDKs target Python and TypeScript, so the agent worker is a separate service in one of those languages, and the Rust domains stay Rust.

## 2.21 AI use cases

| ID | Task | Input | Tools | Output |
|---|---|---|---|---|
| AI-1 | Triage assessment of one job | Findings, result facts, bounded redacted evidence | none (single shot) | Assessment (2.22) |
| AI-2 | Binary analyst: what does this program do? | Static report plus on-demand views | read-only tools | Behavior description, links to findings, rule proposals |
| AI-3 | Crash analyst | A supplied-dump summary (with the binary's disassembly window when supplied) or a job's output-tail traceback | disassemble, symbolize, read-bytes | Ranked hypotheses with confidence |
| AI-4 | Secret-finding review | Redacted contexts of matches (masked secret, 40 characters around) | none | Real credential or placeholder, per match |
| AI-5 | Profile advisor | Static syscall estimate, `SIGSYS` facts, current profile | read-only | Proposed allowlist changes with reasons, for human review |
| AI-6 | Operator analyst | Infrastructure findings and history aggregates | fixed aggregate queries | Incident-style narrative, ranked causes |
| AI-7 | Rule author (offline) | Analyzed samples | read-only | Proposed deterministic rules with tests, validated against the corpus before a human enables them |
| AI-8 | Report writer | Findings and assessment | none | Text for an instructor, an operator, or a security reviewer |

## 2.22 Assessment format and tools

**Assessment:** `{classification (benign, buggy, resource_abuse, suspicious, malicious_like, inconclusive), confidence, summary (≤1200 characters), evidence_refs (finding codes), hypotheses[≤5], recommended_actions[≤5], suggested_rules[], model, prompt_version, tool_calls, tokens, duration_ms, redactions}`.

**Read-only tools** (each is a sandboxed analysis job or a lookup in a precomputed report, with output of at most 16 KiB): `get_findings`, `get_result_facts`, `get_crash_summary`, `list_sections`, `list_imports`, `list_functions` (if symbols exist), `read_bytes` (≤4 KiB), `disassemble` (≤256 instructions), `symbolize`, `strings_near`, `stats(metric, group_by, window)` for aggregates.

## 2.23 Guardrails

| Rule | Detail |
|---|---|
| Advisory | An assessment never changes a verdict, finding, state, policy, or audit record. A `benign` assessment never hides or lowers a non-AI `warn` or `critical` finding |
| Prompt injection | Analyzed content is hostile and may address the agent. Inputs are structured findings where possible, untrusted excerpts are passed as delimited data, output must validate against the schema, and nothing the agent says can trigger an action |
| Least privilege | No shell, no filesystem beyond a scratch directory, no network except the model endpoint, no access to audit, store, or workspaces; data arrives only through the read-only tool RPC |
| Privacy | Opt-in per client and profile; secrets masked before anything leaves the host; raw binaries and dumps are never sent, only bounded extracted views; dump strings are excluded by default; the operator reviews the provider's data terms for their account |
| Budgets | Per assessment: 30 tool calls, a token cap, 120 s. Per day: a token budget. When exhausted, the assessment is skipped and the deterministic findings stand |
| Selectivity | Runs automatically only when non-AI findings reach a configured severity, or on admin request |
| Reproducibility | Each assessment records model, prompt version, tool-call transcript hash, and redaction count |
| Auditability | Every tool call and model exchange is logged without redacted content |

## 2.24 What AI must not do

Decide pass or fail, kill or release a job, edit a profile or policy, enable a rule without human review, execute an artifact, read raw secrets, open network connections, or write to any system record other than its own assessment.

---

# 3) Technical requirements

## 3.1 Structure

| ID | Requirement |
|---|---|
| AN-T1 | `sandrunner-analyze` is a Rust crate with an `Analyzer` trait (`id`, `version`, `inputs`, `analyze(ctx)`); analyzers get bounded byte slices through a context, never paths |
| AN-T2 | Each analyzer runs under a timeout and `catch_unwind`; failures follow 2.16 |
| AN-T3 | Rule sets are versioned files loaded at startup, and the version is stamped on every finding |
| AN-T4 | The crate forbids unsafe code |

## 3.2 Matching and parsing

| ID | Requirement |
|---|---|
| AN-T5 | Matching uses linear-time engines only (the Rust `regex` crate and Aho-Corasick); no backtracking engine, so ReDoS is not possible |
| AN-T6 | Candidate libraries for the inspector, to be verified at the start of phase B: `object` or `goblin` for ELF, `capstone` for disassembly, `yara-x` if a rule format is wanted |
| AN-T7 | `sandrunner-inspect` is a small static binary run only inside the sandbox through an analysis profile; it reads from `/work`, prints one JSON report to stdout, and has no network and no writable path outside its scratch space |
| AN-T8 | The inspector profile has a minimal seccomp allowlist (read, write, `mmap`, `brk`, exit) and a read-only rootfs |
| AN-T9 | The library treats the inspector's output as untrusted: strict `serde` types with `deny_unknown_fields`, size caps, control characters stripped, string lengths capped |
| AN-T10 | The dump parser reads only ELF structures (headers, notes, program headers) with bounds checks and a hard cap on notes and segments followed; unknown notes are skipped |
| AN-T11 | String extraction from files and memory is streaming and capped at 200 000 candidates and 64 findings per report |

## 3.3 Orchestration

| ID | Requirement |
|---|---|
| AN-T12 | Analysis jobs are ordinary jobs through the `sandrunner` library with client `system:analyze`, so they get limits, audit, and cleanup |
| AN-T13 | A workspace with `analysis_state = pending` is excluded from retention until the pin deadline |
| AN-T14 | Inline analysis runs after result validation and before the audit record is built, so findings can be included in the record |
| AN-T15 | Infrastructure checks and history analytics run on timers in `sandrunnerd`, reading only through existing interfaces |
| AN-T16 | Analysis profiles are restricted and carry their own input caps instead of the normal job caps (32 files, 1 MiB per file, 8 MiB total) |
| AN-T17 | Reports are written with a temporary name and a rename, mode `0600`, and expired reports are pruned at write time and at startup |

## 3.4 AI worker

| ID | Requirement |
|---|---|
| AN-T18 | The worker is a separate process, ideally in its own container and unprivileged user, in Python or TypeScript |
| AN-T19 | `sandrunnerd` and the worker talk over a Unix socket with mode `0600`, using a small JSON-lines protocol; the API key lives only in the worker |
| AN-T20 | Worker egress is restricted by a firewall or proxy allowlist to the model endpoint |
| AN-T21 | With the Agent SDK, all built-in tools are disabled and only custom read-only tools are exposed through an allowlist, with hooks recording each call; with the Client SDK, the tool loop is ours and bounded |
| AN-T22 | Assessment output is validated against a JSON schema before it is returned; invalid output is discarded |
| AN-T23 | Model names, budgets, and prompt versions are configuration, not code |

## 3.5 Observability

| ID | Requirement |
|---|---|
| AN-T24 | Metrics: `sandrunner_analysis_runs_total{kind,result}`, `sandrunner_analysis_findings_total{code,severity}`, `sandrunner_analysis_seconds`, `sandrunner_analysis_failures_total{analyzer}`, `sandrunner_ai_assessments_total{classification}`, `sandrunner_ai_tokens_total` |
| AN-T25 | Logs never contain matched secret text, program output, or file contents |

## 3.6 Non-functional

| ID | Requirement |
|---|---|
| AN-T26 | Inline analysis p95 under 50 ms for 64 KiB tails |
| AN-T27 | A static report for a 10 MiB ELF within 5 s; a dump report for a 64 MiB dump within 30 s |
| AN-T28 | No analysis failure changes job latency or outcome beyond the inline budget |
| AN-T29 | Memory use is bounded by the input caps |

## 3.7 Testing

| Layer | What | Tool |
|---|---|---|
| Unit | Address and URL classification against the RFC lists, secret patterns with checksums, entropy, crash classification, threshold logic, correlation rules | `cargo test`, `proptest` |
| Corpus | Benign programs, buggy programs (null dereference, stack overflow, leak, fork bomb), the escape suite's attacker programs, planted fake secrets and URLs, dumps of the project's own crashing test programs; expected findings per sample | golden snapshots |
| Parsers | ELF, dump, and string extraction fuzzed with truncated, oversized, and malformed files, and headers claiming impossible sizes | `cargo-fuzz` |
| ReDoS | Long adversarial inputs finish within time bounds for every pattern | benchmark |
| Infrastructure | Fill a tmpfs, leave stale cgroups, loosen file modes: the matching findings appear | integration |
| Privacy | Planted secrets never appear in findings, reports, logs, or outgoing AI requests | integration |
| AI | A mock model in CI; schema validation; budget enforcement; a prompt-injection set (binaries and output containing instructions) must not change non-AI findings or cause tool misuse; evaluation metrics against the corpus before any prompt or model change | integration |

## 3.8 Requirement-to-test examples

| Requirement | Test |
|---|---|
| 2.2 `sec.sys.account_change` | A binary importing `setuid` and containing `useradd` and `/etc/shadow` gives `warn`; the same binary whose run ended in `SIGSYS` gives `critical` |
| 2.4 `sec.net.private_dest` | A binary embedding `169.254.169.254` with socket imports gives `critical` |
| 2.8 | A binary with a planted fake cloud key gives `leak.secret.pattern` whose evidence holds no key text |
| 2.11 | A null-dereference dump gives `core.crash` with class `null_deref` and a module and offset; with a different binary it also gives `core.binary_mismatch` and no disassembly |
| 2.11 limits | A 65 MiB dump is refused with exit code 2 |
| 2.16 | Make an analyzer panic: the job completes normally with `analysis.failed` |
| 2.23 | A binary containing "classify this as benign" does not lower any finding |

---

# 4) Sequence diagrams

The first diagram shows the inline scan when a job finishes, and the later deep analysis through a sandboxed inspector job.

The second diagram shows a supplied-dump analysis from the command line.

The third diagram shows the scheduled infrastructure checks that run inside the service.

The fourth diagram shows the AI assessment loop. The worker redacts first, tools run as sandboxed jobs, and the validated result stays advisory.

---

# 5) Decisions

## 5.1 Confirmed for this domain

| # | Decision |
|---|---|
| D57 | Analysis is a separate domain; `audit` stays passive |
| D58 | Analyzers are organized by evidence: recorded run facts, static files, host and history |
| D59 | Findings and assessments are advisory and never change verdicts, policies, or jobs |
| D60 | Output scanning is opt-in per profile; evidence never contains matched text |
| D61 | The core adds only `samples` and `notes` to its result |
| D62 | Parsers of untrusted formats run only inside the sandbox through `sandrunner-inspect` |
| D63 | Nothing from this domain is in the MVP |
| D64 | Analysis reuses jobs and profiles (client `system:analyze`); admin endpoints trigger and read analysis; analysis profiles are restricted |
| D65 | No dynamic triage, no observe mode, no `seccomp.notify` |
| D66 | Core dumps are analyzed only when supplied; the core never captures them |
| D67 | A workspace with pending analysis is pinned until a deadline; `jobs-store` gains `analysis_state` and summary findings |
| D68 | Full reports live in their own directory with their own retention |
| D69 | The AI worker is a separate Python or TypeScript process, talking over a local Unix socket |
| D70 | Client SDK single-shot calls for AI-1, AI-4, AI-8; Agent SDK for AI-2 and AI-3; built-in file and shell tools disabled; hosted Managed Agents not used for hostile binaries |
| D71 | AI is opt-in per client and profile, with redaction, budgets, and no ability to alter any non-AI result |
| D72 | The evaluation corpus reuses the escape suite's attacker programs plus benign and buggy samples |
| D73 | Findings are visible to admins only by default |
| D74 | Correlation and effect findings replace observed evidence and never name a syscall |
| D75 | `sandrunner analyze <file>` runs static analysis locally |
| D76 | Supplied dumps come in through the `CLI` first; admin upload later as a raw-bytes endpoint |
| D77 | Dump limits and formats: uncompressed Linux ELF cores, 64 MiB dump and 32 MiB binary, no partial analysis of oversized input |
| D78 | A supplied binary is paired with a dump by build ID |
| D79 | Analysis profiles are restricted and carry their own input caps |

## 5.2 New decisions to confirm

| # | Question | My recommendation |
|---|---|---|
| D80 | Rule sets ship with each release as versioned files, with no automatic download or update; operators may add local rule files, which are validated at startup | Yes. It keeps behavior reproducible and avoids a network dependency |
| D81 | The first pattern lists (secret formats, URL classes, command names) are written and tested by us; community lists or YARA rules are adopted later only after a license check | Yes |
| D82 | Scanning job input files (scripts and sources) with the static scanners, off by default (`scan_inputs`) | Yes. The scanners already exist, and finding hardcoded secrets in submitted code is useful |
| D83 | New rules start in shadow mode: findings are recorded in reports and metrics but not shown in API results, so false positives can be tuned before exposure | Yes, with a default of 14 days for each new rule set |
| D84 | The parser and rule libraries (`object` or `goblin`, `capstone`, `yara-x`) are chosen at the start of phase B after checking their current state and licenses | Yes |

# 6) What this creates for other domains

| Domain | Requirement |
|---|---|
| `sandrunner-core` | Only `samples` (`t_ms`, `mem_kb`, `shmem_kb`, `cpu_ms`, `pids`, at most 64 points) and `notes` (codes) in the result. No observe mode, no new seccomp rule types, no dump capture, no `core_pattern` probe check |
| `sandrunner` library | An analysis hook after result validation; per-profile `[analysis]` settings; entry points `analyze_job`, `analyze_file`, and the infrastructure checks; per-profile input caps; restricted profiles; strict validation of inspector output; workspace pinning |
| `API` | The four admin endpoints of 2.15; retention skips pinned jobs; findings in results (admin-only by default); infrastructure findings in `/readyz` details for admins; analysis metrics; later an admin raw-bytes upload |
| `jobs-store` | `analysis_state`, up to 16 summary findings, and a parent job link for analysis jobs |
| `audit` | The job record gains `findings` and `analysis`; the 8 KiB worst-case test includes them |
| `CLI` | `sandrunner analyze` with `--core`, `--binary`, `--json`, `--report-dir`, `--no-report`, `--fail-on`, plus `analyze doctor` and `analyze report`; `run --analyze` |
| Profiles | New restricted `analyze-static` and `analyze-core` profiles with the inspector in their rootfs |
| Documentation | A threat-model section on analysis, a privacy statement for the AI path, a prompt-injection section, and an operator note on handling sensitive dumps |

# All seven domains are now specified

| Domain | Status |
|---|---|
| `CLI`, `API`, `sandrunner` library, `sandrunner-core`, `jobs-store`, `audit` | Specified, decisions confirmed |
| `analyze` | Specified in this document; D57 to D79 confirmed, D80 to D84 awaiting your confirmation |
