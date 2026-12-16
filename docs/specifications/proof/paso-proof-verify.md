# Verify Module

## Abstract

This document defines how an Authorizing Party receives, verifies, and authorizes a PaSO transaction. It specifies the proof package that the Relying Party signs and forwards, the verification procedure, and a standard endpoint for ingesting transactions.

## 1 Introduction

### 1.1 Overview

After the Wallet produces a presentation response, the Relying Party forwards the proof package to the Authorizing Party. This module defines what the proof package contains, how the Authorizing Party verifies it, and a standard HTTP endpoint for receiving it.

The proof package contains the PaSO presentation and only what is needed to verify it. A presentation request may combine the PaSO Credential with other credentials ([PaSO Core] Section 7.4.1). The Authorizing Party is not a Relying Party for those credentials. Their presentations, the DCQL query that names them, and the Authorization Request are therefore not part of the proof package, and the verification of the PaSO presentation does not depend on them.

How the Authorizing Party establishes trust in the keys of Relying Parties and in the certificate of the party forwarding the proof package, and how the Relying Party obtains the Authorizing Party's public key and endpoint URI, are out of scope of this document.

### 1.2 Requirements Notation

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC2119] and [RFC8174] when, and only when, they are written in all capital letters.

## 2 Proof Package

### 2.1 Contents

The Relying Party **SHALL** forward the following to the Authorizing Party:

1. **The proof package**: a JWT signed by the Relying Party, per Section 2.2. It contains the PaSO presentation, the matched `transaction_data` entry, and the request parameters that the holder binding proof binds.
2. **The `risk_signals` Authorization Response parameter** as received from the Wallet, when the response carried one ([PaSO Risk Signals] Section 5). Generic [OID4VP] clients ignore unrecognised response parameters ([OID4VP] Section 8.1), so the Relying Party **SHALL** capture this parameter explicitly. It travels beside the proof package, not inside it. The holder binding proof binds it through `risk_signals_integrity`, so it needs no signature of the Relying Party, and the Authorizing Party can delete it after its risk assessment without breaking that signature (Section 3).

The Relying Party **SHALL NOT** forward presentations of other credentials, other `transaction_data` entries, the DCQL query, or the Authorization Request to the Authorizing Party as part of the proof package or alongside it.

Section 4 proposes a standard endpoint for forwarding; a payment scheme or the applicable Transaction Data Type Rulebook **MAY** define alternative forwarding mechanisms. Any mechanism **SHALL** carry the proof package and the `risk_signals` value unchanged.

### 2.2 Proof Package JWT

The Relying Party **SHALL** sign the proof package as a [JWS] in compact serialisation, whatever mechanism forwards it. It **SHALL** sign with the key that the Client Identifier Prefix of its `client_id` binds to that `client_id` ([OID4VP] Section 5.9), the key with which it signs its Authorization Requests for that `client_id`. A party forwarding the proof package on the Relying Party's behalf **MAY** wrap it, for example in the envelope of Section 4.3, but **SHALL NOT** replace the Relying Party's signature.

The JWS protected header **SHALL** include:

- `alg`: the signature algorithm;
- `typ`: the value `paso-proof-package+jwt`;
- the header parameters needed to obtain and validate the signing key for the Client Identifier Prefix of `client_id`, for example `x5c` for the `x509_san_dns` and `x509_hash` prefixes.

The payload **SHALL** be a JSON object with the following members, and no others:

