---
format: md
---
<!-- RO modification: Trust in EAA Issuance and Presentation -->
<!-- RO modification: Trust in EAA Issuance and Presentation -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Trust in EAA Issuance and Presentation

## Overview

Electronic Attestations of Attributes (EAA) provide a flexible
form of attestations under eIDAS. They rely on
scheme-based trust and existing acceptance structures, offering flexibility,
scalability, and cost efficiency for use cases where document-equivalent
evidentiary value is not required.

!!! tip "EAA are appropriate when"

    - Acceptance relationships exist between issuer and relying parties
    - Document-equivalent evidentiary value is not legally required
    - Trust can be established through scheme-based governance
    - Cost efficiency and flexibility are important considerations

For guidance on choosing between EAA, QEAA, and Pub-EAA, see the
[Trust Overview and Decision Guide](./decision-guide.md).

<!-- RO addition: Trust in EAA Issuance and Presentation -->
!!! info "EAA in the RO Wallet Ecosystem"

    This chapter applies to attestation providers, public or private organizations,
    that issue EAA to the RO Wallet.

---

## Trust Model for EAA

### Scheme-Based Trust

For EAA, trust is established through **rulebooks or schemes** accepted by the
relying party. These schemes define:

- Credential semantics and attribute definitions
- Authorized issuers and their requirements
- Trust anchors and validation procedures
- Acceptance conditions

Relying parties explicitly decide which schemes they accept and validate
attestations accordingly. This makes EAA:

- **Contextual:** Trust depends on the specific scheme
- **Purpose-bound:** Schemes are designed for specific use cases
- **Verifier-driven:** Relying parties choose which schemes to trust

### Issuer Identity Assurance

<!-- RO modification: Trust in EAA Issuance and Presentation -->
EAA providers are identified via **access certificates (WRPACs)**, as any other registered Relying Party into RO Wallet ecosystem. An
EAA provider must registers with the WRP Registrar (STS) in the National Register of
Wallet Relying Parties (RNBP), declaring the services it offers, the
attestation types it intends to issue, and the data that will request from the Wallet user. After registration, the EAA provider will receive an
 WRPAC and an WRPRC certificates from STS.

The key difference from QEAA is not security, but the trust model:

| Aspect                           | EAA                               | QEAA                              |
|----------------------------------| --------------------------------- | --------------------------------- |
| **Issuer identity verification** | WRPAC (Access Certificate Issuer) | WRPAC (Access Certificate Issuer) |
| **Trust anchor**                 | Scheme governance                 | EU Trusted List                   |
| **Evidentiary value**            | Contextual / scheme-dependent     | Document-equivalent by law        |
| **Liability**                    | Contractual / scheme-based        | Statutory                         |

---

## Catalogues of Schemes for Attestation of Attributes

### National Catalogues

<!-- RO modification: Trust in EAA Issuance and Presentation -->
In Romania, the WRP Registrar (STS) hosts and maintains the Catalogue of
Attestations (see [Trust Validation Overview](./trust-validation.md)). For each
scheme, it includes:

- Scheme definitions and identifiers
- Trust anchors and validation requirements
- List of authorized issuers per scheme

For details on catalogue structure, registration, and governance, see
[Attribute Catalogues](../../features/EAA/catalog-of-attestations.md).

### Trust-Relevant Content of a Credential Scheme

From a trust perspective, a credential scheme defines:

1. **Issuer requirements:** Who may issue attestations under this scheme
2. **Verification rules:** How relying parties validate the attestation
3. **Trust anchors:** What certificates or keys are trusted

For credential design aspects (attribute definitions, revocation mechanisms,
signatures), see [Design Recommendations](../../features/EAA/design-recommendations.md)

---

## Trust Architecture

