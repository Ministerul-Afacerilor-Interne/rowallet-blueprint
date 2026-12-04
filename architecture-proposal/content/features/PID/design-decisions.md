---
format: md
---
<!-- RO modification: Design Decisions -->
# Ecosystem Architecture

## Person Identification Data (PID)

### Design Decisions

<!-- RO modification: duplicated introduction removed; scope sentence states what the section contains -->
The PID is an attestation of person identification data and an electronic
identity as defined in eIDAS. It can be used by a user to identify themselves at
a Relying Party. This section states the requirements that apply to the issuance
and remote presentation (incl. authentication) of the PID. The flows are
described in the [Runtime Views](runtime-views.md).

<!-- RO modification: Design Decisions -->
The following additional requirements apply to the PID solutions, as specified
in the [Romanian PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid):

- the PID and its complete lifecycle, including its issuance and presentation
  processes, shall fulfill the requirements defined for ==Level of Assurance High==
- the PIDs in the RO Wallet implementation and their use as an electronic
  identity shall be issued by DGEP on the basis of RNEP, with the User enrolled
  remotely using the chip of the Romanian eID (CEI)
- every PID shall be issued in both formats, ISO/IEC 18013-5 and SD-JWT VC; each
  format is issued as a separate batch under the same authorization
