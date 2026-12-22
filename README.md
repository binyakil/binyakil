### Hi, my name is Benjamin

I build tools for trading research and automation, mostly in Python and Node, and I use AI agents heavily, with tests and guardrails that decide when the work is done.

**What I care about:** results that survive verification. A backtest has to match the paper bot on the same candles, and an LLM pipeline has to pass deterministic checks before it writes anything.

#### Projects

| | |
|---|---|
| [**trading-backtest-engine**](https://github.com/binyakil/trading-backtest-engine) | Parameter-sweep backtester for a crypto bot. A parity test against the bot's own paper log showed that the backtest's +0.33 R per trade was a look-ahead bug; with next-bar fills the backtest matches the paper bot's result. |
| [**secure-llm-ingestion**](https://github.com/binyakil/secure-llm-ingestion) | Zero-trust pipeline that extracts structured trade ideas from untrusted Telegram and YouTube text: input minimisation, prompt-injection policy and deterministic output validation, with an offline test suite and CI. |

#### How I work

- Tests before code, and a check that has to pass before anything counts as done
- Long-running AI agents for the grind, a human decision for anything that is public or costs money
- Small, reviewable changes and written decisions (issue notes, threat model)

#### Tools

Python · pandas · Flask · Node.js · n8n · GitHub Actions · Claude Code
