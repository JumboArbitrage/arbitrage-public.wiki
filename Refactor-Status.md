# Refactor Status

The current repository has been moved toward a safer public shape without
rewriting the trading strategy or changing live semantics casually.

## Improved Boundaries

- Docker Compose provides the default isolated Node and Go environment.
- Dry-run is the default mode; live mode requires explicit configuration.
- Express backend config validation, transaction redaction, and local EVM tests
  protect the live transaction boundary.
- Go listener behavior has characterization tests around strategy orchestration,
  backend posting, pending-window collection, one-round orchestration, and
  pending subscription setup.
- TradeInit has a dry-run-only CLI contract for selected legacy traffic shapes.
- Legacy package manifests and shell scripts are archived so accidental installs
  do not revive stale dependency paths.

## Intentionally Preserved Areas

- The legacy browser demo remains a historical artifact, not a supported
  frontend.
- The repeated TradeInit `main*.js` scripts are not fully migrated.
- The Go listener outer loop, reconnect behavior, unsubscribe behavior, and
  context cancellation behavior are intentionally not rewritten yet.
- The Nest scaffold remains archived and is not the active backend.

## Not Proven Yet

The current project does not prove real-chain profitability, real public-network
live submission, forked-mainnet behavior, or compatibility with a specific live
router/factory/WETH/test-token deployment.

## Recommended Next Checkpoints

- Add forked-network tests only with an explicit user-owned RPC.
- Migrate additional TradeInit traffic shapes into the dry-run CLI only after
  adding static fixture coverage.
- Decide whether to archive or replace the browser demo after defining a clear
  frontend contract.
- Revisit Go reconnect and subscription lifecycle only after tests lock the
  current behavior.
