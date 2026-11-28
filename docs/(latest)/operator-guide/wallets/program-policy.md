---
title: "Solana programs"
---

**Dashboard > Wallets > Signing rules > Solana** · Chains: Solana

Controls which Solana programs your users' wallets may call, and which of their instructions. When your app is built on its own Solana program (an Anchor app, for example), this is how a wallet from social or email login signs a call to it, with the fee paid by your app if you want.

Pollar signs a program call **only** when every instruction in it calls a program listed here, with an instruction listed for that program. It works the same for every kind of Solana wallet:

| Wallet | Who signs | What the policy decides |
| --- | --- | --- |
| Managed by Pollar (Test mode) | Pollar, after its checks | Whether it signs at all, and whether your app pays |
| Co-signed | The user's device, after Pollar's checks | Whether Pollar approves, and whether your app pays |
| Self-custody | The user's device | Whether your app pays |
| External (Phantom, Solflare...) | The user, in the wallet | Whether your app pays |

In the SDK it is one call, `pollar.solana.callProgram()`, whatever the wallet: see [@pollar/core](https://docs.pollar.xyz/docs/sdk-reference/pollar-core).

---

## Why it is strict

A Solana signature covers the whole transaction. Every program in it receives the user's wallet as a signer and can use that signature to call other programs, including the token programs. So every program you list is trusted with your users' signature for that call. Pollar limits what it can do with it:

- Your users can never call System, the token programs, the address lookup table program or the loaders directly, whatever the list says. A transfer, an approval or a change of authority on the user's accounts cannot ride along with your call.
- The only signers are the user's wallet and, when your app pays, your gas wallet.
- Pollar sets the fee payer, the compute budget and the blockhash. The caller cannot.
- Before signing, Pollar simulates the call and refuses it when the wallet would lose more than your **spend limits** allow, when a token account of the wallet would be closed, delegated or given a new owner or close authority, or when the wallet would be handed to a program.
- On a live app, a program redeployed after you added it stops signing until you confirm its new code (see below).

List only programs you control or trust. The simulation bounds what a call does; it is not a review of the program.

---

## Allowed programs

Each row allows **one program** and the **instructions** your users may call on it.

| Field | What it is |
| --- | --- |
| **Program id** | The program's base58 address. It must be deployed and executable in this app's environment (devnet for Test mode, mainnet for live apps). |
| **Instruction names** | For an Anchor program, the instruction names (`create_pact`, `join_pact`). **Load instructions** reads them from the IDL the program publishes, with the accounts that sign each one, so you pick instead of typing. Pollar stores each one's 8-byte discriminator and shows it by name. |
| **Discriminators** | For other programs, the leading bytes of the instruction data, in hex (1 to 8 bytes). |
| **Spend limits** | The most a wallet may lose per call, per token: `SOL` or a mint, and an amount in base units. A token not listed may not leave the wallet at all. |
| **Pay the network fee** | Your gas wallet (or your credits) pays the fee of calls to this program. |
| **Also pay the rent** | Your gas wallet may also pay the rent of the accounts the call opens, up to the cap (0.05 SOL by default). It only applies when the program names your gas wallet as the payer of those accounts. |
| **Label** | Optional. Shown to the user when they approve the call on their device. |

A call is sponsored only when **every** program it calls is sponsored. Only the instructions your users sign go here: instructions your own backend signs (cranks, settlements) never pass through Pollar.

### Rent of the accounts a call opens

An Anchor `init` makes the payer deposit rent for the new account. If your program makes the user the payer, the user's wallet pays it: up to 0.05 SOL per call is allowed for accounts the call opens. A new wallet from social or email login holds no SOL, so give it a starting balance in [Starting balance](https://docs.pollar.xyz/docs/operator-guide/wallets/account-funding). If your program takes a separate payer account (an Anchor `fee_payer`), pass `SOLANA_FEE_PAYER` from `@pollar/core` as that account: Pollar puts your gas wallet there when **Also pay the rent** is on, and the user's wallet otherwise. Your dApp builds the same instruction either way.

### Allow every instruction

On Test mode apps a row may allow every instruction of its program, for an integration spike. Live apps refuse it: list each instruction.

---

## When a program is redeployed

When you add a program, Pollar records the slot of its current code. On a live app, if the program is redeployed later, its calls are refused with `SOLANA_PROGRAM_CHANGED` and the row shows **Confirm new code**. The Server API (`POST /v3/treasury/solana-program-policies/{policyId}/confirm`) and the MCP tool `confirm_solana_program_policy` do the same. Review the new code, then confirm: Pollar records the new slot and the program signs again. On Test mode apps a redeploy is followed automatically, since programs there change often.

---

## Sponsorship limits

| Setting | What it does |
| --- | --- |
| **Sponsor wallets your users connect** | Also pay for external and self-custody wallets. Off by default. |
| **Calls per user per day** | Sponsored calls one user may make per UTC day. Default 50. |
| **Daily cap** | Lamports your app pays per UTC day for these calls, fees and rent together. On a live app nothing is sponsored until you set one. |

A call counts when it goes out: a managed wallet's at once, a co-signed one's once the user approves, an external wallet's at its submit. A request the user rejects, or a build never submitted, counts nothing. Past a limit the call still runs, paid by the user's wallet; if the limit fills between the build and the submit, the submit answers `SOLANA_PROGRAM_SPONSOR_CAP_REACHED` and the call is built again. On an app on credits, the fee is charged as `program.call:SOLANA` and the rent as `reserve.program_accounts:SOLANA`.

---

## What a denial means

| Code | What happened | What to do |
| --- | --- | --- |
| `SOLANA_PROGRAM_NO_POLICY` | No enabled program for this app | Add one, or check the API key belongs to this app |
| `SOLANA_PROGRAM_NOT_ALLOWED` | An instruction calls a program that is not listed, or one that can never be listed | Add the program; send token transfers with `sendPayment` instead |
| `SOLANA_PROGRAM_INSTRUCTION_NOT_ALLOWED` | The program is listed, the instruction is not | Add its name or discriminator |
| `SOLANA_PROGRAM_CALL_INVALID` | A signer other than the user's wallet, or no instruction signed by it | Use PDAs instead of new keypairs; make the user a signer |
| `SOLANA_PROGRAM_SPEND_EXCEEDED` | The simulation takes more than the spend limits allow, or changes the wallet's accounts | Raise the limit for that token, or check the accounts the instruction passes |
| `SOLANA_PROGRAM_CHANGED` | The program was redeployed after you added it (live apps) | Review and confirm the new code |

Full list: [Error Codes](https://docs.pollar.xyz/docs/sdk-reference/error-codes).
