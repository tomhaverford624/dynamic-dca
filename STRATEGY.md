# Dynamic DCA Strategy Explanation

## Overview

This bot implements an **intelligent Dollar Cost Averaging (DCA) strategy** that automatically adjusts purchase sizes based on market conditions. Unlike traditional DCA which buys a fixed amount at regular intervals, this bot dynamically increases buying when prices drop (buying the dip) and reduces buying when prices rise, all while incorporating technical analysis to optimize entry points.

## Core Concept: Adaptive "Buy the Dip" DCA

The fundamental principle is simple: **buy more when the price is low relative to your average cost, and buy less when it's high**. However, the implementation is sophisticated, using multiple technical indicators to refine this basic strategy.

## How the Strategy Works

### 1. Capital Allocation Over Time

The bot distributes your total capital over a **30-day period** with purchases every **12 hours** (60 total intervals).

```
Base Buy Size = Remaining Capital / Intervals Remaining
```

For example, with $10,000 capital:
- First buy: $10,000 / 60 = $166.67 base
- After 10 buys: $8,333 / 50 = $166.67 base
- Always maintains even distribution

### 2. Price Deviation Factor (Primary Multiplier)

This is the **core mechanism** for buying the dip:

**When Price < Average Buying Price** (opportunity to buy the dip):
```
factor = 1 + sqrt(deviation) × SENSITIVITY
factor = min(factor, MAX_BUY_PERCENT)  // Capped at 2.5x
```

**When Price > Average Buying Price** (price is high):
```
factor = 1 - sqrt(deviation) × (SENSITIVITY / MAX_BUY_PERCENT)
factor = max(factor, MIN_BUY_PERCENT)  // Floor at 0.4x
```

**Example Scenarios** (with SENSITIVITY=3.0):
- Price 10% below average → ~1.95x multiplier → buy 195% of base
- Price 20% below average → ~2.34x multiplier → buy 234% of base (aggressive dip buying)
- Price 10% above average → ~0.77x multiplier → buy 77% of base
- Price 25% above average → ~0.40x multiplier → buy 40% of base (minimal buying)

The square root function provides **non-linear scaling**: small deviations have moderate impact, while large deviations trigger more aggressive responses.

### 3. Technical Indicator Refinement

After calculating the price deviation multiplier, the bot refines the buy size using three technical indicators with weighted importance:

#### A. Bollinger Bands (45% weight) - Primary Indicator

**What they measure**: Price volatility bands (SMA ± 2 standard deviations over 20 periods)

**Strategy Logic**:
```typescript
Price Position = (Current Price - Lower Band) / (Upper Band - Lower Band)
```

**Multipliers**:
- **Below lower band** (position < 0): **2.5x** - Price is extremely low, high volatility breakout
- **Near lower band** (position < 0.3): **1.5x to 2.5x** - Strong buy signal
- **Middle range** (0.3 to 0.7): **0.7x to 1.5x** - Neutral zone
- **Near upper band** (position > 0.7): **0.3x to 1.0x** - Weak buy signal
- **Above upper band** (position > 1.0): **0.3x** - Price is extremely high

**Why it matters**: Bollinger Bands identify when price has deviated significantly from its recent average, indicating potential reversal points. Given 45% weight, this is the most influential technical indicator.

#### B. RSI - Relative Strength Index (30% weight)

**What it measures**: Momentum and overbought/oversold conditions (14-period)

**Strategy Logic**:
- **RSI < 30** (Oversold): **1.5x** multiplier - Strong buying opportunity
- **30 < RSI < 40** (Slightly oversold): **1.2x** multiplier
- **40 < RSI < 60** (Neutral): **1.0x** multiplier
- **60 < RSI < 70** (Slightly overbought): **0.8x** multiplier
- **RSI > 70** (Overbought): **0.5x** multiplier - Reduce buying

**Why it matters**: RSI identifies when an asset is oversold (likely to bounce) or overbought (likely to retrace), helping avoid buying into continued downtrends or rallies.

#### C. Volatility (25% weight)

**What it measures**: Annualized volatility using log returns over 42 periods (7 days of 4-hour candles)

**Strategy Logic**:
```typescript
volatilityRatio = actualVolatility / baselineVolatility (0.6 or 60%)
multiplier = 0.7 + volatilityRatio × 0.5
multiplier = clamp(multiplier, 0.8, 1.5)
```

**Multipliers**:
- **Low volatility** (30% annual): **0.8x** - Market is stable, less opportunity
- **Baseline volatility** (60% annual): **1.2x** - Normal crypto volatility
- **High volatility** (100% annual): **1.5x** - Large price swings create buying opportunities

**Why it matters**: Higher volatility means larger price swings, which aligns perfectly with a "buy the dip" strategy. The bot increases buying during volatile periods when dips are more pronounced.

### 4. Combined Calculation

The final buy size calculation combines all factors:

