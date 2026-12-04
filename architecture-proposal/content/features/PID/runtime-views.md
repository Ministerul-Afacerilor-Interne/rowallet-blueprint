---
format: md
---
<!-- RO modification: Runtime Views -->
# Ecosystem Architecture

## Person Identification Data (PID)

### Runtime Views

<!-- RO modification: Runtime Views -- structure of the German chapter kept; flows aligned with the Romanian PID Rulebook (CEI enrolment through the eID Server of the MoIA, both formats per issuance, Nonce Endpoint, key attestation, OpenID4VP 1.0 with DCQL) and with the RO Wallet architecture (Wallet Provider Backend, Remote WSCA, MDVM, RWSCA PIN, eID Client) -->

#### Basic Idea

<!-- Removed in RO Wallet -- comparison with the German "Option C" (archived PID flow); not applicable to the RO Wallet -->
In this flow, digitally signed PID credentials in the ISO/IEC 18013-5 (mdoc)
and SD-JWT VC formats are issued to the Wallet Instance utilizing the
OpenID4VCI protocol. Every issuance delivers a batch in each of the two
formats. During the first issuance, the user is authenticated using the
Romanian electronic identity card (CEI), which is verified by the eID Server of
the Ministry of Internal Affairs (MoIA). The PID attribute values are taken
from the National Register of Persons (RNEP), not from the CEI. When the PID
credentials are presented to the Relying Parties over the OpenID4VP protocol,
there is no need for the user to use the physical CEI. This flow uses the
Wallet Backend to manage keys on behalf of the Wallet Instance, under the
assumption that keys managed on the mobile device cannot be secured in a way
that is appropriate for Level of Assurance High.

The [Wallet Backend](../../ecosystem-concepts/building-block-view.md) is the
backend of the Wallet Provider. It comprises the Wallet Provider Backend (WPB),
which issues the Wallet Instance Attestation (WIA), the Remote WSCA (RWSCA),
which manages the keys in its HSM (the Remote WSCD), and the Mobile Device
Vulnerability Management (MDVM). The flows below name the WPB and the Remote
WSCA directly; the Wallet Instance obtains the MDVM token in the wallet
activation, before the flows below start.

The CEI is verified by the **eID Client**, a component of the Wallet Instance.
The Wallet Instance hands it the authorization request, the CAN and the
4-digit PIN associated with the authentication certificate stored on the CEI
(CEI PIN), both entered by the user. The eID Client starts the authorization at
the PID Provider, communicates with the eID Server and reads the CEI over NFC.
It returns to the Wallet Instance only the outcome and the address at the PID
Provider with which the issuance continues; the identity data reach the PID
Provider directly from the eID Server. The eID Client signs its proofs of
possession through the Wallet Instance, so the private key of the Wallet
Instance never leaves the hardware-backed key store.

The enrolment with the CEI creates a *logical PID* with an administrative
validity period of four years. The Wallet holds it as batches of *technical
PIDs*, each valid for at most two months and presented only once. To improve
user experience and prevent the users from tapping the CEI every time a batch
of Credentials needs to be refreshed, a **concept of Seed Credential** is
introduced. A Seed Credential is used to acquire further batches of single-use
Credentials from the Provider. The Wallet can then present these Batch
Credentials to the Relying Parties. The user only needs to present the physical
CEI once - to acquire the Seed Credential - instead of every presentation.

Such Seed Credential is issued by a PID Provider to the Wallet as a **signed
DPoP-bound refresh token** and can be stored until the end of the
administrative validity period of the logical PID. It contains the PID
attribute values of record in RNEP, encrypted with a key that only the PID
Provider holds, so the PID Provider does not need to store them itself, and the
values stay those established at the enrolment. The key that the refresh token
is bound to is generated and used in the HSM of the Remote WSCA instead of the
wallet device itself, and its key attestation is verified by the PID Provider.
The same applies to the keys that the technical PIDs are bound to.

The Remote WSCA only signs hashes: the Wallet Instance prepares the DPoP
proofs and the key binding of a presentation itself and sends only the
ready-to-be-signed hash, as the proofs contain session specific information
(audience and nonces) that should be known only to the Wallet Instance from a
privacy perspective. A signature is only created after a two-factor
authentication of the Wallet Instance: a device key attested by the Mobile
Device Vulnerability Management (MDVM) and the identity PIN. The Wallet Instance
Attestation is bound to a key held in the hardware-backed key store of the
device.

#### Cryptographic Keys

##### Prefixes

<div className="grid">
  <div className="card">

| Prefix | Meaning |
| --- | --- |
| `wb_` | Wallet Backend (WPB or Remote WSCA) |
| `pp_` | PID Provider |

  </div>

  <div className="card">

| Prefix | Meaning |
| --- | --- |
| `rp_` | Relying Party |
| `device_` | Wallet Instance |

  </div>
</div>

##### Long-Term keys

| Key                                   | Meaning        |
| ------------------------------------- | -------------- |
| $device\_pub, device\_priv$           | Wallet Instance generates this key pair in the hardware-backed key store of the device; it is attested by the MDVM and authenticates the Wallet Instance (possession factor) towards the WPB and the Remote WSCA. |
| $device\_wia\_pub, device\_wia\_priv$ | Wallet Instance generates this key pair in the hardware-backed key store of the device; the Wallet Instance Attestation is bound to $device\_wia\_pub$, and $device\_wia\_priv$ signs its proof of possession. |
| $pin\_salt$                           | Wallet Instance generates this random salt, from which and the identity PIN the `pin_derived_eph_priv` used as proof of knowledge of the identity PIN is derived. |
| $wb\_attestation\_pub_{wa}, wb\_attestation\_priv_{wa}$<br>$wb\_attestation\_pub_{ka}, wb\_attestation\_priv_{ka}$ | HSM bound key pairs of the Wallet Backend, with postfixes which are each used:<br> - `_wa`: by the Wallet Provider Backend (WPB) to sign the Wallet Instance Attestations (WIA)<br> - `_ka`: by the Remote WSCA (RWSCA) to sign the key attestations for the keys that a refresh token or a PID is bound to. |
| $wb\_dpop\_pub, wb\_dpop\_priv$       | Remote WSCA generates this HSM bound key pair, which is used to generate DPoP proofs (the key to which the refresh token used as a Seed Credential and the access tokens are bound). |
| $pp\_pub, pp\_priv$                   | PID Provider has the HSM bound long-term key pair to sign over the issued Credentials. |
| $pp\_access\_pub, pp\_access\_priv$   | PID Provider has this key pair of its access certificate, which is used to sign its Credential Issuer metadata. |
| $pp\_data$                            | PID Provider has this long-term key, which only it holds and which is used to encrypt the PID attribute values inside the Seed Credential. |
| $rp\_pub, rp\_priv$                   | Relying Party has this key pair of its access certificate, which is used to sign over the authorization request, authenticating its contents. |

<!-- RO addition: Runtime Views -->
##### Short-Term keys

