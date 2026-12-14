What this gives you: the API the apps talk to, with accounts, regions, servers and plans, on one
machine. Payments, the Telegram bots, Firebase sign-in, push notifications, e-mail and Sentry are
separate integrations; all of them are off until you configure them.

What you need: Docker with the compose plugin, or Python 3.11 with [uv](https://docs.astral.sh/uv/);
a host name with TLS in front of the API before anything outside the machine uses it; at least one
VPN server built from [dualityvpn/node](https://github.com/dualityvpn/node/wiki).

```
cp selfhost/settings.example.toml settings.toml
# set JWT_SECRET, MANAGEMENT_USER, MANAGEMENT_PASSWORD and DISCOVERY_KEY in it
docker compose -f selfhost/compose.yml up --build
```

The API answers on `http://127.0.0.1:15001`; `/docs` lists every endpoint. The compose file is
[`selfhost/compose.yml`](https://github.com/dualityvpn/backend/blob/master/selfhost/compose.yml),
the settings to fill in are in [`selfhost/settings.example.toml`](https://github.com/dualityvpn/backend/blob/master/selfhost/settings.example.toml).

The full text is [`docs/SELF_HOSTING.md`](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md) in the repository. It stays there because the code, CI or tests refer to it by that path; this page is its summary.

## Sections

- [What you need](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#what-you-need)
- [Start](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#start)
- [First setup](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#first-setup)
- [Your own catalogue](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#your-own-catalogue)
- [Hosts the apps reach outside the tunnel](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#hosts-the-apps-reach-outside-the-tunnel)
- [Watching the servers](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#watching-the-servers)
- [What is not automatic yet](https://github.com/dualityvpn/backend/blob/master/docs/SELF_HOSTING.md#what-is-not-automatic-yet)

See also: [Build and run](Build-and-Run), [Configuration](Configuration), [Routing](Routing) (adding a server), [Operator tools](Operator-Tools) (watching the servers).
