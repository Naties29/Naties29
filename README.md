# Auditor_Nate — Blue Eyes Security

Hybrid security engineer and founder of Blue Eyes Security. I audit Solidity (EVM) and Rust (Solana / SVM, Stellar / Soroban) smart contracts, and I specialize in RWA tokenization and DeFi.

- **Contracted auditor for Cyfrin.** 11 private audits since June 2026.
- **Invite-only researcher in Pashov Audit Group private hunts.** 10 hunts, with **1st place overall** in a 2026 lending + vault hunt.
- **26 private engagements**: 11 Cyfrin, 10 Pashov, 2 Shieldify, and 3 earlier private reviews.
- **150+ findings reported since 2024**: 3 High, 17 Medium, 133 Low / Info / QA.
- **Public contests**: 1st place at Code4rena Ronin, 6 top-10 finishes and 27 published QA reports. I compete as [PolarizedLight](https://audits.sherlock.xyz/watson/PolarizedLight) on a team and as [@Auditor_Nate](https://code4rena.com/@Auditor_Nate) solo.

AI tooling I built myself runs on every engagement. The models propose; I decide validity and severity, and every High and Medium carries a proof of concept that shows the harm.

**Site:** [blueeyessec.com](https://blueeyessec.com) · **X:** [@auditor_nate](https://x.com/auditor_nate) · **Code4rena:** [@Auditor_Nate](https://code4rena.com/@Auditor_Nate) / [@PolarizedLight](https://code4rena.com/@PolarizedLight) · **Sherlock:** [PolarizedLight](https://audits.sherlock.xyz/watson/PolarizedLight)

Private work is under NDA, so each private audit below shows the **protocol type, stack and date only**. No protocol names are given. Cyfrin audits are team efforts, so their result is the final report's total. Every public contest links to its report, submission or contest page.

---

## Private audits — 2026, newest first

| Date | Firm | Protocol type | Stack | Role / result |
|---|---|---|---|---|
| Nov – Dec 2026 | Cyfrin | RWA — tokenized real-estate positions, delivery-versus-payment settlement | Solidity | In progress |
| Nov – Dec 2026 | Pashov (invite-only) | RWA platform — liquid locker and gauge rewards | Solidity | In progress |
| Nov – Dec 2026 | Shieldify | Multi-chain market-maker pool, LP yield and treasury | Solidity | Reported 1 High, 4 Medium, 2 Low; judging pending |
| Nov 2026 | Cyfrin | RWA — deployed tokenized-fund contracts with cross-chain bridges | Solidity | Report: 43 findings — 7 Medium, 14 Low, 22 Info |
| Nov 2026 | Pashov (invite-only) | Cross-chain order settlement (diff review) | Solidity | **Valid Medium** |
| Oct – Nov 2026 | Cyfrin | DeFi — token launchpad on Uniswap v4 hooks | Solidity | Report: 43 findings — 5 Medium, 22 Low, 16 Info; fix review |
| Oct 2026 | Pashov (invite-only) | Lending protocol + tokenized vault (two-part hunt) | Solidity | **1st place overall** |
| Oct 2026 | Pashov (invite-only) | Intent-based lending and order filling | Solidity | 3 valid Lows |
| Oct 2026 | Cyfrin | RWA — on-chain compliance policy engine | Rust / Solana | Final report delivered |
| Sep 2026 | Cyfrin | RWA — tokenized-asset routing program | Rust / Solana | Report: 2 Info |
| Sep 2026 | Pashov (invite-only) | Stablecoin reserves | Solidity | **Valid Medium** + 2 valid Lows |
| Sep 2026 | Cyfrin | Staking and governance | Solidity | Report: 20 findings — 1 Medium, 2 Low, 16 Info, 1 Gas |
| Sep 2026 | Pashov (invite-only) | Yield tokenization | Solidity | **Valid Medium** |
| Sep 2026 | Cyfrin | RWA — tokenized fund, deployment-diff review (first of its kind) | Solidity | Report: 15 findings — 3 Low, 12 Info |
| Aug – Sep 2026 | Shieldify | RWA vault + off-chain bridge, keeper and indexer services | Solidity, TypeScript | **20 of the 32 final-report findings are mine, including 4 of the 5 Mediums** |
| Aug 2026 | Cyfrin | RWA — vault registrar and token access control | Rust / Solana | Final report delivered |
| Aug 2026 | Pashov (invite-only) | ERC-7540 asynchronous tokenized vault | Solidity | Completed |
| Aug 2026 | Pashov (invite-only) | RWA price oracle | Solidity | Completed |
| Aug 2026 | Pashov (invite-only) | Vault manager — multi-asset, gold-backed assets | Solidity | 2 valid findings |
| Jul 2026 | Cyfrin | Yield oracle integration | Rust / Solana | Final report delivered |
| Jul 2026 | Cyfrin | Price oracle | Rust / Solana | Final report delivered |
| Jul 2026 | Pashov (invite-only) | ve-tokenomics and gauge governance | Solidity | 3 valid findings |
| Jun – Jul 2026 | Cyfrin | Marketplace | Rust / Solana (SVM) | Final report delivered |

**Coverage:** RWA tokenization and compliance · tokenized funds · cross-chain bridges · lending · vaults (ERC-4626 / ERC-7540) · yield tokenization · stablecoin reserves · oracles · staking, governance and ve-tokenomics · order settlement · Uniswap v4 hooks · market makers.

---

## Earlier private reviews (2025)

| Completed | Protocol type | Stack | Result |
|---|---|---|---|
| Jul 2025 | Liquid staking (LST) | Solidity | Report private |
| Jul 2025 | Uniswap v4 hook library | Solidity | Report private |
| Jun 2025 | Cross-chain bridge — core EVM contracts | Solidity | Report private |

---

## Public contests, newest first

| Completed | Engagement | Type | Platform | Protocol / Stack | Result |
|---|---|---|---|---|---|
| Apr 2026 | MoneTrix | Contest — QA | Code4rena | Stablecoin yield layer (Hyperliquid) | **A-grade QA report** ([submission](https://code4rena.com/audits/2026-04-monetrix/submissions/S-1012)) |
| Apr 2026 | LayerZero — Stellar Endpoint | Contest — QA | Code4rena | Cross-chain messaging · Soroban/Rust | **A-grade QA report** ([submission](https://code4rena.com/audits/2026-04-layerzero-stellar-endpoint/submissions/S-1188)) |
| Nov 2025 | Swafe | Contest — QA | Code4rena | Keyless access / identity | B-grade QA report ([submission](https://code4rena.com/audits/2025-11-swafe/submissions/S-926)) |
| Nov 2025 | Megapot | Contest — QA (team) | Code4rena | Lottery / jackpot | **A-grade QA report** ([submission](https://code4rena.com/audits/2025-11-megapot/submissions/S-688)) |
| Sep 2025 | Super DCA Liquidity Network | Contest | Sherlock | DCA liquidity network · Uniswap V4 hooks · Solidity | **18th · valid High** ([contest](https://audits.sherlock.xyz/contests/1171)) · [writeup + fork PoC](findings/super-dca-high.md) |
| Sep 2025 | Monad | Contest — QA | Code4rena | Layer 1 (parallel-execution EVM) | B-grade QA report ([submission](https://code4rena.com/audits/2025-09-monad/submissions/S-826)) |
| Aug 2025 | Morpheus | Contest — team | Code4rena | AI agent infrastructure | **6th place** |
| Jun 2025 | DODO Cross-Chain DEX | Contest | Sherlock | Cross-chain DEX | 46th · **valid Medium** ([contest](https://audits.sherlock.xyz/contests/991)) |
| May 2025 | Blackhole | Contest — team | Code4rena | DEX / liquidity hub (Avalanche) | **4th place · 1 Medium (authored solo)** ([contest](https://code4rena.com/audits/2025-05-blackhole)) |
| Feb 2025 | Virtuals Protocol | Contest — team | Code4rena | AI agents | 35th · **1 Medium** ([report](https://code4rena.com/reports/2025-04-virtuals-protocol)) |
| Dec 2024 | Flex Perpetuals | Contest — team | Code4rena | Perpetuals | **4th place · 1 Medium** ([report](https://code4rena.com/reports/2024-12-flex-perpetuals)) |
| Dec 2024 | Lambo.win | Contest — team | Code4rena | Token launchpad | 13th |
| Nov 2024 | Concrete | Contest — team | Code4rena | DeFi liquidity metalayer | Participated |
| Oct 2024 | Ronin | Contest — team | Code4rena | Bridge / network · Uniswap V3 fork | **1st place 🥇 — top-scored QA report** (contest-wide: zero valid H/Ms) ([report](https://code4rena.com/reports/2024-10-ronin) · [QA report](https://github.com/code-423n4/2024-10-ronin-findings/issues/81)) |
| Aug 2024 | Axelar Network | Contest — team | Code4rena | Cross-chain messaging | **9th place** |
| Aug 2024 | Chakra | Contest — team | Code4rena | Bitcoin settlement layer | Participated |
| Aug 2024 | Phi | Contest — team | Code4rena | Onchain identity / credentials | Participated |
| Aug 2024 | TraitForge | Contest — solo | Code4rena | NFT / gaming | **Valid High (H-06, selected for report)** ([report](https://code4rena.com/reports/2024-07-traitforge) · [submission](https://github.com/code-423n4/2024-07-traitforge-findings/issues/213)) |
| Jul 2024 | Reserve Core | Contest — team | Code4rena | Stablecoin / RWA | **7th place** |

Team rows = Team PolarizedLight; all other rows = solo as @Auditor_Nate.

---

## Credited findings — linked to the published reports

| Finding | Severity | Engagement | Links |
|---|---|---|---|
| Reward donation hijacking via missing pool whitelist (HIGH-2) — duplicate Uniswap V4 pools with identical tokens but different fee/tickSpacing hijack 100% of community reward donations | High | Super DCA Liquidity Network (Sherlock, Sep 2025) | [full writeup + fork PoC](findings/super-dca-high.md) · [gist](https://gist.github.com/Naties29/ae8bbde830c3dacdb958006b12467b29) |
| `mintToken()`, `mintWithBudget()`, and `forge()` fail due to wrong modifier in `EntropyGenerator.initializeAlphaIndices()` (H-06 — selected for report, upgraded by judge) | High | TraitForge (Code4rena, Aug 2024, solo) | [report](https://code4rena.com/reports/2024-07-traitforge) · [submission](https://github.com/code-423n4/2024-07-traitforge-findings/issues/213) |
| Medium finding — authored solo within the team entry | Medium | Blackhole (Code4rena, May 2025, team) | [contest](https://code4rena.com/audits/2025-05-blackhole) |
| Gateway will send reverted funds to wrong address due to insufficient revert message validation | Medium | DODO Cross-Chain DEX (Sherlock, Jun 2025) | [contest](https://audits.sherlock.xyz/contests/991) |
| Missing slippage protection in `AerodromeDexter.sol` `swapExactTokensForTokens()` (M-01, also found by) | Medium | Flex Perpetuals (Code4rena, Dec 2024, team) | [report](https://code4rena.com/reports/2024-12-flex-perpetuals) |
| Missing slippage protection on buy and sell (M-02, also found by) | Medium | Virtuals Protocol (Code4rena, team) | [report](https://code4rena.com/reports/2025-04-virtuals-protocol) |

---

## QA / low-severity reports

**27 published QA reports** across Code4rena contests, including A-grades for
MoneTrix, LayerZero — Stellar Endpoint, and Megapot (team). Linked submissions in
the contest table above; report files added under [`reports/`](reports/) where available.

---

## Protocols helped secure (public contest credits)

Phi · Reserve Protocol · Ronin Network · Axelar Network · Chakra Chain · Morpheus ·
Flex Perpetuals · Virtuals Protocol · Blackhole · Megapot · Concrete · Lambo.win ·
TraitForge · Super DCA · DODO · Monad · Swafe · MoneTrix · LayerZero (Stellar)

---

## Engage

Fixed-scope Solidity and Rust audits with one fixed quote at scoping: [blueeyessec.com](https://blueeyessec.com).
Direct line: [@auditor_nate](https://x.com/auditor_nate).
