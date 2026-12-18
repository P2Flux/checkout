# P2Flux self-hosted checkout

The P2Flux payment page, ready to serve from your own domain (for example `https://pay.yourcompany.com/`)
instead of `pay.p2flux.com`. It is the same page P2Flux hosts, as built files: no build step, no server
code, no database.

## What stays the same, what changes

- **Payments are unchanged.** Buyers pay from their own wallet straight to yours through the P2Flux
  contracts on Base - and, if you turn it on, in USDT on Tron (see "USDT on Tron"). P2Flux never holds
  the money, wherever the page is served from.
- **The page runs on your server.** You decide when it is updated, it is served under your domain and
  your security headers, and you can check every file against the published checksums.
- **The page refuses payments to anyone but you** - when you list your wallets in `config.js`. Then it
  refuses any payment or subscription that names another wallet, any refund sent from another wallet,
  any cancellation of a subscription to another wallet, and any contract other than the published P2Flux contracts, before the buyer is asked to sign. The
  amount the buyer reads is checked against the amount the wallet signs. These checks hold even if the
  P2Flux API were compromised; see below for what they do not cover.
- **Still provided by P2Flux:** the API that creates and confirms payments (`api.p2flux.com`, and
  `api.p2flux.com/tron` for USDT on Tron) and,
  for buyers who pay the network fee in USDC, the transaction that carries their payment.
- **Sanctions screening** happens at the P2Flux API, wherever the page runs: a wallet on the U.S. OFAC
  list (payer or receiving wallet) is refused before anything is submitted. Since 1.2.0 the page also
  asks right after the buyer connects, so the buyer sees "This wallet cannot be used with P2Flux. No
  transaction was submitted." before any wallet prompt.

## Install

1. Download `p2flux-checkout-<version>.zip` from the release and its published SHA-256.
2. Check it:
   ```sh
   sha256sum p2flux-checkout-<version>.zip      # compare with the release notes
   unzip p2flux-checkout-<version>.zip -d pay    # index.html, assets/, ... directly in pay/
   cd pay && sha256sum -c SHA256SUMS
   ```
3. Create your settings: `cp config.example.js config.js` and edit it:
   ```js
   window.__P2FLUX_CHECKOUT__ = {
     network: 'base',                 // or 'base-sepolia' for the test network
     recipients: ['0xYourWallet…'],   // optional, recommended
   }
   ```
4. Serve the folder over HTTPS with the headers in `nginx.example.conf` (any web server works; the
   headers are what matter):
   - `Content-Security-Policy` as in the example, with `connect-src` for **your** network, and
     `frame-ancestors 'none'` (it only works as a header).
   - `Cache-Control: no-store` for `index.html` and `config.js`; long caching for `assets/`.
   - Unknown paths answer **404**, never the page.
   - **No** `Cross-Origin-Opener-Policy` header: the page reports the result to your shop page
     through `window.opener`, which COOP breaks.
5. Point your integration at it (see below) and make one small test payment.

**Sub-path installs** (`https://example.com/pay/`) work; the address must end with a slash, because
the page loads its files relative to itself.

If the page shows "This checkout is not configured", `config.js` is missing, unreadable or invalid
(unknown network, a malformed wallet address, an empty `recipients` list, an invalid `brand`, `tron` set to
anything but `true` or without a Tron wallet in `recipients`, or an unknown setting).

## Branding

Show your own logo and colour instead of P2Flux's: put the logo file next to `index.html` and add a
`brand` to `config.js`:

```js
window.__P2FLUX_CHECKOUT__ = {
  network: 'base',
  recipients: ['0xYourWallet…'],
  brand: { logo: 'logo.svg', color: '#0f766e', name: 'Your Shop' },
}
```

- `logo`: a file served with the page (a path like `logo.svg` or `img/logo.png`; `.svg`, `.png`, `.webp`,
  `.jpg`; letters, digits, `-`, `_`, `.` and `/` in the name, at most 120 characters). It is shown at most
  24 pixels high and 180 wide, smaller on a narrow phone. A web address is not accepted - the page loads
  nothing from other sites.
