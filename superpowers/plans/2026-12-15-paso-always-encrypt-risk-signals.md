# Always Encrypt Risk Signals — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Whenever risk signals are sent, the Wallet encrypts them to a risk signals encryption key that the Attestation Provider publishes. Only the Authorizing Party holds the matching private key, and it performs every risk-signal check after decryption. No configuration member can change this.

**Architecture:** Documentation only, one commit per task:

1. The normative Risk Signals text.
2. Its Annex A examples, with real ciphertexts from published test keys.
3. Core, Metadata and Verify.
4. Registry, Default profile and Introduction.
5. The changelog and a final sweep.

**Tech Stack:** Markdown, MkDocs Material, Mermaid. Example ciphertexts come from `/tmp/paso15-tools/gen.py`, run with `uv run --no-project --with cryptography --with cbor2 python -I`. The script stays outside the repository.

**Spec:** `superpowers/specs/2026-12-15-paso-always-encrypt-risk-signals-design.md`

## Global Constraints

**Names and identifiers, exactly**
- The key is called the **risk signals encryption key**; its private part is the risk signals decryption key, held by the Authorizing Party.
- The metadata member keeps its name, `risk_signals_encryption_keys`.
- The phrases "issuer encryption key", "issuer decryption key" and "holder of the issuer decryption key" disappear everywhere.
- The `encrypted` member is removed from §3.3 and the Default profile. The `encrypted` flag on `transaction_data_types` is removed from §7.2 and A.6. Neither is mentioned as a live option anywhere. §7.2 says that such members are ignored.

**Headings**
- No section is renumbered.
- §6.1 is retitled **Decryption** and §7.2 **Encryption Requirement**.
- Annex A.5 is retitled **Example Keys** and A.6 **Risk Signals Encryption Key (Metadata)**.

**Formats**

| | SD-JWT VC | mdoc |
|---|---|---|
| Container | JWE compact | base64url, without padding, of a CBOR-tagged `COSE_Encrypt` (tag 96, `COSE_Encrypt_Tagged`) |
| Header | `alg`, `enc`, `kid`, `epk`, in that order | content protected header `{1: 3}` (A256GCM); unprotected `{5: IV}` |
| Key agreement | `ECDH-ES` | one recipient: protected `{1: -25}` (ECDH-ES + HKDF-256); unprotected `{-1: <ephemeral COSE_Key>, 4: 'rs-enc-1'}`; empty ciphertext |
| Plaintext | the UTF-8 JSON array of §5.1 | the CBOR array of §5.2 |

The tag is a normative call: an untagged `COSE_Encrypt` and the plaintext CBOR array both begin with a CBOR array, so §7.7 detection needs the tag.

**Example keys (published RFC test vectors)**
- **Risk signals encryption key:** RFC 7518 Appendix C "Bob" key, `kid` `rs-enc-1`:
  - `x` = `weNJy2HscCSM6AEDTDg04biOvhFhyyWvOHQfeF_PxMQ`
  - `y` = `e8lnCO-AlStT-NJVX-crhB7QRYhiix03illJOVAOyck`
  - `d` = `VEmDZpDXXK8p8N0Cndsxs924q6nS1RXFASRl6BfUqdw`
- **Ephemeral key:** RFC 7518 Appendix C "Alice" key:
  - `x` = `gI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0`
  - `y` = `SLW_xSffzlPWrHEVI30DHM_4egVwt3NQqeUD7nMFpps`
  - `d` = `0_NxaRPUMQoAJt50Gz8YiTr8gRTwyEaCumd-MToTmIo`
- **IV:** RFC 7516 Appendix A.1, `48V1_ALb6US04U3b`.
- **Hex forms** for CBOR diagnostic notation:
  - IV `e3c575fc02dbe944b4e14ddb`
  - ephemeral x `808d060082c176eed3e776a4ac598cc8672c1779f974eecc9b03411ca5b9495d`
  - ephemeral y `48b5bfc527dfce53d6ac7115237d031ccff87a0570b77350a9e503ee7305a69b`
- **The decoded JWE protected header**, serialised without whitespace:

  `{"alg":"ECDH-ES","enc":"A256GCM","kid":"rs-enc-1","epk":{"kty":"EC","crv":"P-256","x":"gI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0","y":"SLW_xSffzlPWrHEVI30DHM_4egVwt3NQqeUD7nMFpps"}}`

