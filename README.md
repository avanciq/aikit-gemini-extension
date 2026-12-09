# AIKIT for Gemini CLI

Gemini CLI extension for [AIKIT by Trading Checkup](https://tradingcheckup.com/aikit/?ref=sm.gh.gemini): dated, sourced exchange order rules (tick size, lot step, minimum size and value, fees, rate limits, error codes), an order pre-check, a trading error explainer and a fixed rule checker for trading-bot code.

**Facts and code checks only, not trade ideas or financial advice.** Nothing here places an order or asks for exchange keys.

## Install
```bash
gemini extensions install https://github.com/avanciq/aikit-gemini-extension
```
Then ask, for example: *"Check this OKX order: BTC-USDT-SWAP buy limit 0.001 at 50000.05"* or *"What does Binance error -1013 LOT_SIZE mean?"*

## What the extension adds
- MCP server `aikit` at `https://api.tradingcheckup.com/aikit/mcp` (streamable HTTP, no key needed to start).
- `GEMINI.md` context telling the model when to use each tool and to quote AIKIT's source URL, read date and receipt id.

## Tools
`list_venues` (free), `venue_facts`, `symbol_spec`, `check_order`, `explain_trading_error`, `prop_rules`, `check_bot_code`, `report_outcome`, `rate_this_tool`.

## Free use and credits
- No key: 10 calls a day per conversation. Free trial key, no sign-up (200 credits or 14 days): `curl -X POST https://api.tradingcheckup.com/v1/aikit/trial`
- Prepaid credits from US$5: https://tradingcheckup.com/pricing/?ref=sm.gh.gemini
- More examples: https://github.com/avanciq/aikit-examples

## Limits
Every fact carries an official source URL and a read date. Rules can change after they were read; a missing fact is reported as "not covered", never guessed. AIKIT does not check balances, permissions or open orders, and does not say whether to trade.

MIT licence.
