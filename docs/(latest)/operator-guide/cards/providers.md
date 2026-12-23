---
title: "Providers"
---

**Dashboard > Cards > Providers** · Chains: all (the card is funded from the user's Stellar or Solana wallet)

Let your users get a card funded from their Pollar wallet. Enable the card providers you want to offer; they are off by default.

---

## Settings

| Setting | What it does |
| --- | --- |
| **Provider toggle** | Enables the provider for this app. Each provider lists the identity-verification option it requires; the user completes it from `<KycModal>` or the card flow itself |
| **Card label** | The name printed in the card flow, at most 40 characters |
| **Redirect URL** | Where the provider sends the user back after a hosted step. It must be an allowed app origin or a registered redirect URI (see [Websites](https://docs.pollar.xyz/docs/operator-guide/developers/domains)) |

---

## Your own provider account

By default your users' cards live in Pollar's account at the card provider. If you have an account of your own with the provider, your app's cards can live there instead, and your backend can call the provider directly for the same users.

Under each enabled provider, switch on **Your own account** (the switch names the provider) and enter:

| Field | What it does |
| --- | --- |
| **API key** | Your key at the provider. A mainnet app takes a production key, and a testnet app a sandbox key where the provider is offered on Test; the hint under the field says what a key for this app starts with. It is encrypted, and only its last characters are shown again |
| **Identity verification (KYC)** | One of your own KYC options. On your own account your users verify with your own KYC account, so the verification stays there. Create the option first in [Identity checks > Providers](https://docs.pollar.xyz/docs/operator-guide/identity-checks/providers#use-your-own-didit-account) |

From then on every sign-up, identity check, card, balance and funding of your users at that provider goes through your account. Funding still moves USDC from the user's wallet as below.

Set this up before your users get cards. A user who signed up lives in the account they signed up in, so while your app has card holders at a provider it cannot move between its own account and Pollar's. You can still replace the key with another one of the same account.

---

## What the user does

From the SDK the user creates a card holder, passes the provider's identity check, gets the card issued and reveals its details. Those steps are chain-agnostic. **Funding the card** moves USDC from the user's Stellar or Solana wallet, so an app that offers cards serves at least one of the two. On an app on credits, Pollar pays the network fee and charges it; on Solana, the first funding also creates the provider's USDC account and its rent is charged once. The developer side is in the [Cards guide](https://docs.pollar.xyz/docs/guides/cards-guide).

---

## Related

- [Issued cards](https://docs.pollar.xyz/docs/operator-guide/cards/card-holders): your users' cards and their state
- [Chain Support](https://docs.pollar.xyz/docs/core-concepts/chain-support)
