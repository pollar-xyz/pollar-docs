---
title: "MCP Gateway"
---

The **Pollar MCP Gateway** lets AI agents and other programmatic clients set up and manage your Pollar applications over the [Model Context Protocol](https://modelcontextprotocol.io) (MCP). It covers what an app owner does in the dashboard: create apps and API keys, enable chains and tokens, configure sponsorship, ramps, KYC and cards, and read wallets, balances, transactions, orders and credits. It works with Claude Code, Claude Desktop, Cursor and any MCP-capable client.

**Endpoint:** `https://mcp.api.pollar.xyz/mcp` (Streamable HTTP)

**Authentication:** a **Personal Access Token** (`pat_...`) sent as `Authorization: Bearer pat_...`. The token's scopes decide what the agent can do; a request without a token is rejected.

The gateway acts as **you, the app owner**. Your end users log in, hold wallets, send payments and ramp through the SDK ([@pollar/react](https://docs.pollar.xyz/docs/sdk-reference/pollar-react), [@pollar/core](https://docs.pollar.xyz/docs/sdk-reference/pollar-core)) or the [Server API](https://docs.pollar.xyz/docs/sdk-reference/server-api). See [What the gateway does not do](#what-the-gateway-does-not-do).

---

## Chains and networks

Pollar is multichain: **Stellar, Solana and Polygon**. An application provisions one wallet per user on each chain it enables (`get_chains` / `update_chains`, or **Wallets > Settings** in the dashboard).

The application's environment decides the network on every chain:

| App environment | `network` | Stellar | Solana | Polygon |
|---|---|---|---|---|
| Test mode | `testnet` | testnet | devnet | Amoy |
| Live | `mainnet` | public | mainnet-beta | mainnet |

Funding Test mode wallets:

- **Stellar testnet:** `fund_testnet_wallet` and `ensure_wallet_funded` top up a wallet through friendbot.
- **Solana devnet:** the gateway has no faucet tool. Use the [Solana faucet](https://faucet.solana.com) for SOL and [Circle's faucet](https://faucet.circle.com) for devnet USDC (mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`). The SDK's balance modal links your users to both.
- **Polygon Amoy:** use a POL faucet for Amoy.

Live wallets are funded by a transfer; `fund_user_wallet` activates a Stellar wallet from the app's funds on either network.

---

## Get a Personal Access Token

Personal Access Tokens (PATs) are **account-level** credentials: they belong to you, not to a single app, and can cover all of your apps or a chosen subset.

1. In the dashboard, open **Personal Access Tokens** in the account sidebar (the one you see outside an app, next to **Account** and **Billing**).
2. Click **Create token** and give it a **name**.
3. Pick its **scopes** (see below), or toggle **Full access** for all scopes.
4. (Optional) Restrict it to **specific applications**. Left unrestricted, it reaches every app your account can open in the dashboard, yours and the ones you are a member of, with the same role you have there; a scope it lacks is refused on every app.
5. (Optional) Set an **expiry date**.
6. Copy the token (`pat_...`) immediately: it is shown only once.

Revoke a token anytime from the same screen; any client using it loses access immediately.

### Scopes

A token grants `resource:action` permissions. A tool fails with `403 PAT_INSUFFICIENT_SCOPE` if the token lacks the scope it needs, and the error names the scope to grant. Grant the **least** a client requires: a read-only research agent only needs the `:read` scopes; a provisioning agent needs the matching `:write` scopes.

| Scope | Grants |
|---|---|
| `applications:read` / `:write` | The application and its configuration: chains, wallets settings, sponsorship, Soroban, swaps, Earn, ramps, KYC, cards, bridges, credits and billing |
| `api_keys:read` / `:write` | List API keys; create, edit and revoke keys |
| `wallets:read` / `:write` | Read wallets and balances; fund wallets and open trustlines on them |
| `assets:read` / `:write` | Read, search and enable tokens; trustline coverage |
| `transactions:read` | Read transaction history |
| `users:read` | Read and export SDK end-users |
| `distribution:read` / `:write` | Distribution rules, claims and the distribution vault |
| `branches:read` / `:write` | Branches and their transactions |
| `members:read` | List the app's members |

> Selecting **Full access** (`*`) grants every scope.

A few reads travel as a POST in the Pollar API, so they need a write scope even though they change nothing: `get_contract_methods` and `get_issuer_domains` (`applications:write`), `check_asset_validity` (`assets:write`) and `get_wallets_balances` (`wallets:write`).

---

## Tools

Every tool that works on one application takes its id as `id`; the **Arguments** column lists the rest (`?` = optional). Tools marked **Asks first** overwrite or remove state, or move funds, and MCP clients ask you to confirm them (see [Confirmation behavior](#confirmation-behavior)).

Start with `whoami`: it returns the developer account behind the token and the applications in scope.

### Applications

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `whoami` | none | The developer account the token belongs to and the applications in scope | none (the app list needs `applications:read`) |
| `list_applications` | none | Applications the token can access | `applications:read` |
| `get_application` | none | App detail: network, auth settings, wallets summary, styles, support contact | `applications:read` |
| `create_application` | `name` (3 to 100 characters) | Create an application. It starts in Test mode | `applications:write` |
| `update_application` | `name?`, `network?`, `styles?` | Change the name, network or login-modal styles. `styles` replaces the whole object. **Asks first** | `applications:write` |
| `check_application_readiness` | none | Evaluate the dashboard "Get started" steps (API keys, domains, OAuth redirect URIs, app-wallet funding, trustlines). A step shows `done: null` when the token lacks the scope to read it | several reads |
| `update_application_domains` | `allowed_origins` | Replace the allowed origins (CORS). Pass the full list you want to keep. **Asks first** | `applications:write` |
| `update_application_redirect_uris` | `allowed_redirect_uris` | Replace the OAuth redirect allowlist. An empty list refuses every OAuth login (`APPLICATION_HAS_NO_REDIRECT_URIS`). **Asks first** | `applications:write` |
| `update_auth_settings` | `access_token_ttl_seconds?`, `refresh_token_ttl_seconds?`, `block_disposable_emails?` | End-user session lifetimes and whether throwaway email inboxes are refused. **Asks first** | `applications:write` |
| `update_support_contact` | `email`, `url` | Where end users reach your support from the SDK modals. **Asks first** | `applications:write` |
| `get_application_metrics` | `range?` (`7d`, `14d`, `30d`; default `14d`), `network?`, `tz?` | Transaction counts and time series; `tz` buckets by your local day (default UTC) | `applications:read` |
| `get_platform_flags` | none | Flags Pollar set on the app (billing model, platform features) | `applications:read` |
| `get_sdk_versions` | none | SDK versions the app's clients call with | `applications:read` |
| `get_api_versions` | none | API versions (v1, v2, v3) the app calls, with any deprecation notice | `applications:read` |
| `get_mainnet_request` | none | The app's request for mainnet access and its review status (404 = none yet) | `applications:read` |
| `submit_mainnet_request` | `companyName`, `useCase`, `expectedVolume`, `website`, `contactEmail` | Ask Pollar to enable mainnet for the app | `applications:write` |
| `archive_application` | none | Stop every API key and SDK action of the app. Reversible. Owner or ADMIN only. **Asks first** | `applications:write` |
| `unarchive_application` | none | Restore an archived app | `applications:write` |
| `delete_application` | none | Delete the app. There is no tool to restore it. Owner or ADMIN only. **Asks first** | `applications:write` |
| `get_authentik_integration` | none | The app's Authentik (OIDC) integration, if enabled | `applications:read` |
| `enable_authentik_integration` | none | Provision an Authentik (OIDC) integration | `applications:write` |
| `disable_authentik_integration` | none | Remove it; its OIDC logins stop working. **Asks first** | `applications:write` |

### API keys

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_api_keys` | none | The app's keys, metadata only (never the key itself) | `api_keys:read` |
| `create_api_key` | `name`, `type?` (`PUBLISHABLE` default, or `SECRET`), `allow_native_clients?`, `expires_at?` | Create a key. The full key is returned once | `api_keys:write` |
| `update_api_key` | `keyId`, `name?`, `allow_native_clients?`, `expires_at?` | Rename a key, allow or refuse native (React Native / Expo) clients, change its expiry. **Asks first** | `api_keys:write` |
| `revoke_api_key` | `keyId` | Revoke a key. Cannot be undone: issue a new one with `create_api_key`. **Asks first** | `api_keys:write` |

### Chains and wallets

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `get_chains` | none | Chains the app provisions wallets on (`STELLAR`, `SOLANA`, `POLYGON`) | `applications:read` |
| `update_chains` | `chains` | Replace that list. **Asks first** | `applications:write` |
| `get_application_wallets` | none | App and end-user wallets | `wallets:read` |
| `get_application_wallet_by_role` | `role?` | One app wallet by role (`GLOBAL`, `FUNDING`, `GAS`, `DISTRIBUTION`) and whether it is activated on Stellar | `applications:read` |
| `create_app_wallet` | `chain?` | Provision the app's own wallet on a chain; returns the existing one if there is one | `applications:write` |
| `split_wallets` | `chain?` | Split the `GLOBAL` wallet on one chain into `FUNDING`, `GAS` and `DISTRIBUTION`. One-way. **Asks first** | `applications:write` |
| `get_wallet_balances` | `publicKey` | On-chain balances of one wallet | `wallets:read` |
| `get_wallet_token_balances` | `publicKey`, `chain?` | One wallet's token balances on a chain: native and trustlines on Stellar, the app's enabled tokens on Solana and Polygon | `wallets:read` |
| `get_wallets_balances` | `wallets` | Balances of up to 50 wallets in one call, each on its own chain | `wallets:write` |
| `fund_testnet_wallet` | `publicKey` | Top up a **Stellar** wallet through the testnet friendbot. No effect on live apps | `wallets:write` |
| `ensure_wallet_funded` | `role?` | Fund the role's **Stellar** wallet through friendbot only if it is not activated yet (live wallets are reported, not funded) | `applications:read` + `wallets:write` |
| `fund_user_wallet` | `destinationPublicKey` | Activate a Stellar wallet the way the IMMEDIATE login flow does, seeded with the app's starting balance. Spends real XLM or credits on mainnet. A co-signed or self-custody wallet gets a request its user approves on their device. **Asks first** | `wallets:write` |
| `enable_wallet_trustline` | `publicKey`, `code`, `issuer` | Open a trustline on the app's own Stellar wallet or a custodial end-user wallet | `wallets:write` |
| `update_funding_mode` | `fundingMode`, `startingBalance?`, `startingBalanceSol?`, `startingBalancePol?` | `IMMEDIATE` (activate each new wallet at creation) or `DEFERRED`, and the extra native token per new wallet. **Asks first** | `applications:write` |
| `update_wallet_provisioning` | `walletProvisioning` | When a user's wallet is created: `AT_LOGIN`, `ON_DEMAND` or `NONE`. **Asks first** | `applications:write` |
| `update_wallet_custody_mode` | `walletCustodyMode` | Who holds the key of new wallets: `INTERNAL`, `COSIGNED`, `SELF_CUSTODY` or `USER_CHOICE`. **Asks first** | `applications:write` |
| `update_sign_confirmation` | `signConfirmation`, `windowSeconds`, `maxUsd` | When the SDK asks the user to confirm a signature: `PROMPT`, `WINDOW` or `AUTO`. **Asks first** | `applications:write` |
| `update_tx_policy` | `tx_policy` | The app's transaction policy: `account_merge` allowlist and fee and operation caps. Replaces the whole policy. **Asks first** | `applications:write` |

### Tokens

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_application_assets` | none | Tokens enabled on the app | `applications:read` |
| `enable_asset` | `chain?`, `code`, `issuer`, `name`, `decimals?` | Enable a token: a Stellar asset, a Solana SPL mint (`issuer` = mint) or a Polygon ERC-20 (`issuer` = contract). `decimals` for Solana and Polygon | `assets:write` |
| `disable_asset` | `chain?`, `code`, `issuer`, `name`, `decimals?` | Disable a token, so new wallets stop getting it. **Asks first** | `assets:write` |
| `get_token_metadata` | `chain?`, `address` | Symbol, name and decimals of a token, e.g. before enabling a Solana mint | `applications:read` |
| `get_chain_tokens` | `chain?` | The app's enabled tokens on Solana or Polygon, with its app wallet's balance of each | `applications:read` |
| `search_assets` | `query` | Search Stellar assets by code or issuer | `assets:read` |
| `check_asset_validity` | `assets` | Whether Stellar assets exist on the network | `assets:write` |
| `get_issuer_domains` | `issuers` | Home domain of Stellar issuers, to tell a real issuer from an impostor | `applications:write` |
| `get_asset_trustline_coverage` | none | For each enabled Stellar asset, how many end-user wallets hold the trustline | `assets:read` |
| `activate_asset_trustlines` | `code`, `issuer` | Open the trustline of one enabled Stellar asset on every custodial wallet that lacks it. Spends the sponsor's XLM reserve. **Asks first** | `assets:write` |
| `set_asset_auto_trustline` | `code`, `issuer`, `auto_trustline` | Whether every wallet gets a Stellar token's trustline on its own, or only when it asks for it. **Asks first** | `applications:write` |
| `list_ramp_required_assets` | none | Stellar assets the app's live ramp routes need, each with its routes. Their trustlines are sponsored on demand | `assets:read` |

### Sponsorship and Soroban

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `update_sponsorship` | one or more `sponsor_*` switches | What the app pays network fees for: trustlines, swaps, native transfers per chain, Earn on Solana, contract calls, signer rotation, and whether each extends to external or co-signed wallets. **Asks first** | `applications:write` |
| `set_asset_sponsor_transfer` | `chain?`, `code`, `issuer`, `sponsor_transfer` | Fee sponsorship of transfers of one enabled token. **Asks first** | `applications:write` |
| `list_sponsor_contract_rules` | none | Soroban contracts and methods whose calls the app sponsors | `applications:read` |
| `create_sponsor_contract_rule` | `contract_id`, `methods`, `label?`, `enabled?` | Sponsor calls to those methods; replaces an existing rule for the contract. **Asks first** | `applications:write` |
| `update_sponsor_contract_rule` | `ruleId`, `methods?`, `label?`, `enabled?` | Change a rule. **Asks first** | `applications:write` |
| `delete_sponsor_contract_rule` | `ruleId` | Delete a rule. **Asks first** | `applications:write` |
| `list_soroban_auth_policies` | none | Contracts and functions Pollar's custodial keys may sign Soroban auth entries for | `applications:read` |
| `create_soroban_auth_policy` | `contract_id`, `functions`, `label?`, `enabled?` | Allow custodial signing for those functions; replaces an existing policy for the contract. **Asks first** | `applications:write` |
| `update_soroban_auth_policy` | `policyId`, `functions?`, `label?`, `enabled?` | Change a policy. **Asks first** | `applications:write` |
| `delete_soroban_auth_policy` | `policyId` | Delete a policy. **Asks first** | `applications:write` |
| `update_soroban_auth_settings` | `maxLedgerWindow` | How many ledgers ahead a custodial auth-entry signature stays valid (1 to 300; default 120). **Asks first** | `applications:write` |
| `list_solana_program_policies` | `id` | The Solana programs and instructions the app's wallets may call, their sponsorship and spend limits, the settings and today's spend | `applications:read` |
| `get_solana_program_instructions` | `id`, `programId` | The instructions a program publishes in its Anchor IDL (name, discriminator, signers), to fill a policy | `applications:write` |
| `create_solana_program_policy` | `program_id`, `instruction_names?`, `instructions?`, `label?`, `sponsored?`, `sponsor_rent?`, `max_rent_lamports?`, `spend_limits?`, `enabled?` | Allow calls to a program; replaces an existing policy for the program. **Asks first** | `applications:write` |
| `update_solana_program_policy` | `policyId`, any field above | Change a program policy. **Asks first** | `applications:write` |
| `confirm_solana_program_policy` | `policyId` | Pin the program's current code and let a policy held after a redeploy sign again. **Asks first** | `applications:write` |
| `delete_solana_program_policy` | `policyId` | Stop allowing a program. **Asks first** | `applications:write` |
| `update_solana_program_settings` | `sponsor_solana_program_external?`, `solana_program_calls_per_user?`, `solana_program_daily_lamports?` | External-wallet sponsorship and the daily caps. **Asks first** | `applications:write` |
| `get_contract_methods` | `contractId` | Public methods of a Soroban contract on the app's network | `applications:write` |

### Swaps and Earn

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `get_swap_venues` | none | Swap venues the app exposes | `applications:read` |
| `update_swap_venues` | `swap_venues` | Replace them. Stellar: `aquarius`, `sdex`, `soroswap`. Solana (mainnet only): `jupiter`, `titan`, `multichain`. An empty list disables swaps. **Asks first** | `applications:write` |
| `list_swap_tokens` | none | Tokens users can swap, and which are enabled | `applications:read` |
| `enable_swap_token` | `tokenId` | Enable a token for swaps | `applications:write` |
| `disable_swap_token` | `tokenId` | Disable it. **Asks first** | `applications:write` |
| `get_earn_config` | none | Earn opportunities available, which are enabled, and whether a DeFindex key is set | `applications:read` |
| `set_earn_opportunity_enabled` | `opportunityId`, `enabled` | Turn one opportunity on or off. **Asks first** | `applications:write` |
| `set_defindex_credential` | `apiKey` | Store the app's DeFindex key (encrypted). **Asks first** | `applications:write` |
| `remove_defindex_credential` | none | Remove it. **Asks first** | `applications:write` |

### Ramps

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_ramp_routes` | `direction` | Routes the app can reach now in one direction (on-ramp or off-ramp), across its enabled providers | `applications:read` |
| `list_ramp_providers` | none | Providers available to the app, which are enabled, and their corridors | `applications:read` |
| `enable_ramp_provider` | `rampProviderId` | Enable a provider | `applications:write` |
| `disable_ramp_provider` | `rampProviderId` | Disable it. **Asks first** | `applications:write` |
| `set_ramp_corridor` | `rampProviderId`, `corridorId`, `enabled` | Turn one corridor of a provider on or off. **Asks first** | `applications:write` |
| `set_ramp_corridor_kyc_return_url` | `rampProviderId`, `corridorId`, `returnUrl` | Where the user returns after KYC on that corridor. **Asks first** | `applications:write` |
| `get_ramp_provider_credentials` | `rampProviderId` | The app's own credentials for a provider (secrets are never returned) | `applications:read` |
| `update_ramp_provider_credentials` | `rampProviderId`, provider fields | Store them (encrypted). **Asks first** | `applications:write` |
| `get_ramp_signing` | none | Ramp signing modes and the app-custody terms status | `applications:read` |
| `list_ramp_orders` | `state?`, `legStatus?`, `failureCode?`, `resolutionOwner?`, `limit?`, `cursor?` | The app's ramp orders, newest first | `applications:read` |
| `get_ramp_order` | `orderId` | One order with its legs, failure and `appMayRetry` | `applications:read` |
| `retry_ramp_order` | `orderId` | Retry a failed order whose failure the app may retry. Funds may move. **Asks first** | `applications:write` |
| `list_ramp_transactions` | `direction?`, `limit?`, `offset?` | Ramp transactions (paginated) | `applications:read` |
| `list_ramp_reviews` | none | Ramp transactions flagged by reconciliation for review | `applications:read` |

Ramp quotes and orders are created by the end user through the SDK, not through the gateway.

### KYC

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_kyc_providers` | none | KYC providers available and enabled | `applications:read` |
| `enable_kyc_provider` | `kycProviderId`, `countries?`, `returnUrl` | Enable a provider for some countries (empty = all) | `applications:write` |
| `create_own_didit_kyc` | `name`, `workflowId`, `apiKey`, `webhookSecret?`, `flow`, `returnUrl` | Register the app's own Didit workflow as a KYC option | `applications:write` |
| `disable_kyc_provider` | `kycProviderId` | Disable it (409 `KYC_OPTION_IN_USE` while a requirement or route uses it). **Asks first** | `applications:write` |
| `get_kyc_requirements` | none | The ordered KYC steps a user must pass | `applications:read` |
| `update_kyc_requirements` | `requirements` | Replace them. **Asks first** | `applications:write` |
| `list_ramp_kyc_selections` | none | KYC selections of the ramp routes that need KYC | `applications:read` |

### Cards

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_card_providers` | none | Card providers available and their settings for the app | `applications:read` |
| `set_card_provider_enabled` | `cardProviderId`, `enabled` | Turn a provider on or off. **Asks first** | `applications:write` |
| `set_card_provider_kyc_return_url` | `cardProviderId`, `returnUrl` | Where the user returns after card KYC. **Asks first** | `applications:write` |
| `set_card_label` | `cardProviderId`, `cardLabel` | The label printed on the app's cards. **Asks first** | `applications:write` |
| `get_card_provider_credentials` | `cardProviderId` | The app's own account at the provider: whether own keys are on, the key's last characters (never the key), its card holders there and its own KYC option, with the ones it can choose | `applications:read` |
| `update_card_provider_credentials` | `cardProviderId`, `useOwnKeys`, `apiKey?`, `ownKycOptionId?` | Run the app's cards on its own provider account, or back on Pollar's. A production key on a mainnet app, a sandbox key on a testnet app; one of the app's own KYC options when the provider verifies identity (create one with `create_own_didit_kyc`). Refused while the app has card holders at the provider if it would switch accounts. **Asks first** | `applications:write` |
| `list_card_holders` | `cardProviderId?`, `limit?`, `offset?` | Card holders (paginated) | `applications:read` |
| `list_card_holder_transactions` | `holderId`, `limit?`, `offset?` | One holder's card transactions (paginated) | `applications:read` |

### Bridges

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_bridge_transfers` | `status?`, `userId?`, `limit?`, `offset?` | The app's USDC bridges (Circle CCTP) between its users' own wallets on Stellar, Solana and Polygon, newest first, with the count per status | `applications:read` |
| `get_bridge_transfer` | `transferId` | One bridge: direction, amount, status, burn and mint hashes, failure code | `applications:read` |

### Users and transactions

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `get_application_users` | `limit?`, `offset?` | SDK end-users (paginated) | `users:read` |
| `export_application_users` | `q?`, `filter?`, `provider?`, `sortBy?`, `sortDir?` | Every matching end-user as CSV | `users:read` |
| `list_signer_rotation_grants` | `userId` | Whether one user may rotate their wallet's signer | `users:read` |
| `get_application_transactions` | `limit?`, `offset?` | Transaction history (paginated) | `transactions:read` |

### Distribution

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `get_distribution_vault` | none | The distribution vault: address, balances and latest withdrawals | `distribution:read` |
| `list_distribution_rules` | none | The app's token distribution rules | `distribution:read` |
| `create_distribution_rule` | `assetId`, `name`, `amountPerUser`, `maxClaims`, `period`, `globalCap?`, `validFrom?`, `validUntil?`, `enabled?` | Create a rule | `distribution:write` |
| `update_distribution_rule` | `ruleId`, any rule field | Change a rule. **Asks first** | `distribution:write` |
| `delete_distribution_rule` | `ruleId` | Delete a rule; to pause it, set `enabled: false` instead. **Asks first** | `distribution:write` |
| `list_distribution_claims` | `limit?` | Latest claims, newest first | `distribution:read` |

### Branches and members

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `list_application_members` | none | The app's members and their roles (the owner is not listed) | `members:read` |
| `list_branches` | none | The app's branches (points of sale with their own payout wallet) | `branches:read` |
| `get_branch` | `branchId` | One branch | `branches:read` |
| `get_branch_transactions` | `branchId`, `limit?` | A branch's latest transactions | `branches:read` |
| `create_branch` | `name`, `payoutWallet`, `reason?`, `defaultAmount?` | Create a branch | `branches:write` |
| `update_branch` | `branchId`, `name?`, `payoutWallet?`, `reason?`, `defaultAmount?` | Change a branch. **Asks first** | `branches:write` |
| `delete_branch` | `branchId` | Delete a branch. **Asks first** | `branches:write` |
| `list_branch_members` | `branchId` | A branch's members (owner and ADMIN members only) | `branches:read` |

### Credits and billing

| Tool | Arguments | Does | Scope |
|---|---|---|---|
| `get_application_credits` | `since?`, `limit?` (1 to 200, default 50) | Credit balance (100 credits = 1 USD) and the latest movements, charges negative with the event behind each | `applications:read` |
| `get_application_usage` | `from?`, `to?` | Use per billable event in a period (default the last 30 days) | `applications:read` |
| `get_application_prices` | none | Prices in force per billable event, in credits | `applications:read` |
| `get_application_statements` | none | A postpaid app's monthly statements | `applications:read` |
| `get_application_deposit_addresses` | none | Where the app tops up its credits: an address per chain and the stablecoins each accepts | `applications:read` |
| `get_application_balance_alert` | none | The low-balance alert threshold and emails | `applications:read` |
| `set_application_balance_alert` | `thresholdCredits`, `emails` | Set it; a null threshold turns it off. **Asks first** | `applications:write` |
| `get_account_usage` | none (account-level) | Your plan and how much of its limits your apps use | `applications:read` |
| `get_account_credits` | none (account-level) | Your account's own credits per network | `applications:read` |

---

## What the gateway does not do

- **Act as your end users.** Logging in, sending payments, swapping, ramp quotes and orders, and bridging happen in your app through the SDK or the Server API. The gateway configures and reads them.
- **Change anything about a user's access.** No tool touches passkeys, sessions, recovery codes, member invites or roles, or signer-rotation grants. A leaked token cannot take over or lock out an account.
- **Move money out of the app.** No tool withdraws from the distribution vault or moves credits between your account and its apps: both need your dashboard session.
- **Fund Solana or Polygon test wallets.** Use the faucets in [Chains and networks](#chains-and-networks).
- **Accept terms.** The app-custody terms for ramps are accepted in the dashboard.

---

## Resources and prompts

Clients that read MCP resources can load:

| URI | Content |
|---|---|
| `pollar://applications` | The applications the token can access (JSON) |
| `pollar://applications/{id}` | One application's detail record (JSON) |

And two prompts:

| Prompt | Arguments | Does |
|---|---|---|
| `onboard_application` | `name?` | Creates an application and walks it through every "Get started" step to ready |
| `audit_application` | `application_id` | Audits an application's readiness, wallets, API keys, enabled assets and recent activity |

---

## REST reads

The same token also reads a few endpoints over plain HTTP, with `Authorization: Bearer pat_...`:

```
GET https://mcp.api.pollar.xyz/v1/applications
GET https://mcp.api.pollar.xyz/v1/applications/{id}
GET https://mcp.api.pollar.xyz/v1/applications/{id}/wallets
GET https://mcp.api.pollar.xyz/v1/applications/{id}/wallets/{publicKey}/balances
GET https://mcp.api.pollar.xyz/v1/applications/{id}/transactions
GET https://mcp.api.pollar.xyz/v1/applications/{id}/users
```

The token's scopes apply the same way as for the tools.

---

## Confirmation behavior

Clients that support MCP tool annotations use them to decide when to prompt:

- **Reads and creates run automatically**, including `fund_testnet_wallet` and `ensure_wallet_funded`, which are idempotent Test mode top-ups.
- **Tools marked Asks first prompt for confirmation**: edits that overwrite or remove existing state, and tools that spend funds (`fund_user_wallet`, `activate_asset_trustlines`, `retry_ramp_order`).

---

## Connect a client

Replace `pat_...` with your token in every example.

**Claude Code**

```bash
claude mcp add --transport http pollar https://mcp.api.pollar.xyz/mcp --header "Authorization: Bearer pat_..."

claude mcp get pollar   # verify it was installed
```

**Claude Desktop / Cursor / Windsurf / Cline**: add a `mcpServers` entry (config files: Claude Desktop `claude_desktop_config.json`, Cursor `~/.cursor/mcp.json`, Windsurf `~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "pollar": {
      "type": "http",
      "url": "https://mcp.api.pollar.xyz/mcp",
      "headers": { "Authorization": "Bearer pat_..." }
    }
  }
}
```

**VS Code (GitHub Copilot)**: add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "pollar": {
      "type": "http",
      "url": "https://mcp.api.pollar.xyz/mcp",
      "headers": { "Authorization": "Bearer pat_..." }
    }
  }
}
```

**Clients that only support stdio**: bridge to the HTTP endpoint with `mcp-remote`:

```json
{
  "mcpServers": {
    "pollar": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.api.pollar.xyz/mcp", "--header", "Authorization: Bearer pat_..."]
    }
  }
}
```

After editing the config, restart the client. Once connected it should list the Pollar tools (`whoami`, `list_applications`, ...).

---

## Example prompts

With the gateway connected, you can ask an agent things like:

- *"Create a Pollar app called Campus Pay, enable Solana and give me a publishable API key."* -> `create_application` + `update_chains` + `create_api_key`
- *"Enable devnet USDC on app `...`."* -> `get_token_metadata` + `enable_asset` with `chain: SOLANA`
- *"List my Pollar apps and tell me which ones are ready to use."* -> `list_applications` + `check_application_readiness`
- *"Fund the Stellar testnet global wallet for app `...` if it isn't funded yet."* -> `ensure_wallet_funded`
- *"Add `https://staging.myapp.com` to app `...`'s allowed domains."* -> `update_application_domains` (the client confirms first)
- *"Which ramp routes can my users take to cash out in Colombia?"* -> `list_ramp_routes` with `direction: OFFRAMP`
- *"How many credits does app `...` have left, and what used them this month?"* -> `get_application_credits` + `get_application_usage`

---

## Security

- A PAT is as sensitive as a password: never commit it to version control; store it in your client's secret config.
- Grant the minimum scopes a client needs, and restrict the token to specific apps when possible.
- Set an expiry for short-lived or shared tokens, and revoke any token you suspect is exposed from **Personal Access Tokens** in the dashboard.
