<picture>
  <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg">
  <img src="header-light.svg" alt="Benjamin Hammans. I build software. Then I make it prove itself." width="100%">
</picture>

## Projects

### [secure-llm-ingestion](https://github.com/binyakil/secure-llm-ingestion)

[![Tests](https://github.com/binyakil/secure-llm-ingestion/actions/workflows/security.yml/badge.svg)](https://github.com/binyakil/secure-llm-ingestion/actions)

**The problem:** an AI that reads text from strangers can be tricked by that text.

**What I built:** a pipeline that never takes the model's word for it. Every answer has to fit a strict format, every quote has to appear word for word in the source, and unclear cases go to a person.

**The proof:** 157 automated tests, including prompt injection cases, and a [threat model](https://github.com/binyakil/secure-llm-ingestion/blob/main/security/THREAT-MODEL.md) with the known limits written down.

`Node.js` `n8n` `Keycloak` `Docker` `GitHub Actions`

### [trading-backtest-engine](https://github.com/binyakil/trading-backtest-engine)

**The problem:** a trading backtest can look profitable because of trades no real bot could have made.

**What I built:** a backtest engine with a reality check. It replays the market data my bot recorded and compares the result with the bot's own trade log.

**The proof:** that comparison exposed a hidden error in my own engine, which was using prices from before the signal existed. Once I fixed it, none of the 216 settings I tested made a profit on that data. The comparison is now one of 15 automated tests, and the [full investigation](https://github.com/binyakil/trading-backtest-engine/blob/main/docs/forward-vs-backtest.md) shows how I ruled out the other explanations.

`Python` `pandas` `Flask`

### [digital-loyalty-card](https://github.com/binyakil/digital-loyalty-card)

**The problem:** paper stamp cards get lost, and an app for every café is too much to ask.

**What I built:** a prototype of a stamp card that needs no app, no account and no name. Staff scan it, and owners see their visits on a dashboard. Bookings are never overwritten, so every correction stays visible.

**The proof:** 257 automated tests. In one of them, ten simultaneous scans give exactly one stamp. The [showcase](https://github.com/binyakil/digital-loyalty-card) has a short demo, the code is private.

`TypeScript` `Hono` `PostgreSQL` `Drizzle`

## Background

- **Work:** student software engineer at Lorenz Huber Software, March to December 2025. Node.js, React, PostgreSQL and GitLab CI/CD on a live product.
- **Bachelor's thesis:** how people can verify payments themselves instead of trusting someone, using Bitcoin as the example.
- **Languages:** German, English, Spanish, some Arabic.

## How I work

AI agents write much of my code, and they work under a written standard of my own:

- **"Done" is defined first.** Larger work starts with criteria someone else could check.
- **Proof over promises.** A result counts when I can open it, rerun it or recalculate it.
- **Builders don't grade themselves.** Larger work is reviewed by an agent that had no part in it.
- **Any risky steps stay with me.** Nothing gets published, paid for or irreversibly changed without my explicit yes.
