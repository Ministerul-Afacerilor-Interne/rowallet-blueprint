---
format: md
---
<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Trust in QEAA and Pub-EAA Issuance and Presentation

## Overview

Qualified Electronic Attestations of Attributes (QEAA) and Public Electronic
Attestations of Attributes (Pub-EAA) provide the highest level of legal assurance
in the eIDAS framework. Both offer **document-equivalent evidentiary value**—the
same legal effect as lawfully issued attestations in paper form.

!!! warning "QEAA and Pub-EAA are special-purpose instruments"

    QEAA and Pub-EAA are not the default choice for all use cases. They should be
    used only when document-equivalent evidentiary value is legally or
    practically required.

For guidance on choosing between EAA, QEAA, and Pub-EAA, see the
[Trust Overview and Decision Guide](./decision-guide.md).

---

## QEAA: Qualified Electronic Attestations of Attributes

### When QEAA is Required

QEAA are appropriate in **exceptional cases**, particularly when:

1. **No existing trust or acceptance structure** exists between issuer, user,
   and relying party
2. **Regulatory requirements explicitly demand** original-document equivalence
3. **Cross-border use is intended** and acceptance conditions in other Member
   States are unknown
4. **Risk must be outsourced** to a supervised third party via statutory
   liability

### Trust Model for QEAA

Trust in QEAA is anchored in the **qualified status of the Trust Service
Provider (QTSP)**, including:

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -- national eIDAS Trusted List, not the EU LoTL -->
| Trust Element                  | Description                                                        |
| ------------------------------ | ------------------------------------------------------------------ |
| **Conformity assessment**      | Verification by a Conformity Assessment Body               |
| **Supervision**                | Ex-ante supervision by the national Supervisory Body               |
| **Trusted List inclusion**     | Publication in the national eIDAS Trusted List of QTSPs |
| **Qualified signatures/seals** | QEAA must be signed with a qualified electronic signature or seal  |
| **Statutory liability**        | QTSP assumes liability for damages under eIDAS                     |

### QEAA Providers

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
- QEAA may **only be issued by QTSPs** (Qualified Trust Service Providers)
- QTSPs must undergo conformity assessment and be supervised
- QTSPs must be listed in the national eIDAS Trusted List of their Member State,
  which the Commission references in the EU List of Trusted Lists (EU LoTL)
- QTSPs must verify attributes against authentic sources per Article 45e eIDAS

### Liability under QEAA

The QTSP is liable for damages caused to any natural or legal person due to
failure to comply with the obligations under eIDAS. This statutory liability
regime provides:

- **Mandatory professional liability insurance**
- **Presumption of fault** (QTSP must prove absence of negligence)
- **Direct statutory claims** against the QTSP

---

## Pub-EAA: Public Electronic Attestations of Attributes

### When Pub-EAA is Appropriate

Pub-EAA are specifically for **public bodies responsible for authentic sources**
that need to:

1. Issue attestations with document-equivalent evidentiary value
2. Maintain issuance **under their own authority and control**
3. Issue attestations **in their own name** (not via a QTSP)
4. Avoid the obligation to provide verification mechanisms for QTSPs per
   Article 45e

### Trust Model for Pub-EAA

Trust in Pub-EAA is anchored in the **public-law mandate** of the issuing
authority:

| Trust Element                       | Description                                                      |
| ----------------------------------- | ---------------------------------------------------------------- |
| **Public mandate**                  | Authorization by the Member State under public law               |
| **Authentic source responsibility** | The public body is responsible for the authentic source          |
| **Certified attributes**            | Authorization evidenced via qualified certificates               |
| **Annex VII compliance**            | Must meet requirements specified in Annex VII of eIDAS           |
| **Member State notification**       | Public body must be notified to the EU Commission as Pub-EAA provider by the Member State |

### Pub-EAA Providers

- Issue Pub-EAA by or on behalf of a **public body responsible for an authentic source**
- The public body must be **designated by the Member State**
- Must be **notified by the Member State to the European Commission and published in the EU Pub-EAA Providers list**
<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->

### Public vs. QTSP Issuance

Public bodies have a choice:

| Option            | Issuer      | Control | Name on Attestation | Cost   |
| ----------------- | ----------- | ------- | ------------------- | ------ |
| **Pub-EAA**        | Public body | Full    | Public body         | Higher |
| **QEAA via QTSP** | QTSP        | Shared  | QTSP                | Lower  |