| Key                                   | Meaning        |
| ------------------------------------- | -------------- |
| $pin\_derived\_eph\_pub, pin\_derived\_eph\_priv$ | Wallet Instance derives this key pair from the identity PIN and $pin\_salt$ each time the identity PIN is entered; it is never stored. |
| $batch\_kb\_X\_pub, batch\_kb\_X\_priv$ | Remote WSCA generates one HSM bound key pair for each technical PID of a batch; the technical PID is bound to $batch\_kb\_X\_pub$. |
| $rp\_eph\_pub, rp\_eph\_priv$         | Relying Party generates this key pair for each request; the Wallet encrypts the Authorization Response to $rp\_eph\_pub$. |

<!-- RO addition: Runtime Views -->
The keys of the flows below correspond to the following keys in the RO Wallet architecture:

| Flow key | RO Wallet architecture |
| --- | --- |
| `device_pub`, `device_priv` | `wi_mdvm_auth_pubk`, `wi_mdvm_auth_prvk`, attested by the MDVM token (`mdvm_token`) |
| `device_wia_pub`, `device_wia_priv` | `wi_wia_pubk`, `wi_wia_prvk` |
| `pin_salt`, `pin_derived_eph_*` | `wi_rwsca_pin_salt`, `wi_rwsca_pin_pubk` / `wi_rwsca_pin_prvk` |
| `wb_attestation_*_wa` | `wpb_wia_auth_pubk` / `wpb_wia_auth_prvk` (WPB) |
| `wb_attestation_*_ka` | `rwscd_wte_auth_pubk` / `rwscd_wte_auth_prvk` (Remote WSCA); the key attestation is the Wallet Trust Evidence `rwsca_wte` |
| `wb_dpop_pub`, `wb_dpop_priv` | `rwscd_rt_pubk`, `rwscd_rt_prvk` |
| `batch_kb_X_pub`, `batch_kb_X_priv` | `rwscd_pid_device_pubk`, `rwscd_pid_device_prvk` |
| `pp_pub`, `pp_priv` | `pp_pid_auth_pubk`, `pp_pid_auth_prvk` |
| `pp_access_pub`, `pp_access_priv` | `pp_access_cert_pubk`, `pp_access_cert_prvk` |
| `rp_pub`, `rp_priv` | `rp_access_cert_pubk`, `rp_access_cert_prvk` |
| `rp_eph_pub`, `rp_eph_priv` | `rp_response_enc_pubk`, `rp_response_enc_prvk` |
| Seed Credential, refresh token | `pp_seed_credential`, `pp_refresh_token` |
| PIN session token, wrapped key | `rwsca_pin_session_token`, `rwsca_bound_wrapped_key` |

The private keys generated by the Remote WSCA never leave its HSM in plain
text. The Wallet Instance receives them only as wrapped keys, which are bound to
its account at the Remote WSCA and which only the HSM can use.

!!! info "Note (not normative for Wallet implementations)"
    The following sequence diagrams include, among other things, user interactions with the Wallet. These interactions are not normative; only the depicted data flows are normative.

#### Issuance of a Refresh Token used as a Seed Credential

##### Sequence Diagram

[-> Visual Example of the User Journey: PID Issuance](./figures/PID-issuance.png)