<!-- RO modification: Trust in EAA Issuance and Presentation -- figure trust-eaa.png replaced by a PlantUML diagram with the RO actors; EAA keys in the hardware-backed key store of the device, not in the Remote WSCA (RO Wallet Architecture Documentation, 3.3.1); Key Attestations not shown, as the RO Wallet initially does not support them for EAAs -->
<!-- Removed in RO Wallet -- "Orchestrator" and "Ecosystem Management Portal" of the figure; in Romania STS operates the WRP Registrar and issues the certificates of wallet-relying parties -->
```plantuml
@startuml
skinparam backgroundColor #ffffff
skinparam shadowing false
skinparam actorStyle awesome
skinparam defaultTextAlignment center
skinparam ArrowFontSize 12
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

actor "User" as User
rectangle "Wallet Unit" as WU #E3F2FD {
  component "Wallet Instance" as WI
  component "Hardware-backed key store\nof the device\n(holds the EAA keys)" as HKS
}

node "Wallet Provider (DGCTI)" as WP {
  component "Wallet Provider Backend\n(signs WIA)" as WPB
}

rectangle "EAA Provider\n(signs EAA)" as EAAP #E3F2FD
database "Token Status List\n(EAA, optional)" as EAATSL
rectangle "Relying Party Instance" as RPI #E3F2FD

node "EU Lists of Trusted Entities (published by the Commission)" as EU {
  database "EU Wallet\nProviders List" as EU_WP
  database "EU WRPAC\nProviders List" as EU_ACA
  database "EU WRPRC\nProviders List" as EU_PRC
  database "EU Registrars and\nRegisters List" as EU_REG
}

node "STS" as STS {
  rectangle "WRP Registrar" as REG {
    database "RNBP\n(registered wallet-\nrelying parties)" as RNBP
    database "Catalogue of\nAttestations\n(EAA schemes)" as CAT
  }
  component "Access Certificate\nIssuer" as ACA
  component "Registration Certificate\nIssuer" as PRC
  database "CRL / OCSP" as CRL
  database "WRPRC\nstatus list" as PRCSL
}

User .. WU
WI - HKS
WP -[WALLET]-> WU : WIA
EAAP <-[ISSUER]-> WU : EAA issuance\n(WRPAC, WRPRC)
WU <-[RPTRUST]-> RPI : EAA presentation\n(WRPAC, WRPRC)

EAAP -[ISSUER]-> EAATSL : publishes
EAAP .[ISSUER].> RNBP : registered in\n(services,\nattestation types)
EAAP .[ISSUER].> CAT : scheme listed in
RPI .[RPTRUST].> RNBP : registered in\n(intended use)

ACA --> CRL
PRC --> PRCSL

WP .[WALLET].> EU_WP : listed in
ACA .[RPTRUST].> EU_ACA : listed in
PRC .[RPTRUST].> EU_PRC : listed in
RNBP .[RPTRUST].> EU_REG : listed in

EAAP .[WALLET].> EU_WP : look up\n(validate WIA)
WU .[RPTRUST].> EU_ACA : look up\n(validate WRPAC)
WU .[RPTRUST].> EU_PRC : look up\n(validate WRPRC)
WU .[RPTRUST].> CRL : check
WU .[RPTRUST].> PRCSL : check
RPI .[ISSUER].> CAT : look up\nEAA scheme
RPI .[ISSUER].> EAATSL : check status

legend right
  <#GhostWhite,#GhostWhite>|        |= __Legend__ |
  |<#2E7D32>| Wallet trust management|
  |<#EF6C00>| Issuer trust management|
  |<#C62828>| RP trust management|
endlegend
@enduml
```

Figure: Trust architecture for issuance and presentation of EAAs

For a description of general trust management between the participants of the
ecosystem see [Trust Validation Overview](./trust-validation.md).

---

## During EAA Issuance

The EAA provider must:

<!-- RO modification: Trust in EAA Issuance and Presentation -- key storage and user authentication for EAAs, and initially no Key Attestation, as in the RO Wallet Architecture Documentation (3.3.1) -->
1. **Authenticate to the Wallet** using its access certificate (WRPAC)
2. **Verify the Wallet Unit** through its Wallet Instance Attestation,
   against the trust anchors of the Wallet Provider in the EU Wallet Providers
   List. The RO Wallet holds the holder-binding keys of EAAs in the
   hardware-backed key store of the device, not in the Remote WSCA, and their
   use requires authentication of the user by the platform authenticator of the
   device. Initially, the RO Wallet does not support Key Attestations for EAAs
   (see the
   [EAA Issuance Flow](../../features/EAA/EAA-Issuance-OpenID4VC.md))
3. **Obtain attribute data** from the authentic source (issuer's own data or
   authorized source)
4. **Issue the EAA** signed according to the scheme requirements

The Wallet Unit:

<!-- RO modification: Trust in EAA Issuance and Presentation -->
1. **Verifies the issuer's access certificate (WRPAC)** against the EU WRPAC
   Providers List, and its registration certificate (WRPRC) against the EU
   WRPRC Providers List
