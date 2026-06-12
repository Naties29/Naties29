# Nate — Blue Eyes Security

Independent Web3 security auditor — Solidity (EVM) and Rust (Stellar/Soroban).
Accounting, precision, and invariant bugs: the class of finding that has to survive
an executable proof of concept before it reaches a report.

**13+ paid contest placements · 1× 1st place · 6× top-10 · 8× top-25** — across Code4rena and Sherlock, competing as [PolarizedLight](https://audits.sherlock.xyz/watson/PolarizedLight) (team on Code4rena) and solo as [@Auditor_Nate](https://code4rena.com/@Auditor_Nate).

**Site:** [blueeyessec.com](https://blueeyessec.com) · **X:** [@auditor_nate](https://x.com/auditor_nate) · **Code4rena:** [@Auditor_Nate](https://code4rena.com/@Auditor_Nate) / [@PolarizedLight](https://code4rena.com/@PolarizedLight) · **Sherlock:** [PolarizedLight](https://audits.sherlock.xyz/watson/PolarizedLight)

Every public engagement links to its report, submission, or contest page. Private
engagements appear as REDACTED rows — protocol type, stack, and date shown; client
identity withheld by agreement (clients can verify on request).

---

## Timeline — all engagements, newest first

| Completed | Engagement | Type | Platform | Protocol / Stack | Result |
|---|---|---|---|---|---|
| Jun 2026 | **REDACTED** | Hybrid security private audit (NDA) | Direct | Cross-chain bridge — core EVM contracts · Solidity | Report private |
| Apr 2026 | MoneTrix | Contest — QA | Code4rena | Stablecoin yield layer (Hyperliquid) | **A-grade QA report** ([submission](https://code4rena.com/audits/2026-04-monetrix/submissions/S-1012)) |
| Apr 2026 | LayerZero — Stellar Endpoint | Contest — QA | Code4rena | Cross-chain messaging · Soroban/Rust | **A-grade QA report** ([submission](https://code4rena.com/audits/2026-04-layerzero-stellar-endpoint/submissions/S-1188)) |
| Nov 2025 | Swafe | Contest — QA | Code4rena | Keyless access / identity | B-grade QA report ([submission](https://code4rena.com/audits/2025-11-swafe/submissions/S-926)) |
| Nov 2025 | Megapot | Contest — QA (team) | Code4rena | Lottery / jackpot | **A-grade QA report** ([submission](https://code4rena.com/audits/2025-11-megapot/submissions/S-688)) |
| Sep 2025 | Super DCA Liquidity Network | Contest | Sherlock | DCA liquidity network · Uniswap V4 hooks · Solidity | **18th · valid High** ([contest](https://audits.sherlock.xyz/contests/1171)) · [writeup + fork PoC](findings/super-dca-high.md) |
| Sep 2025 | Monad | Contest — QA | Code4rena | Layer 1 (parallel-execution EVM) | B-grade QA report ([submission](https://code4rena.com/audits/2025-09-monad/submissions/S-826)) |
| Aug 2025 | Morpheus | Contest — team | Code4rena | AI agent infrastructure | **6th place** |
| Jul 2025 | **REDACTED** | Hybrid security private audit (NDA) | Direct | Liquid staking (LST) · Solidity | Report private |
| Jul 2025 | **REDACTED** | Hybrid security private audit (NDA) | Direct | Uniswap V4 hook library · Solidity | Report private |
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

**23 published QA reports** across Code4rena contests, including A-grades for
MoneTrix, LayerZero — Stellar Endpoint, and Megapot (team). Linked submissions in
the timeline above; report files added under [`reports/`](reports/) where available.

---

## Private engagements (NDA) — hybrid security private audits

AI-assisted analysis combined with manual review and operator judgment — the same
methodology behind the public results above. Client identities withheld by agreement.

| Completed | Protocol type | Stack | Result |
|---|---|---|---|
| Jun 2026 | REDACTED — Cross-chain bridge (core EVM contracts) | Solidity | Report private |
| Jul 2025 | REDACTED — Liquid staking (LST) | Solidity | Report private |
| Jul 2025 | REDACTED — Uniswap V4 hook library | Solidity | Report private |

---

## Protocols helped secure (contest credits)

Phi · Reserve Protocol · Ronin Network · Axelar Network · Chakra Chain · Morpheus ·
Flex Perpetuals · Virtuals Protocol · Blackhole · Megapot · Concrete · Lambo.win ·
TraitForge · Super DCA · DODO · Monad · Swafe · MoneTrix · LayerZero (Stellar)

---

## Engage

Fixed-scope audits with a fixed quote at scoping — [blueeyessec.com](https://blueeyessec.com).
Direct line: [@auditor_nate](https://x.com/auditor_nate).
