---
format: md
---

<!-- RO modification: Deployment View -->
# RO Wallet Ecosystem Architecture

<!-- RO modification: Deployment View -->
## Deployment View

<!-- RO modification: Deployment View -->
This Deployment View describes the allocation of application and technology components to physical infrastructure within the RO Wallet Ecosystem. It provides a high-level overview of the deployment architecture, identifying the actors responsible for operating the various systems and the environments in which these systems are deployed.

The view maps the logical architecture to concrete technology elements, including hardware resources, deployed software components, and the interfaces between the participating actors.

Its purpose is to illustrate how the ecosystem is deployed by explicitly linking software components to specific infrastructure elements, rather than presenting a purely hardware-agnostic solution. This approach helps identify the required interfaces, clarify responsibilities across organizational boundaries, and establish appropriate security controls and trust boundaries.

<!-- RO modification: Deployment View -- node "Orchestrator" replaced by "WRP Registrar (STS)", as the Registrar is operated by STS; connection ⑦ removed; entity names adapted to reflect the Romanian RO Wallet ecosystem. -->
```plantuml
@startuml
skinparam backgroundColor #ffffff
skinparam shadowing false
skinparam actorStyle awesome
skinparam defaultTextAlignment center
!define GREY #CCCCCC
!define LIGHTGREY #EEEEEE
skinparam rectangle {
  BackgroundColor WHITE
  BorderColor BLACK
}
skinparam boxPadding 10
skinparam ArrowColor GREY
skinparam ArrowFontSize 18
skinparam legend {
  backgroundColor #GhostWhite
  entrySeparator #GhostWhite
}

node "eID Provider (DGEP)" as eIDProvider {
  artifact  "Romanian eID (CEI)" <<secure>> as eID LIGHTGREY
  component "eID Server" as eIDServer LIGHTGREY
}

node "User's Device" as UsersDevice {
  component "User's RO Wallet Instance" as Wallet GREY
}

node "Trust Components" as TrustCom {
  component "EU List of Trusted Lists" as TrustedLists GREY
  component "QTSP" as QTSP
  component "Authentic Sources" as AuthSource
  component "Access Certificate Issuer (STS)" as ACs GREY
  component "Registration Certificate Issuer (STS)" as RCs GREY
}

node "Wallet Provider (DGCTI)" as WalletProvider {
  component "Wallet Backend" as WalletBackend GREY
}

node "WRP Registrar (STS)" as RegistrarSTS {
  component "WRP Registrar" as Registrar GREY
}

node "EAA Provider" as EAAProvider {
  component "EAA Issuing Service" as EAAIssuingService GREY
}

node "PID Provider (DGEP)" as PIDProvider {
  component "PID Provider\nBackend" as PIDBackend GREY
}

node "Relying Party" as RelyingParty {
  component "Auth Component" as VerificationComponent GREY
}

WalletProvider -[hidden]right- TrustCom

WalletProvider <--> UsersDevice : ①
UsersDevice <-left-> eIDProvider : ②
UsersDevice <--> PIDProvider : ③
PIDProvider --> eIDProvider : ④
UsersDevice <--> RelyingParty: ⑤
UsersDevice <--> EAAProvider: ⑥

PIDProvider -left-> RegistrarSTS : ⑦
EAAProvider --> RegistrarSTS : ⑦
RelyingParty --> RegistrarSTS : ⑦

legend right
  <#GhostWhite,#GhostWhite>|        |= __Legend__ |
  |<GREY>| Ecosystem Components|
  |<LIGHTGREY>| Not part of the Ecosystem|
endlegend
@enduml
```
<!-- RO modification: Entity names updated and their definitions reformulated to reflect the specific roles and responsibilities within the Romanian RO Wallet ecosystem. -->
### Nodes

