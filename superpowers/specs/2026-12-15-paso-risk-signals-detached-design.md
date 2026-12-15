# PaSO: Detached Risk Signals, Bound by Integrity Value — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: small change (several modules) · Origin: [issue #16](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/16)

## Intent

Today `risk_signals` is a claim inside the holder binding proof (Risk Signals §5, Core §6.1). The Authorizing Party keeps the proof package for years as evidence. Risk signals such as location and call activity are personal data that are only needed for the risk assessment. Because they sit inside the signed structure, the Authorizing Party cannot delete them without breaking the signature. Evidence retention and data minimisation conflict.

The fix: the proof signs only an integrity value of the risk signals. The signals themselves travel next to the presentation, in a new OpenID4VP response parameter `risk_signals`. After the risk assessment, the Authorizing Party may delete that parameter, and the stored proof package stays verifiable.

## Goals

- The holder binding proof carries an integrity value of the risk signals container instead of the signals.
- The container travels as a separate Authorization Response parameter named `risk_signals`, next to `vp_token`. There is one rule for both SD-JWT VC and mdoc.
- The proof package and the ingestion endpoint carry the container as an optional third item.
- The Authorizing Party recomputes the integrity value before evaluating the signals, and **MAY** delete the container afterwards.
- Every affected example shows the new shape: the proof claim, and the `risk_signals` response parameter beside `vp_token`.

## Non-goals

- **Making encryption mandatory.** Issue #16 point 4 is tracked separately. Encryption stays triggered as today (Risk Signals §7.2). Known limitation until then: for a plaintext container, a retained integrity value lets someone confirm a guessed signal set, such as a location.
- **Retention periods.** How long the Authorizing Party keeps the container is its own policy.
- **Changes to signal semantics, profiles, resolution or freshness** (Risk Signals §2–4).

## Approaches considered

- **Chosen: a separate response parameter `risk_signals`** next to `vp_token`. It is format-agnostic and leaves OpenID4VP's `vp_token` structure intact. With `direct_post.jwt` it is covered by response encryption. For retention, the Authorizing Party drops one item.
- **Rejected: an extra member inside `vp_token`.** In OpenID4VP 1.0, `vp_token` keys are DCQL credential query ids and the values are arrays of presentations. A non-query key, or a non-presentation array element, bends that structure, and generic verifiers may reject it.
- **Rejected: a second element in the mdoc `DeviceResponse`.** It covers mdoc only, and `documents` entries must be real documents.
- **Rejected: the Wallet sends the container directly to the issuer**, keyed by `jti`. The Wallet would depend on an online issuer endpoint, and a new channel would be needed.

There is no unsigned slot inside a presentation. For SD-JWT VC, `sd_hash` covers everything before the KB-JWT. For mdoc, `DeviceSigned` is device-authenticated.

## Design

### The container (Risk Signals §5)

The **risk signals container** is a string, the value of the `risk_signals` Authorization Response parameter. Its form follows the format of the PaSO presentation:

| Format | Plaintext | Encrypted (Risk Signals §7) |
|---|---|---|
| SD-JWT VC | base64url (no padding) of the UTF-8 JSON array of envelopes | JWE compact serialisation |
| mdoc | base64url (no padding) of the CBOR array of envelope maps (current §5.2 encoding) | base64url (no padding) of the `COSE_Encrypt` |

The parameter sits next to `vp_token` in the Authorization Response. With `direct_post.jwt` (or `dc_api.jwt`), it sits inside the encrypted response, like `vp_token`. A response carries at most one container, because a `vp_token` with more than one PaSO presentation already fails (Verify §3).

### The proof claim (Core §6.1–6.3)

- The `risk_signals` claim is replaced by **`risk_signals_integrity`**: the [W3C.SRI] integrity value of the container, computed over the `risk_signals` parameter string exactly as transmitted. This is modelled on `request_integrity`.
- It is **REQUIRED** when the effective signal set has a required signal, and absent otherwise. The claim and the parameter are present together or not at all. The Wallet **MAY** send both when only optional signals are available.
- SD-JWT VC: a top-level KB-JWT claim. mdoc: a `tstr` data element under `urn:paso:sca:1`.

### Wallet order of operations (Risk Signals §5, §7.4)

