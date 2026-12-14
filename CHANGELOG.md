# CHANGELOG

Please follow [https://changelog.md](https://changelog.md) conventions.

This repository publishes documents rather than code, so the version numbers describe the analysis, not a deployable artefact.

## Semantic Version 2.0.0

Given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when a conclusion changes: a verdict is reversed, a comparison axis is redefined, or the document is restructured such that a reader of the previous version would be misled.
2. MINOR version when a token, a companion project or a comparison section is added, or when pinned sources are moved forward.
3. PATCH version for corrections, clarifications and editorial changes that leave the conclusions intact.

See [https://semver.org](https://semver.org)

## Type of changes

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [0.2.0] - 2026-12-14

Applies the external review of v0.1.0 and moves the CMTA sources forward to CMTAT v3.3.0, RuleEngine v3.0.0-rc7 and Rules v0.7.0.

### Fixed

- `README.md` corrections from a cell-by-cell check of every section against the pinned code.
  - CMTAT: 28 modules, not 25; mint and burn are not blocked by pause (only by deactivation), so the "allowed while paused" cells are now ✔ for Light, CMTAT and USDT; ERC-1404 and ERC-7802 are absent from Debt as well as Allowlist, and ERC-2771 from Permit, Debt and DebtEngine; Allowlist cannot attach a RuleEngine.
  - Light implements the token-side parts of ERC-3643, ERC-7943 and ERC-7551, not plain ERC-20 only.
  - Upgradeability: CMTAT-Factory deploys proxies only; `PROXY_UPGRADE_ROLE` exists only in the UUPS deployment version, other proxies are upgraded by the proxy admin or beacon owner; deactivation can be reverted by a proxy upgrade and requires a pause first.
  - Debt and DebtEngine store coupon terms but pay nothing; `RuleIdentityRegistry` screens CMTAT transfers through the RuleEngine; CMTAT-CCIP needs `CCIPModule` and mint/burn rights rather than ERC-7802; CMTAT-CCIP and CMTAT-LayerZero were built against earlier CMTAT releases.
  - Stablecoins: Wyoming seizes with `recoverTokens` and has nine roles; Monerium's seizure is a holder-signed `burn` and its token has no `CONTRACT_ID`; EURR's `wrap` mints without a role or cap and its `UNWRAPPER_ROLE` is unused; Paxos mints only to whitelisted recipients and its cross-chain audit covers LayerZero, not CCIP; USDT's `issue` / `redeem` ignore pause and `deprecate()` forwards six functions; EURR's policy chaining is a union of lists, not overrides.
  - Compiler versions, role counts, the §10 gap tables, a broken Aztec link and several symbols aligned with the code.

- `README.md` §3 and §9: since CMTAT v3.3.0 only the Snapshot, Debt and DebtEngine deployment versions can attach a SnapshotEngine (`SnapshotEngineModule` moved from `0_CMTATBaseCommon` to `0_CMTATBaseSnapshot`); in v3.0.0 every deployment version except Light could.

- `README.md` corrections from a full read.
  - §1.1 no longer calls CMTAT-Confidential a non-Solidity implementation (it is Solidity with Zama FHE), and lists Canton and Cardano with the non-EVM work instead of saying they are not used.
  - §6 no longer calls Light's baseline features "found in all stablecoins": Monerium has no pause.
  - §10.3 no longer says every reviewed stablecoin is tied to one bridge: CoinVertible issues separately on each chain.

- `README.md` §4: Monerium's `permit` is OpenZeppelin's ECDSA-only implementation; ERC-1271 serves only its signature-gated `burn` and `recover`, so its ERC-1271 cell is now ⚠ and §10.2 no longer lists it.
- `README.md` §8 no longer says Paxos rescues foreign tokens in the prose under the table, matching the table and §10.2.
- `README.md` §7 and §10.2: CoinVertible's two-step operator handover takes effect only through an upgrade to an implementation carrying the new operators, since the operators are `immutable`.
- `README.md` §10.3 repeats that CMTAT-Confidential's OpenZeppelin audit did not cover the underlying CMTAT library.

- `README.md` §4 no longer credits CMTAT `Permit` and Wyoming with ERC-1271: both inherit OpenZeppelin `ERC20Permit`, which verifies with `ECDSA.recover` only. ERC-1271 `permit` joins the §10.2 gaps; USDC and Paxos support it.
- `README.md` §8 and §10.2 no longer list Paxos as able to rescue foreign tokens: `reclaimToken` only sweeps the token's own balance held at its address.
- `README.md` §5: Monerium's `_maxMintAllowance` caps the value of one allowance, not the supply; the max-supply cell is now ✘.
- `README.md` §8: USDC's `version()` is the EIP-712 domain version and Wyoming's returns the initializer counter; both cells are now ⚠.
- `README.md` §9 and §10: all seven stablecoins are on more than one chain. CoinVertible's EURCV is issued separately on Ethereum, Solana, the XRP Ledger and Stellar, with no bridge; EURR runs on Ethereum and Polygon.
- `README.md` §10.4 no longer calls Light "the smallest deployment in the set": USDT's deployed bytecode is 10.8 KiB against Light's 11.3 KiB.
- `README.md` §10 internal contradictions resolved.
  - §10.1 credits EURR with a max-supply cap, as §5 does.
  - §10.4 adds EURR to the `permit` row.
  - §10.4 no longer says the comparable configuration matches USDC and Monerium "feature for feature", and no longer counts "four things" Light lacks.
- `README.md` §1.3: an Etherscan dump captures one implementation contract, or two for EURR.
- `README.md` §9: the non-EVM row now covers code in the vendored source only, so USDT is ✘ like the other tokens whose non-EVM code is not vendored here.

- `README.md` §4 no longer calls ERC-3009 "the one signature standard both Circle and Paxos ship": both also ship ERC-2612 `permit`.
- `README.md` §6 states the EURR policy-cycle risk precisely.
  - `_validateParentPolicy` blocks a policy naming itself as its parent but not a longer loop, and `isAuthorized` only climbs to the parent for an address not listed in the current policy.
  - A cycle therefore exhausts gas only for addresses listed in none of its policies — under a blacklist, nearly every holder — rather than failing every transfer, as v0.1.0 stated.
- `README.md` §6 describes ACE Lite as *replacing* the RuleEngine with the PolicyEngine; the v0.1.0 wording ("swaps the RuleEngine for the PolicyEngine") was misread in review as the reverse.
- `README.md` §8 says Monerium *could* use a beacon and Paxos *could not*; "Monerium qualifies" was misread in review as Monerium already having fleet upgrades.

### Added

- `README.md` §1.1: the version table lists CMTAT-Canton (`v0.1.0`, experimental), CMTAT-Cardano (`v0.2.0`) and `cpt-rwa-ch-cmta-reference` (`aec81d6`), and §10.3 names the commit CMTA recognised (`36cc71b`, release `1.0.0`) next to the pinned one.

- `README.md` §3 and §10.3: recomposing CMTAT is bounded by the 24 KiB contract-size limit; measured on the deployed bytecode of CMTAT's published v3.3.0 artifacts, Permit has 543 bytes to spare, UUPS 328, DebtEngine 75, ERC-1363 61 and HolderList 48, which is why a feature such as ERC-3009 needs its own deployment version.
- `README.md` §1.3 and `vendor/stablecoins/README.md` identify EURR and CoinVertible by full proxy address: the Revolut Euro proxy `0x8e9c32A5…e084` is distinct from StablR's euro stablecoin, which uses the same ticker.

- `README.md` §10.4 opens with a note that the proposed configurations are a starting point: they may change as CMTAT and the ecosystem evolve, depend on the use case and the jurisdiction, and are not legal or regulatory advice.

- `README.md` gains five Mermaid diagrams.
  - §3: how each companion project attaches to the token, and which ones Light can reach.
  - §5: the mint call sequence on CMTAT v3.3.0 and v3.0.0, showing why `RuleMintAllowance` needs v3.3.
  - §6: one transfer check in the five compliance designs compared, in two diagrams: the CMTA stack and the reviewed stablecoins.
  - §10.4: which deployment version a stablecoin issuer's needs lead to.

- `README.md` states how the seven stablecoins were chosen: production stablecoins on EVM chains whose contract source is public and whose issuer is regulated or a public body.
- `README.md` gains a "Possible next steps" section: regulatory mapping, gas benchmarks, more stablecoins, and the follow-up of the Halborn audit of RuleEngine and Rules.

- `README.md` lists the Canton and Cardano CMTAT work. The §9 non-EVM row no longer calls Canton external.
  - Canton: an experimental Daml reference implementation, `CMTAT-Canton` `v0.1.0`.
  - Cardano: the Cardano Foundation's `cpt-rwa-ch-cmta-reference` Aiken contracts. On 6 October 2026 CMTA's Expert Committee recognised them as a Recognized Smart Contract for tokenised shares, usable in lieu of the CMTAT reference implementation. No Witness Labs audited them, with the CIP-113 base layer out of scope; the pinned commit carries the recognised scripts.
  - `CMTAT-Cardano`: CMTA's equivalency assessments of the Cardano codebases.

- `README.md` §1.1 and §10.4 record the planned audit: Halborn audits the latest RuleEngine and Rules releases in December 2026, with fixes planned for January 2027; the pinned versions stay marked as unaudited.

- `README.md` §1.1 states the audit status of every pinned component: only CMTAT v3.0.0 has a formal audit, the recommended configuration (CMTAT v3.3.0, RuleEngine rc7, Rules v0.7.0) is unaudited, and CMTAT-Confidential's OpenZeppelin audit excluded the underlying CMTAT library. §10.4 repeats it.
- `README.md` §8 says what survives `deactivateContract()`: forced transfer and Light's forced burn stay available, so an enforcer can still sweep a frozen position.
- `README.md` §10.2 lists the two-step admin handover that Paxos, Monerium and CoinVertible have and the CMTAT token lacks.

- `README.md` §3.1 states that Light is not fully conformant with the CMTAT framework: it lacks `terms`, which the CMTAT specification lists among the mandatory functionalities; CMTA plans to add it to Light in v3.4.0. §2 and §10.4 carry the same caveat.
- `README.md` §5 warns that `RuleMintAllowance` needs CMTAT v3.3: on v3.0.0, the last audited release, `mint` reaches the rules without the minter's address and every mint passes.
- `README.md` §5 lists `RuleIssuanceCap`, new in Rules v0.7.0: a lifetime cap on cumulative issuance per token, which burns do not restore and which does not bound a single minter.

### Changed

- `README.md` §1.1: each project in the version table links to its GitHub repository.
- `README.md` §4: every standard in the first column of the token-standards table links to its specification (ERC-1404 to its GitHub issue, ERC-7551 to its Ethereum Magicians discussion, as CMTAT's documentation does).

- `README.md` §10.2 and §10.4: per-minter rate limiting is described as a quota that refills over time, the only part missing from `RuleMintAllowance`, which already bounds each minter as USDC's `minterAllowance` does.

- CoinVertible: EURCV and USDCV were upgraded on 2026-11-18 to implementation `0xdd97c532…`; its verified source is identical to the `0xF4ccC80C…` analysed except for the three `immutable` operator addresses. Links and pins now cite the new implementation, and the EURCV proxy (`0x5F7827FD…`) is listed next to USDCV's (`0x5422374B…`), which was previously labelled as CoinVertible's only proxy.

- `README.md` §9: the non-EVM row reads N.A. in the Light, CMTAT and Companion columns, which describe the EVM Solidity deployment versions; a note points to §10.3 for CMTAT's implementations on other chains.

- British spelling (`-ise`) throughout the deliverables; formal names such as Recognized Smart Contract and the CMTA Tokenized Shares certification mark keep theirs.

- `README.md` §1.3 states why the Wyoming comparison keeps the LayerZero design after FRNT's move to Chainlink CCIP: it remains a worked example of a LayerZero integration, the bridge CMTAT-LayerZero targets.

- **Breaking (paths):** the third-party sources move under one `vendor/` folder: `vendor-stablecoins/` → `vendor/stablecoins/` and `vendor-chainlink/` → `vendor/chainlink/`; links and paths in every document follow.
  - `README.md` no longer names the folder in its prose: §8, §10.3 and §10.4 say "the reviewed stablecoins", and §10.3 is retitled "CMTAT features no reviewed stablecoin has", which changes its anchor.
- The 12 CMTA submodules under `cmtat/` are replaced by one submodule, CMTA's `cmtat-analysis` workspace (`v0.1.0`, `20b8d6b`), which pins them as nested submodules; local paths move to `cmtat/EVM/…`, `cmtat/CMTAT-EXTEND/…`, `cmtat/confidentiality/…` and `cmtat/blockchain/…`.
  - `git submodule update --init --recursive` now fetches about 30 nested repositories, including standards repositories this analysis does not use.
- Pinned sources moved forward: CMTAT `v3.3.0-rc3` → `v3.3.0`, RuleEngine `v3.0.0-rc6` → `v3.0.0-rc7`, Rules `v0.6.0` → `v0.7.0`, private-CMTAT-aztec `61f4220` → `v0.5.0`+3 (`531d3ec`); the other CMTA pins are unchanged.
  - Between the two CMTAT pins the production code changes only in NatSpec and in one `EnumerableSet` call in `HolderListModule` (`at` → `pos`), so every CMTAT claim and cited line holds; the reported sizes of Standard and Permit grow to 22.6 and 23.5 KiB, and Light stays at 11.3 KiB.
  - RuleEngine's rule loop moves from `RuleEngineBase.sol:166` to `:169`; its behaviour is unchanged.
  - Rules now lists 17 rule contracts (15 rules plus ERC-3643 variants of `RuleMaxTotalSupply` and `RuleChainlinkPoR`); the README quotes none of the restriction codes v0.7.0 renumbered.

- New title, "Using CMTAT for Stablecoin Issuance", with a subtitle naming the seven issuers, Bridge included.
- The prose moves to a more formal register throughout, following the review: each section opens with a full sentence, run-in heads end with a colon, and "here" becomes "reviewed" where it refers to the stablecoins.
- Headings renamed: §1.2 "Third-party dependencies", §1.3 "Reviewed stablecoins", §2 "Implications: Light cannot use the companion contracts", §3 "The CMTA stack", §3.1 "What Light contains"; the §3 project table's column "What it owns" becomes "Description" and §10.4's "Cost of fixing it" becomes "Solution via CMTAT".
- "CMTA stack" and "CMTA ecosystem" are used consistently for the token together with its companion projects, since "CMTAT" alone names the token.
- Table cells that do not apply now read "N.A." instead of "—", and the symbol legend defines it; USDT's empty Roles cell now reads "single `owner`".
- "Variant" becomes "deployment version" for CMTAT builds; CMTAT-ACE and SnapshotEngine builds, which are not CMTAT deployment versions, are called builds or contracts.
- Em dashes used as parentheticals inside a sentence are replaced by colons, commas, semicolons or brackets; the dash remains only between a label and its description.
- "Out-of-band" is replaced by an explicit statement that the cross-chain stablecoins obtain deterministic addresses, if at all, through off-chain deployment processes.

### Removed

- **Breaking (paths):** the Etherscan copies of CoinVertible, EURR (token and `AuthRegistry`) and USDT are no longer stored in the repository: `vendor/stablecoins/cv_eth_…`, `eurr/` and `usdt_eth_…` are gone.
  - `README.md`, `vendor/stablecoins/README.md` and `SUMMARY.md` now cite each contract's verified source on Etherscan by implementation address, which any reader can open.
  - The file guides in `vendor/stablecoins/README.md` remain; their paths are those of Etherscan's verified-source tab.

## [0.1.0] - 2026-08-27

First release.

### Added

- `README.md` — a feature-by-feature comparison of the CMTAT standard against seven production stablecoins, across six tables: token standards and signature flows, supply control, compliance and enforcement, access control and governance, upgradeability and lifecycle, and yield, cross-chain and extras.
  - Each table splits CMTAT into three columns — `Light`, `CMTAT` and `Companion` — because a feature's availability depends on which variant is deployed and which companion project is wired alongside it.
  - The stablecoins analysed are Circle (USDC, EURC), Paxos (USDP, USDG, PYUSD, PAXG), Monerium (EURe, GBPe, USDe, ISKe), Wyoming (FRNT, wFRNT), SG-FORGE (CoinVertible), Bridge/Stripe (EURR) and Tether (USDT).
  - A gap analysis separating what the CMTA stack covers outside the token, what it does not provide at all, and what CMTAT has that no stablecoin here does.
- `stablecoin-doc-issue.md` — fourteen documented errors in CMTAT's own `doc/technical/stablecoin.md`, each with the quoted claim, the contradicting source, and a suggested fix.
- `vendor-stablecoins/README.md` — a guide to each vendored stablecoin codebase and the files that matter in it.
- `vendor-stablecoins/SUMMARY.md` — a stablecoin-to-stablecoin comparison that does not centre on CMTAT.
- `CLAUDE.md` and `AGENTS.md` — repository conventions and the evidence rules the analysis follows.
- Seventeen pinned submodules: the CMTAT stack under `cmtat/`, the stablecoin sources under `vendor-stablecoins/`, and Chainlink's ACE policy library under `vendor-chainlink/`.

### Notes on method

- Every claim is read from source pinned in this repository. Upstream documentation is not treated as evidence, and where a document and the code disagree, the code decides and the discrepancy is recorded.
- Claims that could not be verified against the tree are stated as unverified rather than asserted: contract sizes were not recompiled, and Benji and BUIDL are not vendored here.
- The analysis is a snapshot. Six of the seven stablecoins sit behind upgradeable proxies, so the deployed implementation can diverge from the pinned source without any change to this repository.
