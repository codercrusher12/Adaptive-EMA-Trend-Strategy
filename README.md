# Adaptive-EMA-Trend-Strategy
Got it. Here's the rewritten README:

---

# Adaptive EMA Trend Strategy

**Bitget AI Hackathon S1 — Studio Native Submission**
Strategy type: Trend-following | Asset: BTCUSDT Perpetual | Built with: GetAgent Studio

---

## Why I Built It

Most trend-following systems fail not because their signal logic is wrong, but because their stops are static. A fixed stop that works in a low-volatility week will get blown through in a high-volatility week — and a stop set for high volatility will cut winners too early when markets calm down.

Adaptive EMA Trend Strategy is built around one idea: stops and targets should breathe with the market. By anchoring every exit to ATR, the strategy automatically widens its tolerance in volatile regimes and tightens it when price action compresses. The entry logic stays constant — the risk management adapts.

---

## Core Logic

The strategy enters in the direction of the dominant trend after a brief pullback, using a triple EMA stack to confirm trend direction and ATR to size every stop and target dynamically.

**Trend detection — triple EMA alignment**
EMA(20) > EMA(50) > EMA(200) for longs. Reversed for shorts. All three must stack before a trade is considered. Additionally, EMA(20) slope must be rising (for longs) relative to several bars prior — confirming the trend is active, not stalling.

**Entry conditions (long — all must be true)**
- EMA 20 > EMA 50 > EMA 200
- EMA(20) slope rising
- Price retraced into the zone between EMA(20) and EMA(50)
- Bullish trigger candle closes back above EMA(20)
- Volume confirmation on trigger candle

Short entries mirror these conditions on the bearish side.

**Exit logic**
- ATR-based trailing stop at 2.0× ATR(14) — trails in the favourable direction only, never against the position
- Take profit at 2.0× risk-reward ratio from entry
- Stop ratchets up for longs and down for shorts as price moves in favour

**Risk management**
- Risk per trade: 1% of account equity
- Position size calculated from ATR stop distance
- Leverage: 5×
- Margin budget: $10,000

**Signals used:** Technical only — triple EMA alignment, EMA slope, pullback zone, volume confirmation, ATR-based dynamic stops. No on-chain, macro, or sentiment inputs.

---

## Results (Backtest + Paper Trading — May–Jun 2026)

| Metric | Value |
|---|---|
| Total return | +4.3% |
| Max drawdown | −30.5% |
| Win rate | 44% |
| Profit factor | 1.07× |
| Avg round trip | +0.16% |
| Round trips | 9 |
| Avg hold time | 20h 40m |
| Backtest peak | +27.73% (Jun 15) |

Paper trading live since Jun 23, 2026.

**Standout trades:**
- Short May 26 → May 29: +$2,057 · +2.81% · held 2d 22h
- Short Jun 1: +$3,182 · +3.28% · held 14h

---

## Development Challenges

**Challenge 1: High drawdown from excessive leverage**
Initial leverage of 10× amplified losing trades significantly — three consecutive losing longs in June (Jun 14, 16, 19) each produced $978–$1,367 losses in under 6 hours. v2 reduces leverage to 5× and raises risk_per_trade_pct from 0.1% to 1.0% to rebalance position sizing and reduce drawdown without changing core signal logic.

**Challenge 2: Long entries firing into resistance**
The three losing longs all entered during BTC's June recovery phase when price was pushing against overhead resistance. The EMA alignment was technically bullish but price structure was still bearish on higher timeframes. Next step is adding a higher-timeframe trend filter (4H or daily EMA alignment) as a pre-condition for long entries.

**Challenge 3: 44% win rate sustainability**
With a 2.0 RR ratio, a 44% win rate is theoretically breakeven. The 1.07× profit factor confirms the strategy is barely profitable at current settings. Increasing the RR ratio to 3.0 or adding a trailing stop that captures more of winning moves would improve this significantly.

---

## What's Complete / What's Next

**Complete**
- Triple EMA trend filter with slope confirmation
- ATR-based dynamic trailing stop
- Pullback zone entry with volume confirmation
- 2.0 RR take profit target
- Backtest and paper trading live on GetAgent Studio

**Missing / Next steps**
- Higher-timeframe bias filter (4H EMA pre-condition)
- Reduce leverage from 10× to 5×
- Increase RR ratio from 2.0 to 3.0
- Expand to ETH and SOL perpetuals
- Extend backtest window beyond 60 days

---

## Tools & Frameworks

| Tool | Usage |
|---|---|
| GetAgent Studio (Playbook) | Strategy authoring, backtesting, paper trading |
| Bitget Perpetuals | BTCUSDT |
| EMA (20/50/200) | Triple trend filter + slope confirmation |
| ATR (14) | Dynamic trailing stop, take profit, position sizing |

**Bitget tools used:** GetAgent Studio — Playbook

---

## Experience with Bitget AI Tools

Adaptive EMA Trend Strategy pushed GetAgent Studio harder than a standard crossover system — the trailing stop logic and slope confirmation required precise parameter tuning across multiple iterations. Studio handled it cleanly and the ability to re-run backtests quickly after each parameter change was essential.

The main gap the drawdown exposed: there's no built-in regime detector to warn a builder when their strategy is trading counter to the dominant higher-timeframe trend. A simple daily trend overlay (bull/bear/neutral) would have flagged the June long entries immediately.

The future of agentic trading is systems that self-tune based on detected regime. The adaptive stop in this strategy is a step in that direction — the next version will adjust EMA periods and leverage dynamically based on measured volatility.

---

## Links

- GetAgent Studio: https://getagent.studio/strategy/9be13fca-2155-4fc2-b5bd-295cdbe8b985
- GitHub: https://github.com/codercrusher12/Adaptive-EMA-Trend-Strategy
- Paper trading log: *(paste CSV link)*
- Project post: https://x.com/i/status/2069419375342276972
- Campaign repost: https://x.com/i/status/2068604107980411286

---

