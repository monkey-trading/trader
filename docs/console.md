# The console

With a `[console]` section in its config, the bot serves a web console in a browser, over HTTPS,
behind a login. The console shows the figures of every account that the bot trades. Its controls
start and stop each account, and close the account's positions. With a `[chain]` section as well,
the console also funds the accounts and withdraws from them.

This page describes these parts of the console:

- what the console shows;
- what its controls do;
- how it is secured;
- the API that the app uses.

## Signing in

The console listens on every interface at port 8443 by default, so it is reachable at
`https://<host>:8443`. `[console] bind` moves it.

On its first run, the bot generates a self-signed certificate and a login password. The bot keeps
the certificate and its key in the console's data directory. It prints the password once, and keeps
only an Argon2id hash of the password, in `login.argon2`. Every start prints the certificate's
SHA-256 fingerprint.

To sign in:

1. Open the console in a browser.
2. Check that the certificate your browser shows has the fingerprint that the bot printed.
3. Sign in with the password.

To get a new password, delete `login.argon2` and restart the bot. `[console] tls` serves a
certificate and key of your own in place of the generated pair.

**The console's controls can stop every account that the bot trades, and close every position of
every account.
Keep the password secret, and compare the certificate's fingerprint before you sign in, because a
server that presents another certificate can capture the password.**

## What it shows

A market's reference price is the price that the engine computes from the quotes of the market's
sources. An account's equity is its balance plus the profit or loss of its open positions. The
margin requirement is the equity that the engine requires the account to hold against those
positions, and the margin level is equity divided by that requirement.

The profit fee is the share of a closing trade's profit that the engine charges. MONKEY is the
platform's token. An account's entitlement is all the MONKEY allocated to the account so far,
including what it has already claimed.

When an account's margin level falls below 0.5, the engine closes out the account. The engine closes
the account's positions one at a time until the margin level is back at 0.5 or above.

A bar is the last reference price in a window of fixed length, and each strategy reads a series of
bars. Before a strategy can decide, it needs past bars. The server's marks history is its record of
each market's reference price, and the bot loads past bars from it in a warm-up.

The overview lists every account in the config, in the config's order, and the totals across all
accounts. For each account, the overview shows these figures:

- equity, and profit and loss;
- margin level;
- positions;
- MONKEY.

Each account's page shows:

- its balance, equity, margin requirement and margin level;
- its positions, each with its market's reference price, its unrealised profit or loss as the
  engine values it, and the price at which the account would be closed out;
- its working orders and its latest executions;
- its unrealised profit, which is equity less balance, and its realised profit over the account's
  whole history of executions, after profit fees;
- its MONKEY entitlement;
- its status, which is `running`, `stopped`, `flattening` or `halted`;
- each strategy's kind, parameters, the range within which each parameter may be changed, its
  warm-up and its current target;
- an equity curve of the last 24 hours, one point a minute.

While the daily loss limit holds an account stopped, the account's status shows the day's loss, and
the time until which the account stays stopped. The equity curve is kept in memory, so a restart
starts it again.

An account that could not start is listed as halted, with the reason and no figures or controls.
When its key would not unlock, the console names the key file in place of an address. The totals
count it among the accounts, but not among those reporting figures.

Every figure comes from the trading server's verified answers. The console asks the server for each
account's figures every `[console] refresh_interval`, five seconds by default. It asks through the
same paced connections that the bot trades over. Those requests use at most half of the server's
per-address rate limit, so that orders always have the rest. With many accounts, a round of requests
therefore takes longer.

An answer signed by any key other than the trading server's verified signing key stops the bot, as
it does for the bot's own requests.

Figures update in the browser over a WebSocket feed, which sends what has changed once a second. A
control that fails says so next to the control.

## Controls

- **Start and stop** an account, or one of its strategies.
- **Change a strategy's parameters** within the limits that the config sets. The bot builds the
  strategy afresh, and warms its series up again from the server's marks history. The strategy
  decides nothing until the warm-up is complete.
- **Flatten** an account, which closes all its positions. The bot stops the account, waits for the
  log to pass its last order, cancels its working orders and closes every position. The account
  cannot be started again until the bot has finished all of these steps.

The bot acts on each request, and saves the controls in the data directory's `accounts/` directory.
A restart therefore keeps an account stopped. If a stop cannot be saved, the stop still holds, and
the console says that it was not saved.

## Funding

With a `[chain]` section, the Funding page shows these figures for each account:

- its eligibility declaration, the statement of its class of client that the server requires before
  it credits a deposit;
- its wallet and balance;
- its unclaimed MONKEY;
- its withdrawals.

The page declares, deposits, claims and withdraws for the accounts you select. It shows each
action's progress until its transactions land.

The vault is the contract that holds the accounts' USDC, and the custody chain is the blockchain on
which the vault runs. Every transaction on that chain pays gas, a fee in ether.

The optional `[funding]` key pays
the gas for claims and withdrawals, and can fund deposits, but never receives a payout. With a
`[chain]` section, the bot unlocks the funding key when it starts. The bot exits if the key does not
unlock.

- Each action runs as a background job for each account named in the request, and the job ends
  once its transactions land. An account whose job has not ended cannot start another.
- A declaration is rejected unless it carries the statement of the declared class of client.
- A request never names a destination, so every payout goes to the account's own address. No route
  moves funds away from an account's own key, and no route returns a key.
