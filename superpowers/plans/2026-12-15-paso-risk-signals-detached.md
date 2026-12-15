# Detached Risk Signals — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Risk signals leave the holder binding proof. The proof carries `risk_signals_integrity` (W3C SRI of the container). The container travels as the OpenID4VP response parameter `risk_signals`, is forwarded in the proof package, and may be deleted after the risk assessment.

**Architecture:** Documentation-only. One commit per task. Normative text first (Risk Signals), then its examples, then Core, Verify, the satellite documents and the changelog.

**Tech Stack:** Markdown, MkDocs Material, Mermaid.

**Spec:** `superpowers/specs/2026-12-15-paso-risk-signals-detached-design.md`

## Global Constraints

- Names, exactly: response parameter `risk_signals`; proof claim `risk_signals_integrity`; the value is called the **risk signals container**. mdoc CBOR type of the claim: `tstr`.
- `risk_signals_integrity` is the [W3C.SRI] value over the `risk_signals` parameter string **exactly as transmitted**. Nothing is decoded before hashing.
- Container encodings: SD-JWT VC plaintext = base64url without padding of the UTF-8 JSON array; mdoc plaintext = base64url without padding of the CBOR array of maps; encrypted = JWE compact (SD-JWT VC), or base64url without padding of `COSE_Encrypt` (mdoc).
- No existing section is renumbered. The only new heading in the normative text is Risk Signals **§6.2 Retention**.
- Only these files change: `docs/specifications/proof/paso-proof-risk-signals.md`, `docs/specifications/paso-core.md`, `docs/specifications/proof/paso-proof-verify.md`, `docs/specifications/proof/paso-proof-log.md`, `docs/rulebooks/risk_profiles/Default.md`, `docs/index.md`, `docs/changelog.md`.
- After every task, `.venv/bin/mkdocs build --strict -d /tmp/paso-site` exits 0.
- Example values (computed; Task 2 and Task 3 re-check them):

