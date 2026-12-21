---
title: "Testnet Sandbox Anchor (ARS, PEN, COP and BOB)"
description: "A public testnet anchor to test ARS, PEN, COP and BOB on-ramps and off-ramps end to end over SEP-10 and SEP-24, plus Pollar Test mode ramps on Solana devnet and Hedera testnet."
---

Public Stellar **testnet** anchor at `https://sandbox-anchor.pollar.xyz`. It behaves like a real Latin American
fiat anchor for **ARS** (Argentina), **PEN** (Peru), **COP** (Colombia) and **BOB** (Bolivia): same SEP endpoints, fields, statuses, fees and limits. Use it
to build and test on-ramps (deposit) and off-ramps (withdrawal) end to end.

- No real money moves. No real KYC. Not affiliated with any real anchor.
- Testnet only: network passphrase `Test SDF Network ; September 2015`, Horizon `https://horizon-testnet.stellar.org`.
- Protocols: SEP-1 (stellar.toml), SEP-10 (web auth), SEP-24 (hosted interactive deposit/withdraw).
- Not supported: SEP-6, SEP-12 as an API, SEP-31, SEP-38. `account_creation` and `claimable_balances` are off.
- Source: https://github.com/pollar-xyz/pollar-sandbox-anchor (Apache-2.0). Anchor docs: https://sandbox-anchor.pollar.xyz/docs. OpenAPI: https://sandbox-anchor.pollar.xyz/openapi.yaml.

## Solana devnet ramps (Pollar Test mode)

The sandbox also buys and sells **Circle's devnet USDC on Solana** (mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`)
against **ARS, PEN, COP, BOB and USD**, paid by a simulated bank transfer. It is how a Pollar app in Test mode with Solana
gets on-ramps and off-ramps: testnet has no bridges, so the USDC is delivered and collected directly on devnet.

In Pollar:

1. In the dashboard, open the app's Ramps and turn on **Pollar Sandbox**.
2. Use the ramps API of the SDK as usual. The routes are `fiat -> USDC` on Solana (on-ramp) and `USDC -> fiat` (off-ramp),
   rail `BANK_TRANSFER`, with no KYC.
3. **On-ramp:** the order returns a `bank_transfer` action whose `link` opens the sandbox ticket. Press **Simulate transfer**
   and the USDC reaches the user's Solana wallet in a few seconds.
4. **Off-ramp:** the order asks for an account holder and a bank account number (any digits; the payout is simulated).
   The user's wallet sends the USDC with the order's memo, and the order completes when the sandbox sees it.

| | ARS | PEN | COP | BOB | USD |
| --- | --- | --- | --- | --- | --- |
| Buy, per order | 1450 to 7250 | 3.7 to 18.5 | 4000 to 20000 | 6.96 to 34.80 | 1 to 5 |
| Sell, per order | 1450 to 145000 | 3.7 to 370 | 4000 to 400000 | 6.96 to 696 | 1 to 100 |
| Fee (buy / sell) | 145 + 1% / 2% | 0.37 + 1% / 2% | 400 + 1% / 2% | 0.70 + 1% / 2% | 0.10 + 1% / 2% |

A wallet can buy up to **20 USDC a day**, across all five currencies. Sales do not count toward it.

Rates: 1 USDC = 1450 ARS = 3.7 PEN = 4000 COP = 6.96 BOB = 1 USD. Live values: `GET https://sandbox-anchor.pollar.xyz/api/ramp/v1/info`.

Magic amounts also apply, on the amount the user pays: the fiat cents of an on-ramp and the USDC cents of an off-ramp
(`.13` error, `.66` refunded, `.77` expired, `.11` too small, `.99` too large, `.55` no market). The sandbox's USDC comes
from Circle's faucet, so it is limited: when it cannot pay an on-ramp, the quote is refused with `NO_LIQUIDITY`. Try a
smaller amount or later; off-ramps keep working and refill it.

## Hedera testnet ramps (Pollar Test mode)

The sandbox also buys and sells **USDT on Hedera testnet** against **BOB and USD**, paid by a simulated bank transfer.
Tether issues no USDT on Hedera testnet, so this USDT is an HTS token the sandbox issues itself, **"Pollar Sandbox USDT"**
(symbol `USDT`, 6 decimals, no value). It is how a Pollar app in Test mode with Hedera gets on-ramps and off-ramps.

