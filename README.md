# International Credit

![Status](https://img.shields.io/badge/status-pre--development-yellow)
![Chain](https://img.shields.io/badge/chain-Solana-9945FF)
![License](https://img.shields.io/badge/license-MIT-green)
![Primary Market](https://img.shields.io/badge/primary%20market-Philippines-blue)

> Solana-native tokenised hard-asset platform with direct AUDD-PHPC settlement for the Australia-Philippines corridor.

International Credit (IC) delivers tokenised hard-asset exposure through three interlocking instruments: a static-weight gold-bitcoin vault token (ICT), a Solana Attestation Service identity credential family (ICD), and a separate governance token with constitutionally-limited scope (ICG). The platform's primary market focus is the Philippines, accessed through partnerships with Bangko Sentral ng Pilipinas licensed Virtual Asset Service Providers, with direct AUDD-PHPC settlement eliminating USD intermediation in the Australia-Philippines remittance corridor.

---

## Table of Contents

- [Overview](#overview)
- [Core Instruments](#core-instruments)
- [Architecture Highlights](#architecture-highlights)
- [Current Status](#current-status)
- [Repository Contents](#repository-contents)
- [Documentation](#documentation)
- [Partners](#partners)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Contact](#contact)

---

## Overview

IC is issued by **Magnum Opus Enterprises Limited (MOEL)**, a limited liability company incorporated in Apia, Independent State of Samoa. The platform is deployed on Solana and targets the Philippines as its primary distribution market, with secondary availability in additional jurisdictions subject to each jurisdiction's regulatory framework.

The core architectural choice — Solana as the primary chain — reflects the fact that Solana is the only major Layer 1 on which both AUDD (the regulated Australian dollar stablecoin, AFSL 700123) and PHPC (the BSP-sandbox-graduated Philippine peso stablecoin) are natively deployed. This enables direct AUD-PHP settlement in a single on-chain step, reducing remittance costs from 3-5% on traditional bank rails to 0.3-0.5% via direct AUDD-PHPC swap.

---

## Core Instruments

### ICT — International Credit Token

Static-weight, fully-reserved vault token representing a claim on a fixed 60/40 allocation to tokenised gold and tokenised bitcoin held in institutional custody.

| Property | Value |
|----------|-------|
| Allocation | 60% tokenised gold (XAUT0) / 40% tokenised bitcoin (cbBTC) |
| Rebalancing | None (static allocation) |
| AUM fee | 0.25% per annum, deducted from vault reserves |
| Yield | None (by design) |
| Reserves | Chainlink Proof of Reserve attested |
| Redemption | Net-asset-value basis |
| Standard | SPL Token-2022 with transfer hooks |

### ICD — International Credit Identity

Non-transferable identity credential family issued through the **Solana Attestation Service (SAS)**. Four tiers corresponding to regulatory categories across target jurisdictions.

| Tier | Purpose | Validity |
|------|---------|----------|
| ICD-Retail | Baseline KYC and AML verification | 3 years |
| ICD-Accredited | Accreditation under SEC 506(c), MiFID II, SFA, Corps Act 761G, SFO, UAE qualified investor | 1 year |
| ICD-Institutional | Entity KYC with FATF R24 beneficial ownership | 1 year |
| ICD-Jurisdictional | Composable geographic eligibility tagging | Tracks underlying tier |

ICD is not a fungible token. Issuance is uncapped and on-demand.

### ICG — International Credit Governance

Transferable SPL governance token for the International Credit Governance DAO. **Non-revenue-bearing.** Constitutional scope explicitly excludes all ICT operational parameters.

| Property | Value |
|----------|-------|
| Initial supply | 1,000,000,000 (fixed) |
| Voting mechanism | Dual-key: ICG balance + valid ICD-Retail or higher |
| Governance scope | Community Treasury, ecosystem grants, brand, governance process |
| Ring-fenced from | 60/40 allocation, AUM fee, vault reserves, oracle config, ICT/ICD schemas |
| Governing document | IC Governance Constitution v1.0 (non-amendable ring-fence) |

---

## Architecture Highlights

### Direct AUDD-PHPC Settlement

Solana is the only major L1 with native deployment of both AUDD (AUDC Pty Ltd, AFSL 700123) and PHPC (Coins.ph / Betur, Inc., BSP sandbox graduated July 2025). A dedicated AUDD-PHPC liquidity pool enables single-hop AUD-PHP swap without USD intermediation.

**Cost comparison for AUD 1,000 Australia-to-Philippines remittance:**

| Channel | Total cost | PHP received |
|---------|-----------|--------------|
| Traditional bank | 4-5% | ~40,900 |
| Western Union / Moneygram | 3-5% | ~41,000 |
| Wise / Remitly | 1-2% | ~42,400 |
| AUDD → USDC → PHPC | 0.6-1.0% | ~42,700 |
| **AUDD → PHPC direct** | **0.3-0.5%** | **~42,850** |

### Regulatory Architecture

ICT is designed for classification as a commodity-linked digital asset under applicable frameworks (GENIUS + CLARITY in the US, MiCA commodity path in the EU, BSP VASP framework in the Philippines). Key design choices supporting this classification:

- Static, non-rebalancing allocation
- No yield generation on vault assets
- Fixed fee rate (no discretionary fee management)
- Deterministic issuance and redemption mechanics
- No revenue claim by ICG or any governance body
- Constitutional ring-fence prevents governance interference with ICT operations

---

## Current Status

**Project phase: pre-development procurement**

- [x] Whitepaper v3.0 published (April 2026)
- [x] ICG Governance Constitution v1.0 drafted
- [x] AUDC sandbox onboarding complete (API certificates generated)
- [x] Multi-jurisdiction regulatory analysis complete (EU, US, UK, CH, SG, HK, JP, AU, PH and emerging markets)
- [x] Public project repository established
- [ ] Solana smart contract development partner selection (in progress)
- [ ] AUDDapt Round 1 grant outcome (expected May 2026)
- [ ] Superteam Australia grant application submission
- [ ] ICT and ICD SAS schema implementation
- [ ] Pre-deployment security audit
- [ ] Philippine legal opinion on ICT classification
- [ ] Solana mainnet deployment
- [ ] Coins.ph distribution partnership activation
- [ ] ICG token generation event (post-ICT mainnet stability)

> ⚠️ **Not yet audited. Not yet deployed to mainnet. Do not use in production.**

---

## Repository Contents

This repository is the umbrella reference for the International Credit project, initially hosting project-level documentation and overview material. Implementation code will be added to this repository or published to separate sibling repositories as the project moves into development.

**Expected contents as development progresses:**

| Component | Location (planned) | Purpose |
|-----------|-------------------|---------|
| Project overview (this README) | This repository root | High-level project reference and status |
| Documentation archive | `/docs` | Whitepaper, Constitution, supporting research |
| ICT contracts | `/ict-contracts` or sibling repo | Solana programs for ICT issuance, redemption, vault logic |
| ICD schemas | `/icd-schemas` or sibling repo | SAS schema definitions for the four ICD credential tiers |
| ICG governance contracts | `/icg-governance` or sibling repo | Voting contract and Community Treasury contract |
| AUDD-PHPC SDK | `/audd-phpc-sdk` or sibling repo | TypeScript SDK for direct AUDD-PHPC swap integration (Superteam AU grant scope) |
| AUDD-PHPC dashboard | `/audd-phpc-dashboard` or sibling repo | Public liquidity monitoring dashboard (Superteam AU grant scope) |

The final structure — monorepo versus multi-repo — will be determined in conjunction with the engaged smart-contract development partner based on tooling and deployment workflow preferences.

---

## Documentation

| Document | Status | Description |
|----------|--------|-------------|
| **IC Whitepaper v3.0** | Published (April 2026) | Full architectural and regulatory specification, Philippine market focus |
| **ICG Governance Constitution v1.0** | Draft | Governance charter for the ICG token and the International Credit Governance DAO |
| **Superteam AU Grant Application** | Drafted | Public tooling scope (dashboard, SDK, bilingual content, community workshops) |
| Technical architecture docs | Coming soon | Smart contract and SAS schema documentation |
| Integration guide for VASPs | Coming soon | BSP-licensed VASP onboarding and integration procedures |
| Developer quickstart | Coming soon | Building on IC: wallet integration, SDK usage, Solana Pay integration |

> The whitepaper, Constitution, and supporting documents are available on request through the contact channels below. Public release via this repository will follow the publication of the first smart contract implementations.

---

## Partners

| Role | Counterparty | Status |
|------|--------------|--------|
| AUDD issuer | AUDC Pty Ltd (AFSL 700123, Australia) | Sandbox onboarding complete |
| PHPC issuer / PH distribution | Betur, Inc. / Coins.ph (BSP-licensed VASP) | Engagement in progress |
| Tokenised gold custody | Tether Gold (XAUT0 via LayerZero) | Integration scope confirmed |
| Tokenised bitcoin custody | Coinbase Custody Trust (cbBTC) | Integration scope confirmed |
| Proof of Reserve oracle | Chainlink Labs | Integration scope confirmed |
| Smart-contract engineering | Solana-specialist firm | Procurement in progress |
| Security audit | Tier-one Solana security firm | To be appointed |
| Compliance operator | KYC provider with SAS integration | Evaluation underway |

---

## Contributing

Contributions are welcomed from the Solana ecosystem community. IC is committed to open-source development for all public-facing tooling components, including the AUDD-PHPC monitoring dashboard, the integration SDK, educational content, and community documentation.

**For public tooling (SDK, dashboard, docs):**

1. Fork the relevant sub-repository
2. Create a feature branch from `main`
3. Submit a pull request with a clear description of the change
4. A core contributor will review within 5 working days

**For core contracts (ICT, ICD, ICG):**

Pre-audit contributions to the core smart contracts are not accepted during the procurement and audit phase. The contracts are being developed by a selected engineering partner under a specific procurement process to ensure audit integrity. The contracts will be published as open-source under MIT License following deployment and audit, at which point contribution will open under a formal review process.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full contribution policy.

---

## Security

Security disclosures should be made through the following process:

1. **Do not** publicly disclose security issues through GitHub issues
2. **Email** security disclosures to the contact address in [SECURITY.md](./SECURITY.md)
3. **Allow** reasonable time for assessment and remediation before any public disclosure

A formal responsible disclosure policy, including PGP keys and a published bounty program, will be added following smart contract deployment and initial audit.

---

## License

The International Credit public tooling (AUDD-PHPC dashboard, SDK, documentation, community content) is licensed under the [MIT License](./LICENSE).

The ICT, ICD, and ICG smart contracts will be published under MIT License following deployment and audit.

The International Credit name, logos, product marks (ICT, ICD, ICG), and related brand assets are trademarks of Magnum Opus Enterprises Limited and are not licensed under the MIT License. Permission to use the marks is not granted by this repository.

The IC Whitepaper and the ICG Governance Constitution are published as information documents and are subject to the terms set out within each document.

---

## Contact

**Magnum Opus Enterprises Limited**
Apia, Independent State of Samoa

**Founder and CEO:** Oscar Netzler

For partnership inquiries including Solana-specialist development firms, regulated KYC operators, and BSP-licensed VASPs in the Philippines, please reach out through the contact channels above.

---

> *This repository is maintained by Magnum Opus Enterprises Limited. The International Credit project is a work in progress. Content, architecture, and timelines may change based on commercial, legal, and technical developments. Nothing in this repository constitutes an offer to sell securities, an offer to sell any other financial product, or an invitation to invest. Regulatory treatment of IC instruments varies by jurisdiction and is subject to independent legal opinion.*
