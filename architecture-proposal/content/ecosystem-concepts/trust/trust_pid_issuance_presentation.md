---
format: md
---
<!-- RO modification: Trust in PID Issuance and Presentation -->
<!-- RO modification: Trust in PID Issuance and Presentation -- "Pub-EAA" instead of "PubEAA" throughout, as in the Glossary -->
# Trust in PID Issuance and Presentation

<!-- RO modification: Trust in PID Issuance and Presentation -- structure of the German chapter kept; trust statements aligned with the RO PID Rulebook v0.5 (RO_PID_31, RO_PID_33, RO_PID_34, RO_PID_36, RO_PID_47, RO_PID_48, RO_PID_53, RO_PID_54, RO_PID_56 to RO_PID_60) and with the RO Wallet ecosystem (single PID Provider DGEP, WRP Registrar operated by STS, no Orchestrator, national trust lists not yet decided) -->

## Overview

Personal Identification Data (PID) represents core identity data of a person and
forms the foundational identity layer within the RO Wallet Ecosystem. PID is
distinct from other attestation types (EAA, QEAA, Pub-EAA) in that it focuses on
core identity establishment.

!!! info "Note"

    The RO Wallet Ecosystem has a single PID Provider: the General Directorate
    for Persons' Records (DGEP). DGEP issues the PID in line with the
    [RO PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid).
    References in the form RO_PID_nn on this page are provisions of that
    Rulebook.

For guidance on the differences between PID and other attestation types, see the
[Trust Overview and Decision Guide](./decision-guide.md).

---

## Trust Model for PID

Trust in PID is anchored in:

<!-- RO modification: Trust in PID Issuance and Presentation -- "National certification" row removed (no certification of the PID Provider); notification, registration and access certificate rows added from RO_PID_31, RO_PID_34 and RO_PID_53 -->
| Trust Element                   | Description                                                                                                                                                                        |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Member State responsibility** | PID is issued by DGEP under the responsibility of Romania                                                                                                                          |
| **Level of Assurance High**     | Identity proofing and verification at assurance level high (CIR 2015/1502), by remote enrolment with the Romanian eID (CEI) (RO_PID_31)                                            |
| **Notification**                | Romania notifies DGEP as PID Provider to the Commission. The Commission publishes the trust anchors of DGEP in the List of Trusted Entities of PID Providers (RO_PID_53)            |
| **Registration**                | DGEP is registered in the National Register of Wallet Relying Parties (RNBP), operated by the Special Telecommunications Service (STS), with the entitlement `PID_Provider` (RO_PID_53) |
| **Access certificate**          | DGEP identifies itself to Wallet Units with its access certificate (WRPAC), which signs its Credential Issuer Metadata (RO_PID_34). Registration may lead to a registration certificate being issued to DGEP, but the Rulebook does not use it in PID issuance (RO_PID_34, RO_PID_53) |

### Liability under PID

<!-- RO modification: Trust in PID Issuance and Presentation -- responsibilities assigned to Romania and DGEP; "national trust infrastructure" replaced by notification and registration, as national trust lists are not yet decided -->
Romania is responsible for the proper functioning of the PID system. DGEP
operates the PID Provider. This includes:

- Ensuring the integrity of the identity proofing process (RO_PID_31)
- Operating the PID Provider and the hardware security modules that hold its
  PID signing keys (RO_PID_54)
- Notifying DGEP to the Commission and keeping its registration in the RNBP
  up to date (RO_PID_53)
- Publishing the list of Wallet Solutions from which DGEP accepts a request for
  a PID (RO_PID_31)

---

## Trust Architecture

The technical trust architecture for the PID-related use cases is shown in the
following figure:

<!-- RO modification: Trust in PID Issuance and Presentation -- German figure trust-pid.png replaced by a PlantUML diagram of the RO Wallet Ecosystem: WRP Registrar operated by STS without orchestration role or Ecosystem Management Portal, Lists of Trusted Entities published by the Commission, Wallet Backend of the Wallet Provider (DGCTI) with WPB, RWSCA and MDVM, eID Server of the eID Provider (DGEP), Wallet Solution trust anchors configured by the PID Provider; entity names as in the Deployment View -->
```plantuml
@startuml
skinparam backgroundColor #ffffff
skinparam shadowing false
skinparam actorStyle awesome
skinparam defaultTextAlignment center
skinparam defaultFontSize 14
skinparam ArrowFontSize 12
skinparam ArrowThickness 1.5
skinparam nodesep 90
skinparam ranksep 80
skinparam rectangle {
  BackgroundColor #DDEEFF
  BorderColor BLACK
}
skinparam legend {
  backgroundColor #GhostWhite
  entrySeparator #GhostWhite
}
!define WALLET #2E8B57
!define PIDP #D98E04
!define RP #C0392B
!define LOOKUP #555555

actor "User" as User
rectangle "**Wallet Unit**" as WU
rectangle "**Wallet Backend**\n(Wallet Provider, DGCTI)\n\nWallet Provider Backend (WPB)\nRemote WSCA (RWSCA)\nMDVM" as WB
rectangle "**eID Server**\n(eID Provider, DGEP)" as EIDS
rectangle "**PID Provider** (DGEP)\n\nPID Provider Backend\nPID status list" as PP
rectangle "**Relying Party Instance**" as RPI
rectangle "**Lists of Trusted Entities**\n(published by the Commission)\n\nPID Providers\nWallet Providers\nWRPAC Providers\nWRPRC Providers\nRegistrars and Registers" as LOTE #FFFFFF
rectangle "**STS**\n\nWRP Registrar (RNBP)\nAccess Certificate Issuer\nRegistration Certificate Issuer" as STS

User .down.> WU

' Wallet trust management
WB -left[WALLET]-> WU : WIA (WPB)\nKey Attestation\n(RWSCA)
WU -down[WALLET]-> PP : WIA,\nKey Attestation
WB .down[WALLET].> LOTE : notified\n(Wallet Providers)

' PID Provider trust management
PP -up[PIDP]-> WU : signed metadata\n(access certificate),\nPIDs
WU -left[PIDP]-> EIDS : CEI\nverification
EIDS -down[PIDP]-> PP : verification result,\nPID attributes\n(from RNEP)
PP .right[PIDP].> LOTE : notified\n(PID Providers)
RPI .left[PIDP].> LOTE : look up\nPID Providers
RPI .down[PIDP].> PP : check PID status\n(PID status list)
STS -up[PIDP]-> PP : access certificate
PP .down[PIDP].> STS : registered\n(PID_Provider)

' Relying Party trust management
RPI -up[RP]-> WU : presentation request\n(access + registration\ncertificate)
WU -down[RP]-> RPI : PID\npresentation
STS -up[RP]-> RPI : access +\nregistration certificates
RPI .down[RP].> STS : registered\n(intended use)
STS .up[RP].> LOTE : listed\n(WRP Registrar, issuers)

' look-ups by the Wallet Unit
WU .down[LOOKUP].> LOTE : look up WRPAC\nand WRPRC Providers

note left of PP
  Wallet Instance Attestation and
  Key Attestation are verified against
  trust anchors configured per
  Wallet Solution (RO_PID_33)
end note

legend right
  |= Colour |= Trust management |
  |<color:WALLET>━━━</color>| Wallet |
  |<color:PIDP>━━━</color>| PID Provider |
  |<color:RP>━━━</color>| Relying Party |
  |  ┄┄┄ | notification, registration, look-up |
endlegend
@enduml
```

Figure: Technical trust architecture for PID issuance and presentation

In the RO Wallet Ecosystem, the WRP Registrar is operated by STS, which also keeps
the RNBP and issues the access and registration certificates (see the
[Deployment View](../deployment-view.md)). The trust lists are the Lists of
Trusted Entities published by the Commission; national trust lists are a
[planned update](./national-trust-list.md). The Wallet Backend comprises the
Wallet Provider Backend (WPB), which signs the Wallet Instance Attestation, the
Remote WSCA (RWSCA), which signs the Key Attestation, and the Mobile Device
Vulnerability Management (MDVM).