- **`iat`**: **REQUIRED**. The time at which the Relying Party signed the proof package, per [JWT] Section 4.1.6.
- **`client_id`**: **REQUIRED**. The `client_id` of the Authorization Request, including its Client Identifier Prefix.
- **`nonce`**: **REQUIRED**. The `nonce` of the Authorization Request.
- **`origin`**: **REQUIRED** when the request was made over the Digital Credentials API ([OID4VP] Appendix A); absent otherwise. The Origin of the request, without the `origin:` prefix.
- **`vp_token`**: **REQUIRED**. A JSON object with exactly one member: the member of the `vp_token` received from the Wallet whose name is the credential query identifier of the PaSO presentation. Its value is an array that contains exactly the PaSO presentation, as received.
- **`transaction_data`**: **REQUIRED**. The matched `transaction_data` entry, that is, the PaSO-targeted entry whose hash equals the `transaction_data_hash` of the PaSO presentation, as the base64url-encoded string exactly as it appears in the `transaction_data` request parameter. Where the entry carries `requires` ([PaSO Core] Section 7.4.3), the presentations it names are not forwarded (Section 2.1); the Authorizing Party does not check that they were presented.
- **`jwk_thumbprint`**: **REQUIRED** when the PaSO presentation is in [mdoc] format and the Authorization Response was encrypted; absent otherwise. The base64url encoding (without padding) of the JWK SHA-256 Thumbprint ([RFC7638]) of the Relying Party's public key used to encrypt the response, as bound in the SessionTranscript ([OID4VP] Appendix B.2.6).
- **`response_uri`**: **REQUIRED** when the PaSO presentation is in [mdoc] format and the request was not made over the Digital Credentials API; absent otherwise. The `response_uri` or `redirect_uri` request parameter, whichever the Wallet bound in `OpenID4VPHandoverInfo` ([OID4VP] Appendix B.2.6.1).

The Relying Party **SHALL** take every value from the Authorization Request and Response without modification. Apart from `iat`, every member is verifiable through signatures of the Wallet or the Attestation Provider, or through a hash that they sign (Section 3). The verification therefore does not rely on the Relying Party: a modified member fails it.

## 3 Verification Procedure

Upon receiving the proof package, the Authorizing Party **SHALL** perform the following checks. The PaSO presentation is the single presentation in the `vp_token` member of the proof package. The matched `transaction_data` entry is the decoded `transaction_data` member of the proof package; in steps 4 to 6, "the `transaction_data` entry" refers to it, and "the matched transaction data type" to its `type`.

1. **Proof package verification**:
   - Verify that the `typ` header parameter is `paso-proof-package+jwt` and that the payload contains the members required by Section 2.2 and no others. Reject a proof package that contains any other member, so that additional data cannot be forwarded, not even by mistake.
   - Verify that the `vp_token` member has exactly one member, and that its value is an array with exactly one presentation.
   - Verify the JWS signature. Verify that the signing key is bound to `client_id` according to its Client Identifier Prefix ([OID4VP] Section 5.9.3), and that the Authorizing Party trusts it. This establishes the identity of the Relying Party.
   - Verify that the `transaction_data` entry is PaSO-targeted ([PaSO Core] Section 7.3) and that its `credential_ids` contain the name of the member of `vp_token`.

2. **Credential verification**: Verify the PaSO Credential of the presentation:
   - Validate the credential signature.
   - Verify the credential has not expired.
   - Verify the credential has not been revoked.

3. **Holder binding proof verification**: Verify the holder binding proof against the members of the proof package:
   - For [SD-JWT-VC], verify the KB-JWT. Verify that its `aud` equals `client_id` or, when `origin` is present, the string `origin:` followed by `origin` ([OID4VP] Appendix A.4), and that its `nonce` equals `nonce`.
   - For [mdoc], verify that device authentication uses a device signature ([PaSO Core] Section 6.3), and reject a device MAC. Rebuild the SessionTranscript per [OID4VP] Appendix B.2.6: when `origin` is present, from `origin`, `nonce` and `jwk_thumbprint`; otherwise from `client_id`, `nonce`, `jwk_thumbprint` and `response_uri`. Where `jwk_thumbprint` is absent, the thumbprint element is null. Verify the device signature over the resulting DeviceAuthentication structure.

