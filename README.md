# Armando Silva

**San Francisco Bay Area** · Systems Engineering: **Large-Scale Connectomics / Scientific Computing** & **Deterministic Robotics / Industrial PLC Control**

I build bounded-memory data engines, fail-closed concurrent runtimes, and verifiable hardware-in-the-loop benchmarks across scientific computing and cyber-physical control.

---

## Selected Open-Source Contributions — Neuroscience, Connectomics & Systems

Curated companion repo with charts, sanitized metrics (`SHA256SUMS`), and standalone benchmark scripts: **[`armando-token/connectomics-systems`](https://github.com/armando-token/connectomics-systems)** · Live PR feed: **[All authored PRs](https://github.com/pulls?q=author:armando-token+is:pr)**

| Project | Contribution | Impact / Evidence |
|---|---|---|
| [`funkelab/funlib.persistence`](https://github.com/funkelab/funlib.persistence/pull/66) | **PR #66** — Out-of-core `CSRGraphDataBase.finalize(memory_budget=...)` *(Open, 5/5 CI ✓)* | Finalizes **160M nodes / 1.204B edges (65.49 GB)** in **`4.78 GiB` peak RSS** (vs in-memory **OOM @ `55.69 GiB`**); bit-for-bit equivalence verified across 5,000+ cases & scale `L` *(design by `@pattonw` in `#119`)* |
| [`e11bio/volara`](https://github.com/e11bio/volara/pull/125) | **PR #125** — Fail-closed block grid alignment check (`#90`) *(Open)* | Refuses off-grid chunk/shard writes before workers spawn (`20/20` silent race losses of `8.2%–34.7%` → **`0/20`**) |
| [`e11bio/volara`](https://github.com/e11bio/volara/pull/127) | **PR #127** — `CSR.defer_finalize` & `FinalizeGraph` task (`#119`) *(Draft)* | Moves CSR merging out of the driver into a tracked worker task; flat driver `VmHWM` across 500× graph growth |
| [`e11bio/volara`](https://github.com/e11bio/volara/pull/126) | **PR #126** — Extra edge field accounting (`#124`) *(Open)* | Fixes `CSR._provider()` for `stored_extra_edge_fields` and bumps `funlib.persistence>=0.11.0` |
| [`e11bio/volara`](https://github.com/e11bio/volara/issues/16#issuecomment-7893415191) | **Issue #16** — Empirical open-FD audit *(Closed-loop diagnosis)* | 10-config matrix (`N=60`, `ulimit -n 256`): **`0.000` fd/iter slope** on `volara 2.4.0` + `daisy 2.0.3` + `zarr 3.4.2` |

---

## Robotics, Deterministic PLC Systems & Cyber-Physical Control

| Repository | Focus |
|---|---|
| [`aiplc`](https://github.com/armando-token/aiplc) | Deterministic industrial PLC runtime, toolchain, offline console & hardware-in-the-loop (HIL) suite for Luckfox Lyra (ARMv7/ARM64) |
| [`auto-plc-horner`](https://github.com/armando-token/auto-plc-horner) | Model Context Protocol (MCP) server for Horner Automation Cscape 10.2 PLC/OCS engineering integration |
| [`controlbot`](https://github.com/armando-token/controlbot) | Local-first verifiable industrial automation & multi-agent control engine |
| [`boat-ventuno`](https://github.com/armando-token/boat-ventuno) | **2nd Place Winner (Solo Builder)**, Fincantieri Maritime Dual-Use Hackathon SF 2026 — deterministic resource governor & 3D digital twin on Arduino Ventuno Q |
| [`FieldScan`](https://github.com/armando-token/FieldScan) | Boat Hackathon Finalist — offline-first 3D digital twin, live optical vision, voice copilot & read-only Modbus SCADA |
| [`swarm-rocket`](https://github.com/armando-token/swarm-rocket) | FrontierSwarms 2026 autonomous systems program |
| [`G4A`](https://github.com/armando-token/G4A) | Counterfactual visual & electro-thermal causal audit with sandboxed verifier & SHA-256 hash chains |

---

## Engineering Approach

- **Bounded-memory & out-of-core engines:** explicit memory budgets, cgroup-enforced stress testing, and bit-for-bit equivalence against in-memory oracles.
- **Fail-closed concurrency & determinism:** catching silent data corruption and unsafe control transitions before execution starts — from Zarr shard races to industrial PLC HIL loops.
- **Reproducible evidence:** signed manifests (`SHA256SUMS`), negative/null controls, and honest reporting of limits alongside results.
