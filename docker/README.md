# Local Docker Sandbox (Optional / Testing Only)

> **Not for production:** Production deployments run native Rust binaries directly on Linux hosts under `systemd` (with CPU pinning, segment spool ingestion, Postgres catalog indexing, and object-store uploads). See [Deployment](../docs/operations/deployment.md) and the [Quickstart](../docs/quickstart.md) for the standard production setup.

This directory provides an optional, self-contained Docker Compose sandbox for trying out live multi-venue market-data recording and **LiveViewer** on a laptop with no cloud server, Postgres database, or API keys.

## BTC and ETH recording

For standalone public market data, run these commands from the repository root.

```sh
docker compose -f docker/compose.btc-eth.yml build
docker compose -f docker/compose.btc-eth.yml up -d
docker compose -f docker/compose.btc-eth.yml logs --tail 20
```

The nine services write 19 markets to `.docker-data/btc-eth/market_data`
by default. Set `MARKET_DATA_DIR` to an absolute path to change the destination.
This stack runs without API keys, NATS or LiveViewer.

| Venue | Spot | Perpetuals |
| --- | --- | --- |
| Binance, Bybit, OKX | BTC/USDT, ETH/USDT | BTC and ETH against USDT |
| Coinbase | BTC/USD, ETH/USD | — |
| Hyperliquid | — | BTC, ETH |
| Lighter | ETH/USDC (2048) | BTC (1), ETH (0) |

Check that all 19 markets are writing before counting complete windows.
Segments rotate every 15 minutes on UTC quarter hours. For two full windows,
keep recording from before a quarter hour until just after the boundary
30 minutes later. Startup and shutdown can produce extra partial segments.
Check logs for disconnects and restarts, which can leave gaps.

```sh
docker compose -f docker/compose.btc-eth.yml down
```

## What the MON sandbox runs

- **`nats`** — Local Core NATS bus (`127.0.0.1:4222`, monitoring on `127.0.0.1:8222`)
- **`coinbase-recorder`** — `COINBASE.MONUSD`
- **`hyperliquid-recorder`** — `HYPERLIQUID.MONUSDCP`
- **`kraken-recorder`** — `KRAKEN.MONUSD`
- **`kuru2-recorder`** — `KURU2.MONUSDC` (Monad on-chain CLOB; uses `ALLOW_EMPTY_BOOK_START=true` for immediate local startup)
- **`lighter-recorder`** — `LIGHTER.MONUSDCP`
- **`live-viewer`** — Real-time browser order-book ladders and ladder-aligned price charts at [http://127.0.0.1:8787](http://127.0.0.1:8787)

## Usage

From the repository root:

```sh
docker compose -f docker/docker-compose.yml up --build
```

Open [http://127.0.0.1:8787](http://127.0.0.1:8787) — it redirects directly to all five MON order-book ladders (with the empty Strategies panel collapsed; click **Chart** on any ladder or **Both** to expand price charts).

- **Recorded segments:** Finalized 15-minute Avro segments are written to `./.docker-data/market_data` (gitignored) and can be replayed locally with `MARKET_DATA_ROOT=./.docker-data/market_data`.
- **Customize instruments:** Edit the JSON files in `docker/instruments/`.
- **Custom Monad RPC:** Set `RPC_URL` and `RPC_WEBSOCKET_URL` in your environment before running `docker compose` (defaults to `https://rpc.monad.xyz` and `wss://rpc.monad.xyz`).
- **Stop:** Press `Ctrl-C`, then run `docker compose -f docker/docker-compose.yml down`.