```typescript
Step 1: baseBuySize = remainingCapital / intervalsRemaining

Step 2: priceDeviationMultiplier = calculateFromPriceVsAverage()
        adjustedBuySize = baseBuySize × priceDeviationMultiplier

Step 3: indicatorMultiplier = (bbMultiplier × 0.45) +
                               (rsiMultiplier × 0.30) +
                               (volMultiplier × 0.25)

Step 4: finalBuySize = adjustedBuySize × indicatorMultiplier

Step 5: Apply safety limits (see below)
```

### 5. Safety Mechanisms

Four critical safety checks prevent over-allocation:

#### A. Future Allocation Preservation
```typescript
minFutureAllocation = baseBuySize × (intervalsRemaining - 1) × MIN_BUY_PERCENT
maxSafeBuy = remainingCapital - minFutureAllocation
```
Ensures enough capital remains for minimum buys in all future intervals.

#### B. Circuit Breaker (25% limit)
```typescript
circuitBreakerMax = remainingCapital × 0.25
```
Never spend more than 25% of remaining capital in a single buy, even if all indicators suggest aggressive buying.

#### C. Remaining Capital Check
```typescript
finalBuySize = min(finalBuySize, remainingCapital)
```
Never exceed available capital.

#### D. Final Interval Allocation
```typescript
if (intervalsRemaining <= 1) {
  return remainingCapital  // Deploy all remaining capital
}
```

## Real-World Example

Let's walk through a complete calculation:

**Initial State**:
- Total Capital: $10,000
- Remaining Capital: $8,000
- Intervals Remaining: 40
- Current Price: $45,000
- Average Buying Price: $50,000
- Current Token Holdings: 0.15 BTC

**Step 1: Base Buy Size**
```
baseBuySize = $8,000 / 40 = $200
```

**Step 2: Price Deviation Factor**
```
priceDeviation = ($45,000 - $50,000) / $50,000 = -0.10 (10% below average)
deviation = abs(-0.10) = 0.10
factor = 1 + sqrt(0.10) × 3.0 = 1 + 0.316 × 3.0 = 1.95

adjustedBuySize = $200 × 1.95 = $390
```

**Step 3: Technical Indicators**

Assume current readings:
- **Bollinger Bands**: Price at position 0.25 (near lower band)
  - BB Multiplier: 1.9
- **RSI**: 35 (slightly oversold)
  - RSI Multiplier: 1.2
- **Volatility**: 80% annualized (high)
  - Vol Multiplier: 1.37

```
indicatorMultiplier = (1.9 × 0.45) + (1.2 × 0.30) + (1.37 × 0.25)
                    = 0.855 + 0.36 + 0.343
                    = 1.558

adjustedBuySizeWithIndicators = $390 × 1.558 = $607.62
```

**Step 4: Safety Checks**
```
minFutureAllocation = $200 × 39 × 0.4 = $3,120
maxSafeBuy = $8,000 - $3,120 = $4,880 ✓ (passes)

circuitBreakerMax = $8,000 × 0.25 = $2,000 ✓ (passes)

remainingCapital = $8,000 ✓ (passes)
```

**Final Buy Size**: $607.62 (3.04x the base allocation!)

**Token Amount**: $607.62 / $45,000 = 0.0135 BTC

This example demonstrates how the bot aggressively buys when:
1. Price is below average (10% dip)
2. Technical indicators align (low BB position, oversold RSI, high volatility)

## Strategy Advantages

### 1. **Opportunistic Accumulation**
Automatically buys more during dips without manual intervention, capturing opportunities that manual DCA would miss.

### 2. **Technical Validation**
Doesn't just buy every dip blindly—uses RSI, Bollinger Bands, and volatility to validate that conditions favor a reversal.

### 3. **Capital Efficiency**
Reduces buying during unfavorable conditions (price high, overbought, low volatility), preserving capital for better opportunities.

### 4. **Risk Management**
Multiple safety mechanisms prevent over-allocation and ensure capital lasts the full allocation period.

### 5. **Adaptability**
Automatically adjusts to changing market conditions without configuration changes.

## Strategy Limitations

### 1. **Trend Dependency**
Works best in ranging or mean-reverting markets. In strong sustained uptrends, the reduced buying at higher prices may cause you to miss accumulation opportunities.

### 2. **Falling Knife Risk**
Aggressive buying during dips can be dangerous if the price continues falling significantly (though circuit breaker and future allocation checks mitigate this).

### 3. **Fixed Time Horizon**
The 30-day allocation period is fixed. If strong opportunities occur late in the period with little capital remaining, the bot can't take full advantage.

### 4. **Requires Historical Data**
Technical indicators need sufficient candle history (minimum ~50 candles) to function properly.

### 5. **Single Exchange**
Currently only supports Bybit, limiting arbitrage opportunities and exchange diversification.

