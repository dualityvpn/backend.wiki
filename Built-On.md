| Component | What it does here | Upstream | Licence |
|---|---|---|---|
| FastAPI | The web application, routing, OpenAPI at `/docs` | [fastapi/fastapi](https://github.com/fastapi/fastapi) | MIT |
| Starlette | The ASGI layer under FastAPI; the access-log middleware | [encode/starlette](https://github.com/encode/starlette) | BSD-3-Clause |
| Pydantic, pydantic-extra-types | Request, response and domain models; country codes | [pydantic/pydantic](https://github.com/pydantic/pydantic), [pydantic/pydantic-extra-types](https://github.com/pydantic/pydantic-extra-types) | MIT |
| Uvicorn | The ASGI server of the web process | [encode/uvicorn](https://github.com/encode/uvicorn) | BSD-3-Clause |
| uvloop | The event loop | [MagicStack/uvloop](https://github.com/MagicStack/uvloop) | MIT or Apache-2.0 |
| Motor, PyMongo | The asynchronous MongoDB driver | [mongodb/motor](https://github.com/mongodb/motor), [mongodb/mongo-python-driver](https://github.com/mongodb/mongo-python-driver) | Apache-2.0 |
| redis-py, hiredis | The Redis client and its parser | [redis/redis-py](https://github.com/redis/redis-py), [redis/hiredis-py](https://github.com/redis/hiredis-py) | MIT, BSD |
| arq | The task queue of the tasks process | [python-arq/arq](https://github.com/python-arq/arq) | MIT |
| HTTPX | Every outgoing HTTP call: VPN nodes, Adapty, the Telegram Bot API, Vault, payment method providers | [encode/httpx](https://github.com/encode/httpx) | BSD-3-Clause |
| PyJWT | Signing and verifying access and refresh tokens | [jpadilla/pyjwt](https://github.com/jpadilla/pyjwt) | MIT |
| bcrypt | Password hashing | [pyca/bcrypt](https://github.com/pyca/bcrypt) | Apache-2.0 |
| email-validator | Checking the format of an e-mail address | [JoshData/python-email-validator](https://github.com/JoshData/python-email-validator) | Unlicense |
| aiogram | The operator bots | [aiogram/aiogram](https://github.com/aiogram/aiogram) | MIT |
| firebase-admin | Verifying Firebase sign-in tokens; Android push through Firebase Cloud Messaging | [firebase/firebase-admin-python](https://github.com/firebase/firebase-admin-python) | Apache-2.0 |
| aioapns | Apple push | [Fatal1ty/aioapns](https://github.com/Fatal1ty/aioapns) | Apache-2.0 |
| pystmark | Sending e-mail through the Postmark API | [xsleonard/pystmark](https://github.com/xsleonard/pystmark) | MIT |
| Jinja2 | The e-mail and password confirmation pages | [pallets/jinja](https://github.com/pallets/jinja) | BSD-3-Clause |
| geoip2 | Reading the country and ASN databases | [maxmind/GeoIP2-python](https://github.com/maxmind/GeoIP2-python) | Apache-2.0 |
| DB-IP Lite Country and ASN | Country and network of a request's address. [IP Geolocation by DB-IP](https://db-ip.com) | [db-ip.com](https://db-ip.com), kept as release `geoip-2026-12` of [dualityvpn/artifacts](https://github.com/dualityvpn/artifacts) | CC BY 4.0 |
| clickhouse-connect | The optional traffic log | [ClickHouse/clickhouse-connect](https://github.com/ClickHouse/clickhouse-connect) | Apache-2.0 |
| sentry-sdk | Optional error reporting | [getsentry/sentry-python](https://github.com/getsentry/sentry-python) | MIT |
| elastic-apm | Optional tracing; the trace id in responses | [elastic/apm-agent-python](https://github.com/elastic/apm-agent-python) | BSD-3-Clause |
| msgpack, ujson | Serialisation of stored and cached values | [msgpack/msgpack-python](https://github.com/msgpack/msgpack-python), [ultrajson/ultrajson](https://github.com/ultrajson/ultrajson) | Apache-2.0; BSD-3-Clause and TCL |
| pytz | Time zones | [stub42/pytz](https://github.com/stub42/pytz) | MIT |
| pycountry | Country data behind the country-code type | [pycountry/pycountry](https://github.com/pycountry/pycountry) | LGPL-2.1-only |
| duality-config | Products, prices and plans | [dualityvpn/config](https://github.com/dualityvpn/config) | GPL-3.0-only |
| uv | Dependency resolution and the virtual environment | [astral-sh/uv](https://github.com/astral-sh/uv) | MIT or Apache-2.0 |
| pytest, pytest-asyncio | The test suite | [pytest-dev/pytest](https://github.com/pytest-dev/pytest), [pytest-dev/pytest-asyncio](https://github.com/pytest-dev/pytest-asyncio) | MIT, Apache-2.0 |
| MongoDB, Redis | The two data stores, run as separate services | [mongodb/mongo](https://github.com/mongodb/mongo), [redis/redis](https://github.com/redis/redis) | See upstream |
| Xray-core | Runs on the nodes, not here; this code generates its configuration | [XTLS/Xray-core](https://github.com/XTLS/Xray-core) | MPL-2.0 |

The licences of the Python packages are the ones their installed metadata declares for the
versions in `uv.lock`.

How the components are put together: [Architecture](Architecture). What a build downloads besides
the Python packages: [Build and run](Build-and-Run#what-a-build-downloads).
