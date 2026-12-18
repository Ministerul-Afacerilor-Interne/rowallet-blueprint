---
format: md
---
<!-- RO modification: Trust Validation Overview -->
<!-- RO modification: Trust Validation Overview -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Trust Validation Overview

This chapter defines how ecosystem participants establish and validate trust in the RO Wallet Ecosystem. It covers the validation of PIDs, Wallet Unit Attestations (WUA), and Wallet Relying Party certificates, using trust lists based on the [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards) specification.

!!! tip "Credential-type-specific trust anchors"
    This chapter defines *who* is trusted (roles, trust lists, certificates). For credential-type-specific trust anchors—which issuers are authorized for which EAA types—see the [Catalogue of Attestations](../../features/EAA/catalog-of-attestations.md). The catalog's `trustedAuthorities` field references the trust lists defined in this chapter.

## Actors & Roles

The following table summarizes the roles and the dependencies for trust validation.

A **Wallet Relying Party (WRP)** is any entity that interacts with the Wallet Unit via digital interaction. This includes all attestation providers (PID, EAA, QEAA, Pub-EAA) and Relying Parties. All WRPs require Access Certificates (WRPAC) and Registration Certificates (WRPRC) to interact with the wallet.

| Role                                            | WRP | Issues                                    | Credentials Needed     | Validates                    |
| ----------------------------------------------- | --- | ----------------------------------------- | ---------------------- | ---------------------------- |
| **PID PROVIDER**                                | ✓   | Person Identification Data (PID)          | WRPAC                  | WUA                          |
| **EAA PROVIDER**                                | ✓   | Electronic Attestation of Attributes      | WRPAC, WRPRC           | WUA (optional)               |
| **QEAA PROVIDER**                               | ✓   | Qualified Electronic Attestation of Attr. | WRPAC, WRPRC, TL entry | WUA (optional)               |
| **Pub-EAA PROVIDER**                            | ✓   | Public Electronic Attestation of Attr.    | WRPAC, WRPRC, TL entry | WUA (optional)               |
| **RELYING PARTY (RP)**                          | ✓   | —                                         | WRPAC, WRPRC           | PID, attestations            |
| **WALLET PROVIDER**                             | —   | Wallet Unit Attestation (WUA)             | TL entry               | —                            |
| **WALLET UNIT**                                 | —   | —                                         | WUA                    | PID, WRPAC, WRPRC            |
| **REGISTRAR**                                   | —   | —                                         | TL entry               | WRP identity data            |
| **PROVIDER OF ACCESS CERTIFICATES (ACA)**       | —   | Access Certificates (WRPAC)               | TL entry               | WRP identity (via Registrar) |
| **PROVIDER OF REGISTRATION CERTIFICATES (PRC)** | —   | Registration Certificates (WRPRC)         | TL entry               | WRP identity (via Registrar) |

!!! info "Column definitions"

    - **WRP**: Indicates if the role is a Wallet Relying Party (interacts with wallet via digital interaction)
    - **Issues**: The artefact(s) issued by that role
    - **Credentials Needed**: What the role needs to operate (either certificates or a Trust List entry)
    - **Validates**: What the role validates before issuing or accepting credentials

> In the Implementing Acts, the Provider of Registration Certificates is called Registration Certificate Authority.

!!! info "PID provider without WRPRC"

    The PID Provider does not need a registration certificate since we will have only one entity in the RO Wallet Ecosystem issuing PIDs. Therefore, the PID Provider can be uniquely identified by its access certificate (WRPAC) alone.

!!! note "Wallet Provider vs. Wallet Unit "

    **Wallet Provider** and **Wallet Unit** are distinct roles with different responsibilities:

    - **Wallet Provider**: The organization operating the backend infrastructure that issues Wallet Unit Attestations (WUA).
    - **Wallet Unit**: The application instance running on the user's device that holds credentials and performs cryptographic operations.

    The Wallet Provider issues the WUA to authenticate the Wallet Unit towards the PID Provider during issuance flows.

---

## Role-Specific Notes

### PID Provider

