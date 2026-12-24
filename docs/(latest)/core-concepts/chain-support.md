---
title: "Chain Support"
---

Pollar is multichain. An app enables the chains it wants under **Wallets > Settings > Enabled chains** ([Wallets > Settings](https://docs.pollar.xyz/docs/operator-guide/wallets/settings)), and every user gets **one wallet per enabled chain** from the same login. This page is the single place that says what works where.

**Solana is fully supported** for the product's core: sign-in, Pollar-managed, co-signed and self-custody wallets, SOL and SPL token balances, sponsored transfers, history and, on Live, swaps through Jupiter and Titan. Stellar additionally carries earn, token distribution and the Soroban policies. Polygon has wallets, balances, token sends and ramps. Ramps reach Solana through a Circle CCTP bridge leg. **Hedera** is available on Test mode only, with Pollar-managed wallets, HBAR and HTS token balances, sponsored transfers and the Pollar Sandbox ramps (see [Hedera](#hedera-test-mode)).

---

## Feature matrix

Legend: **Yes** = works today on that chain. **n/a** = the chain has no such concept. **No** = not available on that chain.

### Sign-in and wallets

| Feature | Stellar | Solana | Polygon | Where |
|---|:---:|:---:|:---:|---|
| Social / email login creates a wallet (Pollar-managed in Test mode, co-signed or self-custody on Live) | Yes | Yes | Yes | `@pollar/core` `login()`; one wallet per chain in `getWallets()` |
| Sign in with the user's own wallet | Yes (SEP-10: Freighter, Albedo, Stellar Wallets Kit) | Yes (Sign In With Solana: Phantom, Solflare, Backpack) | No | [Wallet Adapters](https://docs.pollar.xyz/docs/sdk-reference/wallet-adapters) |
| Passkey smart wallets (C-address) | Yes | n/a | n/a | [Smart Wallets](https://docs.pollar.xyz/docs/smart-wallets/overview) |
| Co-signed 2-of-2 or self-custody 1-of-1 wallets (Live) | Yes | Yes | Yes | [Co-signed and Self-custody Wallets](https://docs.pollar.xyz/docs/core-concepts/co-signed-wallets) |
| Wallet recovery (passkey, email code, another device) | Yes | Yes | Yes | same; one co-signed or self-custody wallet holds every chain |
| Wallet creation timing (at login / on demand / never) | Yes | Yes | Yes | [Wallets > Settings](https://docs.pollar.xyz/docs/operator-guide/wallets/settings) |
| Wallet-less sessions (authentication only) | Yes | Yes | Yes | [Wallet Creation](https://docs.pollar.xyz/docs/core-concepts/wallet-creation) |
| Starting balance for new wallets | Yes (XLM, Immediate / Deferred) | Yes (SOL above the rent-exempt floor) | Yes (POL, from the Polygon GAS wallet) | [Starting balance](https://docs.pollar.xyz/docs/operator-guide/wallets/account-funding) |

### Balances and tokens

| Feature | Stellar | Solana | Polygon | Where |
|---|:---:|:---:|:---:|---|
| Native balance | XLM | SOL | POL | `refreshBalance()`, `<WalletBalanceModal>` |
| Token balances | Stellar assets | SPL tokens | ERC-20 | same |
| Per-app token catalog | Yes (code + issuer) | Yes (SPL mint) | Yes (contract) | [Tokens](https://docs.pollar.xyz/docs/operator-guide/wallets/tokens-trustlines) |
| Holding a token needs an on-chain entry | Trustline (0.5 XLM reserve, sponsored) | Associated token account, created by Pollar when the user receives the token | n/a | [Tokens](https://docs.pollar.xyz/docs/operator-guide/wallets/tokens-trustlines) |
| Testnet faucet hints in the balance modal | Friendbot | Devnet SOL + Circle USDC faucet | Amoy | `<WalletBalanceModal>` |

### Payments

| Feature | Stellar | Solana | Polygon | Where |
|---|:---:|:---:|:---:|---|
| `sendPayment()` from a managed wallet | Yes | Yes (SOL and SPL, one server call) | Yes | [`@pollar/core`](https://docs.pollar.xyz/docs/sdk-reference/pollar-core) |
| `sendPayment()` from the user's own wallet | Yes | Yes (build, sign in the wallet, submit) | No | same |
| Fee sponsorship on transfers | Fee bump, GAS wallet | GAS wallet is the fee payer | No (user pays POL) | [Sponsored fees](https://docs.pollar.xyz/docs/operator-guide/wallets/sponsorship) |
| Recipient's token account created by the app | n/a (trustline) | Yes, idempotent, rent paid by the app | n/a | automatic |
| `<SendModal>` / `<ReceiveModal>` | Yes | Yes | Yes | [Payments UI](https://docs.pollar.xyz/docs/guides/payments-ui) |
| Memo | Yes | n/a | n/a | `<SendModal>` |
| Low-level `buildTx` / `signTx` / `submitTx` (XDR) | Yes | n/a (use `sendPayment`) | n/a | [`@pollar/core`](https://docs.pollar.xyz/docs/sdk-reference/pollar-core) |
| Transaction history, per-chain explorer links | Yes (stellar.expert) | Yes (explorer.solana.com) | Yes (polygonscan) | [Transaction History](https://docs.pollar.xyz/docs/core-concepts/transaction-history) |
| Monitoring > Transactions in the dashboard | Yes | Yes (fee in lamports) | Yes | [Transactions](https://docs.pollar.xyz/docs/operator-guide/monitor/transactions) |

### Fiat, cards and compliance

| Feature | Stellar | Solana | Polygon | Where |
|---|:---:|:---:|:---:|---|
| On/off-ramps | Yes (including SEP-24 anchors) | Yes (through a Circle CCTP bridge leg; on Test mode, the Pollar Sandbox pays and collects devnet USDC directly) | Yes (Uniswap V3 swap legs) | [Ramps](https://docs.pollar.xyz/docs/core-concepts/ramps) |
| KYC and requirement steps | Yes | Yes | Yes | chain-agnostic |
| Cards: holder, KYC, issue, reveal | Yes | Yes | Yes | chain-agnostic |
| Cards: fund the card from the wallet | Yes (through a Circle CCTP bridge) | Yes (straight to the provider's Solana address) | No | [Cards guide](https://docs.pollar.xyz/docs/guides/cards-guide) |
| Outbound webhooks for on-chain events | `upcoming` | `upcoming` | `upcoming` | [Webhooks](https://docs.pollar.xyz/docs/sdk-reference/webhooks) |

### On-chain DeFi and policies

| Feature | Stellar | Solana | Polygon | Where |
|---|:---:|:---:|:---:|---|
| Swap | Yes (SDEX, Soroswap, Aquarius) | Yes, Live only (Jupiter, Titan) | No | [Swap](https://docs.pollar.xyz/docs/operator-guide/wallets/swap) |
| Move USDC between the user's wallets (Circle CCTP, every direction) | Yes, Live and Test mode (testnet) | Yes, Live and Test mode (devnet) | Yes, Live and Test mode (Amoy) | [Bridge guide](https://docs.pollar.xyz/docs/guides/bridge-guide) |
| Earn (DeFindex, Blend) | Yes | No | No | [Savings](https://docs.pollar.xyz/docs/operator-guide/wallets/earn) |
| Token distribution (claimable rules) | Yes | No | No | [Token distribution](https://docs.pollar.xyz/docs/operator-guide/wallets/token-distribution) |
| Transaction policy (account merge, max fee) | Yes | n/a | n/a | [Transaction rules](https://docs.pollar.xyz/docs/operator-guide/wallets/transaction-policy) |
| Soroban auth policy | Yes | n/a | n/a | [Signing rules](https://docs.pollar.xyz/docs/operator-guide/wallets/auth-policy) |
| Contract-call sponsorship rules | Yes | n/a | n/a | [Sponsored fees](https://docs.pollar.xyz/docs/operator-guide/wallets/sponsorship) |

---

## Hedera (Test mode)

Hedera runs on Test mode only (Hedera testnet); a Live app cannot enable it yet. What works today:

| Feature | Hedera | Where |
|---|:---:|---|
| Social / email login creates a wallet | Yes, Pollar-managed only (no co-signed or self-custody wallets, no own-wallet sign-in) | `@pollar/core` `login()`; the wallet is in `getWallets()` with `chain: 'HEDERA'` |
| Wallet address | The account id, `0.0.N`. EVM wallets (MetaMask) send to its EVM address instead: `hederaEvmAddress()`, also shown in `<ReceiveModal>` | `getWallets()` |
| Native balance | HBAR (8 decimals) | `refreshBalance()`, `<WalletBalanceModal>` |
| Token balances and per-app token catalog | HTS tokens, by token id (`0.0.N`) | [Tokens](https://docs.pollar.xyz/docs/operator-guide/wallets/tokens-trustlines) |
| Holding a token needs an on-chain entry | n/a: accounts accept any token | automatic |
| Starting balance | n/a: Pollar creates the account and pays its fees | automatic |
| `sendPayment()` from a managed wallet | Yes (HBAR and HTS, integer base units) | `sendPayment({ chain: 'HEDERA', destination, amount, mint? })` |
| Fee sponsorship on transfers | Yes, always: Pollar's Hedera account pays every fee | automatic |
| `<SendModal>` / `<ReceiveModal>`, history with explorer links | Yes (HashScan) | [Payments UI](https://docs.pollar.xyz/docs/guides/payments-ui) |
| Calling smart contracts | No, planned | |
| On/off-ramps | Yes, the Pollar Sandbox only: BOB and USD against the sandbox's own testnet USDT (an HTS token), by a simulated bank transfer | [Testnet Sandbox Anchor](https://docs.pollar.xyz/docs/guides/sandbox-anchor#hedera-testnet-ramps-pollar-test-mode) |
| Cards funding, swaps, bridge, earn, distribution | No | |

Enable it under **Wallets > Settings > Enabled chains** like any other chain. A testnet USDC is `0.0.429274`.

Sending from MetaMask: add Hedera testnet (chain id 296, RPC `https://testnet.hashio.io/api`) and send to the wallet's EVM address, not to `0.0.N`; the funds reach the same account. Update `@pollar/*` to the release with Hedera: an older SDK cannot sign in a user of an app that enables Hedera.

---

## Solana in detail

A Solana-enabled app gets the whole wallet lifecycle without any Solana-specific code in the client:

- **Login.** Email, Google or GitHub gives the user a Pollar-managed Solana wallet at sign-in, with no seed phrase. A user who already has Phantom, Solflare or Backpack signs in with **Sign In With Solana** through `@pollar/solana-wallet-standard-adapter`, the Solana counterpart of the Stellar Wallets Kit adapter.
- **Custody.** In Test mode, managed keys live in Pollar's Solana wallet service, encrypted at rest. On Live, the Solana account lives in the user's co-signed or self-custody wallet, **co-signed** (a 2-of-2 vote between the user's device and Pollar) or **self-custody**, and the device verifies the serialized transaction (including a Solana CCTP burn) before it signs. A custodial Solana wallet that moves to a co-signed or self-custody wallet gets a new address, and its funds move with it.
- **Funding.** Solana has no sponsored reserve, so the app's **Solana GAS wallet** (or Pollar's pool, on an [app on credits](https://docs.pollar.xyz/docs/core-concepts/credits)) sends each new wallet its starting SOL (0, or at least the platform floor that keeps the account above the rent-exempt minimum) and tops it up whenever it falls below the floor.
- **Payments.** `sendPayment({ chain: 'SOLANA', destination, amount, mint? })` sends SOL or any SPL token. Amounts are integer base units (lamports, or the mint's smallest unit). When the token is marked **sponsor transfers**, the GAS wallet is the fee payer and the recipient's associated token account is created in the same transaction.
- **History.** Every Solana transaction lands in the same history as Stellar ones, with its own reconcile job and explorer link; the dashboard's Monitoring shows the fee in lamports.
- **Swap.** On a live app, `getSolanaSwapQuote` prices a swap on Jupiter and Titan and `swapSolana` runs the picked route; the swap modal offers Solana next to Stellar. A co-signed or self-custody wallet approves the swap on the device, an external wallet signs it in the connected wallet, and Pollar refuses any route whose simulation pays the user less than its minimum. Neither aggregator has devnet liquidity, so a Test mode app has no Solana swap.
- **Ramps.** No ramp provider settles natively on Solana. A route reaches a Solana wallet by adding a Circle CCTP bridge leg to a provider that settles USDC on Stellar or Polygon, so the user receives USDC on Solana. See [Ramps](https://docs.pollar.xyz/docs/core-concepts/ramps). On Test mode there are no bridges: the Pollar Sandbox provider buys and sells Circle's devnet USDC on Solana against ARS, PEN, COP and USD with a simulated bank transfer, see [Testnet Sandbox Anchor](https://docs.pollar.xyz/docs/guides/sandbox-anchor#solana-devnet-ramps-pollar-test-mode).
- **Networks.** A Test mode app uses **devnet**; a live app uses **mainnet-beta**. The cluster follows the app's environment, never a request parameter.

Two Solana facts the client has to respect:

1. **Sending an SPL token the sender does not hold yet** fails with `TX_NO_TRUSTLINE`, the same code Stellar uses for a missing trustline. The sender must have received the token first.
2. **Sign In With Solana uses the wallet's native `solana:signIn` feature when it has one** (Phantom, Solflare and Backpack do). A wallet without it signs the same sign-in message through `signMessage`.

---

## Stellar-only features, and why

| Feature | Reason |
|---|---|
| Earn | The providers (DeFindex, Blend) are Soroban protocols. The modal hides itself on a Solana-only app. |
| Trustlines, account merge, Soroban auth entries | Stellar protocol concepts with no Solana equivalent. |
| Passkey smart wallets | Built on Stellar C-addresses. |

---

## Packages

| Package | Stellar | Solana | Polygon |
|---|:---:|:---:|:---:|
| `@pollar/core` | Yes | Yes | Yes |
| `@pollar/react` | Yes | Yes | Yes |
| `@pollar/react-native` | Yes | Yes (`sendPayment`, balances; no external-wallet adapter) | Yes |
| `@pollar/solana-wallet-standard-adapter` | - | Yes (web) | - |
| `@pollar/stellar-wallets-kit-adapter` | Yes | - | - |

---

## Related

- [Wallets > Settings](https://docs.pollar.xyz/docs/operator-guide/wallets/settings): enable chains, custody and signature confirmation
- [Sponsored fees](https://docs.pollar.xyz/docs/operator-guide/wallets/sponsorship): who pays the fee on each chain
- [Co-signed and Self-custody Wallets](https://docs.pollar.xyz/docs/core-concepts/co-signed-wallets): co-signed and self-custody wallets on Stellar, Solana and Polygon
- [Wallet Adapters](https://docs.pollar.xyz/docs/sdk-reference/wallet-adapters): Stellar Wallets Kit and Solana Wallet Standard adapters
