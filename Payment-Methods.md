The catalogue can sell its subscriptions with payment methods of its own besides the app stores,
Stripe and Telegram Stars (duality-config 9.0.0: `paymentMethods` of `plans.json`, a label per
language and the Adapty custom store its payments are registered in; `stores.external.<method>` of a
product, its price and currency). The code never names a
method: its id means something only in the catalogue and in the operator's settings.

A **provider** takes the payments of a method. It lives in a package that is not part of this
repository (the operator's private payment providers, see "Build" below); without one, every method is
shown with its prices and answers "temporarily unavailable", and nothing is charged anywhere.

The full text is [`docs/PAYMENT_METHODS.md`](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md) in the repository. It stays there because the code, CI or tests refer to it by that path; this page is its summary.

## Sections

- [Providers](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md#providers)
- [API](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md#api)
- [Payments](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md#payments)
- [Clients](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md#clients)
- [Build](https://github.com/dualityvpn/backend/blob/master/docs/PAYMENT_METHODS.md#build)

The methods, their labels and prices are in the catalogue of the [config](https://github.com/dualityvpn/config/wiki) package. Where the provider package is put during a build: [Build and run](Build-and-Run#what-a-build-downloads). Telegram's side: [Telegram](Telegram).
