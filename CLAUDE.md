# CLAUDE.md - AI Assistant Guide for Dynamic DCA Bot

This document provides comprehensive guidance for AI assistants working with the Dynamic DCA (Dollar Cost Averaging) trading bot codebase.

## Project Overview

**Dynamic DCA Bot** is a sophisticated automated cryptocurrency trading bot that implements intelligent Dollar Cost Averaging strategies. It uses technical analysis (RSI, Bollinger Bands, volatility) to dynamically adjust buy sizes and execute a "buy the dip" strategy on the Bybit exchange.

### Key Characteristics
- **Runtime**: Bun (high-performance JavaScript runtime)
- **Language**: TypeScript with strict type checking
- **Exchange**: Bybit (currently only supported exchange)
- **State Management**: Redis for persistent state
- **Scheduling**: Croner for cron job management
- **Logging**: Pino for structured logging

## Repository Structure

```
dynamic-dca/
├── src/
│   ├── index.ts                    # Application entry point, cron job setup
│   ├── config.ts                   # All configuration constants
│   ├── utils.ts                    # Utility functions (precision adjustment)
│   ├── modules/
│   │   ├── logger.ts               # Pino logger configuration
│   │   ├── state.ts                # Redis state management (get/set)
│   │   └── bybit/                  # Bybit API integration
│   │       ├── current-price.ts    # Fetch current market price
│   │       ├── fetch-kline.ts      # Fetch candlestick data
│   │       ├── fetch-precision.ts  # Get token precision for order sizing
│   │       └── place-order.ts      # Execute market orders with HMAC auth
│   └── services/
│       ├── calculate-buy.ts        # Core buy size calculation logic
│       ├── calculate-rsi.ts        # RSI (Relative Strength Index) calculation
│       ├── calculate-bollinger-bands.ts  # Bollinger Bands calculation
│       ├── calculate-volatility.ts       # Volatility analysis
│       ├── execute-buy.ts          # Complete buy execution workflow
│       └── track-performance.ts    # ROI/PnL tracking
├── .husky/
│   └── pre-commit                  # Git pre-commit hooks (runs lint)
├── .github/
│   └── workflows/
│       └── run-tests.yml           # CI workflow (lint + build)
├── Dockerfile                      # Multi-stage Docker build
├── package.json                    # Dependencies and scripts
├── tsconfig.json                   # TypeScript configuration
├── eslint.config.js                # ESLint configuration (flat config)
└── .env.example                    # Environment variable template
```

## Architecture & Design Patterns

### Application Flow

1. **Startup** (`src/index.ts`):
   - Initialize logger
   - Register cron jobs (buy every 12h, metrics every 1h)
   - Execute initial buy if no purchase history exists
   - Keep process alive for scheduled tasks

2. **Buy Execution** (`src/services/execute-buy.ts`):
   ```
   executeBuy()
   ├── Fetch current price (Bybit API)
   ├── Fetch kline/candlestick data
   ├── Fetch token precision
   ├── calculateBuySize()
   │   ├── Calculate base allocation
   │   ├── Apply price deviation factor
   │   ├── Calculate technical indicators (RSI, BB, volatility)
   │   ├── Apply weighted multipliers
   │   └── Apply safety limits (circuit breaker, min reserves)
   ├── Adjust for precision
   ├── placeOrder() via Bybit API
   └── Update state in Redis
   ```

3. **State Management** (`src/modules/state.ts`):
   - Stores state in Redis with key pattern: `state:{TOKEN}`
   - State includes: remaining capital, accumulated tokens, purchase history, start time
   - Initialized with defaults on first run

### Key Algorithms

#### Dynamic Buy Size Calculation
Located in `src/services/calculate-buy.ts`:

1. **Base Allocation**: `remaining_capital / intervals_remaining`
2. **Price Deviation Factor**: Increases buying on dips, decreases on rallies
3. **Technical Indicators**:
   - Volatility (25% weight): Higher volatility = larger buys
   - RSI (30% weight): Oversold (<30) = larger buys, overbought (>70) = smaller
   - Bollinger Bands (45% weight): Near lower band = larger buys
4. **Safety Constraints**:
   - Minimum future allocation for remaining intervals
   - Circuit breaker: Max 25% of remaining capital per transaction
   - Never exceed remaining capital

## Technology Stack

### Core Dependencies
- **@iam4x/request**: HTTP client for API calls
- **@noble/hashes**: Cryptographic hashing for HMAC authentication
- **croner**: Cron job scheduler (modern alternative to node-cron)
- **pino**: Fast, structured JSON logger
- **bun:redis**: Built-in Bun Redis client