**Example values**

The values below were computed by the generator. Its built-in asserts check:
- the RFC key vectors;
- the RFC 7518 C Concat KDF vector;
- decryption round trips.

The plaintexts are the unchanged arrays of the current examples; the old integrity values were reproduced before encrypting. Tasks 2 and 3 re-check them.

| Example | Container (`risk_signals`) | `risk_signals_integrity` |
|---|---|---|
| RS A.2 (SD-JWT VC; response_mode + geolocation) | `eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6InJzLWVuYy0xIiwiZXBrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYiLCJ4IjoiZ0kwR0FJTEJkdTdUNTNha3JGbU15R2NzRjNuNWRPN01td05CSEtXNVNWMCIsInkiOiJTTFdfeFNmZnpsUFdySEVWSTMwREhNXzRlZ1Z3dDNOUXFlVUQ3bk1GcHBzIn19..48V1_ALb6US04U3b.gpPQoXowP91a8hd5WrIbijiVgw2zn22wZP2MOrHmFzVFbea29IFAk-u0OovdO7QHlvI3MYIT5doF44ObLLsjsjuWkbmbHrG1UK49TaQ2_EWDZZ4MJQo8sNTCtvgeug019rI0-XT3-mv3zaBVh7gSvHsP2xlrH1Bp2d-VUieROGcrjqK3eycZj3HEjNwCd6hZ2v7pOZKpSHCp4FjkCS7BcuoG_TQWx8hTOTJT77DXjW51GBCAmssnZQpG4kyAPRPtaAaPTIBPBqVmsRE6oI4jw4NALxccKzJoC8SRUrnS1MZxoUWahLjbaxaasGfsskENl3D0VFOm9-8FInzttFaurpNgSef3IHuuwPw20yC6tj--b6bf.ZiMiXVRWnIijqYMdHZQlUQ` | `sha256-DbkJzZQkrbJgxzMUUGmYiZV00YSkAeCD9iRLZIcgb5w=` |
| RS A.3 (mdoc; geolocation) | `2GCEQ6EBA6EFTOPFdfwC2-lEtOFN21ia0WZpMwRH_AbhoANis4Y6JR38GHBx8rj8WdX4fnU-hDsrVdRCe-DBCGwkYoHQI_0SXoijIiwng-nCs3fxkAVV2x6R7Y0zqNfeN06RpB24SR2kYeKENcc4dpiRKImefUh-xEM6abVBV9sDNFsgkD1NP-4cbdX9m7Rpdp975ub44cVNyMCUct9Nnm-38URl1YXFTRuDQsZQAqguZoGDRKEBOBiiIKQBAiABIVgggI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0iWCBItb_FJ9_OU9ascRUjfQMcz_h6BXC3c1Cp5QPucwWmmwRIcnMtZW5jLTFA` | `sha256-9O1GAfyzQc/Lvpze9JE0QYpPsuAblYXIDuZZJP6gRFY=` |
| Core A.2 (SD-JWT VC; response_mode) | `eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6InJzLWVuYy0xIiwiZXBrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYiLCJ4IjoiZ0kwR0FJTEJkdTdUNTNha3JGbU15R2NzRjNuNWRPN01td05CSEtXNVNWMCIsInkiOiJTTFdfeFNmZnpsUFdySEVWSTMwREhNXzRlZ1Z3dDNOUXFlVUQ3bk1GcHBzIn19..48V1_ALb6US04U3b.gpPQoXowP91a8hd5WrIbijiVgw2zn22wZP2MOrHmFzVFbea29IFAk-u0OovdO7QHlvI3MYIT5doF44ObLLsjsjuWkbmbHrG1UK49TaQ2_EWDZZ4MJQo8sNTCtvgeug019rI0-XT3-mv3zaBVh7gSvHsP2xlrH1Bp2d-VUieRSQ.1Ao3Ank-lhV2efytek1Vow` | `sha256-PihCz1wjcXo4PccM48BBLu6aODLmcFnKNmjfB9UmrjQ=` |
| Core A.3 (mdoc; response_mode) | `2GCEQ6EBA6EFTOPFdfwC2-lEtOFN21h_0WZpMwRH_AbnoANis4Y6JR38GHBx8rj8WdX4fnU-kTs3SdRPafH3Cm16NteCIPIRV4eyJDwdhsLX9TPxlhpTwQOU9Os2zNzfOEWXrnTuYA-2YfaDItsxfIWVMp2Xq059wV6zTJx3h_dEsuxtliVXl2PIIuuTz_hOuFhBl3SNCoGDRKEBOBiiIKQBAiABIVgggI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0iWCBItb_FJ9_OU9ascRUjfQMcz_h6BXC3c1Cp5QPucwWmmwRIcnMtZW5jLTFA` | `sha256-OEx7Qz8lECiLrBHIXd5w8w9RPuHNdNj27W/P9kyaTEU=` |