```plantuml
@startuml

'color for screen reference
!define GREEN #dfd
!define TLSGREEN #118888

'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 300

'Macro for colored [TLS] block
!function tls()
!return "<color #118888>[TLS]</color>"
!endfunction

'Align text on arrows to center
skinparam sequenceMessageAlign center

'padding between boxes
skinparam BoxPadding 100

'legend
skinparam legend {
  backgroundColor #GhostWhite
  entrySeparator #GhostWhite
}

autonumber "<b>(000)"

participant u [
                **PID Holder**
                ----
                ""Identity PIN: (//user_pin//)""
            ]
box "User's RO Wallet Backend" #F8F8F8
participant wpb [
                **Wallet Provider Backend (WPB)**
                ----
                ""Long-term Key: (//wb_attestation_pub_wa//, //wb_attestation_priv_wa//)""
            ]
participant rw [
                **Remote WSCA (RWSCA)**
                ----
                ""Long-term Key: (//wb_attestation_pub_ka//, //wb_attestation_priv_ka//)""
            ]
end box
box "User's device" #F8F8F8
participant w [
                **User's RO Wallet Instance**
                ----
                ""Device Key: (//device_pub//, //device_priv//)""
                ""WIA Key: (//device_wia_pub//, //device_wia_priv//)""
                ""PIN Salt: //pin_salt//""
            ]
participant ec [
                **eID Client**
                (component of the Wallet Instance)
            ]
end box
participant i [
                **PID Provider (DGEP)**
                ----
                ""Long-term Key: (//pp_pub//, //pp_priv//)""
                ""Access Certificate Key: (//pp_access_pub//, //pp_access_priv//)""
                ""Seed Credential encryption Key: (//pp_data//)""
            ]
participant e [
                **eID Server of the MoIA (ES)**
                ----
                ""access to RNEP""
            ]

u --> w : open wallet, unlock wallet
hnote over w GREEN: Screen: launch_wallet
u --> w : request issuance of PID
hnote over w GREEN: Screen: home_without_pid

w -> i : tls() HTTP GET <signed Credential Issuer metadata>
i -> w : tls() HTTP 200 <metadata signed with //pp_access_priv//, access certificate>
w -> w : verify the signature with //pp_access_pub// and the access certificate against the Access Certificate Authority List of Trusted Entities
hnote over w GREEN: Screen: pid_intro
hnote over w GREEN: Screen: consent_pid_data

group Wallet Instance Attestation
w -> wpb : tls() HTTP POST <WIA request(//device_wia_pub//, MDVM token, PoP of //device_priv// and //device_wia_priv//)>
wpb -> wpb : verify MDVM token and PoPs, check the status of the Wallet Instance
note right: the attestation is refused if the device is known to be insecure or the Wallet Instance is revoked
wpb -> wpb : issue Wallet Instance Attestation bound to //device_wia_pub//, signed with //wb_attestation_priv_wa//
wpb -> w : tls() HTTP 200 <Wallet Instance Attestation>
end

w -> i : tls() HTTP POST </challenge>
i -> w : tls() HTTP 200 <attestation_challenge>
w -> w : generate wallet attestation PoP with audience and attestation_challenge, signed with //device_wia_priv//

w -> i : tls() HTTP POST PAR (client_id, PKCE code_challenge, Wallet Attestation + PoP)
i -> i : verify wallet attestation & PoP \nagainst the trust anchor configured for the Wallet Solution
i -> w : tls() HTTP 201 request_uri

note right : Attestation guarantees with high certainty that Wallet is trustworthy and not manipulated

hnote over w GREEN: Screen: eid_can
hnote over w GREEN: Screen: eid_pin
u --> w : <CAN and CEI PIN (4-digit PIN of the authentication certificate)>

note over w, ec : the Wallet hands the request_uri, the CAN and the CEI PIN to the eID Client

group Verify the CEI by the eID Server of the MoIA (RO_PID_31)
ec -> i : tls() HTTP GET <OpenID4VCI Authorization Request(request_uri)>
i -> i : create eID transaction bound to //device_wia_pub// \nand sign transaction token
i -> ec : tls() HTTP 303 <transaction token (eID Server, transaction_id, finish_uri)>
ec -> e : tls() HTTP POST <open transaction (transaction token, Wallet Attestation + PoP)>
e -> e : verify transaction token, wallet attestation & PoP \ncheck the status of the Wallet Instance Attestation (status list of the WPB)
e -> ec : tls() HTTP 200 <card challenge>
hnote over w GREEN: Screen: eid_nfc_tap
ec -> ec : read the CEI over NFC (PACE with CAN, chip data, CEI PIN) \nand let the CEI sign the card challenge
ec -> e : tls() HTTP POST <verify (CEI certificate, CEI signature, encrypted chip data, Wallet Attestation + PoP)>
e -> e : verify CEI certificate and signature, chip data \nlook up the person in RNEP and compare \nrefuse a lost, stolen, cancelled, expired or superseded CEI
e -> i : tls() HTTP POST <eID result (person data of record in RNEP), signed by the eID Server, encrypted to the PID Provider>
i -> i : verify the eID result \ncreate the Seed Credential from the RNEP values, \nencrypted with //pp_data//
i -> e : tls() HTTP 200
e -> ec : tls() HTTP 200 <CEI verification finished>
end

note over w, ec : the eID Client returns the outcome and the finish_uri to the Wallet
hnote over w GREEN: Screen: eid_nfc_success

w -> i : tls() HTTP GET <finish_uri>
i -> i : only if the CEI verification succeeded: \ngenerate authorization code and dpop_nonce
i -> w : tls() HTTP 302 <OpenID4VCI Authorization Response(authorization code)>, DPoP-Nonce: dpop_nonce

group check pin and generate DPoP key
hnote over w GREEN: Screen: consent_add_pid
hnote over w GREEN: Screen: identity_pin_intro
hnote over w GREEN: Screen: identity_pin
u --> w : enter identity PIN
w -> rw : tls() HTTP POST <Start PIN Session (PoP of //device_priv// and //pin_derived_eph_priv//)>
rw -> rw : check device security, identity PIN retry counter and signatures
note right: see "Wallet proving possession of the PIN"
rw -> w : tls() HTTP 200 <PIN session token>
w -> rw : tls() HTTP POST <Create Key (dpop_nonce, PoP of //device_priv//)>
rw -> rw : generate (//wb_dpop_pub//, //wb_dpop_priv//) in the HSM \nand key attestation for //wb_dpop_pub// with dpop_nonce, \nsigned with //wb_attestation_priv_ka//
rw -> w : tls() HTTP 200 <//wb_dpop_pub//, wrapped key, key attestation>
end

group Remote HSM
w -> w : prepare DPoP-proof JWT for //wb_dpop_pub// incl. dpop_nonce and key attestation
w -> w : hash(DPoP-proof JWT)
w -> rw : tls() HTTP POST <Sign Data (hash of DPoP-proof JWT, wrapped key, PIN session token)>
rw -> rw : check PIN session token and binding of the wrapped key \nsign hash with //wb_dpop_priv//
rw -> w : tls() HTTP 200 <signature>
w -> w : assemble DPoP-proof JWT with signature
end

w -> i : tls() HTTP POST <Token Request(DPoP Header with proof JWT incl. //wb_dpop_pub// and key attestation, authorization code, PKCE code_verifier)>

i -> i : lookup authorization code\n verify PKCE challenge\n verify DPoP proof\n verify key attestation for DPoP proof
i -> i : create refresh token bound to //wb_dpop_pub// \ncontaining the Seed Credential, \nexpiring at the end of the administrative validity period of the logical PID
i -> i : generate and store dpop_nonce
i -> w : tls() HTTP 200 <Token Response(DPoP-bound access_token, DPoP-bound refresh_token, authorization_expires_in)>, DPoP-Nonce: dpop_nonce
note left: The access token and the refresh token are both bound to the same key.

w -> w : store refresh token, wrapped key of //wb_dpop_priv// and dpop_nonce
w -> w : continue with the Issuance of a Batch of PIDs
hnote over w GREEN: Screen: pid_loading
hnote over w GREEN: Screen: pid_success
hnote over w GREEN: Screen: home_pid

legend left
  <#GhostWhite,#GhostWhite>|        |= __Legend__ |
  |<GREEN>| Visual Example of the User Journey reference|
  |<TLSGREEN>| TLS (Transport Layer Security)|
endlegend

@enduml
```

##### Step-by-Step Description

