---
format: md
---
<!-- RO modification: Trust Management -->
<!-- RO modification: Trust Management -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Trust Management in the RO Wallet Ecosystem

## Overview

This section provides comprehensive guidance on trust in the RO Wallet
Ecosystem. Whether you are an issuer deciding which attestation type to use, a
relying party integrating with Wallets, or a developer implementing trust
validation, you will find the relevant information here.

Trust between participating parties is a fundamental prerequisite for a
functioning RO Wallet Ecosystem. This trust is based on eIDAS regulations,
centralized trust lists, and certifications of technical implementations.

![Trust](../../../figures/trust-level0.png)

Figure: High-level overview of trust in the ecosystem

---

## Credentials Overview

### Scope and Design Dimensions

eIDAS defines a framework for interoperable digital credentials within the
European Digital Identity ecosystem. Credential types differ primarily along the
following design dimensions:

- **Credential Provider**: the legal and organizational entity responsible for
  issuance and lifecycle management.

- **Level of Assurance (LoA)** : the confidence level associated with identity
  proofing, issuance, and authentication, aligned with eIDAS assurance concepts
  (Low, Substantial, Qualified, High).

- **Legal Effect** : the regulatory recognition and evidentiary value of the
  credential across member states.

These dimensions are combined into two main credential families: **Personal
Identification Data (PID)** and **Electronic Attestations of Attributes (EAA)**.

### Credentials Families

#### Personal Identification Data (PID)

<!-- RO modification: Trust Management -- PID description: reference to the notified eID system replaced by the PID Provider (DGEP) and the RO PID Rulebook -->
PID credentials represent core identity data of a person and are issued by the
PID Provider (DGEP) in line with the
[RO PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid). They form the foundational identity layer within the
European Digital Identity Wallet. PID is distinct from EAAs in that it focuses
on core identity establishment.

#### Electronic Attestations of Attributes (EAA)

EAAs represent verifiable statements about one or more attributes of a subject
(natural or legal person). Attributes may relate to status, qualifications,
rights, or characteristics derived from authentic sources.

EAAs may be further extended depending on issuer qualification, assurance level,
trust model, and legal recognition into two additional types:

- Qualified Electronic Attestations of Attributes (QEAA), representing a
  specialized form of EAA.
- Public Electronic Attestations of Attributes (Pub-EAA), representing another
  specialized form of EAA.

Across the EAA family, the following baseline principles apply:

- Attribute data must be traceable to an issuer and connected to a user.
- Integrity and authenticity must be cryptographically verifiable.

---

## Navigation Guide

| If you want to...                                         | Start here                                                                                       |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Understand trust models and choose an attestation type    | [Trust Overview and Decision Guide](./decision-guide.md)                                         |
| Learn about PID specific trust requirements               | [Trust in PID Issuance and Presentation](./trust_pid_issuance_presentation.md)                   |
| Learn about EAA trust requirements         | [Trust in EAA Issuance and Presentation](./trust_eaa_issuance_presentation.md)                   |
| Learn about QEAA/Pub-EAA trust requirements                | [Trust in QEAA and Pub-EAA Issuance and Presentation](./trust_q_pub_eaa_issuance_presentation.md) |
| Design EAAs: formats, signatures, revocation              | [EAA Design Section](../../features/EAA/index.md)                                                            |
| Implement trust validation (roles, trust lists, certs)    | [Trust Validation Overview](./trust-validation.md)                                               |
| Understand the Romanian national trust infrastructure (planned update) | [National RO Wallet Trust List Publication Procedure](./national-trust-list.md) |
| Understand RP registration and authentication             | [Wallet Relying Party Authentication](./wallet-relying-party-authentication.md)                  |
| Understand how users are protected from excessive requests | [Overasking Protection](./overasking-protection.md)                                              |

---

## Reading Paths

### For Issuers

1. Start with the [Decision Guide](./decision-guide.md) to understand which attestation type fits your use case
2. Read the specific trust requirements for your attestation type:
   - [PID](./trust_pid_issuance_presentation.md) for identity providers
   - [EAA](./trust_eaa_issuance_presentation.md) for standard attestations
   - [QEAA/Pub-EAA](./trust_q_pub_eaa_issuance_presentation.md) for qualified/public attestations
3. Review [Trust Validation](./trust-validation.md) for technical implementation details

### For Relying Parties

1. Start with [Wallet Relying Party Authentication](./wallet-relying-party-authentication.md) for registration requirements
2. Review [Trust Validation](./trust-validation.md) to understand how to validate credentials
3. Consult the [Decision Guide](./decision-guide.md) to understand which attestation types to accept

### For Developers

<!-- RO modification: Trust Management -- links to the archived Wallet Attestation and OID4VC Protocol Integration flows replaced by links to live chapters; the archive is not published -->
1. Start with [Trust Validation](./trust-validation.md) for the technical architecture
2. See the [Wallet Attestation section](./trust-validation.md#wallet-attestation) and the [EAA Issuance Flow](../../features/EAA/EAA-Issuance-OpenID4VC.md) for implementation details
3. Review [Trust in PID Issuance and Presentation](./trust_pid_issuance_presentation.md) and [Trust in EAA Issuance and Presentation](./trust_eaa_issuance_presentation.md) for certificate usage during issuance and presentation
4. Review [Status Management](../trust/status-management.md) for revocation handling

### For Trust Infrastructure Operators

<!-- RO modification: Trust Management -->
1. Read the [National RO Wallet Trust List Publication Procedure](./national-trust-list.md) to understand the Romanian national trust infrastructure (planned update: the page will be completed in a future release)
2. Understand the roles, architecture, and publication requirements for maintaining national trust lists (planned update)
3. Review the root of trust and certificate management procedures
