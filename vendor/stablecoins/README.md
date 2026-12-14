# Vendor — reference stablecoin implementations

This directory collects the source of several production stablecoins, used as reference points for the comparison with [CMTAT](https://github.com/CMTA/CMTAT) (see [`SUMMARY.md`](./SUMMARY.md) for the feature-by-feature comparison).

Two kinds of source are described here:

* **Git submodules** — upstream repositories, pinned to a commit (see `../../.gitmodules`).
* **Etherscan verified source** — the verified source of a deployed implementation, read on Etherscan for the three issuers that publish no repository (CoinVertible, EURR, USDT). It is **not stored in this repository**: open it from the implementation address. These are snapshots of implementation contracts, not full repos.

| Directory | Issuer / token(s) | Kind | Pinned at |
| --- | --- | --- | --- |
| [`stablecoin-evm`](#circle--stablecoin-evm) | Circle — USDC, EURC | submodule | `fc85788` (2026-08-12) |
| [`paxos-token-contracts`](#paxos--paxos-token-contracts) | Paxos — USDP, USDG, PYUSD, PAXG | submodule | `674ac10` (v2.1.0+3, 2026-07-29) |
| [`monerium-smart-contracts`](#monerium--monerium-smart-contracts) | Monerium — EURe, GBPe, USDe, ISKe | submodule | `514bee7` (v2.0.0+24, 2025-08-21) |
| [`frontier-stable-token`](#wyoming--frontier-stable-token) | Wyoming Stable Token Commission — FRNT, wFRNT | submodule | `f8aa140` (untagged, 2026-04-30) |
| [CoinVertible](#coinvertible--etherscan-source) | Société Générale FORGE — CoinVertible (EURCV, USDCV) | Etherscan verified source | impl. [`0xdd97c532…`](https://etherscan.io/address/0xdd97c532fe49726111d0db1a34982128cd24a200#code) |
| [EURR](#bridge--eurr-etherscan-source) | Bridge Building (Stripe) — EURR, the Revolut Euro | Etherscan verified source | token [`0xb6De5eAb…`](https://etherscan.io/address/0xb6de5eabb9ffaf853235a6b96886fb87f73400a8#code), registry [`0x73531fc8…`](https://etherscan.io/address/0x73531fc88a2a537c668f17cd1b1117c45c15185d#code) |
| [USDT](#tether--etherscan-source) | Tether — USDT | Etherscan verified source | [`0xdac17f95…`](https://etherscan.io/address/0xdac17f958d2ee523a2206206994597c13d831ec7#code) |

For each Etherscan source the address is the **implementation** contract whose verified source was read on 2026-08-26 — not necessarily the address users interact with. The file paths in the sections below are those of the verified-source tab on Etherscan.

---

## Circle — `stablecoin-evm`

Upstream: <https://github.com/circlefin/stablecoin-evm> · License Apache-2.0 · Solidity 0.6.12 Contracts behind **USDC** and **EURC** on EVM chains. Hardhat + Foundry.

The token is a versioned implementation chain behind a legacy admin-upgradeability proxy: `FiatTokenV1 → V1_1 → V2 → V2_1 → V2_2`.

Main files:

| Path | Role |
| --- | --- |
| `contracts/v1/FiatTokenV1.sol` | Core token: ERC-20, `masterMinter`, per-minter allowances, `mint`/`burn`, owner |
| `contracts/v1/FiatTokenProxy.sol` | The deployed entrypoint (transparent `AdminUpgradeabilityProxy`) |
| `contracts/v1/Blacklistable.sol` | `blacklister` role, `blacklist` / `unBlacklist` |
| `contracts/v1/Pausable.sol`, `Ownable.sol` | `pauser` role, ownership |
| `contracts/v1.1/Rescuable.sol` | `rescuer` role — pulls **foreign** ERC-20s stuck on the token contract |
| `contracts/v2/FiatTokenV2.sol` | Adds EIP-2612 `permit` + EIP-3009 (`transferWithAuthorization`) |
| `contracts/v2/FiatTokenV2_1.sol` | Un-blacklists the contract itself, minor fixes |
| `contracts/v2/FiatTokenV2_2.sol` | Blacklist packed into the balance slot (gas), dynamic EIP-712 domain (chain-id safe), `symbol` update |
| `contracts/v2/EIP2612.sol`, `EIP3009.sol`, `EIP712.sol` | Signature-based flows, ERC-1271 aware via `util/SignatureChecker.sol` |
| `contracts/v2/FiatTokenUtil.sol` | Helper to batch several `transferWithAuthorization` in one tx |
| `contracts/v2/NativeFiatTokenV2_2.sol` | Variant where the token doubles as the chain's native coin |
| `contracts/v2/celo/*` | Celo variant (`FiatTokenCeloV2_2`) + fee-currency adapter |
| `contracts/minting/MasterMinter.sol`, `MintController.sol`, `Controller.sol` | Off-token contract that decentralises minter management (controller → minter) |
| `contracts/v2/upgrader/*` | Atomic upgrade helpers (`V2Upgrader`, `V2_1Upgrader`, `V2_2Upgrader`) |
| `doc/tokendesign.md` | **Best entry point** — the design rationale |
| `doc/bridged_USDC_standard.md` | Requirements for third-party bridged USDC |
| `doc/masterminter.md`, `upgrade.md`, `v2.2_upgrade.md`, `celo.md` | Operational docs |

## Paxos — `paxos-token-contracts`

Upstream: <https://github.com/paxosglobal/paxos-token-contracts> · License MIT · Solidity 0.8.28 Contracts behind **USDP**, **USDG** (Global Dollar), **PYUSD** (PayPal USD) and **PAXG** (Paxos Gold).

Two architectures coexist: a plain implementation (`PaxosTokenV2`) for USDP/PYUSD/PAXG, and a diamond-style *facet* architecture (`PaxosTokenClaimableRewards`) for USDG's auto-compounding yield.

Main files:

| Path | Role |
| --- | --- |
| `contracts/PaxosTokenV2.sol` | Shared token core: ERC-20, pause, freeze, batch transfers, permit + EIP-3009 |
| `contracts/PaxosTokenClaimableRewards.sol` | USDG core: rebasing/auto-compounding balances, fallback dispatch to facets |
| `contracts/stablecoins/USDP.sol`, `PYUSD.sol`, `USDG.sol`, `PAXG.sol` | Thin per-token contracts (name/symbol/decimals + `_authorizeUpgrade`) |
| `contracts/SupplyControl.sol` | **Separate contract** owning mint/burn rights; `SUPPLY_CONTROLLER_ROLE` with optional rate limits |
| `contracts/lib/RateLimit.sol` | Sliding-window mint/burn rate limiting |
| `contracts/lib/Roles.sol` | All role constants, with a note on which ones can redirect funds |
| `contracts/facets/TokenAdminFacet.sol` | `pause`, `freeze`/`unfreeze` (+ batch), `wipeFrozenAddress`, `reclaimToken` |
| `contracts/facets/TokenExtensionsFacet.sol` | `permit`, `transferWithAuthorization` (+ batch), `receiveWithAuthorization`, `cancelPermits` |
| `contracts/facets/ClaimableRewardsFacet.sol` | Reward claiming per payout group |
| `contracts/facets/MultiplierMgmtFacet.sol`, `PayoutGroupFacet.sol` | Yield multiplier curves and payout-group registration |
| `contracts/lib/SharesLib.sol`, `MultiplierGrowthLib.sol` | Shares math and period-aligned compounding |
| `contracts/BaseStorage.sol`, `BaseStorageV3.sol`, `ClaimableRewardsStorageV3.sol` | Storage layouts shared by proxy + facets |
| `contracts/lib/EIP2612.sol`, `EIP3009.sol`, `ECRecover.sol` | Signature flows (ERC-1271 supported) |
| `contracts/zeppelin/AdminUpgradeabilityProxy.sol` | Legacy proxy still used by the older tokens |
| `contracts/archive/*` | Superseded implementations (`PaxosTokenV1`, `PAXGImplementation`, `USDGv2`) |
| `timelock-controller/` | Timelock used to gate admin operations |
| `docs/CLAIMABLE_REWARDS_README.md` | Deep-dive on the USDG rewards system |
| `docs/PAXG_V2_UPGRADE.md` | PAXG V1 → V2 migration |
| `audits/` | Halborn, Zellic and Trail of Bits reports (PDF) |

## Monerium — `monerium-smart-contracts`

Upstream: <https://github.com/monerium/smart-contracts> · License Apache-2.0 · Solidity 0.8.x Contracts behind the MiCA-licensed e-money tokens **EURe / GBPe / USDe / ISKe**. Foundry + Hardhat. One shared implementation, four ERC-1967 (UUPS) proxies, one shared blacklist validator.

Main files:

| Path | Role |
| --- | --- |
| `src/Token.sol` | The V2 implementation: `ERC20PermitUpgradeable` + UUPS + mint allowance + system roles, `recover()` |
| `src/SystemRoleUpgradeable.sol` | The 3-tier model: `owner` (2-step ownable) → `admin` → `system` |
| `src/MintAllowanceUpgradeable.sol` | Per-`system`-account mint allowance with a global cap |
| `src/IValidator.sol` | Transfer-hook interface called on every `transfer`/`transferFrom` |
| `src/BlacklistValidatorUpgradeable.sol` | The shipped validator: `ban` / `unban`, shared across the four tokens |
| `src/ControllerToken.sol` | Compatibility shim so the V2 proxy can drive the V1 `TokenFrontend` (`*_withCaller` functions, ERC-677 `transferAndCall`) |
| `src/controllers/{Ethereum,Gnosis,Polygon}ControllerToken.sol` | Per-chain controller variants |
| `src/v2_1_0/*` | V2.1.0 controller implementations |
| `src/BatchMint.sol` | One-shot helper to migrate V1 balances into a V2 token |
| `docs/tokendesign.md` | **Best entry point** — roles, issuing/redeeming, fund recovery |
| `docs/version2.md`, `migrating_V1_to_V2.md`, `permit.md`, `DeploymentPlaybook.md` | Design & ops docs |
| `audits/` | Three Ackee Blockchain reports (v1.1.0, v1.2.1, v2.0.0) |
| `holders-main.csv`, `holders-sepolia.csv` | Holder snapshots used by the V1 → V2 migration |

## Wyoming — `frontier-stable-token`

Upstream: <https://github.com/wyostable/frontier-stable-token> · License AGPL-3.0-or-later · Solidity 0.8.22 The **Wyoming Stable Token (FRNT)** and its yield-bearing wrapper **wFRNT** (<https://stabletoken.wyo.gov/>, Ethereum `0x5e817f2abccb9095585d26c2a3ce234a440574fc`). Built on **Fireblocks' ERC-20F** and wired for cross-chain with **LayerZero OFT** (hub/spoke).

> Note: the Commission announced a migration from LayerZero to **Chainlink CCIP** in August 2026 ([press release](https://www.prnewswire.com/news-releases/wyoming-stable-token-commission-migrates-to-chainlink-ccip-for-enhanced-operational-security-302854502.html)). This snapshot still reflects the LayerZero architecture.

Main files:

| Path | Role |
| --- | --- |
| `contracts/FrontierERC20F.sol` | FRNT / spoke-chain wFRNT — `ERC20F` + `ADAPTER_ROLE`, 6 decimals |
| `contracts/FrontierVault.sol` | Hub-chain ERC-4626 vault issuing the yield-bearing wFRNT |
| `contracts/FrontierOFTAdapter.sol` | Hub adapter for wFRNT — **lock/unlock** (burning would corrupt vault yield math) |
| `contracts/FrontierOFTAdapterMintAndBurn.sol` | Adapter for FRNT and spoke wFRNT — **mint/burn** |
| `contracts/fireblocks/ERC20F.sol` | Fireblocks base: UUPS, `ERC20Permit`, `Multicall`, roles (`UPGRADER`, `PAUSER`, `CONTRACT_ADMIN`, `MINTER`, `BURNER`, `RECOVERY`, `SALVAGE`) |
| `contracts/fireblocks/library/DenyList.sol` | The `FrontierAccessRegistry` implementation — deny-list semantics |
| `contracts/fireblocks/library/AccessRegistrySubscriptionUpgradeable.sol` | Hook that queries the registry before mint/transfer/receive |
| `contracts/fireblocks/library/SalvageUpgradeable.sol` | `salvageERC20` / `salvageGas` |
| `contracts/fireblocks/library/PauseUpgradeable.sol`, `RoleAccessUpgradeable.sol` | Pause + role plumbing |
| `programs/oft/` | The **Solana** (Anchor) OFT program — `send`, `lz_receive`, peer config, fee withdrawal |
| `deployments/` | Deployed addresses per chain (ethereum, arbitrum, base, optimism, polygon, avalanche, hedera, solana + testnets) |
| `layerzero-mainnet.config.ts`, `layerzero-testnet.config.ts`, `consts/` | DVN / enforced-options / multisig wiring |
| `tasks/` | Hardhat tasks driven through Fireblocks custody |

## CoinVertible — Etherscan source

**CoinVertible** (EURCV / USDCV), issued by Société Générale FORGE.

* Product page: <https://www.sgforge.com/product/coinvertible/>
* Implementation: <https://etherscan.io/address/0xdd97c532fe49726111d0db1a34982128cd24a200> since the upgrade of 2026-11-18; its verified source is identical to the previous implementation, <https://etherscan.io/address/0xF4ccC80C4b831A0d8d1414F2ACa82a3D760Ff05B>, except for the three `immutable` operator addresses.
* Proxies (entrypoints / tokens): EURCV <https://etherscan.io/token/0x5F7827FDeb7c20b443265Fc2F40845B715385Ff2>, USDCV <https://etherscan.io/token/0x5422374B27757da72d5265cC745ea906E0446634>

Solidity 0.8.22, UUPS upgradeable, OpenZeppelin 4.x upgradeable vendored alongside.

| Path | Role |
| --- | --- |
| `contracts/smartCoin/SmartCoin.sol` | The token: ERC-20 + `mint`, `burn`, `wipeFrozenAddress`, redemption-address routing, gated `upgradeTo` |
| `contracts/smartCoin/ISmartCoin.sol` | Documented token interface (the transfer semantics are described here) |
| `contracts/smartCoin/AccessControlUpgradeable.sol` | The three-operator model: `registrar`, `operations`, `technical` — each role transfer is **2-step** (`accept*Role`) |
| `contracts/smartCoin/IAccessControl.sol` | `freeze` / `unfreeze` (batch), `pause`, `authorizeImplementation`, `add/removeRedemptionAddresses` |
| `contracts/smartCoin/SmartCoinDataLayout.sol`, `AccessControlDataLayout.sol` | Explicit storage layouts |
| `@openzeppelin/contracts-upgradeable/**` | Vendored OZ dependencies as flattened by Etherscan |
| `abi.json` | ABI of the implementation |

Notable design points: a transfer to a registered *redemption address* is silently rerouted to the `registrar` and emits `RedemptionStarted`; upgrades are two-step (`authorizeImplementation` by the registrar/operations, then `upgradeTo` by the `technical` operator); `pause` stops everything except registrar `mint`/`burn`.

## Bridge — EURR, Etherscan source

**EURR**, the euro stablecoin Revolut distributes in the EEA, issued by **Bridge Building, a Stripe company**. Solidity ^0.8.24, OpenZeppelin 5.3.0, UUPS.

* Product announcement: <https://www.revolut.com/en-SE/blog/post/revolut-stablecoins-eurr-eea/>
* Proxy (the token users hold): <https://etherscan.io/token/0x8e9c32A536Ab623a2e0e9961BcE6F5fe7504e084>, symbol `EURR`, name "Revolut Euro", as listed by its issuer Bridge Building S.A. on <https://reserves.bridge.xyz/eurr> (with Polygon, Solana and Tempo deployments not analysed here). The ticker EURR is also used by StablR's euro stablecoin, <https://etherscan.io/token/0x50753cfaf86c094925bf976f218d043f8791e408>: identify Revolut's token by this proxy address.
* Implementation: <https://etherscan.io/address/0xb6de5eabb9ffaf853235a6b96886fb87f73400a8>
* Token address taken from [CoinGecko](https://www.coingecko.com/en/coins/revolut-euro)

| Path | Role |
| --- | --- |
| Token `0xb6De5eAb…` | The token implementation; the paths below are those of its verified source |
| `src/v3/StablecoinTemplateV3.sol` | The token: `wrap` / `unwrap` over a reserve-ledger ERC-20, legacy `mint` / `burn`, `burnFromBlockedAddress`, `completeMigrationToWrapped` |
| `src/v3/StablecoinTemplateV3Base.sol` | Roles, pause, the `IAuthRegistry` lookups (`isBlocked`, `isMintRecipient`), `maxSupply`, policy-id setters, `_update` guard, `_authorizeUpgrade` |
| `src/v3/StablecoinTemplateV3Storage.sol` | EIP-7201 namespaced storage plus a transient-storage slot for the temporary-unblock flag |
| `src/v3/StablecoinTemplateV3ErrorsAndEvents.sol` | Custom errors and events |
| `src/utils/IERC20Mintable.sol` | Interface of the reserve-ledger token the wrapper holds |
| `dependencies/auth-registry-1/src/IAuthRegistry.sol` | `isAuthorized(policyId, user)` — the whole external compliance surface |
| `AuthRegistry.sol` in the source of registry `0x73531fc8…` | The registry implementation: typed policies, policy chaining, per-policy admins |
| `dependencies/@openzeppelin-*-5.3.0/**` | Vendored OZ dependencies as flattened by Etherscan |
| `abi.json` | ABI of the implementation |

Notable design points. The contract is named a **template**, and behaves as one: the same code is parameterised by a reserve-ledger address, an auth registry and a decimals value rather than being written per currency. It is a **wrapper**, not a plain mint/burn token — `wrap` pulls reserve-ledger tokens from the caller and mints 1:1, `unwrap` burns and returns them, so the backing is held in the contract rather than attested off-chain. Direct `mint` / `burn` still exist but are disabled for good once an admin calls `completeMigrationToWrapped()`, which asserts that the reserve balance already equals `totalSupply()`. Compliance is entirely external: every check is `AUTH_REGISTRY.isAuthorized(policyId, account)`, with separate policy ids for transfers and for mint recipients, both swappable by the admin — the storage layout still holds `__DEPRECATED_blockedList` and `__DEPRECATED_mintRecipientList` from before that move. `maxSupply` caps issuance in-token. `PAUSER_ROLE` and `UNPAUSER_ROLE` are separate, and `_revokeRole` refuses to remove the last admin.

The registry is captured alongside the token, so the policies are readable rather than inferred. Each policy carries a `PolicyType` of `WHITELIST` or `BLACKLIST`, and `isAuthorized` returns `policyType == WHITELIST` for a listed account and `policyType == BLACKLIST` for an unlisted one — so the same token code screens as an allowlist or a blocklist purely according to the policy id its admin points at. Policies may name a same-typed `parentPolicyId`, and a miss in the child falls through to the parent recursively, which allows hierarchies of lists. Ids `0` and `1` are reserved as always-reject and always-allow. The registry itself has no owner or roles: `createPolicy` is open to anyone, and each policy is administered by the address named at creation.

## Tether — Etherscan source

**USDT**, issued by Tether. Single-file, non-upgradeable, Solidity 0.4.17.

* Address: <https://etherscan.io/address/0xdac17f958d2ee523a2206206994597c13d831ec7>

| Path | Role |
| --- | --- |
| `TetherToken.sol` | The whole token in one file — Solidity **0.4.17**, non-standard ERC-20 (no return values) |
| `abi.json` | ABI |

Notable design points: `SafeMath`, `Ownable`, `Pausable` and `BlackList` inlined; a *fee* mechanism (`basisPointsRate` / `maximumFee`, set via `setParams`, currently 0); `destroyBlackFunds` burns a blacklisted balance; `issue` / `redeem` for supply control (owner only, no separate minter role); and a `deprecate(address)` "upgrade" that forwards every ERC-20 call to a successor contract instead of using a proxy. `onlyPayloadSize` guards against the short-address attack.

---

## See also

* [`SUMMARY.md`](./SUMMARY.md) — feature-by-feature comparison across all of the above, with CMTAT.
* `../../cmtat/` — CMTA's `cmtat-analysis` workspace, holding the CMTAT repositories as nested submodules (`EVM/CMTAT`, `EVM/RuleEngine`, `EVM/Rules`, `EVM/utility/` for CMTAT-Factory and SnapshotEngine, `EVM/cross-chain-bridge/CMTAT-LayerZero`, `confidentiality/CMTAT-Confidential`).
