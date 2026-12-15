# Monte market data collector — agent handoff

## Mission
Run Monte's market data recorders on the AWS Lightsail Tokyo host to build an
event-level historical archive for local research (cross-venue arbitrage,
market making, fair value, lead–lag, order flow, adverse selection).

**Scope is exactly what Monte's recorders offer today.** No new adapters, no
REST pollers, no code changes. Collection only: no trading, no strategies, no
exchange trading keys. Everything here uses public market data with no
account credentials.

**Record BTC and ETH only.** The full deployment has six venues, nine recorder units and 19 instruments (nine spot and ten perpetuals). The workstation pulls finalized Avro segments over SSH. It holds the historical archive and runs replay and backtesting. No S3, database or trading credentials are required. SSH access is required for transfer.

```text
AWS Tokyo · monte-collector-tokyo-01 · Ubuntu 24.04 · 2 vCPU · 8 GB
├── Chrony and clock checks
├── Monitoring (CPU, burst capacity, RAM, disk, coverage and download lag)
└── Nine recorder units
    ├── Binance spot and perpetuals
    ├── Bybit spot and perpetuals
    ├── OKX spot and perpetuals
    ├── Coinbase spot
    ├── Hyperliquid perpetuals
    └── Lighter perpetuals and ETH spot
                   ↓
        160 GB SSD · seven-day buffer
                   ↓  workstation pulls finalized files via rsync over SSH
        Local archive · verification → replay and backtesting
```

Pinned Monte revision `5d729c9e4adc51cd403fd65f0c8c1656e8532e71`. Record both the control repo revision and each binary's startup `git_commit=`. Resolve unknown, dirty or mismatched versions before accepting a run.

## 1. Host facts (inspected 2026-12-14)

| Item | Value |
|---|---|
| Instance | Lightsail general purpose, 8 GB dual-stack plan (2 vCPU Xeon 8259CL, x86_64) |
| AZ | `ap-northeast-1a` = **`apne1-az4`** (always use AZ IDs; letters differ per account) |
| RAM / swap | 7.6 GiB / none |
| Disk | One 160 GB root disk (`nvme0n1`); **no `/data` volume**, so data shares the OS disk |
| OS | Ubuntu 24.04.5 LTS, UTC |
| Clock | chrony → Amazon Time Sync `169.254.169.123`, offset ~1 µs, synchronised |
| Rust | not installed (the installer provides it) |
| Venue reachability | Public REST lookups for Binance (spot + USD-M), Bybit, OKX, Coinbase, Hyperliquid and Lighter all return 200 with valid payloads from this host (no geo-block). Confirm WebSocket subscriptions separately in §5 |

