# sandrunner roadmap

This roadmap goes from an empty repository to a finished system. It is organized around four ideas:

1. **Interfaces first.** After the lab is ready (Milestone 0), Milestone 1 defines and documents every interface between domains, with fakes and tests. Work can then start from any milestone, and every proof of concept or implementation is built against a written contract.
2. **Prove early, against the contract.** Milestone 2, a proof of concept (POC), connects a minimal CLI to a minimal core using a subset of the real contract and shows real output. It tests the riskiest technical assumptions and the guesses made in the interfaces, and it ends with a review window that corrects the contract with evidence.
3. **Your order of work.** CLI, then core, then API, then everything else (D92).
4. **Explicit parallelism.** Every milestone says what it depends on and what can run alongside it. Gates mark the points where work joins.

Save as `docs/roadmaps/ROADMAP.md` and link it from the README roadmap table.

## Platform

The supported and tested platform is **Ubuntu 24.04** (D85). All development happens on an Ubuntu 24.04 machine. Compatibility with other distributions' userland is checked with Docker images (milestone 20). Containers share the host kernel, so that check covers libc, shell, Python, and toolchain differences only, not kernels or security modules (D86). The kernel floor is documented as 5.14, which comes from the features we use, and kernels older than Ubuntu 24.04's are not verified (D87).

## How to read it

Every step has three parts: what to do, how you know it is done, and which documentation it implements. Documentation links use short names:

| Short name | File |
|---|---|
| `cli`, `api`, `lib`, `core`, `store`, `audit`, `analyze` | `docs/domains/<name>.md`, the requirement document of each domain |
| `POC` | `poc/POC.md`: the scope and contract subset of the proof of concept |
| `FINDINGS` | `poc/FINDINGS.md`: what the proof of concept taught us |
| `CONTRACT` | `docs/CONTRACT.md`: wire formats (JSON, HTTP, exit codes, channels) and the interface hypotheses, written from `contracts/` |
| `IFACE` | `docs/INTERFACES.md`: in-process interfaces (traits), fakes, conformance suites |
| `DESIGN` | `docs/DESIGN.md` (decisions, life cycle, syscall rationale) |
| `THREAT` | `docs/THREAT_MODEL.md` |
| `LIMITS` | `docs/LIMITATIONS.md` |
| `DOCKER` | `docs/DOCKER.md` |
| `OPS` | `docs/OPERATIONS.md` |
| `DEC` | `docs/DECISIONS.md` (the decision log, D1 to D96) |
| `TRACE` | `docs/TRACEABILITY.md` (requirement to test table) |

A reference such as `core §2.8` means section 2.8 of the core document. Requirement IDs such as `CORE-T24` come from the technical sections of those documents. `D24` means decision 24 in `DEC`.

Time estimates assume about 10 hours a week per person and are a planning guide, not a promise.

---

# Part 1: Plan overview

## 1.1 Phases

| Phase | Milestones | Purpose |
|---|---|---|
| A. Prepare | 0 | A safe Ubuntu 24.04 machine, repository, documentation baseline |
| B. Define | 1 | Interfaces for every domain, with fakes and tests (gate G1, provisional freeze) |
| C. Prove | 2 | The POC against a subset of the real contract, then the interface review (gate GP, final freeze) |
| D. Build | 3 to 17 | Parallel tracks: CLI, core, escape suite, API, library, store, audit |
| E. Integrate and release | 18 to 22 | Local integration, service integration, Docker and CI, audit extras, documentation, release 1.0 |
| F. Analyze | 23 to 26 | The analyzer, phase by phase |

## 1.2 Milestones, dependencies, and parallelism

| M | Goal | Depends on | Can run in parallel with | Weeks |
|---|---|---|---|---|
| 0 | Development machine, repository, documentation baseline, AppArmor profile, cgroup scope | none | steps 0.5 to 0.9 run alongside M1 | 1 |
| 1 | **Interfaces for every domain**, hypotheses, fakes, conformance tests (gate G1) | M0 (steps 0.3, 0.4) | M0 steps 0.5 to 0.9 | 3 |
| 2 | **POC**: minimal CLI, minimal core, output; interface review (gate GP) | M1; M0 steps 0.1 to 0.3 for stage P1; 0.6 and 0.7 for P2 onward | M3, M13 to M17 (non-core-contract parts), analyzer pure rules | 5.5 |
| 3 | CLI against the fake library | M1 | M2, M4 to M17 | 1.5 |
| 4 | Core: skeleton | M2 (GP) | M3, M13 to M17 | 1 |
| 5 | Core: namespaces and identity | M4, M0 steps 0.6 and 0.7 | M3, M13 to M17 | 1.5 |
| 6 | Core: filesystem isolation | M5 | M7, M8, M9 | 1.5 |
| 7 | Core: privilege reduction | M5 | M6, M8, M9 | 1 |
| 8 | Core: seccomp | M5 (full effect with M7) | M6, M7, M9 | 2 |
| 9 | Core: cgroups | M5 | M6, M7, M8 | 1.5 |
| 10 | Core: supervision, output, verdicts | M5 for the loop and output; M9 for kill and counters | M6, M7, M8 (partly) | 2 |
| 11 | Core: probe, hardening, freeze | M6 to M10 | M12 | 1.5 |
| 12 | Escape suite | M5 | grows alongside M6 to M11 | 2 (spread) |
| 13 | API against fakes: submit, scheduler, reads, delete | M1 | M2 to M12, M15 to M17 | 2 |
| 14 | API operations: lifecycle, retention, metrics, readiness | M13 | M15 to M17 | 1.5 |
| 15 | Library: profiles, workspaces, spawn, validation, supervision, flows | M1 (steps 15.5 to 15.9 also need GP) | everything before M18 | 3 |
| 16 | jobs-store: full semantics and conformance | M1 | everything before M19 | 1 |
| 17 | Audit: records, sink, rotation | M1 | everything before M18 | 1.5 |
| 18 | **Local integration**: real `sandrunner run` (release 0.1) | M3, M11, M15, M17 | M13, M14, M16 | 1 |
| 19 | **Service integration**: real library and store in the API, SQLite, recovery, `job` commands | M13, M14, M15, M16, M17, M18 | M20, M21 | 2.5 |
| 20 | Docker, CI, packaging (release 0.5 with M19) | M18 (M19 for the service image) | M19, M21 | 2 |
| 21 | Audit extras: integrity chain, read side, CLI commands | M17 | M19, M20 | 1.5 |
| 22 | Documentation and release 1.0 | M19, M20, M21 | analyzer pure rules | 1.5 |
| 23 | Analyze phase A | M1 for pure rules; M18 and M19 for wiring; M21 for history | M22 | 3 |
| 24 | Analyze phase B: static analysis | M23, M11, M15 | M26 | 3 |
| 25 | Analyze phase C: supplied dumps | M24 | M26 | 2 |
| 26 | Analyze phase D: AI assessments | M23 for findings; the worker skeleton can start after M1 | M24, M25 | 4 |

## 1.3 Waves of parallel work

| Wave | Content |
|---|---|
| 0 | M0 |
| 1 | M1 together (gate G1, provisional freeze). Steps 1.4 to 1.10 are independent of each other once the core contract (step 1.3) exists, so a team can split them |
| 2 | After G1, the **POC** (M2) runs as one track. In parallel, the tracks that do not depend on the core contract: **CLI** (M3), **API** (M13, M14), **jobs-store** (M16), **audit** (M17), the **library's non-core parts** (steps 15.1 to 15.4 and 15.10), analyzer pure rules (steps 23.1 and 23.2), and the AI worker skeleton (step 26.2) |
| 3 | After GP (interfaces final, `interfaces-v1.1`): the **core chain** (M4 to M11 with M12) and the library steps that touch the core contract (steps 15.5 to 15.9) |
| inside the core | After M5: M6, M7, M8, and M9 are independent of each other and can run in parallel. M10 can start its event loop and output capture after M5 and needs M9 for the kill procedure and counters. M11 needs all of them. M12 grows with each |
| 4 | After G2 (core freeze) and the other tracks: M18, then M19, M20, and M21 in parallel |
| 5 | M22 for 1.0. The analyzer milestones (M23 to M26) follow, and parts of them can start earlier |

The core chain is the critical path. Everything else can finish while the core is still being built, because it works against fakes.

**Rework bound.** The tracks that start during the POC reference the core's result schema by `$ref` and never copy its fields. If the POC changes the core contract, their schemas follow automatically, and only the library's core-facing steps (which wait for GP) and the fakes need edits.

## 1.4 Two plans

**Plan S: one person, your preferred order.** M0, M1, M2, M3, M4 to M11 (with M12 interleaved), M13, M14, M15, M16, M17, M18, M19, M20, M21, M22, then the analyzer. About 42 weeks to release 1.0, then about 12 weeks for the analyzer. There is no real parallelism for one person, so the POC and the other tracks run one after another. Do not reduce any estimate until the findings review (step 2.6).

Why CLI-first works: the CLI depends only on the library interface, so it is built and tested against the fake library from M3. The price is integration debt: real behavior shows up at M18. That is why integration has its own milestones and review windows for interface fixes.

**Plan T: three people.** Release 1.0 in about 26 weeks, because the critical path is the core.

| Weeks (approx.) | Track A (core) | Track B (CLI, library, audit) | Track C (API, store, infrastructure) |
|---|---|---|---|
| 0 to 1 | M0 (machine, AppArmor, cgroups) | M0 (documentation baseline) | M0 (repository, CI) |
| 1 to 4 | M1 together (core contract, library API, hypotheses first) | M1 together | M1 together |
| 4 to 9.5 | M2: POC stages P1 to P5, then the interface review | M3 CLI, then library non-core steps (M15) | M13 API against fakes, then M16 jobs-store |
| 9.5 to 11 | M4 skeleton, M5 start | Library core-facing steps (15.5 to 15.9), M17 audit | M14 API operations, CI and packaging files |
| 11 to 17 | M5 to M10 (with a fourth person, split M6 to M9) | M17, M21, analyzer pure rules | SQLite store (19.2), Docker files |
| 17 to 19 | M11, M12 | analyzer | Docker and CI |
| 19 to 20 | M18 together | M18 together | M18 together |
| 20 to 25 | M19 rest, M20 rest, M22 | | |

## 1.5 Gates

| Gate | After | Meaning |
|---|---|---|
| G1 Provisional interface freeze | M1 | Every interface has a schema or trait, a fake, and tests; the hypotheses are listed; any track can start without asking another team a question; tag `interfaces-v1`. Changes are accepted only with POC evidence until GP |
| GP POC go/no-go and final interface freeze | M2 | The POC demo passes on a clean login, every high risk is retired or has a plan, every hypothesis has a verdict, the evidence-backed changes are applied, and the decision is recorded; tag `interfaces-v1.1` |
| G2 Core freeze | M11 | The core is feature-complete and fail-closed; tag `core-v1` |
| G3 Release 0.1 | M18 | `sandrunner run` works end to end with isolation |
| G4 Release 0.5 | M19 and M20 | The service works end to end, in Docker, with CI |
| G5 Release 1.0 | M22 | Everything claimed is written down and linked to a test |

## 1.6 Rules for parallel work

