# Risk Signals Module

## Abstract

This document defines an extensible framework for **risk signals** in PaSO: device, environment, and behavioral observations that a Wallet collects and carries to the Authorizing Party as part of a transaction. It specifies a signal envelope, a naming scheme, risk signal profiles as the unit by which signal sets are agreed and referenced, how collection is triggered, how signals are transported next to the presentation and bound to the holder binding proof by an integrity value, encrypted so that only the Authorizing Party can read them, and how the Authorizing Party verifies them. Signal types themselves are defined by [PaSO Risk Signal Registry]. Risk signals are Wallet self-asserted and factual; PaSO standardises their structure and carriage but never mandates a risk decision.

## 1 Introduction

### 1.1 Overview

Fraud detection benefits from device and behavioral context — where a device is, whether the user is on a call, whether the device is being physically handled. [PaSO Core] defines the holder binding proof but carries no such signals. This module adds an extensible risk-signal framework. The signals travel next to the presentation, bound to the holder binding proof by an integrity value, so no additional signing infrastructure is required, and the Authorizing Party can delete the signals after its risk assessment while the proof stays verifiable.

Risk signals are **self-asserted** by the Wallet: they are covered by the Wallet's key-binding signature through their integrity value and carry no independent attestation. The Authorizing Party trusts them as much as it trusts the Wallet instance. Signals are **factual**: the Wallet reports observable values, and the Authorizing Party alone decides what they mean.

### 1.2 Scope

This module defines the risk-signal framework, risk signal profiles, the collection trigger, transport alongside the holder binding proof, and verification. It does not define signal types; those are defined by [PaSO Risk Signal Registry] and by other published catalogues. It does not define any specific profile; PaSO publishes one, the [PaSO Default Risk Signal Profile]. It does not define the Authorizing Party's risk decisioning logic, hardware or platform attestation of signals, or per-transaction user consent. User consent for signal collection is governed by the credential's terms and conditions at issuance and is out of scope for PaSO.

### 1.3 Requirements Notation

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC2119] and [RFC8174] when, and only when, they are written in all capital letters.

## 2 Risk Signal Framework

### 2.1 Type Identifiers

Each risk signal type is identified by a URN following this structure:

```
urn:paso:risk:<domain>:<suffix>:<version>
```

Where:

- `<domain>` is an organisation identifier in reverse domain notation (e.g., `com.example`), or `global` for signal types defined by PaSO itself,
- `<suffix>` is one or more colon-separated segments identifying the signal (e.g., `geolocation`),
- `<version>` is a version number (e.g., `1`).

The Wallet identifies risk-signal types by the `urn:paso:risk:` prefix. The semantic structure of a signal type **SHALL** be immutable once published; changes **SHALL** require a new version of the type identifier.

### 2.2 Signal Envelope

Every risk signal is a JSON object with the following members:

| Member         | Required    | Description                                                                                                                            |
|----------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `type`         | yes         | The signal type URN (Section 2.1).                                                                                                    |
| `collected_at` | yes         | An [ISO8601] UTC timestamp indicating when the Wallet measured the signal.                                                            |
| `status`       | yes         | One of `ok`, `unsupported`, `unavailable`, or `denied` (Section 2.3).                                                                 |
| `value`        | conditional | The signal value. **REQUIRED** when `status` is `ok`; **MUST** be absent otherwise. Its structure is defined per signal type.        |

Overall binding of the signals to the transaction is provided by the `risk_signals_integrity` claim of the holder binding proof (Section 5); `collected_at` exists so the Authorizing Party can additionally assess per-signal freshness (Section 4.3, Section 6).

### 2.3 Status

The `status` member reports whether the Wallet could measure the signal:

- `ok`: the signal was measured; `value` is present.
- `unsupported`: the device or its operating system cannot provide the signal at all, because the hardware is absent (for example, no telephony or no location hardware), because the platform offers no interface for it in this operating system version, or because not every required member of the signal's `value` can be obtained on this device. The status is a property of the device and its operating system version, independent of the transaction and of any permission; `value` is absent.
- `unavailable`: the device can provide the signal, but no measurement was obtained for this transaction, for example because there was no location fix, a sensor or the platform failed transiently, or the measurement aged out (Section 4.3); `value` is absent.
- `denied`: the signal could not be measured because the user refused a required permission or switched the capability off for all applications, for example by disabling location services; `value` is absent.

The Wallet **SHALL NOT** report `unsupported` because of its own configuration, such as a permission it does not declare, and **SHALL NOT** report any status for a signal type it does not implement (Section 4.2). Signal types may restrict the statuses they allow ([PaSO Risk Signal Registry] Section 2).

A required signal (Section 4.1) **SHALL NOT** be silently omitted: if it cannot be measured, the Wallet **SHALL** include its envelope with `status` set to `unsupported`, `unavailable` or `denied`. This lets the Authorizing Party apply its own policy to missing measurements.

## 3 Risk Signal Profiles

