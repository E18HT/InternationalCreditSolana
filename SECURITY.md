# Security Policy

## Supported Versions and Scope

As at the date of this policy, International Credit is in pre-development. No smart contracts have been deployed to Solana mainnet and no user funds are at risk through this repository's contents.

This Security Policy applies to:

- The contents of this repository (documentation and project-level materials)
- Future sub-repositories for ICT, ICD, ICG, AUDD-PHPC SDK, and AUDD-PHPC dashboard once those are published
- Any future Solana mainnet deployments of ICT, ICD, or ICG

This Security Policy does not apply to:

- AUDD (operated by AUDC Pty Ltd) — security concerns with AUDD should be directed to AUDC directly
- PHPC (operated by Betur, Inc. / Coins.ph) — security concerns with PHPC should be directed to Coins.ph directly
- XAUT0 (operated by Tether) or cbBTC (operated by Coinbase Custody Trust) — security concerns should be directed to those entities
- Chainlink Proof of Reserve oracle infrastructure — security concerns should be directed to Chainlink Labs
- Third-party applications or integrations that use IC smart contracts or the AUDD-PHPC SDK — security concerns should be directed to the third party

## Reporting a Vulnerability

If you believe you have discovered a security vulnerability in any of the components covered by this policy, please report it privately through the channels below. **Do not** disclose security vulnerabilities publicly through GitHub Issues, social media, or other public channels until the vulnerability has been assessed and remediated.

### How to report

Please email a description of the vulnerability to the contact address in the project README. Include:

1. A clear description of the vulnerability
2. Steps to reproduce, where applicable
3. The potential impact as you understand it
4. Any proposed mitigations or fixes you have identified
5. Your preferred method of contact for follow-up

If you wish to use PGP for sensitive disclosures, a PGP key will be published in this repository once smart-contract deployment is underway. Until then, please indicate in your initial email whether you would like to establish an encrypted channel.

### What to expect

You can expect the following response from the IC team:

1. **Acknowledgement** within three business days of receipt.
2. **Initial assessment** within ten business days, including our preliminary view on severity, scope, and whether the report falls within the scope of this policy.
3. **Remediation plan** within a reasonable timeframe proportionate to severity, with regular updates.
4. **Public disclosure**, if appropriate, made in coordination with the reporter.

### Scope of the coordinated disclosure

We ask that reporters:

- Allow a reasonable period for remediation before any public disclosure
- Do not exploit the vulnerability beyond what is necessary to demonstrate the issue
- Do not use the vulnerability to access, modify, or destroy data belonging to the IC project or any user
- Do not publicly disclose the vulnerability until remediation has been completed or a disclosure date has been agreed

We will:

- Treat reporters with respect
- Not take legal action against good-faith security researchers who comply with this policy
- Credit reporters in public disclosures unless the reporter requests otherwise
- Work collaboratively on disclosure timing and wording

## Bug Bounty

IC does not operate a formal bug bounty program as at the date of this policy. A bug bounty program will be established and published in this repository following the initial deployment of IC smart contracts to Solana mainnet and the completion of the initial security audit.

Until a formal bounty program exists, the IC team may, at its sole discretion, provide recognition, reference, or a discretionary award to reporters of significant vulnerabilities. This is a courtesy, not an entitlement, and does not constitute a contractual obligation.

## Audit Status

No IC smart contracts have been audited as at the date of this policy. No IC smart contracts are deployed to Solana mainnet as at the date of this policy.

The pre-deployment security audit will be conducted by a tier-one Solana security firm as a Phase 1 roadmap milestone (see the project README and the IC Whitepaper v3.0 for the roadmap). Audit reports will be published in this repository following completion.

## Questions

For questions about this Security Policy that are not vulnerability reports, please open a GitHub Discussion (once enabled) or contact the project through the channels listed in the README.

---

*Last updated: April 2026*