- **Keys/Certificates:** PID signing keys (for PIDs and for status lists) under a CA chaining to a TL-listed Trusted Entity Certificate; access cert (ACA) for service access as needed.
<!-- RO modification: Trust Validation Overview -- PID Provider validation duties aligned with RO_PID_04, RO_PID_31 and RO_PID_33: attestations validated against trust anchors configured per Wallet Solution; PID populated from RNEP -->
- **Validation duties:** Validate the Wallet Instance Attestation and the Key Attestation against the trust anchors configured for the Wallet Solution (RO_PID_31, RO_PID_33); populate the PID from RNEP, the authoritative source (RO_PID_04).
- **Revocation:** Revoke PID signing and access certs promptly; publish CRL.

!!! important "PID Provider Notification Requirements"

    Per Commission Implementing Regulation (EU) 2024/2980 (Art. 4-5), Romania must:

    1. **Notify** the European Commission of the PID Provider information with `serviceTypeIdentifier` values:
        - `http://uri.etsi.org/19602/SvcType/PID/Issuance` for the issuance service
        - `http://uri.etsi.org/19602/SvcType/PID/Revocation` for the revocation service
    2. The Commission **establishes, maintains and publishes** the **EU PID Providers List** (`http://uri.etsi.org/19602/LoTEType/EUPIDProvidersList`) compiling information from all Member States.

    <!-- RO modification: Trust Validation Overview -->
    The EC-published list is the authoritative source for cross-border trust discovery.

### EAA Provider

- **Keys/Certificates:** Attestation signing keys; access cert (WRPAC) and registration cert (WRPRC) for wallet interaction.
- **Validation duties:** Validate WUA (optional); verify user identity/entitlements from authentic sources.
- **Revocation:** Revoke attestation signing certs and status credentials as needed.

### QEAA Provider

- **Keys/Certificates:** Qualified attestation signing keys under TL-listed Trusted Entity Certificate; access cert (WRPAC) and registration cert (WRPRC) for wallet interaction.
- **Validation duties:** Validate WUA (optional); verify user identity/entitlements; meet QTSP requirements.
- **Revocation:** Revoke attestation signing certs and status credentials; comply with QTSP revocation obligations.

!!! important "QEAA Provider Publication Requirements"

    QEAA Providers are **Qualified Trust Service Providers (QTSPs)** and are
    published in the national **eIDAS Trusted List** ([ETSI TS 119
    612](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)), not
    in the [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards) LoTE.

    Per eIDAS requirements, Romania must:

    1. **Publish** each QEAA Provider in the national eIDAS Trusted List with the appropriate QTSP service type.
    2. The Commission aggregates national eIDAS Trusted Lists into the **EU List of Trusted Lists (LoTL)**.

    Each entry must include:

    - Appropriate status (granted/suspended/withdrawn)
    - Certificate chains to a Trusted Entity Certificate (TEC) published in the same trust list
    - Required service metadata and contact information

### Pub-EAA Provider

- **Keys/Certificates:** Public attestation signing keys under TL-listed Trusted Entity Certificate; access cert (WRPAC) and registration cert (WRPRC) for wallet interaction.
- **Validation duties:** Validate WUA (optional); verify data from authentic source under public authority responsibility.
- **Revocation:** Revoke attestation signing certs and status credentials as needed.

!!! important "Pub-EAA Provider Notification Requirements"

    Per Commission Implementing Regulation (EU) 2024/2980 (Art. 4-5), Romania must:

    1. **Notify** the European Commission of each Pub-EAA Provider with `serviceTypeIdentifier` values:
        - `http://uri.etsi.org/19602/SvcType/Pub-EAA/Issuance` for the issuance service
        - `http://uri.etsi.org/19602/SvcType/Pub-EAA/Revocation` for the revocation service
    2. The Commission **establishes, maintains and publishes** the **EU Pub-EAA Providers List** (`http://uri.etsi.org/19602/LoTEType/EUPub-EAAProvidersList`) compiling information from all Member States.

    Each notification must include:

    - Appropriate status (granted/suspended/withdrawn)
    - Certificate chains to a Trusted Entity Certificate (TEC)
    - Required service metadata and contact information

    There is no separate national list for Pub-EAA Providers; the EC-published list is the authoritative source for cross-border trust discovery.