| Example | Container (`risk_signals`) | `risk_signals_integrity` |
|---|---|---|
| RS A.2 (SD-JWT VC, amr + geolocation) | `W3sidHlwZSI6InVybjpwYXNvOnJpc2s6Z2xvYmFsOmFtcjoxIiwiY29sbGVjdGVkX2F0IjoiMjAyNi0wNy0yNFQxMDoxNTozMFoiLCJzdGF0dXMiOiJvayIsInZhbHVlIjpbInBpbiIsImh3ayIsImJpb19zdHJvbmciLCJmYWNlIl19LHsidHlwZSI6InVybjpwYXNvOnJpc2s6Z2xvYmFsOmdlb2xvY2F0aW9uOjEiLCJjb2xsZWN0ZWRfYXQiOiIyMDI2LTA3LTI0VDEwOjE1OjMwWiIsInN0YXR1cyI6Im9rIiwidmFsdWUiOnsibGF0Ijo1Mi41MiwibG9uIjoxMy40MDUsImFjY3VyYWN5IjoxMi41fX1d` | `sha256-hBp3BHT5v8Q4yiMOyT08a4DJsckmWZEB3rFe4uP+SNY=` |
| RS A.3 (mdoc, geolocation) | `gaRkdHlwZXgidXJuOnBhc286cmlzazpnbG9iYWw6Z2VvbG9jYXRpb246MWxjb2xsZWN0ZWRfYXR0MjAyNi0wNy0yNFQxMDoxNTozMFpmc3RhdHVzYm9rZXZhbHVlo2NsYXT7QEpCj1wo9cNjbG9u-0Aqz1wo9cKPaGFjY3VyYWN5-0ApAAAAAAAA` | `sha256-m8xwQYkqEtRT2NK+gX2flaHW0jnNti3NB9nKE5izfSA=` |
| RS A.5 (SD-JWT VC, encrypted) | `eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6Imlzc3Vlci1lbmMtMSJ9..O94i8v...ciphertext...Q.tag` (the existing placeholder) | `sha256-JepMjMaDx2fXLtOUaTi2bk+QaurXMl3jBG5iCDUDOkA=` |
| Core A.2 (SD-JWT VC, response_mode + amr) | `W3sidHlwZSI6InVybjpwYXNvOnJpc2s6Z2xvYmFsOnJlc3BvbnNlX21vZGU6MSIsImNvbGxlY3RlZF9hdCI6IjIwMjYtMDctMjRUMTA6MTU6MzBaIiwic3RhdHVzIjoib2siLCJ2YWx1ZSI6ImRpcmVjdF9wb3N0Lmp3dCJ9LHsidHlwZSI6InVybjpwYXNvOnJpc2s6Z2xvYmFsOmFtcjoxIiwiY29sbGVjdGVkX2F0IjoiMjAyNi0wNy0yNFQxMDoxNTozMFoiLCJzdGF0dXMiOiJvayIsInZhbHVlIjpbInBpbiIsImh3ayIsImJpb19zdHJvbmciLCJmYWNlIl19XQ` | `sha256-sPbLRQD9oJm6FKhiqemPry6b8xl6u1hL77P7EzQBfsI=` |
| Core A.3 (mdoc, response_mode + amr) | `gqRkdHlwZXgkdXJuOnBhc286cmlzazpnbG9iYWw6cmVzcG9uc2VfbW9kZToxbGNvbGxlY3RlZF9hdHQyMDI2LTA3LTI0VDEwOjE1OjMwWmZzdGF0dXNib2tldmFsdWVvZGlyZWN0X3Bvc3Quand0pGR0eXBleBp1cm46cGFzbzpyaXNrOmdsb2JhbDphbXI6MWxjb2xsZWN0ZWRfYXR0MjAyNi0wNy0yNFQxMDoxNTozMFpmc3RhdHVzYm9rZXZhbHVlhGNwaW5jaHdramJpb19zdHJvbmdkZmFjZQ` | `sha256-x2zKEDun5ldiJyMXeevj346Ou2xqsBRAPolaM3dACLo=` |

  The JSON containers encode the arrays serialised without whitespace, with members in the order `type, collected_at, status, value`, and with `lat` 52.52, `lon` 13.405, `accuracy` 12.5. The CBOR containers use definite lengths, the same member order, and float64 numbers.
- **Check command** (used in Tasks 2 and 3): `python3 -I -c 'import sys,hashlib,base64; s=sys.argv[1]; print("sha256-"+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())' '<container>'` prints the integrity value.

## Review Focus

- **Re-verification after deletion.** A dispute years later re-runs Verify §3 on a retained package whose container was deleted. Step 6 must not then fail on "claim present, container missing". Task 1 (§6 check 1 applies "on receipt", §6.2) and Task 4 (retention paragraph).
- **Half-present pair.** A claim without a container, or a container without a claim, is a reject in Risk Signals §6 and in Verify §3 step 6, worded the same in both. Tasks 1 and 4.
- **Encrypted container, Authorizing Party without the key.** It still recomputes the integrity value over the ciphertext string, and it detects a plaintext container where encryption was required (for SD-JWT VC: a JWE compact string has five dot-separated segments, while the plaintext container has no dot). Task 1, §6.1 and §7.7.
- **Hashing the wrong bytes.** An implementer could hash the decoded array or re-serialised JSON. The text says "exactly as transmitted … no decoding", and the examples can be recomputed with the check command. Tasks 1, 2 and 3.
- **Stale wording elsewhere.** Prose that still calls `risk_signals` a claim, says the proof "carries" the signals, or keeps "no separate hash". Task 6 sweeps all of `docs/`.

---

### Task 1: Risk Signals — normative text

**Files:** Modify `docs/specifications/proof/paso-proof-risk-signals.md` (lines 1–295 only).

**Interfaces:** Produces the terms used by every later task: "risk signals container", parameter `risk_signals`, claim `risk_signals_integrity`, and the new **§6.2 Retention**.