The decision depends on whether the public body needs to maintain control and
issue in its own name versus leveraging QTSP infrastructure.

<!-- Removed in RO Wallet -- section "Pub-EAA in the RO Wallet Ecosystem" (certificate of domicile); this chapter stays generic, attestation-specific trust rules belong to the Rulebook of each Pub-EAA -->

---

## EU Catalogue of Schemes for Attestation

QEAA and Pub-EAA schemes are registered in the EU catalogue of schemes for the
attestation of attributes, as defined in [EU Implementing Act 2025/1569](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202501569),
Article 8.

### EU Catalogue for Trust Validation

The EU catalogue serves as a **trust anchor** for cross-border recognition:

| Aspect                       | National Catalogue | EU Catalogue             |
|------------------------------| ------------------ | ------------------------ |
| **Initial publication**      | Required           | Optional                 |
| **Cross-border recognition** | National only      | EU-wide                  |
| **Trust level**              | Member State       | EU-wide interoperability |

Relying parties verify QEAA/Pub-EAA by looking up the scheme in the EU catalog
to confirm it meets qualified requirements.

For general catalogue concepts, structure, and governance, see
[Attribute Catalogs](../../features/EAA/catalog-of-attestations.md).

---

## Trust Architecture

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -- figure trust-qeaa-pubeaa.png replaced by a PlantUML diagram with the RO actors -->
<!-- Removed in RO Wallet -- "Orchestrator" and "Ecosystem Management Portal" of the figure; in Romania STS operates the WRP Registrar and issues the certificates of wallet-relying parties -->
<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -- figure laid out again to avoid crossing lines: issuer trust on the left, relying-party trust on the right, the trust lists used by both in between, wallet and certificate trust at the bottom; STS entities named as in the Deployment View; Remote WSCA and Key Attestations not shown, as the keys of QEAAs and Pub-EAAs are not held in the Remote WSCA and the RO Wallet initially does not support Key Attestations for them -->
```plantuml
@startuml
left to right direction
skinparam backgroundColor #ffffff
skinparam shadowing false
skinparam actorStyle awesome
skinparam defaultTextAlignment center
skinparam ArrowFontSize 12
skinparam nodesep 25
skinparam ranksep 110
skinparam rectangle {
  BackgroundColor WHITE
  BorderColor BLACK
}
skinparam legend {
  backgroundColor #GhostWhite
  entrySeparator #GhostWhite
}
!define WALLET #2E7D32
!define ISSUER #EF6C00
!define RPTRUST #C62828

' rank 0: user, wallet provider, issuer
actor "User" as User
node "Wallet Provider (DGCTI)" as WP {
  component "Wallet Provider Backend\n(signs WIA)" as WPB
}
rectangle "QEAA / Pub-EAA Provider\n(qualified seal or signature)" as QP #E3F2FD

' rank 1: wallet unit, wallet trust, issuer trust
rectangle "Wallet Unit" as WU #E3F2FD
database "EU Wallet\nProviders List" as EU_WP
database "EU Pub-EAA\nProviders List" as EU_PUB
rectangle " " as QTRUST #white;line:white {
  database "National eIDAS\nTrusted Lists\n(QTSPs)" as NAT_TL
  database "EU List of\nTrusted Lists\n(EU LoTL)" as EU_LOTL
}
database "Token Status List\n(QEAA / Pub-EAA)" as QTSL
database "EU catalogue of\nattestation schemes" as EU_CAT
node "WRP Registrar (STS)" as REG {
  database "Catalogue of\nAttestations" as CAT
  database "National Register of\nWallet Relying Parties\n(RNBP)" as RNBP
}

' rank 2: certificate trust, relying party
database "CRL / OCSP\n(STS)" as CRL
database "WRPRC status list\n(STS)" as PRCSL
database "EU WRPAC\nProviders List" as EU_ACA
database "EU WRPRC\nProviders List" as EU_PRC
rectangle "Relying Party Instance" as RPI #E3F2FD
database "EU Registrars and\nRegisters List" as EU_REG

' rank 3: certificate issuers
component "Access Certificate\nIssuer (STS)" as ACA
component "Registration Certificate\nIssuer (STS)" as PRC

' wallet trust management
User .. WU
WPB -[WALLET]-> WU : WIA
WPB -[hidden]-> WU
EU_WP <.[WALLET]. WP : listed in
EU_WP <.[WALLET]. QP : look up\n(validate WIA)

' issuance and presentation
QP <-[ISSUER]-> WU : QEAA / Pub-EAA issuance\n(WRPAC, WRPRC)
WU <-[RPTRUST]-> RPI : QEAA / Pub-EAA presentation\n(WRPAC, WRPRC)

' issuer trust management: the provider on one side, the relying party on the other
QP -[ISSUER]-> QTSL : publishes
QP .[ISSUER].> EU_CAT : scheme listed in
QP .[ISSUER].> EU_PUB : Pub-EAA provider\nlisted in
QP .[ISSUER].> NAT_TL : QEAA provider (QTSP)\nlisted in
QP .[ISSUER].> RNBP : registered in\n(services,\nattestation types)
EU_CAT <.[ISSUER]. RPI : look up scheme
CAT <.[ISSUER]. RPI : look up scheme\n(if not in EU catalogue)
EU_PUB <.[ISSUER]. RPI : look up\n(Pub-EAA trust anchor)
NAT_TL <.[ISSUER]. RPI : look up\n(QEAA trust anchor)
QTSL <.[ISSUER]. RPI : check status
RNBP <.[RPTRUST]. RPI : registered in\n(intended use)
EU_LOTL <.[ISSUER]. RPI : look up\n(locate national\nTrusted List)
EU_LOTL -[#EF6C00,dashed,norank]-> NAT_TL : references
RNBP .[RPTRUST].> EU_REG : listed in

' relying party trust management: certificates
WU .[RPTRUST].> EU_ACA : look up\n(validate WRPAC)
WU .[RPTRUST].> EU_PRC : look up\n(validate WRPRC)
WU .[RPTRUST].> CRL : check
WU .[RPTRUST].> PRCSL : check
CRL <-- ACA
PRCSL <-- PRC
EU_ACA <.[RPTRUST]. ACA : listed in
EU_PRC <.[RPTRUST]. PRC : listed in

legend right
  <#GhostWhite,#GhostWhite>|        |= __Legend__ |
  |<#2E7D32>| Wallet trust management|
  |<#EF6C00>| Issuer trust management|
  |<#C62828>| RP trust management|
endlegend
@enduml
```