| No  | Description |
| --- | ----------- |
| 001 | The user opens and unlocks the Wallet. |
| 002 | The user chooses to add the PID on the Home screen of the Wallet. A Wallet that already holds a Romanian PID does not offer this; the user first deletes the PID it holds (RO_PID_01). |
| 003 | The Wallet requests the signed Credential Issuer metadata from the PID Provider. |
| 004 | The PID Provider returns the metadata, signed with the key of its access certificate *pp_access_priv*, with the access certificate in the `x5c` header. |
| 005 | The Wallet verifies the signature with *pp_access_pub*, and the access certificate against the Access Certificate Authority List of Trusted Entities. It continues only if this confirms that the PID Provider is DGEP (RO_PID_34). From the metadata, the Wallet takes the display information and the batch size of the PID Provider. |
| 006 | The Wallet requests a fresh Wallet Instance Attestation from the Wallet Provider Backend (WPB) for *device_wia_pub*. The request carries the MDVM token and is signed with *device_priv* and *device_wia_priv*. A dedicated Wallet Instance Attestation is requested for each issuance. |
| 007 | The WPB verifies the MDVM token and the signatures, and checks the status of the Wallet Instance. It refuses the request if the device is known to be insecure or the Wallet Instance is revoked. |
| 008 | The WPB issues a short-lived Wallet Instance Attestation bound to *device_wia_pub*, signed with *wb_attestation_priv_wa*. |
| 009 | The WPB returns the Wallet Instance Attestation to the Wallet. |
| 010 | The Wallet requests a challenge for the proof of possession of the Wallet Instance Attestation from the PID Provider. |
| 011 | The PID Provider returns a fresh `attestation_challenge`. |
| 012 | The Wallet generates the Wallet Attestation PoP containing the audience and the `attestation_challenge`, signed with *device_wia_priv*. |
| 013 | The Wallet sends the Pushed Authorization Request to the PID Provider, containing the Wallet Provider's client_id, a PKCE code_challenge (method `S256`) and the Wallet Instance Attestation and its proof of possession (`attest_jwt_client_auth`). |
| 014 | The PID Provider verifies the Wallet Instance Attestation and its proof of possession against the trust anchor that it has configured for the Wallet Solution, and refuses the request if no trust anchor is configured or the verification fails (RO_PID_31, RO_PID_33). |
| 015 | The PID Provider returns a `request_uri` that is bound to the Pushed Authorization Request. |
| 016 | The Wallet informs the user about the CEI verification; the user enters the CAN printed on the CEI and the 4-digit PIN associated with the authentication certificate stored on the CEI (CEI PIN). The Wallet hands the PAR `request_uri`, the CAN and the CEI PIN to its eID Client. |
| 017 | The eID Client sends the Authorization Request, containing the PAR `request_uri`. |
| 018 | The PID Provider creates an eID transaction that is bound to *device_wia_pub* and signs a transaction token for it. |
| 019 | The PID Provider responds with a redirect carrying the transaction token, which names the eID Server, the transaction and the `finish_uri` of the PID Provider. The eID Client does not follow the redirect. |
| 020 | The eID Client opens the transaction at the eID Server of the MoIA with the transaction token, the Wallet Instance Attestation and a proof of possession of *device_wia_priv*. |
| 021 | The eID Server verifies the transaction token, the Wallet Instance Attestation and the proof of possession, and checks the status of the Wallet Instance Attestation with the status list of the WPB. |
| 022 | The eID Server returns a card challenge, which is bound to the transaction. |
| 023 | The user holds the CEI against the device. The eID Client reads the CEI over NFC: it establishes a PACE channel with the CAN, reads the chip data, verifies the CEI PIN and lets the CEI sign the card challenge with its authentication key. |
| 024 | The eID Client sends the CEI certificate, the CEI signature and the chip data, encrypted to the eID Server, together with the Wallet Instance Attestation and a new proof of possession. |
| 025 | The eID Server validates the CEI certificate, including its revocation status, verifies the CEI signature over the card challenge and the chip data, and looks the person up in RNEP. It compares the chip data with RNEP and refuses a CEI that is lost, stolen, cancelled, expired or superseded. |
| 026 | The eID Server sends the result to the PID Provider over a mutually authenticated TLS channel. The result carries the person data of record in RNEP; it is signed by the eID Server and encrypted to the PID Provider. |
| 027 | The PID Provider verifies the result and that it belongs to the transaction and to *device_wia_pub*. It creates the Seed Credential from the PID attribute values of record in RNEP (RO_PID_04, RO_PID_43), signed by the PID Provider and encrypted with *pp_data*. |
| 028 | The PID Provider confirms the receipt of the result to the eID Server. |
| 029 | The eID Server informs the eID Client that the CEI verification is finished, and the eID Client returns the outcome and the `finish_uri` to the Wallet. The result reaches the PID Provider only from the eID Server; the Wallet does not carry it. |
| 030 | The Wallet calls the `finish_uri` taken from the transaction token. |
| 031 | Only if the CEI verification of this authorization session succeeded, the PID Provider generates the authorization code and a `dpop_nonce` (RO_PID_31). |
| 032 | The PID Provider responds to the Wallet with an Authorization Response containing the authorization code, and with the `dpop_nonce` in the DPoP-Nonce header. If the verification failed, the response carries an error instead of the authorization code. |
| 033 | The user gives consent to the issuance and enters the identity PIN. In the first issuance, the user sets the identity PIN at this point. |
| 034 | The Wallet proves possession of the identity PIN and of *device_priv* towards the Remote WSCA (RWSCA). See "Wallet proving possession of the PIN" module for a detailed description of the steps. |
| 035 | Part of the above-mentioned module. |
| 036 | Part of the above-mentioned module. The Remote WSCA returns a short-lived PIN session token. |
| 037 | The Wallet requests the Remote WSCA to create the key for the refresh token, providing the `dpop_nonce`. The request is signed with *device_priv*. |
| 038 | The Remote WSCA generates (*wb_dpop_pub*, *wb_dpop_priv*) in its HSM and creates a key attestation for exactly this key, containing the `dpop_nonce` and signed with *wb_attestation_priv_ka*. |
| 039 | The Remote WSCA returns *wb_dpop_pub*, the wrapped key of *wb_dpop_priv* and the key attestation to the Wallet. |
| 040 | The Wallet prepares the DPoP-proof JWT for *wb_dpop_pub*, including the `dpop_nonce`, `iat` and the key attestation in the `key_attestation` claim. |
| 041 | The Wallet hashes the DPoP proof. |
| 042 | The Wallet sends a Sign Data request to the Remote WSCA containing the hash, the wrapped key and the PIN session token. |
| 043 | The Remote WSCA checks the PIN session token and that the wrapped key belongs to the account of the Wallet Instance, and signs the hash with *wb_dpop_priv* in the HSM. |
| 044 | The Remote WSCA returns the signature to the Wallet. |
| 045 | The Wallet assembles the DPoP-proof JWT using the signature received in the previous step. |
| 046 | The Wallet sends a Token Request to the PID Provider containing a DPoP Header with the DPoP-proof JWT incl. *wb_dpop_pub* and its key attestation, the authorization code from the Authorization Response and the PKCE code_verifier matching the code_challenge from the Pushed Authorization Request. |
| 047 | The PID Provider matches the code, verifies the PKCE `code_verifier` to the previously received `code_challenge` and verifies the DPoP proof. It verifies the key attestation: it must attest exactly one key, the key of the DPoP proof, with key storage and user authentication resistant to attackers with high attack potential (`iso_18045_high`), and validate against the trust anchor configured for the Wallet Solution (RO_PID_33). |
| 048 | The PID Provider generates a refresh token bound to *wb_dpop_pub*, signed by the PID Provider and containing the encrypted Seed Credential. The refresh token represents the logical PID; its expiry is the end of the administrative validity period of the logical PID (RO_PID_13). |
| 049 | The PID Provider generates and stores a fresh `dpop_nonce`. |
| 050 | The PID Provider sends the Token Response to the Wallet, containing the DPoP-bound access token and refresh token (both bound to *wb_dpop_pub*), the lifetime of the refresh token in `authorization_expires_in` and the fresh `dpop_nonce` in the DPoP-Nonce header. |
| 051 | The Wallet stores the refresh token, the wrapped key of *wb_dpop_priv* and the `dpop_nonce`. |
| 052 | The Wallet continues directly with the Issuance of a Batch of PIDs, using the access token. The user does not authenticate again, whatever the size of the batch (RO_PID_39). |

#### Issuance of a Batch of PIDs

##### Sequence Diagram

