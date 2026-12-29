---
name: readme-writing
description: >
  Use this skill before writing or editing any page that a person outside the project reads, such
  as a README, SECURITY.md or a page under docs/. The skill holds each page to the help-text
  standard of the Monkey Trading web app.

  The skill covers the standard, its examples, the words to use and each page's sections. It also
  covers what never goes in a page, the policy and guide patterns, moved text, commands and the
  final check. It is modelled on go-ethereum's README, and overrides any older README template.
---

# Writing a README and other public pages

Every page that a person outside the project reads is held to one standard. These pages are the
README, each crate's or directory's README, `SECURITY.md` and the pages under `docs/`. The standard
is the one that the interface-copy rule of the Monkey Trading web app sets for the app's help text.
The owner has called that help text the best written English in the project.

- [The standard](#the-standard)
- [Who reads it](#who-reads-it)
- [The model: go-ethereum's README](#the-model-go-ethereums-readme)
- [What goes in a root README](#what-goes-in-a-root-readme)
- [What goes in a crate, package or directory README](#what-goes-in-a-crate-package-or-directory-readme)
- [What never goes in a page](#what-never-goes-in-a-page)
- [Where moved text goes](#where-moved-text-goes)
- [Other public pages](#other-public-pages)
- [Prose and layout](#prose-and-layout)
- [Commands](#commands)
- [Status and limits](#status-and-limits)
- [When to update a page](#when-to-update-a-page)
- [Check before it lands](#check-before-it-lands)

The web app, in which traders trade, lives in a separate repository, and is not this bot's console.
This skill carries everything that it needs from the web app's rule.

A README is also the front door. A stranger who has just found the repository wants to know what it
is, how to get it and what it provides. They then want to know how to run it, how to talk to it, how
to help, and under what licence. A README answers those questions in that order, for the code as it
is today, and links out for everything else.

## The standard

Write as an experienced engineer or a broker's documentation team writes. Use complete, formal
sentences that flow, one idea each, in the standard terms of the field. A native English speaker who
reads the page once, from top to bottom, must understand every sentence. The owner's example comes
from the engine's API reference.

> **Before:** The server handles every instruction it accepts as a command. It records its commands
> in its public log in the order in which it processes them, and a command's seq is its sequence
> number in that order, starting from 0.
>
> **After:** The server handles every valid instruction it receives. It records the processed
> commands in a public log in the order that they are processed. Each command carries a `seq`
> identifier, which represents the order of processing and starts at 0.

The Before text is short, yet the reader cannot tell what each "its" refers to. Short sentences are
necessary but not enough. Each sentence must also name its subject, use the words a reader already
knows, and say one thing.

### Sentences

- **Context first, then what happens, then its consequence for the reader.** Put each in its own
  clause, and usually in its own sentence.
- **At most 30 words a sentence.** Most sentences hold 15 to 20 words. A sentence that needs more
  holds two ideas, and becomes two sentences.
- **One condition per clause.** Never stack conditions in one sentence, as in
  `while … while … or while …` or `once … then … unless …`. Two conditions take two sentences, or a
  short list.
- **Name every subject.** Never use "this", "it", "its" or "that" for something the sentence, or the
  one before it, has not named. When two things could be meant, repeat the noun.
- **No compressed asides.** Write `, spread included,` as "including the spread", and write a
  parenthesis that defines a term as a sentence of its own.
- **No colon chains.** A colon introduces a list or a table, never the second half of a sentence.
- **No chains of facts.** Three facts joined by "and … so …" are three sentences.
- **No engine shorthand as nouns.** Write "closing a position", not "a close", and use the standard
  term from [Words to use](#words-to-use).
- **Formal register.** Write "does not", "cannot" and "you would", never a contraction. Never write
  "we" or "I", except for a security policy's commitments
  ([A security policy](#a-security-policy-securitymd)).
- **Introduce each code identifier in a full sentence.** Keep the identifier a reader meets in
  commands or output, and say what it is the first time. An example is "Each command carries a
  sequence number, `seq`, which starts at 0."
- **Read it aloud.** Rewrite any sentence that you would not say to a colleague, or would have to
  say twice.

### Before and after

The owner's example above comes first. These pairs are adapted from rewrites of this repository's
pages.

| Before | After |
|---|---|
| A halt, for an answer or frame signed by another key, a log message or listing the bot cannot follow, or every account having stopped, changes nothing: no cancel and no close, so the accounts are left as they are for their users, with a Critical alert and a non-zero exit | The bot halts when it reads an answer or a stream message signed by another key. It also halts when it meets a log message or a market listing that it cannot follow. It halts as well when every account has stopped. A halt changes nothing. The bot cancels no order and closes no position, and leaves the accounts as they are for their owners. It raises a Critical alert and exits with a non-zero status. |
| On SIGINT or SIGTERM the bot cancels each account's resting orders and, with `close_on_stop`, closes its positions, which takes the log's wait of up to 45 seconds and then, for each account, about six requests (reads, a nonce, a cancel and a close) paced under the node's `[node.limits] per_ip`, 50 a second by default. | On SIGINT or SIGTERM, the bot cancels each account's working orders. For an account with `close_on_stop`, it also closes the positions. It first waits for the log to pass every order that could still be executed. `request_timeout` is how long one call to the trading server may take, 10 seconds by default. The wait takes at most 35 seconds plus `request_timeout`, which is 45 seconds with the default. It then sends about six requests for each account. They read the account and its nonce, cancel its orders and close its positions. The requests are paced under the server's `[node.limits] per_ip` limit, which is 50 requests a second by default. |
| At this loss in a UTC day the account is flattened and stopped until the next day: `{ usd = "..." }`, above 0, or `{ equity_bps = ... }`, from 1 to 10,000 bps of the day's opening equity. | `daily_loss` is the loss in one UTC day at which the account's positions are closed and the account is stopped until the next day. Set it as `{ usd = "..." }`, a dollar amount above 0. Or set it as `{ equity_bps = ... }`, from 1 to 10,000 bps of the day's opening equity. |
| Each account tracks its own nonce, moved on after an order the engine used, and read again from `/v1/accounts/{address}/nonce` after any refusal, rejection or unanswered order. | Each account tracks its own nonce, and moves it on after an order that the engine accepted. After any refusal, rejection, or order that received no answer, the bot reads the account's nonce again from `/v1/accounts/{address}/nonce`. |

### Words to use

The engine's code and the agent index use a shorthand that no reader outside the project knows. A
public page uses the plain or industry term instead. Where a reader meets the code's name in a
command, a config key or output, the page keeps that name and defines it once in a full sentence.

| Instead of | Write |
|---|---|
| the node, a node, in prose | the trading server; a page showing commands or config says once that a node is a running trading server |
| a command, for what a client sends | an instruction or a request; a command is what the trading server records in its log |
| seq, stamp | the sequence number and the timestamp, naming `seq` once where output shows it |
| a close, an add, a reversal | closing a position, adding to a position, reversing a position |
| a fill opens, a close pays | the part of the trade that opens a position; the trader pays |
| realised gain or loss | realised profit or loss; a winning or losing trade |
| resting orders | working orders, for traders; developers meet `resting` in the API, defined once |
| refused, takes an order | rejected, accepts an order |
| in force, bound | current or that applies; limit or maximum |
| the house, NAV | the house, defined once as the account that takes the other side of every trade; net asset value (NAV) |
| epoch, period | staking period, reward period; `epoch` kept where output shows it, defined once |
| signer | signing key |
| the account read | the account endpoint, `GET /v1/accounts/{address}` |
| a bar, the strategy fires | a price bar of a set length; the strategy sends an order |
| bps | basis points (bps), hundredths of a percent, defined once |
| `from V59`, `since V90` | the rule as it is today; see [What never goes in a page](#what-never-goes-in-a-page) |

Product names stay as they are: MONKEY, USDC, Monkey Trading. A term the reader meets in commands or
their output, such as enclave, attestation or checkpoint, is defined once and then used. It is not
replaced with a friendlier word.

## Who reads it

Write for two readers, in this order:

1. **Someone deciding whether this is for them.** They read the title line and the first paragraph,
   and perhaps the status. Everything they need in order to decide is there.
2. **Someone trying to use it.** They skim the headings to find their case, copy a command and run
   it. Everything they need for their case is under one heading, in the order they will do it.

A maintainer who already knows the code is not the audience. Their reference is the code, its module docs and
`agents/AGENTS.md`. The module docs and the index follow [plain-writing](../../rules/plain-writing.md). An
index entry or comment not yet rewritten to plain-writing is still compressed, so read such text for facts,
never for voice.

## The model: go-ethereum's README

Read [go-ethereum's README](https://github.com/ethereum/go-ethereum#readme) before writing one. Note
what it does:

- **One line of identity** sits under the title. The line reads "Golang execution layer
  implementation of the Ethereum protocol.", with no adjectives and no pitch.
- **Building** names the prerequisites with their versions, then gives the one command.
- **Executables** is one table of each binary, what it is for, and an example invocation.
- **Running** opens with concrete hardware requirements. It then walks the common cases in order of
  how many people have them, from a full node on mainnet to a private network.
- **Each case** states the reader's goal and gives the exact command. It then says what the command
  does and which defaults it sets.
- **Warnings** appear once, in bold, where the reader could hurt themselves, and say what the danger
  is.
- **Depth is linked, not copied.** The full flag list and the developer guide live on their own
  pages.
- **Contribution** is short. It names the steps of a pull request, the formatting conventions and
  the commit prefix, with an example.
- **License** says which code is under which licence, and which file holds each licence's text.

## What goes in a root README

Use these sections in this order, and leave out any that has nothing true to say:

1. **Title and one line.** Give the project's name and one sentence that says what it is, in the
   reader's terms. A short paragraph may follow on what makes it different, stated as facts the code
   makes true.
2. **Status.** Give one short paragraph or a small table. Say what runs for real, what runs against
   local stand-ins, what is not built yet, and whether it holds real funds. Use the present tense,
   with no dates of past work and no list of everything that has landed. Follow it, under its own
   heading, with the engine commit that the bot supports, and what happens against a server built
   from another.
3. **How it works.** Give the model a user needs to predict the bot's behaviour. Say what it
   verifies before it acts, what it does with each bar, when it sends an order and when it refuses
   to, how it stops and when it halts. Use a table where the reader compares values, such as
   strategies or config keys, and link the `docs/` page or the code for the detail.
4. **Getting it.** List the prerequisites with exact versions, then give the build command. Say
   where any releases or images are.
5. **What you get.** Give a table of the binaries, packages or services, one line each, with an
   example invocation. A project with one binary and many subcommands tables the subcommands, then
   lists its other artefacts, such as the crates, the console app or an image, in a second table.
6. **Running it.** Walk the common cases, most common first, each under its own heading. Each case
   gives the reader's goal and the exact command, in a fenced `shell` block. It then says what the
   command does, its defaults (ports, data directory, which parts are mocked) and how to tell it
   worked.
7. **Talking to it.** Describe the interfaces a program uses, such as an API, a stream or a CLI.
   Give the options that turn them on and their defaults, and link the full reference.
8. **Verifying it**, where the project makes trust claims. Give the exact commands a reader runs to
   check each claim, and say what each check proves.
9. **Contributing.** Say how to send a change, give the coding conventions in a few bullets, and
   give the commit and title format with an example. Say what CI checks, that a maintainer approves
   each pull request, and where to ask first about a large change.
10. **Security.** Give one line that points to `SECURITY.md` and says how to report privately.
11. **License.** Say which code is under which licence, and name the file that holds each licence.

A root README usually runs to 150 to 300 lines. A README past 400 lines is carrying something that
belongs in a linked page.

Some topics, such as every config key or how the bot stops, halts and funds accounts, need more
than about 100 lines. "How it works" then keeps only the model. It gives a few paragraphs and
the one or two tables a newcomer needs. The rest goes in a linked page under `docs/`, written to
this skill's standard. Formal sentences run longer than compressed ones, so a README a little over
300 lines is better than a shorter one in shorthand.

## What goes in a crate, package or directory README

A crate README tells someone who opens the directory what the crate is for, and how to use and test
it. It uses these sections, in this order:

1. **Title and one line.** Give the crate's name and say what it does.
2. **What it is for.** Give a short paragraph on its job and what depends on it. Name the one or two
   properties that the crate guarantees, such as no IO, or acting only on signed answers.
3. **Using it.** Show the entry points a caller uses, such as types, functions, binaries or
   endpoints, with a short example.
4. **Layout.** Give at most a table of its top-level modules or directories, one line each, saying
   what each is responsible for. Never give one row per file.
5. **Configuration.** List the environment variables or config sections it reads, with defaults.
   Leave the section out if there are none.
6. **Testing.** Give the commands that test it, and say which need extra tools or a quiet machine.
7. **License.** Give one sentence.

A crate README runs to 40 to 150 lines. A crate that needs more is documenting its internals, which
belong in module docs (`//!`) next to the code they describe.

## What never goes in a page

- **History.** A page states the bot as it is. It never narrates a change, with phrases such as
  `from V59`, `now`, `no longer`, `previously`, `was changed to` or `since #123`. It never lists the
  engine commits that the bot supported before. History lives in the release notes and in git.
- **Versions a rule applies to**, except where a reader must know them, such as the engine release
  that a feature needs. One sentence then names the versions as a plain fact, such as
  `protocol version V98 and later`.
- **Accretion.** A change never appends a sentence that describes itself. It rewrites the passage it
  affects so that the passage reads as if written today, and deletes what is no longer true.
- **Inventories.** Never list every file, test, script, alert or config key. Name the few the reader
  needs, and link the directory or reference that holds the rest.
- **Internal references.** Never give an issue number, a decision id, a pull request, a branch, a
  review round, a finding id or an audit label. If a fact matters, state the fact.
- **How the project is run.** Never describe waves, milestones, agent workflow, review loops or
  session notes. The rules a contributor meets go in the contribution section, one sentence each,
  and everything else stays in `agents/`.
- **Unbacked claims.** Never write "fast", "secure", "robust", "seamless", "battle-tested",
  "production-grade", "comprehensive", "powerful" or "simply". State the number or the mechanism.
- **Other organisations' names.** Never name another organisation, a competitor or a reference
  product. Name a vendor that the code uses where the reader needs it.
- **Claims about returns.** Describe a strategy by what it computes and when it trades. Never say
  that a strategy has an edge, or that it lacks one, and never state or imply what it earns.
- **Legal analysis.** Never include legal analysis of any kind.
- **Decoration.** Use no emoji, and no badge unless it is true and useful, such as CI status, docs
  or chat. A short page has no table of contents, and no heading sits over a single sentence.

## Where moved text goes

A rewrite that takes text out of a page moves each true fact to where its reader looks for it:

- **Rust internals** go to the `//!` documentation of the module that implements them.
- **The console app's internals** go to the TSDoc comment of the module that implements them.
- **A procedure or a reference** that a user follows, such as every config key, goes to a page under
  `docs/`.
- **The engine's rules** are linked from the engine's documentation, never copied in full.

Text that becomes a comment follows [code-comments](../../rules/code-comments.md). It is cut to the
sentences the code needs, not pasted whole.

A page longer than about 300 lines opens with a list of links to its `##` sections. The list comes
after the first paragraph, so that a reader can go straight to their case. A shorter page has no
such list.

## Other public pages

A page that has grown by one paragraph per change is rewritten as a whole, as a README is, with
every true fact kept.

### A security policy (`SECURITY.md`)

A security policy's readers are a researcher deciding whether to report something, and a user
deciding what the bot can be trusted for. The policy opens with where and how to report privately,
what to include, and what not to do. It then says what happens next, what is in scope and what is
not. It links `docs/security-model.md`, which says what each component is trusted for and its known
limits.

The policy speaks as "we" for the project's commitments: its response times, its handling of a
report, disclosure and safe harbour. This is the one exception to the rule against "we".

The security model opens with links to its sections, whatever its length. Each limit in the model
is one item of one to three sentences. Each item says what an attacker or a failure can do. It then
says what limits that harm. A rewrite keeps every limit with its exact value, and never softens or
drops one to shorten the page.

### A guide under `docs/`

A guide's reader is a user setting something up or fixing it, such as running the bot or its
console. Each guide, or each procedure within one, follows the same order:

1. **When to use it.** State the goal, symptom or decision that brings the reader here, in one or
   two sentences.
2. **What it does.** Say what runs, what it sets up, and what is real or simulated.
3. **What to do.** Give numbered steps, one action each, with the exact command in a fenced block
   and the output that shows it worked.
4. **How to tell it worked.** Say how to tell, and what to do when it did not.

Background that the reader does not need in order to act goes after the procedure, or in the code's
comments. A warning sits in bold at the step it applies to.

## Prose and layout

Follow [writing-style](../../rules/writing-style.md), and also:

- **Second person and present tense:** "You can run the bot against a local chain." "The engine
  rejects an order when…"
- **Short paragraphs,** of at most five lines. A paragraph that lists more than three things is a
  list.
- **Lists** for flags, options, steps and requirements. **Tables** for anything the reader compares
  across rows. **Prose** for how things work and why.
- **Define a term once,** the first time it appears, in words that a trader or developer outside the
  project knows. A page that both traders and developers read defines each side's terms for the
  other.
- **For developers,** define basis point, mark price, notional and margin. **For traders,** define
  enclave, attestation and replay.
- **Values not yet confirmed** carry the word "proposed" next to the value. They are never left out,
  and never stated as settled.
- **Concrete over general:** give versions, sizes, ports, defaults, times and limits, with units.
- **One warning per hazard,** in bold, where the reader would act on it, saying what goes wrong.
  Never stack notes at the top.
- **Wrap prose at 100 columns,** with one space after a full stop, in the spelling the repository
  already uses. Never break a table, URL, code span or link text across lines. Break a long command
  with `\` at an argument boundary.

## Commands

- Every command block copies and runs as it is. It has no prompts, no elided output, and no
  placeholder the reader cannot fill.
- Use `<angle-brackets>` only for values the reader must supply, and say what they are right under
  the block.
- Run every command in a public page from a fresh clone, or a fresh worktree, at the commit that
  adds it. Observe its stated result. When it needs a tool, the prerequisites list the tool with a
  version.
- A command that needs hardware, accounts or hours the writer lacks still goes in the page. The page
  says what the command needs and what it produces.
- Show each command with its real defaults, such as ports and paths, and name the setting or
  variable that overrides each. Where a default is in use on your machine, verify the command with
  overrides. Never stop or disturb whatever holds the default.
- Put the expected result after the command: what prints, which port listens, or which file appears.
- Prefer the repository's own scripts and its `cargo` or `npm` commands to long hand-written
  pipelines.
- A pull request that changes a public page lists each command that its author ran, with the
  command's result. The list comes after the bullets of the body and before the issue line. It then
  names each command that the author did not run, why, and what ran in its place.

That list in the body is the evidence that [Check before it lands](#check-before-it-lands) asks for.
It is the one exception to the rule in `agent-create-pr` against a test plan in the body.

## Status and limits

State status as a short present-tense table or paragraph:

| Part | State |
|---|---|
| Trading | Runs against a development trading server |
| Funding and withdrawals | Run against a local chain |
| Releases | None tagged yet |

Say plainly what holds no real funds, what is mocked and what is not built. Keep the limits that a
user must know in "How it works" or the running instructions, and never in a disclaimer. Two such
limits are orders left behind by a kill during the stop, and withdrawals waiting in the queue.

## When to update a page

- A change to a command, flag, default, port, path, prerequisite or user-visible rule updates the
  passage that states it. The update goes in the same pull request, in the README or the `docs/`
  page.
- A new feature updates "How it works" only if it changes a user's prediction of the bot's
  behaviour. It then rewrites that passage, rather than adding a paragraph.
- A change of the pinned engine commit rewrites the "Supported trading server" passage to name the
  commit and the servers that the bot supports. It never adds a paragraph about the previous
  commit.
- A change to internals updates the module docs, not the README.

## Check before it lands

A reviewer reads every passage that a change adds or edits on a public page against this list. A
dropped or changed fact, figure, command, limit, warning or heading is at least High. Any other
passage that fails an item is at least a Medium finding, and keeps a higher grade when it also
breaks another rule for public text. A page that a change rewrites whole is read whole. The rest of
a page that a change only touches is not a finding against it.

- [ ] The first line says what this is, in words a stranger understands.
- [ ] A reader can find their case from the headings alone.
- [ ] Every command was run from a fresh clone and its result is stated, or the pull request names
  why it was not run and what ran in its place.
- [ ] No sentence narrates history, a version transition, or how the project is run.
- [ ] No issue, pull request, decision or finding number appears.
- [ ] No list of every file, alert, key or test appears.
- [ ] Every number has a unit, and every claim is a mechanism or a measurement.
- [ ] Each warning is stated once, where it applies.
- [ ] The prose calls the engine's running service the trading server. "Node" appears only where
  commands, config keys or output use it, and is defined once.
- [ ] The length is within the target, or the excess has moved to a linked page.
- [ ] Every sentence names its subject, holds one idea and one condition, and uses the words in
  [Words to use](#words-to-use). No sentence compresses a condition into an aside.
- [ ] A rewritten page keeps every fact, figure, command, limit, warning and heading of the page it
  replaces.
- [ ] Every commit hash in prose is a link to the commit.
- [ ] No sentence names a competitor or a product that the design is modelled on. No sentence says
  what a strategy earns, or whether it has an edge.
- [ ] No sentence has more than 30 words, no paragraph or list item has more than five lines, and
  no sentence uses a contraction.
- [ ] A stranger who reads the page top to bottom understands every sentence on the first reading.
  Cut every sentence that reader would skip.