- The accounts listed are every account whose key unlocked, including those that could not start
  because the server had not yet credited them. The console still serves every listed account when
  none of the bot's accounts started.
- A job shows each transaction it sent and its state. Jobs are kept in memory, so a stop ends them.
  When the bot stops or halts, it logs each job that had not ended, with the alert
  `funding_job_unfinished`. After a restart, the figures show what landed.
- Four jobs can work at once. A job holds its place only while it signs, sends or follows a
  transaction, or while it asks the server something. Jobs that wait for a credit or a payout
  therefore do not hold up the short ones.
- One key sends one transaction at a time. Only one deposit from the funding key at a time approves
  the vault to draw the funding key's USDC, and then spends that approval.
- A transaction that is still pending when its job ends is followed to its receipt for an hour, and
  its row shows the outcome.

While the console is open, the bot fetches the funding figures in the background, using at most a
quarter of the server's per-address rate limit. It fetches first the accounts that it has never
fetched, and those that a job has changed. The console answers from the figures that the bot fetched
last.

## Security

- Sessions are random tokens in a `__Host-session` cookie that is `HttpOnly`, `Secure` and
  `SameSite=Strict`. The bot keeps only a hash of each token. A session ends when you sign out, or
  after twelve hours.
- Each client may try five passwords at once, and gains one more attempt every twelve seconds. The
  bot checks one password at a time.
- Every route except the login needs a session. Every request that changes something, and the live
  feed, must come from the console's own origin.
- A request's body must arrive within ten seconds, and may be at most 4 KiB. A funding request may
  be larger, so that it can name every account the bot trades.
- Every answer carries a strict Content Security Policy and the other standard security headers.

## The API

The app uses a JSON API under `/api`, and every route but `POST /api/login` needs a session.

| Route | Purpose |
| --- | --- |
| `POST /api/login`, `POST /api/logout`, `GET /api/session` | Sign in, sign out, and check whether the session is live |
| `GET /api/accounts` | Every account with its newest figures, and the totals |
| `GET /api/accounts/{address}` | One account, with its whole equity curve |
| `GET /api/accounts/{address}/fills` | The account's latest executions |
| `POST /api/accounts/{address}/start`, `stop`, `flatten` | The account's controls |
| `POST /api/accounts/{address}/strategies/{id}/start`, `stop` | A strategy's controls |
| `PUT /api/accounts/{address}/strategies/{id}/params` | A strategy's parameters, within the limits that the strategy's `bounds` key sets |
| `GET /api/live` | The WebSocket feed of what changed, once a second |
| `GET /api/funding` | Each account's funding figures and jobs |
| `POST /api/funding/declare`, `deposit`, `claim`, `withdraw` | The funding actions, for the accounts the request names |

Whole numbers are JSON numbers, and decimal amounts are strings. The list of accounts and the live
feed carry only the newest point of each equity curve, which a client appends to the curve it read.

A refusal's body is `{"error": "<message>", "code": "<code>"}`. A client matches on the code, and
shows the message. The codes of a refused request include these:

| Code | Meaning |
| --- | --- |
| `session_required` | The request carries no live session, so the client must sign in first |
| `foreign_origin` | The request came from an origin other than the console's own |
| `rate_limited` | The client has made too many sign-in attempts, and must wait for the time that `Retry-After` names |
| `body_timeout` | The request's body did not arrive in time |
| `flatten_in_progress` | The account or strategy cannot be started while the account is being flattened |
| `account_halted` | The account is halted, so its controls do nothing |
| `out_of_bounds` | A changed parameter lies outside the limits that its `bounds` key sets |

An account that could not start carries a code that says why:

| Code | Meaning |
| --- | --- |
| `key_locked` | The account's key did not unlock |
| `account_refused` | The account could not be made ready, for example because the config lists it twice |
| `account_unread` | The server's answer for the account could not be read |
| `no_balance` | The server has never credited the account |
| `position_elsewhere` | The account holds a position in a market that its config does not trade |
| `controls_unreadable` | The controls that the console saved for the account could not be read |
| `market_unsupported` | A market that the account trades is not listed, or the bot cannot follow it |

## The app

The app is a Vite, React and TypeScript single-page app in `console/`. The bot serves the app at
`/`, and routes any other page path to its `index.html`. A binary built without the app serves a
page that says so. Building the app needs the Node.js version in `console/.nvmrc`, and npm.

To build the app into the bot:

1. Build the app. `npm run build` writes it to `console/dist`.

   ```shell
   cd console
   npm ci
   npm run build
   ```

2. Build the bot after the app. The bot embeds `console/dist` when it is built, and then serves the
   app at `/`. The parentheses keep the shell in `console/` for the commands below.

   ```shell
   (cd .. && cargo build --workspace)
   ```

To work on the app without a bot, run the stand-in API from `console/`. It serves four sample
accounts, one of whose keys would not unlock, over plain HTTP on loopback, and prints its address
and password:

```shell
npm run stub
```

`npm run dev` serves the app with Vite's development server on `127.0.0.1`. It forwards `/api` to
the bot's console at `https://127.0.0.1:8443`. With `CONSOLE_BOT_URL` set, it forwards `/api` to
that address instead, such as the stand-in's.
