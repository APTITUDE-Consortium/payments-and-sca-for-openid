# PaSO: Wallet Version as a Device Basics Member — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: small change · Origin: [issue #27](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/27) · Builds on: `2026-12-15-paso-risk-signals-detached-design.md` (#16)

## Intent

Core §6.1 requires `wallet_instance_version` in every holder binding proof. The Relying Party can read it, has no use for it, and, combined with other request data, it helps narrow down the user's device. The issuer, by contrast, can use the version as a fraud signal; for example, a step down to an older version under the same App Vendor ID can indicate an attack. Data that only the issuer needs should reach only the issuer.

The version therefore leaves the proof and becomes a member of the existing Device Basics risk signal. Where encryption applies (as under the Default risk profile), only the issuer can read it.

## Goals

- `wallet_instance_version` is no longer an SCA response claim.
- Device Basics (`urn:paso:risk:global:device_basics:1`) gains a required member `wallet_version`.
- The Wallet keeps the version in its own log, so that replay of a static presentation (Log §5) still works.

## Non-goals

- **Mandatory encryption.** It is tracked separately. Until it lands, a plaintext container exposes `wallet_version` to the Relying Party, as it already exposes the other Device Basics members.
- **Platform or Wallet product identifiers** in the signal (see the calls below).
- **Changes to profiles.** The Default profile already requires Device Basics.

## Approaches considered

- **Chosen (by the user): a new member of Device Basics, with the type URN kept at `:1`.** PaSO is still a draft, so the immutability rule for published signal types (Risk Signals §2.1) is not applied to this change.
- **Rejected: a new signal type** such as `urn:paso:risk:global:wallet_version:1`. It would be one more entry for every profile to list, for a value that belongs with the other device facts.
- **Rejected: `device_basics:2`.** It would be correct under the immutability rule, but in a draft it only adds churn.

## Changes

1. **`paso-proof-risk-signal-registry.md`**
   - **§2 intro, device-fact bullet:** "report a property of the device platform" becomes "report a property of the device platform or of the Wallet application".
   - **§2.5:** add the row `wallet_version` | yes | the version of the Wallet application that produces the presentation, as the Wallet application itself declares it (e.g. `4.1.2`). The "as provided by the platform" sentence applies to the four platform members. Add a paragraph: the members together narrow down the device, so an ecosystem that requires this signal for a transaction data type used in a third-party flow **SHOULD** require encryption per [PaSO Risk Signals] Section 7, mirroring §2.6.
2. **`paso-core.md`:** remove the `wallet_instance_version` row from the §6.1 and §6.3 tables, and the line from the A.2 and A.3 examples. The `risk_signals_integrity` values are unaffected, because the example containers do not contain Device Basics.
3. **`paso-proof-log.md`:** §3 gains item 5, "**The version** of the Wallet application that produced the presentation". In §5, "the Wallet version identified by `wallet_instance_version`" becomes "the Wallet version recorded for the transaction (Section 3)".
4. **`docs/index.md` l.107:** the holder binding proof list ends with "the locale that was actually shown to the user", without "and the wallet's version".
5. **`docs/changelog.md`:**
   - Wallet — Breaking: stop sending `wallet_instance_version`; report `wallet_version` in Device Basics; record the version in the log.
   - Authorizing Party — Breaking: the Wallet version is no longer in the proof; read it from Device Basics where a profile requires that signal.
   - Per document: Core (Breaking), Risk Signal Registry (Breaking: new required member of `device_basics:1`), Log Module (Breaking: the Wallet stores its version).
   - Reword l.156, which names `wallet_instance_version` as the source of the version for replay, to point to the version recorded in the log. l.27 stays: it says replay reproduces "your Wallet version's presentation", which remains true.

## Calls made (correct if wrong)

- **The member is named `wallet_version`.** It is a plain version string, without the platform or an application identifier. `os_name` already gives the platform, and the issuer knows which Wallet it issued the credential into.
- **The member is required.** A Wallet always knows its own version, so it is never `unavailable` on its own.
- **A SHOULD-encrypt sentence for Device Basics** in third-party flows, like the one for App Vendor ID.
- **The log always records the version,** whether or not a profile requires Device Basics, because replay needs it in every case.
- **The Device Basics URN stays at `:1`,** at the user's direction (still in draft). The changelog records the new member as Breaking.