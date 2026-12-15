# PaSO: Always Encrypt Risk Signals to the Authorizing Party — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: medium change (Risk Signals, Registry, Default profile, Verify, Core examples; small touches elsewhere) · Origin: [issue #15](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/15)

## Intent

Encryption of risk signals is optional today. It is required only where a Transaction Data Type Rulebook, an `encrypted` flag in the metadata, or an `encrypted` member of a referenced profile mandates it (Risk Signals §7.2). Otherwise a Relying Party in a third-party flow reads location, call activity and device data in plaintext. Whether a user's data is protected therefore depends on configuration choices made by third parties.

A plaintext container is also exposed in the first-party flow. Anyone holding the retained `risk_signals_integrity` can confirm a guessed signal set, such as a location, by recomputing the hash (§6.2).

The fix: whenever risk signals are sent, the Wallet encrypts them to a key that the Attestation Provider publishes, and only the Authorizing Party holds the matching private key. There is no switch to turn this off.

## Goals

- One rule: whenever the `risk_signals` parameter is present, the container is encrypted per §7.
- Only the Authorizing Party can read the signals: the issuer in a first-party flow, or the party the issuer designates in a third-party flow. The Relying Party never can.
- The Authorizing Party performs every risk-signal check itself, after decryption. There is no split verification and no forwarding to a separate key holder.
- No configuration member can affect encryption.

## Non-goals

- **Which parties may receive risk signals.** The trust anchor for Authorizing Parties is tracked in #22.
- **Correlation through `app_vendor_id` across issuers.** Tracked in #19. Encryption removes the Relying Party as a reader, but the Authorizing Party still sees the value.
- **Per-transaction-data-type keys.** One key set per credential is sufficient (see *Calls made*).

## Review of the issue

The argument holds. Changes to the proposal:

1. **Item 1 is reworded for the current text.** #16 already moved the signals out of the proof into the `risk_signals` parameter, bound by `risk_signals_integrity`. The rule attaches to that parameter.
2. **Item 2: the member is removed, not fixed to `true`.** The metadata `encrypted` flag that §7.2 relies on is not defined in [PaSO Proof Metadata] at all, and it conflicts with §4.1: no member other than the profiles configures risk signals. The profile `encrypted` member is outside the immutable semantic structure (§3.2), so a publisher could drop it without a new profile version.
3. **Item 3: §5 keeps the plaintext serialisation.** §7.4 step 1 encrypts the JSON or CBOR array that §5.1 and §5.2 define. What goes away is the base64url plaintext container.
4. **The recipient is the Authorizing Party, not "the issuer".** The issuer publishes the key, and can publish the key of the Authorizing Party it designates. This closes the gap §6.1 left open, where an Authorizing Party that was not the issuer could not read the signals.

## Approaches considered

- **Chosen: unconditional encryption to a published Authorizing Party key.** One rule, no configuration, and the Authorizing Party does all the checks.
- **Rejected: keep the triggers and make the profile `encrypted` default `true`.** The metadata trigger is still undefined, the profile member is still mutable, and the split verification remains.
- **Rejected: encrypt to the issuer only, with forwarding left out of scope.** An Authorizing Party that is not the issuer could only check integrity and would never see the signals.

## Design

### Encryption rule (Risk Signals §7.1, §7.2, §5)

Whenever the Wallet sends the `risk_signals` parameter, it **SHALL** encrypt the array of envelopes per §7. The container is always the encrypted structure of §7.5. §5.1 and §5.2 define the plaintext serialisation that is encrypted, plus the placement of `risk_signals_integrity`. The trigger list in §7.2 is removed.

### No configuration (Risk Signals §3.3, §4.1, A.6)

The `encrypted` member of profiles and the `encrypted` flag of `transaction_data_types` entries are removed. Where either appears, it is an unrecognised parameter and is ignored, as §4.1 already provides. The last paragraph of §4.1, on encryption for ad-hoc entries, is reduced to where the key comes from.

### Risk signals encryption key (Risk Signals §7.1, §7.3)