### Wallet Provider

- **Keys/Certificates:** WUA signing keys under Trusted Entity Certificate.
- **Validation duties:** Validate device attestation and Wallet Unit integrity before issuing WUA.
- **Revocation:** Revoke WUA series if compromised/deregistered; publish status.

!!! important "Wallet Provider Notification Requirements"

    Per Commission Implementing Regulation (EU) 2024/2980 (Art. 4-5), Romania must:

    1. **Notify** the European Commission of each Wallet Provider with `serviceTypeIdentifier` values:
        - `http://uri.etsi.org/19602/SvcType/WalletSolution/Issuance` for the issuance service
        - `http://uri.etsi.org/19602/SvcType/WalletSolution/Revocation` for the revocation service
    2. The Commission **establishes, maintains and publishes** the **EU Wallet Providers List** (`http://uri.etsi.org/19602/LoTEType/EUWalletProvidersList`) compiling information from all Member States.

    The notification must include the Wallet Provider's Trusted Entity Certificate (TEC) and WUA signing keys. This is necessary so that:

    - PID Providers can validate WUA authenticity
    - Verifiers can check the authenticity of Wallet Unit Attestations
    - Cross-border wallet interoperability is ensured through the EU-published list

    <!-- RO modification: Trust Validation Overview -->
    The EC-published list is the authoritative source for cross-border trust discovery.

<!-- RO modification: Registrar, Access CA and PRC sections rewritten with the wording provided by STS -->
### Registrar

- **Duties:** Verify relying-party identity data, using authentic sources and official records where available. Publish the register online in both human-readable and machine-readable form. Inform the Access CA and the PRC when a registration is changed, suspended or cancelled, so they can revoke the affected certificates. Host and maintain the [Catalogue of Attestations](../../features/EAA/catalog-of-attestations.md).

!!! important "Registrar Notification Requirements"

    Under eIDAS Art. 5a(18)(a) and Art. 4 and Annex II §1 of Commission Implementing Regulation (EU) 2024/2980 (as amended by (EU) 2026/1731), Romania must:

    1. **Notify** the European Commission, through its secure notification system (ARF TS2), of each register of wallet-relying parties and the registrar responsible for it. The notification covers the register's name and access URL, the registrar's identification and contact details, the URL of the registration policy, and the certificates used to verify the registrar's signature or seal on the register data.
    2. Under Art. 5(1), the Commission combines these notifications from all Member States into a signed or sealed, machine-readable list. Its format follows [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards), Annex I: list type `http://uri.etsi.org/19602/LoTEType/EURegistrarsAndRegistersList`, and each register appears as a service of type `http://uri.etsi.org/19602/SvcType/Register`.

    This list is the reference for finding any Member State's registers and for verifying their data. It doesn't establish trust in individual relying parties. That is done through the WRPAC and WRPRC provider lists below.

    The EC compiled list of Registrars and Registers is available for consultation here: <https://eidas.ec.europa.eu/efda/wallet/lists-of-trusted-entities/registrars-registers>

### Access CA (ACA)

- **Duties:** Issue access certificates to relying parties after the Registrar has validated them.
- **Revocation:** Revoke certificates when they no longer match the registration, for example after suspension or cancellation by the Registrar. Publish revocation information as CRLs and/or OCSP, per [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) and [ETSI TS 119 411-8](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards).

!!! important "Access CA Notification Requirements"

    Under Art. 4 and Annex II §4 of Commission Implementing Regulation (EU) 2024/2980 (as amended), Romania must:

    1. **Notify** the European Commission of each Access CA. The notification covers its identification and contact details, the policy URL, the trust anchors used to verify the access certificates it issues, and the trust anchors used to verify its revocation information.
    2. Under Art. 5(2), the Commission publishes these in the **EU WRPAC Providers List**, per [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards) Annex F:
        - List type: `http://uri.etsi.org/19602/LoTEType/EUWRPACProvidersList`
        - Issuance service: `http://uri.etsi.org/19602/SvcType/WRPAC/Issuance`
        - Revocation service: `http://uri.etsi.org/19602/SvcType/WRPAC/Revocation`

    Wallet units accept access certificates only if they chain to a trust anchor in this list. Cross-border, this list is the trust anchor for authenticating relying parties.

    The EC compiled list of WRPAC Providers is available for consultation here: <https://eidas.ec.europa.eu/efda/wallet/lists-of-trusted-entities/wrpac-providers>