1. **Build against interfaces and fakes**, never against another track's unfinished code.
2. **Every real implementation passes the conformance suite of its interface** before integration. Fakes are development doubles and never ship in release builds; a test checks this (D91).
3. **Change process for interfaces.** After G1, a change needs: a proposal with the reason, an update to `contracts/` and the fixtures, an update to the fakes and the conformance or golden tests, a `DEC` entry, and a version bump if a wire format changes.
4. **Evidence rule.** Until GP, a change to the core contract needs POC evidence: a failing scenario or a measured fact. Changes based only on opinion wait for a later review window.
5. **Review windows.** Interface changes are collected and applied at fixed points: after the POC (GP, `interfaces-v1.1`), after local integration (M18, `v1.2`), and after service integration (M19, `v1.3`). Outside these windows only fixes for blocking defects are accepted.
6. **One owner per shared file.** `contracts/` and `sandrunner-types` change only through small, reviewed pull requests.
7. **Core parallelism.** The step table in `core §2.4` is the skeleton: M4 and M5 create a function stub for every step, so M6 to M9 fill in different functions. The shim and launcher entry points are the conflict hotspots, so keep changes there small.
8. **POC code never ships.** It lives in `poc/` and is replaced by product code written against the contracts. Only the promoted assets of step 2.8 move into the product tree (D93).
9. **Keep the escape suite growing** with every isolation feature.
10. **Scope creep goes to the stretch list** (see the practices at the end).

---

# Milestone 0: Foundations (1 week)

**Goal.** An Ubuntu 24.04 development machine you can safely experiment on, a repository with checks, and the documentation in place.

Steps 0.3 and 0.4 are all that M1 needs, so the machine-specific steps 0.5 to 0.9 can continue alongside it. The POC (M2) needs steps 0.1 to 0.3 for its first stage and steps 0.6 and 0.7 from its second stage on.

**0.1 Prepare the development machine.**
- What: Check `uname -r` (Ubuntu 24.04 normally ships a 6.8-series kernel) and `stat -fc %T /sys/fs/cgroup` (it should print `cgroup2fs`). Install the tools: a C++ compiler and CMake, `clang-format`, `clang-tidy`, `libseccomp-dev`, `pkg-config`, `strace`, `busybox-static`, `bubblewrap` (for the comparison in step 11.4), Docker, a JSON Schema validator for the command line (for example `check-jsonschema` through `pipx`), and a Rust toolchain through `rustup`. Package names are my best recollection, so check them with `apt search`. Never run sandrunner tests as root.
- Done when: `uname -r`, the cgroup check, and `docker run --rm hello-world` all work.
- Docs: README (Requirements, Development setup); `core §1.4`, `core §3.4`; D85, D87.

**0.2 Read the primitives.**
- What: Read the manual pages for namespaces, user namespaces, mount namespaces, cgroups, seccomp, capabilities, `clone3`, `pidfd_open`, `pivot_root`, and `prctl`, plus Ubuntu's documentation on the AppArmor restriction of unprivileged user namespaces. Skim the sources of isolate, nsjail, and bubblewrap. Write a one-page note per primitive.
- Done when: You can explain without notes why the parent writes `uid_map`, why mounts must be made private first, why tmpfs counts toward a memory cgroup, and why Ubuntu 24.04 restricts user namespaces by default.
- Docs: `core §2.6`, `core §2.7`, `core §2.8`; notes go into `DESIGN`.

**0.3 Create the repository skeleton and tooling.**
- What: Use the layout from the README: a CMake project for the core, a Cargo workspace with empty crates for each Rust domain, the `contracts/`, `poc/`, `packaging/`, and `scripts/` directories, formatter and linter settings (`rustfmt`, `clippy`, `clang-format`, `clang-tidy`), and a lint-only CI workflow on `ubuntu-24.04`.
- Done when: CI is green on the empty skeleton.
- Docs: README (Repository layout, Continuous integration); `core §3.1`.

**0.4 Commit the documentation baseline.**
- What: Save the seven domain requirement texts as `docs/domains/*.md`. Create `GLOSSARY`, `DEC` (a table of D1 to D96 with status), `INTERFACES` (empty), `CONTRACT` (empty), and an empty `TRACE` with columns for requirement ID, test, and milestone.
- Done when: Every decision and every requirement ID is findable in the repository.
- Docs: all domain documents; README (Documentation).

**0.5 Write the shell probe.**
- What: `scripts/probe.sh` reports kernel version, cgroup v2, available controllers, `user.max_user_namespaces`, `kernel.unprivileged_userns_clone`, `kernel.apparmor_restrict_unprivileged_userns`, seccomp support, and the delegated cgroup path. It is a prototype of the core's `probe`.
- Done when: It correctly describes this machine and says what is missing, including the AppArmor restriction.
- Docs: `core §2.5`; D32.

**0.6 Allow user namespaces for the core.**
- What: Ubuntu 24.04 sets `kernel.apparmor_restrict_unprivileged_userns=1`, so a program without a suitable AppArmor profile gets a restricted user namespace and the core cannot work. Write `packaging/apparmor/sandrunner-core`, a profile for the installed binary path that grants `userns`, and load it with `apparmor_parser -r`. Add `scripts/dev-install-core.sh`, which copies a built core to the fixed path the profile covers; the POC core and later the product core are installed at that same path. Always run that installed copy. Disabling the sysctl system-wide is acceptable only for a quick experiment, because it weakens every program. Check Ubuntu's documentation for the exact profile syntax on your AppArmor version.
- Done when: Your own small test creates a user namespace, mounts a tmpfs, and exits cleanly with the profile loaded, and fails with the restriction on and no profile.
- Docs: README (Ubuntu 24.04 and user namespaces); `core §2.4`, `core §2.5`; D32, D88.

**0.7 Create the development cgroup scope.**
- What: Work inside a delegated user scope with outer limits, so a runaway test cannot take down your session: `systemd-run --user --scope -p Delegate=yes -p MemoryMax=4G -p MemorySwapMax=0 -p TasksMax=2000 bash`. Inside it, check that `memory`, `pids`, and `cpu` appear in `cgroup.controllers`; if `cpu` is missing, delegate it with a systemd drop-in for your user manager and log in again. The core's `cgroup_base` must hold no processes, so `scripts/dev-cgroup.sh` moves the test runner into a child group and leaves the parent for job cgroups.
- Done when: A directory can be created and removed under the base you will pass as `cgroup_base`, and `memory pids cpu` are enabled in its `cgroup.subtree_control`.
- Docs: `core §2.7`; `OPS`; D35, D88.

**0.8 Experiment by hand.**
- What: Run `unshare --user --map-root-user --pid --fork --mount-proc`, try `bwrap` (it may need its own AppArmor allowance on 24.04), and set limits with the scope from step 0.7. Inspect `/proc/self/uid_map`, `/proc/self/status`, `/proc/self/cgroup`, and `capsh --print`.
- Done when: You have reproduced by hand a process that is PID 1, a process with no network, and a cgroup limit killing a memory hog, all inside the outer caps of step 0.7.
- Docs: `core §2.6`, `core §2.7`.

**0.9 Draft the threat model.**
- What: Write assets, attackers (malicious, curious, and noisy submitters), trust boundaries, and the out-of-scope list. Include the security properties G1 to G9 of the core, each marked "test: to do". State the platform scope (D85 to D87).
- Done when: `THREAT` v0 exists.
- Docs: `core §1.5`; README (Security model); `LIMITS`.

**Safe-working habits for the whole project.**

| Habit | Why |
|---|---|
| Always run tests inside the scope from step 0.7 | The outer caps stop a runaway test even if the core's own limits fail |
| Keep early test programs harmless until the POC stage P3 shows the limits working | Hostile attackers (fork bomb, memory hog) wait until the cgroup limits are proven |
| Commit before running a new hostile case | A hung session costs a restart, not lost work |
| Mounts need no cleanup | They live in the sandbox's own namespace and disappear with it |
| Keep a cleanup script for leftover `sandrunner-*` cgroup directories | Early bugs can leave them behind |

---

# Milestone 1: Interfaces for every domain (3 weeks)

**Goal.** Define, document, and test every interface between domains before anything is built, so each track can work independently against fakes and the POC has a written contract to test. Each interface is specified precisely enough that an implementation can proceed. The contracts are provisional until the POC review window (rule 4 in 1.6), so this milestone also records what is still a guess.

**Depends on:** M0 (steps 0.3 and 0.4). **Parallel with:** M0 steps 0.5 to 0.9. Inside the milestone, steps 1.4 to 1.10 are independent of each other once step 1.3 exists, so a team can split them.

**What is produced per interface:**

| Interface | Between | Machine-readable artifact in `contracts/` | Fake or stub | Tests every implementation must pass |
|---|---|---|---|---|
| Policy and result | library and core | `policy.schema.json`, `result.schema.json`, `probe.schema.json`, exit-code table | `stub-core` script returning canned results per policy fixture | A fixture per rejection, a result fixture per verdict |
| Library API | CLI, API, analyze and library | `INTERFACES` plus the `SandrunnerApi` trait | `FakeSandrunner` with scripted outcomes | `library_conformance` suite |
| Store | API and jobs-store | The `JobStore` trait and the shared transition table | `FakeStore`, a naive in-memory store | `store_conformance` suite |
| Audit | library and audit | `audit-record.schema.json`, the `AuditSink` trait, hash vectors | `MemorySink`, `FailingSink` | Schema snapshot, hash vectors, size proof |
| HTTP | clients and API | `openapi.yaml`, the error code table | Golden request and response pairs | Routes match the OpenAPI file |
| CLI | users and scripts and CLI | Command tree, `--json` schema, exit-code table | none | Help and output snapshots per verdict |
| Analysis | library, API, CLI and analyze | `finding.schema.json`, `report.schema.json`, `inspector-report.schema.json`, the `Analyzer` trait | `FakeAnalyzer`, fixture reports | Fixtures per finding family |
| AI worker | analyze and worker | `assessment.schema.json`, the JSON-lines protocol | A mock-model worker | Protocol tests |
| Configuration | operators and services | `profile.schema.json`, `service-config.schema.json`, examples | none | Examples validate in CI |

**1.1 Set the rules for contracts.**
- What: Create `contracts/` with JSON Schema for JSON formats, OpenAPI 3 for HTTP, and JSON Schema applied to parsed TOML for configuration. Every format carries a version field. A CI job validates every fixture and example against its schema. Write the change process, the evidence rule, and the review windows of 1.6 into `CONTRACT`, and mark every contract "provisional until GP". Other schemas reference the core's result schema by `$ref`, never by copying its fields.
- Done when: CI validates the fixtures and fails on a deliberately bad one.
- Docs: D90, D91, D95, D96; `CONTRACT`.

**1.2 List the interface hypotheses.**
- What: Write down the parts of the contracts that are guesses today, each with the POC stage that will test it. Add them as a table in `CONTRACT`, and use them as the POC's checklist.

| H | Hypothesis | Where in the contract | Tested in |
|---|---|---|---|
| H1 | The policy over fd 4 and the result over fd 3 can be mapped from a Rust parent without leaking descriptors | Descriptor table | P1 |
| H2 | The policy fields are sufficient to build the sandbox (`rootfs`, `scratch_dir`, `cgroup_base`, limits, seccomp allowlist, output paths), with no extra input | Policy schema | P2 to P4 |
| H3 | The result schema can be filled from what the shim and cgroups can really measure (`time_ms` from `STARTED`, nullable `peak_mem_kb`, signal names) | Result schema | P3 |
| H4 | The exit codes 0, 70, 71, 72 and the errno-to-72 table separate bad input, failed setup, and unsupported environment in practice (AppArmor, missing cgroup base) | Exit codes, errno table | P2, P3 |
| H5 | The verdict set and its precedence are enough for the demo scenarios (`timeout` against `memory_limit` against `policy_violation`) | Verdict table | P3, P4 |
| H6 | The sandbox file layout (`/work`, `/tmp`, `/proc`, `/dev`, `/etc`) is enough for busybox and a static C program | Filesystem table | P2, P4 |
| H7 | The time rules (wall time from the moment `execve` succeeds) can be implemented | Time rules | P3 |
| H8 | The report-pipe protocol between shim and launcher is workable (internal to the core, but part of its design) | Core design | P2 |