Figure: Trust architecture for QEAA / Pub-EAA issuance and presentation

For a description of general trust management between the participants of the
ecosystem see [Trust Validation Overview](./trust-validation.md).

---

## During QEAA/Pub-EAA Issuance

### QEAA Issuance

The QTSP must:

1. **Verify the holder's identity** according to Article 24(1) eIDAS
2. **Verify attributes** against authentic sources per Article 45e
3. **Issue the QEAA** signed with a qualified electronic signature or seal
4. **Ensure inclusion** in the EU catalogue of schemes

### Pub-EAA Issuance

The public body must:

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
1. **Verify the holder's identity** (Article 24(1) applies indirectly; higher
   levels possible)
2. **Verify attributes** directly from the authentic source (the public body is
   the authentic source)
3. **Issue the Pub-EAA** signed with a qualified electronic signature or seal
4. **Ensure inclusion** in the EU Pub-EAA Providers List, through notification
   by the Member State

---

## During QEAA/Pub-EAA Presentation

The Relying Party Instance verifies:

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
1. **Look up the scheme** by name from the credential in the EU catalogue of
   attestations
   - If not found in EU catalogue: look up in national catalogue
2. **Verify credential type** (QEAA or Pub-EAA)
3. **Validate the qualified signature/seal**: for QEAA, against the national
   eIDAS Trusted List of the QTSP's Member State, located through the EU List of
   Trusted Lists (EU LoTL); for Pub-EAA, against the EU Pub-EAA Providers List
4. **Check status/revocation** via Token Status List

### Trust Chain Validation

For QEAA:

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
1. Verify the issuing QTSP is listed in the national eIDAS Trusted List of its
   Member State, located through the EU List of Trusted Lists (EU LoTL)
2. Verify the signature certificate chains to a qualified trust anchor
3. Verify the scheme is registered in the catalogue