```plantuml
@startuml

'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 300


'Macro for colored [TLS] block
!function tls()
!return "<color #118888>[TLS]</color>"
!endfunction

'Align text on arrows to center
skinparam sequenceMessageAlign center

'padding between boxes
skinparam BoxPadding 100

autonumber "<b>(000)"

participant u [
                **PID Holder**
                ----
                ""Identity PIN: (//user_pin//)""
            ]
box "User's RO Wallet Backend" #F8F8F8
participant wpb [
                **Wallet Provider Backend (WPB)**
                ----
                ""Long-term Key: (//wb_attestation_pub_wa//, //wb_attestation_priv_wa//)""
            ]
participant rw [
                **Remote WSCA (RWSCA)**
                ----
                ""Long-term Key: (//wb_attestation_pub_ka//, //wb_attestation_priv_ka//)""
            ]
end box
participant w [
                **User's RO Wallet Instance**
                ----
                ""Device Key: (//device_pub//, //device_priv//)""
                ""WIA Key: (//device_wia_pub//, //device_wia_priv//)""
                ""PIN Salt: //pin_salt//""
            ]
participant i [
                **PID Provider (DGEP)**
                ----
                ""Long-term Key: (//pp_pub//, //pp_priv//)""
                ""Seed Credential encryption Key: (//pp_data//)""
            ]

alt #lightyellow First batch, directly after the Issuance of a Refresh Token
w -> w : use the access_token, the dpop_nonce and the PIN session token of the Issuance of a Refresh Token
else #lightblue Replenishment of the batch
w -> w : start the replenishment automatically in the course of a PID presentation, \nreusing its PIN session token

group Wallet Instance Attestation
w <-> wpb : tls() obtain a fresh Wallet Instance Attestation \n(see Issuance of a Refresh Token)
end

group Remote HSM
w -> w : prepare wallet attestation PoP (//device_wia_priv//) \nand DPoP-proof JWT for //wb_dpop_pub// without nonce
w <-> rw : tls() Sign Data: sign hash of DPoP-proof JWT with //wb_dpop_priv//
end

w -> i : tls() HTTP POST <Token Request(Wallet Attestation + PoP, DPoP-proof JWT, grant_type=refresh_token, DPoP-bound refresh_token)>
i -> w : tls() HTTP 400 <Bad Request (error: "use_dpop_nonce")>, DPoP-Nonce: dpop_nonce, OAuth-Client-Attestation-Challenge: attestation_challenge

group Remote HSM
w -> w : prepare wallet attestation PoP with attestation_challenge \nand DPoP-proof JWT for //wb_dpop_pub// incl. dpop_nonce
w <-> rw : tls() Sign Data: sign hash of DPoP-proof JWT with //wb_dpop_priv//
end

w -> i : tls() HTTP POST <Token Request(Wallet Attestation + PoP, DPoP-proof JWT, grant_type=refresh_token, DPoP-bound refresh_token)>
note left: wallet attestation Header includes Wallet attestation and PoP. DPoP Header includes DPoP proof JWT.
i -> i : verify wallet attestation & PoP \nagainst the trust anchor configured for the Wallet Solution
i -> i : verify the validity of the refresh token (incl. DPoP-binding to //wb_dpop_pub//) \nand that the logical PID has not been revoked
i -> i : decrypt the Seed Credential with //pp_data// and store the PID attribute values in the session
i -> i : generate and store dpop_nonce
i -> w : tls() HTTP 200 <Token Response(DPoP-bound access_token)>, DPoP-Nonce: dpop_nonce
end

loop for each format: ISO/IEC 18013-5 (mdoc), then SD-JWT VC (RO_PID_03)

w -> i : tls() HTTP POST <Nonce Request>
i -> w : tls() HTTP 200 <Nonce Response(c_nonce)>

group Remote HSM
w -> rw : tls() HTTP POST <Create Key (X keys, c_nonce, PoP of //device_priv//)>
rw -> rw : generate X key pairs (//batch_kb_X_pub//, //batch_kb_X_priv//) in the HSM \nand wrap the private keys
rw -> rw : create key attestation over the X public keys and c_nonce, \nsigned with //wb_attestation_priv_ka//
rw -> w : tls() HTTP 200 <X //batch_kb_X_pub//, X wrapped keys, key attestation>
end

group Remote HSM
w -> w : prepare DPoP-proof JWT for //wb_dpop_pub// incl. dpop_nonce and hash of the access_token
w <-> rw : tls() Sign Data: sign hash of DPoP-proof JWT with //wb_dpop_priv//
end

w -> i : tls() HTTP POST <Credential Request (DPoP Header with proof, DPoP-bound access_token, credential_configuration_id, proof type attestation with key attestation)>

i -> i : validate DPoP-bound access_token and DPoP proof \nverify key attestation (trust anchor, c_nonce, iso_18045_high)

alt #ddf ISO/IEC 18013-5 (mdoc)
  i -> i : create X mdocs with the PID attribute values and //batch_kb_X_pub//, signed by //pp_priv//, and matching IssuerSignedItems
else #dfd SD-JWT VC
  i -> i : create X SD-JWT VCs with the PID attribute values and //batch_kb_X_pub//, signed by //pp_priv//, and matching Disclosures
end
note left: same attribute values and technical validity period for all X Credentials, unique salts and keys

i -> w : tls() HTTP 200 <Credential Response(X Credentials)>, DPoP-Nonce: dpop_nonce

w -> w : verify that the X Credentials carry equal attribute values and the same validity period
w -> w : store each Credential with the wrapped key of its //batch_kb_X_priv// as tuple in BatchCredentialStore

end

w -> w : delete the previous batch and its wrapped keys
w -> w : store dpop_nonce

@enduml
```

##### Step-by-Step Description