In Pollar:

1. Enable Hedera on the app (**Wallets > Settings > Enabled chains**), then open the app's Ramps and turn on
   **Pollar Sandbox**.
2. Use the ramps API of the SDK as usual. The routes are `fiat -> USDT` on Hedera (on-ramp) and `USDT -> fiat`
   (off-ramp), rail `BANK_TRANSFER`, with no KYC. The route's asset `identifier` is the token id (`0.0.N`).
3. **On-ramp:** as on Solana, the order returns a `bank_transfer` action whose `link` opens the sandbox ticket. Press
   **Simulate transfer** and the USDT reaches the user's Hedera wallet in a few seconds.
4. **Off-ramp:** the order asks for an account holder and a bank account number (any digits; the payout is simulated).
   Pollar sends the USDT from the user's wallet with the order's memo, paying the network fee itself, and the order
   completes when the sandbox sees the transfer.

| | BOB | USD |
| --- | --- | --- |
| Buy, per order | 6.96 to 69.60 | 1 to 10 |
| Sell, per order | 6.96 to 696 | 1 to 100 |
| Fee (buy / sell) | 0.70 + 1% / 2% | 0.10 + 1% / 2% |

A Hedera account can buy up to **50 USDT a day**. Sales do not count toward it. Rates: 1 USDT = 6.96 BOB = 1 USD. Magic
amounts work as on Solana (on the fiat cents of an on-ramp, the USDT cents of an off-ramp). The sandbox mints the USDT it
pays, so an on-ramp is never refused for liquidity.

Good to know:

- **The token id is not a constant.** A Hedera testnet reset wipes the sandbox's account and token, and the new token gets
  a new id. Read it from `GET https://sandbox-anchor.pollar.xyz/api/ramp/v1/info` (the `assets` entry with
  `chain: "hedera"`) instead of hardcoding it. After a reset, Pollar's operators sync the provider's corridors again;
  until then a Hedera order is refused (`TOKEN_MISMATCH`).
- **The account must be able to receive the token.** Pollar wallets can: they accept any token on arrival (unlimited
  automatic associations). An account created elsewhere must associate the token first, or the order is refused with
  `not_associated`.
- Transactions are Hedera transaction ids (`0.0.N@seconds.nanos`); the widget links them to HashScan.

## Addresses

| What | Value |
| --- | --- |
| Home domain | `sandbox-anchor.pollar.xyz` |
| stellar.toml | `https://sandbox-anchor.pollar.xyz/.well-known/stellar.toml` |
| WEB_AUTH_ENDPOINT | `https://sandbox-anchor.pollar.xyz/auth` |
| TRANSFER_SERVER_SEP0024 | `https://sandbox-anchor.pollar.xyz/transfer24` |
| SIGNING_KEY | `GBI34XHNZ3ZXQTOIPYIXPVLPY5SJGWMSSZV42J5O2AEJ23VLNCF2NMJL` |
| ARS issuer | `GCLAJ3NUQJPUIXMOP6EEQOOK556X6JUBSQEDGIYN2QD4MBEF3EVKCMDR` |
| PEN issuer | `GCCMUNJUUZSKIGVRE74GW4ITWEWZZXNMSVVDL56MJY44F4MINGDUPNKM` |
| COP issuer | `GANBN4BRF5IAQOXVAPJ2GW6ZGWMZF6NMJR3DL2SJWE4ZHTUWILWTAUPD` |
| BOB issuer | Read it from the stellar.toml (`[[CURRENCIES]]` with `code = "BOB"`) |
| USDC (Circle testnet) issuer | `GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5` |
| USDC SAC (Soroban) | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |

Asset strings: `ARS:GCLAJ3NUQJPUIXMOP6EEQOOK556X6JUBSQEDGIYN2QD4MBEF3EVKCMDR`,
`PEN:GCCMUNJUUZSKIGVRE74GW4ITWEWZZXNMSVVDL56MJY44F4MINGDUPNKM`,
`COP:GANBN4BRF5IAQOXVAPJ2GW6ZGWMZF6NMJR3DL2SJWE4ZHTUWILWTAUPD`,
`USDC:GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5`.

