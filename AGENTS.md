# stock_analyse · Agent instructions

This repo vendors the **stock-deep-analyzer** Cursor plugin (UZI-Skill) so Cloud Agents can run A-share / HK / US deep analysis without a marketplace install.

## Plugin location

- Plugin root: `.cursor/plugins/stock-deep-analyzer`
- Upstream: https://github.com/wbh604/UZI-Skill (MIT) — see `.cursor/plugins/stock-deep-analyzer/SOURCE.md`
- Python entry: `python .cursor/plugins/stock-deep-analyzer/run.py <ticker> --no-browser`
- Full playbook: `.cursor/plugins/stock-deep-analyzer/AGENTS.md`
- Core workflow: `.cursor/skills/deep-analysis/SKILL.md`

Always `cd` to `.cursor/plugins/stock-deep-analyzer` before running plugin Python.

## First-time setup

```bash
python3 -m pip install -r .cursor/plugins/stock-deep-analyzer/requirements.txt
# optional, for HTML report screenshots:
python3 -m playwright install chromium
```

Use the repo `.venv` when it exists:

```bash
.venv/bin/pip install -r .cursor/plugins/stock-deep-analyzer/requirements.txt
```

Step-by-step commands (collect vs LLM): `PIPELINE.md`.

## How to invoke

Use the `/stock-deep-analyzer:` prefix (short names do not always resolve):

| User says | Do this |
|---|---|
| `/stock-deep-analyzer:analyze-stock 贵州茅台` or "深度分析 00700.HK" | Two-stage deep path in `deep-analysis` skill (`stage1` → agent role-play → `stage2`) |
| `/stock-deep-analyzer:quick-scan 002273` or "快速看看" | `python run.py <ticker> --depth lite --no-browser` |
| "只采集 / 不要大模型 / 拉数据" | In this repo: `python -m portfolio.collect` (or `--quotes-only` / `--name 南方航空`). Writes `portfolio/collected/`. Does not call the plugin or an LLM. ETFs get quotes + baskets. |
| "66 评委 / 九大流派 / 不要大模型分析南方航空" | In this repo, no plugin, no LLM. Stepwise: `python -m portfolio.collect --name 南方航空 --quotes-only` then `python -m portfolio.collect --name 南方航空 --fundamentals` then `python -m portfolio.judges --name 南方航空`. One shot: `python -m portfolio.analyze --name 南方航空`. Engine lives in `portfolio/engine/`. ETF rows are skipped. |
| `/stock-deep-analyzer:dcf 600519` | DCF command in `.cursor/commands/dcf.md` |
| `/stock-deep-analyzer:scan-trap <ticker>` | Trap-detector skill |
| "分析 XXX" with no depth specified | Medium CLI path: `python run.py <ticker> --no-browser` |

Tickers: `600519.SH` / `002273.SZ` / `00700.HK` / `AAPL` / Chinese names.

## Rules

1. Do not invent prices, multiples, or financials. Use script output, cache JSON, or current public sources.
2. `--depth deep` requires the agent review loop (`agent_analysis.json` with `agent_reviewed: true`). Do not skip it.
3. Lite/medium may run CLI-only and summarize the HTML/JSON.
4. This Cloud Agent environment is often overseas. If East Money / akshare time out, say so, keep `_data_gaps.json`, and fall back to `yfinance` / public web sources. Optional `MX_APIKEY` improves A-share coverage (see `.cursor/plugins/stock-deep-analyzer/.env.example`). Never commit secrets.
5. Reports land in `.cursor/plugins/stock-deep-analyzer/skills/deep-analysis/scripts/reports/` (gitignored).

## Personal holdings

Canonical snapshot (date + cash + positions): `portfolio/HOLDINGS.md`. Machine copy: `portfolio/holdings.json`. CSV for `--portfolio`: `portfolio/holdings.csv`.

When the user says 我的持仓 / 我监控的票 / 拿一支我的股票, read `portfolio/HOLDINGS.md` first. **Shares are sticky:** do not change `shares` / 持仓 unless the user says they traded; mark to market with live price × shares. Ordinary-account total already includes cash; do not add cash on top. The 100-share 电力ETF博时 stub is not the 9% cash sleeve.

The assistant's separate simulated portfolio lives in `portfolio/simulated/HOLDINGS.md`, with machine copy `portfolio/simulated/holdings.json`. When the user says 你的持仓 / 你目前的持仓 / 你的当前持仓, “你的” refers to the assistant, so read the simulated portfolio. Do not interpret every generic mention of 当前持仓 as simulated, and never overwrite the user's real holdings with simulated trades.

