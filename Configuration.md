# Configuration

Most people won’t need to touch this, but if you’re self-hosting or developing, here’s the important stuff.

### Important environment variables

| Variable | Purpose |
|----------|---------|
| `SECRET_KEY` | Used for encryption (cookies, sessions). **Never** leave the default in production |
| `DATABASE_URL` | Postgres connection string (SQLite is used by default for simple setups) |
| `REDIS_URL` | Optional. Enables better progress streaming |
| `PADDLE_*` | Billing related (only needed if you enable payments) |

There’s a `.env.example` in the repo that shows the full list.

### Desktop settings

The desktop app stores its config in a local folder (usually under `%APPDATA%\Shorekeep` on Windows). You can export/import settings from the app if you want to back them up.