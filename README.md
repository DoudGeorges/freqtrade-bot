# Freqtrade Trading Bot

A cryptocurrency trading bot built with [Freqtrade](https://www.freqtrade.io/), configured for automated trading on the Kraken exchange.

## Useful Commands

```bash
# Download market data for multiple timeframes
docker compose run --rm freqtrade download-data --exchange kraken --dl-trades --timeframes 1m 5m

# Run a backtest with detailed timeframe
docker compose run --rm freqtrade backtesting --strategy ichiV1 --timerange 20250725-20250801 --timeframe-detail 1m

# Start the bot in the background
docker compose up -d

# View logs
docker compose logs -f freqtrade

# Stop the bot
docker compose down

# Restart the bot
docker compose restart
```
