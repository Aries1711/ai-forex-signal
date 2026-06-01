# XAUUSD Signal Bot

> Autonomous H1-aligned trading signal bot for Gold (XAUUSD). Evaluates real market conditions against a strict 5-gate rule system every hour, then sends verbose status updates to Telegram with confidence and conviction scoring.

**Not a trading bot.** Does not execute trades. Sends signals; you stay the decision-maker.

---

## What it does

Every hour, on the H1 candle close, the bot:

1. **Fetches** XAUUSD multi-timeframe price data + correlated instruments (DXY, US 10Y, oil, BTC)
2. **Checks** 5 mandatory technical/macro gates derived from a documented trading plan
3. **Scores** 3 confluence bonuses (news sentiment, indicators, multi-timeframe alignment)
4. **Reasons** about hard gates via LLM (macro context, news favor, momentum validation)
5. **Grades** the setup: `A+` / `A` / `B-observed` / `no-setup`
6. **Sends** a structured Telegram message with per-signal confidence and overall conviction

## Why it exists

Most retail traders miss A-grade setups because they can't watch the chart 24/5. This bot watches for you — strictly applying a written ruleset that strips out emotion, FOMO, and decision fatigue. It will never tell you to enter a trade that violates the plan, regardless of how the chart looks.

The trader stays the decision-maker. The bot is the discipline.

## Architecture

- **Language:** Python 3.11+
- **LLM:** MiniMax M2.7 (OpenAI-compatible)
- **Scheduling:** APScheduler, H1-aligned (Mon–Fri)
- **Notifications:** Telegram Bot API
- **Deployment:** systemd service on VPS
- **Cost:** ~$7–10/month (VPS + LLM + free data sources)

## Key features

- ✅ **Rule-strict grading** — no overrides, no "almost" trades
- ✅ **Confidence + conviction marking** — every signal tagged 🟢/🟡/🟠/🔴 + ⭐⭐⭐⭐⭐
- ✅ **News blackout protocol** — auto-pauses during high-impact events (FOMC, NFP, CPI)
- ✅ **Full audit log** — every check appended to JSONL for review and analytics
- ✅ **`/check-reasoning` workflow** — paste any bot message into Claude for second opinion
- ✅ **Phased build** — runnable artifact at every phase; fail-fast development

## Status

**v1.0 — In active development.** Production deployment expected after 8-phase build plan completes.

Live results, performance metrics, and signal history will be published once the bot has accumulated a meaningful sample (target: 30 live signals).

## Disclaimer

This is a personal research project. Not financial advice. The author accepts no responsibility for trades taken based on bot signals. XAUUSD trading involves substantial risk of loss.

## License

MIT (or your preferred license — TBD)
