# Capital41 Indicators

A collection of PineScript v6 indicators and strategies for TradingView by CAPITAL41, covering trend, momentum, volatility, market structure, session analysis, and crypto-specific tools. Mainly designed for 30m and 4h timeframes on BTC and US equities.

Every script is fully standalone: paste into Pine Editor, save, and add to chart. No external dependencies.


## Indicators


### Market Structure

- **Liquidity Sweep v2** 
  Marks stop hunts: a bar that pokes beyond the recent high or low, then closes back inside on above-average volume. Repeat sweeps at the same level are flagged as higher probability.

- **Liquidity Void Imbalance Map v2** 
  Maps fair value gaps on your timeframe and a higher one. Shows how old each gap is and how much has been filled, and flags a breaker when price closes through a filled gap. Best on 5m-1h.

- **Structure Swings v4** 
  Marks swing highs and lows and keeps a line at the latest ones. Flags a Break of Structure (BOS) when price closes through the last swing.

- **Order Block Detector v3** 
  Boxes the last opposite candle before a strong impulse move: demand zones below price, supply zones above. Each zone shows if it is fresh, tested (gray) or broken (dashed), and fades with age.
  
- **Divergence Detector v3** 
  Finds regular (reversal) and hidden (continuation) divergences on RSI and Williams %R and draws them on price. DIV+ marks the strongest setups, where both oscillators agree.


### Confluence & Signals

- **Confluence Core v2** 
  One long/short signal that needs four things at once: MA trend, RSI, Williams %R and a liquidity sweep. Pick Strict, Standard or Loose to control how often it fires.
  
- **Fusion Scalp v4** 
  Signals only when four conditions line up: EMA trend, RSI and Williams %R turning from an extreme, and rising volatility and volume. Built for 30m entries.
  
- **Fusion Oscillator v4** 
  Fusion Scalp's four conditions as a 0-100 score in a separate pane. Above 75 = strong bullish confluence, below 25 = strong bearish.
  
- **Capital41 Duo v2** 
  The quickest read in the suite. Shows live RSI and Williams %R values on the chart and colors the background green when both are oversold, red when both are overbought.
	
- **Capital41 Duo Oscillator v2** 
  Duo in a separate pane: RSI and Williams %R merged into one 0-100 line with buy and sell zones.


### Trend & Regime

- **Regime Matrix v4** 
  Labels the market as Trend, Expansion, Compression, Mean Reversion or Neutral and colors the background to match. Plots an EMA and ATR stops that adapt to the regime, plus a 0-100 pressure reading.

- **ADX Filter v3** 
  Measures trend strength with ADX and direction with DI+ and DI-. Highlights when the trend is strong enough to trade and alerts on DI crosses.

- **Williams Flow v3** 
  Uses higher-timeframe Williams %R to label the market bull, bear or chop, then signals when the current Williams %R leaves oversold or overbought with volume behind it.


### Volatility & Levels

- **ATR Volatility Bands v2**
  ATR bands around a moving average that show the normal price range. Highlights volatility expansion and can box the recent high/low range.
  
- **PDH/PDL Levels v4** 
  Previous day high, low and midpoint, with optional previous week and month levels. Alerts when price touches or breaks a level.
  
- **Session VWAP v3** 
  VWAP with standard deviation bands that resets every session. Price above VWAP = bullish bias, below = bearish. Falls back to a time-weighted average on symbols without volume.


### Session & Calendar

- **Session Flow v3** 
  Boxes the Asia, London and New York sessions in their local time zones, with daylight saving handled. Tracks each session's high and low and flags breaks of the prior session's range.
  
- **Opening Drive Playbook v3** 
  Measures the first 30 or 60 minutes after the open: range, pace and relative volume. Projects continuation and fade levels, and tracks the gap and the deepest pullback after the first breakout. Best on 5m-30m.
  
- **Key Calendar v2** 
  Marks the dates that move flows: month, quarter and year turns, monthly and quarterly OPEX, earnings season kickoff and the Russell rebalance. Two custom slots for your own dates.


### Crypto-Specific

- **Crypto Perp Stress v2** 
  Spots crowded positioning in crypto perpetuals from the spot-perp basis, open interest and liquidation wicks. Flags long and short squeeze risk, cascades and resets. Set the spot, perp and OI symbols in the inputs first.


### Strategies (Backtestable)

- **Core Strategy v3** 
  The simple baseline: enters when MA trend, RSI and Williams %R agree, with an ATR stop-loss and take-profit fixed at entry. Backtests include 0.075% commission and 2 ticks of slippage.
  
- **Core Strategy Oscillator v2** 
  Core Strategy's three conditions as a 0-100 score in a separate pane.
  
- **Fusion Core Strategy v4**
  Backtests the Fusion system. Enters on the Fusion Scalp signal (or the oscillator threshold) and exits on momentum fade, EMA failure or the ATR stop/target fixed at entry. Same costs as Core Strategy.


## Example Charts

Capital41 Duo applied across equities, crypto, FX, indices, and commodities:

| | |
|---|---|
| ![BTC](Capital41_Duo/Example%20Charts/BTC%202026-04-20.png) | ![Nasdaq 100](Capital41_Duo/Example%20Charts/Nasdaq%20100%202026-04-23.png) |
| **BTC** — crypto | **Nasdaq 100** — index |
| ![Gold CFD](Capital41_Duo/Example%20Charts/Gold%20CFD%202026-04-10.png) | ![TSLA](Capital41_Duo/Example%20Charts/TSLA%202026-04-16.png) |
| **Gold CFD** — commodity | **TSLA** — equity |

Full set in [`Capital41_Duo/Example Charts/`](Capital41_Duo/Example%20Charts) — AMZN, BTC, CHF/USD, Copper CFD, ETH, Gold CFD, LINK, Nasdaq 100, Nikkei 225, RACE.MI, Silver, TSLA, USD/AUD.


## Quick Start

1. Open [TradingView](https://www.tradingview.com/) and go to **Pine Editor**.
2. Copy the contents of any `.pine` file from this repo.
3. Paste into the editor, click **Save**, then **Add to Chart**.
4. Start with a 30m chart on BTC or any US equity.


## Design Principles

- **PineScript v6** — all scripts use the latest version as of 2026.
- **Non-repainting** — every marker and alert is gated by `barstate.isconfirmed`, including pivot-based swings, and higher-timeframe values come from the last closed bar. Nothing prints mid-bar and then disappears.
- **Standalone** — every script works independently with no imports or dependencies.
- **Consistent conventions** — lime/red color scheme, "L"/"S" signal labels, status badges, and `"<Script>: <event> on {{ticker}} ({{interval}})"` alert messages across the suite.

## Suite Workflow

```
Duo / Duo Oscillator  -   quick momentum read, entry bias
Divergence Detector   -   trend exhaustion signal
Order Block           -   institutional entry zone
Liquidity Sweep       -   stop-hunt confirms the zone
Liquidity Void Map    -   imbalance target for the move
Structure Swings      -   BOS confirms structure shift
Regime Matrix         -   adapts risk to market state
```

## License

[MIT](LICENSE) - free to use, modify, and distribute with attribution.

Copyright (c) 2026 CAPITAL41