The withdrawal destination account is **not** a constant: always read `withdraw_anchor_account` from the transaction.
Issuers and keys can change if the operator rebootstraps the sandbox, so production code should read them from the
stellar.toml instead of hardcoding them.

### USDC and the DEX

USDC is **not** issued by the sandbox and is not in its stellar.toml. It is Circle's testnet USDC. The sandbox keeps DEX
offers between ARS, PEN, COP, BOB, XLM and USDC, so path payments such as ARS -> USDC or USDC -> COP work on testnet. Default
rates: 1 USDC = 1450 ARS = 3.7 PEN = 4000 COP = 6.96 BOB = 4 XLM, with a 1% spread. Get testnet USDC from https://faucet.sozu.capital or
https://faucet.circle.com.

## Prerequisites for a user account

1. Create a testnet account and fund it with friendbot: `https://friendbot.stellar.org?addr=G...`.
2. Add a trustline to `ARS`, `PEN`, `COP` or `BOB` (issuer above). A deposit to an account without the trustline ends in `error`
   with the message `the account has no trustline to ARS:G...`.

## Getting ARS, PEN, COP or BOB (minting)

There is no public mint endpoint, and the issuer secret is never exposed. A user account gets ARS, PEN, COP or BOB in one of
two ways:

1. **SEP-24 deposit (the on-ramp is the mint).** Run a deposit (see below), and in the hosted bank ticket press
   **"Simular transferencia recibida"**. The anchor's distribution account sends `amount_out` of the asset to the user
   account on-chain. This is the intended way to get funds, and it needs no real money. Each deposit is limited by the
   per-operation range (about 1 to 5 USD: ARS 1450 to 7250, PEN 3.7 to 18.5, COP 4000 to 20000, BOB 6.96 to 34.80) and by the daily
   deposit cap per account (about 20 USD: ARS 29000, PEN 74, COP 80000, BOB 139.20).
   Example: deposit `5000` ARS -> fee `145 + 1%` = `195.00` -> the account receives `4805.00` ARS.
2. **Buy on the testnet DEX.** The sandbox keeps offers against XLM and USDC, so a friendbot-funded account can swap
   XLM (or testnet USDC) into ARS/PEN/COP/BOB with a path payment to itself:

```ts
// Needs the ARS trustline first. Spends at most 10 XLM and receives exactly 1000 ARS.
Operation.pathPaymentStrictReceive({
  sendAsset: Asset.native(),
  sendMax: '10',
  destination: user.publicKey(),
  destAsset: new Asset('ARS', 'GCLAJ3NUQJPUIXMOP6EEQOOK556X6JUBSQEDGIYN2QD4MBEF3EVKCMDR'),
  destAmount: '1000',
  path: [],
});
```

   Check the price and depth first with Horizon `GET /paths/strict-receive` or `GET /order_book`. Depth is limited:
   every offer that sells the sandbox's USDC is capped at 20 USDC, so swaps into USDC are small by design.

Operators of the sandbox (not integrators) can issue new supply to a liquidity wallet with
`pnpm cli mint <liquidityAccountId> <ARS|PEN|COP|BOB> <amount>`. This pays from the issuer to that liquidity wallet only, and it
is used to keep the DEX offers funded.

## Flow overview

1. SEP-1: read the stellar.toml.
2. SEP-10: get a JWT for the user account.
3. SEP-24: `POST .../deposit/interactive` or `.../withdraw/interactive`, open the returned `url` for the user.
4. Poll `GET /transfer24/transaction?id=...` until the status is terminal.
5. Withdrawal only: once `withdraw_anchor_account` appears, send exactly `amount_in` of the asset to it with the
   `withdraw_memo` as a **hash** memo.

## SEP-10 authentication

```
GET  /auth?account=G...[&memo=<id>][&home_domain=sandbox-anchor.pollar.xyz][&client_domain=...]
  -> { "transaction": "<challenge XDR>", "network_passphrase": "Test SDF Network ; September 2015" }

POST /auth   { "transaction": "<signed challenge XDR>" }   (application/json)
  -> { "token": "<JWT>" }
```

