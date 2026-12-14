[Self-hosting](Self-Hosting) is the guide: the compose file, the four secrets
that have no default, and the first setup (a region, a server, a user, a plan given by hand). It
also records which of its steps have been run on a clean checkout and which have not.

```
cp selfhost/settings.example.toml settings.toml
# set JWT_SECRET, MANAGEMENT_USER, MANAGEMENT_PASSWORD and DISCOVERY_KEY in it
docker compose -f selfhost/compose.yml up --build
```

The API answers on `http://127.0.0.1:15001`. The compose file starts the three processes,
MongoDB 7 and Redis 7, and mounts `settings.toml` as `src/.settings.toml`. Put a TLS reverse proxy
in front before anything outside the machine uses it.

From the checkout, without the compose file, with Python 3.11 and [uv](https://docs.astral.sh/uv/). MongoDB 7 and Redis 7
run in Docker here; a local install of each works the same:

```
uv sync --frozen --no-dev --no-install-project
docker run -d -p 127.0.0.1:27017:27017 mongo:7
docker run -d -p 127.0.0.1:6379:6379 redis:7-alpine
cp selfhost/settings.example.toml src/.settings.toml     # host = "127.0.0.1" for both databases
make fetch                                      # and GEOIP_DIR = "geoip" in src/.settings.toml
PYTHONPATH=src uv run --no-sync uvicorn application.web.start:application --port 5001
```

What is not in the repository:

| Input | How it is supplied |
|---|---|
| The four secrets | `settings.toml` (or Vault). The web application refuses to start while one is empty or a placeholder, and names it in the error (`src/application/setup/secrets.py`) |
| `duality-config` | A dependency pinned by git tag in `pyproject.toml`. The repository is public: `uv sync` and the image builds fetch it without a token |
| Country and ASN databases | Downloaded, see [What a build downloads](Build-and-Run#what-a-build-downloads). Without them location detection is off and requests are treated as coming from an unknown country |
| A VPN server | Built from [`dualityvpn/node`](https://github.com/dualityvpn/node/wiki); it registers itself at `POST /v1/system/discover/xrayduality` with `DISCOVERY_KEY` |
| Credentials of the optional integrations | Settings, see below |

`docker-compose.yml` and `config/nginx.conf` are the layout of a larger deployment: four web
containers and two task workers behind nginx, with MongoDB, Redis and Vault outside the file.
nginx takes the client address from `X-Forwarded-For` when the request comes from Docker's
default networks or from the networks in `TRUSTED_PROXY_CIDRS` (space-separated CIDRs of the
reverse proxies in front, a build argument read from the shell or `.env`).

## What a build downloads

`deps/fetch.sh` is a copy of `fetch/fetch.sh` in [dualityvpn/config](https://github.com/dualityvpn/config/wiki), the same in every repository that has it: edit it there and copy it here. The workflow `fetch.sh` fails when the two differ.

[`deps/downloads.lock`](https://github.com/dualityvpn/backend/blob/master/deps/downloads.lock) is the list: every file this repository takes from outside it,
each public file pinned by SHA-256. `deps/fetch.sh` (`make fetch`) puts them in place,
downloads a file only when it is not already there with that checksum, and refuses a download
with another checksum. `FETCH_ONLY=files`, `FETCH_ONLY=assets` or `FETCH_ONLY=providers` limits a run to one kind.

| What | Where it goes | Source | Licence |
|---|---|---|---|
| Country and ASN databases (`dbip-country-lite.mmdb`, `dbip-asn-lite.mmdb`) | `/opt/geoip` in the `geoip-data` volume, written by the `geoip-init` container before the web containers start; `./geoip` with `make fetch` | DB-IP Lite, December 2026, as release `geoip-2026-12` of [dualityvpn/artifacts](https://github.com/dualityvpn/artifacts). [IP Geolocation by DB-IP](https://db-ip.com) | CC BY 4.0 |
| Product catalogue (`products.json`, `plans.json`, `paywalls.json`) | `config/catalog/`, written by the deploy before the images are built and copied to `/code/config/catalog` in the image | The operator's private assets repository, at the tag in `deps/downloads.lock`. Not available to a clone | Not part of this repository's licence |
| Payment providers (a Python package) | `providers/package`, written by the deploy before the images are built and installed into the image | The operator's private payment providers, at the tag in `deps/downloads.lock`, with `PROVIDERS_REPO_URL`. Not available to a clone: every payment method is then shown as unavailable | Not part of this repository's licence |

The application reads the databases from `GEOIP_DIR` (default `/opt/geoip`; a relative path is
taken from the repository root).

A clone has no access to the private assets: `deps/fetch.sh` says so, copies nothing to
`config/catalog/`, and the service runs on the example catalogue of the `duality-config` package,
whose store ids and prices are invented (see `DUALITY_CONFIG_CATALOG` under Configuration). The
deploy runs the script with `--require-real` and stops when the private assets cannot be read.

The settings named above: [Configuration](Configuration). Running the tests: [Tests](Tests).
