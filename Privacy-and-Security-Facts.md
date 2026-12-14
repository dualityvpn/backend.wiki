What is stored about a user:

| Where | What |
|---|---|
| MongoDB `users` (`src/model/account/account.py`) | Account id, e-mail address, bcrypt hash of the password, Firebase uid, Telegram user id, the language Telegram reported, the first start parameter the account entered with, first and last name fields, the join date, active, suspended and e-mail-confirmed flags, the three accepted policies, the plan with its end date, the subscription URL token, and a list of devices (a device id and its platform, Apple or Google) |
| MongoDB `sessions` (`src/model/account/session.py`) | One document per login: the account id, a fingerprint string the client sends, the scopes, the time of the last token refresh |
| MongoDB `access` (`src/model/vpn/access.py`) | The credentials issued to the account on each server |
| MongoDB `telegram_stars_payments`, `external_payments` (`src/model/payments/`) | Stars: the Telegram charge id, Telegram user id, product, amount, invoice payload, status. Payment methods: method, the provider's payment id, account, product, amount, currency, status, refunded amount |
| MongoDB referral collections (`src/model/referral/`) | Referral codes, who referred whom, rewards |
| Redis (`src/model/cache/user.py`) | Per account: bytes sent and received in the current period, the last update, the last and next reset |
| ClickHouse, only when `TRAFFIC_LOG_ENABLED` | Rows of server id, account id, bytes up, bytes down (`src/application/heartbeat/bootstrap.py`) |

What the backend learns from the VPN servers is byte counters per account
(`src/model/vpn/usage.py`). No model has a field for the destinations of a user's traffic, and no
model stores the address a client connects from.

Passwords and tokens:

- Passwords are hashed with bcrypt, cost 12 (`UserAccount.hash_password`). A password is 8
  characters to 72 bytes long.
- Access and refresh tokens are JWTs signed with HS256 and `JWT_SECRET`
  (`src/usecases/api/auth/base.py`, `src/sdk/security/oauth.py`). An access token carries the
  account id and scopes and expires after 12 hours. A refresh token carries a session id and
  expires after 30 days; each refresh replaces the session id, so a refresh token works once.
- The admin API uses one HTTP basic auth pair. A server registers with one shared key.
- The subscription URL token is 256 random bits and is the only credential of `/v1/sub/{token}`.
  Rotating it revokes the credentials already handed out.
- Account deletion (`DELETE /v1/profile`) deactivates the document: it sets it inactive, clears
  the Firebase uid and the subscription token, ends the sessions and marks the accesses inactive.
  The document, with its e-mail address and Telegram id, stays in the database.

What is logged:

- No log line holds an e-mail address, a client address, a network name, a Telegram id, a
  device token, a credential or a request body. `tests/sdk/test_log_privacy.py` checks every
  logging call in `src/` against that list.
- The access log line holds the method, path, status and duration, not the client address
  (`src/sdk/web/middleware.py`). The nginx of the compose file writes no request log
  (`config/nginx.conf`). The secret segment of `/v1/sub/`, `/email/confirm/` and
  `/password/confirm/` paths is replaced with `***`.
- `/v3/vpn/config` and `/v1/client/connection/touch` log the country of the request and the
  platform, without the account id.
- Account, payment and server events are logged with the internal account id (a UUID).
- The subscription endpoint remembers in Redis for 30 days that an account's subscription was
  given the bridge chain ([Telegram](Telegram)).
- Logs go to the console and to `var/log/errors.log`. With `SENTRY_DSN` set, records at ERROR
  become Sentry events; `send_default_pii` is off, a denylist scrubs e-mail, token, password and
  device fields, and tokens in URL paths are rewritten (`src/application/setup/logging.py`,
  `sentry_scrub.py`).

Which other services receive data, each only when it is configured:

| Service | What is sent |
|---|---|
| Adapty | The account id as the customer id; for Stars purchases, vouchers and payments with a payment method the transaction, product and price. Adapty sends purchase events back by webhook |
| A payment method's provider | What its provider package sends at checkout: the order's amount and currency, our payment reference, the buyer (account id, e-mail, Telegram id) as the provider needs it ([Payment methods](Payment-Methods)) |
| Stripe | Nothing from this code: `src/adapters/stripe` reads product ids and prices from the catalogue. Stripe purchases arrive through Adapty |
| Telegram Bot API | Messages to the user's Telegram id, invoices, and, with the herald enabled, operator alerts that carry account ids |
| Firebase | The ID token to verify at sign-in; push messages to Android device tokens |
| Apple Push Notification service | Push messages to Apple device tokens |
| Postmark | The recipient's e-mail address and the message |
| Sentry, Elastic APM, Logstash | Errors and traces, as above |
| GitHub | The download of the country and ASN databases (`deps/downloads.lock`) when the `geoip-init` container starts and the volume does not hold them yet. Lookups are local; no request address is sent to a geolocation service |

Known weaknesses, stated as they are in the code:

- Rate limiting of login, refresh and admin requests is off by default (`RATE_LIMIT_ENABLED`).
- CORS allows every origin (`src/application/web/prepare.py`).
- The request that reads settings from Vault does not verify the TLS certificate
  (`src/sdk/settings/settings.py`).
- The sender address of outgoing mail is a constant in
  `src/adapters/notifications/email_adapter.py`, not a setting.
- A plan given by hand is not downgraded by a job on the day it ends
  ([Self-hosting](Self-Hosting)).
- The repository has no `SECURITY.md` and no audit report.

The traffic counters come from the [nodes](https://github.com/dualityvpn/node/wiki); what the
operator sees of them is in [Operator tools](Operator-Tools).