| No | Description |
| --- | ----------- |
| 001 | **(First batch)** The Wallet continues with the access token, the `dpop_nonce` and the PIN session token of the Issuance of a Refresh Token used as a Seed Credential. Steps 002 - 015 do not occur. |
| 002 | **(Replenishment)** The Wallet requests a new batch with the refresh token when the technical PIDs it holds are used up, expire soon or were revoked while the logical PID remains valid. Replenishment requires no action by the user (RO_PID_42); the Wallet performs it in the course of a PID presentation and reuses the PIN session token of that presentation. |
| 003 | **(Replenishment)** The Wallet obtains a fresh Wallet Instance Attestation from the Wallet Provider Backend (WPB), as in steps 006 - 009 of the Issuance of a Refresh Token. |
| 004 | **(Replenishment)** The Wallet prepares the Wallet Attestation PoP, signed with *device_wia_priv*, and a DPoP-proof JWT for *wb_dpop_pub* without a nonce. |
| 005 | **(Replenishment)** The Remote WSCA (RWSCA) signs the hash of the DPoP-proof JWT with *wb_dpop_priv* (Sign Data with the wrapped key and the PIN session token, see steps 041 - 045 of the Issuance of a Refresh Token). |
| 006 | **(Replenishment)** The Wallet sends a Token Request with the grant_type `refresh_token`, the DPoP-bound refresh token, the DPoP-proof JWT, and the Wallet Instance Attestation and its PoP. |
| 007 | **(Replenishment)** As the DPoP proof contains no nonce yet, the PID Provider responds with the error `use_dpop_nonce`, a fresh `dpop_nonce` in the DPoP-Nonce header and a fresh `attestation_challenge` in the OAuth-Client-Attestation-Challenge header. |
| 008 | **(Replenishment)** The Wallet prepares a new Wallet Attestation PoP with the `attestation_challenge` and a new DPoP-proof JWT with the `dpop_nonce`. |
| 009 | **(Replenishment)** The Remote WSCA signs the hash of the DPoP-proof JWT with *wb_dpop_priv*. |
| 010 | **(Replenishment)** The Wallet sends the Token Request again. |
| 011 | **(Replenishment)** The PID Provider verifies the Wallet Instance Attestation and its proof of possession against the trust anchor configured for the Wallet Solution, as in every Token Request that uses a refresh token (RO_PID_33). |
| 012 | **(Replenishment)** The PID Provider verifies the signature and the expiry of the refresh token and that the DPoP proof is signed with *wb_dpop_priv*, the key the refresh token is bound to. This ensures that the batch is issued to the same Wallet Unit as the logical PID (RO_PID_45). The PID Provider also verifies that the logical PID has not been revoked. After the end of the administrative validity period, the refresh token has expired and the user has to enrol again with the CEI. |
| 013 | **(Replenishment)** The PID Provider decrypts the Seed Credential with *pp_data* and stores the PID attribute values in the session. The values are those established at the enrolment; a later change in RNEP does not alter them (RO_PID_43). |
| 014 | **(Replenishment)** The PID Provider generates and stores a fresh `dpop_nonce`. |
| 015 | **(Replenishment)** The PID Provider returns a Token Response containing the DPoP-bound access token, and the `dpop_nonce` in the DPoP-Nonce header. The refresh token is not rotated. |
| 016 | **Steps 016 - 030 are performed once for each format**, first ISO/IEC 18013-5 (mdoc) and then SD-JWT VC, so that the Wallet receives a batch in each format under the same authorization (RO_PID_03). The Wallet sends a Nonce Request to the Nonce Endpoint of the PID Provider. |
| 017 | The PID Provider returns a fresh `c_nonce`. |
| 018 | The Wallet requests the Remote WSCA to create one key for each technical PID of the batch, and no more than the batch size that the PID Provider publishes in its metadata (RO_PID_39, RO_PID_44), providing the `c_nonce`. The request is signed with *device_priv*. |
| 019 | The Remote WSCA generates the key pairs (*batch_kb_X_pub*, *batch_kb_X_priv*) in its HSM and wraps the private keys, so that they never leave the HSM in plain text (RO_PID_36). |
| 020 | The Remote WSCA creates a key attestation over the X public keys and the `c_nonce`, signed with *wb_attestation_priv_ka*. |
| 021 | The Remote WSCA returns the X public keys, the X wrapped keys and the key attestation to the Wallet. |
| 022 | The Wallet prepares the DPoP-proof JWT for *wb_dpop_pub* including the `dpop_nonce`, `iat` and the hash of the access token. |
| 023 | The Remote WSCA signs the hash of the DPoP-proof JWT with *wb_dpop_priv*. |
| 024 | The Wallet sends a Credential Request to the PID Provider containing the DPoP proof JWT, the DPoP-bound access token, the identifier of the credential configuration (mdoc or SD-JWT VC) and the key attestation as proof of type `attestation`. |
| 025 | The PID Provider validates the DPoP-bound access token and the DPoP proof. It verifies the key attestation against the trust anchor configured for the Wallet Solution, checks that it contains the `c_nonce` and that it attests key storage and user authentication resistant to attackers with high attack potential (`iso_18045_high`) (RO_PID_33, RO_PID_36). |
| 026 | **(mdoc)** The PID Provider creates one mdoc for each attested key, containing the issuerAuth with the *batch_kb_X_pub* as deviceKey and hashes of the PID attribute values, the PID attribute values as IssuerSignedItems and the status management information, signed with *pp_priv*. |
| 027 | **(SD-JWT VC)** The PID Provider creates one SD-JWT VC for each attested key, containing the SD-JWT with the *batch_kb_X_pub* as confirmation claim and hashes of the PID attribute values, the PID attribute values as Disclosures and the status management information, signed with *pp_priv*. All technical PIDs of a batch carry the same attribute values and the same technical validity period of at most two months (RO_PID_38, RO_PID_39); salts and keys are unique for each technical PID (RO_PID_41). |
| 028 | The PID Provider sends the Credential Response containing the batch of technical PIDs, and a fresh `dpop_nonce` in the DPoP-Nonce header. |
| 029 | The Wallet verifies that the technical PIDs of the batch carry equal attribute values and the same technical validity period. |
| 030 | The Wallet stores each technical PID with the wrapped key of its *batch_kb_X_priv* as tuple in a BatchCredentialStore. |
| 031 | The Wallet deletes the remaining technical PIDs of the previous batch and their wrapped keys, so that all technical PIDs it holds carry the same data and expiry. If a replenishment fails, the Wallet keeps the PID it holds and retries later (RO_PID_45). |
| 032 | The Wallet stores the `dpop_nonce`. |

#### Credential Presentation

##### Sequence Diagram

[-> Visual Example of the User Journey: PID Presentation](./figures/PID-presentation.png)