### Development Tools
- **TypeScript 5.8+**: With strict mode enabled
- **ESLint**: Flat config with TypeScript, Prettier, and import plugins
- **Prettier**: Code formatting
- **Husky**: Git hooks (pre-commit linting)

## Code Conventions & Patterns

### TypeScript Standards

1. **Strict Mode Enabled**:
   - `noUnusedLocals`: true
   - `noUnusedParameters`: true
   - `noImplicitReturns`: true
   - All strict flags enabled

2. **Import Order**:
   - External libraries first
   - Internal modules second
   - Blank line between groups
   - Enforced by eslint-plugin-import

3. **Path Aliases**:
   - Use `~/` prefix for src imports: `import { logger } from "~/modules/logger"`
   - Configured in tsconfig.json paths

### Naming Conventions

- **Functions**: camelCase, descriptive verbs (`calculateBuySize`, `executeBuy`)
- **Constants**: UPPER_SNAKE_CASE (`TOTAL_CAPITAL`, `BUY_INTERVAL_HOURS`)
- **Files**: kebab-case (`calculate-buy.ts`, `fetch-kline.ts`)
- **Interfaces/Types**: PascalCase (though mostly inferred in this codebase)

### Code Style

- **No console.log**: Use `logger` instead (enforced by ESLint warning)
- **Object shorthand**: Required by ESLint (`{ foo }` not `{ foo: foo }`)
- **Unused vars**: Prefix with `_` to ignore: `_unusedParam`
- **Async/await**: Preferred over promises (all API calls use async/await)
- **Error handling**: Log errors with structured data, don't throw in scheduled jobs

### Environment Variables

Required:
- `REDIS_URL`: Redis connection string
- `BYBIT_API_KEY`: Bybit API key
- `BYBIT_API_SECRET`: Bybit API secret

Optional:
- `TOKEN`: Trading pair (default: "BTCUSDT")
- `TOTAL_CAPITAL`: Total capital in USD (default: 10000)
- `NODE_ENV`: "development" for pretty logs, "production" for JSON logs

## Development Workflow

### Local Development

```bash
# Install dependencies
bun install

# Run in development mode (hot reload)
bun run dev

# Run linting
bun run lint

# Run type checking only
bun run lint:tsc

# Build for production
bun run build

# Run production build
bun run start
```

### Git Workflow

1. **Pre-commit Hook**: Automatically runs `bun run lint` before each commit
2. **Branch Protection**: Main branch protected by CI checks
3. **CI Checks** (on push/PR to main):
   - Lint check
   - TypeScript compilation
   - Build verification

### Code Quality Checks

Before committing, ensure:
1. `bun run lint` passes (runs both ESLint and TypeScript)
2. No unused imports or variables
3. Proper import ordering (external → internal with blank lines)
4. No `console.log` statements (use `logger` instead)

## Configuration Management

### `src/config.ts`

All configuration is centralized in this file:

```typescript
// Trading configuration
export const TOKEN = process.env.TOKEN || "BTCUSDT";
export const TOTAL_CAPITAL = Number(process.env.TOTAL_CAPITAL) || 10_000;

// Strategy parameters
export const ALLOCATION_PERIOD = 30;        // Days
export const BUY_INTERVAL_HOURS = 12;       // Hours between buys
export const SENSITIVITY = 3.0;             // Price deviation sensitivity
export const MIN_BUY_PERCENT = 0.4;         // Min buy multiplier
export const MAX_BUY_PERCENT = 2.5;         // Max buy multiplier
export const CIRCUIT_BREAKER = 0.25;        // Max 25% per transaction

// Technical indicators
export const VOLATILITY_LOOKBACK = 42;      // Lookback period
export const VOLATILITY_WEIGHT = 0.25;
export const RSI_PERIOD = 14;
export const RSI_WEIGHT = 0.3;
export const BB_PERIOD = 20;                // Bollinger Bands period
export const BB_STDDEV = 2.0;               // Standard deviations
export const BB_WEIGHT = 0.45;
```

**Configuration Philosophy**:
- Environment variables for deployment-specific values (API keys, capital)
- Constants for strategy parameters (weights, periods)
- Total indicator weights must sum to 1.0 (currently: 0.25 + 0.3 + 0.45)

## State Schema

Redis state structure (key: `state:{TOKEN}`):

