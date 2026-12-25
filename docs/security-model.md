# Security model

This page states what each part of trader guarantees, and then its known limits. The
[security policy](../SECURITY.md) explains how to report a vulnerability, what is in scope, and when
a report counts as a new finding. A report that rests only on a limit stated here is not a new
finding.

- [The connection to the trading server](#the-connection-to-the-trading-server)
- [The custody chain and funding](#the-custody-chain-and-funding)
- [The console](#the-console)
- [Keys and the host](#keys-and-the-host)
- [Releases](#releases)

The bot trades on a Monkey Trading trading server, which the bot's configuration and commands call
the node.

## The connection to the trading server

The trading server runs inside an enclave, a virtual machine whose memory the host machine can
neither read nor alter. The server's attestation is a quote, a report about the enclave that the
host machine's processor signs. Before any other call, the bot verifies the attestation against the
release manifests that its configuration names. A release manifest is the file that an engine
release publishes to identify the code that it runs.

The quote's certificate chain must reach a vendor root pinned in `engine-verify`. A vendor root is a
certificate of the processor's maker. The quote must also match one of the releases. From then on,
the bot accepts only connections that present the TLS key that the attestation names.

The attested enclave key is the signing key that the attestation names, and the enclave address is
that key's address.

Every call carries a fresh challenge. The attested enclave key signs the answer, the request and the
challenge together. The bot uses an answer only once that signature verifies. The bot checks every
message of its stream connection against the enclave address before it reads the message. A
production build refuses a mock attestation, an extra attestation root and a pinned TLS key.

When an answer fails its signature check, the bot halts, exits with a non-zero status and leaves the
accounts as they are. A stream connection that fails a check, or falls silent for longer than the
stream timeout, is closed and replaced.

Known limits:

- The bot accepts any release that the configured manifests list. Whoever writes the configuration
  therefore decides which code the bot trusts.
- The bot checks the attestation once, before its first call, and not again while it runs. A
  certificate that the vendor revokes after that is noticed at the bot's next start.
- Anyone between the bot and the trading server can delay or drop traffic, and signatures cannot
  prevent it.
- A supervisor that restarts the bot after it halts resumes trading without anyone examining the
  accounts first.
- If the bot is killed while it stops, the accounts it had not yet reached keep their working orders
  and positions, and nothing reports which accounts those are.

## The custody chain and funding

The custody chain is the blockchain on which the vault runs, and the vault is the contract that
holds the accounts' USDC. Every transaction on the chain costs gas, a fee paid in ether.

Every payout goes to the address of the account that signs it. The vault pays a claim or a
withdrawal to the account it names, and the bot names only accounts whose keys it holds. The
optional funding key is a key that the configuration names to pay gas and fund deposits through the
vault's `depositFor`. It never receives a payout.

The bot estimates each transaction first, and does not send one that would revert. No transaction
offers more than `max_fee_gwei` per unit of gas. A production build takes only `https://` chain
endpoints. Logs and errors name an endpoint by its place in the configuration, because its URL may
carry credentials.

Known limits:

- The bot believes what its chain endpoints report about the vault and the tokens, and checks no
  proof. An endpoint that lies can make the console show wrong balances, claims and withdrawals, or
  make the bot send a transaction that fails and costs its gas. It cannot redirect a payout.

## The console

The console serves HTTPS only, behind one login password. The bot generates the password on its
first run, prints it once, and keeps only its Argon2id hash. The password is 26 random characters,
or 130 bits. Each client, an IPv4 address or an IPv6 /64, may try to log in five times at once, and
then once every 12 seconds.

A session is a random token in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie, which lasts 12
hours. The bot holds the token only as its SHA-256 hash. Every request that changes state, or opens
the live feed, must come from the console's own origin. No route returns a key, and nothing that the
console can do moves funds away from an account's own key.

Known limits:

- Unless its configuration names a certificate, the console uses a self-signed certificate, which a
  browser cannot check. The bot prints the certificate's SHA-256 fingerprint at every start. A user
  who does not compare it with the fingerprint the browser shows can give the password to another
  server.
- The console listens on every interface, on port 8443, unless `bind` sets another address. Anyone
  who can reach that port can try to log in.
- Whoever holds the password controls every account the bot trades. They can start and stop accounts
  and strategies, close every position, and declare, deposit, claim and withdraw. They can also
  change strategy parameters within the ranges that each strategy's `bounds` key sets in the
  configuration. Claims and withdrawals still pay only each account's own address.

## Keys and the host

The bot reads each key from an encrypted keystore, and unlocks it once at startup. The bot holds the
key only as a signing key, which zeroes its secret when it is dropped. The bot never prints a key. A
production build refuses a plain hex key, and the keys this repository publishes for development.
Prometheus metrics, which name the accounts and their equity, are served only on a loopback address.
An account's equity is its cash plus the profit or loss of its open positions.

Known limits:

- The bot trusts the machine it runs on. Anyone who can read the keystores and their passwords holds
  the keys, whether the configuration takes each password from a file or from the bot's environment.
  Anyone who can read the bot's memory holds the unlocked keys.

## Releases

Only the maintainer can create a version tag, which the repository's tag ruleset enforces. The
release workflow publishes only a tag that matches the crate's version on a commit of `main`. The
image and the binaries are built with every input pinned.

Known limits:

- A release publishes the binaries' SHA-256 checksums in the same GitHub release as the binaries,
  with no separate signature. The checksums detect a damaged download, but not a release that
  someone able to publish to the repository has replaced.
