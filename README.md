# Armando Silva

**San Francisco Bay Area** · Systems Engineering: **Large-Scale Connectomics / Neural Telemetry** & **Deterministic Robotics / Industrial PLC Control**

---

### Neuroscience, Connectomics & Neural Telemetry · [All PRs](https://github.com/pulls?q=author:armando-token+is:pr)

| Ecosystem | Showcase | Focus | Highlights & Links |
|---|---|---|---|
| **e11bio / funkelab** (`volara`, `funlib.persistence`) | **[`connectomics-systems`](https://github.com/armando-token/connectomics-systems)** | Out-of-core CSR graphs, shard-grid safety, FD audit | **160M nodes / 1.204B edges (65.49 GB) in 4.78 GiB RAM** (vs OOM @ 55.69 GiB; 5/5 CI ✓) · 20/20 shard races → 0 · [PR #66](https://github.com/funkelab/funlib.persistence/pull/66) · [PR #125](https://github.com/e11bio/volara/pull/125) · [PR #126](https://github.com/e11bio/volara/pull/126) · [PR #127](https://github.com/e11bio/volara/pull/127) · [#16](https://github.com/e11bio/volara/issues/16#issuecomment-7893415191) |
| **Science Corp** (`Synapse` 30 kHz protocol) | **[`neural-telemetry-systems`](https://github.com/armando-token/neural-telemetry-systems)** | 30 kHz telemetry (32–512 ch), 4-layer loss audit, gRPC cancel | **152/152 sealed cells (`0` unexplained frames)** · `c99_sink` **0.00% drop @ `597 µs p99`** vs 60% stock Python drop at 512 ch · 256 ch tuned `0%` drop (`2.8×` lower p99) · `#126` cancel `< 2.5 ms` ([patch](https://github.com/armando-token/neural-telemetry-systems/tree/main/patches/synapse_python_126)) |

### Robotics, HIL Verification & Industrial PLC Control

| Project | Highlights |
|---|---|
| **[`hil-safety-systems`](https://github.com/armando-token/hil-safety-systems)** | **Real Luckfox Lyra ARM PLC** (`Linux 6.1.99`, RS-485 `tcdrain()`/`TIOCSER_TEMT` timing fix, 30-min soak, `17/17` `kill -9` `< 187 ms`, `/dev/watchdog0` verified reboot) + **10,000-ep 1 kHz MCAP campaign** (`100%` safe-cut, `0%` false stops, `10,000/10,000` C99 parity) · Robocurve [PR #648](https://github.com/robocurve/inspect-robots/pull/648) · [PR #175](https://github.com/robocurve/inspect-robots-yam/pull/175) · [PR #176](https://github.com/robocurve/inspect-robots-yam/pull/176) |
| **[`boat-ventuno`](https://github.com/armando-token/boat-ventuno)** | 🥈 **2nd Place Winner (Solo Builder)**, Fincantieri Maritime Dual-Use Hackathon SF 2026 — deterministic resource governor & 3D digital twin on Arduino Ventuno Q |
| **[`FieldScan`](https://github.com/armando-token/FieldScan)** | 🏆 **Boat Hackathon Finalist** — offline-first 3D digital twin, live optical vision, voice copilot & read-only Modbus SCADA for industrial sensors |
| **[`auto-plc-horner`](https://github.com/armando-token/auto-plc-horner)** | Industrial MCP server for **Horner Cscape 10.2 / OCS XL4 Prime** — 43 tools, IEC 61131-3 ST AST validation, OLE2/CFBF `.csp`/`.cpj` parsing, fail-closed hardware lockout, **227/227 tests** |
| **[Data Center Audit](https://github.com/armando-token/G4A)** (`G4A`) | Counterfactual electro-thermal & load-migration safety audit for data-center electrical diagrams (SLD) — 3D rack digital twin, sandboxed verifier, SHA-256 hash chains, **13/13 strict gate** |
| **[`swarm-rocket`](https://github.com/armando-token/swarm-rocket)** | Deterministic multi-agent control & planning (**FrontierSwarms 2026**) — `RHC-A*`, MILP (`highspy`), `<1 ms` independent verifier, SQLite WAL durable ledger |
| **[`industrial-selection-bench`](https://github.com/armando-token/industrial-selection-bench)** | Reproducible MIT benchmark picking industrial equipment from vendor PDFs — 5 engines, 180 scored runs, **418 passing tests** |
