A partner (a blogger or creator) is a promo campaign whose id starts with the catalogue's
`campaignPrefix` (`creator_<name>`). Its promo codes are made with `POST /v1/admin/promo-code`
under that `campaign_id`. An account that entered one of its codes shortly before its first paid
purchase is the partner's for good. Every payment of that account is the partner's sale, and the
partner gets a share of it once the money has arrived. The code is in this repository:
`src/model/partner/`, `src/usecases/api/partner/`, `src/usecases/api/admin/partners/` and
`src/usecases/api/subscription/adapty_v2/partner_sale.py`; the partner (site cabinet and customer bot) in
`src/model/partner/partner.py`, `src/model/partner/payout.py`, `src/model/partner/code.py` (self-signup codes),
`src/model/partner/review.py` (payout flags), `src/usecases/api/partner/signup.py`, the cabinet's
endpoints in `src/application/web/endpoints/partner.py` and the bot's commands in
`src/usecases/api/telegram_bot/partner.py`.

The full text is [`docs/PARTNERS.md`](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md) in the repository. It stays there because the code, CI or tests refer to it by that path; this page is its summary.

## Sections

- [Terms](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#terms)
- [Recording](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#recording)
- [Report](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#report)
- [The partner cabinet](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#the-partner-cabinet)
- [The follower's premium trial](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#the-followers-premium-trial)
- [The follower discount](https://github.com/dualityvpn/backend/blob/master/docs/PARTNERS.md#the-follower-discount)

Partners sign up and see their sales in the [site](https://github.com/dualityvpn/site/wiki)'s partner cabinet or in the customer bot ([Telegram](Telegram)); operators give them voucher batches ([Vouchers](Vouchers)) and see the report in the [Operator tools](Operator-Tools). The terms come from the catalogue of the [config](https://github.com/dualityvpn/config/wiki) package.
