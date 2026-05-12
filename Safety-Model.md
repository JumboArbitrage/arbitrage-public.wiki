# Safety Model

The public repository defaults to dry-run mode. Dry-run mode builds a redacted
execution plan and must not sign transactions, print raw signed transactions, or
send anything to a chain.

## Live Mode Preconditions

Live chain writes require both explicit signals:

- `LIVE_TRADING=1`
- Docker Compose `--profile live`

The backend also requires runtime configuration for RPC URLs, account addresses,
private keys, chain ID, contract addresses, gas limit, and trade amounts. The Go
listener refuses to start without live mode and RPC URLs.

## Secrets

Real secrets should stay out of the repository. `.env.example` is a template; it
keeps live values empty. Do not commit private keys, provider tokens, generated
wallet files, or raw serialized signed transactions.

This cleanup covers the current working tree only. It does not rewrite git
history. If any historical key was real, rotate it with the provider or wallet
owner before using the project again.

## Local EVM Boundary

The optional local EVM integration test uses Anvil, mock contracts, and public
test accounts. It is useful for checking backend transaction construction,
signing, submission, approval failure, and approval success without real funds.

It is not evidence of real DEX profitability, real mempool behavior, or public
network compatibility.

## Sell Approval Boundary

Sell requests use `swapExactTokensForETH`. Before live sell use, the buy-out
account must approve the configured router to spend the configured test token.
The backend does not automatically send approval transactions.