**Commands**
- **Check command** (Tasks 2 and 3) prints the integrity value of a container:

  `python3 -I -c 'import sys,hashlib,base64; s=sys.argv[1]; print("sha256-"+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())' '<container>'`
- **Build check** (after every task): `.venv/bin/mkdocs build --strict -d /tmp/paso-site` exits 0.

**Files that change** (only these):
- `docs/specifications/proof/paso-proof-risk-signals.md`
- `docs/specifications/paso-core.md`
- `docs/specifications/proof/paso-proof-metadata.md`
- `docs/specifications/proof/paso-proof-verify.md`
- `docs/specifications/proof/paso-proof-risk-signal-registry.md`
- `docs/rulebooks/risk_profiles/Default.md`
- `docs/index.md`
- `docs/changelog.md`

## Review Focus

- **A stale `encrypted: false` in old metadata or a profile.** The Wallet still encrypts; the member is ignored. §7.2 must say so explicitly, not only through §4.1's general rule (Task 1).
- **No key published.** The Wallet must never fall back to plaintext; the entry is not compatible (§7.3, unchanged). The Attestation Provider duty to publish a key whenever it references a profile closes the gap from the other side (Task 1; changelog Task 5).
- **An Authorizing Party that lacks the private key for the `kid`, or whose decryption fails.** It rejects the transaction rather than skipping checks 2 to 4. This must be worded the same in Risk Signals §6.1 and Verify step 6 (Tasks 1 and 3).
- **Plaintext vs. encrypted detection for mdoc.** The tag-96 rule in §7.5.2 and §7.7 is the only way to tell them apart (Task 1).
- **Fixed ephemeral key and IV in the examples read as allowed.** §7.4 requires a fresh ephemeral key and IV for every container. A.5 states that the examples reuse them only to be reproducible, and that the examples therefore share a keystream (Tasks 1 and 2).
- **Re-verification after deletion of the container.** The §6.2 rewrite keeps the rule that step 6 is not repeated (Task 1).

---

### Task 1: Risk Signals — normative text

**Files:** Modify `docs/specifications/proof/paso-proof-risk-signals.md`, lines 1–312 only (up to the end of §8).

**Interfaces:** Produces the terms every later task uses: "risk signals encryption key", §6.1 **Decryption**, §7.2 **Encryption Requirement**, and `COSE_Encrypt_Tagged`.

- [ ] **RED.** Regenerate `/tmp/rs-norm.md` with `head -312 <file>`, then count, in this order:
  - `| \`encrypted\``
  - `When encryption is required`
  - `issuer encryption key`
  - `issuer decryption key`
  - `Encryption Trigger`
  - `MAY** be required to be encrypted`
  - `Where the container was not encrypted`
  - `risk signals encryption key`
  - `COSE_Encrypt_Tagged`
  - `### 6.1 Decryption`
  - `decoded array`

  Expected: `1 4 3 2 1 1 1 0 0 0 1`.
- [ ] **Abstract.** After "bound to the holder binding proof by an integrity value", insert ", encrypted so that only the Authorizing Party can read them,".
- [ ] **§3.3.** Delete the `encrypted` row.
- [ ] **§4.1, last paragraph.** Replace it with: "For an entry with ad-hoc metadata, the risk signals encryption key is obtained from the signed credential metadata per Section 7.3."
- [ ] **§5.**
  - The `risk_signals` bullet: the value is "the risk signals container: the encrypted structure of Section 7.5, which encrypts the array of signal envelopes (Section 2.2) serialised as defined for the credential format in Sections 5.1 and 5.2".
  - The build-order paragraph becomes: "build the envelope array, serialise it per Section 5.1 or 5.2, encrypt it per Section 7, compute `risk_signals_integrity` over the resulting container, and only then produce the holder binding proof signature".
  - Delete the closing paragraph "When encryption is required …".
