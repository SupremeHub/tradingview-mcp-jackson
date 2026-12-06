# Deep Dive — TradingView MCP Jackson (this fork)

Reviewed 2026-12-06 on branch `ccr-fbcfad44-iaq5do` (HEAD `5d6d7bc`).
Scope: (1) the Claude ⇄ TradingView MCP workflow, (2) the trading strategy / live scalper, (3) what to fix or add next.

> The Instagram reel that started this could not be opened from the cloud session (Instagram is blocked here and needs a login), so this review is based on the repo itself. That repo is the fork shown in Lewis Jackson's YouTube/IG content: TradingView, Claude Code, and a BitGet auto-trader.

---

## TL;DR

| Area | Verdict |
|---|---|
| MCP bridge (81 tools, CDP → TradingView Desktop) | Solid and well structured. It reads data and controls the chart. Good for analysis and Pine dev. |
| Morning brief + `rules.json` | Useful habit loop. The data it gathers is thin, and the LLM does all of the interpretation. |
| `scalper-run.js` (live BitGet trading) | **Not safe to run with real money.** It has no stop loss, puts 90% of the balance on one trade, its indicators don't match TradingView, and its config contradicts what it actually does. After fees the expected value is negative. |
| Docs | Contradictory. The README says "nothing is sent anywhere", but the scalper sends signed orders to BitGet. CLAUDE.md says 68 tools; the code has 81. |
| Tests | 24/29 unit tests pass. The 5 failures are `pine_check` server-compile tests that need network access to TradingView (expected offline). |

---

## 1. How the system works

```
Claude Code ──MCP stdio──▶ src/server.js ──▶ src/tools/*.js (81 tools)
                                            └─▶ src/core/*.js ──CDP :9222──▶ TradingView Desktop (Electron)
CLI `tv …` ──▶ src/cli/commands/*.js ──▶ same src/core/*.js
scalper-run.js ──HTTPS (signed)──▶ api.bitget.com   ← separate, NOT part of the MCP server
```

- **Connection:** TradingView Desktop has to be started with `--remote-debugging-port=9222` (scripts in `scripts/launch_tv_debug_*`). Every tool runs JavaScript inside the chart page over Chrome DevTools Protocol. It reads internal objects such as `study._graphics._primitivesCollection…` for Pine lines, labels, tables and boxes.
- **Fragility:** these are undocumented internals. A TradingView Desktop update can break any tool without warning (the fork already had to fix `tv_launch` for v2.14+).
- **Tool families:** chart control, data reads (quote, OHLCV, study values, Pine graphics), Pine editor loop (`pine_set_source` → `pine_smart_compile` → `pine_get_errors`), replay trading (simulated), alerts, drawings, panes/tabs, batch, streaming (`tv stream …` JSONL), morning brief.
- **Strongest use cases:**
  1. Pine Script write/compile/fix loops.
  2. Reading what *custom* indicators draw (levels, labels, tables), which normal APIs can't see.
  3. Replay practice with P&L.
  4. Multi-symbol screenshot/OHLCV sweeps.
- **Skills/agents shipped:** `chart-analysis`, `multi-symbol-scan`, `pine-develop`, `replay-practice`, `strategy-report`, plus a `performance-analyst` subagent.

### Recommended daily workflow
1. Launch TradingView with the debug port and run `tv_health_check`.
2. `morning_brief` → Claude applies `rules.json` → `session_save`.
3. During the session, use `quote_get`, `data_get_study_values`, and `data_get_pine_lines`/`labels` with `study_filter`, plus `capture_screenshot`.
4. For strategy ideas: `pine-develop` skill → strategy tester → `strategy-report` / `performance-analyst`.
5. Practise in `replay_*` before risking capital.

---

## 2. Morning brief (`src/core/morning.js`)

**What it does:** for each watchlist symbol it switches the chart, waits a fixed 900 ms twice, then reads `getState` + `getStudyValues` + `getQuote`. Afterwards it restores the original chart and returns the raw readings plus your `bias_criteria` and `risk_rules`, with an instruction for Claude to write one line per symbol.

**Gaps:**
- **Thin input.** It doesn't read Pine lines, labels or levels, or an OHLCV summary. "KEY LEVEL" is therefore guessed by the LLM from indicator values, which invites made-up levels. Add `data.getOhlcv({summary:true})` and `getPineLines` per symbol.
- **Fixed sleeps.** 900 ms can be too short on slow loads and returns stale values from the *previous* symbol. Wait until the symbol and resolution match, and until study values change (`src/wait.js` already exists).
- **Single timeframe.** The example rules talk about "4H and daily", but the brief only scans `default_timeframe`.
- **Rules aren't enforced in code.** Bias is decided entirely by the LLM. For repeatable results, put numeric checks in code (e.g. `price > ema20`, `rsi < 60`) and let the LLM write only the narrative.
- **The current `rules.json` is the scalper demo config** (BTCUSDT, 1-minute), not a morning-brief config. Running `tv brief` today scans one symbol on the 1m chart.

---

## 3. The live scalper (`scalper-run.js`): detailed findings

The script runs 6 iterations, 10 s apart, on **XRPUSDT spot on BitGet** with real API keys from `.env`.
Signal: buy when `close > VWAP && close > EMA8 && RSI3 < 30`; sell when `close < VWAP && close < EMA8 && RSI3 > 70`.