```plantuml
@startuml

'color for screen reference
!define GREEN #dfd
!define TLSGREEN #118888

'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 300


'Macro for colored [TLS] block
!function tls()
!return "<color #118888>[TLS]</color>"
!endfunction

'Align text on arrows to center
skinparam sequenceMessageAlign center

'padding between boxes
skinparam BoxPadding 100

autonumber "<b>(000)"

participant u order 1[
                **PID Holder**
                ----
                ""Identity PIN: (//user_pin//)""
            ]
participant b order 2 [
   **Browser App**
   (same device)
]
participant v order 3[
                **Relying Party**
                ----
                ""Long-term Key: (//rp_pub//, //rp_priv//)""
]

participant w  order 4[
                **User's RO Wallet Instance**
                ----
                ""Device Key: (//device_pub//, //device_priv//)""
                ""PIN Salt: //pin_salt//""
            ]
participant rw  order 5[
                **Remote WSCA (RWSCA)**
                ----
                ""Long-term Key: (//wb_attestation_pub_ka//, //wb_attestation_priv_ka//)""
            ]

u --> b : browse to application
hnote over b #dfd: Screen: same_device_relying_party_start
b -> v : tls() HTTP GET <rp-website>

v -> v : generate ephemeral key pair (//rp_eph_pub//, //rp_eph_priv//)

v -> v : create OpenID4VP Authorization Request,\n sign with //rp_priv//,\n store under <request_uri>
note left: Authorization Request includes:\n- dcql_query\n- client_id\n- state\n- nonce\n- //rp_eph_pub// \n- response_uri\n- access and registration certificate

v -> v : generate new browser session <color:#909>sessionId</color> and bind the authorization request to it

v --> b : tls() HTTP 200 HTML containing wallet-link openid4vp://authorize?\nclient_id=..&request_uri=<request_uri>\nSet-Cookie: sid=<color:#909>sessionId</color>
u --> b : action to start flow/launch wallet
b -> w : launch with wallet-link openid4vp://
note right #fc7: Potential security risk: Wallet app may be spoofed by malicious app
hnote over w #dfd: Screen: launch_wallet

u --> w : unlock wallet

w -> v : tls() HTTP GET <request_uri>
note right #fc7: Potential privacy risk: RP learns existance of wallet app and potentially identifying information (e.g., headers)
v --> w : tls() HTTP 200 <JWT-Secured Authorization Request>

w -> w : validate Authorization Request JWT using //rp_pub// from the access certificate,\n validate access and registration certificate,\n check the dcql_query against the registered attributes

w -> w : match the dcql_query against the stored Credentials,\n check whether the batch is used up or expired
hnote over w #dfd: Screen: rp_request_intro

u <--> w : user consent to present PID to Relying Party for given purpose
hnote over w #dfd: Screen: consent_present_credential

group check pin
u <--> w : input identity PIN
hnote over w #dfd: Screen: identity_pin
w -> rw : tls() HTTP POST <Start PIN Session (PoP of //device_priv// and //pin_derived_eph_priv//)>
rw -> rw : check device security, identity PIN retry counter and signatures
rw -> w : tls() HTTP 200 <PIN session token>
end

opt batch used up or expired
w -> w : replenish the batch (see Issuance of a Batch of PIDs), reusing the PIN session token
end

w -> w: pick unused batch credential tuple (Credential, wrapped key of //batch_kb_X_priv//) from batch credential store

alt #ddf ISO/IEC 18013-5 (mdoc)
  w -> w : prepare mdoc presentation according to the dcql_query by removing unnecessary IssuerSignedItems
  w -> w : calculate SessionTranscript (OpenID4VP handover: client_id, nonce, //rp_eph_pub// thumbprint, response_uri) and generate deviceAuth payload and hash
else #dfd SD-JWT VC
  w -> w: prepare SD-JWT presentation according to the dcql_query by removing unnecessary Disclosures
  w -> w : generate KB-JWT payload (nonce, audience, iat, hash of SD-JWT and disclosures) and hash
end

group sign in remote HSM
w -> rw : tls() HTTP POST <Sign Data (hash of KB-JWT/deviceAuth, wrapped key, PIN session token, PoP of //device_priv//)>
rw -> rw: check PIN session token and binding of the wrapped key to the Wallet Instance
rw -> rw: sign hash of KB-JWT/deviceAuth with //batch_kb_X_priv//
rw -> w : tls() HTTP 200 <signed KB-JWT/deviceAuth hash>
end

alt #ddf ISO/IEC 18013-5 (mdoc)
  w -> w : assemble deviceAuth and build presentation with issuerSigned and deviceSigned(deviceAuth)
else #dfd SD-JWT VC
  w -> w : assemble KB-JWT and build presentation with SD-JWT, selected Disclosures and KB-JWT
end

w -> w : create vp_token
w -> w : add optionally other presentations according to the dcql_query
w -> w : encrypt the Authorization Response to //rp_eph_pub//
w -> w: delete used batch credential and its wrapped key
hnote over w #dfd: Screen: transferring_data

w -> v : tls() HTTP POST <Authorization Response(encrypted vp_token, state)>

v -> v : look up state in existing sessions\ncreate & store response_code for session

v --> w : tls() HTTP 200 <redirect_uri incl. response_code>

w -> b : launch browser with <redirect_uri with response_code>

b -> v : tls() HTTP GET <redirect_uri with response_code>\nCookie: sid=<color:#909>sessionId</color>

v -> v : look up session with <color:#909>sessionId</color> and match response_code
v -> v : decrypt the Authorization Response with //rp_eph_priv//

alt #ddf ISO/IEC 18013-5 (mdoc)
  v -> v : verify contents of <vp_token>:\n- verify mdoc issuerAuth PID with //pp_pub//\n- verify deviceAuth with //batch_kb_X_pub// from issuerAuth\n- calculate and validate correct SessionTranscript
else #dfd SD-JWT VC
  v -> v : verify contents of <vp_token>:\n- verify SD-JWT PID with //pp_pub//\n- verify KB-JWT with //batch_kb_X_pub// from SD-JWT\n- validate nonce and audience from KB-JWT
end
v -> v : check the status of the PID

v -> b : tls() HTTP 200 <HTML with continued UX flow>
hnote over b #dfd: Screen: same_device_relying_party_identified

opt remaining batch low or close to expiry
w -> w : replenish the batch (see Issuance of a Batch of PIDs), reusing the PIN session token
end

legend left
  <#GhostWhite,#GhostWhite>|        |= __Legend__ |
  |<GREEN>| Visual Example of the User Journey reference|
  |<TLSGREEN>| TLS (Transport Layer Security)|
endlegend

@enduml
```

##### Step-by-Step Description

Note: While certain assumptions about session management of the Relaying Party
are made here, the concrete implementation is considered out of scope for this
document. The usual security considerations for web session management apply.

