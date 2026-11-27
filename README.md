<div align="center">

# 🤝 Hyperliquid Perp Market Maker Bot Baveron — community-driven full automation for automated your...

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://1Deadpool-g1.github.io/hyperliquid-perp-market-maker-bot-baveron/)

[![code](https://img.shields.io/badge/CODE-PYTHON-2ea44f?style=plastic&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/PIPELINE-GREEN-2ea44f?style=plastic&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-RELEASED-2ea44f?style=plastic&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-CORE-34b759?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-699-1a7f37?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>BTC</strong>:&nbsp;<code>1B8rdx6ogZDCEfagibovKjhmcnrRX2oG4L</code></p>
</div>

</div>

---

Meet Baveron, a fully automated market-making bot built for Hyperliquid perpetuals that keeps your strategies running smoothly around the clock. It's packed with configurable spread and inventory controls, adaptive quoting logic, and real-time risk management so you can tailor every detail to your trading style. Designed with the community in mind, it's easy to extend, simple to reason about, and friendly to both newcomers and seasoned market makers. Whether you're fine-tuning a single market or scaling across many, Baveron handles the heavy lifting while you stay in control.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Fully automated market making** — set it up once and let the bot handle quoting, order placement, and position management on its own, no babysitting required.

- **Perpetual futures ready** — built specifically for perp markets, with support for long and short exposure, funding-aware logic, and margin-conscious behavior.

- **Smart spread and quote management** — configurable spreads, order sizes, and refresh intervals so you can tune the bot to your risk appetite and market conditions.

- **Risk controls built in** — position limits, max exposure caps, and safety checks help keep things sane when the market gets wild.

- **Auto refresh and re-quoting** — the bot continuously updates its orders to stay competitive without you lifting a finger.

- **Flexible configuration** — a clean config file lets you adjust pairs, sizing, spreads, and timing to match your strategy, whether you're conservative or aggressive.

- **Lightweight and easy to run** — designed to be approachable for community members, with clear defaults and sensible behavior out of the box.

- **Community-driven** — built with feedback from users like you, and improved over time through shared ideas, tweaks, and real-world testing.

- **Transparent behavior** — clear logging so you can see what the bot is doing, why it's doing it, and how your strategy is performing.

- **Made for experimentation** — great for learning about market making on perps, testing strategies, and iterating in a hands-on way.

- **Actively maintained** — regular updates, fixes, and improvements driven by the community's needs and suggestions.

## How It Works

Under the hood, Baveron runs as a continuous, event-driven loop that keeps your market-making strategy in sync with live Hyperliquid perpetual market conditions. Here's the flow, step by step:

**1. Initialization and Connection**
On startup, the bot loads your configuration, validates your settings, and establishes a persistent connection to the Hyperliquid environment. It verifies your account state, checks available margin, and confirms that your target markets are live before committing any capital.

**2. Market Data Ingestion**
Baveron subscribes to real-time order book, trade, and mark price streams for every market you've configured. Rather than polling on a fixed timer, it reacts to incoming updates as they arrive — which means it sees changes in best bid/ask, depth, and mid-price almost instantly.

**3. Signal and Spread Calculation**
With fresh market data in hand, the engine calculates your target quotes. It derives a fair mid-price, applies your configured spread and skew parameters, and determines where to place bid and ask orders. Skew can shift dynamically based on inventory, volatility, or your chosen risk profile, so quotes stay sensible whether the market is calm or choppy.

**4. Order Placement and Management**
The bot places limit orders on both sides of the book according to your sizing rules. As prices move, it constantly compares live quotes against its targets and requotes when they drift beyond tolerance. It also handles cancellation of stale orders, respects per-market order limits, and avoids stacking unintended exposure.

**5. Inventory and Risk Control**
Every filled order updates the bot's internal position tracking. Baveron monitors inventory in real time and adjusts quoting behavior to keep exposure within your defined bounds. If positions grow beyond thresholds, it can lean quotes, reduce size, or pause a side of the book until balance is restored — all without needing manual intervention.

**6. Execution Monitoring**
Fills, partial fills, and cancellations are processed as they occur. The bot reconciles its view of open orders against actual account state, closing any gaps and preventing duplicate or orphaned orders. This keeps behavior predictable even during fast market movements or brief connectivity blips.

**7. Continuous Health Checks**
Throughout the run, Baveron performs recurring health checks on its connection, order state, and configuration integrity. If something looks off, it takes safe action — like cancelling outstanding orders or halting new placements — and logs what happened so you can review it afterward.

**8. Graceful Lifecycle Handling**
When you trigger a stop or shutdown, the bot enters a wind-down mode: it cancels outstanding orders, records final position state, and exits cleanly. No lingering quotes, no surprise exposure — just a tidy handoff back to you.

The result is a fully automated loop where market data flows in, decisions are made in milliseconds, and your strategy stays active around the clock without babysitting. You set the parameters; Baveron handles the rest.

## Modules and Settings

### Strategy Configuration and Presets
This module defines the quoting behavior that the hyperliquid-perp-market-maker-bot-baveron applies before any order is sent, acting as the single source of truth that the other modules read from.
- Quote size and spread width set the base size and distance from the reference price for both sides of the book.
- Market selection determines which Hyperliquid perpetual markets the bot covers in a session.
- Named presets let you save a complete parameter set and reapply it later or across several markets.
- The active parameter set is shown in the running state so you can confirm which configuration is live before quoting begins.

### Automated Quoting Engine
This module turns the configured strategy into a continuously refreshed two-sided order set on each selected market.
- Refresh interval controls how often quotes are recalculated and replaced as conditions change.
- Spread offset adjusts how far bids and asks sit from the mid price, letting you widen or tighten quoting.
- Order replacement behavior determines whether stale quotes are cancelled and re-placed or left until filled.
- The visible result is a live order set on the chosen market that reflects the current strategy settings.

### Inventory and Position Management
This module watches accumulated inventory from fills and adjusts quoting so exposure stays within the limits you define.
- Inventory limits set how much net long or short exposure is tolerated before quoting reacts.
- Skew settings shift quote placement or sizing to lean against growing inventory.
- Size reduction can shrink quotes on the side that would increase exposure.
- An inventory status view shows current net exposure alongside any automatic adjustment applied.

### Risk Controls and Kill Switch
This module enforces the safety boundaries that decide when the bot should quote less or stop altogether.
- Maximum position size and per-market exposure caps define hard limits on open risk.
- Drawdown thresholds trigger a configurable response such as reduced quoting or a full stop.
- A manual kill switch halts all activity and cancels open orders immediately.
- Threshold events are surfaced in the running state so you can see why quoting changed.

### Order and Fill Monitoring
This module gives a running view of what the bot has actually done, so behavior can be checked against the configured strategy.
- Open orders, recent fills and cancelled quotes are listed per active market.
- Individual orders can be inspected for price, size and current status.
- Monitoring output connects back to the quoting engine and inventory module, showing whether adjustments are taking effect.

### Session Logging and Review
This module records each run so configurations can be compared and refined after the session ends.
- Orders placed, fills, cancellations and risk events are captured during the run.
- Logs can be filtered by market or event type to trace specific responses.
- Reviewing logs alongside presets helps identify which parameter choices produced which behavior.

### Additional Settings
- Start, pause and resume controls let you stop new quoting while preserving the current configuration and session state.
- A running state indicator shows clearly whether the bot is actively quoting or paused.
- Multi-market operation allows each market to carry its own parameter set or share a common configuration.
- A per-market breakdown view supports comparing activity across markets within the same session.

## Usage Scenarios

### Tuning a Single Market Before Scaling Up
**Goal:** Validate a conservative market-making configuration on one Hyperliquid perpetual market before committing the same setup to other markets.
**Steps:**
1. Open Strategy Configuration and Presets and create a new named preset with a modest quote size, a wide spread width, and a single market selected.
2. Review the active parameter set shown in the running state to confirm the preset is the one that will be applied.
3. Start the bot and open Order and Fill Monitoring to watch the live two-sided order set and how often quotes are refreshed.
4. Adjust the refresh interval and spread offset, then observe whether the updated order set appears on the market as expected.
5. Pause the bot and review the session log filtered by market to trace placements, fills and cancellations from the run.

**Expected result:** The user ends the session with a preset they have watched in action on one market, a log that shows how the quoting behaved under the chosen refresh and spread settings, and a clearer basis for deciding whether to reuse that preset elsewhere.

### Keeping Inventory Within Limits During a One-Sided Move
**Goal:** Run continuous two-sided quoting while keeping net exposure inside a defined band when the market trends in one direction.
**Steps:**
1. In Strategy Configuration and Presets, select the market and set quote size, spread width and a saved preset that reflects the user's normal quoting style.
2. In Inventory and Position Management, define inventory limits and skew settings, and enable size reduction on the side that would increase exposure.
3. Start the bot and keep the inventory status view open to watch net exposure and any automatic skew or size adjustment.
4. In Risk Controls and Kill Switch, set a per-market exposure cap so quoting reacts if inventory grows past the tolerated band.
5. Use Order and Fill Monitoring to inspect individual orders and confirm that sizing and placement shift as inventory changes.

**Expected result:** The user sees the inventory status update with fills, notices quotes leaning against the growing position or shrinking on one side, and gets a visible signal in the running state if the exposure cap triggers reduced quoting. The session log preserves the sequence of adjustments for later review.

### Halting Quickly and Auditing the Session Afterward
**Goal:** Stop all bot activity immediately when conditions change, then review what happened across multiple markets.
**Steps:**
1. Configure multi-market operation with separate parameter sets per market, or apply one shared preset across all selected markets.
2. Start the bot and use the per-market breakdown view to compare quoting activity across the selected markets.
3. Set drawdown thresholds and maximum position size in Risk Controls and Kill Switch so the bot reduces quoting or stops when a boundary is reached.
4. Trigger the manual kill switch to halt activity and cancel open orders immediately.
5. After the session, open Session Logging and Review and filter logs by market or event type, including risk events, to trace how the bot responded.

**Expected result:** The user sees the running state indicator flip to a non-quoting state, the open order view clear as orders are cancelled, and a session record that lists orders, fills, cancellations and risk events per market. Filtering by event type lets the user isolate the exact moments when quoting was reduced or stopped, supporting comparison against other presets.

## Commands

Here's a friendly rundown of everything the bot can do from the command line. Whether you're spinning it up for the first time or tweaking a live strategy, these commands are your control panel.

**Core lifecycle**
- `start` — launches the market maker in live mode using your current config. Make sure your keys and parameters are set first.
- `start --dry-run` — runs the full strategy loop without sending real orders, perfect for testing configs safely.
- `stop` — gracefully halts the bot, cancels open orders, and flattens positions if configured to do so.
- `restart` — a quick stop-then-start cycle for applying config changes.
- `status` — prints a live snapshot: running state, uptime, open orders, positions, and PnL.
- `pause` / `resume` — temporarily halt quoting without shutting the bot down.

**Strategy and markets**
- `markets` — lists available perpetual markets with tick sizes and current spreads.
- `select-market <symbol>` — switches the active market the bot quotes on.
- `params` — shows the currently loaded strategy parameters (spread, size, refresh interval, skew).
- `set <key> <value>` — updates a strategy parameter on the fly without a restart.
- `reload-config` — re-reads the config file and applies changes live.

**Account and risk**
- `balance` — displays account equity, margin usage, and available collateral.
- `positions` — shows open positions with entry price, size, and unrealized PnL.
- `orders` — lists all open and recent orders.
- `cancel-all` — cancels every open order immediately.
- `flatten` — closes all positions at market.
- `risk` — reports current exposure, drawdown, and risk limits.
- `set-risk <key> <value>` — adjusts risk thresholds like max position or max drawdown.

**Monitoring and logs**
- `logs` — tails the bot's log output.
- `logs --level <warn|info|debug>` — filters logs by severity.
- `metrics` — prints performance stats: fills, spread capture, inventory turnover, and fees.
- `ping` — checks connectivity and latency to the exchange.

**Maintenance**
- `backtest` — runs a strategy simulation over historical data.
- `export-report` — saves a performance report for the current session.
- `version` — shows the bot version and build info.
- `help` — lists all commands with short descriptions.

Every command supports `--help` for detailed flags and examples. If you build something cool or spot a gap, jump into the community channels — contributions and ideas are always welcome!

## Configuration

Get the bot ready for your market in just a few minutes. Everything is controlled through the `config.json` file at the root of the project, and every value comes with a sensible default so you can start small and tune as you go.

### Environment Variables

Sensitive values like your wallet private key and API credentials are read from environment variables — never hardcode them in the config. Copy the example file to `.env` and fill in your values:

- `HL_PRIVATE_KEY` — the private key for the wallet the bot trades with
- `HL_WALLET_ADDRESS` — the public address for that wallet
- `HL_NETWORK` — set to `mainnet` or `testnet`

The bot refuses to start if these are missing, so you can't accidentally run with a broken setup.

### Core Settings

The `core` block defines the coins the bot trades and the timing of its loops:

```json
"core": {
  "coins": ["BTC", "ETH"],
  "refresh_interval_ms": 1500,
  "cancel_replace_threshold_bps": 2,
  "dry_run": true
}
```

- **coins** — one or more Hyperliquid perpetual symbols to make markets on
- **refresh_interval_ms** — how often quotes are re-evaluated
- **cancel_replace_threshold_bps** — minimum price move before an order gets replaced
- **dry_run** — when `true`, orders are simulated instead of sent. Start here, always.

### Spread and Sizing

The `quoting` block controls how tight or wide your market is and how much size you show:

```json
"quoting": {
  "base_spread_bps": 8,
  "min_spread_bps": 3,
  "max_spread_bps": 40,
  "order_size_usd": 150,
  "levels_per_side": 2,
  "level_spacing_bps": 5
}
```

Tune these to match the coin's liquidity and your appetite for fills. Smaller coins usually want wider base spreads and more conservative position limits.

### Risk Controls

Safety comes first. The `risk` block caps your exposure and gives the bot hard limits it will never cross:

```json
"risk": {
  "max_position_usd": 1000,
  "max_open_orders": 10,
  "max_daily_loss_usd": 100,
  "stop_loss_bps": 80,
  "max_leverage": 3
}
```

If any limit is hit, the bot stops quoting, cancels open orders, and either flattens or halts depending on the `on_limit_hit` setting (`"halt"` or `"flatten"`).

### Inventory Skew

The `inventory` block nudges quotes away from adding more exposure. It helps you avoid getting stuck heavily long or short:

```json
"inventory": {
  "target_usd": 0,
  "skew_strength": 0.6,
  "max_skew_bps": 15
}
```

### Logging and Notifications

Keep an eye on things without staring at a terminal:

```json
"logging": {
  "level": "info",
  "file": "logs/bot.log",
  "console": true
},
"notify": {
  "on_fill": true,
  "on_error": true,
  "on_limit_hit": true
}
```

### Common Tweaks

- **Want a quieter bot?** Raise `base_spread_bps` and lower `order_size_usd`.
- **Want more fills?** Tighten spreads carefully and add a level or two — but watch your `max_position_usd`.
- **Testing a new market?** Set `dry_run: true` and switch coins in `core.coins` freely.
- **Running long-term?** Enable file logging and turn notifications on so you catch any hiccups early.

Configuration changes take effect on the next refresh cycle, so feel free to experiment while running — you can adjust and revert without restarting. If you find a combination that works well for a particular coin, share it with the community; tuning tips from users have made this bot what it is today.

## FAQ

**Is this bot fully automated?**
Absolutely! Once you've configured your settings and launched it, Baveron handles the entire market-making cycle on its own — placing orders, managing spreads, rebalancing positions, and reacting to market conditions in real time. You can sit back and let it work, or jump in and tweak parameters whenever you like.

**Do I need to know how to code to use it?**
Not at all. Baveron is built for the community, from curious beginners to seasoned quants. Configuration is handled through clear, readable settings, and the commands are intuitive. If you can edit a config file, you're good to go.

**Which markets does Baveron support?**
Baveron is designed specifically for Hyperliquid perpetual markets. It's tuned for the fast, on-chain order book environment that Hyperliquid provides, giving you a focused and optimized experience rather than a jack-of-all-trades compromise.

**Can I run it on multiple markets at once?**
Yes — you can configure multiple market pairs and let Baveron manage them simultaneously. Each market can have its own spread, size, and risk settings, so you stay flexible across your whole portfolio.

**How does the bot manage risk?**
Baveron includes configurable position limits, spread controls, inventory skewing, and automatic order management to keep your exposure in check. You define the boundaries, and the bot respects them while it works. Always start with conservative settings while you get a feel for how it behaves.

**Will it work on a low-powered machine?**
Definitely. Baveron is lightweight and efficient by design. It doesn't need a monster rig — a modest VPS or even a personal machine running in the background is typically plenty to keep things humming.

**Can I customize the strategy?**
That's the heart of it! Spread widths, order sizes, refresh intervals, inventory targets, and more are all exposed through configuration. Tinker, experiment, and shape Baveron to match your own trading style. The community loves sharing tweaks, so you're in good company.

**Does it place orders in real time?**
Yes — Baveron continuously monitors the market and updates its orders dynamically to stay competitive. It's built for responsiveness, so your quotes stay fresh as conditions shift.

**What happens if my connection drops?**
Baveron is built with resilience in mind and will attempt to reconnect and resync its state. That said, a stable connection is always recommended for any live trading bot — a reliable host goes a long way toward smooth sailing.

**Is there a way to test before going live?**
You can run Baveron in a paper or dry-run style mode to watch its behavior and validate your configuration without committing real funds. It's the friendliest way to build confidence before flipping the switch.

**How active is the project?**
Baveron is a community-driven project, and it grows through the feedback, ideas, and contributions of its users. Bug reports, feature suggestions, and pull requests are all warmly welcomed — every bit of input helps make it better for everyone.

**Can I contribute?**
Please do! Whether it's reporting an issue, suggesting a feature, improving documentation, or sharing your configuration insights, contributions of every size are appreciated. The project thrives on collaboration.

**Is it free to use?**
Yes — Baveron is open and community-focused. Dive in, explore the code, and make it your own.

## Support

We want everyone running the Hyperliquid Perp Market Maker Bot Baveron to feel like part of the team, so support here is a community effort first and foremost. If something looks off, you hit an edge case, or you just want to swap strategies with other operators, there's a place for you.

**Where to get help**
- Open an issue right in this repository for bugs, setup snags, configuration questions, or feature ideas. Clear steps to reproduce and a short description of your environment go a long way.
- Start a discussion for broader topics: tuning market-making parameters, comparing spread and inventory settings, or sharing what's working in your setup.
- Check the FAQ and Configuration sections first; many common questions about keys, sizing, and risk limits are already answered there.

**What to include**
- Bot version and the exact command or configuration you ran.
- Relevant log excerpts with secrets removed (never paste private keys or API credentials).
- What you expected versus what actually happened.

**Contributing back**
- Bug reports, pull requests, documentation tweaks, and example configurations are all welcome.
- If you've built a useful preset or found a smarter way to handle inventory skew, share it so others can benefit.
- Keep discussions respectful and on-topic; this is a shared space for builders and traders of all experience levels.

**Response expectations**
This is a community-driven project maintained by volunteers, so replies may take a little time. Well-described issues get answers faster. For anything security-sensitive, please report it privately through the repository's security channel rather than in a public thread.

**Stay safe**
Never share private keys, seed phrases, or funded wallet credentials with anyone, including in support threads. The bot is provided as-is for educational and experimental use, and trading perpetuals carries real financial risk. Test with small sizes, understand your configuration, and trade responsibly.

Thanks for being part of the Hyperliquid Perp Market Maker Bot Baveron community. Your questions, ideas, and contributions are what keep it improving.

## License

This project is released under the MIT License — simple, permissive, and built for the community. You're free to use, modify, and distribute the bot for personal or commercial purposes, as long as the original copyright notice and license text are included. The full license text ships with the project so you can read the exact terms at your leisure.

We believe great tools grow through shared effort, so contributions of every size are welcome — bug reports, feature ideas, documentation fixes, or pull requests. Fork it, experiment with it, and make it your own. If you build something interesting on top of the bot or improve a module, we'd love to hear about it and see it merged back into the project where it fits.

A few friendly notes on the license terms: the software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Trading carries real risk, so please test thoroughly in safe conditions before deploying the bot with real funds.

Attribution is appreciated but not required beyond keeping the license notice intact. When you redistribute modified versions, please retain the original license file and clearly note any significant changes you've made, so the community can follow the project's lineage and understand what's different in your fork.

Finally, this project runs fully automated and is intended for self-hosted, personal use. Respect the terms of any platform or service you connect it to, and use the bot responsibly within your own accounts and infrastructure. The maintainers are always glad to help clarify licensing questions through the project's support channels, so don't hesitate to ask.