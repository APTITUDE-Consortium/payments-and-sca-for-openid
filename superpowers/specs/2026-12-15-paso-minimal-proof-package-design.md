# PaSO: Minimal Proof Package, Signed by the Relying Party — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: medium change (Verify rewritten in parts, Core and several documents touched) · Origin: [issue #26](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/26)

## Intent

Today Verify §2 makes the Relying Party forward the full signed Authorization Request and the full `vp_token` to the Authorizing Party. `request_integrity` (Core §6.1) forces this: the holder binding proof hashes the whole Request Object, so the Authorizing Party can only verify it with the whole request.

When a payment is combined with other credentials (PID, age, health insurance card — Core §7.4.1 allows this explicitly, Annex A.5 shows it), the Authorizing Party receives those presentations and the DCQL query that names them. It is not a registered Relying Party for them. A rule to ignore or delete them comes too late: the data has already been transferred.

The fix: the proof package carries only the PaSO presentation, the matched `transaction_data` entry and the request parameters that the holder binding proof binds. The Relying Party signs the package. Its verification depends on nothing else.

## Goals

- The proof package contains the PaSO presentation, the matched entry, `client_id`, `nonce` and, where needed, the inputs to rebuild the mdoc SessionTranscript. Nothing else.
- The Relying Party signs the proof package with the key bound to its `client_id`, whatever transport is used.
- `request_integrity` is removed from the SCA response claims.
- Every element of the package is verifiable from signatures of the Wallet or the Attestation Provider. Verification does not rely on the Relying Party's honesty.
- The Authorizing Party rejects a package with anything beyond the defined members.
- Deleting the risk signals container still leaves the retained package verifiable, including the Relying Party's signature.

## Non-goals

- **Trust establishment** between the Authorizing Party and Relying Parties (Verify §1.1 keeps it out of scope).
- **Data that reaches the Authorizing Party outside the proof package.** This design keeps it out of the PaSO artefacts; contracts and schemes govern other channels.
- **A signing time for mdoc device authentication** (see *Open points*).
- **Changes to the Wallet's processing** of transaction data (Core §7) or to risk signal semantics.

## Review of the issue

The core argument holds. The `vp_token` has no signature of its own. Each presentation is signed separately. For the PaSO presentation, the Wallet already binds everything the Authorizing Party has to check:

| What the Authorizing Party checks | Bound by | Needs from the RP |
|---|---|---|
| The user approved exactly this entry | `transaction_data_hash` | the entry string |
| …for this Relying Party | KB-JWT `aud` / SessionTranscript `clientId` or `origin` | `client_id`, or `origin` over the DC API |
| …in this session | KB-JWT `nonce` / SessionTranscript `nonce` | `nonce` |
| …via this response channel (mdoc) | SessionTranscript `jwkThumbprint`, `responseUri` | thumbprint, response or redirect URI |
| `response_mode` | `urn:paso:risk:global:response_mode:1` signal, bound by `risk_signals_integrity` | — |

`request_integrity` adds no evidence for the payment beyond this table, and it is what forces full disclosure. Points 1, 2, 4, 5 and 6 of the issue are adopted. Points 1(c), 1(d), 3 and 7 are adopted with corrections:

1. **`response_mode` is not needed in the package (issue point 1(c)).** The issue was written against the remote `draft-3`. Locally, #16 has already moved `response_mode` into a risk signal, bound by `risk_signals_integrity`. In Verify §3 step 6, the signal value is compared with the request's `response_mode`. Without the request, the only other source is the Relying Party's own claim, and comparing a Wallet-attested value with an unattested one adds nothing. The check is dropped. The signal is authoritative. A rulebook that needs `response_mode` requires the signal.
2. **Risk signals travel beside the signed package, not inside it (issue point 1(d) together with point 3).** If the Relying Party's signature covered the container, deleting the container after the risk assessment (Risk Signals §6.2) would break that signature. The container needs no Relying Party signature, because `risk_signals_integrity` binds it.
3. **Over the DC API, `aud` is the origin, not the `client_id` (issue point 7).** [OID4VP] Appendix A.4: "The audience for the response … MUST be the Origin, prefixed with `origin:` … This is the case even for signed requests." The mdoc DC API handover also binds the origin, not the `client_id`. The package therefore carries `origin` over the DC API. The Authorizing Party checks `aud` (or the handover) against it, and the Relying Party's signature asserts that the origin is its own. This matches today: the Wallet checks the origin against `expected_origins`, which is the Relying Party's own signed assertion in the request.
4. **The mdoc SessionTranscript needs more than `client_id` and `nonce` (issue point 6).** Per [OID4VP] Appendix B.2.6.1, `OpenID4VPHandoverInfo` is `[clientId, nonce, jwkThumbprint, responseUri]`. Per Appendix B.2.6.2, the DC API variant is `[origin, nonce, jwkThumbprint]`. `jwkThumbprint` is the thumbprint of the response encryption key, or null. The fourth element is the `response_uri` or `redirect_uri` request parameter. The package carries `jwk_thumbprint` and `response_uri` for mdoc. The issue lists these as examples; the design makes them normative.
5. **Maximum age (issue point 7).** For SD-JWT VC, the KB-JWT `iat` gives the age. mdoc `DeviceAuthentication` carries no signing time, so for mdoc the only age available is the package `iat`, which the Relying Party asserts. The `jti` replay cache stays the primary replay protection. See *Open points*.

## Approaches considered