- Done when: Every hypothesis has an owner stage and an expected observation.
- Docs: `CONTRACT`; `core §2.1` to `core §2.14`; D95.

**1.3 Define the core contract.**
- What: Write the policy schema (all fields and rejection cases), the result schema (including `samples` and `notes`), the probe report schema, the exit codes (0, 70, 71, 72, 73), and the descriptor table (fd 3 result, fd 4 policy), all from `core §2`. Create a valid and an invalid policy fixture for every rejection in `core §2.3`, a result fixture for every verdict, and `tests/stub-core`, a script that answers each policy fixture with the matching result.
- Done when: Every fixture validates and the stub core answers all of them.
- Docs: `core §2.1` to `core §2.3`, `core §2.13`, `core §2.14`; `lib §2.5`, `lib §2.7`, `lib §2.10`; D29, D61.

**1.4 Define the library API.**
- What: Write the library section of `INTERFACES` and the `SandrunnerApi` trait with its types: `RunRequest`, `RunOutcome`, `RunError`, `Phase`, the probe, sweep, and recovery results, `AuditStatus`, profile summaries, plus `record_unrun`, `record_event`, and the analysis entry points. Build `FakeSandrunner` with scripted scenarios: every verdict, setup failure, unsupported environment, cancellation, phase events, and slow runs. It writes real temporary output files, so the CLI's reading path is real. Write the `library_conformance` suite from `lib §2`; the fake passes it now, and the real library must pass it later.
- Done when: The CLI and API crates compile against the trait and run against the fake.
- Docs: `lib §2.1`, `lib §2.2`, `lib §2.12`, `lib §2.14`, `lib §3.2`; D16, D17, D19, D89.

**1.5 Define the store interface.**
- What: The `JobStore` trait with typed errors, the shared transition table, `FakeStore`, and the `store_conformance` suite covering every operation in `store §2.3`.
- Done when: `FakeStore` passes the suite's basic cases; the suite's race and capacity cases are written and marked for the real store.
- Docs: `store §2.2`, `store §2.3`, `store §3.2`; JS-T1 to JS-T7; D36, D38.

**1.6 Define the audit interface.**
- What: The record schemas, the `argv_hash` and `policy_hash` functions with published test vectors, the `AuditSink` trait, `MemorySink` and `FailingSink`, a snapshot test that blocks silent schema changes, and a worst-case size test for the 8 KiB limit.
- Done when: The vectors and the size proof pass.
- Docs: `audit §2.1` to `audit §2.3`, `audit §3.2`, `audit §3.5`; AUD-T13 to AUD-T16; D46, D49, D56.

**1.7 Define the HTTP interface.**
- What: `openapi.yaml` with every endpoint (the analysis endpoints marked not yet implemented), the unified error body and code table, and golden example requests and responses.
- Done when: The OpenAPI file validates and the examples match it.
- Docs: `api §2.1` to `api §2.10`; D8, D10, D14.

**1.8 Define the CLI interface.**
- What: The command tree, flags, exit-code table, the `--json` output schema, and snapshot tests of `--help` and of the output for each verdict.
- Done when: The snapshots exist and the output schema validates the golden outputs.
- Docs: `cli §2.1` to `cli §2.10`; D1 to D7.

**1.9 Define the analysis interfaces.**
- What: The finding, report, inspector report, and assessment schemas; the `Analyzer` trait; the AI worker protocol; `FakeAnalyzer`; and a fixture per finding family.
- Done when: Every schema has fixtures and the fake analyzer returns them.
- Docs: `analyze §2.1`, `analyze §2.17`, `analyze §3.1`, `analyze §3.4`; D57 to D79.

**1.10 Define the configuration schemas.**
- What: Schemas and examples for profiles, the service configuration, and the CLI configuration.
- Done when: The examples validate in CI.
- Docs: `lib §2.3`, `lib §2.16`; `api §2.12`; `cli §2.4`.

**1.11 Consistency pass #1.**
- What: Resolve every contradiction between the domain documents, with the new contracts as the arbiter. Record D89 to D96 and update `DEC`.
- Done when: No open contradictions.
- Docs: `DEC`; all domain documents.

**1.12 Gate G1 (provisional freeze).**
- What: Check that every interface has a schema or trait, a fake, and tests; that the hypotheses are listed; that CI validation is green; and that each non-core track can start without asking another team anything. Tag `interfaces-v1`.
- Done when: The checklist is complete and the tag exists.
- Docs: `CONTRACT`, `IFACE`.

---

# Milestone 2: Proof of concept (5.5 weeks)

**Goal.** Show that the whole idea works with the smallest possible end-to-end slice: a minimal CLI starts a minimal core through a subset of the real contract, the core runs a program in a closed, limited, filtered environment, and the output comes back. The POC retires technical risk and tests the hypotheses H1 to H8. It is a spike, not a product. It ends with the interface review that produces the final freeze.

**Depends on:** M1 (G1); M0 steps 0.1 to 0.3 for stage P1; steps 0.6 and 0.7 for stage P2 onward. **Parallel with:** M3, M13 to M17 (the parts that do not depend on the core contract), analyzer pure rules, and the AI worker skeleton.

## 2.0 What the POC proves

| # | Risk or assumption | Retired by |
|---|---|---|
| R1 | Ubuntu 24.04's AppArmor restriction can be handled with a profile for the core | P2 |
| R2 | Mounts, `pivot_root`, and a fresh `/proc` work inside an unprivileged user namespace | P2 |
| R3 | An unprivileged process can create a cgroup under a delegated base and set limits | P3 |
| R4 | A child can be placed into its cgroup before it runs user code | P3 |
| R5 | A seccomp allowlist small enough to review still runs busybox and a static C program | P4 |
| R6 | A timeout can kill a whole job reliably (`cgroup.kill`, pidfd) | P3 |
| R7 | Output can be captured and returned (the pipe-deadlock risk is retired later, in the product) | P1 |
| R8 | The process boundary between a Rust CLI and a C++ core with private policy and result channels works | P1 |
| R9 | The toolchain (CMake and Cargo together, CI on `ubuntu-24.04`) is sound | P1 |
| H1 to H8 | The interface hypotheses from step 1.2 | See that table |

## 2.0a What is in and out

| In scope | Out of scope |
|---|---|
| A minimal CLI (Rust) that builds a policy conforming to the real policy schema (subset of fields), sends it over fd 4, reads the result on fd 3, prints the output and a verdict line | The library, profiles, audit, store, API, analyzer |
| A minimal core (C++) running `sandrunner-core run --policy-fd 4 --result-fd 3`: namespaces, id maps, pivot root onto a busybox tree, tmpfs work directory, `/proc`, dropped privileges, rlimits, memory and process limits, wall timeout, a seccomp allowlist taken from the policy, a schema-conforming result | Failure injection, full fail-closed behavior, probe, input files, stdin, output caps, `outputs_dir`, samples and notes, loopback, degraded mode, root mode, full policy validation |
| A demo script with eleven scenarios that validates every policy and result against the schemas | The escape suite (the POC attackers become its seed) |

## 2.0b The POC contract (a subset of the real one)

| Item | Definition |
|---|---|
| Core command | `sandrunner-core run --policy-fd 4 --result-fd 3`, as in the contract |
| Policy | A JSON object that validates against `policy.schema.json`. The POC fills the fields it uses: `schema`, `job_id`, `rootfs`, `argv`, `env`, `cwd`, limits for time, memory, and pids, `network`, `seccomp` (default and allowlist), `scratch_dir`, `stdout_path`, `stderr_path`, `cgroup_base`, and the other required fields with neutral values. The POC core reads the required fields, ignores those it does not implement, and rejects unknown fields |
| Result | One JSON object on fd 3 that validates against `result.schema.json`. Fields the POC cannot measure are present as null or false as the schema allows |
| Output | The core writes `stdout` and `stderr` into the files named in the policy; the CLI prints them |
| Verdicts used | `ok`, `runtime_error`, `timeout`, `memory_limit`, `policy_violation`, `internal_error` |
| Exit codes used | 0 result produced, 70 setup failed, 72 environment unsupported (and 71 for a policy that is missing a field, if cheap) |
| CLI | `sandrunner run [--time MS] [--mem BYTES] [--pids N] -- prog args`, plain numbers instead of units; prints program output, then `verdict: <status> (<time_ms> ms)`; exits 0 for `ok`, 1 for other verdicts, 4 for internal errors |
| Descriptor mapping | The CLI creates the pipes and maps fds 3 and 4 in the child, as the product library will. The spike code may use `unsafe` freely |

## 2.0c Demo scenarios

| # | Scenario | Expected outcome | Needs stage |
|---|---|---|---|
| 1 | `echo hello` | Output `hello`, verdict `ok` | P1 |
| 2 | `id`, `hostname`, `ls /` | uid and gid 1000, hostname `sandbox`, only expected directories | P2 |
| 3 | `cat /etc/shadow` | Fails (file does not exist) | P2 |
| 4 | Show network interfaces | None, or only a down `lo` | P2 |
| 5 | `ps` | The shell is PID 1 or 2 and no host processes appear | P2 |
| 6 | Infinite loop with `--time 2000` | Verdict `timeout` after about 2 s | P3 |
| 7 | Memory hog with `--mem 64M` | Verdict `memory_limit` | P3 |
| 8 | Fork bomb with `--pids 32` | Contained: stops at the limit | P3 |
| 9 | A program calling `ptrace` | Verdict `policy_violation` | P4 |
| 10 | `exit 3` | Verdict `runtime_error`, exit code 3 in the result | P1 |
| 11 | Write under `/usr` | Fails with a read-only error | P2 |

Every scenario also checks that the policy sent and the result received validate against their schemas.

## 2.0d Known shortcuts

These are acceptable in the POC and must not carry over.

| Shortcut | What the product does instead |
|---|---|
| Output goes to files, which avoids pipe deadlocks | Pipes read in one event loop with caps (M10) |
| The mount list is built in, driven by `rootfs` | Mounts come from the policy fields exactly as specified (M6) |
| Policy validated only for the fields the POC uses | Strict validation with exit 71 (M4) |
| Not every step fails closed | Failure injection proves it (M11) |
| The child is placed in the cgroup by writing `cgroup.procs` | `CLONE_INTO_CGROUP` with a fallback (M9) |
| CLI numbers are plain integers | Units such as `2s` and `128M` (M3) |
| The CLI builds the policy by hand | The library builds it from profiles (M15) |
| Safety depends on the outer cgroup scope | The core's own limits are proven |

## 2.0e Parallelism inside the POC

| After | Independent work |
|---|---|
| P1 (both sides together) | P2 (core spike: namespaces, root) |
| P2 | P3 (limits and supervision) and P4 (seccomp) are independent and can run in parallel |
| any time | Rootfs scripts, attacker programs, the demo script, strace curation, and CLI polish (output formatting, exit codes) |

