---
title: "Error Codes"
---

> **@pollar 0.11.x.** This page documents the 0.11 release line, which talks to SDK API v2. The current release is 0.12, documented under [Latest](https://docs.pollar.xyz/docs/sdk-reference/error-codes). On 0.11.x the ramp methods answer `410 SDK_RAMPS_MOVED_TO_V3`: ramps need 0.12. To move, read the [0.11 -> 0.12 upgrade notes](https://github.com/pollar-xyz/pollar/blob/main/UPGRADE.md).

Pollar surfaces errors in two places: the **Server / SDK API** (HTTP responses) and the **client SDK** (method outcomes and reactive state). This page documents both, plus the real error codes.

---

## Error model

### Server / SDK API responses

Every API response uses a fixed envelope. Errors are **flat** — there is no `error` wrapper and no `message`/`status` field in the body (the HTTP status code carries the status):

```json
{
  "code": "INSUFFICIENT_FUNDS_FOR_TRUSTLINE",
  "success": false
}
```

Some errors include extra fields (e.g. validation issues):

```json
{
  "code": "VALIDATION_ERROR",
  "success": false,
  "details": { "fieldErrors": { "publicKey": ["Must start with G"] } }
}
```

Successful responses are `{ "content": <data>, "code": "<SUCCESS_CODE>", "success": true }`.

### Client SDK

Most `@pollar/core` methods **do not throw** on operational failures. Instead they:

- Return an **outcome** object — e.g. `buildTx`, `signAndSubmitTx`, `runTx` resolve to `{ status: 'error', details?, resultCode? }` (vs `'built' | 'success' | 'pending'`).
- Drive **reactive state** — `tx.step === 'error'` carries `{ phase, details }`; auth/balance/history states expose `{ step: 'error', message }`.

```typescript
const result = await pollar.runTx('payment', { destination, amount, asset });
if (result.status === 'error') {
  console.error(result.details, result.resultCode);
}
```

The only error that is **thrown** is `PollarFlowError` (exported from `@pollar/core`), raised when a flow method is called out of order (e.g. verifying an OTP code before one was sent). Its `code` is always `'INVALID_FLOW'`:

```typescript
import { PollarFlowError } from '@pollar/core';

try {
  pollar.verifyEmailCode('123456');
} catch (err) {
  if (err instanceof PollarFlowError) {
    // called the wrong step for the current AuthState
  }
}
```

Auth flow error codes (surfaced on the `error` `AuthState`) are exported as `AUTH_ERROR_CODES` (e.g. `SESSION_EXPIRED`, `EMAIL_CODE_INVALID`, `WALLET_AUTH_FAILED`, `PASSKEY_FAILED`).

---

## Auth, API keys & access

| Code                         | Description                                                   | Resolution                                                         |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------ |
| `INVALID_CREDENTIALS`        | Missing or invalid credentials                               | Check the credentials you are sending                              |
| `FORBIDDEN`                  | Authenticated but not allowed to perform this action         | Verify the key type / permissions                                  |
| `API_KEY_NOT_FOUND`          | API key does not exist or was revoked                        | Generate a new key from **Build → API Keys**                       |
| `API_KEY_EXPIRED`            | API key has expired                                          | Rotate the key                                                     |
| `API_KEY_TYPE_NOT_ALLOWED`   | Publishable key used on a secret-key route (or vice versa)   | Use a secret key on the Server API, publishable on the SDK API     |
| `ORIGIN_NOT_ALLOWED`         | Request origin is not in the app's allowed origins           | Add the origin under **Build → Domains**                           |
| `REDIRECT_URI_NOT_ALLOWED`   | OAuth `redirect_uri` is not in the app's allowed redirect URIs | Add its origin under **Build → Domains**                          |
| `APPLICATION_HAS_NO_REDIRECT_URIS` | The app has no allowed redirect URI registered, so no OAuth login can start | Register the callback under **Build → Domains**              |
| `RATE_LIMITED`               | Too many requests                                            | Back off and retry                                                 |

> Keys are network-specific by prefix: `pub_testnet_` / `pub_mainnet_` (publishable) and `sec_testnet_` / `sec_mainnet_` (secret).

---

## Validation & general

| Code                    | Description                                            | Resolution                                          |
| ----------------------- | ----------------------------------------------------- | --------------------------------------------------- |
| `VALIDATION_ERROR`      | Malformed body or failed schema validation            | Check the payload against the API reference         |
| `INVALID_JSON`          | Request body is not valid JSON                        | Send a valid JSON body                              |
| `USER_NOT_FOUND`        | User does not exist in your app                       | Verify the `externalId` / user                      |
| `APPLICATION_NOT_FOUND` | Application not found for the key                     | Verify the API key                                  |
| `INTERNAL_SERVER_ERROR` | Unexpected server error                               | Retry; contact support if it persists               |
| `NOT_IMPLEMENTED`       | Endpoint exists but is not yet wired up               | Feature is on the roadmap                            |

---

## Wallet & funding

| Code                               | Description                                                  | Resolution                                                  |
| ---------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| `WALLET_NOT_FOUND`                 | Public key is not a wallet owned by your app                | Verify the `publicKey`                                      |
| `WALLET_NOT_FUNDED`                | Wallet exists but is not yet funded                         | Activate the wallet before transacting / adding trustlines |
| `WALLET_ALREADY_FUNDED`            | Wallet is already active                                    | Safe to ignore — idempotent activation                     |
| `WALLET_CREATION_FAILED`           | Failed to create the wallet on Stellar                      | Retry — transient Stellar network issue                    |
| `FUND_XLM_FAILED`                  | Funding the XLM reserve failed                              | Check the funding wallet balance, then retry               |
| `FRIENDBOT_NOT_AVAILABLE`          | Testnet Friendbot funding is unavailable                    | Retry shortly                                              |
| `WALLET_ADAPTER_NOT_SUPPORTED`     | Server-side wallet provisioning not supported for BYO custody apps | Provision wallets via your adapter                  |
| `SDK_WALLET_REQUIRED` (409)        | The user has no wallet yet (app with on-demand or no wallet creation) | Call `createWallet()`, or hide the feature. See [Wallet Creation](https://docs.pollar.xyz/docs/core-concepts/wallet-creation) |
| `SDK_WALLET_PROVISIONING_DISABLED` (403) | The app's wallet creation is set to Never           | Change it in the dashboard, or do not offer wallet features |
| `SDK_WALLET_PROVISIONING_UNSUPPORTED` (409) | The user signed in with their own wallet or a passkey; there is no wallet to create | Use the wallet the user signed in with |

---

## Co-signed wallets

Apps in co-signed custody (see [Co-signed Wallets](https://docs.pollar.xyz/docs/core-concepts/co-signed-wallets)). A signing call that needs the user's vote is not an error: it answers **202 `SDK_COSIGN_PENDING`** and the SDK reports `status: 'cosign_pending'`.

| Code                               | Description                                                  | Resolution                                                  |
| ---------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| `SDK_UPGRADE_REQUIRED` (409)       | The app creates co-signed wallets and this SDK did not send the device key | Upgrade `@pollar/core` to 0.11.5 or later |
| `SDK_COSIGN_NOT_CONFIGURED` (503)  | Co-signing is not available on the app's network           | Contact Pollar                                              |
| `SDK_COSIGN_REQUEST_NOT_FOUND` (404) | No request with that id or fingerprint belongs to this user | Refresh `pollar.cosign.pending()`                        |
| `SDK_COSIGN_REQUEST_NOT_PENDING` (409) | The request already reached a final state (approved, rejected, expired) | Read it with `?sync=1` to see the outcome       |
| `SDK_COSIGN_DEVICE_NOT_ENROLLED` (403) | The key that stamped the vote is not one of the user's devices | Sign in on the device that created the wallet, or enroll this one from it |
| `SDK_COSIGN_UPSTREAM_ERROR` (502)  | The signing provider or the co-signing service refused or failed         | Retry; the request stays pending until its 24 hour window closes |
| `SDK_COSIGN_USER_REQUIRED` (409)   | A server-side call tried to sign for a co-signed wallet; only the user's device can vote | Run the operation from the SDK |
| `SDK_COSIGN_VERIFICATION_FAILED`   | SDK only: the payload the signing provider holds differs from the one shown; the device rejected the request | Report it to Pollar with the verification report |
| `SDK_CONFIRMATION_DECLINED`        | SDK only: the user declined the prompt shown under `confirmation: 'prompt'` | Nothing was signed; the user can retry |
| `SDK_CONFIRMATION_UNAVAILABLE`     | SDK only: `confirmation: 'prompt'` with nothing rendering the prompt | Mount `PollarProvider` or subscribe with `onConfirmationRequest` |

---

## Trustlines

| Code                               | Description                                              | Resolution                                       |
| ---------------------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| `TRUSTLINE_FAILED`                 | Failed to create/remove a trustline on Stellar          | Retry — transient network issue                  |
| `INSUFFICIENT_FUNDS_FOR_TRUSTLINE` | Not enough XLM to cover the trustline reserve (0.5 XLM) | Top up the funding wallet                         |
| `TRUSTLINE_HAS_BALANCE`            | Cannot remove a trustline that still holds a balance    | Move the balance to zero first                   |
| `NO_DEFAULT_TRUSTLINES`            | No default assets are configured for the app            | Configure assets under **Wallets → Tokens & Trustlines** |

---

## Signer rotation

| Code | Description | Resolution |
| --- | --- | --- |
| `SIGNER_ROTATION_NOT_ENABLED` (403) | The app does not sponsor signer rotations | Turn on **Sponsor signer rotations** and **Include external wallets** under **Wallets > Sponsorship** |
| `SIGNER_ROTATION_NOT_GRANTED` (403) | The user holds no unspent rotation grant, or already used it | Grant one from **Users > Accounts** or with `POST /v3/wallets/{publicKey}/signer-rotation` |
| `SIGNER_ROTATION_PENDING` (409) | A sponsored rotation built for this user can still be submitted | Submit it, or wait until its `expiresAt` passes |
| `SIGNER_ROTATION_INVALID` (422) | The wallet is custodial or not created yet, or the requested change is not allowed | Read `details`; see [the rotation rules](https://docs.pollar.xyz/docs/guides/custom-wallet-adapter#rotate-the-wallet-signer) |

---

## Transactions

| Code                       | Description                                              | Resolution                                          |
| -------------------------- | ------------------------------------------------------- | --------------------------------------------------- |
| `SDK_TX_BUILD_ERROR`       | The transaction could not be built                      | Check operation params (destination, amount, asset) |
| `TX_UNSUPPORTED_OPERATION` | Operation type is not supported                         | Use a supported operation (e.g. `payment`)          |
| `TX_INVALID_SIGNED_XDR`    | The signed XDR is malformed                             | Re-sign from the built XDR                          |
| `TX_SIGN_FAILED`           | Signing failed                                          | Retry; for external wallets, re-approve in the wallet |
| `TX_SUBMIT_FAILED`         | Stellar rejected the transaction                        | Inspect `resultCode` on the outcome                 |
| `TX_IDEMPOTENCY_CONFLICT`  | A conflicting submission is already in flight           | Wait and check transaction status                   |

---

## Soroban auth entries

Returned by `POST /tx/sign-auth-entry` (`pollar.signAuthEntry()`) when the app's
allowlist refuses to authorize an entry, and by the dashboard/Server API when a
row is saved. Configured under **Wallets → [Auth Policy](https://docs.pollar.xyz/docs/operator-guide/wallets/auth-policy)**.

Every denial here also carries `applicationId` and `applicationName` — the app the decision was made against, which is the app your API key resolves to, not necessarily the one open in the dashboard.

```json
{
  "code": "SOROBAN_AUTH_NO_POLICY",
  "success": false,
  "message": "no Soroban auth-entry allowlist is configured for this application",
  "applicationId": "cm…",
  "applicationName": "Acme Checkout"
}
```

| Code                                | Description                                                        | Fix                                                             |
| ----------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------- |
| `SOROBAN_AUTH_NO_POLICY`            | The app has no enabled allowlist rows                              | Add a row — or check `applicationName` against the app you configured |
| `SOROBAN_AUTH_CONTRACT_NOT_ALLOWED` | A contract in the invocation tree is not allowlisted               | Add it; sub-invocations each need their own row                 |
| `SOROBAN_AUTH_FUNCTION_NOT_ALLOWED` | The contract is allowlisted, the invoked function is not           | Names match exactly: `Transfer` is not `transfer`               |
| `SOROBAN_AUTH_ADDRESS_MISMATCH`     | The entry authorizes an address other than the caller's wallet     | Build the entry for the session's own address                   |
| `SOROBAN_AUTH_ENTRY_INVALID`        | Not a valid `SorobanAuthorizationEntry`, or not address-credentials | Send the entry itself — a `HashIDPreimage` is a different type   |
| `SOROBAN_AUTH_EXPIRATION_TOO_LONG`  | `validUntilLedger` is in the past or beyond the app's window       | Recompute from the latest ledger; the ceiling is 300 ledgers     |
| `SOROBAN_AUTH_SIGN_FAILED`          | The entry passed the allowlist but signing failed                  | Retry — this one is on Pollar's side                            |

Saving an allowlist row (dashboard or Server API) can also answer:

| Code                                          | Description                                                          |
| --------------------------------------------- | -------------------------------------------------------------------- |
| `CONTRACT_FUNCTION_UNKNOWN`                   | The row names a function the contract does not expose. `message` names which |
| `CONTRACT_NOT_FOUND`                          | The contract is not deployed on this app's network                   |
| `CONTRACT_INTROSPECTION_FAILED`               | Pollar could not read the contract (RPC unreachable)                 |
| `SOROBAN_AUTH_WILDCARD_REQUIRES_ANY_FUNCTION` | The "any contract" row may only carry the "any function" wildcard    |

---

## Distribution

| Code                                  | Description                                          | Resolution                                                |
| ------------------------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| `DISTRIBUTION_RULE_NOT_FOUND`         | The distribution rule does not exist                | Verify the rule id                                        |
| `DISTRIBUTION_ASSET_NOT_ENABLED`      | The asset is not enabled for distribution           | Enable it under **Treasury → Token Distribution**         |
| `DISTRIBUTION_RULE_DISABLED`          | The rule is disabled                                | Enable the rule                                           |
| `DISTRIBUTION_RULE_EXPIRED`           | The rule's validity window has ended                | —                                                         |
| `DISTRIBUTION_RULE_EXHAUSTED`         | The rule's total allocation is used up              | —                                                         |
| `DISTRIBUTION_RATE_LIMIT_EXCEEDED`    | The user exceeded the rule's claim rate limit       | Configured per rule in **Treasury → Token Distribution**  |
| `DISTRIBUTION_NO_DISTRIBUTION_WALLET` | No distribution wallet is configured                | Configure one under **Treasury → Token Distribution**     |

---

## KYC & Ramps

| Code                            | Description                                  |
| ------------------------------- | -------------------------------------------- |
| `SDK_KYC_PROVIDER_NOT_FOUND`    | KYC provider not found                       |
| `SDK_KYC_PROVIDER_NOT_ENABLED`  | KYC provider not enabled for the app         |
| `SDK_KYC_SESSION_EXPIRED`       | KYC session expired                          |
| `SDK_KYC_VERIFICATION_NOT_FOUND`| KYC verification not found                   |
| `SDK_RAMPS_PROVIDER_NOT_FOUND`  | Ramp provider not found                      |
| `SDK_RAMPS_QUOTE_NOT_FOUND`     | Ramp quote not found                         |
| `SDK_RAMPS_QUOTE_EXPIRED`       | Ramp quote expired — request a new one       |
| `SDK_RAMPS_TX_NOT_FOUND`        | Ramp transaction not found                   |
| `SDK_RAMPS_ASSET_NOT_ENABLED`   | The ramp asset is not enabled for the app    |
| `SDK_RAMPS_AMOUNT_OUT_OF_RANGE` | Amount outside the route's min/max — the bounds come back as `limit`, `limitAmount` and `limitCurrency` |
| `SDK_RAMPS_INSUFFICIENT_BALANCE`| The wallet does not hold enough to cover the off-ramp. Checked before anything is submitted, so the balance is untouched |
| `SDK_RAMPS_WALLET_UNSUPPORTED`  | The wallet cannot drive this ramp (e.g. a passkey smart account) |
| `SDK_RAMPS_KYC_REQUIRED`        | The provider needs KYC first — send the user to `kycUrl` |
| `SDK_RAMPS_PROVIDER_NOT_CONFIGURED` | The ramp provider has no usable credentials for this app |
| `SDK_RAMPS_ONCHAIN_SUBMIT_FAILED` | The network rejected the on-chain leg, so nothing moved. `details` carries the Stellar result code — `txInsufficientBalance` means the wallet has no XLM for the fee and the app does not sponsor this asset |
| `SDK_RAMPS_ANCHOR_ERROR` / `SDK_RAMPS_BRIDGE_ERROR` / `SDK_RAMPS_PROVIDER_ERROR` | The provider failed upstream — retry in a moment |
| `SDK_RAMPS_BRIDGE_TESTNET_NOT_SETTLEABLE` | The route settles on mainnet only; on testnet it stops at the deposit instructions |

---

## Session, DPoP & passkeys

End-user session and token errors (sdk-api). These are handled by the SDK's auth flow; surface to users as "please sign in again".

| Code                                            | Description                                  |
| ----------------------------------------------- | -------------------------------------------- |
| `SDK_AUTH_INVALID_TOKEN` / `SDK_AUTH_TOKEN_EXPIRED` | Access token invalid or expired          |
| `SDK_AUTH_DPOP_REQUIRED` / `SDK_AUTH_DPOP_INVALID` / `SDK_AUTH_DPOP_USE_NONCE` | DPoP proof required / invalid / needs nonce |
| `SDK_REFRESH_TOKEN_INVALID` / `_EXPIRED` / `_REUSED` | Refresh token invalid, expired, or reused |
| `PASSKEY_CHALLENGE_MISSING` / `PASSKEY_VERIFICATION_FAILED` / `PASSKEY_DEPLOY_FAILED` | Passkey ceremony errors |

> This is not the full enum — the server defines additional internal codes (hub-api admin, Pollar Pay, authentik, wallet-adapter). The codes above are the ones an SDK or Server API integrator is most likely to encounter.

---

## Handling errors in the SDK

```typescript
import { PollarFlowError } from '@pollar/core';

// Operational failures come back as outcomes — no try/catch needed.
const result = await pollar.runTx('payment', { destination, amount, asset });
if (result.status === 'error') {
  switch (result.resultCode) {
    case 'tx_insufficient_balance':
      // not enough of the asset
      break;
    default:
      console.error(result.details);
  }
}

// Misuse of the flow API throws.
try {
  pollar.sendEmailCode('user@example.com');
} catch (err) {
  if (err instanceof PollarFlowError) {
    // wrong step for the current AuthState
  }
}
```

To observe transaction failures reactively, subscribe to `onTransactionStateChange` and inspect `state.phase` / `state.details` when `state.step === 'error'`.