### Provider of Registration Certificates (PRC)

- **Duties:** Issue registration certificates to relying parties after the Registrar has validated them. Issue one certificate per registered intended use and service.
- **Revocation:** Revoke certificates when they no longer match the registration. Publish revocation information as a status list, per [ETSI TS 119 475](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards).

!!! important "PRC Notification Requirements"

    Where Romania issues registration certificates, Art. 4 and Annex II of Commission Implementing Regulation (EU) 2024/2980 (as amended by (EU) 2026/1731) require it to:

    1. **Notify** the European Commission of each PRC. The notification covers its identification and contact details, the trust anchors used to verify the registration certificates it issues, and the trust anchors used to verify its status lists.
    2. Under Art. 5(2), the Commission publishes these in the **EU WRPRC Providers List**, per [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards) Annex G:
        - List type: `http://uri.etsi.org/19602/LoTEType/EUWRPRCProvidersList`
        - Issuance service: `http://uri.etsi.org/19602/SvcType/WRPRC/Issuance`
        - Revocation service: `http://uri.etsi.org/19602/SvcType/WRPRC/Revocation`

    Wallet units check registration certificates against the trust anchors in this list, and only those.

    The EC compiled list of WRPRC Providers is available for consultation here: <https://eidas.ec.europa.eu/efda/wallet/lists-of-trusted-entities/wrprc-providers>

### Relying Party (RP)

- **Holds:** Access + registration certificates.
- **Duties:** Validate presented PID; monitor own certificate expiry/rotation.

> **Revocation semantics (applies to all):** Treat `revoked` as deny. `unknown`/network errors are policy-defined; for PID/WUA issuer checks Romania adopts **fail-closed**.

---

## EU Trust Lists (Schema)

Per Commission Implementing Regulation (EU) 2024/2980, Member States **notify** the European Commission of their trusted entities. The Commission then **establishes, maintains and publishes** the Lists of Trusted Entities following the [ETSI TS 119 602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards) specification as signed JSON documents (JWS). Each role type has its own list structure as defined in the specification's Annexes D-I.

<!-- RO modification: Trust Validation Overview -->
The EC-published lists are the authoritative source, compiling notifications from all Member States into **separate EU-wide lists per role type**:

```plantuml
@startuml
skinparam Padding 2
skinparam NodePadding 4
skinparam wrapWidth 200
skinparam RectangleBorderThickness 2

skinparam rectangle {
  BackgroundColor<<EU>> #E3F2FD
  BorderColor<<EU>> #1565C0
  BackgroundColor<<MS>> #FFF3E0
  BorderColor<<MS>> #EF6C00
}

' RO modification: Member State box and aliases DE -> RO
rectangle "**EU Level (Commission publishes)**" <<EU>> {
  rectangle "EU PID Providers List" as EU_PID <<EU>>
  rectangle "EU Wallet Providers List" as EU_WP <<EU>>
  rectangle "EU WRPAC Providers List" as EU_ACA <<EU>>
  rectangle "EU WRPRC Providers List" as EU_PRC <<EU>>
  rectangle "EU Pub-EAA Providers List" as EU_PUB <<EU>>
  rectangle "EU Registrars List" as EU_REG <<EU>>
}

rectangle "**Member State (RO) notifies**" <<MS>> {
  rectangle "RO PID Provider info" as RO_PID <<MS>>
  rectangle "RO Wallet Provider info" as RO_WP <<MS>>
  rectangle "RO WRPAC Provider info" as RO_ACA <<MS>>
  rectangle "RO WRPRC Provider info" as RO_PRC <<MS>>
  rectangle "RO Pub-EAA Provider info" as RO_PUB <<MS>>
  rectangle "RO Registrar info" as RO_REG <<MS>>
}

rectangle "**Other MS notify**" <<MS>> {
  rectangle "..." as OTHER <<MS>>
}

RO_PID -up-> EU_PID : notifies
RO_WP -up-> EU_WP : notifies
RO_ACA -up-> EU_ACA : notifies
RO_PRC -up-> EU_PRC : notifies
RO_PUB -up-> EU_PUB : notifies
RO_REG -up-> EU_REG : notifies

OTHER -up-> EU_PID
OTHER -up-> EU_WP

note right of EU_PID
  EC compiles all MS
  notifications into
  each EU list
end note

@enduml
```

