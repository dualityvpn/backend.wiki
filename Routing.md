How the backend decides which VPN servers a client gets, how a connection can enter through one
server and leave through another, and how connections are spread over the servers of a country.
Everything here is read from the code of this repository; file names are given so that each
statement can be checked. The server status, the operator bot and the reports are in [Operator tools](Operator-Tools).

In short:

- Servers ([nodes](https://github.com/dualityvpn/node/wiki)) are grouped into **regions**, one region per country. A client asks for a region, not
  for a server.
- The backend does not pick one server. It puts **every usable server of the region** into the
  client configuration, and the client's Xray core spreads connections over them with a
  **balancer**: `roundrobin` without a bridge, `leastPing` with one.
- A **bridge** is a server flagged `is_bridge`. For a bridged request the configuration chains each exit server behind the bridges, **on the client side**: the client
  opens the connection to the exit server through a connection to the bridge. There is no tunnel
  between servers and no bridge-specific setup on the node.
- Which requests are bridged is a setting, `VPN_BRIDGE_COUNTRIES` (see "Bridges").
- Credentials are issued per account and per server. A **pool** of credentials prepared ahead of
  time can make the first connect faster.

The full text is [`docs/ROUTING.md`](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md) in the repository. It stays there because the code, CI or tests refer to it by that path; this page is its summary.

## Sections

- [Terms](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#terms)
- [The path of a connection](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#the-path-of-a-connection)
- [What the client receives](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#what-the-client-receives)
- [How load is spread](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#how-load-is-spread)
- [Bridges](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#bridges)
- [Accesses and the pool](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#accesses-and-the-pool)
- [Operator tasks](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#operator-tasks)
- [Settings](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#settings)
- [Limits and what is not implemented](https://github.com/dualityvpn/backend/blob/master/docs/ROUTING.md#limits-and-what-is-not-implemented)

See also: [Features](Features), [Self-hosting](Self-Hosting), [Configuration](Configuration).