- [ ] **RED**
  - Run: `f=docs/specifications/proof/paso-proof-risk-signals.md; head -295 $f > /tmp/rs.md; for p in 'risk_signals_integrity' 'risk signals container' '### 6.2 Retention' 'no separate hash' '[OID4VP]' '[W3C.SRI]' 'Container integrity'; do grep -cF "$p" /tmp/rs.md; done`
  - Expected: `0 0 0 2 0 0 0` (one per line).
- [ ] **Abstract.** Replace "how signals are transported in the holder binding proof" with "how signals are transported next to the presentation and bound to the holder binding proof by an integrity value".
- [ ] **§1.1, paragraph 1, last sentence.** Replace it with:

  > This module adds an extensible risk-signal framework. The signals travel next to the presentation, bound to the holder binding proof by an integrity value, so no additional signing infrastructure is required, and the Authorizing Party can delete the signals after its risk assessment while the proof stays verifiable.

  In paragraph 2, "they inherit the Wallet's key-binding signature" becomes "they are covered by the Wallet's key-binding signature through their integrity value".
- [ ] **§1.2.** "transport in the holder binding proof" becomes "transport alongside the holder binding proof".
- [ ] **§2.2, last paragraph.** "is provided by the holder binding proof signature (Section 5)" becomes "is provided by the `risk_signals_integrity` claim of the holder binding proof (Section 5)".
- [ ] **§4.2.** "populate the `risk_signals` proof claim (Section 5)" becomes "populate the risk signals container (Section 5)". "the Wallet **MAY** omit the `risk_signals` claim entirely" becomes "the Wallet **MAY** omit the container and the `risk_signals_integrity` claim entirely".
- [ ] **§5 body (above §5.1).** Replace the whole body with:

  > The Wallet **SHALL** carry risk signals in a **risk signals container** transmitted next to the presentation, and **SHALL** bind the container to the holder binding proof by an integrity value:
  >
  > - **`risk_signals`**: an Authorization Response parameter per [OID4VP] Section 8.1, placed next to `vp_token`, whose value is the risk signals container: a string that encodes the array of signal envelopes (Section 2.2) as defined for the credential format in Sections 5.1 and 5.2. Where the response is encrypted ([OID4VP] Section 8.3), it is a top-level member of the encrypted payload, like `vp_token`. Over the Digital Credentials API, it is a member of the `data` object ([OID4VP] Appendix A.4).
  > - **`risk_signals_integrity`**: an SCA response claim defined by [PaSO Core] Section 6.1, whose value is the [W3C.SRI] integrity value of the risk signals container, computed over the `risk_signals` parameter value exactly as transmitted. No decoding is performed before hashing.
  >
  > The parameter and the claim are **REQUIRED** when the matched transaction data type has one or more required risk signals. The Wallet **MAY** include them when it reports only optional signals. Either both are present or neither is. A response carries at most one container, because it carries exactly one PaSO presentation ([PaSO Core] Section 7.4.1).
  >
  > The Wallet **SHALL** build the envelope array, encrypt it where required (Section 7), encode it as the container per Section 5.1 or 5.2, compute `risk_signals_integrity` over the container, and only then produce the holder binding proof signature.
  >
  > Because `risk_signals_integrity` is part of the holder binding proof, it is covered by the same signature and dynamic-linking guarantee as the other SCA response claims, and through it so is the container. The container itself is not part of the presentation, so it can be deleted without affecting the verifiability of the presentation (Section 6.2).
  >
  > When encryption is required for the matched transaction data type (Section 7), the container encodes the encrypted structure defined in Section 7.5 instead of the plaintext array.