| Nodes                         | Description                          |
| ----------------------------- | ------------------------------------ |
| `EAA Provider`                | Electronic Attestation of Attributes (EAA) Provider is an entity responsible for issuing Electronic Attestations of Attributes at the user’s request. EAAs allow users to prove specific attributes in a secure, standardized, and legally recognized way. For the purpose of this ecosystem illustration, this must be understood as QEAA, Pub-EAA or simple EAA provider.  |
| `eID Provider (DGEP)` | The General Directorate for Persons' Records (DGEP), within the Ministry of Internal Affairs (MAI), is responsible for issuing the Romanian eID card (CEI, Cartea Electronică de Identitate), which serves as a means of electronic identification for PID issuance within the RO Wallet Ecosystem. |
| `WRP Registrar (STS)`             | The Wallet-Relying Party Registrar (WRP Registrar) registers and validates the wallet-relying parties established in Romania, including providers of person identification data (PID) and of electronic attestations of attributes. Each wallet-relying party declares the services it offers or the data it will request from users' wallets, and why it needs that data (its intended use).<br><br>The register is public and electronically sealed, so anyone, user or wallet, can check who is asking for data and whether the request matches what was registered. This keeps participants transparent and accountable under the eIDAS Regulation and Implementing Regulation (EU) 2025/848. Parties registered in Romania can interact with EUDI wallets across the EU.<br><br>The RO Wallet ecosystem provides for a single WRP Registrar. In Romania, this role is performed by the Special Telecommunications Service (STS). |
| `PID Provider (DGEP)`                | A PID Provider is a trusted entity responsible for verifying the identity of the user in compliance with Level of Assurance (LoA) high requirements, issuing a Person Identification Data (PID) credential to the RO Wallet, and making available, in a privacy-preserving manner, information that allows Relying Parties to verify the validity of the PID.<br><br>The PID Provider ensures that person identification data - such as name and date of birth - is securely generated, validated, and made available to the wallet. The PID Provider is part of the core infrastructure of the RO Wallet Ecosystem. The current ecosystem foresees a single PID Provider.<br><br>In Romania, the PID Provider is the General Directorate for Persons' Record (DGEP), within the Ministry of Internal Affairs (MAI). |
| `Relying Party`               | A Relying Party (RP) is an entity - public or private - that interacts with RO Wallet to verify identity data or attributes for authentication, authorization, or service access.<br><br>Both public and private Relying Parties must register within the Wallet Relying Party Registrar, and declare their intended use of RO Wallet data to ensure compliance with eIDAS and ecosystem rules. The ecosystem envisions multiple public and private Relying Parties. |
| `Trust Components`            | Components that establish, manage, and support trust relationships within the RO Wallet Ecosystem. |
| `User's Device`               | A mobile device (smartphone) used by the end user to run the RO Wallet application. The application runs locally on the device, enabling user interaction and communication with relevant ecosystem services. |
| `Wallet Provider (DGCTI)`             | An organization responsible for providing and operating the RO Wallet solution, ensuring its compliance with applicable security and technical requirements, and ensuring that it undergoes the required certification process in accordance with the eIDAS framework.<br><br>In Romania, the Wallet Provider is the General Directorate for Communications and Information Technology (DGCTI), within the Ministry of Internal Affairs (MAI).  |

<!-- RO modification: Entity names updated and their definitions reformulated to reflect the specific roles and responsibilities within the Romanian RO Wallet ecosystem. -->
### Components

