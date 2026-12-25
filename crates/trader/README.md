# trader

The `trader` binary trades one or many accounts against a Monkey Trading trading server. It funds
the accounts and withdraws from them on the custody chain, and it serves the web console. The vault
is the contract that holds the accounts' USDC, and the custody chain is the blockchain on which the
vault runs.

## What it is for

This crate does everything that involves the outside world:

- the trading server's API and public log;
- the account keys;
- the custody chain;
- the console's HTTPS server;
- the metrics listener.

The decisions themselves come from [`trader-core`](../trader-core/README.md), which performs no
input or output. Those decisions start from bars and end in target positions and orders. A
market's reference price is the price that the engine computes from the quotes of the market's
sources. A bar is a market's last reference price in a window of fixed length.

The trading server runs in an enclave, a protected virtual machine. The enclave's attestation is a
report that the processor signs, and that report names the enclave's key.

The crate guarantees two properties. First, it acts only on answers and log messages that verify
against the enclave's key. That key never comes from the config, and the crate verifies the
attestation before any other call.

Second, every payout that the crate requests goes to the account's own address. No command and no
console route can send funds anywhere else, and no route returns a key.

[How the bot works](../../docs/how-it-works.md) describes its behaviour in full, and
[The console](../../docs/console.md) describes the console.

## Using it

```shell
cargo run -p trader -- run --config <config>
cargo run -p trader -- addresses --config <config>
cargo run -p trader -- accounts --config <config> status
cargo run -p trader -- accounts --config <config> declare --class professional
cargo run -p trader -- accounts --config <config> deposit --amount 100
cargo run -p trader -- accounts --config <config> claim
cargo run -p trader -- accounts --config <config> --account <address> withdraw --amount 50
```