- [ ] **§5.1.** Replace the body with: the container **SHALL** be the base64url encoding, without padding, of the UTF-8 JSON serialisation of the array of envelopes; `risk_signals_integrity` **SHALL** be included as a top-level claim in the Key Binding JWT payload, alongside the other SCA response claims.
- [ ] **§5.2.** The first sentence becomes: the container **SHALL** be the base64url encoding, without padding, of the CBOR encoding of the array of envelope maps, and `risk_signals_integrity` **SHALL** be included as a device-signed data element under the namespace `urn:paso:sca:1`. The data-element table row becomes `` | `risk_signals_integrity` | tstr | ``. Keep the envelope-map paragraph and the `value` encoding table; introduce them with "In the container, each envelope is encoded as a CBOR map …".
- [ ] **§6 intro and checks.** The intro says the checks apply on receipt of the proof package. Insert as the new check 1, and renumber the list items 2–5 (list items, not headings):

  > 1. **Container integrity.** If the holder binding proof carries `risk_signals_integrity`, verify that a `risk_signals` value was received and that its [W3C.SRI] integrity value, computed over the value exactly as received, equals `risk_signals_integrity`. If the value is missing or does not match, or if a `risk_signals` value was received without the claim, the Authorizing Party **SHALL** reject the transaction. The following checks apply to the array decoded from the container.

  In "Presence of required signals", "present in the `risk_signals` array" becomes "present in the decoded array".
- [ ] **§6.1.** Authorizing Party item 1 becomes: verify container integrity (Section 6, check 1); through `risk_signals_integrity`, the holder binding proof signature covers the encrypted container and binds it to the transaction. Item 2: "the `risk_signals` value is an encrypted structure" becomes "the container is an encrypted structure"; "but the value is plaintext" becomes "but the container is plaintext". Decryptor item 1: "decrypt the `risk_signals` value" becomes "decrypt the container". Last paragraph: "How the encrypted structure reaches the issuer" becomes "How the container reaches the issuer".
- [ ] **New §6.2 Retention** (after §6.1, before §7):

  > ### 6.2 Retention
  >
  > The Authorizing Party **MAY** delete the risk signals container once it has completed the checks of this section and its risk assessment. The rest of the proof package ([PaSO Proof Verify] Section 2) remains verifiable, because the holder binding proof signs only `risk_signals_integrity`, and the retained value records which container was evaluated. When the Authorizing Party later re-verifies a proof package whose container it has deleted, the checks of this section are not repeated, and the absence of the container **SHALL NOT** be treated as a failure. How long the container is retained is Authorizing Party policy.
  >
  > Where the container was not encrypted, a party holding the retained integrity value can confirm a guessed signal set, such as a location, by recomputing it. Encryption (Section 7) prevents this.

- [ ] **§7.1.** "encrypts the entire `risk_signals` array" becomes "encrypts the entire array of envelopes".
- [ ] **§7.2, last paragraph.** "Encryption applies to the entire `risk_signals` array" becomes "Encryption applies to the entire array of envelopes".
- [ ] **§7.4.** Replace the section body with:

  > The Wallet **SHALL** encrypt before computing the integrity value and signing ("encrypt, then hash, then sign"):
  >
  > 1. Serialise the plaintext array of envelopes (Section 2.2): as UTF-8 JSON for [SD-JWT-VC], as CBOR per Section 5.2 for [mdoc].
  > 2. Encrypt it to the selected issuer key, producing a single encrypted structure.
  > 3. Encode the encrypted structure as the risk signals container (Section 7.5) and send it as the `risk_signals` response parameter.
  > 4. Compute `risk_signals_integrity` over the container (Section 5).
  > 5. Produce the holder binding proof signature (Key Binding JWT for [SD-JWT-VC], device authentication for [mdoc]) over the proof including `risk_signals_integrity`.
  >
  > The holder binding proof signature therefore authenticates the ciphertext through its integrity value and binds it to the transaction.

- [ ] **§7.5.1.** "The `risk_signals` claim value **SHALL** be a [JWE] in compact serialization (a string) instead of the JSON array of Section 5.1." becomes "The risk signals container **SHALL** be a [JWE] in compact serialization instead of the encoded array of Section 5.1." The header sentence is unchanged.
- [ ] **§7.5.2.** "The `risk_signals` device-signed element **SHALL** be a `COSE_Encrypt` structure per [RFC9052] instead of the array of maps of Section 5.2." becomes "The risk signals container **SHALL** be the base64url encoding, without padding, of a `COSE_Encrypt` structure per [RFC9052] instead of the encoded array of Section 5.2."
- [ ] **§7.7.** Replace with: the consumer **SHALL** expect the container to be an encrypted structure, a [JWE] compact serialization ([SD-JWT-VC]) or a base64url-encoded `COSE_Encrypt` ([mdoc]), rather than the plaintext encoding of Section 5. For [SD-JWT-VC], a JWE compact serialization has five dot-separated segments, while a plaintext container contains no dot. A plaintext container where encryption was required **SHALL** be rejected (Section 6.1).
- [ ] **§8 References.** Add these rows, in the existing column format:
  - `| [OID4VP] | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) |`
  - `| [W3C.SRI] | [Subresource Integrity](https://www.w3.org/TR/SRI/) |`
