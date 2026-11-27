---
format: md
hide:
  - toc
---
# RO Wallet Ecosystem Architecture

<!-- RO modification: Building Block View -->
## Building Block View

### Global Context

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
skinparam ArrowFontColor GREY
rectangle "RO Wallet Ecosystem" as EUDI {
  rectangle "Wallet Ecosystem" as WalletEcosystem GREY {
    skinparam BackgroundColor WHITE
  }
}
actor "RO Wallet User" as User LIGHTGREY
rectangle "Relying Parties" as RPs LIGHTGREY
rectangle "App Stores / OSs" as AppStores LIGHTGREY
User -r[GREY,dashed]-> WalletEcosystem
WalletEcosystem -d[GREY,dashed]-> AppStores
RPs -l[GREY,dashed]-> WalletEcosystem
@enduml
```

| Element | Description |
| --- | --- |
| `App Stores / OSs` | RO Wallet can be downloaded and installed from the Apple App Store or Google Play Store. The application supports both iOS and Android operating systems. |
| `RO Wallet User` | Citizen using the RO Wallet application. |
| `RO Wallet Ecosystem` | The ecosystem of entities, components, and interactions involved in the provision and use of the RO Wallet, as described in the following section. |
| `Relying Parties` | A Relying Party (RP) is an entity — public or private — that interacts with RO Wallet to verify identity data or attributes for authentication, authorization, or service access. Both public and private Relying Parties must register and declare their intended use of RO Wallet data to ensure compliance with eIDAS and ecosystem rules. The ecosystem envisions multiple public, civic, and private Relying Parties. |

### RO Wallet Ecosystem

<!-- RO modification: Building Block View -- element "Registrar / EMP" (Ecosystem Operator with Ecosystem Management Portal) renamed to "WRP Registrar (STS)"; in Romania the Registrar is operated by STS -->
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
skinparam ArrowFontColor GREY
rectangle "RO Wallet Ecosystem" as EUDI {
  rectangle "WRP Registrar (STS)" as Registrar GREY {
    skinparam BackgroundColor WHITE
  }
  rectangle "Access Certificate Provider (STS)" as ACP GREY {
    skinparam BackgroundColor WHITE
  }
  rectangle "Wallet Unit" as Wallet GREY {
    skinparam BackgroundColor WHITE
  }
  rectangle "Wallet Backend" as WB GREY {
    skinparam BackgroundColor WHITE
  }
  rectangle "PID Provider (DGEP)" as PP GREY {
    skinparam BackgroundColor WHITE
  }
}
actor "RO Wallet User" as User LIGHTGREY
rectangle "Relying Parties" as RPs LIGHTGREY
rectangle "App Stores / OSs" as AppStores LIGHTGREY
User -r[GREY,dashed]-> Wallet
Registrar -r[GREY,dashed]-> ACP
Wallet -r[GREY,dashed]-> PP
Wallet <-d[GREY,dashed]-> WB
Wallet <-u[GREY,dashed]-> Registrar
RPs -d[GREY,dashed]-> Registrar
WB -r[GREY,dashed]-> AppStores
@enduml
```

| Element | Description |
| --- | --- |
| `WRP Registrar (STS)` | The Relying Party Registrar (WRP Registrar) is responsible for the registration, validation, and administration of Relying Parties interacting with RO Wallet.<br><br>It ensures that participants declare their intended uses, comply with eIDAS requirements, and operate transparently to maintain trust and security. The RO Wallet Ecosystem envisions a single WRP Registrar.<br><br>In Romania, the WRP Registrar is the Special Telecommunications Service (STS). |
| `Wallet Unit` | RO Wallet application downloaded and installed by the Wallet User on their own compatible device. |
| `Wallet Backend` | Backend component provided by the Wallet Provider. It verifies that the Wallet User has installed an authentic wallet application on a trusted device, issues Wallet Instance Attestations (WIAs) for valid Wallet Instances, securely manages the associated cryptographic keys through the Remote Wallet Secure Cryptographic Application (RWSCA), and maintains the revocation status of these instances. |
| `Access Certificate Provider (STS)` | Provider of access certificates for central ecosystem components, including the PID Provider.<br><br>In Romania, the Wallet Relying Party Access Certificate Provider is the Special Telecommunications Service (STS). |
| `PID Provider (DGEP)` | A PID Provider is a trusted entity responsible for verifying the identity of the user in compliance with  Level of Assurance (LoA) high requirements, issuing a Person Identification Data (PID) credential to the RO Wallet, and making available, in a privacy-preserving manner, information that allows Relying Parties to verify the validity of the PID.<br><br>The PID Provider ensures that person identification data - such as name and date of birth - is securely generated, validated, and made available to the wallet. The PID Provider is part of the core infrastructure of the RO Wallet Ecosystem. The current ecosystem foresees a single PID Provider.<br><br>In Romania, the PID Provider is the General Directorate for Persons' Record (DGEP), within the Ministry of Internal Affairs (MAI). |
| `App Stores / OSs` | RO Wallet can be downloaded and installed from the Apple App Store or Google Play Store. The application supports both iOS and Android operating systems. |
| `RO Wallet User` | Citizen using the RO Wallet application. |
| `Relying Parties` | A Relying Party (RP) is an entity - public or private - that interacts with RO Wallet to verify identity data or attributes for authentication, authorization, or service access. Both public and private Relying Parties must register and declare their intended use of RO Wallet data to ensure compliance with eIDAS and ecosystem rules. The ecosystem envisions multiple public, civic, and private Relying Parties. |