4. **SCA response claims verification** per [PaSO Core] Section 6.1:
   - `transaction_data_hash`: verify that it equals the hash of the `transaction_data` member of the proof package, computed per [PaSO Core] Section 6.1. The other entries of the request are not forwarded, so the Authorizing Party does not check that the matched entry was the first compatible entry ([PaSO Core] Section 7.4.2 step 2); the Wallet's compatibility evaluation cannot be reproduced.
   - `transaction_data_hash_alg`: verify that it is `sha-256`, or the algorithm named by the applicable Transaction Data Type Rulebook.
   - `metadata_integrity`: verify it matches the [W3C.SRI] integrity value of the Attestation Provider's current signed credential metadata JWT for this credential.
   - Static rendering: if the applicable Transaction Data Type Rulebook contains a Static Presentation section per [PaSO Core] Section 5.3, the entry was rendered statically. Verify that the `transaction_data` entry does not carry a `metadata` parameter, per [PaSO View] Section 5.1.
   - `display_locale`, if the entry was rendered dynamically: verify that it is either the string `default` or a [RFC5646] language tag. If it is `default`, verify that every claim `display` array and every `ui_labels` entry array of the matched transaction data type in the credential metadata contains a default entry (an entry without a `locale`). Otherwise, verify that every such array contains an entry whose `locale` equals `display_locale`, compared case-insensitively.
   - `display_locale`, if the entry was rendered statically: verify that it equals one of the language tags defined by the Static Presentation section of the rulebook, compared case-insensitively, per [PaSO View] Section 5.4. The credential metadata is not consulted for this check.
   - `jti`: verify uniqueness (the Authorizing Party **SHOULD** maintain a replay cache). The Authorizing Party cannot check that the `nonce` was fresh, so it **SHOULD** also reject a holder binding proof older than a maximum age set by the applicable Transaction Data Type Rulebook or by its policy. For [SD-JWT-VC], the age is measured from the `iat` of the KB-JWT. For [mdoc], whose device authentication carries no signing time, it is measured from the `iat` of the proof package.
   - Ad-hoc metadata: where this step refers to the credential metadata of the matched transaction data type and the `transaction_data` entry carries a `metadata` parameter, the Authorizing Party **SHALL** instead use that `metadata` object. Before doing so, it **SHALL** verify, per [PaSO Proof Metadata] Section 5.3, that the `client_id` of the proof package is listed in `adhoc_metadata_clients` of the signed credential metadata JWT identified by `metadata_integrity`, that the entry's `type` is not listed in `transaction_data_types` of that JWT, and that the `metadata` object conforms to [PaSO Proof Metadata] Sections 3.1 to 3.3.

5. **Payload verification**: Verify that the `transaction_data` entry's `payload` conforms to the applicable Transaction Data Type Rulebook. The specific checks are defined by the rulebook. Where the type has no rulebook because it is used only with ad-hoc metadata ([PaSO Core] Section 5.1), verify instead that the `payload` conforms to the `metadata` object of the entry, per [PaSO Core] Section 7.5 condition 3.

6. **Risk-signals verification** per [PaSO Risk Signals] Section 6:
   - **Container integrity**: if the holder binding proof carries `risk_signals_integrity`, verify that a `risk_signals` value was received with the proof package and that its [W3C.SRI] integrity value, computed over the value exactly as received, equals `risk_signals_integrity`. Reject if the value is missing or does not match, and reject a `risk_signals` value received without the claim. The checks below apply to the array decrypted from that value.
   - Verify that the risk signals container is an encrypted structure, rejecting a plaintext container, and decrypt it with the private risk signals encryption key that its key identifier names, per [PaSO Risk Signals] Section 6.1. Reject if no such key is held or decryption fails.
   - Resolve the effective signal set for the matched transaction data type per [PaSO Risk Signals] Section 4.1: the union of every referenced risk signal profile. Signal types are defined by [PaSO Risk Signal Registry].
   - Verify that every signal resolved as required is present in the decrypted array, with any `status`. The absence of a signal that did not resolve as required **SHALL NOT** be treated as a failure.
   - Verify each envelope is well-formed and that its `collected_at` is no older than the `max_age` resolved for that signal, measured from the time the proof package was received and allowing for reasonable clock skew and forwarding delay. Where no `max_age` was resolved, the acceptable window is a matter of Transaction Data Type Rulebook or Authorizing Party policy.
   - Interpreting signal values to reach a risk decision is out of scope and left to Authorizing Party policy. The value of the `urn:paso:risk:global:response_mode:1` signal is attested by the Wallet; the Authorization Request is not forwarded, and the signal is not compared with it.

