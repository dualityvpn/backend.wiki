What `user-api` provides for selling Duality VPN through the customer Telegram
bot and its Mini App. There is no separate bot program: Telegram posts the
bot's updates to user-api (`POST /v1/telegram/webhook`). The Mini App is the
website opened inside Telegram; it talks to the endpoints the full text lists with the access
token it gets from the Telegram login. Nothing here is one of the admin bots in
`src/adapters/telegram/` (herald, officer).

The full text is [`docs/TELEGRAM.md`](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md) in the repository. It stays there because the code, CI or tests refer to it by that path; this page is its summary.

## Sections

- [Accounts](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#accounts)
- [The bot (webhook)](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#the-bot-webhook)
- [Login with Telegram](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#login-with-telegram)
- [Selling for Telegram Stars](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#selling-for-telegram-stars)
- [Payment methods outside Stars](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#payment-methods-outside-stars)
- [Messages to the user](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#messages-to-the-user)
- [Subscription URL](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#subscription-url)
- [Secrets in URLs and headers](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#secrets-in-urls-and-headers)
- [Settings (Vault: `services/data/<environment>/user-api`)](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#settings-vault-servicesdataenvironmentuser-api)
- [MongoDB](https://github.com/dualityvpn/backend/blob/master/docs/TELEGRAM.md#mongodb)

See also: [Payment methods](Payment-Methods) (methods outside Stars), [Partners](Partners) (the partner commands), [Routing](Routing) (bridges), [Operator tools](Operator-Tools) (the operator bots). The Mini App is the [site](https://github.com/dualityvpn/site/wiki) opened inside Telegram.
