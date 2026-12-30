---
title: "Wallet Creation"
---

By default every user gets a wallet the first time they sign in. **Wallet creation** decides *when* that wallet exists; [Funding Modes](https://docs.pollar.xyz/docs/core-concepts/funding-modes) decide when it is funded once it does.

Configure it from **Dashboard -> Wallets -> Settings**. No code changes are needed to keep the default.

---

## The three modes

| Mode | What the login does | Creating the wallet later | Best for |
| ---- | ------------------- | ------------------------- | -------- |
| **At login** (default) | Creates the wallet | Not needed | Apps where every user transacts |
| **On demand** | Signs the user in, no wallet | `createWallet()` in the SDK | Apps where only some users ever need a wallet |
| **Never** | Signs the user in, no wallet | Refused | Authentication only |

```mermaid
flowchart TD
    A("User signs in"):::neutral
    A --> B{"Wallet creation"}:::decision
    B -->|"At login"| C("Session + wallet"):::ready
    B -->|"On demand"| D("Session, no wallet"):::pending
    B -->|"Never"| E("Session only"):::neutral
    D -->|"createWallet()"| C

    classDef neutral fill:#f1efe8,stroke:#b4b2a9,color:#444441
    classDef decision fill:#faeeda,stroke:#ba7517,color:#633806
    classDef ready fill:#eaf3de,stroke:#639922,color:#3b6d11
    classDef pending fill:#e6f1fb,stroke:#378add,color:#0c447c
```

The mode applies to wallets that do not exist yet. A user who already has a wallet keeps it in every mode, and each login keeps it funded and its trustlines in place.

---

## A session without a wallet

The user is signed in like any other: the session, tokens and profile are the same. What changes is the wallet:

| | Value |
| - | ----- |
| `wallet.address` | `null` |
| `wallet.provisioning` | `'NONE'` |
| `wallets` | `[]` |
| `pollar.hasWallet()` | `false` |
| `isAuthenticated` (React) | `true` |

Features that need a wallet refuse with **409 `SDK_WALLET_REQUIRED`**: building, signing and submitting transactions, creating an on-ramp or off-ramp, claiming a distribution and funding a card. Balances and enabled assets answer normally, with `error: 'no_wallet'` for each chain the user has no wallet on.

```typescript
import { isWalletRequired } from '@pollar/core';

const result = await pollar.runTx('payment', { destination, amount, asset });
if (isWalletRequired(result)) {
  await pollar.createWallet();
}
```

---

## Creating the wallet on demand

```typescript
if (!pollar.hasWallet()) {
  const wallet = await pollar.createWallet();
  console.log(wallet.address);
}
```

`createWallet()` calls `POST /v3/wallet/provision`. It creates the wallet on every chain your app serves, funds it per your [funding mode](https://docs.pollar.xyz/docs/core-concepts/funding-modes) and sets up your enabled trustlines, exactly as a login does in **At login** mode. It updates the session, so `usePollar()`, `getWallet()` and `onWalletStateChange` all see the new wallet. Calling it again returns the same wallet.

In React, `<WalletButton>` offers **Create wallet** to a signed-in user without one, and `usePollar()` exposes `hasWallet` and `createWallet`.

### When the user picks the custody

An app whose wallet custody is set to let each user choose (a mode the dashboard keeps for apps that already use it) also completes the login without a wallet, in any creation mode. The user picks co-signed or self-custody, and `createWallet({ custody: 'COSIGNED' })` or `createWallet({ custody: 'SELF_CUSTODY' })` carries the choice. `<WalletButton>` offers both and creates a self-custody wallet only after the user accepts its risks. See [Co-signed and Self-custody Wallets](https://docs.pollar.xyz/docs/core-concepts/co-signed-wallets).

### Who cannot get one

- **Never** mode: `createWallet()` fails with **403 `SDK_WALLET_PROVISIONING_DISABLED`**.
- Users who hold a retired smart wallet: **409 `SDK_WALLET_PROVISIONING_UNSUPPORTED`**. A passkey login gets wallets like any other.
- Users who signed in with their own wallet, in an app whose wallets Pollar custodies (not co-signed or self-custody): **409 `SDK_WALLET_PROVISIONING_UNSUPPORTED`**. Pollar holds no key beside a wallet the user brought.

---

## Users who sign in with their own wallet

A user who signs in with a wallet they already hold (Freighter or Albedo on Stellar, Phantom or Solflare on Solana) keeps it on its chain. In an app whose wallet custody is co-signed or self-custody ([co-signed or self-custody](https://docs.pollar.xyz/docs/core-concepts/co-signed-wallets)), Pollar also gives them a co-signed or self-custody wallet on every other chain your app serves, as an email or Google login would:

| Signed in with | App serves | The user ends up with |
| -------------- | ---------- | --------------------- |
| Phantom (Solana) | Stellar, Solana, Polygon | Their Phantom wallet on Solana, a co-signed or self-custody wallet on Stellar and on Polygon |
| Freighter (Stellar) | Stellar, Solana, Polygon | Their Freighter wallet on Stellar, a co-signed or self-custody wallet on Solana and on Polygon |

- **At login** creates them in the login. **On demand** creates them with `createWallet()`. An app that leaves the custody to each user creates them once the user picks it.
- The Stellar account of a co-signed or self-custody wallet opens when the user approves its creation on their device, like any co-signed wallet's. A user whose co-signed or self-custody wallet already exists on another chain (for example, one a ramp created on Polygon) approves the new chain's account first.
- `wallet` in the login keeps the wallet the user brought; the co-signed and self-custody wallets are in `wallets[]`. After a Phantom login, `getWallet()` returns the co-signed or self-custody wallet on Stellar.
- Each chain signs with the wallet the user holds there: the connected wallet (Phantom, Freighter) only on its own chain, Pollar's co-signing on every other one. A Phantom user approves a Stellar payment on their device, never in Phantom.
- If the co-signed or self-custody wallet cannot be created, the login still completes on the user's own wallet, and the next login tries again.

This needs `@pollar/core`, `@pollar/react` or `@pollar/react-native` **0.12.1 or later**, now a release candidate (`0.12.1-rc.46`, npm tag `next`). An earlier SDK lists the co-signed and self-custody wallets but hands every Stellar signature to the connected wallet, which cannot sign it when that wallet is on another chain.

---

## Requirements

On demand and Never need `@pollar/core`, `@pollar/react` or `@pollar/react-native` **0.11.4 or later** in your frontend. Older versions read a session without a wallet as signed out and have no `createWallet()`. Switch the mode after your app ships the new SDK.