This trust architecture is used by several trust-related processes during the
lifecycle of a PID. For a description of general trust management between the
participants of the ecosystem see [Trust Validation
Overview](./trust-validation.md). The PID flows step by step are described in
the [PID Runtime Views](../../features/PID/runtime-views.md).

---

## During PID Issuance

<!-- RO modification: Trust in PID Issuance and Presentation -- aligned with RO_PID_31, RO_PID_33, RO_PID_34 and RO_PID_36: Wallet Solution trust anchors configured by DGEP instead of a look-up in the Wallet Providers list; no revocation check of the attestations required; PID status lists and revocation per Rulebook Chapter 7 (RO_PID_56, RO_PID_58, RO_PID_60) -->
- Before requesting a PID, the Wallet Unit requests the signed Credential
  Issuer Metadata of the PID Provider. The metadata are signed with the key of
  the PID Provider's access certificate, and the access certificate is included
  in the `x5c` header (RO_PID_34)
- The Wallet Unit validates the access certificate: it must be authentic, valid
  at the time of validation, and issued by an Access Certificate Authority
  included in an Access Certificate Authority List of Trusted Entities. If this
  does not confirm that the PID Provider is DGEP, the Wallet Unit does not
  request a PID. This applies whether issuance starts from a Credential Offer
  or from the Wallet Unit; a Credential Offer confers no trust (RO_PID_34)
- The Wallet Unit authenticates to the PID Provider with its Wallet Instance
  Attestation (`attest_jwt_client_auth`) in the Pushed Authorization Request
  and in every token request that uses a refresh token. It presents a Key
  Attestation in the DPoP proof of the token request that exchanges the
  authorization code, and in every Credential Request that uses the
  `attestation` proof type (RO_PID_33)
- During enrolment, the eID Server verifies the user's CEI. The PID Provider
  completes the authorization only if this verification succeeds, and the
  verification is bound to the Wallet Unit that receives the PID (RO_PID_31)
- The PID Provider verifies the signature of each attestation with the
  certificate in its `x5c` header, and validates that certificate against the
  trust anchors it has configured for the Wallet Solution. It refuses the
  request if it has no trust anchor for that Wallet Solution or if the
  verification fails. A Key Attestation must attest key storage and user
  authentication resistant to attackers with high attack potential
  (`iso_18045_high`) (RO_PID_31, RO_PID_33, RO_PID_36)
- The Rulebook does not require the PID Provider to check the revocation status
  of the Wallet Instance Attestation or the Key Attestation at issuance
  (RO_PID_31, RO_PID_33)
- Each PID is bound to a key pair whose private key is generated in, and never
  leaves, the Wallet Secure Cryptographic Device of the Wallet Unit (RO_PID_36)
- The PID Provider signs the PIDs with keys held in a hardware security module
  (RO_PID_54). Each PID carries the signing certificate (`x5chain` in the
  ISO/IEC 18013-5 (mdoc) encoding, `x5c` in the SD-JWT VC encoding), together
  with the `x5u` and `x5t` (mdoc) or `x5t#S256` (SD-JWT VC) header parameters
  (Rulebook Sections 3.1.6 and 4.1.4, RO_PID_53)
- Each PID carries a reference to its own entry in a PID status list: the URL
  of the list, assigned at issuance under the domain `rowallet.gov.ro`, and a
  randomly assigned index (RO_PID_56, RO_PID_57)
- The PID Provider publishes each PID status list as a signed Status List Token
  in both JWT and CWT form (RO_PID_56)
- Only the PID Provider revokes a PID. Revoking a logical PID revokes every
  technical PID derived from it and ends its replenishment, and a revocation
  is never reversed (RO_PID_58). The PID Provider revokes the logical PID when
  the Wallet Instance Attestation of the Wallet Unit holding it is revoked
  (RO_PID_60)

---

## During PID Presentation and Validation

<!-- RO modification: Trust in PID Issuance and Presentation -- aligned with RO_PID_47, RO_PID_48, RO_PID_53, RO_PID_56 and RO_PID_59; the Relying Party's look-up of the Wallet Providers list removed (the Relying Party does not receive a Wallet Instance Attestation in a presentation) -->
- A PID is presented remotely with OpenID4VP as profiled by HAIP. The Rulebook
  provides for no proximity presentation, no presentation through the W3C
  Digital Credentials API and no server retrieval (RO_PID_48)
