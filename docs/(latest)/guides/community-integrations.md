---
title: "Community integrations"
---

Packages built by other teams on top of the public Pollar SDK. They are listed here so you can find them.

> **Built by the community.** These integrations are created and maintained by their own authors, and we're glad to share them here. They aren't reviewed or supported by Pollar, so please check each project's scope before using it, and reach out to its authors through their repository with any questions or issues.

## Sub Rosa adapter

**Package:** [`@sub-rosa/pollar-adapter`](https://www.npmjs.com/package/@sub-rosa/pollar-adapter) &nbsp;|&nbsp; **Source:** [github.com/karagozemin/Sub-Rosa](https://github.com/karagozemin/Sub-Rosa) &nbsp;|&nbsp; **License:** MIT

Connects a Pollar Stellar wallet to the [Sub Rosa](https://github.com/karagozemin/Sub-Rosa) SDK, so a user signed in with Pollar can take part in Sub Rosa sealed rounds. The adapter signs with `PollarClient.signTx` and `signAuthEntry`; Sub Rosa submits the signed transaction itself.

Its current scope, as stated by its authors:

- Stellar testnet only
- Classic `G...` accounts only
- Sub Rosa `ReceiptOnly` rounds only
- Self-paid transactions (`skipSponsorship: true`)

```bash
npm install @sub-rosa/pollar-adapter @pollar/core @sub-rosa/sdk
```

See the package README for usage and the checks it runs on every signature.

## Nirium adapter

**Package:** [`nirium-pollar-adapter`](https://www.npmjs.com/package/nirium-pollar-adapter) &nbsp;|&nbsp; **Source:** [github.com/nirium-protocol/nirium-pollar-adapter](https://github.com/nirium-protocol/nirium-pollar-adapter) &nbsp;|&nbsp; **License:** Apache-2.0

Connects a Pollar Stellar wallet to [Nirium](https://nirium.xyz), so a user signed in with Pollar can pay for APIs per request with [x402](/docs/guides/x402-payments) and your app can anchor a verifiable receipt for each payment. The adapter signs with `PollarClient.signAuthEntry`, and `anchorOnTransactionSuccess()` listens to `onTransactionStateChange` to anchor a receipt to IPFS each time a Pollar transaction reaches `success`. Anyone can check a receipt at [nirium.xyz/verify](https://nirium.xyz/verify).

Its current scope, as stated by its authors:

- Stellar testnet and mainnet
- Requires `@pollar/core` `>=0.11.4 <0.13.0`
- Receipts are signed with your app's own Stellar key (the `attester` option), never the user's key
- A receipt proves the record has not changed since it was anchored, not that its content is true
- Anchor hashes, never personal data: what goes to IPFS can stay public for good

```bash
npm install nirium-pollar-adapter @pollar/core
```

See the package README for usage, the per-payment context option and how to keep your own copy of each receipt.

## List your integration

If you built a package on top of Pollar and want it listed here, contact the Pollar team with the npm package, the source repository and its current scope.