"Issuer encryption key" is renamed **risk signals encryption key**. The Attestation Provider publishes one or more such keys in `risk_signals_encryption_keys` of the signed credential metadata.

- An Attestation Provider that references any risk signal profile for the credential **SHALL** publish at least one key. This covers `risk_signal_profiles`, rulebooks it is consistent with, and `adhoc_risk_signal_profiles`.
- It **SHALL** publish only keys whose private key is held by every Authorizing Party for transactions with this credential: the issuer itself in a first-party flow, or the party it designates in a third-party flow.
- The Wallet encrypts to any published key and references its key identifier.
- With no integrity-verified key available, the entry is not compatible. This is unchanged.

### Verification (Risk Signals §6, §6.1; Verify §3 step 6)

The Authorizing Party performs, in order:

1. Check the container against `risk_signals_integrity`. This is unchanged and computed over the container as received.
2. Reject a container that is not an encrypted structure.
3. Decrypt it with the private key the key identifier names; reject if that fails.
4. Check required signals, envelope well-formedness and freshness on the decrypted array.

§6.1 becomes the decryption step. The role of a separate "holder of the issuer decryption key" and the out-of-scope forwarding paragraph are removed. §7.7 keeps the format detection and drops "when encryption is required".

### Retention (Risk Signals §6.2)

The closing caveat about confirming guessed signal sets is replaced. The container is always encrypted with fresh randomness, so the integrity value reveals nothing about the signals.

### Registry and Default profile

- **Registry §2.6:** the SHOULD to require encryption for `app_vendor_id` is replaced by a note. The signals are always encrypted to the Authorizing Party, so a Relying Party cannot use the value for tracking.
- **Default profile §1:** the `encrypted` row is removed.
- **Default profile §3:** the "This profile mandates encryption" bullet is removed, since encryption no longer depends on the profile. "Four consequences" becomes "three".

### Examples

Encrypted examples use fixed example keys: the risk signals encryption key of A.6, plus a fixed ephemeral key and IV. The ciphertexts and integrity values are therefore reproducible. A note states that a Wallet uses a fresh ephemeral key and IV for every container.

- **Risk Signals A.2 and A.3:** show the plaintext array, the encrypted container (JWE for SD-JWT-VC, `COSE_Encrypt` for mdoc) and the recomputed integrity value.
- **A.5:** folded into A.2.
- **A.6:** drops `"encrypted": true`.
- **A.7:** drops its closing paragraph on `encrypted`.
- **Core examples (l. 361–413):** reuse the same construction.

## Changes

1. **`paso-proof-risk-signals.md`**: Abstract/§1.1 where needed; §3.3, §4.1, §5, §5.1, §5.2, §6, §6.1, §6.2, §7.1, §7.2, §7.3, §7.4, §7.7; Annex A.1–A.7.
2. **`paso-proof-risk-signal-registry.md`**: §2.6.
3. **`docs/rulebooks/risk_profiles/Default.md`**: §1, §3.
4. **`paso-proof-verify.md`**: §3 step 6, and any example that shows a plaintext container.
5. **`paso-core.md`**: the risk-signal examples.
6. **`paso-proof-metadata.md`**: any `encrypted` flag or "issuer encryption key" wording, plus the example at l. 537.
7. **`docs/changelog.md`**:
   - **Breaking:** the `encrypted` members are removed, and encryption is now mandatory.
   - The key must be held by the Authorizing Party and is required whenever a profile is referenced.
   - Verification is no longer split.

## Calls made (correct if wrong)

- **`encrypted` is removed, not fixed to `true`.** A member with only one permitted value is noise, and leaving it in suggests it can be configured.
- **One key set per credential, held by every Authorizing Party.** The Wallet cannot know which Authorizing Party will receive the proof, so all published keys must be decryptable by each of them.
- **The Default profile keeps version `1`.** Its signal set is unchanged, and `encrypted` was never part of its semantic structure.
- **The examples use real ciphertexts from fixed keys**, so readers can recompute the integrity values, as the existing examples allow.

## Open points

- **Authorizing Party trust anchor** (#22): who may hold a risk signals encryption key.