**CPU is the main unknown.** AWS lists a [30% baseline per vCPU](https://docs.aws.amazon.com/lightsail/latest/userguide/baseline-cpu-performance.html) for this bundle. On two vCPUs that is about 0.6 CPU sustained across the entire host. Lightsail displays the average across both CPUs. A process using 60% of one CPU consumes that whole allowance by itself. Short bursts above baseline are expected. Sustained excess can exhaust burst capacity and delay feed processing.

### Clock checks before capture and after each boot

The inspected host already used chrony. Verify it before changing anything. On Ubuntu run these checks as an operator. Stop the launch procedure on failure.

```sh
systemctl is-active chrony
chronyc sources -v
chronyc waitsync 60 0.010 0 2
chronyc tracking
```

Require a selected source (`^*`), a recent reference time, normal leap status and absolute system time correction below 10 ms. The [waitsync command](https://chrony-project.org/doc/4.5/chronyc.html) checks synchronization and remaining correction for up to about two minutes. Confirm the selected server matches the inspected AWS source (`chronyc -n sources -v`). If it fails, check chrony's journal, reachability and duplicate time clients. Verify the local endpoint on this Lightsail instance before relying on it. The [AWS Ubuntu example](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configure-ec2-ntp.html) uses `server 169.254.169.123 prefer iburst minpoll 4 maxpoll 4`. Avoid duplicate entries.

For unattended boots, add a systemd drop-in for each installed recorder in the control repo. Test the check as the service user. Preserve existing unit dependencies.

```ini
[Unit]
Wants=chrony.service
After=chrony.service

[Service]
TimeoutStartSec=150s
ExecStartPre=/usr/bin/chronyc waitsync 60 0.010 0 2
```

Verify the drop-in with `systemctl cat` and reload systemd before first start. The generated units retry failed starts. Alert on blocked starts. Every minute log UTC, source, reference time, correction, last offset, skew, root delay, root dispersion and leap status using `chronyc -n tracking`. Retain the time series with the session manifest. Warn at 5 ms absolute correction, flag intervals at 10 ms or loss of sync, and hold expansion until healthy. These are operational thresholds. A small correction alone cannot prove UTC accuracy. During capture keep recording, mark affected windows and investigate. Avoid manual clock steps while writers are open.

## 2. What Monte records (and what it does not)

Each recorder writes book and trade rows and, where supported, separate BBO rows as Avro segments. Replay is
ordered by **receive time** (`receivedTimestampNs`); venue timestamps and
sequence/trade IDs are preserved where the venue sends them. Each segment
header embeds the market definition (tick, lot, multiplier). Recordings keep
the full depth the venue sends; `max_book_depth_bps` (200 bps default) only
trims the in-memory book at **replay**, so it can be changed later without
re-recording.

| Venue (unit) | Book | BBO | Trades | Notes |
|---|---|---|---|---|
| Binance USD-M (`binance-perp`) | `@depth@100ms` diffs + 1,000-level REST seed + 1-min images, arbitrated `@depth@0ms` | `@bookTicker` | `@trade`, per fill | Venue time usable for replay |
| Binance spot (`binance-spot`) | `@depth@100ms` (JSON) | `@bookTicker` | per fill | SBE 10–20 ms depth needs an API key: **not used** |
| Hyperliquid (`hyperliquid`) | Top 20 levels, `l2` ~540 ms | `bbo` per block | per fill, per block | 20 levels ≈ 2 bps on BTC (venue limit). Liquidations unmarked in trades |
| Lighter (`lighter`) | Full snapshot + ~50 ms deltas | `ticker` per BBO change | per fill (liquidations included) | Refuses markets whose size multiplier ≠ 1 |
| Bybit spot (`bybit-spot`) | Merged depth streams + 1-min images | via `orderbook.1` | `publicTrade` | Public JSON feed, base units |
| Bybit linear (`bybit-perp`) | Merged `orderbook.1/50/200/1000` (10/20/100/200 ms) + 1-min images | via `orderbook.1` | per fill, cross `seq` | Excludes RPI orders (up to half the best-level size on BTC/ETH). SBE fast lane needs MMWS access: **not used** |
| OKX spot (`okx-spot`) | `books` with `bbo-tbt` | merged into L2 | may aggregate fills | Base units |
| OKX swap (`okx-perp`) | `books` 400 levels, ~100 ms | `bbo-tbt` 10 ms | may aggregate fills (see `count`) | Sizes are **contracts**, scaled by `instrument-metadata.json`. VIP `*-l2-tbt` channels need login: **not used** |
| Coinbase spot (`coinbase`) | `level2` whole-book diffs (one subscribe snapshot, no periodic images) | derived from book | Exchange `matches`, per fill, taker/maker order IDs | Very deep book (~19.5k levels on ETH-USD): CPU/disk heavier than its message rate suggests |

**Not available from Monte, and out of scope:** funding rates, mark/index
prices, open interest, a dedicated liquidation feed, a separate feed-health
stream, a uniform per-event L2 guarantee across venues, L3 or queue
position. Record these as known limitations; do not build workarounds.

All the venues above are **live-only**: any downtime is a permanent gap
(Tardis backfill exists in `monte` as a paid, separate-clock option; see
`docs/venues/market-data/tardis.md`. Not part of this plan).

## 3. Fixed BTC and ETH universe

| Stage | Unit | Native BTC ID | Native ETH ID |
|---|---|---|---|
| A | Binance spot | BTCUSDT | ETHUSDT |
| A | Binance perpetuals | BTCUSDT | ETHUSDT |
| A | Hyperliquid perpetuals | BTC | ETH |
| A | Lighter | 1 (perp) | 0 (perp), 2048 (ETH/USDC spot) |
| B | Bybit spot | BTCUSDT | ETHUSDT |
| B | Bybit perpetuals | BTCUSDT | ETHUSDT |
| B | OKX spot | BTC-USDT | ETH-USDT |
| B | OKX perpetuals | BTC-USDT-SWAP | ETH-USDT-SWAP |
| B | Coinbase spot | BTC-USD | ETH-USD |

Install the full configuration once. Stage activation by unit to measure CPU and avoid restarting active feeds. A starts four units with nine markets. B adds five units with ten markets after §7 passes. Both stages include BTC and ETH. Recheck listings and Lighter indexes against `/api/v1/orderBooks` before launch. Exclude wrapped Hyperliquid spot assets. Coinbase covers spot only. Lighter has no BTC spot in this selection.

## 4. Deployment (Monte's standard path)

Follow `docs/operations/deployment.md`. The control repo is a separate
private repo (`$MONTE_CONTROL_REPO`, copied from `control-repo-example/`);
run the Python helpers from the pinned Monte checkout on the control workstation (WSL), pointing at committed configs in that private repo. The default is a dry run.

1. **Control repo:** copy `control-repo-example/`, keep `tok` in
   `deploy/colos.csv`, create `deploy/hosts/tok0/`.
2. **`production-host.json`** (from the example): set `host`, `ssh_user`
   (`ubuntu` with `become`), public HTTPS `repo_url` (drop `git_ssh_command`),
   remove `local_rclone_config_path`. Use a remote branch whose tip matches the pin. The helper clones by branch and can fast-forward a checkout. Verify the local and remote revisions and keep its commit guard enabled. Use `bootstrap: true`, `build_release: true`, `install_services: true` and **`enable_recorders: false`** on first install. Compile before capture, watch free RAM on this no-swap host and wait for burst capacity to recover before measuring. On config-only runs set bootstrap and build_release false, omit repo_url and keep enable_recorders false. At this pin, [bundle installation](src/monte/deployment/staging.py) restarts **all listed recorders** when enable_recorders is true.

3. **Production services.** Use the following complete `production-services.json`. Keep all nine entries in place for both stages. The workstation's `docker/btc-eth/*.json` files provide the same native IDs.

   ```json
   {
     "repo_path": "/srv/monte",
     "colo": "tok",
     "user": "monte",
     "group": "monte",
     "env_file": "/etc/monte/monte.env",
     "market_data_root": "/data/market_data",
     "catalog_root": "/data/monte-catalog",
     "segment_spool_root": "/data/monte-segment-spool",
     "avro_codec": "zstandard",
     "recorders": [
       {"name": "binance-perp", "binary": "binance_recorder",
        "instruments": [{"category": "perp", "symbol": "BTCUSDT"}, {"category": "perp", "symbol": "ETHUSDT"}],
        "extra_env": {"BINANCE_CATEGORY": "perp"}},
       {"name": "binance-spot", "binary": "binance_recorder",
        "instruments": [{"category": "spot", "symbol": "BTCUSDT"}, {"category": "spot", "symbol": "ETHUSDT"}],
        "extra_env": {"BINANCE_CATEGORY": "spot"}},
       {"name": "hyperliquid", "binary": "hyperliquid_recorder",
        "instruments": [{"coin": "BTC"}, {"coin": "ETH"}]},
       {"name": "lighter", "binary": "lighter_recorder",
        "instruments": [{"market_index": 1}, {"market_index": 0}, {"market_index": 2048}]},
       {"name": "bybit-spot", "binary": "bybit_recorder",
        "instruments": [{"category": "spot", "symbol": "BTCUSDT"}, {"category": "spot", "symbol": "ETHUSDT"}],
        "extra_env": {"BYBIT_CATEGORY": "spot"}},
       {"name": "bybit-perp", "binary": "bybit_recorder",
        "instruments": [{"category": "linear", "symbol": "BTCUSDT"}, {"category": "linear", "symbol": "ETHUSDT"}],
        "extra_env": {"BYBIT_CATEGORY": "perp"}},
       {"name": "okx-spot", "binary": "okx_recorder",
        "instruments": [{"inst_id": "BTC-USDT"}, {"inst_id": "ETH-USDT"}],
        "extra_env": {"OKX_CATEGORY": "spot"}},
       {"name": "okx-perp", "binary": "okx_recorder",
        "instruments": [{"inst_id": "BTC-USDT-SWAP"}, {"inst_id": "ETH-USDT-SWAP"}],
        "extra_env": {"OKX_CATEGORY": "perp"}},
       {"name": "coinbase", "binary": "coinbase_recorder",
        "instruments": [{"product_id": "BTC-USD"}, {"product_id": "ETH-USD"}]}
     ]
   }
   ```

   - **Bybit perpetuals:** instrument entries use `"category": "linear"`, but the unit
     env must be `BYBIT_CATEGORY: "perp"`. The validator rejects `linear`
     there, even though `docs/venues/market-data/bybit.md` shows it (the
     recorder accepts both).
   - **Deliberately omitted:** `rclone_remote` (optional; no object storage),
     `segment_compaction` (it burns CPU credits on a t3 and rewrites finalized
     files after the rsync pull hashes them), `viewer_service`,
     `market_stats_job`, `cpu_isolation`, busy polling.
   - **Do not set `AVRO_ZSTD_LEVEL: 19`** as the example does: it costs ~10×
     the compression CPU. Keep the default level 3 and recompress on the
     workstation if wanted.
   - Validate:
     `PYTHONPATH=src python3 scripts/deployment/services.py validate --config "$MONTE_CONTROL_REPO/deploy/hosts/tok0/production-services.json" --repo-root .`
4. **Install** from the pinned checkout. Review the dry run, commit the control configs, then repeat with `--execute`. Check for unwanted restarts, builds or repository updates before execution.

   ```sh
   hostdir="$MONTE_CONTROL_REPO/deploy/hosts/tok0"
   PYTHONPATH=src python3 scripts/deployment/hosts.py \
     --host-config "$hostdir/production-host.json" \
     --services-config "$hostdir/production-services.json"
   ```

5. **After each bundle install** check the following before starting new units.
   - Confirm `/data/market_data/tok` is writable by `monte`. Keep the generated `MARKET_DATA_ROOT` consistent with this location. Verify effective values in `/etc/monte/monte.env`, which can override systemd Environment entries. Never put unit-specific instrument paths or categories there.
   - For standalone rsync collection set `MARKET_DATA_SEGMENT_SPOOL=none` in that file and leave `MARKET_DATA_SEGMENTS_DATABASE_URL` unset. This deliberately opts out of segment registration. Remove the example upload remote. Monitor disk usage of diagnostic spools separately.
   - The generated env example sets `MARKET_DATA_NATS_URL`. Omit that entry and any `NATS_URL` or `NATS_ADDR` for collection only. This avoids live publication work. Keep installed NATS on loopback.
   - The helper enables timers on each install. With no database or upload remote, run `sudo systemctl disable --now monte-spool-ingest.timer monte-catalog-upload.timer monte-manifest-export.timer`.
   - Confirm the clock drop-ins in §1, SSH-only inbound access restricted to the workstation on both IP families, and a working pull path. Unit files use `UMask=0077`. Test access as the actual pull identity. Prefer a restricted read-only rsync command as `monte` over making the archive public.

## 5. Smoke test and staged activation

Before persistent recording, test each unit separately as `monte` from `/srv/monte` using a fresh temporary directory. Example for the first unit, in Bash, with the default generated instruments path. Use the same recorder settings as the intended deployment.

```bash
set -euo pipefail
cd /srv/monte
smoke=$(mktemp -d)
MARKET_DATA_ROOT="$smoke" MARKET_DATA_SEGMENT_SPOOL=none \
MARKET_DATA_RECORDED_INSTRUMENTS=/etc/monte/recorded-instruments/binance-perp.json \
BINANCE_CATEGORY=perp RUN_SECONDS=120 target/release/binance_recorder
target/release/finalize_market_data_files --dry-run --unfinalized-only --root "$smoke/binance"
```

For each unit substitute its binary, file and venue directory. Set only the matching category variable from the JSON. Omit the category entirely for Lighter, Coinbase and Hyperliquid. Test all nine units before activating A. Keep smoke files separate from the archive.

Require resolved canonical IDs, nonempty finalized segments, successful decode and zero recoveries. On the workstation replay a short interval inside each smoke capture with `feed_replay --market-data-root PATH --instrument ID --date YYYY-MM-DD --start-time HH:MM:SS --stop-time HH:MM:SS --type all`. Inspect book and trades, extending the sample for quiet markets. BBO is a derived replay filter. A quiet interval without trades is inconclusive.

After §1 and smoke checks pass, start only the approved new units. For A run in Bash as the operator:

```bash
sudo systemctl enable --now monte-recorder-{binance-perp,binance-spot,hyperliquid,lighter}.service
```

After A passes §7, enable the five remaining units. Check that A's PIDs and start times stay unchanged.

```bash
sudo systemctl enable --now monte-recorder-{bybit-spot,bybit-perp,okx-spot,okx-perp,coinbase}.service
```

After B verify two full quarter-hour windows for all 19 instruments. Schedule code changes separately and record each interruption.

## 6. Supervision and data quality (Monte's checklist)

- **Every restart is a permanent gap.** Track `NRestarts` per unit and the
  journal's disconnect and error lines; log each gap with start and end.
- Alert on clock failures (§1), repeated reconnects, writer errors, missing rotations, stale files or unexpected empty book markers. Buffered Avro writes can leave active files unchanged for a while. Cross-check the journal, writer activity and last finalized window.
- Daily, audit closed files on the workstation with `finalize_market_data_files --dry-run --unfinalized-only --root PATH`. Check the host separately for abandoned active files without open writers. Never repair an active writer's file.
- Check exact UTC interval coverage by instrument. A complete uninterrupted day has 96 quarter-hour windows. Include partial files around restarts, verify adjacent start/stop times, flag holes and overlaps, and handle the first and last day separately. Count bytes, rows, recorder sequence gaps and backward receive timestamps. Repeated publisher sequence values within a packet are expected.
- Replay the first two complete windows together on the workstation with preceding seed segments. Check for missing sides, crossed or locked quotes, nonpositive levels and unexplained resets. For Binance USD-M check canonical previous/final update IDs separately from fast depth. Compare reconstructed depth with the minute images. Fast-stream fallback notices alone do not prove canonical loss.
- Measure receive minus venue timestamp by venue and event type only on synchronized intervals. Exclude synthesized images and receive-time substitutes such as Binance spot bookTicker. Keep clock uncertainty with the results. For real-data signal sampling use `MONTE_CARGO_PROFILE=release`.

- **No Data Dashboard** (it needs Postgres). Coverage reports come from the
  journal plus the segment files.

## 7. Capacity gates

The earlier 19-market workstation run produced 180.81 MB and 4.32 million rows in 30 minutes. That projects to 8.68 GB/day, with no sustained CPU measurement. Use the measured host rate during active periods to refine these estimates.

Start A for 24–72 hours. Include an active market period and normal pulls. Collect Lightsail `CPUUtilization`, `BurstCapacityPercentage`, `BurstCapacityTime`, `NetworkIn` and `NetworkOut` from the console or control workstation. Use `pidstat -u -r -d -p ALL 60` and `mpstat -P ALL 60` from sysstat to identify hot processes, I/O waits and steal time. Record `free -h`, `df -h /data`, `df -i /data` and `journalctl --disk-usage`. Keep builds, replay and recompression off the running collector.

These are proposed operating thresholds, not AWS guarantees. Apply them to each batch.

| Decision | Evidence and action |
|---|---|
| Expand | 24 h average host CPU ≤ 24%, burst balance ≥ 50% and stable or recovering over the last 6 h, including normal housekeeping. Also require all quality and resource checks below. After B, observe the full set for at least 48 h before accepting the deployment. |
| Hold | Mean above 24%, balance below 50% or a sustained downward trend. Inspect per-unit CPU, burst minutes, log rate, compression and pull overhead. Do not size from a short test with full credits. |
| Intervene | Mean above 30% with declining balance, balance below 20% and falling, or writer backlog / lost coverage. Pause nonessential work and stop expansion. Project time to depletion from the observed fall in burst minutes per hour. If A alone fails, request sustained CPU capacity before adding markets. |

- Keep at least 30% RAM available and forecast disk below 70% used. At 80% treat the shared root disk as urgent. Include OS, build artifacts, journal and spool usage. Reserve 1.3 × measured daily bytes × retention days for recordings. At the earlier rate, seven days needs about 79 GB with this margin.
- Keep projected monthly network usage below 75% of the 5 TB allowance. Sum inbound and outbound bytes including pulls. That is about 125 GB/day over 30 days. Avro size cannot predict inbound WebSocket volume.
- Require healthy clocks, timely finalized files, verified pulls and no unexplained gaps or restarts. Record peak periods and the decision in the capacity report.
- If overloaded, shed optional work first. Stop newly added standalone units if needed. For shared units, plan a logged restart to remove additions. Protect both assets and keep Binance fast depth enabled for the baseline. Only compare `BINANCE_USDM_FAST_DEPTH=false` in a separately approved test because it changes the archive. Larger bundles, block storage and alternate hosts require approval.

## 8. Lightsail to local archive

**Use incremental rsync over SSH from WSL.** Keep raw Avro with its existing Zstandard compression and directory layout. A pull copies new finalized files. No extra compression, daily tarball or cloud staging is needed. The collector needs no access to the workstation.

| Full-load estimate | Finalized segments | Compressed size |
|---|---:|---:|
| 15 minutes | 19 | 90 MB |
| Day | 1,824 | 8.68 GB |
| Seven days | 12,768 | 60.8 GB |
| 30 days | 54,720 | 260 GB |
| Year | 665,760 | 3.17 TB |

These are estimates from the 30-minute sample. Restarts produce extra fragments. Budget for volatile days and a second local copy. At 10 Mbps effective throughput one typical quarter hour takes about 72 seconds to download. A full day of backlog takes about two hours at that speed before accounting for new arrivals.

### Transfer contract

1. On the host, publish a manifest for finalized files under `/data/market_data/tok/`. Select regular files whose basenames match `^[0-9]+_[0-9]+[.]avro$`. Include partial startup and shutdown windows. Exclude active files, locks, symlinks and diagnostics. Record relative path, byte count, SHA-256, recorder revision and UTC bounds. Hash each new file once as a low-priority job. Publish manifests atomically in a separate directory. Preserve them after local SSD cleanup. This is a control-repo task, separate from Monte's disabled catalog timers.
2. Schedule a workstation pull at UTC minutes 02, 17, 32 and 47 and on startup or wake. Use a single-run lock. Retrieve manifests over SSH, reconcile all retained days with a persistent local SQLite ledger and queue missing or unverified paths, including late files. Keep the ledger outside the Avro tree. The workstation can be offline between pulls.
3. Validate every requested path as relative to the venue root, with no traversal, absolute paths or control characters. Generate a NUL-separated list for the pending files. Use a dedicated SSH alias with a pinned host key and a restricted read-only account that can read the private segments and manifests. Use a private staging directory on the archive filesystem.

```bash
# WSL example. The pull job creates pending.paths0 from the verified path list.
set -euo pipefail
base=/mnt/d/monte-archive
mkdir -p "$base/incoming/tok" "$base/market_data/tok"
rsync -rt --from0 --files-from="$base/pending.paths0" \
  --partial-dir=.rsync-partial --timeout=120 \
  -e 'ssh -o BatchMode=yes -o StrictHostKeyChecking=yes' \
  monte-collector-tokyo-01:/data/market_data/tok/ "$base/incoming/tok/"
```

4. Check exit status, lengths, SHA-256 and Avro decode on the workstation. Validate the embedded ID and window bounds. Quarantine failures outside staging before retrying. Promote verified files atomically into `market_data/tok/<venue>/...` and commit their ledger records. Never replace a conflicting archive file. Retry interrupted pulls and reconcile the destination after crashes. Use `MARKET_DATA_ROOT=/mnt/d/monte-archive/market_data/tok` for direct replay. Keep derived data separate.
5. Alert when any expected finalized window remains unverified for an hour. Escalate after 24 hours offline or when free space cannot cover the projected catch-up period. Check 96 complete windows per continuously active instrument per UTC day, plus logged fragments. Preserve the earlier snapshots and intervening updates needed for Coinbase, Lighter and OKX. Test a restored replay across a window boundary.

### Seven-day collector retention

Keep at least seven days on Lightsail. Age alone never authorizes deletion. The workstation returns a receipt containing the exact verified paths, hashes and sizes through a separate restricted receipt channel. The read-only pull key cannot delete data. Require a second verified local copy on independent storage before issuing receipts. Alert on stalled backups.

A host-side cleanup job must match each receipt against its own manifest and unchanged closed file, check the end timestamp is at least seven days old and log every action. Start in dry-run mode. Enable deletion only after a successful interrupted-transfer test, hash mismatch test, restore and cleanup review. Never use rsync mirror deletion or source removal. If verification, backup or receipts fail, preserve unverified files and raise a disk alert. The systemd timers, workstation task, ledger and receipt workflow still need implementation and testing.

## 9. Latency experiments (deferred)
This host is in `apne1-az4`. Establish its latency from synchronized measurements before ranking zones.
Comparing other AZs or multiple Hyperliquid connections needs more hosts or
code changes, which is out of scope until collection is stable and approved.

## 10. Stages and deliverables

1. Control repo and config validated; host installed (§4).
2. Clock gate and smoke tests for all nine units pass (§§1, 5).
3. Batch A persistent; 24–72 h measurement; rsync and manifest workflow
   proven end to end.
4. Activate B after the capacity gate. Verify 19 markets, 38 complete segments over two full windows and at least 48 hours of sustained operation.
5. Handoff. A feed is validated only by decoded, replayed data, never by
   "service is running".

Deliverables (in the control repo, never in `monte`; no secrets, no data):

- `deploy/hosts/tok0/*.json`
- `README.md`: start, stop, status, restart and pull commands
- Host manifest and retention jobs, workstation pull task, receipt handling and restore instructions
- `DATA_QUALITY.md`: coverage, gaps, restarts, clock
- `CAPACITY_REPORT.md`: CPU and burst, RAM, disk, transfer, GB/day per venue,
  and the capacity decision
- `SESSION_SUMMARY.md`

For schemas and venue semantics, link to `docs/reference/market-data-spec/`
and `docs/venues/market-data/` rather than copying them.

## References (in this repo)
- `docs/operations/deployment.md`, `docs/operations/recorder-setup/README.md`
- `docs/operations/host-tuning.md`, `docs/operations/segment-pipeline.md`
- `docs/venues/market-data/{binance,hyperliquid,lighter,bybit,okx,coinbase}.md`
- `docs/concepts/market-data.md` (depth cap, invalid feeds)