- [ ] **§5.1.** "the risk signals container **SHALL** be the base64url encoding … of the UTF-8 JSON serialisation" becomes "the plaintext encrypted into the risk signals container **SHALL** be the UTF-8 JSON serialisation of the array of envelopes". The `risk_signals_integrity` placement is unchanged.
- [ ] **§5.2.** Change the container sentence the same way: "the plaintext encrypted into the risk signals container **SHALL** be the CBOR encoding of the array of envelope maps". "In the container, each envelope" becomes "In the plaintext, each envelope".
- [ ] **§6 intro.** Replace the encryption sentence with: "Check 1 applies to the container as received. The Authorizing Party then decrypts the container per Section 6.1, and checks 2 to 4 apply to the decrypted array."
  - In check 1, the last sentence becomes "The following checks apply to the array decrypted from the container (Section 6.1)."
  - In check 2, "decoded array" becomes "decrypted array".
- [ ] **§6.1.** Retitle it **Decryption** and replace its body with three paragraphs:
  1. After check 1, the Authorizing Party **SHALL** verify that the container is an encrypted structure (Section 7.5) and **SHALL** reject a plaintext container (Section 7.7).
  2. It **SHALL** decrypt the container with the private key of the risk signals encryption key identified by the structure's key identifier (Section 7.3). If it holds no such key, or decryption fails, it **SHALL** reject the transaction.
  3. Through `risk_signals_integrity`, the holder binding proof signature covers the ciphertext and binds it to the transaction.

  The separate key holder and the out-of-scope forwarding paragraph are gone.
- [ ] **§6.2.** Keep every sentence up to "How long the container is retained is Authorizing Party policy." Replace the last paragraph with: "The container is encrypted with a fresh ephemeral key and initialisation vector (Section 7.4), so a party holding only the retained integrity value cannot confirm a guessed signal set by recomputing it."
- [ ] **§7.1.** Replace it with:

  > The Wallet **SHALL** encrypt the risk signals so that only the Authorizing Party can read them. A Relying Party forwarding the proof package in a third-party flow ([PaSO Core] Section 3) cannot read the user's device and behavioral data, and a party holding only the retained integrity value learns nothing about it. The Wallet encrypts the entire array of envelopes to a risk signals encryption key that the Attestation Provider publishes for the Authorizing Party (Section 7.3).
- [ ] **§7.2.** Retitle it **Encryption Requirement** and replace its body with:

  > Whenever the Wallet sends the `risk_signals` parameter, it **SHALL** encrypt the array of envelopes per this section. No Transaction Data Type Rulebook, credential metadata member, or risk signal profile can relax this requirement. A member that purports to configure encryption, such as an `encrypted` member of a profile or of a `transaction_data_types` entry, is an unrecognised parameter and is ignored. Encryption applies to the entire array of envelopes; individual signals are not encrypted separately.
- [ ] **§7.3.** Use "risk signals encryption key" throughout and keep the source rules (signed credential metadata JWT, Type Metadata equal-integrity, non-verified = absent). Add after the format bullets:
  - An Attestation Provider that references a risk signal profile for the credential **SHALL** publish at least one risk signals encryption key. A profile counts as referenced through `risk_signal_profiles` of any `transaction_data_types` entry, through the rulebook of a published type, or through `adhoc_risk_signal_profiles`.
  - It **SHALL** publish only keys whose private key is held by the Authorizing Party for transactions with this credential. In a first-party flow that is the Attestation Provider itself. In a third-party flow it is the Authorizing Party it designates. Where transactions with the credential may be authorized by more than one Authorizing Party, each **SHALL** hold the private key of every published key, because the Wallet cannot know which one will receive the proof package.

  The last paragraph drops its "If encryption is required and" opening: "If no integrity-verified risk signals encryption key is available, the Wallet **SHALL NOT** send the risk signals in plaintext …"
