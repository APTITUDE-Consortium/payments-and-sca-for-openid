# PaSO: Signal Set from Profiles Only, Profiles as a Compatibility Condition, Status `unsupported` — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: medium change (Risk Signals, Registry, Default profile; small touches elsewhere) · Origin: [issue #17](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/17) and [issue #20](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/20)

## Intent

Two gaps make "required" signals weak:

- **The signal set is open-ended (#17).** An issuer can enumerate extra signal types or tighten constraints in its metadata (Risk Signals §4.1 step 3), and a Relying Party can send risk configuration with each ad-hoc request. A Wallet cannot know in advance what it must implement, users cannot be told what is collected, and certification cannot cover it.
- **Not implementing a signal costs nothing (#20).** A Wallet may report a required signal it does not implement as `unavailable` (§4.2), and `unavailable` also covers a device that cannot provide the signal at all. A permanent capability gap and a situational failure look the same.

The fix: the effective signal set comes from referenced profiles only. A Wallet implements profiles as a whole, and an entry that references a profile the Wallet does not implement is not compatible. A new status `unsupported` reports device capability gaps, and the Authorizing Party can check it against Device Basics.

## Goals

- The effective signal set is the union of the referenced profiles. No enumeration adds a signal type or changes `required` or `max_age`.
- Ad-hoc metadata carries no risk signal configuration. Profiles for ad-hoc types come from the signed credential metadata.
- A Wallet that does not implement a referenced profile treats the entry as not compatible. "Not implemented" is never a status.
- `unsupported` is defined precisely, with the edge cases classified, and profiles that can yield it include Device Basics.

## Non-goals

- **A governance body for SCA profiles** (#17 point 3). The compatibility rule already makes profiles that Wallets do not implement unusable; who designates profiles is for the ecosystem and Wallet certification.
- **Data categories in profiles, for user information at issuance** (#17 point 4). Belongs with #21.
- **Encryption triggers.** The per-type metadata `encrypted` flag stays: it protects signals and does not change what is collected. #15 tracks mandatory encryption.

## Review of the issues

**#17.** The argument holds. Points 1 and 2 are adopted. Point 1 leaves rulebook enumerations open; this design removes them too (*Calls made*). Point 2 says the configuration "comes from the signed credential metadata", but ad-hoc types are by definition not listed there, so the design adds a credential-level member for them.

**#20.** The argument holds, with two corrections:

1. **Proposal 1 needs a defined behaviour.** "Not implementing a signal is a conformance failure and cannot be reported as a status" leaves a Wallet that cannot implement a signal with no permitted envelope, and the Authorizing Party cannot detect non-implementation anyway. The enforceable form is an entry-compatibility condition (Core §7.5): the user sees that this Wallet cannot be used for the entry, and a newer entry can fall back to an older one. Its scope is only closed once #17 makes profiles the only source.
2. **`unsupported` needs a classification and a cross-check.** It is self-asserted. Without precise cases, implementations diverge; without Device Basics, the Authorizing Party cannot tell a real capability gap from a Wallet hiding a signal.

## Approaches considered

- **Chosen: profile implementation as a compatibility condition.** Enforceable by the Wallet's own processing, consistent with rulebooks that have a Static Presentation section.
- **Rejected: conformance statement only (#20 as written).** No wire behaviour; certification is the only check.
- **Rejected: keep `unavailable` for unimplemented signals and add `unsupported`.** The loophole stays.
- **Rejected for ad-hoc types: no risk signals at all.** Ad-hoc types serve bank logins and limit changes, which need risk signals as much as payments.

## Design

### Signal set resolution (Risk Signals §3.1, §4.1)

1. Collect the referenced profiles:
   - `risk_signal_profiles` of the type in the signed credential metadata;
   - the profiles the Transaction Data Type Rulebook references, where the Wallet implements it;
   - for an entry with valid ad-hoc metadata, `adhoc_risk_signal_profiles` of the signed credential metadata JWT, a new member of `credential_metadata` next to `adhoc_metadata_clients`.
2. Union the entries: `required` is the OR, `max_age` the minimum.

Step 3 (enumerations) is removed. Neither metadata, nor a rulebook, nor ad-hoc metadata can add a signal type or change a constraint. A different signal set requires a different profile. Risk members in ad-hoc metadata are ignored as unrecognised parameters.

### Implementation as a compatibility condition (Risk Signals §4.2)

A Wallet **implements** a profile when it has the profile's contents built in and implements every signal type it declares, required or optional. When the effective signal set derives from a profile the Wallet does not implement, the entry is not compatible with the credential. The Wallet **SHALL NOT** report a status for a signal type it does not implement.

### Status (Risk Signals §2.2, §2.3, §6)

| Status | Meaning |
|---|---|
| `ok` | Measured; `value` present. |
| `unsupported` | The device or OS cannot provide the signal at all: hardware absent, no platform API in this OS version, or not every required member of the value obtainable. Stable for the device and OS version. |
| `unavailable` | The device can provide it, but no measurement was obtained in this transaction: no fix, sensor error, transient platform failure, aged-out measurement. |
| `denied` | A permission was refused, including a capability the user switched off for all apps (e.g. location services off). |

`unsupported` **SHALL NOT** be reported because of the Wallet application's own configuration, such as a permission it does not declare. Well-formedness (§6 check 3) accepts the new value.

### Registry

- Measured signals: `unavailable`, `unsupported` or `denied`. Device-fact: `unsupported` where the platform does not expose the values, `unavailable` for a transient failure, never `denied`. Transaction-fact: `ok` only.
- A profile that includes a measured or device-fact type **SHOULD** include Device Basics, because `unsupported` can only be assessed against the device and OS version. This generalises §2.4's existing rule.
- §2.3: a device without a gyroscope reports Device Motion as `unsupported`. §2.4: no observation member exposed → `unsupported`.

### Default profile

§2 lists `unsupported` among the non-`ok` statuses and points to another profile, not an enumeration, for a tighter bound. §3 adds the adoption consequence that Wallets which do not implement the profile cannot use the type, and the screen capture note uses `unsupported`.

## Changes

1. **`paso-proof-risk-signals.md`**: §2.2, §2.3, §3.1, §4.1, §4.2, §6 check 3; Annex A.4, A.6, A.7 (the baseline profile of A.7 gains Device Basics, so that it meets the new Registry SHOULD).
2. **`paso-proof-risk-signal-registry.md`**: §2 kinds, §2.3, §2.4.
3. **`docs/rulebooks/risk_profiles/Default.md`**: §2, §3.
4. **`paso-proof-verify.md`**: §3 step 6 resolution sentence.
5. **`paso-core.md`**: §5.5 Attestation Provider obligation (no "risk signals" enumeration).
6. **`paso-proof-metadata.md`**: Annex A.7 shows `adhoc_risk_signal_profiles`; the references gain `[PaSO Risk Signals]`.
7. **`docs/changelog.md`**: enumeration removal is **Breaking** (draft-2 had it); the draft-3 entries on ad-hoc risk configuration are dropped or trimmed; `unsupported`, the compatibility rule and `adhoc_risk_signal_profiles` are added per role and document.

## Calls made (correct if wrong)

- **Rulebooks reference profiles only** (#17 left this open). One mechanism, and "implements a profile" stays the unit a Wallet is certified against. No current rulebook enumerates signals.
- **`adhoc_risk_signal_profiles`** in the signed credential metadata, for types the credential supports only through ad-hoc metadata.
- **Several profiles may still be referenced**, and the union takes the strictest constraint. #17 forbids enumerations, not combining governed profiles.
- **OS-wide switched-off capability is `denied`**, not `unsupported`: it is the user's choice.
- **Partial capability is `unsupported`** where a required member of the value cannot be obtained.

## Open points

- **Profile designation.** Which profiles Wallets are expected to implement (#17 point 3) is left to ecosystem governance and Wallet certification.
- **Data categories** (#17 point 4) move to #21.