```typescript
{
  REMAINING_CAPITAL: number;           // Unspent capital
  TOTAL_TOKEN_ACCUMULATED: number;     // Total tokens purchased
  WEIGHTED_SUM_COST: number;           // Sum of all USD spent
  PURCHASE_HISTORY: Array<{
    timestamp: number;
    price: number;
    usdSpent: number;
    tokenBought: number;
    averagePrice: number;
    capitalRemaining: number;
  }>;
  START_TIME: number;                  // Bot initialization timestamp
}
```

**Important**: State is persistent across restarts. To reset the bot, clear the Redis key.

## API Integration

### Bybit API Authentication

All authenticated requests use HMAC-SHA256 signing:

```typescript
const message = [timestamp, apiKey, recvWindow, jsonBody].join("");
const signature = hmac(sha256, apiSecret, message);
```

Headers:
- `X-BAPI-SIGN`: Hex-encoded HMAC signature
- `X-BAPI-API-KEY`: API key
- `X-BAPI-TIMESTAMP`: Millisecond timestamp
- `X-BAPI-RECV-WINDOW`: Request validity window (5000ms)
- `X-Referer`: Broker ID for fee discounts

### Bybit Endpoints Used

1. **Place Order**: `POST /v5/order/create`
   - Category: "linear" (USDT perpetuals)
   - OrderType: "Market"
   - Side: "Buy"

2. **Get Ticker**: `GET /v5/market/tickers` (for current price)
3. **Get Kline**: `GET /v5/market/kline` (for technical analysis)
4. **Get Instruments**: `GET /v5/market/instruments-info` (for precision)

## Common Tasks for AI Assistants

### When Adding New Features

1. **Check configuration**: Add new constants to `src/config.ts`
2. **Maintain import order**: External libs → internal with blank line
3. **Use logger**: Never use `console.log`, always use `logger.info/error/debug`
4. **Update state schema**: Modify `DEFAULT_STATE` in `src/modules/state.ts`
5. **Type safety**: Let TypeScript infer types, avoid `any`
6. **Test locally**: Run `bun run dev` and verify logs

### When Modifying Trading Logic

Files to review:
- `src/services/calculate-buy.ts`: Core buy size algorithm
- `src/config.ts`: Strategy parameters
- `src/services/execute-buy.ts`: Buy execution flow

**Critical safety checks**:
- Never remove circuit breaker logic (line 83-89 in calculate-buy.ts)
- Preserve minimum future allocation check (line 78-80)
- Maintain indicator weight sum = 1.0
- Validate buy size is never negative or exceeds remaining capital

### When Debugging

1. **Check logs**: Structured JSON in production, pretty in development
2. **Verify state**: Connect to Redis and inspect `state:{TOKEN}` key
3. **API errors**: Look for Bybit error codes in `retCode` field
4. **Precision issues**: Check `src/utils.ts` `adjust()` function

### When Refactoring