- [ ] **§7.4, step 2.** Becomes: "Encrypt it to the selected risk signals encryption key, using a fresh ephemeral key and a fresh initialisation vector for every container, producing a single encrypted structure."
- [ ] **§7.5.1.** "**SHALL** be a [JWE] in compact serialization." Drop "instead of the encoded array of Section 5.1". The protected header **SHALL** include `alg`, `enc`, `kid` and `epk`.
- [ ] **§7.5.2.** The container **SHALL** be the base64url encoding, without padding, of a `COSE_Encrypt_Tagged` structure (CBOR tag 96) per [RFC9052], with one recipient that carries the ephemeral key and the key identifier. The COSE headers **SHALL** identify the key and the algorithms.
- [ ] **§7.6.**
  - "The Wallet and the decryptor" becomes "The Wallet and the Authorizing Party".
  - The mdoc bullet becomes: "`ECDH-ES + HKDF-256` key agreement (COSE algorithm `-25`) using the `P-256` curve, with `A256GCM` content encryption (COSE algorithm `3`), per [RFC9052] and [RFC9053]".
  - Add an [RFC9053] row to §8.
- [ ] **§7.7.** Replace it with:

  > The Authorizing Party **SHALL** expect the risk signals container to be an encrypted structure: a [JWE] compact serialization for [SD-JWT-VC], or a base64url-encoded `COSE_Encrypt_Tagged` for [mdoc]. For [SD-JWT-VC], a JWE compact serialization has five dot-separated segments. For [mdoc], the decoded container begins with CBOR tag 96. A container that is not an encrypted structure **SHALL** be rejected (Section 6.1).
- [ ] **GREEN.** Rerun the RED counts. Expected: `0 0 0 0 0 0 0 ≥3 ≥2 1 0`.
- [ ] **No stale wording.** `rg -n 'encryption (is|was) required|holder of the|decryptor' /tmp/rs-norm.md` returns no output. Then run the build check.
- [ ] **Commit:** `git commit -m "risk signals: always encrypt to the Authorizing Party, no encrypted flag, decryption step (#15)" -- docs/specifications/proof/paso-proof-risk-signals.md`

### Task 2: Risk Signals — Annex A

**Files:** Modify `docs/specifications/proof/paso-proof-risk-signals.md`, Annex A only.

**Interfaces:** Consumes the Task 1 terms and the example values of Global Constraints. Produces the A.5 key listing and the A.6 key that Task 3 copies into the Metadata module.

- [ ] **RED.** Count, in this order:
  - `issuer-enc-1`
  - `f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU`
  - `"encrypted": true`
  - `qZDcmxtd7C9tCLvyYyHsU7j6B4olqRvFRtnNqerYx/E=`
  - `m8xwQYkqEtRT2NK+gX2flaHW0jnNti3NB9nKE5izfSA=`
  - `JepMjMaDx2fXLtOUaTi2bk+QaurXMl3jBG5iCDUDOkA=`
  - `Neither profile sets`
  - `### A.5 Encrypted Risk Signals Container`

  Expected: `2 1 1 1 1 1 1 1`.
- [ ] **A.1.** The closing sentence becomes "The Wallet serialises such an array and encrypts it; the container is the resulting encrypted structure (A.2, A.3)."
- [ ] **A.2.** Keep the plaintext array.
  - The paragraph after it: the Wallet serialises the array as JSON without whitespace, with members in the order shown, and encrypts it as a JWE (Section 7.5.1) to the risk signals encryption key of A.6, with the example ephemeral key and IV of A.5.
  - Show the decoded protected header from Global Constraints, pretty-printed.
  - The Authorization Response uses the RS A.2 container, and the KB-JWT uses `sha256-DbkJzZQkrbJgxzMUUGmYiZV00YSkAeCD9iRLZIcgb5w=`.
  - The closing paragraph says the integrity value is computed over the JWE compact string exactly as transmitted, before and independent of decryption.
- [ ] **A.3.** Keep the plaintext CBOR array and its encoding sentence, reworded as the plaintext that is encrypted.
  - Add the `COSE_Encrypt_Tagged` structure in CBOR diagnostic notation, using the hex values from Global Constraints and abbreviating only the ciphertext as `h'd16669330447fc06…'`:

    ```cbor-diag
    96([
      << { 1: 3 } >>,
      { 5: h'e3c575fc02dbe944b4e14ddb' },
      h'd16669330447fc06…',
      [ [ << { 1: -25 } >>,
          { -1: { 1: 2, -1: 1, -2: h'808d…495d', -3: h'48b5…a69b' }, 4: 'rs-enc-1' },
          h'' ] ]
    ])
    ```

    Write the x and y bytes in full.
  - The Authorization Response uses the RS A.3 container, and the DeviceSigned namespace uses `sha256-9O1GAfyzQc/Lvpze9JE0QYpPsuAblYXIDuZZJP6gRFY=`.