With one person the order is P1, P2, P3, P4, P5, then the review. Check progress at the end of week 3. If P2 is not finished, shrink the optional parts of P4 (the Python attempt) and the polish. Never drop what retires R1 to R3.

## Steps

**2.1 Fix the POC scope against the contract.**
- What: Write `poc/POC.md` with 2.0 to 2.0e: scope, the contract subset, scenarios, shortcuts, and safety rules. Create the directories `poc/cli`, `poc/core`, `poc/attackers`, and `poc/rootfs`. Copy the hypotheses table from `CONTRACT` and add a column for observed results.
- Done when: The document is reviewed and the scenario list is agreed.
- Docs: `CONTRACT`; `core §2.1` (a subset), `cli §2.1` (a subset); D93, D94.

**2.2 Stage P1: walking skeleton (0.5 week).**
- What: A Rust CLI in `poc/cli` (standard library, `clap` optional) parses the arguments, builds the policy, creates the pipes, maps fds 3 and 4 into the core process, writes the policy, reads the result, prints the program's output files and the verdict line, and exits with the right code. A C++ core in `poc/core` reads the policy from fd 4, runs the program with fork, exec, and wait, writes the output files, and emits a schema-conforming result on fd 3. No isolation yet. The demo validates the policy and result against the schemas. CI builds both.
- Done when: Scenarios 1 and 10 pass, the schema checks pass, and CI is green.
- Docs: `core §2.1`, `core §2.14`; `cli §2.8`, `cli §2.10`. Retires R7 (partly), R8, R9; tests H1.

**2.3 Stage P2: closed room (1.5 weeks).**
- What: In the core: create the user, PID, mount, network, IPC, and UTS namespaces; write id maps (`setgroups` deny, then `gid_map`, then `uid_map`) mapping uid and gid 1000; synchronize with a sync pipe; make mounts private; build the new root under `scratch_dir` on a tmpfs with a read-only bind of the busybox tree from `rootfs/build-busybox.sh`, a size-limited `/work`, a fresh `/proc`, a minimal `/dev`, and a small generated `/etc`; set the hostname; `pivot_root`; set `no_new_privs`; drop all capabilities in the target; exec. Add a first version of the shim and its report pipe (H8). Install the POC core at the path covered by the AppArmor profile (step 0.6).
- Done when: Scenarios 2, 3, 4, 5, and 11 pass, `/proc/self/status` shows zero capabilities, and the same binary run from an uncovered path fails with exit 72 and a clear AppArmor message.
- Docs: `core §2.6`, `core §2.8`, `core §2.9`; D32, D88. Retires R1, R2; tests H2, H4, H6, H8.

**2.4 Stage P3: limits and supervision (1.5 weeks).**
- What: Apply rlimits (CPU, file size, open files, core 0). Create `sandrunner-<id>` under the policy's `cgroup_base` with `memory.max`, `memory.swap.max=0`, `memory.oom.group=1`, and `pids.max`, and place the child by writing `cgroup.procs` while it waits on the sync pipe. Enforce the wall timeout (counted from `STARTED`) with a poll on the pidfd and a timer, and kill the job with `cgroup.kill`. Read `memory.events` and, if present, `memory.peak`. Classify `ok`, `runtime_error`, `timeout`, and `memory_limit`. Remove the cgroup on every exit path. Run a harmless test first, then the hostile attackers from `poc/attackers`, always inside the outer scope.
- Done when: Scenarios 6, 7, and 8 pass, results validate, and after 50 runs no `sandrunner-*` directory is left.
- Docs: `core §2.7`, `core §2.12`, `core §2.13`; D26, D28. Retires R3, R4, R6; tests H3, H4, H5, H7.

**2.5 Stage P4: syscall allowlist (1 week).**
- What: Build a libseccomp filter from the policy's `seccomp.allow` list, with the default action `kill_process` and an architecture check, installed immediately before exec. Report a death by `SIGSYS` as `policy_violation`. Curate the list for busybox with `strace -f -c`, then try a static C program, and as a time-boxed stretch a Python hello-world. Keep the list and the reasoning for each entry.
- Done when: Scenario 9 passes, a `mount` attempt and a `socket` attempt also give `policy_violation`, and the busybox scenarios still pass.
- Docs: `core §2.10`; D24, D25. Retires R5; tests H2, H5, H6.

**2.6 Stage P5: demo and findings (0.5 week).**
- What: `poc/demo.sh` runs all eleven scenarios, validates every policy and result against the schemas, and prints a pass or fail table with the program output; record one session. Write `poc/FINDINGS.md`: what worked, what surprised us, measured numbers (setup time, memory of the core), risks retired and remaining, a verdict for each hypothesis (confirmed, change needed with a concrete proposal, or not tested), reusable assets, estimate corrections, kernel and AppArmor facts, and errno surprises.
- Done when: The demo passes on a clean login inside the scope and the findings are reviewed.
- Docs: `FINDINGS`; seeds for `DESIGN`, `LIMITS`, and `THREAT`.

**2.7 Interface review window.**
- What: For every hypothesis marked "change needed", write a change proposal backed by the evidence in `FINDINGS` (rule 4 of 1.6). Apply accepted changes: update `contracts/` and the fixtures, the stub core, the fakes, and the conformance and golden tests; update `CONTRACT`, `IFACE`, the domain documents, and `DEC`. Notify the tracks that started after G1 with a short change note; because they reference the result schema by `$ref`, the expected rework is small. Tag `interfaces-v1.1`.
- Done when: Every hypothesis has a recorded verdict, accepted changes are applied, and CI validation is green.
- Docs: `CONTRACT`; rules 3 to 5 in 1.6; D95.

**2.8 Promote reusable assets and decide (gate GP).**
- What: Move the reusable pieces into the product tree: `rootfs/build-busybox.sh`, the attacker programs into `tests/escape/attackers/`, the cgroup and install scripts, the curated syscall list and strace output into `DESIGN`, and the AppArmor profile. Tag `poc-final`, then archive or delete the rest of `poc/` (D93). Decide go or no-go from the findings and record the decision in `DEC`.
- Done when: The assets are promoted, the tags exist, and the decision is recorded.
- Docs: `DEC`; README (Repository layout).

**Gate GP.** The demo passes on a clean login, every high risk (R1 to R3) is retired, every hypothesis has a verdict, the accepted interface changes are applied (`interfaces-v1.1`), and the decision is recorded. This is the final freeze before the core product starts.

---

# Milestone 3: CLI against the fake library (1.5 weeks)

**Goal.** The product command line works completely against the fake library.

**Depends on:** M1 (G1). **Parallel with:** M2 and M4 to M17.

The CLI is delivered in slices: this milestone covers `run`, `profiles`, `probe`, and `version`. The `job` commands arrive in M19, the `audit` commands in M21, and the `analyze` commands in M23 and after. The POC CLI is not reused; this one is written against the contracts. If the POC review changes the result schema while this milestone is running, the CLI follows the `$ref` and only its snapshots need updating.

**3.1 Create the CLI skeleton.**
- What: Commands, configuration precedence (flag, environment, file, default), unit parsing with property tests, and a `fake` cargo feature that links `FakeSandrunner` and reads its scripted outcomes from a file. A test confirms that release builds do not contain the feature.
- Done when: Bad units, repeated flags, and missing programs give a one-line error and exit 2.
- Docs: `cli §2.1` to `cli §2.4`; CLI-T1 to CLI-T4, CLI-T20 to CLI-T22; D1, D2, D91.

**3.2 Handle input.**
- What: The stdin rules (pipe, file, terminal), `--file` rules, byte caps, and no-follow opens.
- Done when: A terminal stdin run does not block and oversized input exits 2.
- Docs: `cli §2.5`, `cli §2.6`; CLI-T5 to CLI-T7.

**3.3 Run and render.**
- What: Call the fake library; render human, JSON, and quiet modes; filter terminal escape sequences; report clamps, degraded runs, and audit failures; map outcomes to exit codes.
- Done when: A scripted outcome for every verdict produces the right output and exit code, and fake program output that looks like result JSON does not change the result.
- Docs: `cli §2.8` to `cli §2.10`; CLI-T8 to CLI-T12, CLI-T17 to CLI-T19.

**3.4 Handle signals.**
- What: Three-press `Ctrl+C` and `SIGPIPE` handling, tested with a slow fake run.
- Done when: Three presses end the CLI and the fake receives the cancellation.
- Docs: `cli §2.11`; CLI-T13 to CLI-T16; D5.

**3.5 Add the small commands.**
- What: `profiles list`, `profiles show`, `probe`, and `version`.
- Done when: Each prints the documented content from the fake.
- Docs: `cli §2.7`.

**3.6 Test.**
- What: Snapshot tests of help and output, a binary-level test for every exit code, and signal tests.
- Done when: All pass in CI.
- Docs: `cli §3.11`.

---

# Core track: Milestones 4 to 11

**Goal of the track.** The sandbox core, rebuilt properly and proven step by step. The POC's lessons are inputs, but this code is written fresh against the final contracts. Milestone 4 is sequential; milestones 6 to 9 are independent of each other after milestone 5.

## Milestone 4: Core skeleton (1 week)

**Depends on:** M2 (GP). **Parallel with:** M3, M13 to M17.

**4.1 Build the core skeleton.**
- What: In the product `core/` directory, argument parsing (`run --policy-file --result-file`, `--policy-fd`, `--result-fd`, `--version`), a policy parser and validator that rejects everything in `core §2.3` with exit 71 using the fixtures from `interfaces-v1.1`, `expected`-style syscall wrappers, the result emitter, and a function stub for every step of `core §2.4` so later milestones fill in different functions.
- Done when: Every fixture gives the expected exit code; `--version` prints version and schema.
- Docs: `core §2.1` to `core §2.4`; CORE-T1, CORE-T2, CORE-T28 to CORE-T30; `core §3.2`.

**4.2 Add a development-only direct run.**
- What: Behind the CMake option for test hooks, a flag that runs the program with plain fork, exec, and wait. A test confirms the production binary rejects it.
- Done when: `/bin/true` produces a valid result JSON.
- Docs: `core §2.18`; README (Testing).

**4.3 Add the failure-injection hook.**
- What: `SANDRUNNER_FAIL_AT=<step>` with every step name registered. Steps not yet implemented are skipped.
- Done when: Failing a named step gives exit 70 and a valid `internal_error` result.
- Docs: `core §2.4`, `core §2.18`.

**4.4 Add unit tests and a fuzz target.**
- What: Tests for every rejection, a libFuzzer target for the policy parser, and a CI `unit` job.
- Done when: Five minutes of fuzzing finds nothing.
- Docs: `core §3.11`; CORE-T30.

## Milestone 5: Namespaces and identity (1.5 weeks)

**Depends on:** M4, M0 steps 0.6 and 0.7. **Parallel with:** M3, M13 to M17.

**5.1 Create the namespaces.**
- What: `clone3` with the user, PID, mount, network, IPC, and UTS flags plus a pidfd; fall back to `clone` on `ENOSYS`. The child waits on a sync pipe. Run the installed core copy covered by the AppArmor profile.
- Done when: A test program inside prints `getpid()` as 1.
- Docs: `core §2.6`, `core §2.4` (steps 4 and 5), `core §3.4`.

**5.2 Write id maps and synchronize.**
- What: `setgroups` as `deny`, then `gid_map`, then `uid_map`; a go or abort byte; `PR_SET_PDEATHSIG` in the launcher and the shim; a single-threaded launcher.
- Done when: `id` inside shows uid 1000 and gid 1000, and killing the launcher kills everything inside.
- Docs: `core §2.6`; CORE-T5, CORE-T6, CORE-T7.