- `color`: `#RRGGBB`. Buttons carry white text on this colour, so it must be dark enough to read
  (contrast of at least 4.5:1 against white); a light colour makes the configuration invalid.
- `name`: optional, the logo's text alternative (at most 40 characters).

The address of the page stays in the card header, and "Powered by P2Flux" appears under the card. An
invalid `brand` shows "This checkout is not configured", so a mistake is seen when you install, not by a
buyer.

## USDT on Tron

Since 1.6.0 the page can also take USDT on Tron (TRC-20). It is off until you turn it on; without it the
page takes USDC on Base only, as 1.5.0 did, whatever else your `config.js` says.

```js
window.__P2FLUX_CHECKOUT__ = {
  network: 'base',                                  // Tron mainnet; 'base-sepolia' gives Tron Nile (test)
  recipients: ['0xYourBaseWallet…', 'TYourTronWallet…'],
  tron: true,
}
```

- `tron: true` needs a wallet list with at least one Tron wallet (`T…`, written exactly - Tron addresses are
  case-sensitive). The page then pays, refunds from and creates links for **listed Tron wallets only**,
  like on Base. Without `tron: true` the page takes no Tron payment, even with a Tron wallet in the list
  (1.6.0 accepts one there; 1.5.0 refused the whole configuration).
- The Tron API is P2Flux's, at the same address as the Base API plus `/tron`; it cannot be set in
  `config.js`. Your `Content-Security-Policy` needs no change.
- Which network a buyer pays on: your order or link decides (a Tron order, a Tron link, or a Base order
  or link that also names your Tron wallet). The buyer's wallet decides on a Base-and-Tron order, link or
  subscription: only an EVM wallet pays USDC on Base, only TronLink pays USDT on Tron, and with both the page
  uses Base by default and lists TronLink among the other wallets (choosing it pays or subscribes on Tron).
  There is no network-choice screen and no coin is named before a wallet connects. A subscription stays on
  the network it was signed on; one setup or single-subscriber link makes one subscription only.
- Buyers pay one-time payments with TronLink (browser extension, or the TronLink app on a phone - the page
  opens itself in the app) or by sending the exact amount from any wallet or exchange. Subscriptions need
  TronLink. The page checks TronLink is on the right Tron network (mainnet or Nile) before anything is
  signed.
- **Costs the buyer sees:** with TronLink, the P2Flux fee (1%) and the Tron network fee are paid in TRX;
  the page shows the total in TRX before signing, including energy rented from iTRX (paid to an address
  compiled into the page) when that is cheaper than burning TRX. A buyer short of TRX is told how much to
  add; only where GasFree is offered does the page say "no TRX needed". For a subscription the page shows
  the estimated network fee per renewal next to the maximum the buyer signs.
- If the buyer has only the other network's wallet (TronLink for a Base-only order, or a Base wallet for a
  Tron-only one), the page may offer a coin change through Relay where P2Flux has it on, with every cost
  shown first.
