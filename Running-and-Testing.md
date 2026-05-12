# Running and Testing

Use Docker Compose as the supported default entrypoint. Do not run `npm install`,
`npm test`, `go test`, or `go run` directly on the host unless you intentionally
want a non-isolated local setup.

## Safe Commands

Build the isolated Node and Go environment:

```sh
docker compose build
```

Run the default safe test suite:

```sh
docker compose run --rm test
```

Open an isolated shell:

```sh
docker compose run --rm shell
```

The test service sets `ARBITRAGE_ISOLATED=1` and `LIVE_TRADING=0`. The root
`npm test` command is guarded so normal tests fail outside the container.

## Workspace Pollution Checks

Generated dependencies and caches should stay in Docker volumes. After a test
run, these commands should print nothing from the repository root:

```sh
find . -name node_modules -type d -prune -print
find . -name package-lock.json -type f -print
find . -name .cache -type d -prune -print
```

## Optional Local EVM Test

The local EVM test is explicit and separate from the default safe test suite:

```sh
docker compose --profile evm-test run --rm evm-test
docker compose --profile evm-test down
```

This starts a local Anvil chain and exercises backend live transaction plumbing
against mock contracts. It does not connect to real RPC endpoints or use real
funds.