| Components                                           | Description                          |
| ---------------------------------------------------- | ------------------------------------ |
| EAA Provider - `EAA Issuing Service`                 | An issuing service provided by multiple Electronic Attestation of Attributes (EAA) Providers. |
| eID Provider (DGEP) - `Romanian eID (CEI)`                        | The Romanian eID card (CEI, Cartea Electronică de Identitate) serves as the means of electronic identification for PID issuance within the RO Wallet Ecosystem.<br><br>The CEI is issued by the General Directorate for Persons' Record (DGEP), within the Ministry of Internal Affairs (MAI), and contains an electronic chip storing the holder's identity data and two digital certificates: one for electronic authentication and one for electronic signing.<br><br>The authentication certificate is used during the remote onboarding process for PID issuance, in accordance with requirement RO_PID_31 of the Romanian PID Rulebook, to authenticate the holder and support identity verification.<br><br>The CEI is not the authoritative source of PID attribute values. These attributes are retrieved from the National Register for Persons' Records (RNEP). |
| eID Provider (DGEP) - `eID Server`                 | A backend system operated by the General Directorate for Persons' Records (DGEP) and accessed by the RO Wallet application through the eID SDK. It is responsible for verifying the user's identity using the Romanian electronic identity card (CEI) and retrieving the official identification attributes from the National Register for Persons' Records  (RNEP), which are then provided to the PID Provider Backend for PID issuance. |
| WRP Registrar (STS) - `WRP Registrar`                    | The Wallet-Relying Party Registrar (WRP Registrar) registers and validates the wallet-relying parties established in Romania, including providers of person identification data (PID) and of electronic attestations of attributes. Each wallet-relying party declares the services it offers or the data it will request from users' wallets, and why it needs that data (its intended use).<br><br>The register is public and electronically sealed, so anyone, user or wallet, can check who is asking for data and whether the request matches what was registered. This keeps participants transparent and accountable under the eIDAS Regulation and Implementing Regulation (EU) 2025/848. Parties registered in Romania can interact with EUDI wallets across the EU.<br><br>The RO Wallet ecosystem provides for a single WRP Registrar. In Romania, this role is performed by the Special Telecommunications Service (STS). |
| PID Provider (DGEP) - `PID Provider Backend`                | A backend component operated by the PID Provider (DGEP), responsible for issuing Person Identification Data (PID) credentials to the RO Wallet upon request. It receives the PID attributes from the eID Server, which retrieves them from the National Register for Persons' Records  (RNEP), and generates and delivers the corresponding PID credentials. The backend processes the PID attributes during issuance without persistently storing them in plaintext. |
| Relying Party - `Auth Component`                     | The Authentication Component is a technical system provided and operated by the Relying Party to authenticate or identify users through the RO Wallet. It interacts with the PID Provider Backend as part of the authentication or identification process and consumes issued PID without storing or generating PID itself. |
| Trust Components - `Access Certificate Issuer (STS)`       | Issues access certificates (WRPACs) to registered wallet-relying parties, which wallets use to identify who is requesting data. |
| Trust Components -  `Authentic Sources`              | Authentic Sources are public or private systems or repositories, held under the responsibility of a public sector body, that contain and provide attributes about a natural or legal person or object and that is considered to be a primary source of that information or recognized as authentic in accordance with Union or national law, including administrative practice. Examples include civil registries, education databases, licensing authorities, or company registers.<br><br>Authentic Sources provide the factual basis for attribute issuance but are outside the scope of the RO Wallet Ecosystem.|
| Trust Components - `EU List of Trusted Lists`        | Trust Lists for PID Provider, (Q/Pub)EAA Provider, Wallet Provider, Registrar, Access Certrificates and Registration Certificates |
| Trust Components - `Registration Certificate Issuer (STS)` | Issues registration certificates (WRPRCs) to registered wallet-relying parties, after their registration is published. Each certificate states the party's intended use and the data it may request, so wallets can tell users why data is requested and flag excessive requests. |
| Trust Components - `QTSP`                            | A Qualified Trust Service Provider (QTSP) is a trust service provider that has received qualified status from a supervisory body in an EU Member State, allowing it to provide qualified trust services, including qualified electronic signatures (QES), which have legal effects equivalent to handwritten signatures across the EU.<br><br>Besides the free-of-charge QES for non-professional purposes, there will also be the option to use QES services for any use case. The RO Wallet Ecosystem can interact with multiple QES Providers / QTSPs listed in the EU Member States' Trusted Lists.<br><br>In Romania, the QTSP that will enable RO Wallet users to generate free QES is the Special Telecommunications Service (STS). |
| User's Device - `User's RO Wallet Instance`        | A native mobile application distributed via the official app stores. The RO Wallet Instance is certified and installed on the user’s device. It requires an active network connection and is not capable of offline operation. The app provides the user interface and communicates with backend services. |
| Wallet Provider (DGCTI) - `Wallet Backend`                   | Backend component provided by the Wallet Provider (DGCTI). It verifies that the Wallet User has installed an authentic wallet application on a trusted device, issues Wallet Instance Attestations (WIAs) for valid Wallet Instances, securely manages the associated cryptographic keys through the Remote Wallet Secure Cryptographic Application (RWSCA), and maintains the revocation status of these instances. |

<!-- RO modification: Connection descriptions updated and reformulated to reflect the specific interactions, roles, and responsibilities of the components within the Romanian RO Wallet ecosystem, in alignment with the PID issuance and presentation flows. -->
### Connections

The connections described in the following table illustrate the high-level interactions between the nodes and components of the RO Wallet Ecosystem. They are intended to provide a conceptual understanding of how the ecosystem components interact and do not replace the Runtime View, which describes the detailed technical flows separately. These descriptions are non-normative and focus on the general interactions rather than specific protocols or implementation details.

| Connection | Description                                                                                                                                                                      |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1          | In the RO Wallet Ecosystem, the user's device hosts the Wallet Instance, which enables users to securely manage and present credentials under their control. The Wallet Provider (DGCTI) supplies the RO Wallet mobile application and supporting backend services, including Wallet Instance Attestation, and is responsible for their lifecycle management and compliance with applicable requirements, but has no access to the user’s private keys or credential data. |
| 2          | Within the ecosystem, the User's Device establishes a secure connection to the eID Provider (DGEP) – eID Server. The user reads the CEI chip over NFC with the RO Wallet, and the eID Server performs CEI verification as part of the initial PID issuance process. |
| 3          | The User's Wallet Instance establishes a secure connection with the PID Provider (DGEP) to request and receive Person Identification Data (PID) credentials after successful identity verification. The credentials are cryptographically bound to keys managed by the Remote WSCA (RWSCA) and associated with the corresponding Wallet Unit.  |
| 4          | The PID Provider (DGEP) communicates securely with the eID Provider (DGEP) – eID Server to obtain the CEI verification result and the required identification attributes. The PID attributes are retrieved from the National Register of Persons (RNEP) through the eID Server, while the CEI is used for identity verification and not as a source of PID attributes. |
| 5          | The User's Wallet Instance establishes a secure connection with the Relying Party to present PID credentials or requested attributes. The Wallet Instance verifies the Relying Party's identity and registration information, obtains the user's consent, and supports selective disclosure. The Relying Party validates the presented credentials and their cryptographic proofs. |
| 6          | The User's Wallet Instance establishes a connection with the EAA Provider to request and receive Electronic Attestations of Attributes (EAAs). The EAA Provider verifies the required information and issues the corresponding attestations to the Wallet Instance. |
| 7          | Within the RO Wallet Ecosystem, the PID Provider (DGEP), EAA Providers, and Relying Parties interact with the WRP Registrar (STS) for registration and management of their information in the National Register of Wallet Relying Parties (RNBP). STS also issues Wallet Relying Party Registration Certificates (WRPRCs) and Wallet Relying Party Access Certificates (WRPACs) in accordance with the applicable requirements. |