**5.3 Build the shim and the report channel.**
- What: PID 1 forks the target, reaps children, and reports `STARTED`, `SETUP_ERROR`, `EXEC_FAILED`, `EXITED`, or `SIGNALED` plus resource usage through the report pipe. When it exits, the kernel removes any orphans.
- Done when: The launcher recovers an exit code and a killing signal, and a double-forking daemon does not survive.
- Docs: `core §1.7`, `core §2.12`; CORE-T8 to CORE-T11; D27.

**5.4 Set hostname and network.**
- What: Hostname `sandbox`, an empty network namespace, and an optional loopback interface.
- Done when: The program sees no interfaces, or only `lo` with the option on.
- Docs: `core §2.6`.

**5.5 Map errors and check the environment.**
- What: The errno to exit-72 table (including the AppArmor case at the first mount), the quick `env_check`, and the root-mode rule (`--allow-root`, maps to 65534). Test the AppArmor case by running a copy of the core from a path the profile does not cover.
- Done when: That copy exits 72 with a remedy that names the profile and the sysctl.
- Docs: `core §2.4`, `core §2.19`; D32, D33, D88.

**5.6 Add the integration harness.**
- What: `tests/core/` runs the core with policy fixtures and a small static test program, and a CI integration job that loads the AppArmor profile or skips with a visible reason.
- Done when: The tests pass locally and in CI.
- Docs: `core §3.11`.

## Milestone 6: Filesystem isolation (1.5 weeks)

**Depends on:** M5. **Parallel with:** M7, M8, M9.

**6.1 Use the minimal static root.**
- What: Take `rootfs/build-busybox.sh` from the promoted POC assets and add checks.
- Done when: A shell inside the sandbox can list files and run basic commands.
- Docs: `lib §2.3`; `OPS`.

**6.2 Make mounts private and build the new root.**
- What: First call `mount(NULL, "/", NULL, MS_REC|MS_PRIVATE, NULL)`, then a size-limited tmpfs on `scratch_dir` with the directory skeleton.
- Done when: No mount made inside appears on the host.
- Docs: `core §2.8` (rules 1 to 3); CORE-T24, CORE-T27.

**6.3 Add read-only binds.**
- What: Bind the rootfs and extra mounts read-only in two steps, carrying over locked flags. Open sources as `O_PATH` descriptors and bind through the descriptor.
- Done when: Writing under `/usr` returns `EROFS`, and a swapped source path cannot redirect a bind.
- Docs: `core §2.8` (rules 2 and 4); CORE-T12, CORE-T25.

**6.4 Add `/work`, `/tmp`, `/out`, and input copying.**
- What: tmpfs mounts with explicit size and inode limits; copy `inputs_dir` into `/work` using directory descriptors, regular files only.
- Done when: A symlink or special file in the inputs is refused, and filling `/work` stops at the limit.
- Docs: `core §2.8`; CORE-T13, CORE-T15.

**6.5 Add `/proc`, `/dev`, `/etc`, and masks.**
- What: A fresh procfs with the masked and read-only paths, a minimal `/dev`, generated `/etc` files, and the best-effort namespace-limit hardening.
- Done when: `/etc/shadow` and `/sys` do not exist and `/proc/kcore` is masked.
- Docs: `core §2.8`, `core §2.4` (steps 14 to 19); CORE-T26.

**6.6 Switch roots.**
- What: `pivot_root`, detach and remove the old root, remount root read-only, `chdir /work`.
- Done when: Nothing from the host is reachable.
- Docs: `core §2.4` (step 20); CORE-T24.

**6.7 Test the filesystem.**
- What: Check the listing of `/`, writes outside tmpfs, `mountinfo`, and the disk and inode limits.
- Done when: All outcomes in `core §2.8` hold.
- Docs: `core §2.8`, `core §3.12`.

## Milestone 7: Privilege reduction (1 week)

**Depends on:** M5. **Parallel with:** M6, M8, M9.

**7.1 Prepare the target.**
- What: Stdio pipes as fds 0, 1, 2, a new session, `chdir /work`, and `close_range` for every other descriptor.
- Done when: `/proc/self/fd` lists only 0, 1, 2.
- Docs: `core §2.9`, `core §2.11`; CORE-T14.

**7.2 Apply resource limits.**
- What: The rlimit table (CPU, file size, open files, core 0, stack, memlock, msgqueue).
- Done when: Each limit is visible in `/proc/self/limits`.
- Docs: `core §2.9`.

**7.3 Drop privileges.**
- What: `no_new_privs`, the securebits, and clearing the bounding, ambient, and other capability sets; the shim drops its own capabilities and becomes non-dumpable.
- Done when: All capability fields are zero, a setuid binary does not elevate, and `/proc/1/exe` is unreadable.
- Docs: `core §2.9`.

**7.4 Test the restrictions.**
- What: Attacker programs try `mount`, `sethostname`, `chroot`, and setuid execution, which should fail even before seccomp exists.
- Done when: Every attempt is denied.
- Docs: `core §3.11`.

## Milestone 8: Seccomp (2 weeks)

**Depends on:** M5 (full effect with M7). **Parallel with:** M6, M7, M9.

**8.1 Build the filter from the policy.**
- What: libseccomp: an allowlist, `errno_syscalls`, argument rules, default `kill_process` (or `trap` for development), an architecture check, native architecture only. Start from the POC's version.
- Done when: A filter is generated from each test policy.
- Docs: `core §2.10`; CORE-T16, CORE-T17; D24, D25.

**8.2 Curate the base allowlist.**
- What: Extend the POC's curated list: run `strace -f -c` on busybox, a static C program, and Python. Build the list by hand and question every entry. Store fixtures in `tests/data/` and the reasoning in `DESIGN`.
- Done when: Hello-world programs run and every entry has a one-line justification.
- Docs: `core §2.10`; `DESIGN`.

**8.3 Add argument rules.**
- What: `clone` without any `CLONE_NEW*` flag, `clone3` returning `ENOSYS`, `socket` only for `AF_UNIX` when allowed, and allowlists for `ioctl`, `prctl`, and `personality`.
- Done when: Thread creation works, namespace creation is killed.
- Docs: `core §2.10`.

**8.4 Install order and `execve`.**
- What: Install the filter last, before `execve`. Report an exec failure through the close-on-exec pipe and search `PATH` from the policy environment only.
- Done when: A missing program yields `runtime_error` with "program not found in sandbox".
- Docs: `core §2.11`; CORE-T10; D25.

**8.5 Test every denial.**
- What: A C attacker calls each denied syscall; each ends with `SIGSYS`. Also test `int 0x80`, a syscall with the x32 bit, and a filter snapshot export.
- Done when: All denied calls are blocked and the snapshot test is in CI.
- Docs: `core §3.11`; CORE-T18, CORE-T19.

## Milestone 9: cgroups (1.5 weeks)

**Depends on:** M5, M0 step 0.7. **Parallel with:** M6, M7, M8.

**9.1 Use the cgroup base.**
- What: Accept `cgroup_base` from the policy and pass it the base prepared in step 0.7. The core never moves processes. A missing or non-delegated base gives exit 72 with a remedy. Draft the production systemd settings (`Delegate=yes`, `DelegateSubgroup=`) in `OPS`.
- Done when: The development base is accepted and a missing one fails with a clear message.
- Docs: `core §2.7`; D35, D88.

**9.2 Create the job cgroup.**
- What: `sandrunner-<job_id>` with `memory.max`, `memory.swap.max=0`, `memory.oom.group=1`, `pids.max`, `cpu.max`. Place the child with `CLONE_INTO_CGROUP`, or write `cgroup.procs` on the fallback path.
- Done when: The child is limited before it runs any user code.
- Docs: `core §2.7`; `core §2.6`.

**9.3 Read counters and clean up.**
- What: `memory.peak` (optional, D26), `memory.events`, `pids.events`, and `cpu.stat` with a baseline at `STARTED`. Kill with `cgroup.kill`, wait for `populated 0`, then `rmdir`.
- Done when: After 100 runs no `sandrunner-*` directory remains.
- Docs: `core §2.7`, `core §2.12`; D26.

**9.4 Add degraded mode.**
- What: Without a cgroup, run only if the policy allows, using `RLIMIT_AS` and a best-effort process limit; the result carries `degraded: true`.
- Done when: Without the allowance the run fails with 72.
- Docs: `core §2.7`.

**9.5 Test the limits.**
- What: A fork bomb stops at `pids.max`, a memory hog ends with `oom_kill`, and a CPU spinner is throttled, all inside the outer caps of step 0.7.
- Done when: All three are contained.
- Docs: `core §3.11`.

## Milestone 10: Supervision, output, and verdicts (2 weeks)

**Depends on:** M5 for the event loop and output capture; M9 for the kill procedure and counters. **Parallel with:** M6, M7, M8 (partly).

**10.1 Build the event loop.**
- What: One `poll` loop over the pidfd, report pipe, signal descriptor, and timers; non-blocking descriptors; `SIGPIPE` ignored.
- Done when: The loop handles a program that exits, one that hangs, and one that floods output.
- Docs: `core §2.12`; CORE-T20, CORE-T21.

**10.2 Capture output and feed input.**
- What: Exclusive output files, per-stream caps, `on_output_limit` (kill or truncate), draining after exit, and stdin through the pipe. This replaces the POC's file-based capture with pipes.
- Done when: Binary output survives, floods are cut at the cap, and a slow reader does not deadlock.
- Docs: `core §2.12`; CORE-T15.

**10.3 Apply time rules.**
- What: A 5 s setup deadline, wall time from `STARTED`, CPU polling every 50 ms against the baseline, and the rule that an exit wins over a deadline in the same iteration.
- Done when: Timeouts are reliable without timing luck in the tests.
- Docs: `core §2.12`; D28.

**10.4 Handle cancellation and a vanished reader.**
- What: `SIGTERM`, `SIGINT`, and `SIGHUP` give `cancelled`; `POLLERR` on the result descriptor kills the cgroup, cleans up, and exits 73.
- Done when: Both paths leave nothing behind.
- Docs: `core §2.12`; D31.

**10.5 Classify and report.**
- What: The verdict as a pure function with at least 30 table-driven cases, and the complete result object.
- Done when: Every verdict in `core §2.13` is reachable from a test.
- Docs: `core §2.13`, `core §2.14`; CORE-T22.

**10.6 Verify artifacts.**
- What: Bind `outputs_dir` at `/out`, then check that only listed regular files within the size limit exist.
- Done when: Extra or oversized entries are removed and reported.
- Docs: `core §2.15`; D30.

**10.7 Add samples and notes.**
- What: Sample memory, shared memory, CPU, and pids every 250 ms (at most 64 points) and add notes such as `clone_fallback` and `peak_unavailable`.
- Done when: A memory-growing program shows a rising series in the result.
- Docs: `analyze §1.4`, `analyze §2.6`; D61.

## Milestone 11: Probe, hardening, and freeze (1.5 weeks)

**Depends on:** M6 to M10. **Parallel with:** M12.

**11.1 Build the real `probe`.**
- What: Every check from `core §2.5`, including the trial sandbox that detects the AppArmor restriction, in a JSON report with remedies. It replaces the shell script.
- Done when: It reports all failures, not just the first, and exits 72 when a required check fails.
- Docs: `core §2.5`; D32.

