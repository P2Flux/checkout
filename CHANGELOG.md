# Changelog

Earlier versions (1.0.0 - 1.5.0): see the release notes on GitHub (https://github.com/P2Flux/checkout/releases).

## 1.7.1 - 2026-12-21

- **`#/statement` lists contracts v2 too.** One-time payments through P2FluxPaymentsV2 and subscription renewals
  on P2FluxRecurringV2 were missing from the statement; they are listed now, beside the v1 ones, each settlement once
  (by transaction and log). V2 fees as charged: P2Flux fee in `p2flux_fee`, the fixed fee in `network_fee`, and
  `net` is what reached your wallet. Nothing to change in `config.js`.
- **Link manage page:** reads approval and cancel state on the subscription's own contract (v1 or v2), so a v2 link
  subscriber's cancellation and allowance show correctly.
- Recommended before 23 December 2026, when new subscriptions move to contracts v2 by default; 1.5.0 - 1.7.0 keep
  working, 1.4.0 and older refuse v2 subscriptions.

## 1.7.0 - 2026-12-20

- **One Subscribe button for both coins.** A subscription set up with your Base wallet and your Tron wallet
  (`tron_recipient`), or a dual subscription link, is one checkout: the buyer's wallet decides. Only an EVM wallet
  subscribes in USDC on Base, only TronLink in USDT on Tron, and with both the page uses Base by default and lists
  TronLink among the other wallets. Renewals stay on that network. Needs `tron: true` and both wallets in
  `recipients`.
- One-time Base-and-Tron payments and links work the same way now: with both wallets, Base by default and TronLink
  in the wallet list (1.6.0 used Base without offering TronLink).
- No coin is named before a wallet connects; the summary shows the coin of the connected wallet.
- One setup, one subscription: once a wallet has signed on one network, the other network is refused by P2Flux.
- Pages and integrations that use one network change nothing.

## 1.6.0 - 2026-12-18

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
- Tron subscriptions: the page shows the estimated network fee of one renewal next to the most the buyer signs, and the
  add-TRX screen shows the P2Flux fee and the rented network energy apart.
- Tron subscriptions, one setup = one subscription: a setup link that was already used says so ("This link was used
  for a subscription" - do not pay again) instead of failing; a signup in progress from another wallet says when the
  link is free again; a first payment already seen says "Do not pay again"; a wallet that signed but did not pay in
  time is told to use another wallet or ask the seller for a new link. When nothing was sent (TronLink refused, the
  first payment failed), the page releases the link at once for another try.
- Refunds, one open refund per payment (Base and Tron): the refund page reserves the refund right before the wallet
  is asked, so a second tab or another admin cannot send the same refund. If another page is sending it, or the link
  was replaced, nothing is sent and the page says why. A refusal in the wallet releases the reservation. On Tron the
  page reports the signed transaction before it broadcasts it; a reload of the same tab keeps its reservation. With an
  API that does not offer this yet, the page refunds as in 1.5.0.
- Base subscriptions: a signup that another wallet already used shows "This payment window was already used with
  another wallet. Go back to the store and start again." with the way back to the store (no "Try again"), not a
  generic error.
- Fees page: a fee is read as a decimal whatever its number of decimals (no live total was wrong), and the fee table
  scrolls inside its own box on a phone.
- Paid and reopened pages: a payment already made never shows "Try again"; a reopened Base checkout whose payment
  settled on TRON shows the Tron receipt (USDT, TRON, its Tronscan transaction, your Tron wallet) instead of waiting
  for a Base receipt; a paid receipt says "Paid" and "Total paid". A page reloaded without a checkout link says to
  open the original link again (a started payment continues or shows its result there; nothing is paid twice).
- Tron receipt and resumed payment: the fee row reads "P2Flux fee + any network energy" (the two are not split there).
- The seller sign-in line now says what it allows: it moves no funds and approves no transfer; for 30 days it lets
  P2Flux pages act for that wallet as the seller (refunds, links and seller settings). The signed text is unchanged.
- A Base payment link opened with TronLink: reopening it with the same TronLink wallet continues the same order (a fee
  already paid is not asked again) until the order expires; another wallet gets a new order.

**Upgrade from 1.5.0:** install as usual and keep your `config.js`. Without `tron: true` the page offers no Tron
(USDC on Base only, as before). To take USDT on Tron, add your Tron wallet to `recipients` and `tron: true`, reload the page and
make one small test payment.