If any check fails, the Authorizing Party **SHALL** reject the transaction.

**Retention of risk signals.** After step 6 and its risk assessment, the Authorizing Party **MAY** delete the `risk_signals` value it retains with the proof package, per [PaSO Risk Signals] Section 6.2. Steps 1 to 5 remain verifiable on the retained proof package, because the holder binding proof signs only `risk_signals_integrity` and the Relying Party's signature does not cover the `risk_signals` value. When re-verifying such a retained proof package, step 6 is not repeated.

## 4 Transaction Ingestion Endpoint

This section proposes an HTTP endpoint that an Authorizing Party **MAY** expose for receiving proof packages. It is a proposal for interoperable forwarding, not the only mechanism. In the third-party flow, forwarding is typically governed by a payment scheme, and a payment scheme or the applicable Transaction Data Type Rulebook **MAY** define a different mechanism. Sections 2 and 3 apply whichever mechanism is used.

In this section, the sender is the Relying Party or a party forwarding the proof package on its behalf. The envelope of Section 4.3 authenticates the sender; the proof package itself authenticates the Relying Party (Section 2.2). When the sender is the Relying Party, it signs both.

### 4.1 Request

The sender **SHALL** send an HTTP `POST` request to the endpoint with:

- **Content-Type**: `application/jose`.
- **Body**: the envelope defined in Section 4.3, which is a signed JWT or a JWE containing it.

The payload of the envelope's signed JWT **SHALL** be a JSON object with the following structure, and no other members:

```json
{
  "proof_package": "<proof package JWT signed by the Relying Party>",
  "risk_signals": "<risk_signals response parameter as received from the Wallet>"
}
```

- **`proof_package`**: **REQUIRED**. The proof package of Section 2.2 in compact JWS serialisation, as signed by the Relying Party.
- **`risk_signals`**: **REQUIRED** when the Wallet's response carried a `risk_signals` parameter; otherwise absent. Its value is the parameter exactly as received.

### 4.2 Response

The endpoint **SHALL** respond with:

- `200 OK` — the transaction was accepted.
- `400 Bad Request` — the envelope payload or the proof package is malformed, or a verification check of Section 3 failed. The response body **SHOULD** be a JSON object with an `error` field describing the failure.
- `401 Unauthorized` — the envelope signature could not be verified, its `typ` is not `paso-proof-envelope+jwt`, or the Authorizing Party does not trust the certificate chain in its `x5c` header parameter (Section 4.3).
- `409 Conflict` — the `jti` has already been processed (replay).

### 4.3 Envelope

The sender **SHALL** sign the envelope and **SHOULD** encrypt it.

**Signing.** The sender **SHALL** produce a [JWS] in compact serialisation whose payload is the JSON object defined in Section 4.1. The JWS protected header **SHALL** include:

- `alg`: the signature algorithm;
- `typ`: the value `paso-proof-envelope+jwt`;
- `x5c`: the sender's certificate chain, whose leaf certificate contains the signing key.

**Encryption.** To encrypt, the sender **SHALL** nest the signed JWT in a [JWE] in compact serialisation, per [JWT] Section 5.2, encrypted to the Authorizing Party's public key so that only the Authorizing Party can decrypt it. The JWE protected header **SHALL** include `alg` (key management), `enc` (content encryption), `kid` (the Authorizing Party's key), and `cty` with the value `JWT`. When encryption is used, the sender and the Authorizing Party **SHALL** support `ECDH-ES` key agreement using the `P-256` curve with `A256GCM` content encryption, per [RFC7518], as a baseline. Other algorithms **MAY** be used when the Authorizing Party's key declares them.

