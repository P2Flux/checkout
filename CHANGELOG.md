# Changelog

Earlier versions (1.0.0 - 1.5.0): see the release notes on GitHub (https://github.com/P2Flux/checkout/releases).

## Unreleased - 1.6.0 (planned, not released)

- **USDT on Tron, opt-in.** Add `tron: true` to `config.js`, with your Tron wallet (`T…`) in `recipients`, and the
  page also takes USDT on Tron: one-time payments (TronLink, or the exact amount from any wallet or exchange),
  subscriptions (TronLink), refunds from your Tron wallet, Tron payment links, and Tron in `#/statement` and `#/fees`.
  Tron mainnet with `network: 'base'`, Tron Nile (test) with `'base-sepolia'`. See README, "USDT on Tron".
- The page pays, refunds from and creates links for listed Tron wallets only, holds every Tron answer to the Tron
  contracts compiled into it, and checks the buyer's TronLink is on the matching Tron network (genesis block).
- Tron refunds: before TronLink signs, the page reads the original payment on TRON itself and refuses a refund to anyone
  but that payment's payer, or above what it paid into your wallet (as on Base).
- The Tron API is P2Flux's own at the Base API's address + `/tron`; it cannot be set in `config.js`, and your
  `Content-Security-Policy` needs no change.
- A Tron wallet may now be listed in `recipients` (1.5.0 refused the configuration). Without `tron: true` the page
  takes no Tron payment.
- Other checkout changes made since 1.5.0 (core) are listed here when 1.6.0 is released.

**Upgrade from 1.5.0:** install as usual and keep your `config.js`. Without `tron: true` the page offers no Tron
(USDC on Base only, as before). To take USDT on Tron, add your Tron wallet to `recipients` and `tron: true`, reload the page and
make one small test payment.
