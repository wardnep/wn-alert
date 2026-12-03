# XAU/USD Alert Bot

## Run with Docker Compose

1. Copy `.env.example` to `.env` and fill in the Telegram, TradingView, and MySQL settings.
2. Set `DB_HOST` to the MySQL server address. For MySQL running on the Docker host, use `host.docker.internal` (supported by the Compose configuration below). If MySQL is on another machine or container network, use its reachable hostname or IP.
3. Start the bot:

   ```sh
   docker compose up -d --build
   ```

4. Follow logs or stop it with:

   ```sh
   docker compose logs -f xauusd-alert
   docker compose down
   ```

The Compose service restarts after host or process restarts. `state.json` remains on the host and is mounted into the container so alert history survives rebuilds.
