# Welcome to the arbitrage-public wiki!👋
![](https://github.com/SleepyLGod/SleepyLGod/blob/main/icons/header_1.png)

## Current Documentation

This wiki preserves the original project notes and adds current safety-focused
pages for the public repository. The original prototype explored Ethereum
arbitrage around TradeInit traffic generation, a Go pending-transaction listener,
and an Express backend for swap execution.

The current public repository is documented as a dry-run-first, isolated, and
refactorable prototype. It does not claim real-chain profitability or production
trading readiness.

## Start Here

- [Project Guide](Project-Guide): current project overview, component map, and
  repository status.
- [Safety Model](Safety-Model): dry-run defaults, live-mode preconditions,
  secrets handling, and local EVM boundaries.
- [Running and Testing](Running-and-Testing): Docker-only setup, safe test
  command, and workspace pollution checks.
- [Refactor Status](Refactor-Status): what has been made safer, what remains
  intentionally unchanged, and recommended next checkpoints.

## Preserved Historical Notes

The older wiki pages are kept for project history and context. Some commands in
those pages describe the original prototype workflow and are no longer the
recommended public-safe entrypoints.

- [Docs English Version](Docs-(English-Version))
- [Docs 简体中文](Docs-(简体中文))