- [ ] **GREEN**
  - Run the RED command again. Expected: `risk_signals_integrity` ≥ 8, `risk signals container` ≥ 3, `### 6.2 Retention` = 1, `no separate hash` = 0, `[OID4VP]` ≥ 4, `[W3C.SRI]` ≥ 3, `Container integrity` = 1.
  - Run: `rg -n 'risk_signals. (claim|proof claim|device-signed element)|`risk_signals` value is an encrypted|decrypt the `risk_signals`' /tmp/rs.md` (after regenerating `/tmp/rs.md`). Expected: no output.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "risk signals: detach container, bind by risk_signals_integrity (#16)" -- docs/specifications/proof/paso-proof-risk-signals.md`

### Task 2: Risk Signals — Annex A examples

**Files:** Modify `docs/specifications/proof/paso-proof-risk-signals.md` (Annex A only).

**Interfaces:** Consumes the Task 1 terms and the RS rows of the Global Constraints example table.

- [ ] **RED**
  - Run: `f=docs/specifications/proof/paso-proof-risk-signals.md; for p in 'hBp3BHT5v8Q4yiMOyT08a4DJsckmWZEB3rFe4uP+SNY=' 'm8xwQYkqEtRT2NK+gX2flaHW0jnNti3NB9nKE5izfSA=' 'JepMjMaDx2fXLtOUaTi2bk+QaurXMl3jBG5iCDUDOkA=' '"vp_token"'; do grep -cF "$p" $f; done; grep -cE '"risk_signals"( )?: \[|"risk_signals" : \[' $f`
  - Expected: `0 0 0 0 4`. Two of the four are the credential-metadata `risk_signals` enumerations in A.4 and A.6. That is a different member with the same name, and both stay.
- [ ] **A.1.** The intro becomes: "The plaintext array of envelopes inside a risk signals container, for a transaction whose …". Add a closing sentence: "The container is the encoded form of such an array (A.2, A.3)." Keep the JSON unchanged.
- [ ] **A.2, retitled "A.2 Risk Signals Container and KB-JWT Payload (SD-JWT-VC)".** Three parts, in this order:
  1. The plaintext array (the existing two envelopes, `amr` and geolocation), with a sentence saying it is serialised without whitespace before encoding.
  2. **Authorization Response** (the decrypted `direct_post.jwt` payload):

     ```json
     {
       "vp_token": { "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"] },
       "risk_signals": "<RS A.2 container>"
     }
     ```

  3. **KB-JWT payload:** the existing payload, with the `risk_signals` array replaced by `"risk_signals_integrity": "sha256-hBp3BHT5v8Q4yiMOyT08a4DJsckmWZEB3rFe4uP+SNY="`. Add one sentence: the value is the SRI over the `risk_signals` string above, and the array itself is not in the KB-JWT.
- [ ] **A.3, retitled "A.3 Risk Signals Container and DeviceSigned Namespace (mdoc)".** In this order: the CBOR diagnostic of the plaintext array (the existing geolocation envelope); the Authorization Response `{ "vp_token": { "sca_card": ["<base64url DeviceResponse>"] }, "risk_signals": "<RS A.3 container>" }`; then the namespace `"urn:paso:sca:1" : { "risk_signals_integrity" : "sha256-m8xwQYkqEtRT2NK+gX2flaHW0jnNti3NB9nKE5izfSA=" }`. Add a sentence: numbers are float64 in this example.
- [ ] **A.5, retitled "A.5 Encrypted Risk Signals Container (SD-JWT-VC)".** Show the Authorization Response with `"risk_signals": "<RS A.5 container>"` and the KB-JWT payload with `"risk_signals_integrity": "sha256-JepMjMaDx2fXLtOUaTi2bk+QaurXMl3jBG5iCDUDOkA="`. Keep the decoded JWE header. Add a sentence: the integrity value is computed over the JWE compact string, so an Authorizing Party without the decryption key can still check it.
- [ ] **A.7, last paragraph.** No change is needed (it mentions no claim). Confirm.
- [ ] **GREEN**
  - Run the RED command again. Expected: `1 1 1 3 2` (only the A.4 and A.6 metadata enumerations remain).
  - Recompute each of the three integrity values with the Global Constraints check command, using the container strings exactly as they now appear in the file. Expected: each output equals the value in the file.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "risk signals: examples show risk_signals beside vp_token (#16)" -- docs/specifications/proof/paso-proof-risk-signals.md`