**Processing.** On receipt, the Authorizing Party **SHALL**:

1. If the body is a JWE (five compact segments), decrypt it and take the plaintext as the signed JWT. If decryption fails, respond `400`.
2. Verify the signed JWT's signature with the key in the leaf certificate of `x5c`, verify that `typ` is `paso-proof-envelope+jwt`, and verify that it trusts the `x5c` certificate chain. If any of these fails, respond `401`.
3. Verify that the payload contains `proof_package` and no members other than those of Section 4.1. Perform the verification procedure of Section 3 on the proof package and the `risk_signals` value. If it fails, respond `400`, or `409` if the failure is a `jti` that has already been processed.

## 5 References

| Reference             | Description                                                                                                                |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| [PaSO Core]           | [PaSO Core](../paso-core.md)                                                                                               |
| [PaSO Proof Metadata] | [PaSO Proof: Metadata Module](paso-proof-metadata.md)                                                                      |
| [PaSO View]           | [PaSO View](../paso-view.md)                                                                                               |
| [PaSO Risk Signals]   | [PaSO Proof: Risk Signals Module](paso-proof-risk-signals.md)                                                              |
| [PaSO Risk Signal Registry] | [PaSO Proof: Risk Signal Registry](paso-proof-risk-signal-registry.md)                                                     |
| [OID4VP]              | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)             |
| [JWE]                 | [RFC 7516 — JSON Web Encryption](https://www.rfc-editor.org/rfc/rfc7516.html)                                              |
| [JWS]                 | [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515.html)                                         |
| [JWT]                 | [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519.html)                                             |
| [RFC7518]             | [RFC 7518 — JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518.html)                                        |
| [RFC7638]             | [RFC 7638 — JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638.html)                                    |
| [SD-JWT-VC]           | [SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)                        |
| [mdoc]                | [ISO/IEC 18013-5:2021 — Mobile driving licence application](https://www.iso.org/standard/69084.html)                       |
| [RFC2119]             | [RFC 2119 — Key words for use in RFCs](https://www.rfc-editor.org/rfc/rfc2119.html)                                        |
| [RFC8174]             | [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html)        |
| [RFC5646]             | [RFC 5646 — Tags for Identifying Languages](https://www.rfc-editor.org/rfc/rfc5646.html)                                   |
| [W3C.SRI]             | [Subresource Integrity](https://www.w3.org/TR/SRI/)                                                                        |

## Annex A: Examples

_**Note**: This annex is **informative**._

### A.1 Proof Package for a Combined Presentation

The Relying Party of [PaSO Core] Annex A.5 requests a card or account PaSO Credential and, optionally, a PID. The user presents `sca_card` and the PID. The Authorization Response, sent with `direct_post.jwt`, is:

```json
{
  "vp_token": {
    "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"],
    "pid": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"]
  },
  "risk_signals": "<risk signals container>"
}
```

The payload of the proof package JWT contains only the `sca_card` presentation and the first `transaction_data` entry of Annex A.5, the one that targets `sca_card`. The PID presentation, the second entry, and the DCQL query are not forwarded. `jwk_thumbprint` and `response_uri` are absent because the PaSO presentation is an SD-JWT VC, and `origin` is absent because the request was not made over the Digital Credentials API:

```json
{
  "iat": 1741269094,
  "client_id": "x509_san_dns:shop.example.com",
  "nonce": "bUtJdjJESWdmTWNjb011YQ",
  "vp_token": {
    "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"]
  },
  "transaction_data": "<base64url of the first transaction_data entry, as in the request>"
}
```

The protected header is `{"alg": "ES256", "typ": "paso-proof-package+jwt", "x5c": ["<certificate of shop.example.com>", "…"]}`. The `risk_signals` container travels beside the proof package, for example as the `risk_signals` member of the endpoint payload (Section 4.1).