2. **Checks the revocation status** of the issuer's certificates (CRL or OCSP
   for the WRPAC, status list for the WRPRC)
3. **Optionally verifies scheme membership** if required by the scheme
4. **Stores the EAA** after successful validation

---

## During EAA Verification

The Relying Party Instance:

1. **Presents its Access Certificate and Registration Certificate** to the
   Wallet Unit
2. **Requests specific attributes** according to its registered intended use
3. **Receives the EAA presentation** from the Wallet

The Wallet Unit:

<!-- RO modification: Trust in EAA Issuance and Presentation -->
1. **Validates the RP's certificates** against the EU WRPAC Providers List and
   the EU WRPRC Providers List, and checks their revocation status
2. **Checks the RP's intended use** against the requested attributes, as stated
   in its registration certificate and registered in the RNBP
3. **Obtains user consent** for the presentation
4. **Creates and sends the presentation**

The Relying Party then:

<!-- RO modification: Trust in EAA Issuance and Presentation -->
1. **Validates the EAA signature** against the scheme's trust anchors
2. **Checks the EAA's validity** via its Token Status List, if the issuer
   provides one
3. **Verifies the scheme membership** of the issuer (if applicable)
4. **Applies acceptance rules** according to its policies

<!-- RO addition: Trust in EAA Issuance and Presentation -->
For the handling of `revoked` and `unknown` revocation results, see the
revocation semantics in the [Trust Validation Overview](./trust-validation.md).

---

## Legal Effect and Acceptance

EAA shall not be denied legal effect or admissibility as evidence in legal
proceedings solely on the ground that:

- They are in electronic form, or
- They do not meet the requirements for qualified electronic attestations of
  attributes

Acceptance of EAA depends on:

- Relying party policies
- Contractual agreements
- Market-related customs, conditions, and practices
- Scheme governance rules

---

## Use Cases for EAA

EAA are appropriate for:

- **Private sector attestations:** Membership cards, loyalty programs,
  professional certifications (where document equivalence is not required)
- **Low to medium risk scenarios:** Where official document quality is not
  legally mandated
- **Established trust relationships:** Where issuer and relying parties have
  existing acceptance structures
- **Sector-specific schemes:** Industry credentials with established governance
- **Self-issued attributes:** Where the issuer attests their own characteristics

---

## Related Resources

- [Trust Overview and Decision Guide](./decision-guide.md) — For choosing between
  attestation types
- [Trust in QEAA and Pub-EAA](./trust_q_pub_eaa_issuance_presentation.md) — For
  qualified attestations
- [Trust Validation Overview](./trust-validation.md) — For technical validation
  details
- [Wallet-Relying Party Authentication](./wallet-relying-party-authentication.md) —
  For RP registration and certificates
- [EAA Design Section](../../features/EAA/index.md) — For credential design, formats,
  signatures, and revocation mechanisms
- [Design Recommendations](../../features/EAA/design-recommendations.md) — Best practices for
  well-made EAAs

---

## Legal References

### Primary Regulation

**Regulation (EU) No 910/2014 (eIDAS)** as amended by **Regulation (EU)
2024/1183** (eIDAS).

Key articles for EAA:

| Article            | Topic                                                    |
| ------------------ |----------------------------------------------------------|
| **Article 45d**    | Electronic attestation of attributes (general framework) |
| **Article 45d(3)** | Legal effect of electronic attestation of attributes     |

<!-- RO addition: Trust in EAA Issuance and Presentation -->
### Implementing Acts

| Implementing Act                                      | Topic                                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------------- |
| **Commission Implementing Regulation (EU) 2025/848**  | Registration of wallet-relying parties (WRP Registrar, WRPAC, WRPRC)   |
| **Commission Implementing Regulation (EU) 2025/1569** | Catalogue of schemes for attestation of attributes                     |

### ETSI Standards

| Standard                                                                                     | Topic                                                          |
|----------------------------------------------------------------------------------------------| -------------------------------------------------------------- |
| **[ETSI TS 119 472-1](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | General requirements for electronic attestations of attributes |
| **[ETSI TS 119 472-2](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Presentation requirements                                      |
| **[ETSI TS 119 472-3](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Issuance requirements                                          |
| **[ETSI TS 119 411-8](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)** | Access Certificates                                            |
| **[ETSI TS 119 475](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)**                                                                        | Registration Certificates                                      |