- [ ] **A.5.** Retitle it **Example Keys** and replace its body:
  - A table with the risk signals encryption key (`kid` `rs-enc-1`; x, y, d), the ephemeral key (x, y, d) and the IV.
  - A sentence citing RFC 7518 Appendix C and RFC 7516 Appendix A.1.
  - A note: "The examples reuse one ephemeral key and IV so that readers can reproduce the containers and integrity values. All JWE examples therefore share one keystream, and so do all `COSE_Encrypt_Tagged` examples. A Wallet **SHALL** use a fresh ephemeral key and IV for every container (Section 7.4)."
  - Cite RFC 7516 Appendix A.1 as "[JWE] Appendix A.1", and RFC 7518 Appendix C as "[RFC7518] Appendix C". Both references already exist in §8.
- [ ] **A.6.** Retitle it **Risk Signals Encryption Key (Metadata)**.
  - The intro: "A `transaction_data_types` entry that references a profile, with the risk signals encryption key that the Attestation Provider publishes for its Authorizing Party in the signed credential metadata (per [PaSO Proof Metadata], Section 7.3)".
  - Delete `"encrypted": true`. The JWK becomes Bob's x and y with `kid` `rs-enc-1`; `use` and `alg` are unchanged.
- [ ] **A.7.** Replace the last paragraph with: "The Authorizing Party decrypts the container (Section 6.1) and verifies each resolved signal against this table."
- [ ] **GREEN.**
  - Rerun the RED counts. Expected: `0 0 0 0 0 0 0 0`.
  - `grep -cF` gives 1 each for `DbkJzZQkrbJgxzMUUGmYiZV00YSkAeCD9iRLZIcgb5w=`, `9O1GAfyzQc/Lvpze9JE0QYpPsuAblYXIDuZZJP6gRFY=` and `### A.5 Example Keys`.
  - `grep -c 'rs-enc-1'` is at least 4.
  - Run the check command on each new container as written in the file. It prints the matching integrity value.
  - Reproduce the containers from the pre-change plaintexts. Write `git show cef9d0c:docs/specifications/proof/paso-proof-risk-signals.md` and `git show cef9d0c:docs/specifications/paso-core.md` to `/tmp/paso15-tools/base-rs.md` and `/tmp/paso15-tools/base-core.md`. Run `uv run --no-project --with cryptography --with cbor2 python -I /tmp/paso15-tools/gen.py /tmp/paso15-tools/base-rs.md /tmp/paso15-tools/base-core.md`. It exits 0, and its RS A.2 and RS A.3 `container:` lines equal the containers in the file. (`cef9d0c` is the design commit, the last commit before Task 1.)
  - Run the build check.
- [ ] **Commit:** `git commit -m "risk signals: encrypted example containers, example keys, no encrypted flag (#15)" -- docs/specifications/proof/paso-proof-risk-signals.md`

### Task 3: Core, Metadata, Verify

**Files:**
- `docs/specifications/paso-core.md`: §5.5 and Annex A.2, A.3
- `docs/specifications/proof/paso-proof-metadata.md`: Annex A.7
- `docs/specifications/proof/paso-proof-verify.md`: §3 step 6

**Interfaces:** Consumes the Core example values, the A.6 key, and the §6.1 wording from Task 1.

- [ ] **RED.** Count, in this order:
  - In Core: `and encryption that the rulebook requires`, and the regex `I4AeOVrA9kkSF6|3VAWelU0hmbCUSkr`.
  - In Metadata: the regex `f83OJ3D2|issuer-enc-1`.
  - In Verify: `When encryption is required`.

  Expected: `1 2 2 1`.
