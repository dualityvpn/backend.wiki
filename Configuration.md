A setting is read once, when a process starts, from three places in this order; a later one
replaces an earlier one (`src/sdk/settings/settings.py`):

1. the default in `src/settings.py`;
2. HashiCorp Vault, only when `VAULT_URL` is set: the KV path
   `<NAMESPACE>/data/<ENVIRONMENT>/<SERVICE_NAME>`, read with `VAULT_TOKEN`;
3. `src/.settings.toml`, when the file exists.

Environment variables:

| Variable | What it is |
|---|---|
| `VAULT_URL`, `VAULT_TOKEN` | Address and token of Vault. Leave `VAULT_URL` unset or empty to run without Vault |
| `ENVIRONMENT` | The environment segment of the Vault path |
| `APP_ROLE` | `web_app`, `task_app` or `heartbeat`: the process `docker/entrypoint.sh` starts. Set by `docker/app.Dockerfile` from a build argument |
| `DUALITY_CONFIG_CATALOG` | The directory of the product catalogue (`products.json`, `plans.json`, `paywalls.json`), read by `duality-config` only. Unset or empty: the package's example catalogue, whose store ids and prices are invented. When set, every process reads the three documents once at start and does not start if one is missing (`CatalogNotFound`). `docker-compose.yml` passes it from `.env`; the deploy sets `/code/config/catalog` |
| `APP_VERSION` | The release name sent to Sentry |

Groups of settings (`src/settings.py` has every key and its default;
[`selfhost/settings.example.toml`](https://github.com/dualityvpn/backend/blob/master/selfhost/settings.example.toml) has the ones a self-hosted copy must set):

| Group | Keys | What they do |
|---|---|---|
| Required secrets | `JWT_SECRET`, `MANAGEMENT_USER`, `MANAGEMENT_PASSWORD`, `DISCOVERY_KEY` | Sign the tokens; the admin API's basic auth pair; the key a server presents when it registers. No default |
| Service | `APP_DOMAIN`, `CONFIRMATION_BASE_URL`, `PRODUCT_NAME`, `DEBUG`, `HOST`, `PORT` | Public host names used in links, the display name, log verbosity |
| Storage | `MONGO_DATABASE`, `REDIS_DATABASE`, `CLICKHOUSE_DATABASE` | Connection tables |
| Sign-up | `SIGNUP_ENABLED`, `SIGNUP_CHALLENGE_ENABLED`, `FIREBASE_SETTINGS` | The e-mail sign-up form, the e-mail confirmation challenge, the Firebase service account |
| Traffic | `TRAFFIC_MONITOR_ENABLED`, `TRAFFIC_CONTROL_ENABLED`, `TRAFFIC_LOG_ENABLED`, `TRAFFIC_MONITOR_HEARTBEAT`, `TRAFFIC_DEFAULT_LIMIT_ENABLED` | Reading usage from the servers, enforcing limits, the free-tier cap, and the optional ClickHouse log. The log holds only byte counts: bytes sent and received per account and server; no destinations, no addresses |
| Access pool | `ACCESS_POOL_*` | Accesses prepared on the servers ahead of a connect |
| Direct hosts | `VPN_DIRECT_DOMAINS`, `VPN_DIRECT_DOMAIN_SUFFIXES` | Hosts a client reaches outside the tunnel. Empty: no such rule is sent |
| Rate limits | `RATE_LIMIT_ENABLED`, `RATE_LIMIT_AUTH_*`, `RATE_LIMIT_REFRESH_*`, `RATE_LIMIT_ADMIN_*`, `RATE_LIMIT_SUBSCRIPTION_*`, `RATE_LIMIT_VOUCHER_REDEEM_*` | Requests per window. The subscription and voucher limits are always on; the others only when `RATE_LIMIT_ENABLED` is true |
| Subscription URL | `SUBSCRIPTION_*` | Base URL, refresh interval, how many credentials one request may issue |
| Payments | `ADAPTY`, `ADAPTY_SECRET_KEY`, `ADAPTY_PROFILE_SYNC_ENABLED`, `STRIPE_SECRET_KEY`, `PAYMENT_METHODS` | The basic auth pair Adapty's webhooks must carry (unset: every webhook is refused), the Adapty server API key; the payment methods bound to installed providers with their settings (unset: none can be paid with, [Payment methods](Payment-Methods)) |
| Customer bot | `TELEGRAM_CUSTOMER_BOT_*`, `TELEGRAM_WEBHOOK_*`, `TELEGRAM_MINI_APP_URL`, `TELEGRAM_SITE_URL`, `TELEGRAM_SUPPORT_EMAIL`, `TELEGRAM_INIT_DATA_MAX_AGE` | See [Telegram](Telegram), "Settings" |
| Operator bots | `TELEGRAM_HERALD_*`, `TELEGRAM_OFFICER_ENABLED`, `TELEGRAM_CHANNEL_ID`, `TELEGRAM_SUPER_USERS` | Alerts to an operators' chat and the operator bot |
| Notifications | `MAILERSEND_API_KEY`, `EMAIL_SENDER`, `APNS` | The mail provider's API key; the address e-mails are sent from; the Apple push key, key id, team id and topic |
| Universal links | `APNS` (`team_id`, `topic`) | The app named by `/.well-known/apple-app-site-association` is the one the push settings name; the list is empty while they are not set |
| Server health | `STATUS_SERVICE` | Basic auth pair of an external status service. Unset: every deployed server is polled |
| Observability | `SENTRY_DSN`, `IS_SENTRY_LOGGING_ENABLED`, `IS_SENTRY_TRACING_ENABLED`, `ENABLE_APM`, `ELASTIC_APM`, `LOGSTASH` | Error reporting and tracing |

The settings of single components are on their pages: [Routing](Routing) (regions, bridges),
[Telegram](Telegram) (the customer bot), [Payment methods](Payment-Methods), and
[Self-hosting](Self-Hosting) for the ones a self-hosted copy must set.