### Task 3: Core §6.1, §6.3, A.2, A.3

**Files:** Modify `docs/specifications/paso-core.md`.

**Interfaces:** Consumes the Task 1 terms and the Core rows of the Global Constraints example table.

- [ ] **RED**
  - Run: `f=docs/specifications/paso-core.md; grep -cF 'risk_signals_integrity' $f; grep -cF '| `risk_signals`' $f; grep -cF 'carried inside `risk_signals`' $f; grep -cE '"risk_signals"( )?: \[|"risk_signals" : \[' $f`
  - Expected: `0 2 1 2`.
- [ ] **§6.1 table.** Replace the `risk_signals` row with:

  > | `risk_signals_integrity` | conditional | The [W3C.SRI] integrity value of the risk signals container that the Wallet sends as the `risk_signals` Authorization Response parameter, computed over the parameter value exactly as transmitted, per [PaSO Risk Signals] Section 5. **REQUIRED** when the signal set resolved for the matched transaction data type contains one or more required signals, per [PaSO Risk Signals] Section 4.1; absent otherwise. The risk signals themselves are not part of the holder binding proof, so the Authorizing Party can delete them after its risk assessment ([PaSO Risk Signals] Section 6.2). Signal types are defined by [PaSO Risk Signal Registry]. |

- [ ] **§6.1 paragraph below the table.** "are carried inside `risk_signals` when" becomes "are carried in the risk signals container ([PaSO Risk Signals] Section 5) when".
- [ ] **§6.3 table.** The `risk_signals` row becomes `` | `risk_signals_integrity` | tstr | ``.
- [ ] **A.2.** Intro: "absent such a profile the `risk_signals` claim would be absent" becomes "absent such a profile, the `risk_signals_integrity` claim and the `risk_signals` response parameter would both be absent". In the KB-JWT payload, replace the `risk_signals` array with `"risk_signals_integrity": "sha256-sPbLRQD9oJm6FKhiqemPry6b8xl6u1hL77P7EzQBfsI="`. Below it, add **Authorization Response:** `{ "vp_token": { "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"] }, "risk_signals": "<Core A.2 container>" }`, and one sentence: the `risk_signals` value is the base64url encoding of the two envelopes formerly shown here (`response_mode` and `amr`), per [PaSO Risk Signals] Annex A.2.
- [ ] **A.3.** In the namespace, replace the `risk_signals` array with `"risk_signals_integrity" : "sha256-x2zKEDun5ldiJyMXeevj346Ou2xqsBRAPolaM3dACLo="`. Add **Authorization Response:** `{ "vp_token": { "sca_card": ["<base64url DeviceResponse>"] }, "risk_signals": "<Core A.3 container>" }`, with the same one-sentence note pointing to [PaSO Risk Signals] Annex A.3.
- [ ] **GREEN**
  - Run the RED command again. Expected: `≥3 0 0 0`.
  - Recompute both Core integrity values with the check command, using the container strings as they now appear in the file. Expected: they match.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "core: risk_signals_integrity replaces risk_signals claim (#16)" -- docs/specifications/paso-core.md`

### Task 4: Verify §2, §3 step 6, §4.1

**Files:** Modify `docs/specifications/proof/paso-proof-verify.md`.

**Interfaces:** Consumes Risk Signals §5, §6 check 1, and §6.2 (Task 1).

- [ ] **RED**
  - Run: `f=docs/specifications/proof/paso-proof-verify.md; for p in 'risk_signals_integrity' '"risk_signals":' 'Retention of risk signals' 'present in the `risk_signals` claim' 'either artefact'; do grep -cF "$p" $f; done`
  - Expected: `0 0 0 1 1`.
- [ ] **§2.** Add item 3:

  > 3. **The `risk_signals` Authorization Response parameter** as received from the Wallet, when the response carried one ([PaSO Risk Signals] Section 5). Generic [OID4VP] clients ignore unrecognised response parameters ([OID4VP] Section 8.1), so the Relying Party **SHALL** capture this parameter explicitly.

  "**SHALL NOT** modify either artefact" becomes "**SHALL NOT** modify any of these artefacts".
- [ ] **§3 step 6.** Insert as the first bullet:

  > - **Container integrity**: if the holder binding proof carries `risk_signals_integrity`, verify that the proof package contains a `risk_signals` value whose [W3C.SRI] integrity value, computed over the value exactly as received, equals `risk_signals_integrity`. Reject if the value is missing or does not match, and reject a `risk_signals` value received without the claim. The checks below apply to the array decoded from that value.

  "present in the `risk_signals` claim" becomes "present in the decoded array". In the encryption bullet, "verify that the `risk_signals` value is an encrypted structure" becomes "verify that the risk signals container is an encrypted structure".
- [ ] **After "If any check fails, the Authorizing Party SHALL reject the transaction."** add:

  > **Retention of risk signals.** After step 6 and its risk assessment, the Authorizing Party **MAY** delete the `risk_signals` value from the proof package it retains, per [PaSO Risk Signals] Section 6.2. Steps 1 to 5 remain verifiable on the retained package, because the holder binding proof signs only `risk_signals_integrity`. When re-verifying such a retained package, step 6 is not repeated.

- [ ] **§4.1.** Add `"risk_signals": "<risk_signals response parameter as received from the Wallet>"` to the payload JSON. Add a member bullet: **`risk_signals`**: **REQUIRED** when the Wallet's response carried a `risk_signals` parameter; otherwise absent. Its value is the parameter exactly as received.
- [ ] **GREEN**
  - Run the RED command again. Expected: `≥2 1 1 0 0`.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "verify: forward and check risk_signals container, allow deletion (#16)" -- docs/specifications/proof/paso-proof-verify.md`