Each service entry in the trust list follows the TS 119 602 schema (see Annexes D-I for role-specific profiles), containing:

- `entity` — the organization operating the service
- `serviceTypeIdentifier` — canonical identifier for the service type (Issuance/Revocation)
- `policySet` — applicable policies
- `status` — current status (granted, suspended, withdrawn)
- Certificates — trust anchors and signing certificates
- Metadata — contact information and additional attributes

!!! note "Separate Lists per Role Type"

    TS 119 602 defines **separate profiles and list types** for each role (Annexes D-I). The Commission establishes, maintains and publishes separate EU-wide lists for each role type, compiling notifications from all Member States.

<!-- RO addition: Trust Validation Overview -->
### National Trust Lists

**Planned update**

This section will be completed and expanded in a future release.

### Service Type Identifier Mapping

The following table maps ecosystem roles to their canonical
`serviceTypeIdentifier` values as defined in [ETSI TS 119
602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)
(Annexes D-I):

| Role                              | serviceTypeIdentifier                                         |
| --------------------------------- | ------------------------------------------------------------- |
| **PID Provider (Issuance)**       | `http://uri.etsi.org/19602/SvcType/PID/Issuance`              |
| **PID Provider (Revocation)**     | `http://uri.etsi.org/19602/SvcType/PID/Revocation`            |
| **Wallet Provider (Issuance)**    | `http://uri.etsi.org/19602/SvcType/WalletSolution/Issuance`   |
| **Wallet Provider (Revocation)**  | `http://uri.etsi.org/19602/SvcType/WalletSolution/Revocation` |
| **WRPAC Provider (Issuance)**     | `http://uri.etsi.org/19602/SvcType/WRPAC/Issuance`            |
| **WRPAC Provider (Revocation)**   | `http://uri.etsi.org/19602/SvcType/WRPAC/Revocation`          |
| **WRPRC Provider (Issuance)**     | `http://uri.etsi.org/19602/SvcType/WRPRC/Issuance`            |
| **WRPRC Provider (Revocation)**   | `http://uri.etsi.org/19602/SvcType/WRPRC/Revocation`          |
| **Pub-EAA Provider (Issuance)**   | `http://uri.etsi.org/19602/SvcType/Pub-EAA/Issuance`          |
| **Pub-EAA Provider (Revocation)** | `http://uri.etsi.org/19602/SvcType/Pub-EAA/Revocation`        |
| **Register**                      | `http://uri.etsi.org/19602/SvcType/Register`                  |

### LoTE Type URIs

TS 119 602 defines the following LoTE type URIs (see Annex C.2.1) for the aggregated EU lists:

| LoTE Type                         | URI                                                               |
| --------------------------------- | ----------------------------------------------------------------- |
| **PID Providers List**            | `http://uri.etsi.org/19602/LoTEType/EUPIDProvidersList`           |
| **Wallet Providers List**         | `http://uri.etsi.org/19602/LoTEType/EUWalletProvidersList`        |
| **WRPAC Providers List**          | `http://uri.etsi.org/19602/LoTEType/EUWRPACProvidersList`         |
| **WRPRC Providers List**          | `http://uri.etsi.org/19602/LoTEType/EUWRPRCProvidersList`         |
| **Pub-EAA Providers List**        | `http://uri.etsi.org/19602/LoTEType/EUPub-EAAProvidersList`       |
| **Registrars and Registers List** | `http://uri.etsi.org/19602/LoTEType/EURegistrarsAndRegistersList` |

