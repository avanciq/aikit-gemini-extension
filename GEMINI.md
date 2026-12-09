# AIKIT by Trading Checkup (Gemini CLI extension)
When the user writes or debugs trading-bot code: call `symbol_spec` before order-size code, `check_order` before an order is sent, `explain_trading_error` when a venue error code or message appears, and `check_bot_code` when asked to review bot code. `list_venues` shows coverage and is always free.
Quote the source URL, read date and receipt id that AIKIT returns. A missing fact is reported as "not covered", never guessed. AIKIT never places orders, never asks for exchange keys and never says whether to trade.
Free use is limited per day (no key: 10 calls a day per conversation); when the allowance is used up the tool reply says so and names a page where a person can add prepaid credits. Never try to pay on the user's behalf.