### 3a. What the trade log shows (`safety-check-log.json`)
- Run 1 (2026-04-07 14:41): **BUY 7.07 USDT of XRP @ 1.3001** filled. All 5 following sell attempts were rejected by BitGet's anti-wash-trading lock (`0.0001111305XRP can be used at most`). The run ended **still holding XRP**, with no exit.
- Run 2 (14:44): six skips, no signal.
- The first entry is a 4H BTC "BLOCKED" safety check from a different, swing-style ruleset.

So the one live round trip never completed. The lock-retry logic added afterwards (`01c193a`) still retries the **same** quantity instead of the amount the error says is available. It also only waits about 36 s in total, while the log shows the lock lasting more than a minute.

### 3b. Correctness bugs
| # | Issue | Impact |
|---|---|---|
| 1 | **The script, `rules.json` and the banner disagree.** `rules.json` describes a green-candle momentum system with RSI(14) 30–70, 1% size and a **$3 max**. The code runs a VWAP/EMA8/RSI3 mean-reversion system and buys with **90% of the USDT balance**. The banner says "BTC Scalper" but it trades XRP. | The risk rules you wrote are never applied. |
| 2 | **No stop loss, no max loss, no kill switch, no dry-run mode.** Starting the script trades live immediately. | Unbounded downside on the position. |
| 3 | **RSI is a simple 3-bar gain/loss ratio, not Wilder's RSI.** VWAP is the last 30 one-minute candles, not session VWAP. The comment says "mirrors Pine Script", but it doesn't. | Signals won't match what you see on TradingView. |
| 4 | **Uses the still-forming 1-minute candle and re-evaluates it every 10 s.** | Signals flicker within a bar, and the 10 s cadence adds nothing. Indicators only change once a minute. |
| 5 | **Candle order is assumed, not enforced.** There's no sort by `ts`. | If the API ever returns newest-first, every indicator is computed backwards. |
| 6 | **State lives only in memory.** `holding` starts as `"usdt"` regardless of an existing XRP balance. If `getOrderFill` times out, `lastBuyXrpQty = 0` and the `>= 1` guard means it can **never sell**. | Positions get stranded (this is what happened in run 1). |
| 7 | `request()` has no timeout and runs `JSON.parse` on any body, so an HTML error page or an empty reply crashes it mid-position. | Crash while holding a position. |
| 8 | `.env` is read with `readFileSync` and no existence check. Missing keys aren't validated. | Confusing failures. |
| 9 | `safety-check-log.json`, with real order IDs and balances, is **committed to git**. | Leaks trading activity if the repo is public. |

### 3c. The economics
- BitGet spot taker fee is about **0.1% per side, so 0.2% per round trip**. Market orders pay taker fees.
- Price moves in the log over 10–60 s were **0.00–0.08%** (1.3001 → 1.2990).
- A 10 s or 1 min scalp therefore has to beat 0.2% plus spread on every trade just to break even. With RSI(3) extremes on 1-minute bars, the expected value is **clearly negative after costs**. This is a demo of plumbing, not a strategy.

### 3d. If you want to keep live execution, minimum bar
1. `DRY_RUN=true` by default. Live mode needs an explicit flag and a confirmation.
2. Read sizing and limits from config (`max_usd`, `max_daily_loss`, `max_trades`) and refuse to start if they're missing.
3. Reconcile state from real balances and open orders at start-up. Persist state to disk.
4. Hard stop and take-profit (OCO or exchange-side trigger orders), not time-based exits.
5. Compute signals on **closed** candles only, with Wilder's RSI and session-anchored VWAP. Better still, generate signals in Pine and send them out with `alert_create` webhooks, so chart and bot can't diverge.
6. Backtest in the TradingView strategy tester, **with commission set to 0.1%**, then run `replay_*` forward tests, then paper-trade, then use tiny live size.
7. Use maker (limit, post-only) orders where possible to cut fees.
8. Add `safety-check-log.json` and other trade logs to `.gitignore`.

---

## 4. Repo hygiene and documentation

- README says "No external network calls — everything runs locally" and "Nothing is sent anywhere". That's true for the MCP server, **false for `scalper-run.js`**. Scope the claim or move the scalper into `examples/` with a warning.
- CLAUDE.md says **68 tools**; the README and the code (`src/tools/*.js`) have **81**. Update CLAUDE.md, which Claude reads on every session.
- `rules.json` (the live scalper config) and `rules.example.json` (the swing config) serve two different programs. Split them: `rules.json` for the brief, `scalper.config.json` for the bot.
- `scripts/subscribe-prompt.cjs` (an animated banner) is promo content. Harmless, but not part of the tool.
- Tests: `npm run test:unit` gives 24 pass and 5 fail. All failures are `pine_check` hitting TradingView's compile server, which is unreachable from a sandbox. E2E tests need a live TradingView instance.

---

## 5. Prioritised next steps

1. **Stop or disable live trading** until §3d items 1–4 are done. Check the BitGet account for the XRP left over from run 1.
2. Fix the docs: README network claim, tool count in CLAUDE.md, split configs.
3. Morning brief v2: add OHLCV summary and Pine levels, multiple timeframes, rule checks in code, and waits on chart readiness instead of fixed sleeps.
4. Port the VWAP/EMA8/RSI3 idea to a Pine **strategy** and backtest it with realistic commission (the `pine-develop` and `strategy-report` skills already cover this loop).
5. If it survives the backtest, use TradingView alerts and webhooks feeding a hardened executor, not a separate re-implementation of the indicators.

*Not financial advice. This is a code and risk review.*
