# Project Guide

`arbitrage-public` is a public, safety-first version of an Ethereum arbitrage
prototype. The original project explored pending-transaction listening and
swap-triggered arbitrage behavior around Uniswap V2-style contracts.

The current public repository is not presented as a profitable or production
ready trading system. It is organized so the old prototype can be studied,
dry-run tested, and refactored without accidentally signing or submitting live
transactions.

## Main Components

- `sdk/TradeInit`: preserved legacy traffic-generation scripts and browser demo.
- `sdk/ArbitrageProject/version2.0/client`: Go pending-transaction listener and
  strategy code.
- `sdk/ArbitrageProject/version2.0/back-end/express-backend`: Express backend
  that builds dry-run plans by default and only sends transactions when live mode
  is explicitly enabled.

## Current Repository Position

The current work is conservative by design:

- it does not rewrite the arbitrage algorithm;
- it does not claim real-chain profitability;
- it does not treat the legacy browser demo as a supported frontend;
- it keeps default commands isolated and dry-run-first;
- it records unproven areas instead of silently treating them as done.

## Network Context

The historical prototype targeted Rinkeby and Uniswap V2. Rinkeby and Goerli are
legacy/deprecated testnets, and current docs use Sepolia only as an application
level testnet example. A real live run still requires user-provided RPC URLs,
funded accounts, deployed contract addresses, and a separate validation plan.

## Documentation Relationship

The wiki is a readable project guide. The repository README and in-repo docs are
still the source of truth for exact commands, tests, and safety checks.