The Wallet builds the envelope array, encrypts it where required, and encodes it as the container string. It then computes the SRI value over that string, puts the value into the proof, and signs. The signature now covers the integrity value, not the ciphertext itself. "Encrypt-then-sign" becomes "encrypt, then hash, then sign".

### Proof package and endpoint (Verify §2, §4.1)

- §2 gains item 3: **the `risk_signals` response parameter** as received from the Wallet, when present. The Relying Party **SHALL NOT** modify it.
- §4.1: the JWT payload gains an optional `risk_signals` member.

### Verification (Verify §3 step 6, Risk Signals §6, §6.1)

1. If the proof carries `risk_signals_integrity`, verify that the container is present and that its SRI value matches. A missing container or a mismatch means **reject**. A container without the claim also means **reject**.
2. Run the existing checks (presence, well-formedness, freshness, `response_mode`) on the decoded container. When encrypted, verify that it is an encrypted structure. The decryptor runs the checks after decryption, as today in §6.1.
3. **Retention:** after the risk assessment, the Authorizing Party **MAY** delete the container. The remaining proof package (signed request + `vp_token`) stays fully verifiable, because only the integrity value is signed.

### Wallet log (Log §3)

The Wallet stores the `risk_signals` parameter as delivered, alongside the `vp_token`.

## Changes

1. **`paso-proof-risk-signals.md`:** Abstract and §1.1 (the signals are bound to the proof by an integrity value, not carried in it); §2.2 note on binding; §4.2 (populate the container and the claim); §5, §5.1, §5.2 rewritten per *The container*; §6 and §6.1; §7.1, §7.4 (encrypt, then hash, then sign; remove "no separate hash"), §7.5 (formats are those of the container), §7.7. Annex A: A.2, A.3 and A.5 each show the proof claim **and** the Authorization Response with `risk_signals` beside `vp_token`. A.1 states that the array is the container's plaintext.
2. **`paso-core.md`:** §6.1 table row and the paragraph below it; §6.3 CBOR table (`risk_signals_integrity`, `tstr`); A.2 and A.3 examples show `risk_signals_integrity`, plus the Authorization Response carrying `risk_signals`.
3. **`paso-proof-verify.md`:** §2 item 3; §3 step 6 (integrity check first, retention sentence); §4.1 payload example and member list.
4. **`paso-proof-log.md`:** §3 item 2 also stores the `risk_signals` parameter.
5. **`docs/rulebooks/risk_profiles/Default.md`:** l.50 wording ("the `risk_signals` value" refers to the container).
6. **`docs/index.md`:** l.115 (the proof package includes the risk signals container when present); the sequence diagrams at l.216/244/246 show `vp_token, risk_signals`; l.310 notes that risk signals can be deleted while the proof stays verifiable.
7. **`docs/changelog.md`** (found while planning): draft-3 entries per role (Wallet, Relying Party, Authorizing Party; nothing changes for Attestation Providers) and per document (Introduction, Core, Verify, Risk Signals, Log, Default risk profile).

## Calls made (correct if wrong)

- **The claim is named `risk_signals_integrity`, not `risk_signals_hash` as the issue proposed.** Every other [W3C.SRI] value in the proof is named `*_integrity` (`metadata_integrity`, `request_integrity`). The `*_hash` names pair a raw hash with a `*_alg` claim.
- **The container is always a base64url or compact string,** never a raw JSON value. This keeps the hashed bytes stable across form encoding and re-serialisation, and gives plaintext and ciphertext one shape.
- **The container format follows the presentation format** (JSON/JOSE for SD-JWT VC, CBOR/COSE for mdoc), so the existing §5.2 and §7.5 encodings carry over.
- **A container without the claim, or a claim without the container, means reject.**
- **The Wallet log keeps the container.** It is the user's own record on their own device, and replay and dispute support need it.
- **Digital Credentials API: checked during planning, no fallback needed.** [OID4VP] §8.1 says "Additional response parameters MAY be defined and used … The Client MUST ignore any unrecognized parameters". Appendix A.4 represents all response parameters as an object in the DC API `data` property, or inside `response` for `dc_api.jwt`. Because generic clients ignore unknown parameters, Verify §2 tells the Relying Party explicitly to capture and forward `risk_signals`.
- **Re-verification after deletion (found while planning):** when the Authorizing Party later re-verifies a retained proof package whose container it deleted, the risk-signals checks are not repeated, and the missing container is not a failure. The retained `risk_signals_integrity` value records which container was evaluated.