Principles to maintain:
- **Single Responsibility**: Each service file has one clear purpose
- **Pure Functions**: Technical indicator calculations are pure (no side effects)
- **Async/await**: All I/O operations use async/await, not callbacks
- **Error Logging**: Log errors but don't crash the process (cron must continue)
- **State Immutability**: Get state, modify copy, set state (don't mutate in place)

### When Adding Dependencies

```bash
bun add <package>           # Production dependency
bun add -d <package>        # Dev dependency
```

Update import order in files (external libs should come before internal imports).

### When Modifying Technical Indicators

All indicator calculations follow the same pattern:

1. **Calculate function**: Returns numeric indicator value
2. **Multiplier function**: Converts indicator to buy size multiplier (0.5 - 1.5 range)
3. **Weight constant**: Defined in `src/config.ts`

Example from `src/services/calculate-rsi.ts`:
```typescript
export const calculateRSI = (kline, period) => { /* ... */ };
export const getRSIMultiplier = (rsi) => {
  // Oversold (RSI < 30): Buy more (1.2x)
  // Neutral: Normal (1.0x)
  // Overbought (RSI > 70): Buy less (0.8x)
};
```

Weights must sum to 1.0 in `calculateBuySize()`.

## Testing Strategy

Currently no automated tests. Testing relies on:
1. **Type checking**: `bun run lint:tsc`
2. **Linting**: `bun run lint:eslint`
3. **Build verification**: `bun run build`
4. **Manual testing**: `bun run dev` with test API keys

**Future improvements**: Consider adding unit tests for:
- Technical indicator calculations
- Buy size algorithm edge cases
- State management functions

## Deployment

### Docker

Multi-stage build for optimized image:
```dockerfile
# Build stage: Install deps + build
# Production stage: Copy dist + node_modules only
```

Run with:
```bash
docker build -t dynamic-dca .
docker run \
  -e REDIS_URL="..." \
  -e BYBIT_API_KEY="..." \
  -e BYBIT_API_SECRET="..." \
  -e TOKEN="BTCUSDT" \
  -e TOTAL_CAPITAL="10000" \
  dynamic-dca
```

### Environment Considerations

- **Redis persistence**: Use Redis with RDB/AOF persistence enabled
- **API rate limits**: Bybit has rate limits; cron schedule respects this
- **Time zones**: All timestamps in UTC (JavaScript Date.now())
- **Restart safety**: State persists in Redis; bot resumes on restart
- **Multiple bots**: Use different TOKEN values, state is per-token

## Security Considerations

1. **API Keys**: Never commit `.env` files (in .gitignore)
2. **Signature scheme**: HMAC-SHA256 prevents request tampering
3. **Recv window**: 5-second window prevents replay attacks
4. **Environment isolation**: Production uses different keys than testing
5. **Capital limits**: Circuit breaker prevents catastrophic losses

## Troubleshooting Guide

### Common Issues

1. **"Failed to place order"**: Check Bybit API key permissions (need trading enabled)
2. **Redis connection error**: Verify REDIS_URL and Redis server is running
3. **Precision errors**: Token bought amount must match Bybit's required precision
4. **Import errors**: Ensure `~/*` path alias is working (check tsconfig.json)
5. **Lint failures**: Run `bun run lint` to see all errors before committing

### Debug Checklist

- [ ] Redis is accessible and state key exists
- [ ] API keys are valid and have trading permissions
- [ ] Environment variables are loaded (check `process.env`)
- [ ] Sufficient capital remains (check state.REMAINING_CAPITAL)
- [ ] Token precision is correct (verify with Bybit instruments API)
- [ ] Logs show structured output (check logger configuration)

## Performance Considerations

- **Cron efficiency**: Jobs run on schedule, no polling
- **Redis I/O**: State loaded once per buy, not cached (intentional for accuracy)
- **API calls**: Parallel fetching of price, kline, precision (Promise.all)
- **Logging overhead**: JSON logs in production for parsing efficiency
- **Memory usage**: Minimal, only stores purchase history in Redis

## Future Enhancement Ideas

When proposing new features, consider:

1. **Multi-exchange support**: Abstract exchange interface for other platforms
2. **Backtesting**: Simulate strategy on historical data
3. **Dynamic weights**: ML-based adjustment of indicator weights
4. **Take-profit logic**: Automated selling based on ROI targets
5. **Notification system**: Alerts for large buys or errors
6. **Web dashboard**: Real-time metrics visualization
7. **Unit tests**: Test coverage for critical algorithms

## Contributing Guidelines

When submitting changes:

1. **Branch from main**: Create feature branches from latest main
2. **Descriptive commits**: Use clear commit messages describing why, not what
3. **Pre-commit checks**: Ensure lint passes before pushing
4. **No breaking changes**: Maintain backward compatibility with existing state schema
5. **Update documentation**: Modify this CLAUDE.md if architecture changes
6. **Test with small capital**: Always test with minimal amounts first

## Glossary

- **DCA**: Dollar Cost Averaging - investing fixed amounts at regular intervals
- **RSI**: Relative Strength Index - momentum indicator (0-100 scale)
- **Bollinger Bands**: Volatility bands around moving average
- **Kline**: Candlestick chart data (OHLCV)
- **Circuit breaker**: Safety limit preventing excessive single transactions
- **Base allocation**: Capital divided evenly across remaining intervals
- **Price deviation**: Percentage difference from average buying price
- **Weighted multiplier**: Combined effect of technical indicators on buy size

## Version Information

- **License**: GPL-3.0
- **Bun Version**: Latest (1.0+)
- **TypeScript**: 5.8.3+
- **Node Compatibility**: N/A (Bun-specific, uses bun:redis)

## Support & Resources

- **Repository**: Check README.md for user-facing documentation
- **Issues**: GitHub Issues for bug reports and feature requests
- **Bybit API Docs**: https://bybit-exchange.github.io/docs/v5/intro
- **Bun Docs**: https://bun.sh/docs
- **Pino Docs**: https://getpino.io/

---

**Last Updated**: 2025-11-21
**Maintainer**: Repository owner
**Purpose**: Guide AI assistants in understanding and contributing to the codebase effectively
