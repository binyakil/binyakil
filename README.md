<picture>
  <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg">
  <img src="header-light.svg" alt="Benjamin Hammans. I build software that checks before it trusts. The chart shows my own backtest promising a profit that the live paper test did not confirm." width="100%">
</picture>

I'm finishing my computer science degree at the University of Hamburg. I connect AI models to real workflows and build the checks that catch them when they're wrong.

**Open to full-time roles** in AI engineering, software testing or Bitcoin, from January 2027, in Vienna or remote.

## Projects

### [secure-llm-ingestion](https://github.com/binyakil/secure-llm-ingestion)

[![Tests](https://github.com/binyakil/secure-llm-ingestion/actions/workflows/security.yml/badge.svg)](https://github.com/binyakil/secure-llm-ingestion/actions)

**The problem:** an AI that reads text from strangers can be tricked by that text.

**What I built:** a pipeline that never takes the model's word for it. Every answer has to fit a strict format, every quote has to appear word for word in the source, and unclear cases go to a person.

**The proof:** 157 automated tests, including prompt injection cases, and a [threat model](https://github.com/binyakil/secure-llm-ingestion/blob/main/security/THREAT-MODEL.md) with the known limits written down.

`Node.js` `n8n` `Keycloak` `Docker` `GitHub Actions`

### [trading-backtest-engine](https://github.com/binyakil/trading-backtest-engine)

**The problem:** my backtest promised a clear profit. The same strategy lost money in a live paper test.

**What I found:** the engine was buying at a price from before the signal existed. Once I fixed that, the profit was gone.

**The proof:** an automated test now compares the backtest with the bot's own trade log. The [full story](https://github.com/binyakil/trading-backtest-engine/blob/main/docs/forward-vs-backtest.md) includes my wrong turns.

`Python` `pandas` `Flask`

## Background

- **Work:** student software engineer at Lorenz Huber Software, March to December 2025. Node.js, React, PostgreSQL and GitLab CI/CD on a live product.
- **Bachelor's thesis, in progress:** how people can verify payments themselves instead of trusting someone, using Bitcoin as the example.
- **Languages:** German, English, Spanish, some Arabic.

## How I work

I use AI agents such as Claude Code for much of the coding. Tests decide when something is done, and I decide what gets published.