- **Chosen: remove `request_integrity`.** Its useful content is already bound elsewhere (table above).
- **Rejected: redefine `request_integrity` over the entry, `client_id`, `nonce` and `response_mode` (issue point 2, second option).** It would duplicate `transaction_data_hash`, `aud` and `nonce`. `response_mode` is already attested by the signal. It would also need its own canonical serialisation.
- **Rejected: keep the full request, but encrypt or redact the other parts.** Redaction breaks the request signature. Encryption to the Authorizing Party still transfers the data.
- **Rejected: rely on the Verify §4 envelope for Relying Party authentication.** The envelope is a proposal, and its sender may be a forwarder (the issue's own argument).

## Design

### Proof package (Verify §2)

The proof package is a JWT, signed by the Relying Party, `typ` `paso-proof-package+jwt`. It is signed with the key that the Client Identifier Prefix of its `client_id` binds to that `client_id`. The header carries what is needed to obtain that key, such as `x5c` for `x509_san_dns` and `x509_hash`. Payload members:

| Member | Presence | Content |
|---|---|---|
| `iat` | required | Signing time. |
| `client_id` | required | `client_id` of the request, with prefix. |
| `nonce` | required | `nonce` of the request. |
| `origin` | DC API only | The Origin, without `origin:`. |
| `vp_token` | required | Object with exactly one member: the PaSO presentation under its credential query id, an array of exactly one presentation, as received. |
| `transaction_data` | required | The matched entry, as the base64url string from the request. |
| `jwk_thumbprint` | mdoc, encrypted response | base64url of the RFC 7638 thumbprint of the response encryption key. |
| `response_uri` | mdoc, not DC API | The `response_uri` or `redirect_uri` request parameter, as bound in `OpenID4VPHandoverInfo`. |

The `risk_signals` container travels beside the package. The Relying Party **SHALL NOT** forward other presentations, other entries, the DCQL query or the Authorization Request.

### Verification (Verify §3)

- **Step 1** becomes *proof package verification*. Check `typ`, check that no other members are present, check that `vp_token` has one member with one presentation, verify the signature and the key binding to `client_id`, and check that the entry is PaSO-targeted and that its `credential_ids` contain the `vp_token` member name.
- **Step 3**, SD-JWT VC: `aud` equals `client_id`, or `origin:` + `origin`; `nonce` matches. mdoc: `deviceSignature` only; rebuild the SessionTranscript from the package members.
- **Step 4**: the matched entry is the forwarded entry; the hash must match. The first-match note becomes moot. `request_integrity` is removed. Ad-hoc metadata uses the package's `client_id`. `jti` gains a maximum age.
- **Step 6**: the `risk_signals` value is the one received with the package; the `response_mode` comparison is removed.
- **Retention**: unchanged. The Relying Party's signature does not cover the container.

### Endpoint (Verify §4)

The envelope payload becomes `{ "proof_package": "<JWT>", "risk_signals": "…" }`. The envelope `typ` becomes `paso-proof-envelope+jwt`, so that it is not confused with the inner package. When the Relying Party is the sender, it signs both: the envelope authenticates the transport, the package authenticates the Relying Party.

### Core

- §2: the Authorizing Party verifies the proof package, not "in conjunction with the original presentation request".
- §6.1, §6.3: `request_integrity` row removed. §6.3: device authentication **SHALL** use `deviceSignature`; `deviceMac` **SHALL NOT** be used.
- Annex A.2, A.3: `request_integrity` removed from the examples.

## Changes

1. **`paso-proof-verify.md`**: Abstract, §1.1; §2 rewritten (2.1 contents, 2.2 proof package JWT); §3 steps 1, 3, 4, 6; §4.1, §4.2, §4.3 (payload, envelope `typ`); new Annex A (proof package for Core A.5); references (RFC 7638).
2. **`paso-core.md`**: §2 Authorizing Party (the §1.4 terminology row still holds and is unchanged); §6.1 row and the paragraph below it; §6.3 table and `deviceSignature`; A.2 and A.3 examples.
3. **`paso-proof-risk-signals.md`**: §6.2 refers to the risk signals container forwarded beside the proof package.
4. **`paso-proof-risk-signal-registry.md`** (found while drafting): §2.7 no longer says the Authorizing Party checks `response_mode` against the request.
5. **`paso-proof-metadata.md`** (found while drafting): §5.4 says ad-hoc metadata is covered by `transaction_data_hash` alone.
6. **`docs/index.md`**: §3.1, §4.1 (proof claims and intent), §4.2, §7 (sequence diagrams and payment schemes) and §9.6 describe the minimal, signed package; the threat table rows stay valid.
7. **`docs/changelog.md`**: draft-3 entries per role (Wallet, Relying Party, Authorizing Party) and per document (Introduction, Core, Metadata, Verify, Risk Signals, Registry). The earlier draft-3 entries naming `paso-proof-package+jwt` for the envelope are updated in place.

## Calls made (correct if wrong)

- **Remove `request_integrity` rather than redefine it.** See *Approaches considered*.
- **Drop the `response_mode` cross-check** (deviation from issue point 1(c)). The Wallet-attested signal is authoritative.
- **The package is a JWT, not a JSON object with a detached signature.** It is one artefact, it is stored as received, and it uses the same JOSE stack as the envelope.
- **Rename the envelope `typ` to `paso-proof-envelope+jwt`.** `paso-proof-package+jwt` now names what Core has always called the proof package. Both are new in draft-3, so this costs no published implementation.
- **Keep "the Relying Party SHALL NOT modify" normative**, and add that verification does not depend on it (issue point 5 makes it informative). The rule costs nothing and states the intent.
- **The `vp_token` member keeps its credential query identifier**, so that the `credential_ids` check of the entry keeps working. The identifier is chosen by the Relying Party and discloses nothing about other credentials.
- **Maximum age is SHOULD**, set by the rulebook or Authorizing Party policy, as `jti` uniqueness already is.

## Open points

- **mdoc signing time.** `DeviceAuthentication` has no timestamp, so the age of an mdoc proof comes from the Relying Party's `iat`. Adding an `iat` data element to `urn:paso:sca:1` would close this, but it changes the Wallet. This is left for a separate issue.
- **Origin ownership.** Over the DC API, the Authorizing Party learns the origin only through the Relying Party's signature, as the Wallet learns `expected_origins` today. A scheme may require that the origin's host matches the Relying Party's certificate. This design does not mandate it.