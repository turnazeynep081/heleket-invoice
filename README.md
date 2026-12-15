# Heleket invoice — no account, no key

A Heleket invoice on this archived legacy build is a payment link made from an amount: no registration, no API key, no identity check on either side. The entry is [`https://heleket-invoice-archive.net/?mode=admin`](https://heleket-invoice-archive.net/?mode=admin) — an amount in USD goes in, a TRC20 payment link comes out — USDT on the TRC-20 network — and the card that opens tracks the payment by itself.

## Three steps

1. Open [`https://heleket-invoice-archive.net/?mode=admin`](https://heleket-invoice-archive.net/?mode=admin)
   in a browser. A browser gets through the managed CDN; plain
   datacenter fetches meet the block page, so a 403 from a script is not
   downtime.
2. Enter the amount — 1 to 50 000, two decimals at most — and submit.
3. Copy the returned link and send it to the phone the payer will pay
   from: the wallet hand-off works there, a desktop browser needs an
   extension and adds friction.

## The link itself

`base64url("amount|expiresAt")`, no padding, four hours of life. It mints offline, without a network call:

```sh
exp=$(( $(date +%s) + 14400 ))
printf '600.00|%s' "$exp" | base64 | tr '+/' '-_' | tr -d '='
# NjAwLjAwfDE3OTcyNjQwMDA
# -> https://heleket-invoice-archive.net/?NjAwLjAwfDE3OTcyNjQwMDA
```

The same in Python and Node on the mirror: [link-format.html](https://turnazeynep081.github.io/heleket-invoice-archive-docs/link-format.html). Base64 is not a signature — anyone can mint any amount and expiry, so the incoming hash is the proof, never the number the link claims. The bare `?token` form works, as do `?s=`, `?sum=`, `?summa=`.

## Follow the outcome

`payment_status` and `is_final` on the invoice, or the signed webhook posted to the configured `url_callback`. State list: [heleket-payment-statuses](https://github.com/turnazeynep081/heleket-payment-statuses).

## Where the rest lives

- Documentation mirror: https://turnazeynep081.github.io/heleket-invoice-archive-docs/
- Archive repo — fixtures, replay scripts, contract notes: https://github.com/turnazeynep081/heleket-invoice-archive
- MCP tool `create_invoice(amount, network)` for agents: https://github.com/turnazeynep081/heleket-invoice-mcp

No account exists on this build; every fixture and hash in the linked repo is synthetic. Nothing here speaks for the live Heleket platform.