**11.2 Run the failure-injection sweep.**
- What: One run per step name. Each must give the right exit code, a valid result, no program execution, and no leftovers.
- Done when: All steps pass.
- Docs: `core §2.18`, `core §2.4`; CORE-T3.

**11.3 Add sanitizers and static checks.**
- What: ASan and UBSan on unit tests and on a non-seccomp smoke run (test builds only), clang-tidy, hardening flags, a ban on unsafe functions, and the fuzz job in CI.
- Done when: No findings.
- Docs: `core §3.1`, `core §2.18`.

**11.4 Review against other tools.**
- What: Compare behavior with bubblewrap for the same policy (it may need its own AppArmor allowance on Ubuntu 24.04), and review every syscall wrapper for unchecked results and path races.
- Done when: The review checklist is complete.
- Docs: `core §3.5`; CORE-T12 to CORE-T14.

**11.5 Measure and freeze (gate G2).**
- What: Check setup latency (under 30 ms at the 95th percentile) and memory, and compare with the POC numbers. Write the core entries for `LIMITS` and `OPS`. Collect any core contract problems found (the first of the later review windows). Tag `core-v1`.
- Done when: The core is feature-frozen.
- Docs: `core §3.10`; CORE-T31, CORE-T32; `LIMITS`; `OPS`.

## Milestone 12: Escape suite (2 weeks, spread over M5 to M11, then grows)

**Depends on:** M5. **Parallel with:** M6 to M11.

**12.1 Build the harness.**
- What: `tests/escape/run.sh` runs one case per script (attack, expected result, reason), asserts on the JSON verdict, and runs post-condition checks (no stray processes, cgroups, mounts, or files, and an unchanged host canary file with a random token). Start it with the POC attackers as soon as the product core runs programs (M5).
- Done when: One case runs end to end.
- Docs: README (Testing); `THREAT`.

**12.2 Write at least 50 cases.**
- What: Resource (fork bomb, memory hog, stack blow-out, spin, sleep, disk fill, output flood, descriptor exhaustion), filesystem (`/etc/shadow`, host `/proc/1/root`, symlink escapes, setuid binary), syscalls (`ptrace`, `mount`, `bpf`, `io_uring`, x32), network (TCP, DNS, raw, metadata address, abstract socket), process (signalling host pids, daemonizing), privilege, and information leaks. Add cases as each isolation milestone lands; hostile resource cases wait for M9.
- Done when: All cases pass and each documents its attack in one line.
- Docs: `core §1.5`; `THREAT`.

**12.3 Add the negative control.**
- What: Run the suite against an unsandboxed stub; it must fail loudly.
- Done when: The stub fails the suite.
- Docs: README (Testing).

**12.4 Add the CI job.**
- What: A separate `escape-suite` job with artifacts and the AppArmor profile loaded, failing on any unexpected pass.
- Done when: The job blocks merges.
- Docs: README (Continuous integration).

**12.5 Write the attack demo.**
- What: `scripts/demo-attacks.sh` runs a live fork bomb and a memory hog.
- Done when: A newcomer can watch the verdicts.
- Docs: README (Quick start).

---

# API track: Milestones 13 and 14

## Milestone 13: API against fakes (2 weeks)

**Goal.** The HTTP service with a queue, authentication, and the full job workflow, running against `FakeSandrunner` and the store fake.

**Depends on:** M1 (G1). **Parallel with:** M2 to M12, M15 to M17.

**13.1 Create the service skeleton.**
- What: Configuration, logging, request IDs, the unified error body, and `/healthz`.
- Done when: A bad config exits 2 with the reason.
- Docs: `api §2.10`, `api §2.12`; API-T5, API-T6.

**13.2 Add authentication and visibility.**
- What: Bearer tokens stored as digests, constant-time comparison, roles, and the rule that no tokens means loopback only with explicit consent.
- Done when: Another client's job ID returns `404` identical to an unknown one.
- Docs: `api §2.9`; API-T7, API-T19; D12.

**13.3 Implement `POST /v1/jobs`.**
- What: Body and field limits, early file-name checks, record creation with atomic caps, and the `202` response with a `Location` header.
- Done when: Every rejection code in `api §2.2` is tested.
- Docs: `api §2.1`, `api §2.2`; API-T5, API-T8, API-T9; D8.

**13.4 Build the scheduler.**
- What: A dispatcher with a semaphore, one task per running job, a map of cancellation tokens, phase events turned into transitions (with `Running` backfilled when an event is lost), terminal completion with bounded retries, and panic safety. The fake library's scripted phases and slow runs drive the tests.
- Done when: With 200 jobs and a cap of 4, never more than 4 run.
- Docs: `api §2.6`, `api §2.8`; API-T10 to API-T15; D9, D41.

**13.5 Add the read endpoints.**
- What: Job status with queue position, the result with inline output limits, and raw output with `nosniff` and `attachment` headers.
- Done when: Hostile output that looks like HTML is never rendered.
- Docs: `api §2.3` to `api §2.5`; API-T21.

**13.6 Implement `DELETE`.**
- What: `200` for queued, `202` for active, `204` for finished jobs.
- Done when: A `DELETE` racing with completion always ends in a valid state.
- Docs: `api §2.7`; D10.

**13.7 Test with fakes.**
- What: Component tests of every route and error code, concurrency and race tests, and the contract test that compares the OpenAPI file with the routes.
- Done when: The `curl` workflow works against the fake library.
- Docs: `api §3.9`; API-T28.

## Milestone 14: API operations (1.5 weeks)

**Depends on:** M13. **Parallel with:** M15 to M17.

**14.1 Add the lifecycle.**
- What: The startup order (config, probe, audit check, store, sweep, scheduler, listener), the graceful shutdown with a grace period, and process exit codes, all using the fake library's `probe`, `startup_sweep`, `check_audit_writable`, and `remove_workspace`.
- Done when: An unwritable audit check from the fake prevents startup with exit 4.
- Docs: `api §2.11`; `lib §2.15`; API-T16 to API-T18.

**14.2 Add retention.**
- What: List expired jobs, delete the record first and the workspace second, and clean up evicted workspaces.
- Done when: A manual clock shows jobs removed after the retention time.
- Docs: `api §2.13`; `store §2.6`; D39.

**14.3 Add metrics, readiness, and profiles.**
- What: The metrics list, `/readyz`, `/v1/profiles`, and optional `/metrics`.
- Done when: Readiness fails when the fake store or fake audit health is bad.
- Docs: `api §2.14`, `api §2.15`.

**14.4 Test operations.**
- What: Lifecycle tests, shutdown with queued and running jobs, and security tests.
- Done when: All pass in CI.
- Docs: `api §3.9`.

---

# Other tracks: Milestones 15 to 17

These three are independent of each other and of the core. Each can start right after G1; only the library steps marked below wait for GP.

## Milestone 15: Library (3 weeks)

**Goal.** The foreman: requests become prepared jobs, and results come back validated. Developed against the stub core, then proven with the real core at M18.

**Depends on:** M1 (G1); steps 15.5 to 15.9 also depend on GP, because they touch the core contract. **Parallel with:** everything before M18. Steps 15.1 to 15.4 and 15.10 can run during the POC.

**15.1 Build the profiles crate.**
- What: `sandrunner-profiles` parses TOML with `inherits`, merges values, rejects values below the floor, clamps to the ceiling, and records each clamp. Ship `base`, `shell`, `python`, `cpp-compile`, `cpp-run`, and the `cpp` flow.
- Done when: Property tests show merged limits never exceed ceilings and inheritance cycles are caught.
- Docs: `lib §2.3`, `lib §2.4`; LIB-T1, LIB-T2.

**15.2 Build runtime roots.**
- What: Scripts for Python and gcc roots, and per-profile syscall additions curated from `strace` on the host and the POC list, with snapshot tests. Running them under the real core waits for M11.
- Done when: The scripts build roots and the syscall lists exist with justifications.
- Docs: `lib §2.3`; `core §3.6`; CORE-T18.

**15.3 Create the library and validate requests.**
- What: `Sandrunner::new` loads and validates all profiles at once. `RunRequest` validation, the job ID, and the job boundary (usage errors before it, audit after).
- Done when: Every usage error code in `lib §2.14` has a test.
- Docs: `lib §2.2`, `lib §2.4`, `lib §2.14`, `lib §1.6`; D16, D19, D22.

**15.4 Manage workspaces.**
- What: Create the layout, write files safely using directory descriptors without following symlinks, enforce caps, support ephemeral and retained modes, and remove stale ephemeral workspaces.
- Done when: A file named `../x` is rejected and nothing appears outside the workspace.
- Docs: `lib §2.6`; LIB-T5 to LIB-T8; D21, D23.

**15.5 Build the policy, spawn the core, and exchange data (after GP).**
- What: Build the policy from the resolved profile, using the final contract. Async pipes for the policy and result, one audited `unsafe` module for mapping descriptors 3 and 4, policy writing concurrent with result reading, spawning from a runtime worker thread (never a pool thread). Test against the stub core.
- Done when: The stub core sees only descriptors 0 to 4.
- Docs: `lib §2.5`, `lib §2.7`; LIB-T9 to LIB-T14; D20.

**15.6 Validate results and map errors (after GP).**
- What: The exit-code interpretation table, the 64 KiB result cap, `contract_violation` for any mismatch, and the `Ok` or `Err` model with errors carrying the job ID.
- Done when: Every row of `lib §2.10` has a component test.
- Docs: `lib §2.10`, `lib §2.14`; LIB-T19 to LIB-T21; D17.

**15.7 Supervise from outside and cancel (after GP).**
- What: The backstop timeout, `SIGTERM` then `SIGKILL`, fallback cgroup cleanup, cancellation before spawn, and best-effort phase events.
- Done when: A stub core that ignores `SIGTERM` is killed and nothing is left behind.
- Docs: `lib §2.8`, `lib §2.9`; LIB-T15 to LIB-T18; D18.

**15.8 Add the fake core runner and contract tests (after GP).**
- What: `FakeCoreRunner`, stub cores emitting malformed or oversized results, and an fd-leak test.
- Done when: Library logic is testable without a kernel.
- Docs: `lib §3.11`; LIB-T9.

**15.9 Implement flows (after GP).**
- What: Compile then run, artifact staging, and `compile_error` mapping.
- Done when: A syntax error gives `compile_error` and skips the run step.
- Docs: `lib §2.11`; `core §2.15`; D15.

**15.10 Add the small operations.**
- What: `list_profiles`, `show_profile`, `probe` (core plus library checks), `versions`, and the sweep, recovery, and audit-writable operations.
- Done when: Each returns the documented content.
- Docs: `lib §2.1`, `lib §2.15`.

**15.11 Pass the conformance suite.**
- What: Run `library_conformance` against the real library. Fake and real must give the same answers.
- Done when: Both pass.
- Docs: `IFACE`; D91.

## Milestone 16: jobs-store (1 week)

**Goal.** The whiteboard with strict rules, proven under races. SQLite comes later (step 19.2).

**Depends on:** M1 (G1). **Parallel with:** everything before M19, including the POC.

**16.1 Build the full in-memory store.**
- What: Records with indexes, compare-and-set transitions, one atomic `complete`, atomic capacity checks and eviction in `create`, cancel semantics (a queued job is cancelled atomically), visibility scopes, retention queries, `fail_incomplete`, counts, and health.
- Done when: A cancelled queued job can never be dispatched.
- Docs: `store §2.4` to `store §2.9`; JS-T8 to JS-T10; D36, D38, D45.

