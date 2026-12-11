---
format: md
---
<!-- RO modification: EAA Overview -->
# Electronic Attestations of Attributes (EAA)

## Overview

<!-- RO modification: EAA Overview -- "non-qualified EAA" where non-qualified EAAs are meant (TS 11 4.3.1) -->
Electronic Attestations of Attributes (EAA) are verifiable digital credentials
that attest to attributes of a person or entity. Unlike the Personal
Identification Data (PID), which is tightly regulated and issued only by
designated government authorities, **non-qualified EAAs can be issued by anyone**—public
bodies, private companies, associations, or any organization with relevant data.

This openness is by design: the RO Wallet Ecosystem aims to enable a broad
range of use cases, from government-issued qualifications to loyalty cards,
membership credentials, and professional certifications.

<!-- RO addition: EAA Overview -- registration in the Member State of establishment -->
To interact with the RO Wallet, however, every attestation provider is a
wallet-relying party: it registers with the registrar of the Member State where
it is established (in Romania, the WRP Registrar (STS), in the National
Register of Wallet Relying Parties (RNBP)), declaring the services it offers
and the attestation types it intends to issue, and holds an access certificate
(WRPAC) and a registration certificate (WRPRC). See the
[Trust Validation Overview](../../ecosystem-concepts/trust/trust-validation.md).

<!-- RO addition: EAA Overview -- phases referenced, not restated -->
!!! info "EAA in the RO Wallet"
    The RO Wallet is introduced in phases; which attestations each phase covers
    is set out in the
    [scope of the RO Wallet Architecture Documentation](https://ministerul-afacerilor-interne.github.io/rowallet-documentation/latest/architecture-concept/01-scope/01-scope.html).

    The certificate of domicile, which DGEP issues from RNEP, is a PubEAA
    ([Romanian Certificate of Domicile Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-domicile-address-rb)).

<!-- RO modification: EAA Overview -- "non-qualified EAA" where non-qualified EAAs are meant (TS 11 4.3.1) -->
!!! warning "Issuance vs. acceptance"
    While anyone can technically issue a non-qualified EAA, **relying parties decide which
    issuers they trust**. This decision is based on trust lists that authorize
    specific issuers for specific credential types. An EAA from an unauthorized
    issuer will be rejected during verification.

    <!-- RO modification: EAA Overview -->
    For qualified EAAs (QEAAs), issuers must be listed as qualified trust
    service providers in a national eIDAS Trusted List, which the Commission
    references in the EU List of Trusted Lists (EU LoTL). PubEAA providers are
    listed in the EU PubEAA Providers List. For non-qualified EAAs, scheme-specific trust
    lists define authorized issuers.
    See [Catalogue of Attestations](./catalog-of-attestations.md) for how credential
    types reference their trust anchors.

<!-- RO modification: EAA Overview -- less absolute: categories of EAAs may also differ in their technical and security requirements -->
!!! info "Key principle"
    Different categories of EAAs may share the same technical formats and
    fundamental structure, while differing in their **legal standing**,
    applicable regulatory requirements and trust frameworks.

---

## Examples of EAAs

EAAs can represent virtually any verifiable attribute. Common categories include:

| Category                 | Examples                                                        |
| ------------------------ | --------------------------------------------------------------- |
| **Professional**         | Medical license, bar admission, pilot certificate, teacher ID   |
| **Educational**          | University diploma, professional certification, training badge  |
| **Membership**           | Club membership, association card, library card                 |
| **Employment**           | Employee badge, contractor credential, corporate access card    |
| **Health**               | Vaccination record, organ donor status, disability attestation  |
| **Financial**            | Bank account ownership, credit status, insurance coverage       |
| **Access & Entitlement** | Public transit pass, event ticket, building access credential   |
| **Commercial**           | Loyalty card, subscription status, age verification for retail  |

---

## Credentials Are Technically Uniform

<!-- RO modification: EAA Overview -- "non-qualified EAA" where non-qualified EAAs are meant (TS 11 4.3.1) -->
All credentials in the RO Wallet Ecosystem—whether PID, non-qualified EAA, QEAA, or PubEAA—share
the same fundamental structure:

| Component       | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| **Claims**      | The actual attribute data (name, status, qualification, etc.) |
| **Metadata**    | Credential type, issuer identifier, validity period           |
| **Signature**   | Cryptographic proof of issuer authenticity and data integrity |
| **Key binding** | Mechanism linking the credential to the holder                |

The differences between credential types lie in:

<!-- RO modification: EAA Overview -- national eIDAS Trusted List instead of "EU Trusted List" -->
- **Who may issue** (anyone vs. qualified trust service providers vs. public
  authorities)
- **Legal effect** (contractual vs. document-equivalent evidentiary value)
- **Liability regime** (scheme-based vs. statutory)
- **Trust anchor** (scheme governance vs. national eIDAS Trusted List or EU
  PubEAA Providers List)

For guidance on choosing the appropriate credential type, see the
[Trust Decision Guide](../../ecosystem-concepts/trust/decision-guide.md).

---

## eIDAS Is One Framework Among Others

The eIDAS regulation provides a comprehensive legal framework for digital
credentials in Europe. However, it is not the only framework:

<!-- RO modification: EAA Overview -- VICAL expanded as in ISO/IEC 18013-5 Annex C (Verified Issuer Certificate Authority List), and named as one possible trust mechanism -->
- **ISO/IEC 18013-5** defines the mobile driving licence (mDL) independently of
  eIDAS, with a decentralized PKI trust model that can use VICAL (Verified
  Issuer Certificate Authority List)
- **W3C Verifiable Credentials** provide a format specification without
  prescribing a specific legal framework
- **Domain-specific schemes** (banking, healthcare, education) may define their
  own trust rules

The RO Wallet Ecosystem acknowledges this reality:

<!-- RO modification: EAA Overview -- legal recognition of the mDL depends on the applicable legislation, not on compliance with ISO/IEC 18013-5 -->
- Credentials can be technically valid without being eIDAS-regulated
- The mDL is a prime example: it operates under an ISO-based technical
  framework rather than eIDAS qualified status, while its legal recognition for
  driving purposes depends on the applicable legislation
- Relying parties may accept credentials based on scheme trust rather than
  eIDAS trust lists

!!! tip "Practical implication"
    When designing an EAA, first determine whether eIDAS qualification is
    actually required for your use case. For many scenarios, a well-designed EAA provides sufficient trust at lower cost and complexity.

---

## Section Overview

This section provides comprehensive guidance for designing and implementing EAAs:

<!-- RO modification: EAA Overview -- issuance and presentation flows added to the table -->
| Document                                                 | Purpose                                                |
|----------------------------------------------------------| ------------------------------------------------------ |
| [Credential Anatomy](./credential-anatomy.md)            | Common mechanisms: signatures, revocation, key binding |
| [Design Recommendations](./design-recommendations.md)    | Best practices for well-made EAAs                      |
| [Attribute Catalogues](./catalog-of-attestations.md)     | Registry and discovery of credential types             |
| [EAA Issuance Flow](./EAA-Issuance-OpenID4VC.md)         | Example issuance flows with OpenID4VCI                 |
| [EAA Presentation Flow](./EAA-Presentation-OpenID4VC.md) | Example presentation flows with OpenID4VP              |

For trust-related aspects (who to trust, which attestation type to use), see the
[Trust section](../../ecosystem-concepts/trust/index.md).

<!-- Removed in RO Wallet -- links to the EAA issuance and presentation flows, now in the Section Overview table -->
