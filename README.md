# Hooosberg (`hooosberg`)

**Independent AI Agent Systems & Apple Platform Engineer**

[![Website](https://img.shields.io/badge/Web-hooosberg.com-111827?style=flat-square)](https://hooosberg.com/)
[![Technical Report](https://img.shields.io/badge/Technical%20Report-SOP.md%20%C3%97%20Tedcub%20v3.1-0f766e?style=flat-square)](https://hooosberg.com/sop/report/)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25184179.svg)](https://doi.org/10.5281/zenodo.25184179)
[![Email](https://img.shields.io/badge/Email-zikedece%40proton.me-6D4AFF?style=flat-square&logo=protonmail&logoColor=white)](mailto:zikedece@proton.me)
[![YouTube](https://img.shields.io/badge/YouTube-%40HooosbergAI-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@HooosbergAI)
[![X](https://img.shields.io/badge/X-%40hooosberg-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/hooosberg)

I design and ship open-source AI agent runtimes, deterministic context harnesses, and native Apple platform software (**930+ GitHub Stars** across open-source projects · **11 live Apple App Store & notarized macOS apps** at [hooosberg.com](https://hooosberg.com/)).

---

## Featured Research (Dec 2026)

### [Why Maximizing KV-Cache Hit Rate Is Globally Suboptimal: Bounded Context Economics with Procedural Long-Term Memory](https://hooosberg.com/sop/report/)

Co-designing **[`SOP.md`](https://github.com/hooosberg/SOP.md)** (procedural memory & time-decaying routing) with **[`Tedcub`](https://github.com/hooosberg/tedcub)** (bounded context rollover & prefix freezing), evaluated across **3,241 live execution steps** ([CERN Zenodo DOI: `10.5281/zenodo.25184179`](https://doi.org/10.5281/zenodo.25184179) · [Web Edition](https://hooosberg.com/sop/report/) · [EN Paper](https://github.com/hooosberg/SOP.md/blob/main/paper/SOP_Tedcub_Technical_Report_EN.md) · [中文版](https://github.com/hooosberg/SOP.md/blob/main/paper/SOP_Tedcub_Technical_Report_CN.md)):

| Metric | Baseline | SOP.md × Tedcub v3.1 | Measured Impact |
|---|---|---|---|
| **Live Cross-Turn KV-Cache Hit Rate** | `0%` | **`87.0% – 88.4%`** | Byte-frozen `systemPrompt` + `60k/90k` U-curve rollover |
| **Uncached Input Tokens** | `100%` | **`-86.4% to -87.6%`** | Bounded context windows + 3-tier lazy schemas (`-71.1%` chat overhead) |
| **Mean Step Latency** | `8.30 s` | **`2.77 s`** | **`-67%`** latency reduction |
| **Cross-Segment Handoff Cost** | LLM Compaction | **`1 – 5 ms`** | Deterministic SQLite/JSONL handoff batons (`0` extra LLM calls) |
| **False Target Suppression (`trails.log`)** | `86.7%` | **`0.0%`** | Exponential half-life decay + `req:` gates (`<20 μs` evaluation) |

---

## Featured Open-Source Projects

*Every repository listed below is open-source with full inspectable source code on GitHub.*

| Project | Architecture & Stack | Traction / Artifacts |
|---|---|---|
| **[Tedcub](https://github.com/hooosberg/tedcub)** | Local-first multi-agent desktop OS & black-box CLI harness unifying `Claude Code`, `Codex`, `OpenCode`, `Antigravity`, and `Ollama` (`TypeScript`, `React`, `Hono`, `SQLite`, `Swift`) | `MIT` · [tedcub.hooosberg.com](https://tedcub.hooosberg.com/) · macOS DMG & Windows ZIP |
| **[SOP.md (`sop-md`)](https://github.com/hooosberg/SOP.md)** | RFC 2119 workflow contract, Draft 2020-12 JSON Schemas, zero-dep Python 3.9+ stdlib kernel, `trails.log` decay router, and 7-tool `stdio` MCP server | **98★** · `MIT` · [PyPI `sop-md`](https://pypi.org/project/sop-md/) · Official MCP Registry · [DOI `24857581`](https://doi.org/10.5281/zenodo.24857581) |
| **[AgentLimb](https://github.com/hooosberg/AgentLimb)** | Cross-platform Chrome MV3 extension + `127.0.0.1` MCP & HTTP RPC bridge with 17 native tools, silent `upload_file`, and multi-profile isolation | **103★** · `MIT` · **5.0★ CWS (`560+` users)** · [agentlimb.com](https://agentlimb.com/) |
| **[WitNote](https://github.com/hooosberg/WitNote)** | Open-source v2.0.1 offline AI Markdown editor codebase (`TypeScript`, `Electron`, `Vite`); active v2.1+ rewritten in native Swift on App Store | **572★** · [App Store (v2.1+ Swift)](https://apps.apple.com/us/app/witnote-ai-writer-reader-hub/id6756833873) |
| **[DockTouchBar](https://github.com/hooosberg/DockTouchBar)** | Native macOS Touch Bar app switcher & window manager built on `AppKit` / `NSTouchBar` (`Swift`, `Package.swift`) | **43★** · `MIT` · Pure Native Swift |
| **[antigravity-ios-simulator](https://github.com/hooosberg/antigravity-ios-simulator)** | Headless iOS Simulator MCP plugin: `IOSurface` 60fps MJPEG stream, Indigo HID touch, foldable `iPhone Duo` hinge control, and FIFO `sim-gate` concurrency | `MIT` · `JavaScript` + Native CoreSimulator Sidecars |

---

## Technical Stack & Contact

- **Agent Systems**: Context Engineering, KV-Cache Optimization, Procedural Memory (`SOP.md`), DAG Orchestration, MCP (`stdio` & HTTP RPC), `PreToolUse` Guardrails, Execution Sandboxing
- **Languages & Runtimes**: `TypeScript`, `Python` (zero-dep stdlib), `Swift` / `SwiftUI` (`AppKit`, `Apple MLX`, `Apple Neural Speech`, `ScreenCaptureKit`, `CoreMediaIO`), `React`, `Node.js`, `Hono`, `SQLite`, `Chrome MV3`
- **Infra & Distribution**: `Cloudflare Pages / D1`, `Ed25519` offline signing, macOS Code Signing & Notarization, `GitHub Actions`, `Homebrew Tap`, `PyPI`, `Official MCP Registry`
- **Contact**: [`zikedece@proton.me`](mailto:zikedece@proton.me) · [hooosberg.com](https://hooosberg.com/) · [X (@hooosberg)](https://x.com/hooosberg)