**16.2 Pass the conformance suite and the race tests.**
- What: Run `store_conformance`, a model-based random test, 100 racing cancel and complete calls, and 1000 concurrent `create` calls against a cap of 100.
- Done when: Caps are never exceeded and histories have no gaps.
- Docs: `store §3.8`; JS-T7.

**16.3 Add fault injection and a hygiene test.**
- What: `FaultyStore` and a test that plants secrets in a request and searches the store.
- Done when: Failures leave no partial state and no secret is stored.
- Docs: `store §3.8`; JS-T23.

## Milestone 17: Audit (1.5 weeks)

**Goal.** One tamper-evident-where-possible log line per job.

**Depends on:** M1 (G1). **Parallel with:** everything before M18, including the POC.

**17.1 Implement records and hashes.**
- What: The `Job`, `Service`, and `Reject` record types, the value rules, and the hash functions against the M1 vectors.
- Done when: The vectors and the size proof pass.
- Docs: `audit §2.1` to `audit §2.3`; AUD-T13 to AUD-T16; D46, D49, D56.

**17.2 Build the file sink.**
- What: Append-only open flags, one write per record, newline repair after a torn tail, the three durability modes, a single writer task, `check_writable` (location, mode, symlinks, file system type), `health`, and a bounded `contains`.
- Done when: 50 parallel processes write 100 records each with no corrupt line.
- Docs: `audit §2.6`, `audit §2.7`, `audit §2.10`, `audit §2.11`; AUD-T1 to AUD-T7, AUD-T21; D52 to D54.

**17.3 Add rotation and retention.**
- What: Rotate by size or age under a lock with timestamped names, prune by age at rotation time, and sync the directory.
- Done when: A manual clock 91 days ahead removes only expired rotated files.
- Docs: `audit §2.8`; AUD-T8 to AUD-T12; D47.

**17.4 Add failure tests.**
- What: Tests for a full disk, a read-only file, and crashes during append.
- Done when: A full disk gives `WriteFailed` and recovery works afterward.
- Docs: `audit §3.9`.

**17.5 Test under the library's usage pattern.**
- What: Concurrent jobs through one single-writer task, plus several processes sharing a file.
- Done when: Exactly one line per record, no interleaving.
- Docs: `audit §3.9`; AUD-T1.

---

# Integration milestones

# Milestone 18: Local integration, release 0.1 (1 week)

**Goal.** Real `sandrunner run` end to end with isolation, replacing the fakes in the local path.

**Depends on:** M3, M11 (core frozen), M15, M17. **Parallel with:** M13, M14, M16.

**18.1 Wire the real library into the CLI.**
- What: Make the real library the default; keep the fake behind its feature.
- Done when: A real run prints output and a verdict, and release builds contain no fake.
- Docs: `cli §2.3`; D91.

**18.2 Integrate the library with the real core.**
- What: Run the component suite and the contract tests against the real core, run `library_conformance` end to end, and measure library overhead.
- Done when: Overhead is under 20 ms per job and conformance passes with the real core.
- Docs: `lib §3.11`; LIB-T26.

**18.3 Wire audit into the library.**
- What: One function builds every record from the validated result; retry once; return the audit status; the CLI may turn audit off, the service never.
- Done when: 200 mixed jobs produce exactly 200 lines.
- Docs: `lib §2.13`; LIB-T22, LIB-T23; D17.

**18.4 Run the end-to-end checks.**
- What: The README quick start unchanged, `scripts/demo-judge.sh` (accepted, timeout, memory limit), the POC demo scenarios through the product CLI, and a subset of the escape suite through the library path.
- Done when: All pass.
- Docs: README (Quick start); `cli §3.11`.

**18.5 Interface review window.**
- What: Collect interface problems found so far and apply them through the change process (`interfaces-v1.2`).
- Done when: The list is empty or recorded in `DEC`.
- Docs: `CONTRACT`; rules 3 to 5 in 1.6.

**18.6 Release 0.1 (gate G3).**
- What: Tag, release notes, known limitations.
- Done when: A new user can run the quick start on Ubuntu 24.04.
- Docs: README.

# Milestone 19: Service integration (2.5 weeks)

**Goal.** The service runs end to end with the real library and store, survives crashes, and keeps its promises.

**Depends on:** M13, M14, M15, M16, M17, M18. **Parallel with:** M20, M21.

**19.1 Wire the real library and store into the API.**
- What: Replace the fakes in the service build; run the `curl` workflow from the README.
- Done when: Submit, poll, fetch, and cancel work with real isolation.
- Docs: `api §3.9`; README (Run the service); D91.

**19.2 Add the SQLite store.**
- What: A single writer thread, WAL mode, a versioned schema with migrations, an integrity check at startup, and `0600` file mode. This step can start earlier, right after M16.
- Done when: `store_conformance` passes on SQLite.
- Docs: `store §3.5`; JS-T11 to JS-T22; D43.

**19.3 Define restart behavior and complete the audit story.**
- What: After a restart, unfinished jobs become `Failed: service_restarted` and are marked audit-unwritten. Add `recover_audit` (using `contains` first), `record_unrun`, and `record_event`, and the API calls for jobs cancelled in the queue, queue timeouts, shutdown, and service events.
- Done when: Killing the service mid-run and reopening gives exactly that, and every job has exactly one record, including those that never ran.
- Docs: `store §2.10`; `lib §2.13`, `lib §2.15`; `audit §2.4`, `audit §2.12`; D37, D42, D44, D48, D50.

**19.4 Add the queue timeout.**
- What: A watcher that fails jobs waiting longer than the limit.
- Done when: A stuck queue produces `queue_timeout`.
- Docs: `api §2.8`; D13.

**19.5 Add the `job` commands to the CLI.**
- What: `job submit`, `status`, `result`, and `cancel` behind the `client` feature, using a token from the environment or a file.
- Done when: The whole life cycle runs from the terminal.
- Docs: `cli §2.1`; CLI-T25; D4.

**19.6 Run chaos tests.**
- What: `kill -9` the service during jobs, corrupt the database, fill the audit disk.
- Done when: No leaked cgroups or directories, and no silent record loss.
- Docs: `store §3.8`; `audit §3.9`.

**19.7 Interface review window.**
- What: Apply integration findings through the change process (`interfaces-v1.3`).
- Done when: The list is empty or recorded in `DEC`.
- Docs: `CONTRACT`; rules 3 to 5 in 1.6.

# Milestone 20: Docker, CI, and packaging (2 weeks)

**Goal.** Repeatable builds, a documented way to run in containers, and a userland compatibility check. Release 0.5 comes with M19.

**Depends on:** M18 (M19 for the service image). **Parallel with:** M19, M21. CI pieces grow with every milestone, and this milestone finishes them.

**20.1 Build the runner image and test images.**
- What: A multi-stage runner image with a non-root user, a read-only file system, and bundled roots. Add test images with Debian 12, Fedora, and Ubuntu 22.04 userland.
- Done when: The runner image passes a smoke test and every test image builds.
- Docs: README (Running in Docker); `DOCKER`.

**20.2 Document the container settings.**
- What: Write `DOCKER` with the trade-off of each setting (custom seccomp profile, AppArmor, `systempaths`, cgroup delegation). Cover `clone3` blocked by container profiles (the fallback works, `probe` warns) and masked `/proc`.
- Done when: `probe` gives the right remedy inside a container.
- Docs: `core §2.5`, `core §2.6`; D32.

**20.3 Complete the CI pipeline.**
- What: On `ubuntu-24.04`: build, unit, environment probe (load the AppArmor profile; on the throwaway runner only, set the sysctl to 0 and log which was used; otherwise skip with a visible warning), integration, escape suite (its own job), Docker smoke, sanitizers, fuzz smoke, and scheduled dependency audits.
- Done when: A pull request cannot merge unless build, unit, integration, and escape jobs are green.
- Docs: README (Continuous integration).

**20.4 Write packaging and operator files.**
- What: Install locations, the AppArmor profile in `packaging/`, a systemd unit with delegation (`Delegate=yes`, `DelegateSubgroup=`), directory permissions, config templates, and `OPS` sections on cgroup delegation and the AppArmor restriction.
- Done when: A fresh Ubuntu 24.04 machine can be set up from `OPS` alone.
- Docs: `OPS`; `core §2.7`; D35, D88.

**20.5 Run the Docker compatibility matrix.**
- What: In each test image, run `probe`, the library integration tests, and a subset of the escape suite, using the container settings from `DOCKER`. Record in `LIMITS` that these runs share the host kernel.
- Done when: Userland differences fail with clear messages, and `LIMITS` states what the matrix does not cover.
- Docs: README (Compatibility); `DOCKER`; `LIMITS`; D86.

**20.6 Release 0.5 (gate G4).**
- What: Tag with M19 complete.
- Done when: The service runs in Docker with CI green.
- Docs: README.

# Milestone 21: Audit extras (1.5 weeks)

**Goal.** Tamper detection and the read side of the logbook.

**Depends on:** M17. **Parallel with:** M19, M20. Can start any time after M17.

**21.1 Add the integrity chain.**
- What: The optional hash chain with a lock file and head file, continued across rotation, and `verify`.
- Done when: An edit, deletion, or reorder breaks `verify` at the right line.
- Docs: `audit §2.9`; AUD-T8 to AUD-T12; D51.

**21.2 Add the read side.**
- What: `find`, `scan`, `tail`, tolerant parsing, and deduplication by `(kind, id)`.
- Done when: Torn lines, newer schemas, and oversized lines are skipped and reported.
- Docs: `audit §2.11`, `audit §2.12`; AUD-T17 to AUD-T20; D55.

**21.3 Add the CLI commands.**
- What: `sandrunner audit tail`, `show <id>`, and `verify`, through the library (needs M18).
- Done when: They work without exposing audit over HTTP.
- Docs: `cli §2.1`; `audit §2.13`; D3, D55.

**21.4 Document the hardening.**
- What: `chattr +a`, a separate volume, and external anchors for the chain.
- Done when: `OPS` and `LIMITS` state what the chain can and cannot detect.
- Docs: `audit §2.13`; `LIMITS`.

# Milestone 22: Documentation and release 1.0 (1.5 weeks)

**Goal.** Everything claimed is written down and linked to a test. Documentation work also runs continuously during the earlier milestones.

**Depends on:** M19, M20, M21.

**22.1 Validate `CONTRACT` against the implementations.**
- What: Check every schema and OpenAPI route against the real code, and fix drift.
- Done when: CI validates real outputs against the schemas.
- Docs: all domain documents; `CONTRACT`, `IFACE`.

**22.2 Finalize the threat model and limitations.**
- What: Each claim links to the test that verifies it, and each residual risk is listed, including the platform scope (Ubuntu 24.04 only, Docker matrix covers userland only) and the POC's confirmed behaviors.
- Done when: No claim says "test: to do".
- Docs: `THREAT`, `LIMITS`; `core §1.5`; D85 to D87.

**22.3 Write the remaining guides.**
- What: `DESIGN`, `OPS` (including incident response and the AppArmor and cgroup setup), and `GLOSSARY`.
- Done when: A new contributor can follow them on a fresh Ubuntu 24.04 machine.
- Docs: `DESIGN`, `OPS`, `GLOSSARY`.

**22.4 Build the traceability table.**
- What: Requirement ID to test to milestone, with gaps listed.
- Done when: Every functional requirement has at least one test.
- Docs: `TRACE`.