- [ ] **Core §5.5.** "any risk signal profiles and encryption that the rulebook requires" becomes "any risk signal profiles that the rulebook references".
- [ ] **Core A.2.**
  - `risk_signals_integrity` becomes `sha256-PihCz1wjcXo4PccM48BBLu6aODLmcFnKNmjfB9UmrjQ=`, and `risk_signals` becomes the Core A.2 container.
  - The closing paragraph: "The `risk_signals` value is a JWE that encrypts an array containing the `response_mode` envelope, serialised as JSON without whitespace, to the risk signals encryption key of [PaSO Risk Signals] Annex A.6, constructed as in its Annex A.2. `risk_signals_integrity` is the [W3C.SRI] integrity value of the JWE compact string."
- [ ] **Core A.3.** Use `sha256-OEx7Qz8lECiLrBHIXd5w8w9RPuHNdNj27W/P9kyaTEU=` and the Core A.3 container. The closing paragraph mirrors A.2: a base64url `COSE_Encrypt_Tagged` that encrypts the CBOR array, constructed as in [PaSO Risk Signals] Annex A.3.
- [ ] **Metadata A.7.**
  - In the intro, "and the issuer's `risk_signals_encryption_keys`" becomes "and the `risk_signals_encryption_keys` of its Authorizing Party ([PaSO Risk Signals] Section 7.3)".
  - The JWK becomes the A.6 key: Bob's x and y, `kid` `rs-enc-1`.
- [ ] **Verify step 6.**
  - In the container integrity bullet, the last sentence becomes "The checks below apply to the array decrypted from that value."
  - Insert a new second bullet: "Verify that the risk signals container is an encrypted structure, rejecting a plaintext container, and decrypt it with the private risk signals encryption key that its key identifier names, per [PaSO Risk Signals] Section 6.1. Reject if no such key is held or decryption fails."
  - "present in the decoded array" becomes "present in the decrypted array".
  - Delete the last bullet ("When encryption is required …").
- [ ] **GREEN.**
  - Rerun the RED counts. Expected: `0 0 0 0`.
  - Run the check command on both Core containers. It prints `PihC…` and `OEx7…`.
  - `rg -n 'decoded array|issuer decryption' docs/specifications/proof/paso-proof-verify.md docs/specifications/paso-core.md` returns no output.
  - Run the build check.
- [ ] **Commit:** `git commit -m "core, metadata, verify: encrypted risk signals examples, decryption step (#15)" -- docs/specifications/paso-core.md docs/specifications/proof/paso-proof-metadata.md docs/specifications/proof/paso-proof-verify.md`

### Task 4: Registry, Default profile, Introduction

**Files:**
- `docs/specifications/proof/paso-proof-risk-signal-registry.md`: §2.5 (l. 115) and §2.6 (l. 130)
- `docs/rulebooks/risk_profiles/Default.md`: §1 and §3
- `docs/index.md`: l. 245

- [ ] **RED.** Count, in this order:
  - In the Registry: `**SHOULD** require encryption`.
  - In the Default profile: `` `encrypted` ``.
  - In the Introduction: `risk_signals beside it, optionally encrypted`.

  Expected: `2 2 1`.
- [ ] **Registry l. 115 (§2.5).** Replace the sentence "An ecosystem that includes this signal type … **SHOULD** require encryption … so that a Relying Party forwarding the proof package cannot use the values to track the user." with: "Risk signals are always encrypted to the Authorizing Party ([PaSO Risk Signals] Section 7), so a Relying Party forwarding the proof package cannot use the values to track the user."
- [ ] **Registry l. 130 (§2.6).** Replace the corresponding sentence with: "Risk signals are always encrypted to the Authorizing Party ([PaSO Risk Signals] Section 7), so a Relying Party forwarding the proof package cannot use the value as a tracking identifier."
- [ ] **Default §1.** Delete the `encrypted` row.
- [ ] **Default §3.** "four consequences" becomes "three consequences", and the "**This profile mandates encryption.**" bullet is deleted. Check `rg -n 'decrypt|encrypt' docs/rulebooks/risk_profiles/Default.md`: no output.
- [ ] **Introduction l. 245.** "risk_signals beside it, optionally encrypted" becomes "risk_signals beside it, encrypted to the authorizing party".
- [ ] **GREEN.**
  - Rerun the RED counts. Expected: `0 0 0`.
  - Run the build check.
  - Open `/tmp/paso-site/index.html` and check that the third-party sequence diagram still renders as a Mermaid block.