- Refunds of a Tron payment go back in USDT on Tron, sent from your listed Tron wallet with TronLink. Before
  TronLink is asked, the page reads the original payment on TRON itself (through TronLink's node): it must have
  succeeded, in the pinned USDT, from the refund's receiver to your wallet, for at least the refund amount.
- `#/statement` and `#/fees` accept a Tron wallet too.

## Point your integration at it

Checkout links have the form `<your checkout address>/#/<pay|subscribe|cancel|refund|approve>/<token>`.

- **JavaScript SDK** (`@p2flux/sdk` 0.9+):
  `createP2Flux({ apiUrl: 'https://api.p2flux.com', checkoutUrl: 'https://pay.yourcompany.com' })`,
  then `p2flux.checkoutLink('pay', intent)`.
- **PHP SDK** (`p2flux/sdk-php` 0.9+):
  `new P2FluxClient(['apiUrl' => 'https://api.p2flux.com', 'checkoutUrl' => 'https://pay.yourcompany.com'])`,
  then `$client->checkoutLink('pay', $intent)`.
- **Laravel** (`p2flux/laravel` 0.3+): `P2FLUX_CHECKOUT_URL=https://pay.yourcompany.com`.
- **WooCommerce plugin**: the filter `p2flux_wc_checkout_url`.

## Payment links

The same page creates and serves payment links: `<your checkout>/#/new` is a form for you (a link,
its QR code and your private overview link), `#/link/<link>` is what your buyer opens, and
`#/links/<manage>` is your overview - who paid, every payment, every subscriber. Links are created
and collected by the P2Flux API (https://p2flux.com/docs/payment-links.html); with a wallet list,
this page only creates and opens links that pay your wallets.

## What the wallet list protects, and what it does not

- Payments and subscriptions: the receiving wallet must be in your list.
- Cancellations: the subscription being cancelled must be to a wallet in your list.
- Restoring a subscription's allowance (`#/approve/...`): the subscription must be to a wallet in your
  list (sessions created since checkout 1.1; older ones are refused when you have a list).
- Payment links (`#/link/...`, `#/new`): the page opens and creates only links that pay a wallet in
  your list, and holds every answer about a link to the terms written inside the link itself.
- Refunds: the wallet that sends the refund must be in your list. Where the refund goes and how much
  may be refunded: the page reads the receipt of the original payment the refund names, from the
  contracts it has pinned, and refuses a refund to anyone but that payment's payer, or above what was
  paid. Which payment is being refunded is still the P2Flux API's statement: check the payer and
  amount in your wallet against the order.
- Contracts, network and amounts: always checked, with or without a wallet list - the contracts against
  the published P2Flux contracts compiled into the page, the amount shown against the amount signed.
- USDT on Tron (`tron: true`, which needs a list): the same rules for Tron payments, subscriptions,
  cancellations, refunds, links and link overviews - only your listed Tron wallets; a refund's receiver and
  ceiling are checked against the original payment on chain, as on Base; the Tron USDT and subscription
  contracts are compiled into the page, and the buyer's TronLink must be on the matching Tron network.
- Without a wallet list, any recipient a payment names is accepted (as on pay.p2flux.com).

Not covered: the P2Flux API is still what creates payments and confirms them. A compromised API could
tell your shop that a payment arrived when it did not, so confirm high-value orders in your wallet. A
version that confirms payments without the P2Flux API is not available.

**Where the files come from:** `SHA256SUMS` proves the files match each other; the SHA-256 of the ZIP
in the release notes on GitHub is what ties them to P2Flux.

## Updates

Each release lists what changed. Install it like the first time and keep your `config.js` (releases
never contain one).

If P2Flux ever moves to new contracts, a checkout release that accepts them comes **first**, announced
in advance in its release notes, before the API switches. A page that is not updated by then refuses
payments rather than accept unknown contracts - watch the repository's releases to be told.

Payment links created with a `return_url` need checkout 1.3.0 or newer, and links that carry your
invoice number (`merchant_ref`) need 1.4.0 or newer; an older copy refuses them as invalid. Refunds
from a Safe (a support wallet within a daily limit set with Safe's AllowanceModule), the accounting
statement (`#/statement`) and the fee statement (`#/fees`) are in 1.4.0 or newer.
Payments on contracts v2 (`contract_version: 2`, the lower fees; WooCommerce plugin 1.4.0 and newer ask for it)
need 1.5.0 or newer: an older copy refuses them with "These payment details do not match this checkout".
USDT on Tron needs 1.6.0 or newer and `tron: true` in `config.js`. Updating from 1.5.0 without adding it
changes nothing for your buyers.

## Support

Self-hosting is supported as a paid service: installation help, header and server reviews, and
priority help with updates. Contact `contact@p2flux.com`. Questions about payments and the API itself
are answered as for every P2Flux user.

## Licence

You may serve this page, unmodified, to take payments through P2Flux. Fonts: Geist and Geist Mono, SIL Open
Font License 1.1 (`fonts/Geist-LICENSE-OFL.txt`).