`<config>` is the path of your config file, which the root [README](../../README.md#running-it)
shows how to write, and `<address>` is one of its accounts.

The eligibility declaration is the statement of an account's class of client that the server
requires before it credits a deposit. MONKEY is the platform's token. The optional funding key,
which the config's `[funding]` section names, pays gas and can fund deposits, but never receives a
payout.

| Command | What it does |
| --- | --- |
| `run` | Trades the configured accounts until it receives SIGINT or SIGTERM, then cancels their working orders and, where configured, closes their positions |
| `addresses` | Prints the address of every account in the config |
| `accounts status` | Shows each account's declaration, wallet, balance, unclaimed MONKEY and withdrawals |
| `accounts declare --class <professional\|eligible-client>` | Shows the eligibility declaration, and records it for each account you confirm, in the terminal or with `--confirm <address>` |
| `accounts deposit --amount <USDC>` | Deposits USDC from each account's wallet, or with `--from-funding` from the funding key's, and waits for the credit |
| `accounts claim` | Claims each account's MONKEY to the account |
| `accounts withdraw [--amount <USDC>]` | Withdraws USDC to each account's own wallet, and pays withdrawals already approved |

`--account <address>` limits an `accounts` command to one account, and can be repeated. Every
command reads `--config`, or the file that `CONFIG_PATH` names. The `accounts` commands other than
`declare` need a `[chain]` section.

## Layout

The config and the code call a running trading server a node.

| Module | Responsibility |
| --- | --- |
| `config` | The config file's sections, their checks, and what only a development build accepts |
| `keys` | Unlocking a keystore or a development key file, and signing |
| `node` | The signed and verified calls to the trading server, paced under its limits over a pool of connections, and its attestation |
| `stream` | The verified, gap-free public log, which resumes after a dropped connection |
| `bot` | Startup, applying each log message to every account, turning targets into orders, the daily loss limit, the stop and the halt |
| `accounts` | The declaration, deposit, claim and withdrawal actions, and the `trader accounts` command |
| `chain` | The JSON-RPC endpoints, the vault's and token's bindings, and transactions followed to their receipts |
| `console` | The console's HTTPS server, login and sessions, the API, the live feed, the funding jobs and the embedded app |
| `metrics` | The Prometheus registry and its loopback listener |
| `logging` | The log, with every RPC endpoint's URL and key removed from each line |
| `abi/` | The parts of the vault's and the ERC-20 token's ABIs that the bot uses, from the pinned engine commit |
| `build.rs` | Embeds the console app from `console/dist`, when it has been built |

Each module's own documentation describes its files.

## Configuration

The crate reads one TOML file. [Configuration](../../docs/configuration.md) documents every
section and key, and [`config/example.toml`](../../config/example.toml) is a complete example.

- `CONFIG_PATH` names the config file when `--config` is not given.
- The password variables of the account keystores and of the funding key are the ones that the
  config names.

The `production` feature refuses any of these at startup:

- a simulated attestation;
- an extra attestation root;
- a pinned TLS key;
- a hexadecimal key file;
- a chain endpoint over plain HTTP.

## Testing

```shell
cargo test -p trader
cargo test -p trader --test hot_path -- --nocapture
cargo test -p trader --locked --features production --lib production_build
```

- The first command runs the unit tests, and the integration tests against local stand-ins for the
  trading server and the chain. The stand-ins sign their answers and stream messages, and can
  inject faults.
- The first command also runs `alloc` and `hot_path`. `alloc` holds the memory allocations per log
  message to their limit. `hot_path` replays an hour of a synthetic log through 1,000 accounts, and
  holds the time per message and the memory per account to budgets.
- The second command prints `hot_path`'s measurements. Run it on a quiet machine.
- `production_build` checks what a production build refuses.

`scripts/dev-stack.sh --chain` adds a local Anvil chain to a development stack. It deploys the vault
and a mock USDC from the pinned engine commit's contracts, and prints the `[chain]` section. The
house is the account that takes the other side of every trade, and the script funds it with
5,000,000 mock USDC.

The scenario scripts run the bot against a development trading server. Each needs what
`scripts/dev-stack.sh` needs, and `TRADER_BIN` runs a bot that is already built. The scripts are
these:

| Script | What it runs | Time |
| --- | --- | --- |
| `scripts/dev-trade-one.sh` | The [root README's development path](../../README.md#against-a-development-trading-server), for one account trading BTC-USD for fifteen minutes. The account's history must hold exactly the executions that the bot logged, with executions on both sides | About 17 minutes |
| `scripts/dev-trade-many.sh` | The same path for twenty accounts in one process, on one stream connection. Each account's history must hold exactly the executions that the bot logged, and the accounts together must trade on both sides of BTC-USD and ETH-USD | About 17 minutes |
| `scripts/dev-strategies.sh` | Each strategy on its own account, and a tiny daily loss limit | About 20 minutes |
| `scripts/dev-lifecycle.sh` | Three accounts declared, funded, trading and claiming MONKEY through a funding key, and one account withdrawing, on a local chain | About 15 minutes, up to 40 |
| `scripts/dev-console-api.sh` | Two accounts with the console, its login and controls checked against the server | About 10 minutes |
| `scripts/dev-attestation.sh` | A production build refusing a development config, and a test-signed attestation | About 2 minutes |

Each script ends with a line that begins `PASS:`.

`scripts/demo-bots.sh` is not a scenario. It starts one bot on one development stack. By default,
the bot trades five funded and declared accounts, each on its own strategy, behind one console on
port 4101. The script needs a running `scripts/dev-stack.sh`, curl, jq and python3. It also needs a
bot built with `cargo build -p trader`, or one that `TRADER_BIN` names. With `DEMO_RPC` set, it
needs Foundry's `cast` as well.

```shell
DEMO_WORK_DIR=<work directory> DEMO_NODE_FILE=<file> ./scripts/demo-bots.sh start
DEMO_WORK_DIR=<work directory> ./scripts/demo-bots.sh stop
```

`<work directory>` is an absolute path. For `start`, no directory may exist at that path yet. The
script creates the directory to hold the bot's keys, its config, its log and its process ID. For
`stop`, give the same path that `start` was given. `<file>` holds the `[node]` section that
`scripts/dev-stack.sh` prints.

- `start` writes a key for each account and one config, funds and declares the accounts, and runs
  the bot in the background.
- `stop` ends exactly the bot that `start` started from that directory.

The script prints the console's address and password, so that the accounts' figures can be watched
and managed after one login. The script's header lists the environment variables it reads,
including the number of accounts and the console's port.

## License

The crate is licensed under the Apache License 2.0, whose text is in [`LICENSE`](../../LICENSE).