虚拟仓的持仓对象是 `data/虚拟仓/`。用户明确说已成交，或要求执行虚拟交易时，从仓库根目录用持仓类记一笔，不要改 `portfolio/simulated/` 的份额来代替：

```python
from portfolio.holdings_book import open_holdings

book = open_holdings("虚拟仓")
book.trade(name="绿色电力ETF富国", side="买", shares=600, price=1.2)
book.trade(name="太古地产", side="卖", shares=1200, price=25.00)
```

`trade()` 会写入 `holdings.jsonl` 和 `ledger.jsonl`，一行一笔，包含日期、时间、中文名称、买或卖、份额、价格。卖光会去掉该持仓行。港币价格按账本里的汇率折进现金。上面两行是调用例子，不是待执行的委托。用户没说成交时不要调用 `trade()`。例外只有 portfolio-deep-analysis：虚拟仓里触发条件已经成立的操作当场记入，并同步到 `main`；没有成交时也把 `last_checked_at` 同步到 `main`。

用户质疑、追问亏损或问某一笔为什么成交时，只解释已经写定的规则和账本事实。不要因为质疑就修改买卖条件、阈值、份额或离场方式。交易策略只在用户明确要求改规则时才改。

客观信息与持仓类无关，按天放在 `data/info/<YYYY-MM-DD>/<代码>.json`。个股必填现价、昨收、财报、K 线；ETF 必填现价、昨收、IOPV、溢折价、前十大成分和成分报告期。缺一项则文件里 `ready` 为 false，不要分析这只。读写用 `portfolio.info_day`。

检查和分析的标的在 `data/info/universe.json`，用 `portfolio.info_day.universe()` 读取。手改这份名单，不要从虚拟仓或任何持仓账生成。仓位、现金和权重仍读选定的账本。

账本头可以有 `last_checked_at`，这是最后一次检查的时间。看完一本账即使不改份额，也调用 `book.mark_checked()`。不要把 `as_of`、`as_of_date` 或最近一笔交易说成最后检查。旧账本没有这个字段时，`last_checked_at()` 是空的。

**Display rule:** in user-facing replies and markdown tables, use Chinese names (科创人工智能ETF、电网设备ETF、绿色电力ETF、南方航空、纳斯达克ETF、黄金ETF、太古地产、长鑫科技、兆易创新、美的集团、红利ETF华泰柏瑞). Do not show ticker codes unless the user asks. Codes stay in `holdings.json` / CSV only. 电力ETF博时不在检查名单里。

Whenever the user asks to 看持仓 / 持仓情况 / 你的持仓 / 我的持仓, mimic the broker screenshot with this fixed column order: **名称｜今日盈亏｜成本价｜现价｜持仓金额｜持仓量｜仓位**. Show today's P&L as amount and percentage when both are available. Today's P&L means `(current price - previous close) × shares`, never cumulative holding P&L. If a valid live price or previous close is unavailable, show `暂不可用` and disclose the quote timestamp/fallback; never substitute cumulative P&L. Include cash and total assets after the positions, remembering that cash is already included in total assets. Use HKD for Hong Kong price/P&L fields and the stated FX rate only for portfolio value and weight.

盘中监控先按 `data/info/universe.json` 打出全部监控项目的价格表，列是 **名称｜现价｜涨跌｜涨跌幅｜较上轮**。涨跌和涨跌幅相对昨收；较上轮是现价减上一轮现价。港股价格和涨跌用港元。没有有效现价或昨收时写 `暂不可用`。这张表不是持仓表，不写持仓金额和仓位。表后再写这一轮相对上一轮、以及相对今早开盘的分时变化：谁在延续、谁在回吐、谁横住。只有价格突破当日走势、本周高低或本月高低时，才单独写这段趋势，并配一次检索到的公开时事；没有突破就不要配时事，也不要编新闻。看持仓仍用上面的券商表。

每天北京时间 16:20 的收盘综合分析按 `.cursor/skills/portfolio-deep-analysis/SKILL.md` 第 9 节。交易日先按完整日收盘检查虚拟仓，再按检查名单写月K、周K、日K和今日走势，并结合当天的市场新闻、国内政治和国际政治做评价和预告。休市日仍发报告，不做买卖。同一轮还要对照 `data/monitor/chip-export-watch.md` 看美国对华芯片出口管制有没有新进展，有重要消息就告诉用户。

ETF/LOF rows are baskets, not single stocks. Do not run the 65-judge equity pipeline on them; analyze the index + top holdings instead.