- Challenge valid 15 minutes. JWT valid 24 hours (HS256, `iss` = `https://sandbox-anchor.pollar.xyz/auth`).
- `home_domain`, if sent, must be `sandbox-anchor.pollar.xyz`.
- `memo` must be an **ID** memo (unsigned 64-bit integer). With a memo, `sub` is `G...:memo` and every transaction is
  scoped to that memo (shared/custodial accounts).
- Existing accounts are verified against their signers and medium threshold (multisig works). An account that does not
  exist yet signs with its master key.
- `client_domain` is accepted but not attested: the JWT never carries it.
- Send the token as `Authorization: Bearer <JWT>` on every `/transfer24` call except `/info`. Missing or invalid
  token -> `403`.

## SEP-24 endpoints

Base: `https://sandbox-anchor.pollar.xyz/transfer24`. CORS is open (OPTIONS preflight supported).

### GET /info (no auth)

```json
{
  "deposit": {
    "ARS": { "enabled": true, "min_amount": 1450, "max_amount": 7250, "fee_fixed": 145, "fee_percent": 1 },
    "PEN": { "enabled": true, "min_amount": 3.7, "max_amount": 18.5, "fee_fixed": 0.37, "fee_percent": 1 },
    "COP": { "enabled": true, "min_amount": 4000, "max_amount": 20000, "fee_fixed": 400, "fee_percent": 1 },
    "BOB": { "enabled": true, "min_amount": 6.96, "max_amount": 34.8, "fee_fixed": 0.7, "fee_percent": 1 }
  },
  "withdraw": {
    "ARS": { "enabled": true, "min_amount": 1450, "max_amount": 145000, "fee_fixed": 145, "fee_percent": 2 },
    "PEN": { "enabled": true, "min_amount": 3.7, "max_amount": 370, "fee_fixed": 0.37, "fee_percent": 2 },
    "COP": { "enabled": true, "min_amount": 4000, "max_amount": 400000, "fee_fixed": 400, "fee_percent": 2 },
    "BOB": { "enabled": true, "min_amount": 6.96, "max_amount": 696, "fee_fixed": 0.7, "fee_percent": 2 }
  },
  "fee": { "enabled": true, "authentication_required": true },
  "transactions": { "enabled": true, "authentication_required": true },
  "transaction": { "enabled": true, "authentication_required": true },
  "features": { "account_creation": false, "claimable_balances": false }
}
```

The operator can change these values; `/info` is always the live source.

### POST /transactions/deposit/interactive and /transactions/withdraw/interactive

Body (JSON or form):

| Field | Required | Notes |
| --- | --- | --- |
| `asset_code` | yes | `ARS`, `PEN`, `COP` or `BOB` |
| `asset_issuer` | no | If sent, must match the sandbox issuer |
| `account` | no | Defaults to the JWT account; must equal it (else `403`) |
| `amount` | no | Prefills the form; up to 2 decimals |
| `memo`, `memo_type` | no | Deposit only. Memo the anchor attaches to the on-chain payment: `text` (default), `id` or `hash` (hex or base64). Without it, a SEP-10 ID memo is used |
| `lang` | no | Stored; the hosted UI is in Spanish |

Response:

```json
{ "type": "interactive_customer_info_needed", "url": "https://sandbox-anchor.pollar.xyz/interactive/<id>?token=...", "id": "<uuid>" }
```

The `url` token expires in **15 minutes**; open it right away (popup or new tab). The hosted page does not send
`postMessage` or callbacks: poll the transaction.

### GET /transaction

`?id=<uuid>` or `?stellar_transaction_id=<hash>` or `?external_transaction_id=<id>`. Only returns transactions owned by
the JWT account (and memo). `404` if not found.

### GET /transactions

`?asset_code=ARS|PEN|COP|BOB` (required), `kind=deposit|withdrawal`, `limit` (max 200), `no_older_than` (ISO 8601),
`paging_id` (a transaction id; returns older ones). Newest first.

### GET /fee

SEP-24 fee endpoint, requires the JWT. Fee formula: `fee = fee_fixed + amount_in * fee_percent / 100`, rounded to 2
decimals; `amount_out = amount_in - fee`.

## Transaction object

Amounts are strings with 2 decimals. Null fields are omitted.