### 3.1 Purpose

A **risk signal profile** bundles risk signal types into a single referencable set, each with a requirement flag and an optional freshness bound. Profiles are the only source of the signals a Wallet collects (Section 4.1). An ecosystem states its risk-signal expectations once in a profile, Attestation Providers and Transaction Data Type Rulebooks reference it, and Wallets implement it as a whole (Section 4.2).

A profile is a governance document, not part of this specification. This section defines what a profile contains and how it is identified; any organisation **MAY** publish one. PaSO publishes exactly one, the [PaSO Default Risk Signal Profile].

No profile applies by default. A profile takes effect for a transaction data type only where it is referenced, as defined in Section 4.1.

### 3.2 Profile Identifiers

Each risk signal profile is identified by a URN following this structure:

```text
urn:paso:risk-profile:<domain>:<suffix>:<version>
```

Where:

- `<domain>` is an organisation identifier in reverse domain notation (e.g., `com.example`), or `global` for profiles published by PaSO itself,
- `<suffix>` is one or more colon-separated segments identifying the profile (e.g., `default`),
- `<version>` is a version number (e.g., `1`).

The `urn:paso:risk-profile:` prefix is distinct from the `urn:paso:risk:` prefix by which the Wallet identifies signal types (Section 2.1). A profile identifier **SHALL NOT** appear where a signal type URN is expected, and a signal type URN **SHALL NOT** appear where a profile identifier is expected.

The set of signals a profile declares, together with their `required` and `max_age` constraints, constitutes its **semantic structure**. The semantic structure **SHALL** be immutable once published; changes **SHALL** require a new version of the profile identifier.

### 3.3 Profile Contents

A risk signal profile **SHALL** define:

| Member        | Required            | Description                                                                                                    |
|---------------|---------------------|----------------------------------------------------------------------------------------------------------------|
| `profile`     | yes                 | The profile URN (Section 3.2).                                                                                 |
| `description` | no                  | A human-readable statement of the profile's purpose.                                                           |
| `signals`     | yes                 | An array of profile entries per Section 3.4. **SHALL** contain at least one entry.                             |

A profile **SHALL** publish its contents in a form an implementer can transcribe without ambiguity; a table of `type`, `required`, and `max_age` is sufficient.

### 3.4 Profile Entries

Each entry in a profile's `signals` array declares one signal type and its constraints:

| Member     | Required | Description                                                                                                                                                                 |
|------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`     | yes      | A signal type URN (Section 2.1). A profile **SHALL** reference only signal types whose definition is published, whether in [PaSO Risk Signal Registry] or another catalogue. |
| `required` | yes      | Boolean. When `true`, the Wallet **SHALL** include an envelope for this signal, reporting its `status` even where the value cannot be measured (Section 4.2).                 |
| `max_age`  | no       | Integer seconds. The maximum acceptable age of this signal's `collected_at`, applied by the Wallet per Section 4.3 and by the Authorizing Party per Section 6.                |

A profile **SHALL NOT** declare more than one entry for the same signal type.

## 4 Collection

### 4.1 Signal Set Resolution

The Wallet **SHALL** resolve the **effective signal set** for the matched transaction data type as follows:

1. **Collect referenced profiles.** Gather every risk signal profile referenced by any of the following sources:
   - the `risk_signal_profiles` member declared for the transaction data type in its `transaction_data_types` entry of the signed credential metadata ([PaSO Proof Metadata] Section 3);
   - the profiles referenced for the transaction data type by its Transaction Data Type Rulebook ([PaSO Core] Section 5), where the Wallet implements that rulebook ([PaSO Core] Section 5.5); and
   - where the `transaction_data` entry carries ad-hoc metadata valid per [PaSO Proof Metadata] Section 5.3, the `adhoc_risk_signal_profiles` member of the `credential_metadata` object of the signed credential metadata JWT against which that ad-hoc metadata was verified. Its value is an array of profile identifiers that applies to every transaction data type the credential supports only through ad-hoc metadata.

2. **Union the profile entries.** The effective signal set is the union of the `signals` entries of every referenced profile. Where the same signal type appears in more than one referenced profile, `required` is the logical OR of its values and `max_age` is the minimum of the values present. The strictest constraint wins in every case.

A signal in the effective set whose resolved `required` is `true` is a **required signal**. One whose resolved `required` is `false` is an **optional signal**. Where no source references a profile, the effective signal set is empty.

The effective signal set is determined by the referenced profiles alone. Neither the signed credential metadata, nor a Transaction Data Type Rulebook, nor ad-hoc metadata can add a signal type to it or change the `required` or `max_age` of an entry; a different signal set requires a different profile, or a new version of a profile (Section 3.2). This module defines no other member that configures risk signals. Any such member, for example a `risk_signals` array in a `transaction_data_types` entry or risk signal members in ad-hoc metadata, is an unrecognised parameter and is ignored ([PaSO Proof Metadata] Section 3).

A Wallet that does not implement the rulebook relies on the signed credential metadata, which the Attestation Provider keeps consistent with the rulebook per [PaSO Core] Section 5.5. When resolving the effective signal set for verification (Section 6), the Authorizing Party **SHALL** include the profiles that the rulebook references, regardless of what the Wallet implements.

For an entry with ad-hoc metadata, the risk signals encryption key is obtained from the signed credential metadata per Section 7.3.

### 4.2 Wallet Processing

When the effective signal set (Section 4.1) contains one or more required signals, the Wallet **SHALL** populate the risk signals container (Section 5) with an envelope for every required signal, each carrying its `status`. The Wallet **MAY** additionally include envelopes for optional signals when they are available. When the effective signal set contains no required signal, the Wallet **MAY** omit the container and the `risk_signals_integrity` claim entirely.

A Wallet **implements** a risk signal profile when it has the profile's contents built in and implements every signal type the profile declares, required or optional. Where a profile referenced per Section 4.1 is one the Wallet does not implement, the `transaction_data` entry is not compatible with the credential ([PaSO Core] Section 7.5). The statuses of Section 2.3 describe the device and the transaction, not the Wallet's implementation: the Wallet **SHALL NOT** report a status for a signal type it does not implement. Which profiles a Wallet implements is a matter for its certification and for the governance of the ecosystem in which it is used.

### 4.3 Freshness

Where the effective signal set resolves a `max_age` for a signal, the Wallet **SHALL** ensure that, at the moment it produces the holder binding proof signature, that signal's `collected_at` is no older than `max_age`. A measurement that has aged out **SHALL** either be re-taken or have its envelope carried with `status` `unavailable`.

The Authorizing Party applies the same bound against its own reference instant, as defined in Section 6. Two instants are named deliberately: the Wallet cannot know when the Authorizing Party will verify, and the Authorizing Party cannot re-measure.

## 5 Transport

The Wallet **SHALL** carry risk signals in a **risk signals container** transmitted next to the presentation, and **SHALL** bind the container to the holder binding proof by an integrity value:

- **`risk_signals`**: an Authorization Response parameter per [OID4VP] Section 8.1, placed next to `vp_token`, whose value is the risk signals container: the encrypted structure of Section 7.5, which encrypts the array of signal envelopes (Section 2.2) serialised as defined for the credential format in Sections 5.1 and 5.2. Where the response is encrypted ([OID4VP] Section 8.3), it is a top-level member of the encrypted payload, like `vp_token`. Over the Digital Credentials API, it is a member of the `data` object ([OID4VP] Appendix A.4).
- **`risk_signals_integrity`**: an SCA response claim defined by [PaSO Core] Section 6.1, whose value is the [W3C.SRI] integrity value of the risk signals container, computed over the `risk_signals` parameter value exactly as transmitted. No decoding is performed before hashing.

The parameter and the claim are **REQUIRED** when the matched transaction data type has one or more required risk signals. The Wallet **MAY** include them when it reports only optional signals. Either both are present or neither is. A response carries at most one container, because it carries exactly one PaSO presentation ([PaSO Core] Section 7.4.1).

The Wallet **SHALL** build the envelope array, serialise it per Section 5.1 or 5.2, encrypt it per Section 7, compute `risk_signals_integrity` over the resulting container, and only then produce the holder binding proof signature.

Because `risk_signals_integrity` is part of the holder binding proof, it is covered by the same signature and dynamic-linking guarantee as the other SCA response claims, and through it so is the container. The container itself is not part of the presentation, so it can be deleted without affecting the verifiability of the presentation (Section 6.2).

### 5.1 SD-JWT-VC Profile

For PaSO Credentials in [SD-JWT-VC] format, the plaintext encrypted into the risk signals container **SHALL** be the UTF-8 JSON serialisation of the array of envelopes, and `risk_signals_integrity` **SHALL** be included as a top-level claim in the Key Binding JWT payload, alongside the other SCA response claims.

### 5.2 mdoc Profile

For PaSO Credentials in [mdoc] format, the plaintext encrypted into the risk signals container **SHALL** be the CBOR encoding of the array of envelope maps, and `risk_signals_integrity` **SHALL** be included as a device-signed data element under the namespace `urn:paso:sca:1`.

| Data element             | CBOR type |
|--------------------------|-----------|
| `risk_signals_integrity` | tstr      |

In the plaintext, each envelope is encoded as a CBOR map in which `type`, `collected_at`, and `status` are `tstr`.

The encoding of `value` follows its shape, as defined for that signal type by [PaSO Risk Signal Registry] or another catalogue:

| `value` shape    | CBOR encoding                                                                                                                          |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Object           | A CBOR map. String members are `tstr`; numeric members are CBOR floats; nested objects are CBOR maps, applying this table recursively.  |
| String           | `tstr`                                                                                                                                 |
| Array of strings | An array of `tstr`                                                                                                                     |
| Number           | A CBOR float                                                                                                                           |

## 6 Verification

The Authorizing Party **SHALL** perform the following checks on receipt of the proof package, in addition to those in [PaSO Proof Verify], after the SCA response claims verification. Check 1 applies to the container as received. The Authorizing Party then decrypts the container per Section 6.1, and checks 2 to 4 apply to the decrypted array.

1. **Container integrity.** If the holder binding proof carries `risk_signals_integrity`, verify that a `risk_signals` value was received and that its [W3C.SRI] integrity value, computed over the value exactly as received, equals `risk_signals_integrity`. If the value is missing or does not match, or if a `risk_signals` value was received without the claim, the Authorizing Party **SHALL** reject the transaction. The following checks apply to the array decrypted from the container (Section 6.1).

2. **Presence of required signals.** Resolve the effective signal set for the matched transaction data type per Section 4.1. For every required signal, verify that an envelope with the matching `type` is present in the decrypted array, with any `status`. If a required signal's envelope is missing, the Authorizing Party **SHALL** reject the transaction. The absence of a signal that did not resolve as required **SHALL NOT** be treated as a failure.

3. **Envelope well-formedness.** For each envelope, verify that `type` has the `urn:paso:risk:` prefix, `collected_at` is a valid [ISO8601] timestamp, `status` is one of `ok`, `unsupported`, `unavailable`, or `denied`, and `value` is present if and only if `status` is `ok`. When `value` is present, verify it conforms to the schema for the signal type. If any envelope is malformed, the Authorizing Party **SHALL** reject the transaction.

4. **Freshness.** For each signal for which the effective signal set resolved a `max_age`, verify that `collected_at` is no older than `max_age`, measured from the time the Authorizing Party received the proof package, allowing for reasonable clock skew and forwarding delay. Where no `max_age` was resolved for a signal, the acceptable window is a matter of Transaction Data Type Rulebook or Authorizing Party policy and is not fixed by this module.

5. **Policy evaluation.** Interpreting signal values to reach a risk decision is the Authorizing Party's own policy and is out of scope for this module.

Envelopes for signal types the Authorizing Party does not recognise, and optional signals, **MAY** be ignored.

### 6.1 Decryption

After check 1, the Authorizing Party **SHALL** verify that the container is an encrypted structure (Section 7.5) and **SHALL** reject a plaintext container (Section 7.7).

The Authorizing Party **SHALL** decrypt the container with the private key of the risk signals encryption key identified by the encrypted structure's key identifier (Section 7.3). If it holds no such key, or decryption fails, the Authorizing Party **SHALL** reject the transaction. Checks 2 to 4 of Section 6 apply to the decrypted array.

Through `risk_signals_integrity`, the holder binding proof signature covers the ciphertext and binds it to the transaction.

### 6.2 Retention

The Authorizing Party **MAY** delete the risk signals container once it has completed the checks of Section 6 and its risk assessment. The proof package ([PaSO Proof Verify] Section 2) remains verifiable, because the holder binding proof signs only `risk_signals_integrity`, the container travels beside the proof package rather than under the Relying Party's signature, and the retained value records which container was evaluated. When the Authorizing Party later re-verifies a proof package whose container it has deleted, the checks of Section 6 are not repeated, and the absence of the container **SHALL NOT** be treated as a failure. How long the container is retained is Authorizing Party policy.

The container is encrypted with a fresh ephemeral key and initialisation vector (Section 7.4), so a party holding only the retained integrity value cannot confirm a guessed signal set, such as a location, by recomputing it.

## 7 Encryption of Risk Signals

### 7.1 Overview

The Wallet **SHALL** encrypt the risk signals so that only the Authorizing Party can read them. A Relying Party forwarding the proof package in a third-party flow ([PaSO Core] Section 3) cannot read the user's device and behavioral data, and a party holding only the retained integrity value learns nothing about it. The Wallet encrypts the entire array of envelopes to a risk signals encryption key that the Attestation Provider publishes for the Authorizing Party (Section 7.3).

### 7.2 Encryption Requirement

Whenever the Wallet sends the `risk_signals` parameter, it **SHALL** encrypt the array of envelopes per this section. No Transaction Data Type Rulebook, credential metadata member, or risk signal profile can relax this requirement. A member that purports to configure encryption, such as an `encrypted` member of a profile or of a `transaction_data_types` entry, is an unrecognised parameter and is ignored. Encryption applies to the entire array of envelopes; individual signals are not encrypted separately.

### 7.3 Encryption Key

The Wallet **SHALL** obtain the risk signals encryption key from the credential's signed credential metadata JWT, which is the authoritative source for a PaSO Credential's metadata (per [PaSO Proof Metadata] Section 3). For PaSO Credentials in [SD-JWT-VC] format, the Wallet **MAY** obtain the key from integrity-verified [SD-JWT-VC] Type Metadata as an equal-integrity alternative, mirroring the display relaxation in [PaSO Proof Metadata] Section 9. A key that is not integrity-verified **SHALL** be treated as absent.

The Attestation Provider publishes one or more risk signals encryption keys under the `risk_signals_encryption_keys` metadata member, each with a key identifier and its intended key-management algorithm:

- For [SD-JWT-VC], as a JWK Set per [RFC7517], each JWK with `use` set to `enc`, a `kid`, and an `alg`.
- For [mdoc], as one or more `COSE_Key` structures per [RFC9052], each with a key identifier and algorithm.

An Attestation Provider that references a risk signal profile for the credential **SHALL** publish at least one risk signals encryption key. A profile is referenced through `risk_signal_profiles` of any `transaction_data_types` entry, through the Transaction Data Type Rulebook of a published type, or through `adhoc_risk_signal_profiles` (Section 4.1).

The Attestation Provider **SHALL** publish only keys whose private key is held by the Authorizing Party for transactions with this credential: the Attestation Provider itself in a first-party flow ([PaSO Core] Section 3), or the Authorizing Party it designates in a third-party flow. Where transactions with the credential may be authorized by more than one Authorizing Party, each **SHALL** hold the private key of every published key, because the Wallet cannot know which Authorizing Party will receive the proof package.

When multiple keys are published, the Wallet **SHALL** select one and reference its key identifier in the encrypted structure's header.

If no integrity-verified risk signals encryption key is available, the Wallet **SHALL NOT** send the risk signals in plaintext. The `transaction_data` entry is then not compatible with the credential ([PaSO Core] Section 7.5).

### 7.4 Encryption Procedure

The Wallet **SHALL** encrypt before computing the integrity value and signing ("encrypt, then hash, then sign"):

1. Serialise the plaintext array of envelopes (Section 2.2): as UTF-8 JSON per Section 5.1 for [SD-JWT-VC], as CBOR per Section 5.2 for [mdoc].
2. Encrypt it to the selected risk signals encryption key, using a fresh ephemeral key and a fresh initialisation vector for every container, producing a single encrypted structure.
3. Encode the encrypted structure as the risk signals container (Section 7.5) and send it as the `risk_signals` response parameter.
4. Compute `risk_signals_integrity` over the container (Section 5).
5. Produce the holder binding proof signature (Key Binding JWT for [SD-JWT-VC], device authentication for [mdoc]) over the proof including `risk_signals_integrity`.

The holder binding proof signature therefore authenticates the ciphertext through its integrity value and binds it to the transaction.

### 7.5 Formats

#### 7.5.1 SD-JWT-VC

The risk signals container **SHALL** be a [JWE] in compact serialization. The JWE protected header **SHALL** include `alg` (key management), `enc` (content encryption), `kid` (the selected risk signals encryption key), and, for `ECDH-ES` key agreement, `epk` (the Wallet's ephemeral public key).

#### 7.5.2 mdoc

The risk signals container **SHALL** be the base64url encoding, without padding, of a `COSE_Encrypt_Tagged` structure (CBOR tag 96) per [RFC9052], with one recipient that carries the Wallet's ephemeral public key and the key identifier of the selected risk signals encryption key. The COSE headers **SHALL** identify the key and the algorithms.

### 7.6 Algorithms

The Wallet and the Authorizing Party **SHALL** support the following baseline:

- **[SD-JWT-VC] / JOSE**: `ECDH-ES` key agreement using the `P-256` curve with `A256GCM` content encryption, per [RFC7518].
- **[mdoc] / COSE**: `ECDH-ES + HKDF-256` key agreement (COSE algorithm `-25`) using the `P-256` curve, with `A256GCM` content encryption (COSE algorithm `3`), per [RFC9052] and [RFC9053].

Other algorithms **MAY** be used when the published risk signals encryption key declares them. The baseline guarantees a common denominator between the Wallet and the Authorizing Party.

### 7.7 Consumer Detection

The Authorizing Party **SHALL** expect the risk signals container to be an encrypted structure: a [JWE] compact serialization for [SD-JWT-VC], or a base64url-encoded `COSE_Encrypt_Tagged` for [mdoc]. For [SD-JWT-VC], a JWE compact serialization has five dot-separated segments. For [mdoc], the decoded container begins with CBOR tag 96. A container that is not an encrypted structure **SHALL** be rejected (Section 6.1).

## 8 References

| Reference             | Description                                                                                                                |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| [PaSO Core]           | [PaSO Core](../paso-core.md)                                                                                               |
| [PaSO Proof Metadata] | [PaSO Proof: Metadata Module](paso-proof-metadata.md)                                                                      |
| [PaSO Proof Verify]   | [PaSO Proof: Verify Module](paso-proof-verify.md)                                                                          |
| [PaSO Risk Signal Registry] | [PaSO Proof: Risk Signal Registry](paso-proof-risk-signal-registry.md)                                             |
| [PaSO Default Risk Signal Profile] | [Default Risk Signal Profile](../../rulebooks/risk_profiles/Default.md)                                     |
| [OID4VP]              | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)             |
| [W3C.SRI]             | [Subresource Integrity](https://www.w3.org/TR/SRI/)                                                                        |
| [RFC2119]             | [RFC 2119 — Key words for use in RFCs](https://www.rfc-editor.org/rfc/rfc2119.html)                                        |
| [RFC8174]             | [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html)        |
| [SD-JWT-VC]           | [SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)                        |
| [mdoc]                | [ISO/IEC 18013-5:2021 — Mobile driving licence application](https://www.iso.org/standard/69084.html)                       |
| [JWE]                 | [RFC 7516 — JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516.html)                                        |
| [RFC7517]             | [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517.html)                                               |
| [RFC7518]             | [RFC 7518 — JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518.html)                                        |
| [RFC9052]             | [RFC 9052 — CBOR Object Signing and Encryption (COSE)](https://www.rfc-editor.org/rfc/rfc9052.html)                        |
| [RFC9053]             | [RFC 9053 — CBOR Object Signing and Encryption (COSE): Initial Algorithms](https://www.rfc-editor.org/rfc/rfc9053.html)    |
| [ISO8601]             | [ISO 8601 — Date and time format](https://www.iso.org/iso-8601-date-and-time-format.html)                                  |

## Annex A: Examples

_**Note**: This annex is **informative**._

### A.1 Risk Signals Array

The plaintext array of envelopes inside a risk signals container, for a transaction whose effective signal set required `response_mode`, geolocation, and call activity, and listed device motion as optional:

```json
[
  {
    "type": "urn:paso:risk:global:response_mode:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": "direct_post.jwt"
  },
  {
    "type": "urn:paso:risk:global:geolocation:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": {
      "lat": 52.5200,
      "lon": 13.4050,
      "accuracy": 12.5,
      "altitude": 34.0,
      "source": "gnss"
    }
  },
  {
    "type": "urn:paso:risk:global:call_activity:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": {
      "call_state": "active",
      "direction": "incoming",
      "call_active_since": "2026-07-24T10:12:04Z"
    }
  },
  {
    "type": "urn:paso:risk:global:device_motion:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": {
      "window_ms": 1000,
      "orientation": { "pitch": 5.2, "roll": -1.8, "yaw": 120.0 },
      "acceleration": { "rms": 0.12, "max": 0.45 },
      "rotation_rate": { "rms": 0.03, "max": 0.11 }
    }
  }
]
```

The Wallet serialises such an array and encrypts it; the container is the resulting encrypted structure (A.2, A.3).

### A.2 Risk Signals Container and KB-JWT Payload (SD-JWT-VC)

The plaintext array of envelopes for this example:

```json
[
  {
    "type": "urn:paso:risk:global:response_mode:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": "direct_post.jwt"
  },
  {
    "type": "urn:paso:risk:global:geolocation:1",
    "collected_at": "2026-07-24T10:15:30Z",
    "status": "ok",
    "value": { "lat": 52.52, "lon": 13.405, "accuracy": 12.5 }
  }
]
```

The Wallet serialises the array as JSON without whitespace, with the members in the order shown (Section 5.1), and encrypts the result as a JWE in compact serialization (Section 7.5.1) to the risk signals encryption key of A.6, with the example ephemeral key and initialisation vector of A.5. The JWE is the risk signals container.

The JWE protected header, decoded. It is serialised as JSON without whitespace, with the members in the order shown, before base64url encoding:

```json
{
  "alg": "ECDH-ES",
  "enc": "A256GCM",
  "kid": "rs-enc-1",
  "epk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "gI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0",
    "y": "SLW_xSffzlPWrHEVI30DHM_4egVwt3NQqeUD7nMFpps"
  }
}
```

**Authorization Response** (the decrypted `direct_post.jwt` payload), with the container as the `risk_signals` parameter next to `vp_token`:

```json
{
  "vp_token": { "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"] },
  "risk_signals": "eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6InJzLWVuYy0xIiwiZXBrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYiLCJ4IjoiZ0kwR0FJTEJkdTdUNTNha3JGbU15R2NzRjNuNWRPN01td05CSEtXNVNWMCIsInkiOiJTTFdfeFNmZnpsUFdySEVWSTMwREhNXzRlZ1Z3dDNOUXFlVUQ3bk1GcHBzIn19..48V1_ALb6US04U3b.gpPQoXowP91a8hd5WrIbijiVgw2zn22wZP2MOrHmFzVFbea29IFAk-u0OovdO7QHlvI3MYIT5doF44ObLLsjsjuWkbmbHrG1UK49TaQ2_EWDZZ4MJQo8sNTCtvgeug019rI0-XT3-mv3zaBVh7gSvHsP2xlrH1Bp2d-VUieROGcrjqK3eycZj3HEjNwCd6hZ2v7pOZKpSHCp4FjkCS7BcuoG_TQWx8hTOTJT77DXjW51GBCAmssnZQpG4kyAPRPtaAaPTIBPBqVmsRE6oI4jw4NALxccKzJoC8SRUrnS1MZxoUWahLjbaxaasGfsskENl3D0VFOm9-8FInzttFaurpNgSef3IHuuwPw20yC6tj--b6bf.ZiMiXVRWnIijqYMdHZQlUQ"
}
```

**KB-JWT payload**, shown with selected SCA response claims:

```json
{
  "nonce": "bUtJdjJESWdmTWNjb011YQ",
  "sd_hash": "Re-CtLZfjGLErKy3eSriZ4bBx3AtUH5Q5wsWiiWKIwY",
  "jti": "deeec2b0-3bea-4477-bd5d-e3462a709481",
  "display_locale": "de",
  "transaction_data_hash": "OJcnQQByvV1iTYxiQQQx4dact-TNnSG-Ku_cs_6g55Q",
  "transaction_data_hash_alg": "sha-256",
  "risk_signals_integrity": "sha256-DbkJzZQkrbJgxzMUUGmYiZV00YSkAeCD9iRLZIcgb5w="
}
```

The `risk_signals_integrity` value is the [W3C.SRI] integrity value of the JWE compact string above, computed over that string exactly as transmitted. The Authorizing Party checks it before, and independently of, decryption (Section 6.1). Neither the plaintext array nor the JWE is part of the KB-JWT.

### A.3 Risk Signals Container and DeviceSigned Namespace (mdoc)

The plaintext array of envelopes for this example, in CBOR diagnostic notation:

```cbor-diag
[
  {
    "type" : "urn:paso:risk:global:geolocation:1",
    "collected_at" : "2026-07-24T10:15:30Z",
    "status" : "ok",
    "value" : { "lat" : 52.52, "lon" : 13.405, "accuracy" : 12.5 }
  }
]
```

The Wallet encodes the array as CBOR, with definite lengths and the map members in the order shown (Section 5.2). Numbers are float64 in this example. It encrypts the result as a `COSE_Encrypt_Tagged` structure (Section 7.5.2) to the risk signals encryption key of A.6, with the example ephemeral key and initialisation vector of A.5, and encodes the structure with base64url without padding. The result is the risk signals container.

The `COSE_Encrypt_Tagged` structure, in CBOR diagnostic notation, with the ciphertext abbreviated:

```cbor-diag
96([
  / protected / << { / alg / 1 : 3 / A256GCM / } >>,
  / unprotected / { / iv / 5 : h'e3c575fc02dbe944b4e14ddb' },
  / ciphertext / h'd16669330447fc06…',
  / recipients / [
    [
      / protected / << { / alg / 1 : -25 / ECDH-ES + HKDF-256 / } >>,
      / unprotected / {
        / ephemeral key / -1 : {
          / kty / 1 : 2 / EC2 /,
          / crv / -1 : 1 / P-256 /,
          / x / -2 : h'808d060082c176eed3e776a4ac598cc8672c1779f974eecc9b03411ca5b9495d',
          / y / -3 : h'48b5bfc527dfce53d6ac7115237d031ccff87a0570b77350a9e503ee7305a69b'
        },
        / kid / 4 : 'rs-enc-1'
      },
      / ciphertext / h''
    ]
  ]
])
```

**Authorization Response**, with the container as the `risk_signals` parameter next to `vp_token`:

```json
{
  "vp_token": { "sca_card": ["<base64url DeviceResponse>"] },
  "risk_signals": "2GCEQ6EBA6EFTOPFdfwC2-lEtOFN21ia0WZpMwRH_AbhoANis4Y6JR38GHBx8rj8WdX4fnU-hDsrVdRCe-DBCGwkYoHQI_0SXoijIiwng-nCs3fxkAVV2x6R7Y0zqNfeN06RpB24SR2kYeKENcc4dpiRKImefUh-xEM6abVBV9sDNFsgkD1NP-4cbdX9m7Rpdp975ub44cVNyMCUct9Nnm-38URl1YXFTRuDQsZQAqguZoGDRKEBOBiiIKQBAiABIVgggI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0iWCBItb_FJ9_OU9ascRUjfQMcz_h6BXC3c1Cp5QPucwWmmwRIcnMtZW5jLTFA"
}
```

**DeviceSigned namespace**, in CBOR diagnostic notation, showing only the `risk_signals_integrity` element. It is the [W3C.SRI] integrity value of the base64url container string above, computed over that string exactly as transmitted:

```cbor-diag
"urn:paso:sca:1" : {
  "risk_signals_integrity" : "sha256-9O1GAfyzQc/Lvpze9JE0QYpPsuAblYXIDuZZJP6gRFY="
}
```

### A.4 Metadata Declaration

A `transaction_data_types` entry that references the baseline and ecosystem profiles of A.7 (per [PaSO Proof Metadata]):

```json
{
  "urn:paso:sca:global:payment:1": {
    "risk_signal_profiles": [
      "urn:paso:risk-profile:com.example:baseline:1",
      "urn:paso:risk-profile:com.example:high-value:1"
    ]
  }
}
```

The metadata references profiles only. It cannot add a signal or tighten a constraint itself (Section 4.1). An Attestation Provider that needs a shorter freshness bound for geolocation references a profile that declares it, as the ecosystem profile does here; one that needs an additional signal does the same.

### A.5 Example Keys

The encrypted examples of A.2 and A.3, and of [PaSO Core] Annex A.2 and A.3, use the following P-256 keys and initialisation vector. The keys are the "Bob" and "Alice" keys of [RFC7518] Appendix C, and the initialisation vector is that of [JWE] Appendix A.1, so a reader can reproduce every container and integrity value with a JOSE or COSE library.

| Item                                           | Member        | Value                                         |
|------------------------------------------------|---------------|-----------------------------------------------|
| Risk signals encryption key (`kid` `rs-enc-1`) | `x`           | `weNJy2HscCSM6AEDTDg04biOvhFhyyWvOHQfeF_PxMQ` |
|                                                | `y`           | `e8lnCO-AlStT-NJVX-crhB7QRYhiix03illJOVAOyck` |
|                                                | `d` (private) | `VEmDZpDXXK8p8N0Cndsxs924q6nS1RXFASRl6BfUqdw` |
| Ephemeral key of the Wallet                    | `x`           | `gI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0` |
|                                                | `y`           | `SLW_xSffzlPWrHEVI30DHM_4egVwt3NQqeUD7nMFpps` |
|                                                | `d` (private) | `0_NxaRPUMQoAJt50Gz8YiTr8gRTwyEaCumd-MToTmIo` |
| Initialisation vector                          | base64url     | `48V1_ALb6US04U3b`                            |

The examples reuse one ephemeral key and initialisation vector so that readers can reproduce the containers and integrity values. All JWE examples therefore share one keystream, and so do all `COSE_Encrypt_Tagged` examples. A Wallet uses a fresh ephemeral key and initialisation vector for every container, as Section 7.4 requires.

### A.6 Risk Signals Encryption Key (Metadata)

A `transaction_data_types` entry that references a profile, with the risk signals encryption key that the Attestation Provider publishes for its Authorizing Party in the signed credential metadata (per [PaSO Proof Metadata], Section 7.3):

```json
{
  "transaction_data_types": {
    "urn:paso:sca:global:payment:1": {
      "risk_signal_profiles": ["urn:paso:risk-profile:com.example:baseline:1"]
    }
  },
  "risk_signals_encryption_keys": {
    "keys": [
      {
        "kty": "EC",
        "crv": "P-256",
        "x": "weNJy2HscCSM6AEDTDg04biOvhFhyyWvOHQfeF_PxMQ",
        "y": "e8lnCO-AlStT-NJVX-crhB7QRYhiix03illJOVAOyck",
        "use": "enc",
        "kid": "rs-enc-1",
        "alg": "ECDH-ES"
      }
    ]
  }
}
```

The entry carries no `encrypted` flag. The risk signals are always encrypted (Section 7.2).

### A.7 Profile Reference and Resolution

A baseline profile `urn:paso:risk-profile:com.example:baseline:1` declares:

| `type`                                 | `required` | `max_age` |
|----------------------------------------|------------|-----------|
| `urn:paso:risk:global:response_mode:1` | `true`     | —         |
| `urn:paso:risk:global:geolocation:1`   | `true`     | —         |
| `urn:paso:risk:global:call_activity:1` | `true`     | —         |
| `urn:paso:risk:global:device_motion:1` | `true`     | —         |
| `urn:paso:risk:global:device_basics:1` | `true`     | —         |

An ecosystem profile `urn:paso:risk-profile:com.example:high-value:1` declares:

| `type`                                 | `required` | `max_age` |
|----------------------------------------|------------|-----------|
| `urn:paso:risk:global:geolocation:1`   | `true`     | `120`     |
| `urn:paso:risk:global:device_basics:1` | `true`     | —         |

A transaction data type referencing both profiles, as in A.4, resolves to:

| `type`                                 | `required` | `max_age` | Source                                              |
|----------------------------------------|------------|-----------|-----------------------------------------------------|
| `urn:paso:risk:global:response_mode:1` | `true`     | —         | baseline profile                                    |
| `urn:paso:risk:global:geolocation:1`   | `true`     | `120`     | both profiles; `max_age` of the ecosystem profile   |
| `urn:paso:risk:global:call_activity:1` | `true`     | —         | baseline profile                                    |
| `urn:paso:risk:global:device_motion:1` | `true`     | —         | baseline profile                                    |
| `urn:paso:risk:global:device_basics:1` | `true`     | —         | both profiles                                       |

The Authorizing Party decrypts the container (Section 6.1) and verifies each resolved signal against this table.
