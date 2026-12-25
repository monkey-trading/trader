# How the bot works

This page describes what the bot does from the moment it starts until it stops. It covers how the
bot checks the trading server, how it turns the server's public log into bars and orders, and how it
paces its requests. It also covers how the bot stops, and what it does when it meets something it
cannot follow. Last, it covers the `trader accounts` commands that fund an account and withdraw
from it.

- [Verifying the trading server](#verifying-the-trading-server)
- [Many accounts on one stream](#many-accounts-on-one-stream)
- [Requests, rate limits and nonces](#requests-rate-limits-and-nonces)
- [Bars and warm-up](#bars-and-warm-up)
- [From target to order](#from-target-to-order)
- [Stopping](#stopping)
- [Halting](#halting)
- [Funding commands](#funding-commands)
- [The custody chain](#the-custody-chain)
- [Keys](#keys)
- [Metrics](#metrics)
- [Performance](#performance)

The [README](../README.md) shows how to run the bot, [Configuration](configuration.md) documents
every setting, and [The console](console.md) describes the web console.

The bot trades against a trading server built from the engine repository. The engine's code calls
that server a node, and the bot's configuration and logs use the same name.

## Verifying the trading server

The trading server runs inside an enclave, a virtual machine whose memory the host machine can
neither read nor alter. The enclave's processor signs an attestation, which is a report that
identifies three things:

- the exact code that the enclave runs;
- the key that the enclave signs with;
- the key that the enclave's TLS connections present.

Before the bot makes any other call, it reads the server's attestation and verifies it with the
engine's own `engine-verify` code, at the engine commit the bot pins. The report's certificate
chain must end at a vendor root, a certificate of the processor's maker that is compiled into the
bot. The report's launch measurement is a hash of the code that the enclave started with. That hash
must match one of the release manifests that the config names.

A release manifest is the file that an engine release publishes to identify the code that it runs.

A development build can instead accept a development server's simulated attestation, which proves
nothing. If the attestation does not verify, the bot raises a Critical alert and stops before it
reads anything else.

The enclave address is the address of the enclave's signing key, as the attestation names it. The
bot accepts signatures only from that key. The TLS key that the attestation names is the only key
that the bot's connections accept from then on. The enclave address is never taken from the config.

- Every REST call goes over TLS 1.3 to a server that holds the attested TLS key. Each call carries a
  fresh random challenge, and the bot verifies the signed answer with the engine's `engine-wire`
  code.
- The bot reads the public log over one signed stream connection, and verifies every message with
  `engine-wire`. The bot refuses a gap in the sequence of messages. When the connection fails or
  falls silent, the bot resumes after the last message that it read.
- An answer that fails its check is treated as an error, never as data. An answer or stream message
  signed by another key stops the bot, as does a stream message that the bot cannot read.

## Many accounts on one stream

A market's reference price is the price that the engine computes from the quotes of the market's
sources. A bar is the last reference price in a window of fixed length. A strategy turns each
completed bar into a target position: long, short or flat.

One process trades every account in the config, each on its own key, over one stream connection.
The bot reads the log once. Each price update moves its market's reference price once, and each
combination of market and bar length has one series of bars.

A strategy with one set of parameters runs once on a series, however many accounts trade that
series. When a
bar completes, each account that trades that series receives a target position. The account's
controls turn that target into an order, or into no order.

When it starts, the bot reads the markets and each account's positions and balance. From then on,
each position follows its account's executions in the log. The bot reads the account again after
its executions, before each decision to trade, and every minute.

- **Someone else trading the account.** The bot recognises its own executions by the signatures it
  made for that account. Once the orders signed before the process started have expired, an
  execution from an order that this process did not sign means that someone else is trading the
  account. The bot then stops that account, and reports `account_shared`. The other accounts carry
  on.
- **An account that cannot start.** The bot reports `account_failed` for the account, and stops
  that account alone. The other accounts carry on, and the run exits with a non-zero status when it
  ends.

An account cannot start in any of these cases:

- the account's key does not unlock;
- the server has never credited the account, or its balance is empty;
- the account holds a market that the bot cannot follow;
- the server refuses the account.

## Requests, rate limits and nonces

The bot's requests share a small pool of HTTP/1.1 connections that it keeps open. The requests are
paced under the server's rate limits, which `[node.limits]` tells the bot. When a burst of orders
exceeds the limits, the orders wait in the order in which their bars completed, rather than failing.
Each order is signed only when the limits let it go.

An answer that asks the bot to retry later, with HTTP status 429 or 503, holds every request back
for the delay it names. A request that reads data is then sent again, but an order is not.

Every signed request carries the account's next nonce, a counter that the server accepts once.

- Each account tracks its own nonce, and moves it on after an order that the engine accepted.
- After any refusal, rejection, or order that received no answer, the bot reads the account's
  nonce again from the server.
- Each account has at most one request outstanding at a time, so its nonces reach the server in
  order.
- An order that the server rejects for its nonce never entered the log, for example because a
  withdrawal of the account used that nonce first. The bot then decides the account's target again,
  on the next nonce, once for that bar.

The bot takes the server's time for an order from a verified answer to a request that it sent
after the bar completed. It counts on from there on its own monotonic clock.

## Bars and warm-up

The bot builds each market's reference price from the log's price updates, as the engine does. The
engine counts only the quotes that are no older than the market's quote age limit. Once the log that
the bot has read covers more of the server's time than that limit, the bot holds every quote that
counts. The bot's reference price for the market is then exact.

A market with trading hours keeps only the quotes of one open session, and has no price while it is
closed.

Each bar covers one bar length of the server's time, and each bar's window starts at a whole
multiple of the bar length from the Unix epoch. The server's marks history is its record of each
market's reference price, kept in fixed windows. Bars are built only from moves of the reference
price, as the marks history records them. Bars from the history and bars built from the live log
therefore agree.

A strategy needs past bars before it can decide anything. The bot warms each series up from the
server's marks history once the log has run five seconds of the server's time past the moment the
reference price became exact. It reads the history at the widest of its window sizes that divides
the bar length:

- the bars before the bar in which the price became exact come from the history;
- that bar starts from the history's record for the bar's window;
- the price moves that the bot has seen since then complete it.

## From target to order

Each target passes the account's controls before it becomes an order. The controls work from a
snapshot of the account that matches the log. They set the order, or place none, as follows:

- **Size.** The size of a new position comes from the sizing settings, held to the leverage cap.
- **Risk limits.** The number of open positions and their total notional value are capped. A
  position's notional value is its size times its price. When the account's loss in a UTC day
  reaches the daily loss limit, the bot closes the account's positions. The bot then stops the
  account until the next UTC day, even across a restart.
- **Margin.** An account's equity is its cash plus the profit or loss of its open positions. The
  engine's margin requirement is the equity that the account must hold against those positions. No
  order adds to a position unless the equity stays above that requirement by the configured buffer.
  An order that adds to a position also needs the account's cash to stay positive.
- **Minimum hold.** A strategy does not close a position until it has been held for the minimum
  time.
- **Trading hours.** The bot follows each market's trading hours as the engine applies them. While a
  market is halted or closed, the bot sends no order in it. The first bar after a halt or a closure
  is treated as a gap.

A market's listing is the engine's record of the market's terms, and the log carries each new
listing as it applies. The terms include the margin bands, which set the margin rate for each slice
of a position's notional value. The members who govern the platform can also tighten a market's
terms at once, by a fast-path vote. The tighter terms are called a restriction.

These changes to a traded market stop the accounts that trade that market, and leave the others
trading:

- **A listing that gives the market a weekend margin.** A weekend margin rises as the market's
  weekend closure nears. The bot's margin requirement does not follow it.
- **A fast-path vote that raises the market's margin bands.** The vote puts its stricter bands into
  the market's listing at once, but the log carries no new listing for the bot to follow. The bot
  reads a market's bands only when it starts.
- **A relisting that sets margin bands below the ones the bot holds,** on any slice of notional
  value. A relisting replaces the market's listing. The engine keeps a restriction's stricter bands
  across a relisting, and the bot cannot tell whether such a restriction still applies.

A vote that the engine applies in full, rather than as a restriction, arrives in the log as a new
listing like any other. The bot follows that listing.

A share split in a traded market halts the bot, and so does a corporate action in a traded market
that fails. A step is the change from one bar's closing price to the next. A warm-up uses only the
history after the last step of more than 40% down or more than 67% up, and only a split produces
such a step. The
bot does not detect a split smaller than two for one, nor a split that happens while it is stopped.

Orders are signed market orders toward each strategy's target, on the account's next nonce, quoted
at the last reference price. When the server declines an order, the bot logs the server's reason
and tries again on the next bar. The engine may reject the reversal of a position as a whole. The
bot then sends it again as a reduce-only order that closes the position, followed by an opening
order.

The bot does not send an order for a bar that is more than half a minute behind the server's time.
It measures that delay both by the time of the bar's stream message and by the server's time when
the order would be sent.

The bot also does not send an order before the log has passed the expiry of the account's last order
in that market. The bot also waits for the log to pass the expiry of any order that an earlier
process may have signed for that account and market. Each order's execution therefore reaches the
account's position before the bot decides again in that market. Orders expire 30 seconds after they
are signed, and no order exceeds the engine's limit on a single instruction's size.

## Stopping

On SIGINT or SIGTERM, the bot first waits until the log has passed every order that could still
be executed. `[node] request_timeout` is how long one call to the trading server may take, 10
seconds by default. The wait for the log takes at most 35 seconds plus `request_timeout`, which is
at most 45 seconds with the default.

The bot then cancels each account's working orders. For an account with `close_on_stop`, it also
closes the account's positions:

- The position in each market is closed with that market's strategy's maximum slippage, at the
  server's current reference price. The bot reads that price again once its reading is two seconds
  old.
- The server closes at most a billion units in one request. While closing leaves part of a
  position open, the bot closes the rest on a fresh nonce, for at most a minute.

The bot signs each cancellation and each request to close a position at most three times in all:

- The server may reject the request because of its nonce. The bot then signs the request again on
  the next nonce.
- The server may answer with a request to try again later. The bot then signs the request again
  once the delay that the server names has passed.

If the stop leaves a working order or a position behind, the bot raises an alert and exits with a
non-zero status. It does the same when it cannot confirm that it left none. The stop takes the wait
for the log, followed by a few requests for each account, paced under the rate limits. A second
signal does not cut it short. A supervisor's grace period must therefore be longer than the stop,
and longer still with many accounts. The [README](../README.md#stopping-the-bot) gives the figures.

## Halting

The bot halts in any of these cases:

- it reads an answer or a stream message signed by another key;
- it meets a log message or a market listing that it cannot follow;
- every account has stopped.

A halt changes nothing. The bot cancels no order and closes no position, and leaves the accounts as
they are for their owners to inspect. It raises a Critical alert and exits with a non-zero status.

## Funding commands

`trader accounts` acts for every account in the config, or for each one that `--account` names. The
eligibility declaration is the statement of an account's class of client that the server requires
before it credits a deposit. MONKEY is the platform's token.

The vault is the contract that holds the accounts' USDC. The custody chain is the blockchain on
which the vault runs, and every transaction on that chain pays gas, a fee in ether. The optional
funding key, which `[funding]` names, can pay that gas and fund deposits.

- `status` shows each account's eligibility declaration, wallet, balance, unclaimed MONKEY and
  withdrawals.
- `declare --class <professional|eligible-client>` shows the statement for that class of client.
  It records the statement, signed by the account, only for an account that you confirm. You
  confirm an account in the terminal or with `--confirm <address>`. The command needs only the
  trading server, and no `[chain]` section.
- `deposit --amount <USDC>` approves the vault for the amount and deposits it from the account's
  wallet, through the vault's `deposit`. With `--from-funding`, it deposits from the funding key's
  wallet, through `depositFor`. It then waits for the server to credit the deposit, and reports a
  deposit that the server holds until the account declares its eligibility.
- `claim` claims each account's MONKEY with the server's proof, through the vault's
  `claimEmissions`. With a `[claims]` section, `trader run` claims by itself once the unclaimed
  amount reaches a threshold.
- `withdraw [--amount <USDC>]` requests a signed withdrawal, which joins a first-in, first-out
  queue. For each part that the queue approves, the server issues a signed authorisation. As each
  authorisation arrives, the bot submits it through the vault's `withdraw`, which pays that part.
  The command ends once nothing more of the request remains in the queue.
- `withdraw` without an amount pays what has already been approved.

Declarations are paced under the server's budget for new accounts, which
`[node.limits] fresh_accounts` sets.

The bot sends a deposit again only once the vault records no deposit from any of the transactions
signed for it. The bot reads those records at a block by which another transaction from the payer
has used the nonce of the last transaction signed for the deposit.
A deposit therefore never goes in twice, whatever the endpoints' receipts say.

The bot asks for a new withdrawal authorisation when one has expired unpaid. It also asks again
after a while if none arrives. The vault may reject an authorisation because of the chain's time or
a change of signing key. The bot then waits for the authorisation to be replaced.

Every payout goes to the account's own address. The vault pays a claim or a withdrawal to the
account it names, and the bot names only an account whose key it holds. The bot also checks that
each payout's authorisation names that account. The bot's interface to the token contract has no
transfer function.

The optional funding key pays the gas for claims and withdrawals, and funds deposits through
`depositFor`, but never receives a payout.

A payout or a claim that another sender made first counts as done. After a stale nonce, the bot
sends the request again on the current nonce. After an answer that asks it to retry later, it sends
the request again within the action's deadline.

A withdrawal that the server asked to retry later is the exception. The bot sends that withdrawal
again on the same nonce, which the server accepts at most once. If that nonce is then stale, the bot
reports an error rather than signing again, because the server may already hold the request.

When a declaration receives no answer, the bot reads the account's recorded declaration before it
asks again. When a withdrawal request receives no answer, the command ends with an error, because
the request may still enter the log until it expires. Check `trader accounts status` before you ask
again.

A command fails when the action of any account failed, including a rejected declaration. The bot
unlocks the funding key only for the actions that the funding key pays for.

## The custody chain

The bot reaches the chain through one or more JSON-RPC endpoints, connecting to each on first use.

- A request that reads the chain goes only to an endpoint that has confirmed that it is on the
  vault's chain. The bot moves past an endpoint that fails or returns an error other than a revert.
  After one of the bot's own transactions lands, it also moves past an endpoint that is behind that
  transaction's block.
- Every transaction is estimated first, and is not sent if it would revert. The bot sends it to
  every endpoint, and follows it to its receipt even when no endpoint answered.
- The bot estimates and signs a transaction again only once another transaction from the same key
  has used the original transaction's nonce. Every endpoint must also hold no receipt for the
  original transaction, poll after poll.
- A transaction that reverts is reported with the contract's reason.
- No transaction offers a fee above the configured cap, so an endpoint that misquotes the price
  cannot spend the payer's ether.
- An endpoint's URL, and each part of it that may carry an API key, is replaced in every log line,
  output line and error, whatever the log level.

## Keys

The bot reads each account key from an encrypted Web3 Secret Storage keystore, the file that wallets
export. A development build also reads a key from a file of hexadecimal characters. The bot holds a
key only as a signing key that erases its secret when it is dropped, and never prints it. A
production build refuses the keys whose private keys this repository publishes for development.

Release binaries and images are built with the `production` Cargo feature. A build with that feature
refuses to start with a config that only suits a development server. Such a config names any of
these:

- a simulated attestation;
- an extra attestation root;
- a pinned TLS key;
- a hex key file;
- a plain-HTTP chain endpoint.

## Metrics

With a `[metrics]` section, the bot serves Prometheus metrics on a loopback address. The metrics
cover these:

- the orders placed, the orders declined and the executions, for each account and market;
- each account's equity and margin level, which is equity divided by the margin requirement;
- the stream's lag.

If the metrics listener fails, the bot stops as it would on a signal.
[Configuration](configuration.md#metrics) lists each metric.

## Performance

After warm-up, applying one log message allocates memory at most four times, for any number of
accounts. Every one of those allocations is made while the JSON parser reads and validates the
message's nesting. `crates/trader/tests/alloc.rs` holds every message of a synthetic log to that
limit.

`crates/trader/tests/hot_path.rs` replays an hour of a synthetic log through 1,000 accounts, and
holds the time per message and the memory per account to budgets.
