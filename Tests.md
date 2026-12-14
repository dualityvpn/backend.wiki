```
make install    # uv sync --frozen
make test       # uv run --no-sync pytest test
```

`make` lists the other targets: the three processes run locally (`web`, `worker`, `heartbeat`),
the self-hosted stack (`up`, `down`) and the dependency audit CI runs (`audit`).

The suite needs no network. Tests that need a Redis server are skipped when there is none; the
node integration tests are skipped without the xray binary and a node gateway
(`tests/vpn/node_harness.py`). `.github/workflows/tests.yml` runs the same command on every push
and pull request, then `pip-audit` over the locked dependencies.

The suite runs on the example catalogue of `duality-config` (`tests/conftest.py`); tests take product
ids, prices and Stars prices from it through `tests/fakes/catalog.py`, never as literals. To run it
against another catalogue, name its directory: `DUALITY_CONFIG_CATALOG=config/catalog make test`.

The rules tests follow are in [Code style](Code-Style). The catalogue the suite runs on is the
example catalogue of the [config](https://github.com/dualityvpn/config/wiki) package.