### Task 5: Log, Default profile, Introduction

**Files:** Modify `docs/specifications/proof/paso-proof-log.md`, `docs/rulebooks/risk_profiles/Default.md`, `docs/index.md`.

- [ ] **RED**
  - Run: `grep -cF 'risk_signals' docs/specifications/proof/paso-proof-log.md; grep -cF 'the `risk_signals` value is an encrypted structure' docs/rulebooks/risk_profiles/Default.md; grep -cF '(vp_token, risk_signals)' docs/index.md; grep -cF 'signed request + vp_token + risk_signals' docs/index.md`
  - Expected: `0 1 0 0`.
- [ ] **Log §3 item 2.** It becomes: "**The full `vp_token`** as delivered to the Relying Party, and the `risk_signals` response parameter ([PaSO Risk Signals] Section 5) if one was delivered. If the transaction was not completed, …" (rest unchanged). Add a `[PaSO Risk Signals]` row to the §6 references: `[PaSO Proof: Risk Signals Module](paso-proof-risk-signals.md)`.
- [ ] **Default.md l.50.** "can confirm only that the `risk_signals` value is an encrypted structure" becomes "can confirm only that the risk signals container matches the integrity value in the proof and is an encrypted structure".
- [ ] **index.md.**
  - l.115: "the original signed request plus the wallet's presentation" becomes "the original signed request plus the wallet's presentation and, when sent, its risk signals".
  - l.215 and l.243: "risk signals, jti" becomes "risk signals integrity, jti".
  - l.216 and l.244: "OpenID4VP response (vp_token)" becomes "OpenID4VP response (vp_token, risk_signals)".
  - l.246: "(signed request + vp_token)" becomes "(signed request + vp_token + risk_signals)".
  - l.310: after the sentence ending "and the displayed locale.", insert "Risk signals are bound to the proof only by an integrity value, so the authorizing party can delete this personal data after its risk assessment while the rest of the evidence stays verifiable."
