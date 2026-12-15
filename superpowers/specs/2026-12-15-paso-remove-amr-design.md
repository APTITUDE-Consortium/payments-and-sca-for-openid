# PaSO: Remove `amr`, Anchor Factor Assurance at Issuance — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: small change (several documents) · Origin: [issue #23](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/23)

## Intent

Draft-3 says that `amr` neither establishes nor negates SCA (Core §6.1), yet it made `urn:paso:risk:global:amr:1` a required signal of the Default profile. Registry §2.8 forces a Wallet that implements the type to report `status` `ok`, although the Wallet often cannot tell from the platform whether a biometric or the passcode released the key, or which modality matched. The value is self-asserted, often inferred, invites risk rules on unverified data, and discloses the modality with every transaction.

The factors belong to the credential key, not to the transaction. They are fixed by the Credential Rulebook and can be verified once, at issuance.

## Goals

- `urn:paso:risk:global:amr:1` and its `bio_strong` and `bio_weak` values are removed from the registry, the Default profile and every example.
- The registry states that no signal type should be defined for authentication methods in any domain.
- Core §4.2 requires user authentication for each use of the credential key, and requires the Credential Rulebook to say how the Attestation Provider verifies the holder binding and user authentication requirements at issuance.
- Encoded examples stay correct: every container and `risk_signals_integrity` value is recomputed.

## Non-goals

- **Wallet Unit Attestation and its revocation** (#24). Core names the WUA only as the EUDI instance of a key attestation; normative requirements stay with the Credential Rulebook, as the maintainer comment on #24 suggests.
- **Status `unsupported` and mandatory implementation of profile signals** (#20). This change removes the case that made #20 hard for `amr`; #20 can land after it.
- **Which key attestation format or level** a rulebook names.

## Review of the issue

Points 1, 3 and 4 are adopted as written. Point 2 is adopted with two corrections:

1. **Key attestation does not show the release policy.** OpenID4VCI Appendix D `user_authentication` is "the attack potential resistance of the user authentication methods allowed to access the private keys", an ISO 18045 level. It does not say that each use requires authentication, nor which factor category releases the key. Android key attestation exposes `userAuthType` and `authTimeout`; iOS has no remote attestation of Secure Enclave access control. Core therefore lets the rulebook name the key attestation levels and what the Attestation Provider relies on for the policy itself, such as the Wallet's certification.
2. **"Released only after user authentication" must mean for each use.** The issue names "a validity period after unlocking the device" as a normal release mode. With such a window the user is not authenticated for the transaction being signed. Requiring authentication for each use also removes most of the observability problem: what remains unknown (biometric or passcode fallback, which modality) does not matter for SCA.

## Approaches considered

- **Chosen: remove the type from the registry altogether** and state that no domain should define one. A global type that is unverifiable and often unobservable would be reintroduced through other profiles.
- **Rejected: keep `amr` optional and allow `unavailable` in §2.8.** It fixes the forced value, but keeps an assurance claim in the per-transaction channel.
- **Rejected: name the Wallet Unit Attestation normatively in Core.** It is ecosystem-specific; #24's discussion places it in an attestation or Credential Rulebook.

## Design

### Registry

- §2.8 removed; §2 lists §2.7 as the only transaction-fact signal; `[RFC8176]` reference removed.
- §1.2 gains: the authentication methods are a property of the key, fixed by the Credential Rulebook and verified at issuance (Core §4.2); signal types **SHOULD NOT** be defined for them in any domain.

### Default profile

Seven signals, as in draft-2. The adoption note no longer lists authentication methods among the signals without a permission prompt.

### Core

- §4.2: the requirements **SHALL** require user authentication for each use of the credential key. The Credential Rulebook **SHALL** specify how the Attestation Provider verifies them at issuance, for example through a key attestation ([OID4VCI] Appendix D) with the `key_storage` and `user_authentication` levels it names, and what it relies on where the attestation does not express the release policy. In the EUDI context, the key attestation is that of the Wallet Unit Attestation.
- §6.1: the paragraph below the table covers `response_mode` only, and states that the authentication methods are neither a claim nor a risk signal.
- A.2, A.3: the container holds the `response_mode` envelope only; containers and integrity values recomputed.

### Risk Signals

- A.2: the `amr` envelope is replaced by `response_mode`; container and integrity value recomputed.
- A.4, A.7: the signal added by enumeration and by the ecosystem profile is Device Basics instead of `amr`. Screen capture was not used, because Registry §2.4 asks profiles that include it to include Device Basics too.

### Introduction

§4.1 names the response mode instead of the authentication methods as an example signal. §9.1 says the key is released for each use after user authentication, and that the factors are verified at issuance rather than reported per transaction.

## Changes

1. **`paso-proof-risk-signal-registry.md`**: §1.2, §2 kinds, §2.8 removed, references.
2. **`docs/rulebooks/risk_profiles/Default.md`**: §1, §2, §3.
3. **`paso-core.md`**: §4.2, §6.1, A.2, A.3.
4. **`paso-proof-risk-signals.md`**: Annex A.2, A.4, A.7.
5. **`docs/index.md`**: §4.1, §9.1.
6. **`docs/changelog.md`**: the draft-3 entries that made `amr` required in the Default profile are dropped, since draft-3 is unpublished and the profile is back to its draft-2 signal set. `amr` existed in draft-2, so its removal is **Breaking** for Wallets, Attestation Providers, Authorizing Parties and the Registry, and is listed under *Removed*. The per-use and issuance requirements extend the existing Core §4.2 entries for Rulebook authors and Core.

## Calls made (correct if wrong)

- **Remove from the registry, not just the profile** (issue point 3).
- **Per-use authentication is a SHALL in Core §4.2.** A time window after unlock does not authenticate the user for the transaction.
- **No normative reference to the Wallet Unit Attestation**; it is named as the EUDI example. Consistent with #24.
- **Examples use Device Basics** as the signal added by enumeration.
- **Changelog drops, rather than reverses, the draft-3 Default entries**, per its rule that superseded draft-3 changes are not listed.

## Open points

- **iOS release policy.** Without remote attestation of Secure Enclave access control, the per-use requirement rests on Wallet certification. A Credential Rulebook must say so.
- **#20 ordering.** With `amr` gone, #20 (no `unavailable` for unimplemented signals) no longer forces Wallets to guess an authentication method.