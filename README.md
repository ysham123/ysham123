<p align="center">
  <a href="https://yosefshammout.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Yosef Shammout — AI Agent Infrastructure, Low-Latency Systems & Reproducible ML" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://yosefshammout.com"><img src="https://img.shields.io/badge/Portfolio-yosefshammout.com-0F172A?style=flat-square&logo=safari&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.researchgate.net/profile/Yosef-Shammout"><img src="https://img.shields.io/badge/ResearchGate-Yosef_Shammout-0F172A?style=flat-square&logo=researchgate&logoColor=2DD4BF" alt="ResearchGate" /></a>
  <a href="https://www.linkedin.com/in/yosef-shammout-6495a028a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="https://x.com/Yosef_Shammout"><img src="https://img.shields.io/badge/X-@Yosef__Shammout-0F172A?style=flat-square&logo=x&logoColor=E2E8F0" alt="X" /></a>
  <a href="mailto:yosefshammout123@gmail.com"><img src="https://img.shields.io/badge/Email-yosefshammout123@gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=818CF8" alt="Email" /></a>
</p>

---

Software engineer and undergraduate researcher in Computer Science at **Wayne State University** (B.S., Dec 2026), returning full-time to **Ford Motor Company** after two SWE internships building agentic AI prototypes and production Python data pipelines.