## Configuration Tuning

The strategy can be tuned via `src/config.ts`:

### Aggressiveness Settings
- **`SENSITIVITY`** (default: 3.0): Higher = more aggressive dip buying
- **`MAX_BUY_PERCENT`** (default: 2.5): Maximum multiplier for dip buying
- **`MIN_BUY_PERCENT`** (default: 0.4): Minimum multiplier when price is high

### Safety Settings
- **`CIRCUIT_BREAKER`** (default: 0.25): Maximum % of capital per buy
- **`ALLOCATION_PERIOD`** (default: 30 days): Time to deploy capital
- **`BUY_INTERVAL_HOURS`** (default: 12): Frequency of purchases

### Technical Indicator Weights
- **`BB_WEIGHT`** (default: 0.45): Bollinger Bands influence
- **`RSI_WEIGHT`** (default: 0.30): RSI influence
- **`VOLATILITY_WEIGHT`** (default: 0.25): Volatility influence

Adjust these to match your risk tolerance and market outlook.

## Execution Flow

```
┌─────────────────────────────────────┐
│   Bot Starts / Cron Triggers        │
│   (Every 12 hours or on startup)    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Fetch Market Data                  │
│  - Current price                    │
│  - Historical klines (50+ candles)  │
│  - Token precision                  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Load State from Redis              │
│  - Remaining capital                │
│  - Token accumulated                │
│  - Purchase history                 │
│  - Weighted cost sum                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Calculate Buy Size                 │
│  1. Base allocation                 │
│  2. Price deviation factor          │
│  3. Technical indicators            │
│  4. Safety checks                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Execute Market Buy Order           │
│  - Adjust for token precision       │
│  - Place order via Bybit API        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Update State                       │
│  - Deduct spent capital             │
│  - Add purchased tokens             │
│  - Record in purchase history       │
│  - Update average price             │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Log Results                        │
│  - Amount bought                    │
│  - New average price                │
│  - Remaining capital                │
│  - Technical indicators used        │
└─────────────────────────────────────┘
```

## State Management

All state is persisted in Redis with the key pattern `state:{TOKEN}`:

```typescript
{
  START_TIME: timestamp,              // Bot initialization time
  REMAINING_CAPITAL: number,          // USD not yet spent
  TOTAL_TOKEN_ACCUMULATED: number,    // Total tokens bought
  WEIGHTED_SUM_COST: number,          // Sum of all USD spent
  PURCHASE_HISTORY: [                 // Complete purchase log
    {
      timestamp: number,
      price: number,
      usdSpent: number,
      tokenBought: number,
      averagePrice: number,
      capitalRemaining: number
    },
    ...
  ]
}
```

This enables:
- Bot restarts without losing state
- Performance tracking over time
- Multiple bots running different tokens simultaneously
- Historical analysis of buying decisions

## Mathematical Formulas Reference

### Average Buying Price
```
averagePrice = WEIGHTED_SUM_COST / TOTAL_TOKEN_ACCUMULATED
```

### RSI Calculation
```
For each candle: change = close[i] - close[i-1]
avgGain = average of positive changes (Wilder's smoothing)
avgLoss = average of negative changes (Wilder's smoothing)
RS = avgGain / avgLoss
RSI = 100 - (100 / (1 + RS))
```

### Bollinger Bands
```
SMA = sum of last N closes / N
stdDev = sqrt(sum((close - SMA)²) / N)
upperBand = SMA + (stdDev × 2)
lowerBand = SMA - (stdDev × 2)
```

### Annualized Volatility
```
For each period: logReturn = ln(close[i] / close[i-1])
variance = sum(logReturn²) / N  (assumes zero drift)
periodVolatility = sqrt(variance)
annualizedVolatility = periodVolatility × sqrt(periodsPerYear)
```

## Comparison to Traditional DCA

| Aspect | Traditional DCA | Dynamic DCA (This Bot) |
|--------|----------------|------------------------|
| **Buy Amount** | Fixed | Variable (0.4x to 2.5x base) |
| **Market Awareness** | None | Technical indicators |
| **Dip Buying** | No | Yes, automatically |
| **Capital Efficiency** | Lower | Higher |
| **Complexity** | Simple | Advanced |
| **Risk Management** | Time-based | Multi-layered |
| **Opportunity Capture** | Passive | Active |

## Conclusion

This Dynamic DCA strategy combines the discipline of dollar-cost averaging with the intelligence of technical analysis and the opportunism of dip buying. By automatically adjusting buy sizes based on price deviations and market conditions, it aims to accumulate more tokens during favorable periods while preserving capital during unfavorable ones.

The strategy is particularly effective in volatile, mean-reverting markets where prices frequently oscillate around a central value, creating repeated buying opportunities. The multiple safety mechanisms ensure controlled risk, while the technical indicator weighting provides sophisticated market timing without requiring manual intervention.