- [ ] **Commit:** `git commit -m "registry, default profile, intro: risk signals always encrypted (#15)" -- docs/specifications/proof/paso-proof-risk-signal-registry.md docs/rulebooks/risk_profiles/Default.md docs/index.md`

### Task 5: Changelog and final sweep

**Files:** `docs/changelog.md`

Follow the house style: one tag per item, and links per section.

- [ ] **What to change → Wallet.**
  - Line 32: "or, when encrypted, as a JWE or base64url `COSE_Encrypt`" becomes "always encrypted: a JWE (SD-JWT VC) or a base64url `COSE_Encrypt_Tagged` (mdoc)".
  - Add a **Breaking** item: "Always encrypt the risk signals, to a risk signals encryption key from the signed credential metadata, with a fresh ephemeral key and IV per container; ignore any `encrypted` member ([Risk Signals §7.2, §7.4, §7.5](specifications/proof/paso-proof-risk-signals.md))."
  - Line 40 drops "and encryption requirements".
- [ ] **What to change → Attestation Provider.** Add a **Breaking** item: "Publish `risk_signals_encryption_keys` whenever you reference a risk signal profile, and publish only keys whose private key each Authorizing Party for the credential holds. The `encrypted` flag on `transaction_data_types` is removed ([Risk Signals §7.2, §7.3](specifications/proof/paso-proof-risk-signals.md))."
- [ ] **What to change → Authorizing Party.**
  - Add a **Breaking** item: "Hold the private key of every published risk signals encryption key. Reject a plaintext container, decrypt, then run the risk-signal checks yourself; there is no separate key holder ([Risk Signals §6, §6.1](specifications/proof/paso-proof-risk-signals.md), [Verify §3](specifications/proof/paso-proof-verify.md))."
  - Line 85 drops "and encryption requirements".
- [ ] **What to change → Rulebook authors.** Add a **Breaking** item: "A rulebook no longer requires encryption of risk signals; it is always required ([Risk Signals §7.2](specifications/proof/paso-proof-risk-signals.md))."
- [ ] **Changes by document.**
  - **Introduction:** a **Clarified** item for the diagram label.
  - **Core:** a **Clarified** item for §5.5 and the encrypted examples.
  - **Metadata:** a **Clarified** item for the A.7 example key.
  - **Verify:** a **Breaking** item for step 6 decryption.
  - **Risk Signals:**
    - Line 164: "encoded as a base64url string or an encrypted structure" becomes "always an encrypted structure".
    - Lines 168 and 169 drop "and encryption requirements" and "risk sources" respectively, so they refer only to profiles.
    - Add **Breaking**: "Risk signals are always encrypted, to a risk signals encryption key held by the Authorizing Party. The profile `encrypted` member and the metadata `encrypted` flag are removed, and the `COSE_Encrypt` container is tagged ([Risk Signals §3.3, §7](specifications/proof/paso-proof-risk-signals.md))."
    - Add **Breaking**: "§6.1 is now the decryption step; verification is no longer split with a holder of an issuer decryption key ([Risk Signals §6.1](specifications/proof/paso-proof-risk-signals.md))."
    - Add **New**: "Annex A.5 publishes the example keys, so the encrypted examples can be reproduced ([Risk Signals Annex A](specifications/proof/paso-proof-risk-signals.md))."
  - **Registry:** a **Clarified** item: "Device Basics and App Vendor ID no longer ask ecosystems to require encryption; it is always applied ([Registry §2.5, §2.6](specifications/proof/paso-proof-risk-signal-registry.md))."
  - **Default risk profile:** delete line 197 and add a **Clarified** item: "The `encrypted` member is removed; encryption no longer depends on the profile ([Default](rulebooks/risk_profiles/Default.md))."
- [ ] **Final sweep.**
  - `rg -n 'issuer (en|de)cryption key|holder of the issuer|Encryption Trigger|issuer-enc-1|f83OJ3D2|optionally encrypted|encryption (is|was) required|"encrypted"|\| .encrypted.' docs -g '!changelog.md'`. Expected: no output, except Verify's §4 proof-package envelope ("**SHOULD** encrypt it"), which is a different encryption and stays.
  - `rg -c 'risk signals encryption key' docs`. Expected: hits in risk-signals, verify and changelog.
  - Run the build check.
- [ ] **Commit:** `git commit -m "changelog: risk signals always encrypted (#15)" -- docs/changelog.md`