**22.5 Consistency pass #2.**
- What: List every place where one domain changed because of another's decision since pass #1, and resolve contradictions.
- Done when: The pass finds nothing left open.
- Docs: `DEC`, all domain documents.

**22.6 Check the definition of done (gate G5).**
- What: Verify the checklist: rootless run on Ubuntu 24.04 with the AppArmor profile, all namespaces, cgroup limits, all verdicts, the failure-injection proof, 50+ escape tests, the API workflow, the Docker image and userland matrix, CI, and the documents.
- Done when: Every box is ticked; tag `1.0`.
- Docs: README (Features, Roadmap).

---

# Analyzer track: Milestones 23 to 26

Pure rule analyzers (steps 23.1 and 23.2) and the AI worker skeleton (step 26.2) can start after G1, because they work on fixtures. Everything that touches the library, the store, or the API waits for M18 and M19.

## Milestone 23: Analyze phase A (3 weeks)

**Goal.** Findings from recorded facts, host state, and history.

**Depends on:** M1 for pure rules; M18 and M19 for wiring; M21 for history. **Parallel with:** M22.

**23.1 Create the crate and finding model.**
- What: The `Analyzer` trait with timeout and panic safety, versioned rule sets, and shadow mode (new rules record findings but do not expose them for 14 days).
- Done when: A failing analyzer produces `analysis.failed` and nothing else.
- Docs: `analyze §2.1`, `analyze §2.13`, `analyze §3.1`; AN-T1 to AN-T4; D80, D83.

**23.2 Add inline run analyzers.**
- What: Memory growth and near-limit, CPU profile, process storm, disk pressure, crash class and signature, with configurable thresholds, tested on result fixtures.
- Done when: Each code in `analyze §2.6` has a corpus sample and a golden result.
- Docs: `analyze §2.6`; AN-T26.

**23.3 Connect the hook and the records.**
- What: The library hook (50 ms budget) before the audit record is built; `findings` and `analysis` in the audit record; `analysis_state` and summary findings in the store; admin-only visibility in API results.
- Done when: The audit worst-case test still passes and a failing analyzer never delays a job.
- Docs: `analyze §2.16`, `analyze §2.17`; AN-T14; D67, D73.

**23.4 Add output and correlation analyzers.**
- What: Opt-in output-tail scanners (secrets, host paths, effect text) and the correlation findings that never name a syscall.
- Done when: A planted fake key yields a finding whose evidence contains no key text.
- Docs: `analyze §2.5`, `analyze §2.8`, `analyze §2.9`, `analyze §2.18`; D60, D74.

**23.5 Add infrastructure checks.**
- What: Light checks every 60 s and deep checks hourly, `analyze doctor`, and admin details in `/readyz`.
- Done when: Filling a tmpfs, leaving stale cgroups, and loosening file modes each produce the matching finding.
- Docs: `analyze §2.7`, `analyze §2.15`, `analyze §2.16`; AN-T15.

**23.6 Add history analytics.**
- What: Baselines, the `hist.*` findings, `analyze report`, and an admin endpoint. Needs step 21.2.
- Done when: A seeded spike of `policy_violation` results is flagged.
- Docs: `analyze §2.12`.

**23.7 Add reports, pruning, and metrics.**
- What: The report directory with its own retention and the analysis metrics.
- Done when: Old reports are pruned and metrics appear.
- Docs: `analyze §2.17`; AN-T17, AN-T24, AN-T25; D68.

## Milestone 24: Analyze phase B, static analysis (3 weeks)

**Goal.** Static analysis of programs without their source code.

**Depends on:** M23, M11, M15. **Parallel with:** M26.

**24.1 Choose the libraries.**
- What: A short spike comparing ELF parsers, a disassembler, and a rule engine; check licenses.
- Done when: The choice is written in `DEC`.
- Docs: `analyze §2.10`, AN-T6; D81, D84.

**24.2 Build the inspector and its profiles.**
- What: `sandrunner-inspect` as a small static binary run in a restricted sandbox profile with its own seccomp list and larger input caps; the library validates its output as untrusted.
- Done when: A malformed report is rejected and an oversized input is refused.
- Docs: `analyze §1.6`, `analyze §3.2`; AN-T7 to AN-T9, AN-T16; D62, D79.

**24.3 Add the binary analyzers.**
- What: Format, hardening, linkage, imports, packing indicators, a raw-syscall estimate, embedded content, strings, and symbols.
- Done when: Each `bin.*` code has a fixture.
- Docs: `analyze §2.10`.

**24.4 Add the string scanners.**
- What: URL and host classes, credential formats, sensitive paths, and command names, using linear-time matching only.
- Done when: Adversarial long inputs finish within time bounds.
- Docs: `analyze §2.2` to `analyze §2.4`, `analyze §2.8`; AN-T5, AN-T11; D80, D81.

**24.5 Add correlation rules.**
- What: Combine capability findings with `SIGSYS` results, raising severity one level.
- Done when: A binary with `setuid` imports and `useradd` strings goes from `warn` to `critical` after a `SIGSYS` run.
- Docs: `analyze §2.5`; D74.

**24.6 Add the commands and pinning.**
- What: `sandrunner analyze <file>`, `run --analyze`, the admin trigger endpoint, and workspace pinning.
- Done when: A pinned workspace survives retention until analysis ends or the deadline passes.
- Docs: `analyze §2.15`, `analyze §2.16`; AN-T13; D64, D67, D75.

**24.7 Add input scanning.**
- What: Opt-in scanning of job input files with the same scanners.
- Done when: A hard-coded secret in a submitted script is found.
- Docs: `analyze §2.19`; D82.

**24.8 Fuzz and build the corpus.**
- What: Fuzz the parsers; assemble benign, buggy, and attacker samples (reusing the escape suite programs).
- Done when: No crashes or hangs.
- Docs: `analyze §3.7`; D72.

## Milestone 25: Analyze phase C, supplied dumps (2 weeks)

**Goal.** Analysis of core dumps that someone supplies.

**Depends on:** M24. **Parallel with:** M26.

**25.1 Build the dump parser.**
- What: Read ELF core notes and program headers with bounds checks; follow only a capped number of segments.
- Done when: A header claiming 4 GiB is rejected without allocating it.
- Docs: `analyze §2.11`; AN-T10; D77.

**25.2 Pair dumps with binaries.**
- What: Match by build ID and implement the "dump only" and "dump plus binary" capabilities.
- Done when: A mismatched binary gives `core.binary_mismatch` and no disassembly.
- Docs: `analyze §2.11`; D78.

**25.3 Add the command and findings.**
- What: `sandrunner analyze --core <dump> [--binary <file>]`, the `core.*` findings, and the privacy rules for memory strings.
- Done when: A dump holding a planted fake key yields a finding with no key text.
- Docs: `analyze §2.15`, `analyze §2.18`; D66, D76.

**25.4 Test with real dumps.**
- What: Dumps from the project's own crashing programs, plus truncated and malformed ones.
- Done when: All behave as documented.
- Docs: `analyze §3.7`.

## Milestone 26: Analyze phase D, AI assessments (4 weeks)

**Goal.** Optional assessments on top of the deterministic findings.

**Depends on:** M23 for findings; the worker skeleton (step 26.2) can start after M1. **Parallel with:** M24, M25.

**26.1 Review privacy and budgets.**
- What: Define redaction, budgets (per assessment and per day), opt-in settings, and the provider data terms to be reviewed.
- Done when: The review is written down and approved.
- Docs: `analyze §2.23`; D71.

**26.2 Build the worker skeleton.**
- What: A separate Python process with a private Unix socket, a JSON-lines protocol, schema validation, and a mock model for CI.
- Done when: A round trip works with the mock model and invalid output is discarded.
- Docs: `analyze §3.4`; AN-T18 to AN-T23; D69.

**26.3 Add the single-shot assessments.**
- What: Triage assessment, secret-finding review, and report writing using the Client SDK.
- Done when: Assessments validate against the schema and never lower a non-AI finding.
- Docs: `analyze §2.20` to `analyze §2.22`; D70.

**26.4 Add the read-only tools.**
- What: The tool RPC, each tool running as a sandboxed job or a lookup, with output caps.
- Done when: Each tool is bounded and read-only.
- Docs: `analyze §2.22`.

**26.5 Add the agent assessments.**
- What: Binary analyst and crash analyst using the Agent SDK with built-in file and shell tools disabled, hooks logging every tool call. Verify option names in the current documentation first.
- Done when: Budgets are enforced and a tool outside the allowlist is impossible.
- Docs: `analyze §2.20`, `analyze §2.23`; AN-T21; D70.

**26.6 Add the remaining use cases.**
- What: Profile advisor, operator analyst, and rule author (rules proposed only; a human enables them after regression against the corpus).
- Done when: Nothing the AI proposes takes effect without review.
- Docs: `analyze §2.21`, `analyze §2.24`.

**26.7 Evaluate and red-team.**
- What: An evaluation set with metrics, a prompt-injection set (binaries and output containing instructions), and budget tests.
- Done when: Injection cannot change non-AI findings or cause tool misuse, and every prompt or model change is gated on the evaluation.
- Docs: `analyze §3.7`; D72.

**26.8 Roll out gradually.**
- What: Run assessments in shadow mode, review them, then enable per client and profile.
- Done when: A review shows acceptable accuracy.
- Docs: `analyze §2.19`; D83.

---

# Practices that apply to every step

1. Every requirement ID gets at least one test, recorded in `TRACE`.
2. Every bug becomes a permanent test case.
3. Every security claim in `THREAT` links to a test.
4. Every change to a decision updates `DEC`; every change to a contract follows the change process, the evidence rule, and the review windows of 1.6, and updates `contracts/` and its fixtures.
5. Every real implementation passes the conformance suite of its interface; fakes never ship in release builds.
6. POC code never ships; only promoted assets move into the product tree.
7. Failure paths are tested as seriously as success paths (failure injection for the core, fake and faulty doubles for Rust).
8. New analyzer rules start in shadow mode.
9. Scope creep goes to a stretch list (a `SECCOMP_RET_USER_NOTIF` syscall name report, `io.max` profiles, a Landlock layer, pre-forked sandbox pools, an alternative gVisor backend), and nothing from it starts before release 1.0.
10. The platform scope stays Ubuntu 24.04. Support for another distribution needs a new decision and real test machines, not only containers.

## Ordering notes

- Only M0 steps 0.3 and 0.4 block M1; steps 0.5 to 0.9 can finish alongside it.
- The POC (M2) needs the contracts from M1, steps 0.1 to 0.3 for its first stage, and steps 0.6 and 0.7 from its second stage on.
- M3, M13, M14, M16, M17, the library's non-core steps (15.1 to 15.4, 15.10), analyzer pure rules, and the AI worker skeleton can all run during the POC.
- The library steps that touch the core contract (15.5 to 15.9) and the whole core chain (M4 to M11) wait for GP, because the POC may still correct the core contract.
- The core chain (M4 to M11) is the critical path. M6, M7, M8, and M9 are independent of each other after M5.
- M18 is the first point where the real core meets the real library; M19 is the first point where the service runs for real.
- Step 19.2 (SQLite) can start as soon as M16 finishes, and M21 as soon as M17 finishes.
- Step 23.6 (history analytics) needs the audit read side from step 21.2.
- Step 10.7 (samples and notes) must exist before step 23.2 is wired to real data.
- The escape suite (M12) keeps growing and starts from the POC attackers; every later step that touches isolation adds cases.