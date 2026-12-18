---
format: md
---
<!-- RO modification: Designing Well-Made EAAs -->
<!-- RO modification: Designing Well-Made EAAs -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Designing Well-Made EAAs

## Overview

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
While signature and revocation mechanisms are not legally mandated for EAAs, a
well-designed EAA should incorporate them. This page provides recommendations
for creating EAAs that are secure, interoperable, and trustworthy.

!!! tip "Design principle"
    A well-designed EAA should look like a QEAA in its technical implementation,
    even if it does not carry the legal weight of one. In the RO Wallet every
    EAA carries an issuer signature, because the supported formats (SD-JWT VC,
    mdoc) require one, and it should be revocable unless it is short-lived.

---

## The Rulebook Concept

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
Every EAA type must be defined by a **rulebook** (also called an attestation
scheme) that specifies how the credential works. A provider either issues under
an existing rulebook or defines a new one together with the scheme owner. The
rulebook serves as:

- A **technical specification** for the credential's design
- A **trust framework** for relying parties to evaluate the credential
- A **governance document** defining issuer responsibilities

<!-- RO addition: Designing Well-Made EAAs -->
!!! info "Rulebooks in the RO Wallet Ecosystem"

    The [RO PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid)
    shows the expected structure of a national rulebook. The
    [Romanian Certificate of Domicile Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-domicile-address-rb)
    is an example of a Pub-EAA rulebook: it covers the certificate of
    domicile, a Pub-EAA issued by DGEP.

<!-- RO modification: Designing Well-Made EAAs -- the elements below are the fields of the machine-readable catalogue entry (SchemaMeta, ARF TS 11), not of the rulebook document -->
### Mandatory Catalogue Entry

The rulebook is registered in the
[Catalogue of Attestations](./catalog-of-attestations.md) with a
machine-readable entry (`SchemaMeta`, ARF TS 11) containing:

| Element              | Description |
| -------------------- | ----------- |
| `id`                 | Unique identifier (UUID) assigned by the catalogue |
| `version`            | Schema version, following SemVer |
| `rulebookURI`        | URI of the human-readable rulebook (an optional `#integrity` suffix may be added) |
| `supportedFormats`   | Which credential formats are supported (e.g. `dc+sd-jwt`, `mso_mdoc`) |
| `schemaURIs`         | Persistent, format-specific schema URIs |
| `trustedAuthorities` | Trust anchors for issuer verification: `frameworkType` `aki`, `etsi_tl` or `openid_federation` (see [Trust Anchor Definition](#trust-anchor-definition)) |
| `attestationLoS`     | Level of security at which the attestation is issued (`iso_18045_basic`, `iso_18045_enhanced-basic`, `iso_18045_moderate`, `iso_18045_high`); not the eIDAS level of assurance |
| `bindingType`        | Cryptographic binding required at issuance: `key`, `claim`, `biometric` or `none` |

### Further Rulebook Contents

- Applicable regulations and legal basis
- Issuer requirements and qualifications
- Verification procedures for relying parties
- Revocation policies and update frequencies
- Contact information and support channels

---

## Validity Period Design

The validity period balances security against usability:

| Longer Validity                   | Shorter Validity                  |
| --------------------------------- | --------------------------------- |
| ✅ Better user experience         | ✅ Lower risk of stale data       |
| ✅ Fewer reissuance interactions  | ✅ Faster response to changes     |
| ❌ Higher risk of outdated data   | ❌ More frequent user interaction |
| ❌ Longer exposure if compromised | ❌ Higher operational load        |

### Recommendations

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
- **Maximum validity:** set per attestation type in the rulebook, according to
  how often the attributes change; as a guideline, no more than 36 months, and
  never beyond the validity of the issuer's signing certificate
- **Match underlying evidence:** If the source document has a validity period,
  align with it
- **Enable updates:** re-query the authentic source at refresh; where underlying
  data must be retained, document in the rulebook what is kept, on what legal
  basis and for how long.
- **Automate where possible:** Implement automated update processes to reduce
  user burden

!!! info "Mental model"

    Treat EAAs as **credible digital copies** rather than permanent originals,
    unless you specifically implement long-term storage and validation
    capabilities.

---

## User Identification Requirements

How strongly must the issuer identify the user before issuance? This depends on
the credential's purpose and risk profile.

### Identification Levels

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
| Level              | Description | Use Cases |
| ------------------ | ----------- | --------- |
| **None**           | No identity verification required | Low-value credentials, loyalty cards |
| **Account-based**  | User has an existing account with 2FA; assurance is limited to the identity proofing done when the account was opened | Membership cards, subscriptions |
| **High-assurance** | PID presentation from an EUDI Wallet (LoA high) or eIDAS Art. 24 methods | Official documents, professional credentials |

### Documentation Requirements

The rulebook must specify:

- Which identification method is required
- The eIDAS level of assurance (low, substantial, high) achieved by that method
- Whether prior identification may be reused (and under what conditions)
- How identification evidence is stored (if at all), and for how long

---

## Attribute Verification

How does the issuer know the attributes are correct?

### Verification Approaches

| Approach             | Description                                       | Trust Level |
| -------------------- | ------------------------------------------------- | ----------- |
| **Self-attested**    | User provides information without verification    | Low         |
| **Document-based**   | User presents documents, issuer verifies          | Medium      |
| **Authentic source** | Issuer retrieves data from authoritative registry | High        |
| **Issuer is source** | Issuer generated the data themselves              | High        |

### Recommendations for High-Trust EAAs

- Use **authentic source verification** aligned with eIDAS-secure procedures
- Document the verification method in the rulebook
- Record the date of verification if reusing prior verification
- Specify the trust level achieved

---

## Issuer Requirements

Who may issue this EAA? The rulebook must define issuer qualifications.

### Possible Issuer Qualifications

- Public authority status
- Professional chamber membership
- Industry license or certification
- Contractual relationship with scheme operator
- Technical certification (e.g., security audit)

### Trust Anchor Definition

The rulebook must specify how relying parties verify the issuer:

**Option A: Trust List**

- Scheme operator maintains a list of authorized issuers
- Relying parties check the list during verification
- Dynamic: issuers can be added/removed

**Option B: Root Certificate**

- Scheme defines a root certificate
- Issuer certificates chain to this root
- Relying parties verify the certificate chain
- More static, requires certificate lifecycle management

<!-- RO addition: Designing Well-Made EAAs -->
!!! info "Issuer identity in the RO Wallet Ecosystem"

    Whichever option a scheme uses, an EAA provider that issues to the RO
    Wallet registers with the WRP Registrar (STS) in the National Register of
    Wallet Relying Parties (RNBP) and holds an access certificate (WRPAC) and a
    registration certificate (WRPRC). The WRPAC authenticates the provider
    towards the Wallet Unit and the WRPRC conveys its registered entitlements;
    neither replaces the scheme's trust anchor for relying parties. See the
    [Trust Validation Overview](../../ecosystem-concepts/trust/trust-validation.md).

---

## Applicable Regulations

The rulebook should reference specific regulations that influence the
credential—but only where they add value.

### Include

- Industry-specific regulations affecting issuance or use
- Sector regulations defining required trust levels
- Legal requirements for specific attribute types

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
Do not restate generic obligations (GDPR, NIS2, eIDAS baseline), but always
state the legal basis for processing (GDPR Art. 6, and Art. 9 where special
categories are involved) and the issuer's legal mandate.

These provide no additional guidance for the specific credential design.

---

## Signature Recommendations

<!-- RO modification: Designing Well-Made EAAs -- reviewed wording (Dec 2026) -->
### For Standard EAAs

- Use certificates linked to the trust anchor defined in the rulebook
- Use algorithms and key lengths per ETSI TS 119 312 and the ECCG Agreed
  Cryptographic Mechanisms, plus any applicable national guidance (e.g. DNSC)
- Use JAdES (ETSI TS 119 182-1) for SD-JWT VC credentials
- Use CB-AdES (ETSI TS 119 152-1) for mdoc credentials

### For High-Trust EAAs

- Use Qualified Electronic Signatures (QES) or Qualified Electronic Seals
- This gives assurance of origin and integrity comparable to a QEAA signature;
  it does not give the legal effect of a QEAA (eIDAS Art. 45b) or the QEAA
  attribute-verification guarantees
- Relying parties can validate the seal certificate through the EU trusted
  lists, even though the EAA issuer itself is not listed as a QTSP

### Post-Quantum Considerations

- Follow the EU Coordinated Implementation Roadmap for the Transition to
  Post-Quantum Cryptography (NIS Cooperation Group, June 2025) and the NIST
  standards FIPS 203, 204 and 205
- Plan migration paths for long-lived credentials
- Consider hybrid approaches during transition period

---

## Revocation Recommendations

### When to Implement Revocation

| Credential Characteristic           | Revocation Needed? |
| ----------------------------------- | ------------------ |
| Validity < 7 days                   | Usually not        |
| Attributes may change               | Yes                |
| Misuse risk is significant          | Yes                |
| Credential represents access rights | Yes                |

### Implementation Guidelines

<!-- RO modification: Designing Well-Made EAAs -->
- Use **status lists** following the
  [IETF Token Status List](../../ecosystem-vision-and-fundamentals/standards.md#ietf-standards)
  (not OCSP) to prevent usage tracking
- Publish an updated status list promptly after each revocation, so that the
  revoked status is visible to relying parties within 24 hours; set the list's
  time-to-live accordingly
- Provide clear revocation policies in the rulebook
- Implement revocation within 24 hours for high-trust credentials
- Define in the rulebook what happens to issued EAAs when the Wallet Unit, or
  the key attestation it was bound to, is revoked

!!! danger "Do not use signing-certificate revocation to revoke attestations"
    Revoking a signing certificate invalidates every attestation signed with
    it. Revoke individual attestations through the status list, and reserve
    signing-certificate revocation for key compromise or the end of the
    provider's authorization, with a reissuance plan ready.

---

## Checklist: Well-Made EAA

Use this checklist to evaluate your EAA design:

<!-- RO modification: Designing Well-Made EAAs -->
- [ ] Rulebook published, with a catalogue entry containing all mandatory fields
- [ ] Issuer registered with the WRP Registrar (STS) in the RNBP, with WRPAC and
  WRPRC
- [ ] Credential format chosen based on use case (SD-JWT VC / mdoc)
- [ ] Validity period appropriate for attribute volatility
- [ ] User identification level matches credential risk
- [ ] Attribute verification method documented
- [ ] Holder binding defined (`bindingType`) and Wallet Unit / key attestation
  verified at issuance
- [ ] Legal basis for processing and data retention documented in the rulebook
- [ ] Issuer requirements clearly defined
- [ ] Trust anchor specified (trust list or root certificate), consistent with
  `trustedAuthorities` in the catalogue entry
- [ ] Signature uses ETSI TS 119 312 / ECCG algorithms (qualified seal for
  high-trust EAAs)
- [ ] Revocation mechanism implemented (required if validity exceeds 24 hours)
- [ ] Anti-tracking measures considered (batch issuance, validity variation)
- [ ] Selective disclosure enabled