| Field | Notes |
| --- | --- |
| `id`, `kind` (`deposit`/`withdrawal`), `status`, `status_eta`, `more_info_url` | |
| `amount_in`, `amount_fee`, `amount_out` | Set when the user submits the amount in the hosted form |
| `started_at`, `completed_at` | |
| `stellar_transaction_id` | Deposit: anchor payment hash. Withdrawal: the user's payment hash |
| `external_transaction_id` | Simulated bank transfer id (`DEP-...` / `WDR-...`) |
| `from`, `to`, `message`, `refunded`, `refunds` | |
| `withdraw_anchor_account`, `withdraw_memo`, `withdraw_memo_type` (`hash`) | Withdrawal only, present after the form is submitted. Memo is 32 bytes, base64 |
| `external_extra`, `external_extra_text` | Deposit only: the fake bank ticket (`CBU` for ARS, `CCI` for PEN, account number for COP and BOB, alias, holder, bank, REF) |

## Statuses

```
deposit:    incomplete -> pending_user_transfer_start -> pending_anchor -> completed
withdrawal: incomplete -> pending_user_transfer_start -> pending_anchor -> completed
```

Terminal: `completed`, `error`, `refunded`, `expired`, `too_small`, `too_large`, `no_market`. Any non-terminal status
can end in a failure status.

- `incomplete`: created, user has not finished the hosted form.
- `pending_user_transfer_start`: deposit -> bank ticket shown, waiting for the (simulated) bank transfer. Withdrawal ->
  waiting for the user's Stellar payment.
- `pending_anchor`: anchor is paying out (on-chain for deposits, simulated bank payout for withdrawals).
- Transactions waiting on the user expire after **60 minutes** (default) -> `expired`.

## Hosted interactive flow

Steps (Spanish UI):

1. **KYC**, once per account: a form prefilled with fake but stable data (first_name, last_name, email, id_type
   `DNI`/`CE`/`CC`, id_country_code `AR`/`PE`/`CO`, id_number 6-12 digits). The user confirms and it is approved immediately.
2. **Deposit**: payment method -> amount -> confirm. The page shows a bank ticket with a fake account. Press
   **"Simular transferencia recibida"** and the anchor sends `amount_out` of the asset on-chain to the user account
   (with the memo, if any) -> `completed`.
3. **Withdrawal**: amount -> destination (holder + `CBU` of 22 digits for ARS, `CCI` of 20 digits for PEN, an account
   number of 10 to 16 digits for COP, 8 to 15 for BOB) -> confirm.
   The transaction moves to `pending_user_transfer_start` and shows `withdraw_anchor_account` + `withdraw_memo`.

### Paying a withdrawal

Build a Stellar payment from the user account:

- destination: `withdraw_anchor_account`
- asset: the same ARS/PEN/COP/BOB asset (code **and** issuer)
- amount: at least `amount_in`
- memo: `Memo.hash(Buffer.from(withdraw_memo, 'base64'))`

A watcher on Horizon matches the payment by memo. Wrong asset or less than `amount_in` -> `error`. Otherwise it goes to
`pending_anchor` and then `completed` with a simulated bank payout id. A payment without the hash memo is not matched.
A withdrawal paid after it expired is not refunded.

## Magic amounts

The cents of the amount entered in the hosted form force an outcome, for any asset and any amount inside its limits.
Any other cents complete normally.

| Ends in | Examples | Final status |
| --- | --- | --- |
| `.13` | `2000.13` ARS, `5.13` PEN, `5000.13` COP, `20.13` BOB | `error` |
| `.66` | `2000.66` ARS, `5.66` PEN, `5000.66` COP, `20.66` BOB | `refunded` (with a `refunds` object) |
| `.77` | `2000.77` ARS, `5.77` PEN, `5000.77` COP, `20.77` BOB | `expired` |
| `.11` | `2000.11` ARS, `5.11` PEN, `5000.11` COP, `20.11` BOB | `too_small` |
| `.99` | `2000.99` ARS, `5.99` PEN, `5000.99` COP, `20.99` BOB | `too_large` |
| `.55` | `2000.55` ARS, `5.55` PEN, `5000.55` COP, `20.55` BOB | `no_market` |