- The Relying Party Instance signs the presentation request with the key of its
  access certificate and includes its access certificate and registration
  certificate
- The Wallet Unit verifies the access and registration certificates of the
  Relying Party via the access certificate and registration certificate
  provider Lists of Trusted Entities and the corresponding revocation / status
  lists, and compares the requested attributes with those registered for the
  Relying Party
- The Wallet Unit authenticates the user before it presents any attribute, and
  presents only the attributes that the user has approved. A request for the
  portrait needs the user's explicit approval (RO_PID_47)
- The Relying Party authenticates and validates every PID it requests. It
  verifies the PID signature certificate against the trust anchors of DGEP in
  the List of Trusted Entities of PID Providers (RO_PID_53)
- During PID presentation, an RP does not directly verify the validity of the
  Wallet Unit but can do so implicitly by verifying the presented PID and its
  device binding
- The Relying Party checks the status of the PID with the status list at the
  URL carried in the PID (RO_PID_56). The status lists are publicly accessible
  without authentication (RO_PID_57). The Relying Party does not rely on a
  Status List Token after its `exp`; if no valid status information is
  available, it decides on the basis of a risk analysis. It refuses a technical
  PID whose technical validity period has ended (RO_PID_59)

---

## PID PKI

<!-- RO modification: Trust in PID Issuance and Presentation -- limited to the requirements of the RO PID Rulebook (RO_PID_53, RO_PID_54); the separation of the signing keys and certificates for PIDs and status lists, their issuance by different CAs, the PKI options and the figures pid_pki_model_1.png and pid_pki_model_2.png removed until the PID PKI architecture is decided -->
The issuing and revocation services of Romanian PID Provider use digital certificates
to sign issued PID credentials and corresponding PID status lists. These
certificates are provided by a DGEP PID PKI:

- the private keys that sign PIDs are generated and held in a hardware security
  module certified to at least FIPS 140-3 Level 3 or Common Criteria EAL4+, are
  not exportable in plaintext, and follow a documented lifecycle covering
  generation, activation, rotation, revocation and destruction. DGEP operates
  this infrastructure (RO_PID_54)
- rotating a signing key does not invalidate technical PIDs already issued
  under the superseded key. DGEP keeps the corresponding trust anchor available
  for the remainder of their technical validity period (RO_PID_54)
- cryptography is compliant to mandatory algorithms in eIDAS Implementing Acts,
  see Cryptographic Algorithms in [Security Requirements](../crosscutting-concepts/security-requirements.md).
  The Rulebook does not fix the algorithms for the PID
- Relying Parties retrieve the trust anchors of DGEP from the List of Trusted
  Entities of PID Providers published by the Commission (RO_PID_53; see
  [Trust Validation Overview](./trust-validation.md#pid-provider))

The structure of the PID PKI is currently under development. It is a
[planned update](./pki-and-trust-anchor.md).

<!-- Removed in RO Wallet -- Option 1 (PID Root CA with Sub-CAs, figure pid_pki_model_1.png) and Option 2 (self-signed issuing PID CAs, figure pid_pki_model_2.png); the structure of the PID PKI is not yet decided -->

To verify a PID, a Relying Party follows the certificate chain of its signing
certificate to a trust anchor of DGEP in the List of Trusted Entities of PID
Providers.

---

## Related Resources

<!-- RO modification: Trust in PID Issuance and Presentation -- duplicate Decision Guide entry merged; RO PID Rulebook and PID chapters added -->
- [RO PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid) —
  Normative requirements for the PID and the PID Provider
- [Trust Overview and Decision Guide](./decision-guide.md) — For understanding
  trust models, credential definitions and comparison
- [Trust Validation Overview](./trust-validation.md) — For technical validation
  details
- [Wallet-Relying Party Authentication](./wallet-relying-party-authentication.md) —
  For RP registration and certificates
- [PID Runtime Views](../../features/PID/runtime-views.md) — For the PID
  issuance and presentation flows