!!! note "Service Type Identifiers"

    Service type identifiers distinguish between **Issuance** and **Revocation**
    services. Implementers should refer to [ETSI TS 119
    602](../../ecosystem-vision-and-fundamentals/standards.md#etsi-standards)
    Annexes D-I for the complete profile specifications for each role.

---

## Sandbox vs. Production Environments

Both environments are following the same architecture and validation rules, but are strictly separated:

- Separate TL URLs/signing keys, PKIs, policy OIDs, DNS/SANs, CRL endpoints.
- Clients for SANDBOX must *only* trust SANDBOX TL; ditto for PROD.
- Prefer short-lived certs in TEST; re-issue under PROD PKI for go-live.

The production trusted entities will be notified to the European Commission and included in the respective **EU Lists of Trusted Entities** (per role type) as per Commission Implementing Regulation (EU) 2024/2980.
The sandbox trusted entities will not be notified to the EC, but the endpoints will be made available in the Sandbox environment for testing purposes.

<!-- Removed in RO Wallet -- reference to the German developer guide for the detailed validation flow; an RO developer guide is planned and will be published at a later stage -->

---

## Wallet Attestation

Within the eIDAS ecosystem, Wallets need to authenticate toward PID Providers and EAA providers to prove their authenticity and trustworthiness. Therefore, Wallet Providers issue assertions regarding particular Wallet Units. These assertions are referred to as **Wallet Attestation** and **Key Attestation**.

### Attestation Flow

1. Before issuing a Wallet Attestation, the Wallet Provider Backend checks various inputs, including information from the **Platform Provider** (e.g., mobile OS) about the integrity and version of the Wallet app on the user's device.
<!-- RO modification: Trust Validation Overview -- steps 2 to 4 aligned with the RO Wallet architecture and RO_PID_31, RO_PID_33: the Remote WSCA signs the Key Attestation; the PID Provider validates against the trust anchors configured per Wallet Solution -->
2. The Wallet Instance Attestation (Wallet Attestation) is signed by the Wallet Provider Backend (WPB), and the Key Attestations by the Remote WSCA.
3. The corresponding Wallet Provider certificates are included in the EU Wallet Providers List (published by the EC based on MS notifications). The PID Provider does not use this list; it configures trust anchors per Wallet Solution (RO_PID_31).
4. By presenting the Wallet Instance Attestation and the Key Attestation during issuance, the Wallet Unit proves its authenticity to the PID Provider. The PID Provider validates them against the trust anchors it has configured for the Wallet Solution.

There may be multiple Key Attestations from a Wallet Unit during one OpenID4VCI flow. The Wallet Provider may set up a pseudonymous user account for a particular user during the installation and activation of the Wallet Unit.

### Technical Format

For the [OpenID for Verifiable Credentials](https://openid.net/sg/openid4vc/) protocol family, the Wallet Attestations are JWTs conforming to the definition given in the [OpenID4VC High Assurance Interoperability Profile with SD-JWT VC](https://openid.github.io/OpenID4VC-HAIP/openid4vc-high-assurance-interoperability-profile-wg-draft.html).

The Wallet Attestation mechanism ([OAuth 2.0 Attestation-Based Client Authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/)) is yet to be finalized, so details are subject to change.

<!-- RO modification: Trust Validation Overview -- link to the archived Wallet Attestation flow replaced by a link to the live EAA Issuance Flow; the archive is not published -->
!!! info "Implementation Details"

    The use of the Wallet Attestation during credential issuance is shown in the [EAA Issuance Flow](../../features/EAA/EAA-Issuance-OpenID4VC.md).

---

## Wallet Invocation

For Relying Parties it would be helpful if all wallet implementations in Europe share the same invocation mechanism.
<!-- Removed in RO Wallet -- sentence linking to the EUDI-link governance proposal; the archive is not published -->

---

## Transparency and Auditability

Transparency features accompany the trust mechanisms:

- **User transparency**: The Wallet Unit makes all transactions (PID/EAA issuance and presentations) transparent to the user, e.g., through a dashboard. This information is managed and stored by the Wallet Unit only.
- **Public auditability**: Registration information of RPs, including history, is made public to ensure that public audit is possible.
