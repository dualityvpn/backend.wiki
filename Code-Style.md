How Python is written in this repository. When unsure, open the matching file in `src/` and copy its shape.

The rules are [`docs/CODESTYLE.md`](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md) in the repository. It stays there because tooling and coding agents read it from the checkout; this page lists its sections.

## Sections

- [Language & tooling](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#language--tooling)
- [Clients / adapters — `adapters/**/client.py`](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#clients--adapters--adaptersclientpy)
- [Use cases — `usecases/api/**` (the core business unit)](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#use-cases--usecasesapi-the-core-business-unit)
- [Settings & secrets](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#settings--secrets)
- [HTTP endpoints — `application/web/endpoints/**`](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#http-endpoints--applicationwebendpoints)
- [Tests](https://github.com/dualityvpn/backend/blob/master/docs/CODESTYLE.md#tests)

In short, from [Architecture](Architecture): an endpoint builds a request model, calls one use case and returns its response; a use case has a typed request, a typed response and an async `__execute__` and raises `ApplicationError`; storage goes through the storage shortcuts and the query builder; a client of another service takes its configuration from the caller and uses a reused `httpx.AsyncClient`. Running the tests: [Tests](Tests).
