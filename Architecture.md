Three processes from one code base, plus MongoDB and Redis. `docker/entrypoint.sh` starts one of
them by the `APP_ROLE` the image sets.

| Process | Entry point | Job |
|---|---|---|
| web | `src/application/web` (`uvicorn application.web.start:application`) | The FastAPI application |
| tasks | `src/application/background` (`arq application.background.bootstrap.WorkerSettings`) | An [arq](https://arq-docs.helpmanual.io) worker for mail, push, Telegram messages and work on the VPN servers |
| heartbeat | `src/application/heartbeat` (`python -m application.heartbeat.start`) | The periodic jobs: reading traffic from the servers, resetting periods, keeping the pool of prepared accesses filled, sweeping Stars payments; it also runs the operator bot when that is enabled |

MongoDB holds the documents (accounts, sessions, accesses, regions, servers, payments, referrals).
Redis holds the arq queue, locks, rate-limit counters, one-time tokens and the per-user traffic
counters. The web application creates the MongoDB indexes it needs when it starts
(`src/application/setup/indexes.py`); there is no migration step.

```
src/
  application/   the three entry points
  usecases/      one use case per operation: a request model, a response model, execute()
  model/         domain models (account, traffic, vpn, payments, referral)
  adapters/      other services: Adapty, Stripe, Telegram, mail and push, VPN servers
  interfaces/    operations on a user's traffic and on VPN accesses shared by use cases
  tasks/         background task definitions
  sdk/           what the layers above share: storage, security, web helpers, geolocation
  settings.py    every setting and its default
test/            the test suite; test/fakes holds the stand-ins the tests share
```

The rules the code follows ([Code style](Code-Style)):

- An endpoint (`src/application/web/endpoints/`) builds a request model, calls one use case and
  returns its response. It holds no logic of its own.
- A use case (`src/usecases/api/`) has a typed request, a typed response and an async
  `__execute__`. It raises `ApplicationError`; it does not return error dictionaries.
- A use case reads and writes through the storage shortcuts and the query builder
  (`src/usecases/storage/`, `src/sdk/repository/mongo/`), not through raw database calls.
- A client of another service (`src/adapters/**/client.py`) takes its configuration from the
  caller and does asynchronous I/O with a reused `httpx.AsyncClient`.

Optional integrations, each off until it is configured: Adapty, Stripe, payment method providers, Firebase,
the Telegram bots, Apple and Android push, e-mail, ClickHouse for traffic statistics, Sentry,
Elastic APM, HashiCorp Vault for secrets.

Products, prices and plans come from the [config](https://github.com/dualityvpn/config/wiki)
package; the VPN servers are [nodes](https://github.com/dualityvpn/node/wiki) that register
themselves with the backend. How to run the processes: [Build and run](Build-and-Run). Their
settings: [Configuration](Configuration).