Deposits apply the outcome when the transfer is marked received; withdrawals when the user's payment arrives.

## Limits

- Deposits, about 1 to 5 USD per operation: ARS 1450 to 7250, PEN 3.7 to 18.5, COP 4000 to 20000, BOB 6.96 to
  34.80.
- Withdrawals, about 1 to 100 USD per operation: ARS 1450 to 145000, PEN 3.7 to 370, COP 4000 to 400000, BOB 6.96 to 696.
- Live values are in `/info`. Out of range -> form error.
- Daily deposit cap per account and asset (UTC day), about 20 USD: ARS 29000, PEN 74, COP 80000, BOB 139.20. Withdrawals do
  not count.
- Rate limits: per IP burst 120 then 2 req/s; per account burst 60 then 1 req/s. Over the limit -> `429` with
  `Retry-After`. Poll `/transaction` every 5 seconds or slower.

## Error format

Every error body is `{ "error": "<message>" }`. `400` invalid input, `403` auth, `404` not found, `429` rate limit.

## Minimal client example (TypeScript, @stellar/stellar-sdk)

```ts
import { Asset, Horizon, Keypair, Memo, Networks, Operation, TransactionBuilder, WebAuth } from '@stellar/stellar-sdk';

const ANCHOR = 'https://sandbox-anchor.pollar.xyz';
const horizon = new Horizon.Server('https://horizon-testnet.stellar.org');
const user = Keypair.fromSecret(process.env.USER_SECRET!);

// SEP-10
const { transaction } = await (await fetch(`${ANCHOR}/auth?account=${user.publicKey()}`)).json();
const challenge = TransactionBuilder.fromXDR(transaction, Networks.TESTNET);
challenge.sign(user);
const { token } = await (
  await fetch(`${ANCHOR}/auth`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ transaction: challenge.toXDR() }),
  })
).json();
const auth = { authorization: `Bearer ${token}`, 'content-type': 'application/json' };

// SEP-24 withdrawal
const { url, id } = await (
  await fetch(`${ANCHOR}/transfer24/transactions/withdraw/interactive`, {
    method: 'POST',
    headers: auth,
    body: JSON.stringify({ asset_code: 'ARS', amount: '3000' }),
  })
).json();
console.log('Open in a browser:', url);

// Poll until the anchor publishes where to pay
let tx;
do {
  await new Promise((r) => setTimeout(r, 5000));
  tx = (await (await fetch(`${ANCHOR}/transfer24/transaction?id=${id}`, { headers: auth })).json()).transaction;
} while (tx.status === 'incomplete');

if (tx.status === 'pending_user_transfer_start') {
  const account = await horizon.loadAccount(user.publicKey());
  const pay = new TransactionBuilder(account, { fee: '1000', networkPassphrase: Networks.TESTNET })
    .addOperation(
      Operation.payment({
        destination: tx.withdraw_anchor_account,
        asset: new Asset('ARS', 'GCLAJ3NUQJPUIXMOP6EEQOOK556X6JUBSQEDGIYN2QD4MBEF3EVKCMDR'),
        amount: tx.amount_in,
      }),
    )
    .addMemo(Memo.hash(Buffer.from(tx.withdraw_memo, 'base64')))
    .setTimeout(60)
    .build();
  pay.sign(user);
  await horizon.submitTransaction(pay);
}
// Keep polling until status is terminal.
```

## Testing with a ready-made wallet

`https://demo-wallet.stellar.org`: create a testnet account, add the asset with home domain
`sandbox-anchor.pollar.xyz`, then run SEP-24 deposit or withdrawal.

## Common pitfalls

- Deposit ends in `error` "no trustline": add the ARS/PEN/COP/BOB trustline before depositing.
- Withdrawal stuck in `pending_user_transfer_start`: the payment had no hash memo, a text memo, or went to a hardcoded
  address instead of `withdraw_anchor_account`.
- Interactive page says expired: the `url` token lives 15 minutes; start a new transaction.
- `403` on `/transfer24/*`: missing `Bearer` token, expired JWT (24 h), or `account` different from the JWT account.
- SEP-10 `memo` must be numeric (ID memo); text memos are rejected.
- Amounts accept at most 2 decimals.
