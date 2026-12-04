> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Stock Sentinel

[![CI](https://github.com/hqh0421/stock-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/hqh0421/stock-sentinel/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](docker/Dockerfile.local)

A self-hosted monitoring and decision-support system for China A-shares: market monitoring, strategy backtesting, trade bookkeeping, performance review, and a ReAct-based AI analysis agent. Runs locally or on a private server, with all data fully in your own hands.

> For learning and research only — nothing here constitutes investment advice.

![Overview dashboard](screenshots/dashboard.png)

> All screenshots below are anonymized examples. They contain no real holdings, watchlists, accounts, or credentials.

## Try it in 5 minutes

1. Download `stock-sentinel-portable-win64-*.zip` from [Releases](https://github.com/hqh0421/stock-sentinel/releases), extract it, and double-click `start_portable.bat` (no Python or Docker needed).
2. On first run, a random login password is printed in the window; you can change it by opening the `.env` file in the extracted folder with Notepad.
3. Open `http://localhost:8888/` in your browser. After logging in, the Overview Dashboard shows your watchlist quotes; add an A-share ticker you follow (e.g. `600519.SH`) under Watchlist.
4. Go to Four-Pool Configuration to assign each holding to a pool — the system turns your own position rules into **gates that will not let a buy through**.
5. To have the AI help with your review, first enter your own LLM API key under System Settings (or use an environment variable), then ask questions in the Analysis Advisor. All data stays on your machine.

See the next section for the full feature set; more screenshots: [Watchlist](screenshots/watchlist.png) ·
[Four-Pool Configuration](screenshots/pools.png) · [Strategy Factor Library](screenshots/factors.png) ·
[Agent Orchestration](screenshots/agent.png) · [Analysis Advisor](screenshots/advisor.png) ·
[System Settings](screenshots/settings.png) · [Toolbox](screenshots/toolbox.png).

## Features

- **Real-time quotes**: automatic failover across multiple data sources (Tencent → Xueqiu → Eastmoney → AkShare snapshot → optional Xingyao Shuzhi fallback), with circuit breaking and health-status display
- **Watchlist management**: groups, notes, a real-time quote table, intraday mini-charts, and a per-stock detail drawer (candlesticks / indicators / holdings / strategy signals)
- **Monitoring and notifications**: a server-side scheduler checks in during trading hours (alerts are pushed even with the browser closed); optional channels include DingTalk, Feishu, WeCom, and email (all off by default, enable as needed); signals can be pushed after AI review
- **Strategies and backtesting**: expression-based strategies (safe evaluation against an AST whitelist), factor validity testing (IC/ICIR, layered backtests, out-of-sample walk-forward), next-open matching backtests (with fees, slippage, and compounded equity curves), and portfolio risk controls (range position / volatility targeting / drawdown guardrails / concentration)
- **Trade bookkeeping**: per-trade entries (buys amortize cost, sells recover proceeds), realized P&L summaries, and performance reviews (equity curve / max drawdown / Sharpe / win rate / excess return vs. CSI 300)
- **AI Agent**: a lightweight ReAct layer with 30+ semantic tools that dispatch to existing services, covering 6 scenarios (analysis advisor / signal review / post-market review / sell decisions / strategy diagnostics / position risk), streaming tool-call traces over SSE; buy and sell conclusions must first gather evidence before drawing a conclusion
- **Multi-user**: per-account isolation for watchlists / holdings / transactions / settings / strategies (SQLite), plus login brute-force protection (global failure counter + exponential backoff)
- **Operations**: daily hot backups and one-click restore of the database, alert history, operation audit logs, and data-source circuit-breaker alerts

## Architecture at a glance

```text
app/
  main.py                    # FastAPI 入口与中间件门禁
  routers/                   # API 路由（stock / company / auth / agent / ...）
  services/                  # 业务服务（行情聚合、回测、记账、监控调度、风控 ...）
  agent/                     # ReAct 运行时、场景提示词、工具注册表
  core/                      # 决策规则单一事实源、表达式安全求值、鉴权
  tools/                     # 可复用 CLI 工具脚本（行情 / 监控 / 自选）
frontend/                    # 单页看板（原生 JS，无构建步骤）
config/                      # *.example.json 模板 + 运行时生成/挂载的配置
docker/                      # Dockerfile 与 compose（本地运行）
tests
- 用户态数据存 SQLite `config/app.db`，首个注册用户为管理员；推荐用 CLI 建号：

```bash
python -m app.tools.cli.create_user alice
```

### 关于星耀数智（AmazingData）SDK

`app/services/sources/amazingdata_source.py` 是星耀数智官方 SDK 的可选适配器。
该 SDK 为商业授权、不在公共 PyPI，**本仓库不附带其 wheel**，删除
`docker/Dockerfile.local` 中安装 wheels 的两行也不影响构建与运行——
行情链路会自动降级到 腾讯 → 雪球 → 东财 → AkShare 兜底（SDK 导入为延迟加载，未安装时不影响其它数据源）。

## 开发与测试

```bash
python -m compileall -q app scripts tests          # 编译检查
for f in tests/test_*.py; do python -m unittest "tests.$(basename "$f" .py)"; done  # 逐模块单测
python scripts/verify_startup.py                   # 完整应用启动冒烟（隔离临时库）
python scripts/harden_secrets.py                   # 密钥泄露只读自检
```

测试在包导入阶段即把数据库路径重定向到临时目录，隔离是框架级的，不依赖人肉约定。
单测按模块逐个跑（而非一次 discover），避开已知的跨模块状态泄漏；CI 也是这么跑的。
贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)，安全问题见 [SECURITY.md](SECURITY.md)。

## 安全说明

- 登录口令来自环境变量 `APP_PASSWORD`；会话为 HMAC 签名 Cookie，改口令即吊销全部旧会话
- 登录失败全局计数 + 指数退避（5 次后 429），口令校验在线程池执行
- 敏感配置（模型 Key、钉钉 Webhook、雪球 Cookie）建议全部走环境变量；`scripts/harden_secrets.py` 可只读自检仓库中是否有密钥残留
- 默认纯 HTTP，对外暴露请自行加反向代理 + HTTPS

## License

[MIT](LICENSE)


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
