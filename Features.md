| Area | What is there | Routes and code |
|---|---|---|
| Accounts | Sign-up and login by e-mail and password, Firebase sign-in, Telegram sign-in, one-time login links, token refresh, password reset by a link sent to the e-mail | `/v1/auth/*` |
| Profile | The profile, devices, accepted policies, change of e-mail and password, logout, account deletion | `/v1/profile*` |
| VPN access | Which regions and routes are available, a client configuration for a server, a subscription URL for third-party clients and its rotation | `/v1/vpn/*`, `/v2/vpn/*`, `/v3/vpn/config`, `/v1/sub/{token}`, `/v1/profile/subscription*` |
| Traffic | Traffic packages with a limit and a lifetime, usage read from the servers, the reset of a period, limits shown to the client | `/v1/profile/limits`, `src/model/traffic/`, `src/tasks/vpn_management/` |
| Plans and payments | Adapty webhooks (App Store, Google Play, Stripe), Telegram Stars invoices and refunds; the catalogue's payment methods outside the stores, paid through installed providers and their callbacks ([Payment Methods](Payment-Methods)) | `/v1/payment/*`, `/v2/payment/*`, `/v1/telegram/stars/*`, `/v1/payments/methods/*` |
| Referrals | Referral codes, applying a code, rewards and deferred rewards, promo codes | `/v1/referral/*`, `/v1/admin/promo-code` |
| Voucher keys | One-time activation keys made in batches for resellers and redeemed once for a subscription of the catalogue. See [Vouchers](Vouchers) | `/v1/voucher/redeem`, `/v1/admin/voucher/*` |
| Partner sales | An account that entered a partner's (a `creator_` campaign's) code within the catalogue's window before its first paid purchase is the partner's; each of its payments is recorded from the Adapty webhook once per transaction, numbered, with the partner's share (full for the first payments, a lower share after); refunds take it back. A report per campaign. A partner is an account: it signs up by itself in the site's partner cabinet (or the customer bot's `/start partner`: a code, a campaign and a share link of its own), or an operator's one-time invite binds a campaign to it; in the cabinet (or the bot) the partner sees the campaign, sales and balance, sets a wallet for USDC on Polygon (PoS) and requests payouts, which operators mark paid or rejected. See [Partners](Partners) | `/v1/partner` (`signup`, `wallet`, `payout`), `/v1/admin/partners/stats`, `/partner_stats`, `/partner_invite`, `/payouts`, `/payout_paid`, `/payout_reject`; customer bot `/start partner`, `/start <code>`, `/partner`, `/partner_wallet`, `/partner_payout`; `src/usecases/api/partner/` |
| One code field | The apps' single "Enter a code" field: a voucher key or a referral / promo code, told apart by its form. See [Vouchers](Vouchers#one-field-for-every-code) | `/v1/code/redeem`, `src/usecases/api/code/` |
| Servers | A server registers itself with a shared key and is removed the same way; servers are grouped into regions by country | `/v1/system/discover/*` |
| Regions, bridges, load | A client asks for a region and gets every usable server of it, balanced in the client (round robin; least delay through a bridge). A server flagged `is_bridge` becomes the entry hop in front of the exit servers for clients in a country of `VPN_BRIDGE_COUNTRIES`. Free and paid servers, enable and disable, a pool of prepared credentials. See [Routing](Routing) | `/v3/vpn/config`, `/v1/admin/region*`, `/v1/admin/server*`, `src/usecases/api/vpn/v3/` |
| Server status | Per-server flags, health from an external status service, byte counters per server and account, reports by period. See [Operator Tools](Operator-Tools) | `src/application/heartbeat/`, `/v1/admin/pool/status`, `src/adapters/telegram/` |
| Admin API | Regions and servers (list, enable, disable, move), users (find, ban, restore, give or take a plan, add traffic, remove the limit, read and reset usage), the customer bot's registration, voiding a Stars payment | `/v1/admin/*`, HTTP basic auth |
| Telegram | A customer bot with a Mini App and payments in Stars; an operator bot with server, region, user and traffic reports; alerts to an operators' chat | `/v1/telegram/webhook`, `src/adapters/telegram/` |
| Notifications | E-mail, Apple push, Android push, Telegram messages, sent by background tasks | `src/adapters/notifications/`, `src/tasks/notifications/` |
| Clients | Latest and minimum supported app version, feature flags, connection reports | `/v1/client/*` |

`/docs` on a running instance lists every endpoint with its request and response models.

What a client gets as VPN access:

- **Protocol.** Trojan over WebSocket and TLS, served by Xray on the [nodes](https://github.com/dualityvpn/node/wiki)
  (`src/adapters/vpn_server/xrayduality.py`). `/v2/vpn/*` and `/v3/vpn/config` return a complete
  Xray configuration built from typed models (`src/sdk/xtls/`). An adapter for Shadowsocks
  (Outline) servers is in `src/adapters/vpn_server/shadow_socks.py`.
- **Subscription URL.** `/v1/sub/{token}` serves the same servers to third-party clients, as a
  base64 list of `trojan://` links or as an array of Xray JSON configurations
  ([Telegram](Telegram), "Subscription URL").
- **Routing.** The servers of the region sit behind an Xray balancer in the configuration; see
  [Routing](Routing).
  Hosts named in `VPN_DIRECT_DOMAINS` and `VPN_DIRECT_DOMAIN_SUFFIXES` are routed outside the
  tunnel.
- **Kill switch.** Not a function of the backend; see the app repositories
  ([iOS and macOS](https://github.com/dualityvpn/ios/wiki), [Android and Windows](https://github.com/dualityvpn/flutter/wiki)).

Products, prices and plans are not written in this code. They come from the
[`duality-config`](https://github.com/dualityvpn/config/wiki) package, or from the directory in
`DUALITY_CONFIG_CATALOG` (see [Configuration](Configuration)).

How these parts fit together: [Architecture](Architecture). What is stored and sent for each:
[Privacy and security facts](Privacy-and-Security-Facts).
