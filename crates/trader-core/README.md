# trader-core

This crate holds the bot's decision logic. It derives each market's reference price from the public
log, as the engine computes it from the quotes of the market's sources. A bar is a market's last
reference price in a window of fixed length. The crate holds the bars, the indicators and the six
strategies. It also holds the controls that turn a strategy's target into an order, or into no
order.

## What it is for

The [`trader`](../trader/README.md) binary feeds this crate the log's price updates and each
account's state, and sends the orders it returns. The crate performs no input or output, and uses
no randomness. It reads none of these:

- a clock;
- a file;
- an environment variable;
- the network.

Time and prices reach the crate as arguments. The strategies are therefore tested without a network,
and a recorded log replays through the crate to the same decisions. Amounts use the engine's
fixed-point type, `Fixed`, from the pinned `engine-core` crate. The crate therefore computes margin
as the engine does. Margin is the collateral that the engine requires an account to hold against its
open positions.

## Strategies

Each strategy reads the closing price of each bar and chooses a target position: long, short or
flat. Its parameters are counted in bars. The crossover strategies are flat only while their two
lines are equal. The reversion and breakout strategies keep their target between the signals that
the table lists.

| `kind` | What it computes | Long | Short | Flat |
| --- | --- | --- | --- | --- |
| `sma_crossover` | Simple moving averages of the closing prices over `fast` and `slow` bars | While the fast average is above the slow one | While the fast average is below the slow one | While the two averages are equal |
| `ema_crossover` | Exponential moving averages over `fast` and `slow` bars | While the fast average is above the slow one | While the fast average is below the slow one | While the two averages are equal |
| `macd` | The MACD line, the difference of two exponential averages, and its signal line | While the MACD line is above its signal line | While it is below | While the two lines are equal |
| `rsi_reversion` | The relative strength index over `period` bars, with Wilder's smoothing | When the index falls to `oversold` | When the index rises to `overbought` | When the index reaches `exit` |
| `bollinger_reversion` | Bollinger bands, `width` standard deviations around the average of `period` closing prices | On a closing price below the lower band | On a closing price above the upper band | On a closing price that reaches the middle band |
| `donchian_breakout` | The highest and lowest of the previous closing prices | On a closing price above the highest of the previous `entry` closing prices | On a closing price below their lowest | A long position goes flat when a bar closes below the lowest of the previous `exit` closing prices, and a short one when a bar closes above their highest |

Each indicator is updated in constant time per bar, from a fixed window. The strategies' tests
check them against answers worked out independently of the code.
[Configuration](../../docs/configuration.md#accountstrategy) gives each strategy's parameters,
defaults and limits.

## Using it

```rust
let mut bars = BarBuilder::new(60_000, 0);
let mut strategy = params.build()?;
let mut controls = Controls::new(risk, sizing, restored_day)?;
if let Some(bar) = bars.on_command(ts, Some(mark))
    && let Some(target) = strategy.on_close(bar.close)
{
    let bar_target = BarTarget { ts, market, spec: &spec, mark, target, gap, close_first, max_slippage_bps };
    match controls.decide(&account, &bar_target) {
        Decision::Order(order) => { /* sign and send the order */ }
        Decision::Flatten => { /* close every position */ }
        Decision::AtTarget | Decision::Refused(_) => {}
    }
}
```

- `BarBuilder` closes a bar at the first instruction in the log past the bar's window. Each window
  is one bar length long, and starts at a whole multiple of the bar length from the Unix epoch.
- `StrategyParams::build` builds a strategy from its config section.
- `Controls::decide` applies the account's controls to a target, as the next list shows. It returns
  an order, or the reason for placing nothing. When the daily loss limit is reached, it returns a
  request to close every position.

A position's notional value is its size times its price. An account's equity is its cash plus the
profit or loss of its open positions, and leverage is notional value over equity. The controls are
these:

- the position's size and the leverage cap;
- the risk limits;
- the margin buffer, and positive cash;
- the minimum holding time;
- the market's trading hours.

## Layout

| Module | Responsibility |
| --- | --- |
| `marks` | A market's stored venue quotes and its reference price, derived as the engine derives it, with no price while a market with trading hours is closed |
| `bars` | Bars of the reference price over windows of the server's time |
| `sma`, `ema`, `rsi`, `bands`, `extremes` | The indicators |
| `strategy`, `strategies` | The strategies, their config section and their parameter checks, and the order that moves a position to its target |
| `sizing` | The size of a new position, and its leverage cap |
| `risk` | The risk limits, and the daily loss limit |
| `margin` | Equity and the margin requirement, as the engine computes them |
| `hours` | Whether a market is open, and the first bar after a closure |
| `controls` | The decision that turns a target into an order, a request to close every position, or nothing |

Each module's own documentation describes its files.

## Testing

```shell
cargo test -p trader-core
```

The unit tests sit beside each module. The integration tests in [`tests/`](tests) drive the crate
through its public API. One test follows the simple moving-average crossover from prices to orders,
against answers worked out by hand. Another checks the other five strategies against answers
recomputed independently. A third checks the strategies' config sections, their limits and their
edge cases.

## License

The crate is licensed under the Apache License 2.0, whose text is in [`LICENSE`](../../LICENSE).