- [ ] **GREEN**
  - Run the RED command again. Expected: `≥1 0 2 1`.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0. Open `/tmp/paso-site/index.html` and check that both sequence diagrams still render as Mermaid blocks (the source is unchanged apart from labels).
- [ ] **Commit:** `git commit -m "log, default profile, intro: detached risk signals (#16)" -- docs/specifications/proof/paso-proof-log.md docs/rulebooks/risk_profiles/Default.md docs/index.md`

### Task 6: Changelog and final sweep

**Files:** Modify `docs/changelog.md`.

- [ ] **RED**
  - Run: `grep -cF 'risk_signals_integrity' docs/changelog.md`. Expected: `0`.
- [ ] **What to change.** Add, in the existing style (tag, one or two sentences, links), at the end of each role's Breaking items:
  - **Wallet — Breaking:** Send risk signals as the `risk_signals` Authorization Response parameter next to `vp_token`, encoded as a base64url or JWE/COSE string, and put only its SRI value, `risk_signals_integrity`, into the holder binding proof. Encrypt, then hash, then sign. Store the parameter in the log ([Risk Signals §5, §7.4](specifications/proof/paso-proof-risk-signals.md), [Core §6.1](specifications/paso-core.md), [Log §3](specifications/proof/paso-proof-log.md)).
  - **Relying Party — Breaking:** Capture the `risk_signals` response parameter and forward it unmodified with the proof package, as `risk_signals` in the endpoint payload ([Verify §2, §4.1](specifications/proof/paso-proof-verify.md)).
  - **Authorizing Party — Breaking:** Check `risk_signals` against `risk_signals_integrity` before the risk-signal checks, and reject when either is missing without the other ([Verify §3](specifications/proof/paso-proof-verify.md), [Risk Signals §6](specifications/proof/paso-proof-risk-signals.md)).
  - **Authorizing Party — New:** You may delete the risk signals after your risk assessment; the retained proof package stays verifiable, and re-verification skips the risk-signal checks ([Risk Signals §6.2](specifications/proof/paso-proof-risk-signals.md), [Verify §3](specifications/proof/paso-proof-verify.md)).
- [ ] **Changes by document.** Add one Breaking item each under PaSO Core (`risk_signals_integrity` replaces the `risk_signals` claim; mdoc `tstr`), Verify Module (third proof package item, endpoint member, integrity check, retention), and Risk Signals Module (container, the `risk_signals` parameter, encodings, encrypt-then-hash-then-sign, new §6.2). Add **Clarified** items under Introduction (§4.2 and the diagrams in §7) and Default risk profile, and a **Breaking** item under Log Module (the Wallet stores `risk_signals`).
- [ ] **Final sweep**
  - Run: `rg -n 'risk_signals. (claim|proof claim|device-signed element)|(entire|plaintext|^A) `risk_signals` array|`risk_signals` value is an encrypted|decrypt the `risk_signals`|no separate hash' docs -g '!changelog.md'`
  - Expected: no output. The changelog is excluded because it describes the old claim by name. The metadata member `risk_signals` (an enumeration in credential metadata, e.g. Risk Signals §4.1 step 3) is not matched and stays.
  - Run: `rg -c 'risk_signals_integrity' docs`. Expected: hits in risk-signals, core, verify and changelog.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "changelog: detached risk signals (#16)" -- docs/changelog.md`