- **Research** — Studying how memory shapes long-horizon AI agent decisions. Led [**eICU-KG**](https://github.com/ysham123/eicu-kg-benchmark-artifacts), presented at the **AIDaR Workshop at NeurIPS 2026** in Paris.
- **Systems** — Building deterministic policy guardrails, verified multi-agent coding runtimes, local macOS AI tools, and low-latency **C++20 / Rust** engines.
- **Honors** — Finalist & invited presenter at the **Google × IBM AI Hackathon** ([Astra ERP](https://github.com/josephkhemmoro/astra-erp)); Wayne State Dean's List.

---

### Agent Infrastructure & Local AI

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**elytra-mcp**](https://github.com/elytra-labs/elytra-mcp) | Local hook guardrails (`allow` / `ask` / `hold` / `block`) for Claude Code, Codex, Grok, and Antigravity before commands run | `Python` `MCP` |
| [**Parallax**](https://github.com/ysham123/Parallax) | Verified multi-agent coding teams with isolated workers, cross-provider review, and check gates tied to exact patch versions | `Python` `TypeScript` |
| [**Mirage**](https://github.com/ysham123/Mirage) | Deterministic YAML policy gateway for runtime AI agent enforcement and CI gating — zero LLMs in the decision loop ([`mirage-ci`](https://pypi.org/project/mirage-ci/)) | `Python` `FastAPI` |
| [**inference-gateway**](https://github.com/ysham123/inference-gateway) | Rust LLM inference gateway with adaptive batch admission, OpenAI-style streaming chat, and reproducible latency benchmarks | `Rust` `Python` |
| [**Arena-Intelligence**](https://github.com/ysham123/Arena-Intelligence) | Defense autonomy simulation, asynchronous reasoning agents, evidence-linked review, and deterministic replay ([`v0.2.0`](https://github.com/ysham123/Arena-Intelligence/releases/tag/v0.2.0)) | `C++20` `Python` `React` |
| [**imnotpayingforwisprflow**](https://github.com/ysham123/imnotpayingforwisprflow) | Free local macOS voice dictation — double-tap `Fn`, transcribe with Whisper + Qwen, paste cleanly with zero API keys ([`v1.3.0`](https://github.com/ysham123/imnotpayingforwisprflow/releases/tag/v1.3.0)) | `Swift` `macOS` |
| [**Aspira**](https://github.com/ysham123/Aspira) | Open-source macOS-first workspace for multi-model conversations and reviewable actions | `TypeScript` `React` |

### Research, Safety Audits & Reproductions

| Project | What it investigates | Stack |
| :--- | :--- | :--- |
| [**eicu-kg-benchmark-artifacts**](https://github.com/ysham123/eicu-kg-benchmark-artifacts) | **NeurIPS '26 AIDaR** · Leakage-audited clinical KG benchmark separating aggregate vs. long-tail medication-concept ranking | `Python` `PyKEEN` |
| [**under-watch**](https://github.com/ysham123/under-watch) | Can learned monitors catch a hidden saboteur in cooperative multi-agent RL — and what happens when the saboteur adapts? | `Python` `JAX` `GNN` |
| [**reputation-gaming-control**](https://github.com/ysham123/reputation-gaming-control) | *Pricing the Memoryless Assumption* — paired robustness audit of stateful deployment monitors against attackers with memory | `Python` `NumPy` |
| [**chinchilla-refit**](https://github.com/ysham123/chinchilla-refit) | Optimizer sensitivity (4,500 starts) and 1,000-sample bootstrap uncertainty on published Chinchilla scaling-law runs | `Python` `SciPy` |
| [**EDGS**](https://github.com/ysham123/EDGS) | From-scratch NumPy reproduction of correspondence-based 3D Gaussian Splatting initialization ([arXiv:2504.13204](https://arxiv.org/abs/2504.13204)) | `Python` `NumPy` |
| [**ARVR**](https://github.com/ysham123/ARVR) | *3D Privacy Shields for AR* — redacting screens in moving-camera video by anchoring blur in 3D via COLMAP | `PyTorch` `COLMAP` |

### Quantitative Systems & Market Microstructure

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**pitstore**](https://github.com/ysham123/pitstore) | Bitemporal, point-in-time time-series store with memtable/segment storage, WAL crash recovery, and Python bindings | `C++20` `Python` `CMake` |
| [**backtest-audit**](https://github.com/ysham123/backtest-audit) | Selection-bias & backtest overfitting suite: PSR, DSR, PBO (CSCV), White's Reality Check, and Hansen's SPA test | `Python` `NumPy` |
| [**itchlob**](https://github.com/ysham123/itchlob) | NASDAQ TotalView-ITCH 5.0 feed handler, L3 order book reconstruction, and parity-tested price-time matching engine | `C++20` `Python` |
| [**Real-time-market-data-dashboard**](https://github.com/ysham123/Real-time-market-data-dashboard) | Live WebSocket + React market terminal streaming conflated L2/L3 order book snapshots over `itch-lob` | `TypeScript` `Python` |
| [**Confidence-Gated-Order-Flow-Signal**](https://github.com/ysham123/Confidence-Gated-Order-Flow-Signal) | Leakage-safe short-horizon order-flow signal with measured inference latency budgets on live exchange feeds | `Python` `Polars` `ONNX` |

---

### Core Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | `Python` · `C++20` · `Rust` · `TypeScript` · `Swift` · `SQL` · `Solidity` |
| **ML & Research** | `PyTorch` · `JAX` · `PyKEEN` · `ONNX Runtime` · `scikit-learn` · `NumPy` · `SciPy` · `Polars` |
| **Systems & Infrastructure** | `FastAPI` · `React` · `PostgreSQL` · `Airflow` · `Snowflake` · `Docker` · `CMake` |
| **Agent Engineering** | `MCP` · `Claude Code` · `Codex` · `Agent Hooks` · `Deterministic Replay` |

<details>
<summary><strong>More repositories</strong> — applied ML, fundamentals from scratch, Solidity, and weekend builds</summary>
<br />

- [**Myndra**](https://github.com/ysham123/Myndra) — Multi-agent orchestrator and PPO MARL testbed over hybrid shared memory
- [**classical-ML**](https://github.com/ysham123/classical-ML) — End-to-end scikit-learn & time-series projects plus NumPy algorithms from scratch
- [**dummyML**](https://github.com/ysham123/dummyML) — Character-level GPT from scratch in ~130 lines of PyTorch
- [**LLM-Walkthrough**](https://github.com/ysham123/LLM-Walkthrough) — Karpathy's *Neural Networks: Zero to Hero* unified into one 10-stage codebase
- [**Uniswap**](https://github.com/ysham123/Uniswap) — `VolumeTierHook`: Uniswap v4 hook for cumulative volume-based fee discounts (Solidity / Foundry)
- [**connect4-Hard-mode**](https://github.com/ysham123/connect4-Hard-mode) — *OVERDROP*: tactical online multiplayer Connect 4 ([live](https://overdrop.vercel.app))
- [**Quantum-Enhanced-DQN-Agent**](https://github.com/ysham123/Quantum-Enhanced-DQN-Agent) — Hybrid classical-quantum Deep Q-Network agent
- [**VisionAssist**](https://github.com/ysham123/VisionAssist) — Real-time BLIP camera image captioning with voice interaction
- [**raydx-backend**](https://github.com/ysham123/raydx-backend) & [**raydx-frontend**](https://github.com/ysham123/raydx-frontend) — Chest X-ray pneumonia detection REST API (Flask / MobileNetV2) and React client

</details>

---

<p align="center">
  <sub>Full case studies, interactive walkthroughs, and research notes at <a href="https://yosefshammout.com"><strong>yosefshammout.com</strong></a></sub>
</p>