For Pub-EAA:

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
1. Verify the issuing public body is in the EU Pub-EAA Providers List
2. Verify the qualified seal/signature, whose certificate chains to a trust
   anchor of that public body in the EU Pub-EAA Providers List
3. Verify the scheme is registered in the catalogue

---

## Legal Effect and Recognition

Both QEAA and Pub-EAA have:

- **Same legal effect as lawfully issued attestations in paper form**
- **Recognition across all Member States** under eIDAS qualified trust services
- **Admissibility as evidence** in legal proceedings throughout the EU

---

## Use Cases

### QEAA Use Cases

- **Banking and insurance sector:** Regulatory requirements demand document
  equivalence
- **Cross-border transactions:** Unknown acceptance conditions in other Member
  States
- **High-risk scenarios:** Where statutory liability and supervision provide
  assurance to relying parties

### Pub-EAA Use Cases

- **Government-issued attestations:** Driving licenses, professional
  qualifications, residence permits
- **Authentic source attestations:** Where the public body is the authoritative
  source of the data
- **Exemption from Article 45e:** To avoid providing verification mechanisms for
  QTSPs

---

## Related Resources

- [Trust Overview and Decision Guide](./decision-guide.md) — For choosing between
  attestation types
- [Trust in EAA](./trust_eaa_issuance_presentation.md) — For EAA
- [Trust Validation Overview](./trust-validation.md) — For technical validation
  details
- [EAA Design Section](../../features/EAA/index.md) — For credential design, formats, and
  technical mechanisms
- [Design Recommendations](../../features/EAA/design-recommendations.md) — Best practices
  applicable to all credential types

---

## Legal References

The following are the primary normative sources for QEAA and Pub-EAA:

### Primary Regulation

**Regulation (EU) No 910/2014 (eIDAS)** on electronic identification and trust
services for electronic transactions in the internal market, **as amended by
Regulation (EU) 2024/1183** (eIDAS).

Key articles for QEAA and Pub-EAA:

| Article           | Topic                                                        |
| ----------------- | ------------------------------------------------------------ |
| **Article 45a**   | European Digital Identity Wallets                            |
| **Article 45b**   | Relying parties of European Digital Identity Wallets         |
| **Article 45d**   | Electronic attestation of attributes                         |
| **Article 45e**   | Verification of attributes against authentic sources         |
| **Article 45f**   | Qualified electronic attestation of attributes               |
| **Article 45g**   | Electronic attestation of attributes issued by public bodies |
| **Article 24(1)** | Identity verification requirements for trust services        |

### Annexes to eIDAS

| Annex         | Content                                                                        | Applies to         |
| ------------- | ------------------------------------------------------------------------------ | ------------------ |
| **Annex V**   | Requirements for qualified electronic attestations of attributes               | QEAA               |
| **Annex VI**  | Minimum list of attributes (attribute catalogue context)                       | EAA, QEAA, Pub-EAA |
| **Annex VII** | Requirements for electronic attestations of attributes issued by public bodies | Pub-EAA            |

### Implementing Acts

<!-- RO modification: Trust in QEAA and Pub-EAA Issuance and Presentation -->
| Implementing Act                                      | Topic                                                             |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| **Commission Implementing Regulation (EU) 2025/1569** | Notification of Pub-EAA providers (Art. 5); catalogue of schemes for attestation of attributes (Art. 8) |
| **Commission Implementing Regulation (EU) 2025/848**  | Registration of wallet-relying parties (WRP Registrar, WRPAC, WRPRC) |
| **Commission Implementing Regulation (EU) 2025/2160** | Risk management measures for the provision of non-qualified trust services (Article 19a(2) of eIDAS) |

### ETSI Standards

| Standard                                                                                     | Topic                                                          |
|----------------------------------------------------------------------------------------------| -------------------------------------------------------------- |
| **[ETSI TS 119 472-1](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | General requirements for electronic attestations of attributes |
| **[ETSI TS 119 472-2](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Presentation requirements                                      |
| **[ETSI TS 119 472-3](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Issuance requirements                                          |
| **[ETSI TS 119 411-8](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Access Certificates                                            |
| **[ETSI TS 119 475](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)**                                                                        | Registration Certificates                                      |

!!! info "Legal Disclaimer"
    This document reflects a systematic interpretation of the eIDAS framework
    and supports informed decision-making. It does not replace legal analysis
    for individual cases.
