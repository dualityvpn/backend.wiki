The HTTP API of Duality VPN: accounts, plans, traffic limits, the list of VPN servers and the
client configuration for them. This repository ([dualityvpn/backend](https://github.com/dualityvpn/backend))
is the server side of the Duality VPN apps, site and Telegram bot, one of the six repositories the
running service is built from.

It is a FastAPI application on Python 3.11 with MongoDB and Redis. VPN servers are built from
[dualityvpn/node](https://github.com/dualityvpn/node/wiki) and register themselves here; the apps
([iOS and macOS](https://github.com/dualityvpn/ios/wiki),
[Android and Windows](https://github.com/dualityvpn/flutter/wiki)) and the
[site](https://github.com/dualityvpn/site/wiki) are its clients; products, prices and plans come
from the [config](https://github.com/dualityvpn/config/wiki) package.

## Pages

Overview
- [Features](Features): what the API does, by area, with its routes.
- [Architecture](Architecture): the three processes, the data stores, the layout of `src/`.
- [Code style](Code-Style): how the code is written.

Running it
- [Build and run](Build-and-Run): the quickstart, what is not in the repository, what a build downloads.
- [Self-hosting](Self-Hosting): running your own backend.
- [Configuration](Configuration): where settings are read from, environment variables, groups of settings.
- [Tests](Tests): running the suite.

Components
- [Routing](Routing): regions, servers, bridges, how load is spread, the access pool, and the
  operator's steps to add a server or take one out of rotation.
- [Operator tools](Operator-Tools): the status kept per server and region, the admin API, the
  operator bot and the herald channel.
- [Telegram](Telegram): the customer bot, the Mini App, Telegram Stars, the subscription URL.
- [Payment methods](Payment-Methods): the catalogue's payment methods outside the stores and their providers.
- [Vouchers](Vouchers): voucher keys for resellers, their redemption, and the single "Enter a code" field.
- [Partners](Partners): partners' (promo campaigns') sales, attribution, the partner's share, the
  report, and the partner cabinet.

Facts
- [Privacy and security facts](Privacy-and-Security-Facts): what is stored, logged and sent, and the known weaknesses.
- [Built on](Built-On): the components and their licences.

## Licence

[AGPL-3.0](https://github.com/dualityvpn/backend/blob/master/LICENSE). If you run a modified copy
of this backend as a service, the licence requires you to offer its source to the users of that
service. A commercial licence without that condition is available: write through the
[contact form](https://dualityvpn.io/contact-us)
of the site. The licence covers the code. The Duality VPN name and logo are not licensed under it.
