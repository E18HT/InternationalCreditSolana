# Contributing to International Credit

Thank you for considering a contribution to International Credit. This document sets out how contributions are received, reviewed, and incorporated.

## Scope of Accepted Contributions

### Currently Accepted

- Improvements to documentation (README, architectural docs, integration guides)
- Bug reports and feature requests through GitHub Issues
- Community translations of documentation and educational content
- Third-party reviews, analyses, or discussion of the IC architecture and the IC Governance Constitution

### Currently Not Accepted

- Contributions to the core smart contracts for ICT, ICD, or ICG (see "Core Smart Contract Policy" below)
- Proposals that would affect ICT operational parameters, the ICG Constitution's non-amendable provisions, or MOEL's operational decisions (see the IC Governance Constitution for the scope of what may be decided by governance and what is out of scope)

### Will Be Accepted Once Live

- Contributions to the AUDD-PHPC monitoring dashboard (once published under the Superteam Australia grant scope)
- Contributions to the AUDD-PHPC TypeScript SDK (once published)
- Community-authored educational content for community publication channels
- Integrations with other Solana protocols and applications

## How to Contribute

### 1. Open an Issue First (for non-trivial changes)

Before submitting a pull request for a non-trivial change, please open a GitHub Issue describing the proposed change and the motivation. This avoids wasted work on changes that are out of scope or that conflict with planned work.

Trivial changes (typo corrections, formatting fixes, obvious documentation improvements) may be submitted directly as pull requests without an issue.

### 2. Fork and Branch

Fork the relevant repository. Create a feature branch from `main` with a descriptive name, for example `docs/add-vasp-integration-guide` or `dashboard/fix-poolview-chart`.

### 3. Make Your Change

Keep changes focused. A single pull request should address a single issue or a single logical improvement. Large changes spanning multiple concerns should be split into multiple pull requests.

For documentation changes, write in clear, professional English. Prefer plain language over jargon. Check for accuracy against the IC Whitepaper and the IC Governance Constitution as authoritative sources.

### 4. Submit a Pull Request

Open a pull request against `main`. The pull request description should include:

- A summary of the change
- A link to the related Issue (if applicable)
- A description of any testing performed
- Any breaking changes or migration notes

### 5. Review

A core contributor will review your pull request within five working days. Review feedback may request changes before merging. Please respond to feedback within a reasonable timeframe; pull requests that remain stale for more than 30 days may be closed.

## Core Smart Contract Policy

Pre-audit contributions to the core smart contracts for ICT, ICD, and ICG are not accepted during the procurement and audit phase. The contracts are being developed by a selected engineering partner under a specific procurement process to ensure audit integrity and the integrity of the regulatory analysis that depends on specific on-chain behaviour.

Following deployment and initial security audit, the core smart contracts will be published under MIT License and contribution will open under a formal review process that will include:

- Code review by the engineering partner
- Re-audit of non-trivial changes before deployment to mainnet
- Separate contribution standards appropriate to a deployed financial instrument

## Code of Conduct

The IC community is committed to a respectful, inclusive, professional collaboration environment.

- Treat other contributors with respect. Personal attacks, harassment, and discrimination are not tolerated.
- Critique ideas and code, not people. Make discussions constructive.
- Be welcoming to newcomers. Remember that others may not share your prior context.
- Respect the regulatory and legal context in which IC operates. Contributions that encourage non-compliant behaviour by users are out of scope.

Violations of this Code of Conduct may result in a contributor being asked to step back from the community. Serious or repeated violations may result in a permanent ban from the project's repositories and communication channels.

## Licence Implications

By submitting a contribution, you confirm that:

- Your contribution is your own work or you have the right to submit it
- You grant Magnum Opus Enterprises Limited the right to use, modify, and distribute your contribution under the MIT License (or, for contracts post-audit, the same)
- You are not aware of any third-party claims or conflicts that would prevent the contribution from being licensed under the MIT License

## Questions

For questions about contributing that are not covered by this document, please open a GitHub Discussion (once enabled) or contact the project through the channels listed in the README.

---

*Last updated: April 2026*
