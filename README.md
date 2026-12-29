# Hooosberg (`hooosberg`)

**Independent AI Agent Systems, Embodied Robotics & Apple Platform Engineer · Author of [*AI & Philosophy*](https://hooosberg.com/ai-and-philosophy/)**

[![Website](https://img.shields.io/badge/Web-hooosberg.com-111827?style=flat-square)](https://hooosberg.com/)
[![Email](https://img.shields.io/badge/Email-zikedece%40proton.me-6D4AFF?style=flat-square&logo=protonmail&logoColor=white)](mailto:zikedece@proton.me)
[![YouTube](https://img.shields.io/badge/YouTube-%40HooosbergAI-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@HooosbergAI)
[![X](https://img.shields.io/badge/X-%40hooosberg-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/hooosberg)
<br />
[![SOP Technical Report](https://img.shields.io/badge/Technical%20Report-SOP.md%20%C3%97%20Tedcub%20v3.1-0f766e?style=flat-square)](https://hooosberg.com/sop/report/)
[![SOP Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25184179.svg)](https://doi.org/10.5281/zenodo.25184179)
[![Robot Technical Report](https://img.shields.io/badge/Technical%20Report-Tedcub%20Robot%20v0.8.1-2563eb?style=flat-square)](https://github.com/hooosberg/tedcub-robot/blob/main/docs/TECHNICAL_REPORT.md)
[![Robot Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25362312.svg)](https://doi.org/10.5281/zenodo.25362312)

I design and ship open-source local-first AI agent workbenches ([`Tedcub`](https://github.com/hooosberg/tedcub)), browser automation MCP bridges ([`AgentLimb`](https://github.com/hooosberg/AgentLimb)), plain-text workflow & procedural memory contracts ([`SOP.md`](https://github.com/hooosberg/SOP.md)), specialized local tool-calling models ([`Tedcub-9B`](https://github.com/hooosberg/tedcub-9b)), real-physics MuJoCo embodied workbenches, and native Apple platform software (**11 live Apple App Store & notarized macOS apps** at [hooosberg.com](https://hooosberg.com/)).

---

## Featured Open-Source Projects

*Every repository listed below is public on GitHub with inspectable source code, specifications, or model release artifacts.*

| Project | Architecture & Stack | License & Artifacts |
|---|---|---|
| **[Tedcub](https://github.com/hooosberg/tedcub)** | `SOP over model`: local-first multi-agent desktop OS unifying `Claude Code`, `Codex`, `OpenCode`, `Antigravity`, and `Ollama` with plain-text `SOP.md` memory (`TypeScript`, `React`, `Hono`, `SQLite`, `Swift`, `WebView2`) | `MIT` · [tedcub.hooosberg.com](https://tedcub.hooosberg.com/) · [Releases (macOS DMG & Windows ZIP)](https://github.com/hooosberg/tedcub/releases/latest) |
| **[AgentLimb](https://github.com/hooosberg/AgentLimb)** | Cross-platform Chrome MV3 extension + `127.0.0.1` MCP & HTTP RPC bridge with 17 native tools, silent `upload_file`, and multi-profile isolation | `MIT` · [Chrome Web Store (5.0★)](https://chromewebstore.google.com/detail/agentlimb/hldldfepjhljhbcneojddjkkodkjglof) · [agentlimb.com](https://agentlimb.com/) |
| **[SOP.md (`sop-md`)](https://github.com/hooosberg/SOP.md)** | RFC 2119 workflow contract, Draft 2020-12 JSON Schemas, zero-dep Python 3.9+ stdlib kernel, `trails.log` decay router, and 7-tool `stdio` MCP server | `MIT` · [PyPI `sop-md`](https://pypi.org/project/sop-md/) · Official MCP Registry · [DOI `24857581`](https://doi.org/10.5281/zenodo.24857581) |
| **[AI & Philosophy](https://github.com/hooosberg/ai-and-philosophy)** | Trilingual 16-chapter open-access book (`EN` / `ZH` / `JA`) pairing real multi-agent engineering failures with 16 classical philosophical razors, 48 public-domain museum plates, and reproducible `EPUB 3` / `KDP PDF` build scripts (`Python`) | Open-Access Web · [Read Online (`hooosberg.com/ai-and-philosophy`)](https://hooosberg.com/ai-and-philosophy/) · [v1.0.0 Release](https://github.com/hooosberg/ai-and-philosophy/releases/tag/v1.0.0) · ISBN `979-8-15848-906-8` |
| **[WitNote](https://github.com/hooosberg/WitNote)** | Open-source v2.0.1 offline AI Markdown editor codebase (`TypeScript`, `Electron`, `Vite`); active v2.1+ rewritten in native Swift on App Store | [App Store (v2.1+ Swift)](https://apps.apple.com/us/app/witnote-ai-writer-reader-hub/id6756833873) · [v2.0.1 Releases](https://github.com/hooosberg/WitNote/releases/tag/v2.0.1) |
| **[DockTouchBar](https://github.com/hooosberg/DockTouchBar)** | Native macOS Touch Bar app switcher & window manager built on `AppKit` / `NSTouchBar` (`Swift`, `Package.swift`) | `MIT` · Pure Native Swift |
| **[antigravity-ios-simulator](https://github.com/hooosberg/antigravity-ios-simulator)** | Headless iOS Simulator MCP plugin: `IOSurface` 60fps MJPEG stream, Indigo HID touch, foldable `iPhone Duo` hinge control, and FIFO `sim-gate` concurrency | `MIT` · `JavaScript` + Native CoreSimulator Sidecars |
| **[Tedcub-9B](https://github.com/hooosberg/tedcub-9b)** | Domain-specialized 9B local tool-calling model (`Qwen/Qwen3.5-9B`, `bf16` LoRA → `Q4_K_M` GGUF, `5.43 GiB`) tuned for [Tedcub](https://github.com/hooosberg/tedcub), [SOP.md](https://github.com/hooosberg/SOP.md) (`run.yaml`, `trails.log`), and [AgentLimb](https://github.com/hooosberg/AgentLimb) (`num_ctx 16384`, ~5 GB VRAM in `Ollama`) | `Apache-2.0` · [Hugging Face](https://huggingface.co/hooosberg/tedcub-9b) · `Modelfile` · `SHA-256` |
| **[Tedcub Robot](https://github.com/hooosberg/tedcub-robot)** | Real-physics `MuJoCo 3.3+` embodied agent workbench with 4 morphologies, 1mm strict verifier, 6-rule `SOP.md` anti-poisoning gate, and native `Gemini Robotics-ER` Tier-3 cache stack (`Python`, `MuJoCo`, `TypeScript`, `React`, `Hono`, `SQLite`) | `Apache-2.0` · [Overview](https://hooosberg.com/en/apps/tedcub-robot/) · [DOI `25362312`](https://doi.org/10.5281/zenodo.25362312) · [Release `v0.8.1`](https://github.com/hooosberg/tedcub-robot/releases/tag/v0.8.1) |

---

## Latest Research & Technical Reports

### [Why Maximizing KV-Cache Hit Rate Is Globally Suboptimal: Bounded Context Economics with Procedural Long-Term Memory](https://hooosberg.com/sop/report/)

Co-designing **[`SOP.md`](https://github.com/hooosberg/SOP.md)** (procedural memory & time-decaying routing) with **[`Tedcub`](https://github.com/hooosberg/tedcub)** (bounded context rollover & prefix freezing), evaluated across **3,241 live execution steps** (*Dec 2026* · [CERN Zenodo DOI: `10.5281/zenodo.25184179`](https://doi.org/10.5281/zenodo.25184179) · [Web Edition](https://hooosberg.com/sop/report/) · [EN Paper](https://github.com/hooosberg/SOP.md/blob/main/paper/SOP_Tedcub_Technical_Report_EN.md) · [中文版](https://github.com/hooosberg/SOP.md/blob/main/paper/SOP_Tedcub_Technical_Report_CN.md)):

| Metric | Baseline | SOP.md × Tedcub v3.1 | Measured Impact |
|---|---|---|---|
| **Live Cross-Turn KV-Cache Hit Rate** | `0%` | **`87.0% – 88.4%`** | Byte-frozen `systemPrompt` + `60k/90k` U-curve rollover |
| **Uncached Input Tokens** | `100%` | **`-86.4% to -87.6%`** | Bounded context windows + 3-tier lazy schemas (`-71.1%` chat overhead) |
| **Mean Step Latency** | `8.30 s` | **`2.77 s`** | **`-67%`** latency reduction |
| **Cross-Segment Handoff Cost** | LLM Compaction | **`1 – 5 ms`** | Deterministic SQLite/JSONL handoff batons (`0` extra LLM calls) |
| **False Target Suppression (`trails.log`)** | `86.7%` | **`0.0%`** | Exponential half-life decay + `req:` gates (`<20 μs` evaluation) |

### [Tedcub Robot v0.8.1: Zero-Training Lifelong Procedural Memory, Deterministic Cerebellum, and Anti-Cheating Governance in Real-Physics MuJoCo](https://github.com/hooosberg/tedcub-robot/blob/main/docs/TECHNICAL_REPORT.md)

Extending **[`SOP.md`](https://github.com/hooosberg/SOP.md)** into a 5-layer isolated **MuJoCo 3.3+** embodied workbench (**[`Tedcub Robot`](https://github.com/hooosberg/tedcub-robot)**) across 4 real-physics morphologies (`so101_arm`, `diff_rover_arm`, `scout_lift_arm`, `bionic_quadruped`) and 4 progressive scenes, guarded by an independent **1mm strict physical verifier** and a **6-rule anti-poisoning gate** (*Dec 2026* · [CERN Zenodo DOI: `10.5281/zenodo.25362312`](https://doi.org/10.5281/zenodo.25362312) · [Technical Report (MD)](https://github.com/hooosberg/tedcub-robot/blob/main/docs/TECHNICAL_REPORT.md) · [PDF Edition](https://github.com/hooosberg/tedcub-robot/blob/main/docs/Tedcub_Robot_Technical_Report_v0.8.1.pdf) · [Product Overview](https://hooosberg.com/en/apps/tedcub-robot/)):

| Benchmark / Evaluation | Baseline | Tedcub Robot (+SOP.md) | Measured Impact |
|---|---|---|---|
| **Unknown `home_bedroom` Live A/B (`noisy_home`, 5 Seeds)** | `60.0%` (`3/5`) | **`100.0%` (`5/5`)** | **`+40.0 pp`** strict pass rate; steps `24.8 → 9.6` (**`-61.3%`**); collisions **`-100%`** (`0.0`); cost **`-52.3%`** |
| **`Tedcub Robot Bench` Track 1 (3-Way Ablation, 10 Tasks)** | `0.0%` bare / `20.0%` harness | **`70.0%` (`7/10`)** | Deterministic ~43s offline micro-benchmark (`0` LLM cost, `0` collisions) |
| **`Tedcub Robot Bench` Track 2 & 3 (Reflex & Anti-Poisoning)** | Unfiltered writeback | **`100%` (`26/26` cases)** | `8/8` poisoned writes blocked, `4/4` valid passed, `8/8` 4-layer fault attribution |
| **Native `Gemini Robotics-ER` Stack (Tier-3 Cache)** | Uncached multimodal | **`80.9%`** cache hit | Dynamic `thinking_level` + rolling image-frame pruning, `0.0` collisions |

---

## Technical Stack & Contact

- **Agent Systems & Robotics**: Context Engineering, KV-Cache Optimization, Procedural Memory (`SOP.md`), Local Tool-Calling Fine-Tuning (`bf16` LoRA, `Q4_K_M` GGUF), Anti-Poisoning Writeback Gates, Embodied AI & Real-Physics Simulation (`MuJoCo 3.3+`, `Gemini Robotics-ER`), DAG Orchestration, MCP (`stdio` & HTTP RPC), `PreToolUse` Guardrails, Execution Sandboxing
- **Languages & Runtimes**: `TypeScript`, `Python` (`MuJoCo`, zero-dep stdlib), `Swift` / `SwiftUI` (`AppKit`, `Apple MLX`, `Apple Neural Speech`, `ScreenCaptureKit`, `CoreMediaIO`), `React`, `Node.js`, `Hono`, `SQLite`, `Ollama`, `Chrome MV3`
- **Infra & Distribution**: `Cloudflare Pages / D1`, `Ed25519` offline signing, macOS Code Signing & Notarization, `GitHub Actions`, `Homebrew Tap`, `PyPI`, `Hugging Face`, `Official MCP Registry`
- **Contact**: [`zikedece@proton.me`](mailto:zikedece@proton.me) · [hooosberg.com](https://hooosberg.com/) · [X (@hooosberg)](https://x.com/hooosberg)