| No | Description |
| --- | ----------- |
| 001 | The user browses to Relying Party (RP) website. |
| 002 | Browser app on the user's device opens the RP website. |
| 003 | RP generates an ephemeral key pair (`rp_eph_pub`, `rp_eph_priv`) for the encryption of the Authorization Response. |
| 004 | RP generates an OpenID4VP Authorization Request according to OpenID4VP 1.0 as profiled by HAIP (RO_PID_48) and stores it under a `request_uri` (e.g., `https://rp.example.com/oidc/request/1234`). The request is signed with the key of the RP's access certificate, which is included in the request together with its registration certificate. It contains the `dcql_query` naming the requested attributes, the RP's nonce and state, the ephemeral key for response encryption and the RP's response_uri endpoint for sending the Authorization Response over POST (response mode `direct_post.jwt`). |
| 005 | RP generates a new browser session and binds the generated Authorization Request to it. |
| 006 | RP returns a HTML page to the browser containing a link to the Wallet (e.g., `openid4vp://authorize?client_id=..&request_uri=https://rp.example.com/oidc/request/1234`) and a cookie with the browser sessionId is set. |
| 007 | The user clicks on the link. |
| 008 | The RP website navigates to the custom scheme link to launch the Wallet. |
| 009 | The user unlocks the Wallet. |
| 010 | The Wallet sends a GET request to the RP's Authorization Request endpoint (e.g., `https://rp.example.com/oidc/request/1234`). |
| 011 | The Wallet retrieves the Authorization Request from the RP website. |
| 012 | The Wallet validates the Authorization Request using the public key of the RP's access certificate, and validates the access certificate and the registration certificate. It rejects a request that asks for attributes beyond those registered for the RP. **Security:** This ensures that the Authorization Request was not tampered with; it does not ensure that the party that sent the Authorization Request is the RP. |
| 013 | The Wallet matches the `dcql_query` against the stored Credentials and checks whether the batch of technical PIDs is used up or expired. If it holds no unused technical PID and cannot obtain a new batch, it refuses the request (RO_PID_40). |
| 014 | The Wallet displays information about the identity of the Relying Party, the purpose and the requested attributes, and the user gives consent to present the PID. The user may deselect any requested attribute (RO_PID_47). If the `portrait` is requested, the Wallet warns the user that biometric data is requested and asks for explicit consent. |
| 015 | The user enters the identity PIN. |
| 016 | The Wallet proves possession of the identity PIN and of *device_priv* towards the Remote WSCA (RWSCA). See "Wallet proving possession of the PIN" module for a detailed description of the steps. No attribute is presented before the user has been authenticated (RO_PID_47). |
| 017 | Part of the above-mentioned module. |
| 018 | Part of the above-mentioned module. The Remote WSCA returns a short-lived PIN session token. |
| 019 | Optional: If the batch is used up or expired, the Wallet first obtains a new batch (see Issuance of a Batch of PIDs), reusing the PIN session token. |
| 020 | The Wallet picks an unused batch credential tuple (Credential incl. possible disclosures, wrapped key) in the requested format from the batch credential store. It never picks a technical PID it has already presented (RO_PID_39). |
| 021 | **(mdoc)** The Wallet prepares an mdoc presentation according to the `dcql_query` by removing the IssuerSignedItems of not disclosed attributes. |
| 022 | **(mdoc)** The Wallet calculates the SessionTranscript according to OpenID4VP from client_id, nonce, the JWK thumbprint of *rp_eph_pub* and response_uri, generates the DeviceAuthentication structure from SessionTranscript and the disclosed items for signing, and hashes it. |
| 023 | **(SD-JWT VC)** The Wallet generates an SD-JWT VC presentation according to the `dcql_query` by removing Disclosures of not disclosed attributes. |
| 024 | **(SD-JWT VC)** The Wallet creates the header and payload for the KB-JWT from audience, nonce, `iat` and the hash of issuer-signed JWT and Disclosures for signing, and hashes the payload. |
| 025 | The Wallet sends a Sign Data request to the Remote WSCA containing the hash of KB-JWT/deviceAuth, the wrapped key of the respective *batch_kb_X_priv* and the PIN session token, signed with *device_priv*. |
| 026 | The Remote WSCA checks the PIN session token and that the wrapped key belongs to the account of the Wallet Instance. |
| 027 | The Remote WSCA signs the hash of KB-JWT/deviceAuth with the respective *batch_kb_X_priv* in its HSM. |
| 028 | The Remote WSCA returns the signature to the Wallet. |
| 029 | **(mdoc)** The Wallet assembles the deviceAuth from header, payload and signature and builds the presentation from deviceAuth and issuerSigned. |
| 030 | **(SD-JWT VC)** The Wallet assembles the KB-JWT from header, payload and signature and builds the SD-JWT VC presentation from issuer-signed JWT, Disclosures and KB-JWT. |
| 031 | The Wallet creates a VP token containing the presentation under the identifier of the credential query. |
| 032 | Optional: The Wallet can add further presentations. |
| 033 | The Wallet encrypts the Authorization Response to the RP's public key *rp_eph_pub*. |
| 034 | The Wallet deletes the used batch credential tuple (credential, wrapped key). Each technical PID is presented only once (RO_PID_39). |
| 035 | The Wallet sends the encrypted VP token and the state to the RP. |
| 036 | The RP finds a session with the state and generates a response_code for this session. |
| 037 | The RP returns the redirect_uri with the response_code to the Wallet. |
| 038 | The Wallet launches the browser with the redirect_uri and response_code. |
| 039 | The browser sends the redirect_uri and response code to the RP, attaching the browser sessionId as a cookie. |
| 040 | The RP looks up whether there exists a session with the sessionId from the cookie and a matching response_code. |
| 041 | The RP decrypts the Authorization Response with *rp_eph_priv*. |
| 042 | **(mdoc)** The RP verifies the PID in the VP token with *pp_pub*, verifies the deviceAuth with the *batch\_kb\_X\_pub* in the issuerAuth, and verifies the SessionTranscript calculated from client_id, nonce, the JWK thumbprint of *rp_eph_pub* and response_uri. |
| 043 | **(SD-JWT VC)** The RP verifies the SD-JWT PID in the VP token with *pp_pub*, verifies the KB-JWT using the *batch\_kb\_X\_pub* in the SD-JWT, and verifies the nonce and audience in the KB-JWT. The RP takes *pp_pub* from the trust anchors of DGEP in the List of Trusted Entities of PID Providers (RO_PID_53). |
| 044 | The RP checks the status of the PID with the status list referenced in it. |
| 045 | The RP considers the user to be identified in the session context and continues the UX flow. |
| 046 | Optional: If the remaining batch is low or close to its expiry, the Wallet obtains a new batch (see Issuance of a Batch of PIDs), reusing the PIN session token, so that the user is not asked for the identity PIN again. |

#### Wallet proving possession of the PIN

##### Generation of a Proof of Knowledge of the Identity PIN

<!-- RO modification: Runtime Views -- PIN proof of the Remote WSCA (Start PIN Session) instead of the German PIN-derived JWT -->
The identity PIN is a 6-digit PIN that the user sets in the first PID issuance.
It is neither stored on the device nor sent to the Remote WSCA. Each time
the user enters it, the Wallet Instance derives the key pair
(`pin_derived_eph_pub`, `pin_derived_eph_priv`) from the identity PIN and
`pin_salt` with PBKDF2 (HMAC-SHA256), and deletes the identity PIN from memory.

To prove possession of the identity PIN, the Wallet Instance requests a one-time
challenge from the Remote WSCA and signs a request containing its account
identifier, the challenge and its MDVM token twice: with `device_priv`
(possession factor) and with `pin_derived_eph_priv` (knowledge factor). As the
identity PIN has only 10⁶ possible values, the signature of `pin_derived_eph_priv`
(and, when the identity PIN is set, `pin_derived_eph_pub`) is encrypted to the
Remote WSCA as a JWE, so that it cannot be used for an offline brute-force
attack. The Wallet Instance deletes `pin_derived_eph_priv` as soon as the
request is signed.

The Remote WSCA verifies the MDVM token and the signature of `device_priv`
first, then the signature of `pin_derived_eph_priv`, against the
`pin_derived_eph_pub` it keeps encrypted in its HSM for the account. It manages
the retry counter of the identity PIN and blocks the PIN after too many failed
attempts. If the proof succeeds, it returns a PIN session token: a short-lived
assertion, bound to the account of the Wallet Instance, that the identity PIN was
proved. The Remote WSCA only signs with a key of the account if the request
carries a valid PIN session token. The Wallet Instance deletes the PIN session
token when the transaction is completed.

Below is a non-normative example of the protected header of the JWE that
carries the signature of the PIN derived ephemeral key:

```json
{
  "typ": "rwsca-pin-signature+jwe",
  "alg": "ECDH-ES",
  "enc": "A256GCM",
  "kid": "rwsca-pin-enc-1",
  "epk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "bPP7f...gW_ao",
    "y": "38_Lg...VUCfW"
  }
}
```

Below is a non-normative example of the payload of a PIN session token:

```json
{
  "iss": "ro-wallet:rwsca:prod",
  "iat": 1791021600,
  "exp": 1791021900,
  "rwsca_account_id": "d25d00ab-552b-46fc-ae19-98f440f25064"
}
```
