---
title: "Sign in and sign with a passkey"
description: "Passkey login, adding a passkey to an existing account, and confirming signatures with a fingerprint, a face or a PIN, on the web and on React Native."
---

A **passkey** is a key the user's device keeps and unlocks with a fingerprint, a face or the device's PIN. Neither the key nor the fingerprint ever reaches Pollar or your app. In Pollar it does three things, and one passkey can do all of them:

| Use | What it replaces |
|---|---|
| **Sign in** | Google, GitHub or an email code. The user gets the same wallets as with any other login. |
| **Sign** | The click that confirms a transaction |
| **Recover** | The way back into a co-signed or self-custody wallet from a new device. See [Passkeys and wallet recovery](https://docs.pollar.xyz/docs/guides/passkeys-guide). |

> **Release candidate.** This needs SDK 0.12.1, which is not final yet: today it is **`0.12.1-rc.46`**, on npm under the `next` tag. The stable 0.12.1 comes soon. `latest` is still 0.12.0, which has no passkey sign-in or signing.

```bash
npm install @pollar/react@next @pollar/core@next
# React Native
npm install @pollar/react-native@next @pollar/core@next
```

---

## Before you start: the domain

A passkey belongs to **one domain**. One made on `app.example.com` does not exist on `www.example.com`. Decide which domain your users sign in on, and add it under **Developers > Websites** in the dashboard: Pollar refuses a passkey from any other.

---

## 1. Passkey login

Turn on **Users > Sign-in look > Passkey**. The login modal then shows **Passkey**, with two choices: sign in with a passkey, or create an account with one.

Headless:

```ts
client.loginWithPasskey();   // a passkey the user already has
client.signUpWithPasskey();  // a new passkey and a new account
```

Both report through `AuthState` (`creating_passkey`, then `authenticating`, then `authenticated`), like every login.

- A new account gets the wallets your app is set to create, in the custody you chose.
- If the wallet is co-signed or self-custody, the same passkey is added as its recovery method, with no second prompt.
- The user has no email. If your flow needs one (a KYC form, a receipt), ask for it.

> **Someone who already has an account must not sign up with a passkey.** A passkey carries no email to recognize them by, so they would get a second account with other wallets. They sign in as usual and add a passkey to their account, as below.

---

## 2. Add a passkey to an existing account

The wallet menu has **Ways to sign in** when passkeys are on. It lists how the user signs in, and adds or removes a passkey, an email, Google or GitHub. All of them open the same account and the same wallets.

```tsx
const { openSignInMethodsModal } = usePollar();
```

Headless, with a signed-in user:

| `client.signInMethods` | What it does |
|---|---|
| `list()` | The methods, and whether the user signs with a passkey |
| `addPasskey()` | Creates a passkey and adds it to the account |
| `addProvider('google' \| 'github')` | Opens the provider's page and adds that account. Call it from the user's click |
| `startEmail(email)` / `confirmEmail(code)` | Adds an email with a code |
| `remove(id)` | Removes one. Never the last one (`SDK_LAST_SIGN_IN_METHOD`) |

- A method that already belongs to another account that is in use stays there: `SDK_IDENTITY_IN_USE`. Pollar does not join two accounts.
- A user who signs in with their own wallet (Freighter, Phantom) cannot add other methods: `SDK_IDENTITY_LINK_UNSUPPORTED`.
- On a live app, a user whose **only** way in is one passkey is asked for a second one before the receive modal shows an address. Recovering a wallet does not recover the login.

---

## 3. Sign with a passkey

Choose the mode under **Wallets > Settings > Signing with a passkey**:

| Mode | Signed up with a passkey | Everyone else |
|---|---|---|
| **Optional** (default) | Signs with it from the start, and can turn it off | Signs with a click, and can turn it on |
| **Required** | Always a passkey | Always a passkey. Without one, the first signature asks the user to create it |
| **Off** | A click | A click |

With it on, the user reads the transaction, presses **Confirm with passkey** and answers the prompt, **once per signature**. A ramp or a transfer between networks with several signatures asks several times.

Headless, `signInMethods.signWithPasskey(id)` turns it on and `signInMethods.signWithClick()` turns it off. Turning it off, removing the passkey, adding another way to sign in, exporting the wallet or changing its custody also ask for the passkey.

What the server enforces depends on who holds the key:

| Wallet | With signing on |
|---|---|
| **Pollar custody** | Pollar signs only a request approved with the passkey. The approval is good for that exact request, once. |
| **Co-signed** | Pollar votes only on a transaction the passkey signed. The key on the user's device can still export the wallet without Pollar. |
| **Self-custody** | Pollar relays only what the passkey signed. The key on the user's device is still theirs and can act without Pollar. |
| **The user's own wallet** | Not affected: it confirms in its own window. |

The wallet's own setup (opening the account, adding a trustline) does not ask for the passkey: it moves nothing.

### Handle these

| Code | Meaning |
|---|---|
| `SDK_PASSKEY_CANCELLED` | The user closed the prompt. Nothing was sent. |
| `SDK_PASSKEY_SETUP_REQUIRED` | Your app requires a passkey and the user has none. `@pollar/react` opens the sign-in methods; headless, subscribe with `client.onPasskeySetupRequired(cb)`. |
| `SDK_PASSKEY_SIGNATURE_REQUIRED` | The request came without the passkey: an old SDK, or signing was just turned on from another device. Retry. |
| `SDK_PASSKEY_NOT_IN_WALLET` | The user's wallet does not hold that passkey. Add a new one. |

> **A user who signs with a passkey cannot sign from an app on an older SDK.** If you have a web and a mobile app, upgrade both before you turn this on.

### If the user loses the passkey

They sign in another way and open **Ways to sign in > I lost my passkey**: a code to their email takes them back to signing with a click. Then they can add a new passkey. This is why a second way in matters.

---

## React Native

Passkeys on iOS and Android come from [`react-native-passkey`](https://github.com/f-23/react-native-passkey) (3.x), an optional peer dependency. It needs a development build: Expo Go does not include it.

```bash
npm install react-native-passkey
```

```tsx
import { createNativePasskeys } from '@pollar/core/adapters/react-native-passkey';

const config = {
  apiKey: 'pub_mainnet_...',
  storage,
  ...createNativePasskeys({ rpId: 'app.example.com' }),
};
```

`rpId` is your domain: one of the origins under **Developers > Websites**. The domain has to name your app:

- **iOS 15+**: serve `https://<domain>/.well-known/apple-app-site-association` with `{ "webcredentials": { "apps": ["<TEAM_ID>.<BUNDLE_ID>"] } }`, and add the associated domain `webcredentials:<domain>` to the app.
- **Android 9+**: serve `https://<domain>/.well-known/assetlinks.json` with the relation `delegate_permission/common.get_login_creds`, your package name and the SHA-256 fingerprint of your signing certificate.

A passkey made on your website then works in the app, and the other way round. On a device without passkeys `createNativePasskeys` returns nothing and the SDK does not offer them.
