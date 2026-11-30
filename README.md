# Trading Lab — 量化与价格行为本地学习工作台（AI 开发任务书模板）

**中文** | [English](./README.en.md)

> 一份专为 **AI 编程助手（Codex / Claude Code / Antigravity / Cursor）** 设计的完整工程任务书：直接把仓库内的 `CODEX_TASK.md` 交给 AI，即可在本地一键构建并部署一套**零行情费用、不绑死模型与品种、防未来函数、开箱即用**的量化与主观日内交易学习系统。

---

## 🤖 一键交给任意 Agent 的超简短指令

克隆本仓库后，在项目目录打开你的 AI 编程工具（Codex / Claude Code / Antigravity / Cursor），**直接复制发送下面这段话即可开始构建与本地运行**：

```text
请阅读根目录的 CODEX_TASK.md，严格按照 Phase 1 的要求在当前目录完成全栈开发、核心测试与本地部署，并在完成后执行 setup 与 start 脚本把网页跑起来给我访问地址。
```

如果你想顺手换成自己的品种、模型或语言，可以在后面加一句，例如：
* *“（补充：我想重点练 BTCUSDT / A 股，AI 默认接本地 Ollama，界面用英文。）”*

---

## ✨ 核心设计亮点（开源通用版）

* **不绑死交易品种**：内置通用 `configs/instruments.json` 品种配置体系。默认以黄金 `XAUUSD`（Dukascopy 免费下载）为示例，同时也预置 `EURUSD`、`BTCUSDT`、`ES / A 股指数` 模板，并支持在网页内直接拖拽导入任意品种的本地 CSV / Parquet 分钟线。
* **不绑死 AI 服务商（支持 0 元全离线）**：采用 **OpenAI-Compatible 通用接口** + 可选 Gemini 适配。无论你用的是 **DeepSeek、OpenAI、Claude 网关、Qwen、GLM、OpenRouter**，还是本地免费运行的 **Ollama / LM Studio**，在网页设置页填入 `Base URL + API Key + Model` 即可使用；即便不配任何 AI Key，看课、盲测练图、模拟下单与量化回测也 100% 离线可用。
* **端口与环境防冲突**：默认监听 `http://127.0.0.1:8765`，启动脚本会自动探测端口是否被占用，若冲突则自动递增寻找空闲端口（`8766–8780`）并自动打开对应浏览器地址；同时覆盖 Windows（`.bat`）与 macOS / Linux（`.sh`）。
* **严格防未来函数（只测核心，拒绝过度防御）**：
  * 后端时钟严格截断盲测回放，前端拿不到未来 K 线；
  * 多周期聚合严格因果，未收盘高周期只由已到达的低周期合成；
  * 量化研究引擎确保特征前缀不变性与时间顺序切分（Out-of-Sample），内置 5 个跨品种经典实验（R001–R005）。
* **低阻力人性化界面**：
  * 5 个核心页面（工作台 / 课程中心 / 交易训练室 / 量化实验室 / 笔记与复盘）+ 全局右侧「AI 导师」抽屉；
  * 训练室支持键盘快捷键（`Space` 推进、`1-5` 切周期、`B/S/C` 快捷下单平仓）与**按单笔风险%自动算手数**。

---

## 🚀 本地使用步骤

### 1. 克隆本仓库
```bash
git clone https://github.com/Linertia/trading-lab-spec.git
cd trading-lab-spec
```

### 2. （可选）按需定制 `CODEX_TASK.md`
如果你有明确偏好，可先打开 [`CODEX_TASK.md`](./CODEX_TASK.md) 第 1 节微调：
* 替换默认示例品种（如改为加密货币 `BTCUSDT`、外汇 `EURUSD` 或股票指数）；
* 调整账户基准币种与初始资金（如 `5,000 CNY` 或 `1,000 USD`）；
* 增删第 1 节的参考教学来源。

### 3. 交给 AI Agent 自动生成并启动
把上方的**「一键交给任意 Agent 的超简短指令」**发给你的 AI 编程工具。生成完毕后，日常使用只需运行：
* **Windows**：双击或运行 `start.bat`（停止运行 `stop.bat`）
* **macOS / Linux**：运行 `./scripts/start.sh`（停止运行 `./scripts/stop.sh`）

---

## 📁 仓库文件说明

* [`CODEX_TASK.md`](./CODEX_TASK.md) — 完整 AI 开发任务书（含架构、通用数据契约、防未来函数规则、13 个课程专题、5 个通用实验与精简测试规范）
* [`.gitignore`](./.gitignore) — 防止密钥、本地数据库、行情缓存等隐私或大文件误提交
* [`LICENSE`](./LICENSE) — MIT 开源协议

---

## ⚠️ 免责声明

本项目仅用于**个人量化研究、历史回放训练与技术学习**，不包含任何实盘自动交易接口，也不构成任何投资建议。历史回测与模拟表现不代表未来收益。
