# Trading Lab — Local Quant & Price Action Learning Workbench (AI Task Spec)

[中文](./README.md) | **English**

> A ready-to-use engineering specification designed for **AI coding agents (Codex / Claude Code / Antigravity / Cursor)**. Hand `CODEX_TASK.md` to your AI agent and let it build and deploy a **zero-data-cost, model-agnostic, look-ahead-free** local web app for discretionary price-action training and quantitative backtesting.

---

## 🤖 One-Line Prompt for Any AI Agent

Clone this repository, open your AI coding tool in the project root, and paste this single prompt:

```text
Please read CODEX_TASK.md in the root directory, implement all Phase 1 requirements, run the core tests, and execute the setup and start scripts so I can open the local web app directly.
```

Want to customize it on the fly? Just append one sentence, e.g.:
* *"(Note: Focus on BTCUSDT / US equities, use local Ollama for AI, and build the UI in English.)"*

---

## ✨ Key Highlights

* **Asset-Agnostic (`configs/instruments.json`)**: Gold (`XAUUSD` via free Dukascopy historical bars) is only the default example. Built-in templates also cover `EURUSD`, `BTCUSDT` (24/7 crypto), and `ES` / equity indices, plus drag-and-drop CSV/Parquet import for any market.
* **Provider-Agnostic AI (Supports 100% Free Offline Mode)**: Uses a unified **OpenAI-Compatible** client (+ optional Gemini adapter). Plug in **OpenAI, DeepSeek, Claude gateways, OpenRouter, Qwen**, or **local Ollama (`http://127.0.0.1:11434/v1`)** at zero API cost. Even with no AI key configured, lessons, blind chart replay, paper trading, and backtesting work 100% offline.
* **Port Conflict Protection & Cross-Platform**: Defaults to `http://127.0.0.1:8765` and automatically probes `8766–8780` if the port is busy. Includes one-click scripts for both Windows (`setup.bat` / `start.bat` / `stop.bat`) and macOS/Linux (`scripts/setup.sh` / `start.sh` / `stop.sh`).
* **Strict Look-Ahead Bias Prevention**:
  * Backend replay clock strictly truncates future bars;
  * Causal multi-timeframe aggregation (forming higher-timeframe bars use only arrived lower-timeframe data);
  * Prefix-invariant feature engine with chronological train/validation (Out-of-Sample) splits and 5 built-in cross-asset experiments (`R001–R005`).
* **Low-Friction Workbench UI**:
  * 5 focused pages (Dashboard / Curriculum / Replay Studio / Quant Lab / Notes & Review) + a global **AI Tutor** side drawer;
  * Keyboard-first chart training (`Space` step forward, `1–5` switch timeframe, `B/S/C` quick order/close) and automatic position sizing by risk %.

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/Linertia/trading-lab-spec.git
cd trading-lab-spec
```

### 2. (Optional) Customize `CODEX_TASK.md`
Edit Section 1 of [`CODEX_TASK.md`](./CODEX_TASK.md) if you want to change the default asset, account currency (`CNY / USD / EUR`), initial balance, or reference creators.

### 3. Let your AI agent build & launch
Send the one-line prompt above to your AI coding agent. Once built, launch anytime with:
* **Windows**: `start.bat` (stop with `stop.bat`)
* **macOS / Linux**: `./scripts/start.sh` (stop with `./scripts/stop.sh`)

---

## 📁 Repository Files

* [`CODEX_TASK.md`](./CODEX_TASK.md) — Complete AI implementation spec (architecture, data contract, anti-leakage rules, 13-topic curriculum, 5 experiments, and lean test suite)
* [`.gitignore`](./.gitignore) — Keeps `.env`, local databases, market data caches, and build artifacts out of Git
* [`LICENSE`](./LICENSE) — MIT License

---

## ⚠️ Disclaimer

This project is strictly for **personal quantitative research, historical replay practice, and educational purposes**. It does not connect to live brokerage accounts or provide financial advice.
