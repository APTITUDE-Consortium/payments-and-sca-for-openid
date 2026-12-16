# PaSO Core

## Abstract

This document specifies the core structures and processing rules for transaction authentication using [OID4VP] and [OID4VCI]. It defines the roles involved, the governance framework for credentials and transaction data types, the holder binding proof structure, and the transaction data processing pipeline. While designed with payments and Strong Customer Authentication in mind, PaSO is applicable to any domain requiring verifiable, user-consented transactions.

## 1 Introduction

### 1.1 Overview

PaSO (Payments and SCA for OpenID) extends [OID4VP] and [OID4VCI] for verifiable, user-consented transactions. More specifically, it defines a framework to allow using wallets as Strong Customer Authentication and payment means in the context of [PSD2]. [OID4VP] defines the `transaction_data` parameter but leaves its processing, display, and proof semantics open. PaSO fills these gaps with a minimum viable set of structures and rules.

This document, PaSO Core, defines:

- the roles participating in a PaSO transaction,
- what Credential Rulebooks and Transaction Data Type Rulebooks are,
- the holder binding proof structure produced by the Wallet,
- the transaction data processing pipeline.

### 1.2 Scope

PaSO Core does not define metadata infrastructure (serving, signing, or discovery of credential metadata), rendering implementations, transaction logging, or trust establishment. These are addressed by other PaSO specifications.

The Wallet and the Attestation Provider are expected to agree on a mechanism to ensure the integrity of the Wallet environment. A common approach is a long-lived wallet unit attestation that is revoked if integrity can no longer be guaranteed.

### 1.3 Requirements Notation

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC2119] and [RFC8174] when, and only when, they are written in all capital letters.

### 1.4 Terminology

| Term                                 | Definition                                                                                                                                                                                                                                                                             |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PaSO Credential                      | A credential used with PaSO. Issued by an Attestation Provider into a Wallet and presented to a Relying Party with transaction data and a holder binding proof.                                                                                                                        |
| Dynamic Linking                      | The cryptographic binding of transaction-specific data to the presentation proof, ensuring that the data the user consented to is tamper-evident and verifiable. In the context of [PSD2] Article 97(2), this specifically requires linking to a specific amount and a specific payee. |
| Strong Customer Authentication (SCA) | Authentication using at least two elements from different categories (knowledge, possession, inherence) that are independent of each other, per [PSD2] Article 97.                                                                                                                     |
| Credential Rulebook                  | A governance document that defines the rules for issuing, displaying, and verifying a credential type. See Section 4.                                                                                                                                                                  |
| Transaction Data Type Rulebook       | A governance document that defines the semantic meaning and structure of a specific transaction data type. See Section 5.                                                                                                                                                              |
| Risk Signal Profile                  | A published governance document that bundles risk signal types — defined in [PaSO Risk Signal Registry] — with a per-signal requirement flag and an optional freshness bound. Referenced by signed credential metadata or a Transaction Data Type Rulebook. See [PaSO Risk Signals] Section 3.                          |
| Authorizing Party                    | The party that receives the proof package from the Relying Party, verifies the transaction, and authorizes the action. See Section 2.                                                                                                                                                  |

## 2 Roles

The following roles participate in PaSO transactions:

- **Attestation Provider**: Defined as the Credential Issuer in [OID4VCI]. Issues PaSO Credentials into the Wallet.
- **Wallet**: Defined as the Wallet in [OID4VP]. Stores PaSO Credentials, processes transaction data, and produces the holder binding proof.
- **Relying Party**: Defined as the Verifier in [OID4VP]. Sends presentation requests containing transaction data and receives the verifiable presentation.
- **Authorizing Party**: The party that ultimately authorizes the transaction. It receives the proof package from the Relying Party and verifies it ([PaSO Proof Verify]). The proof package contains the PaSO presentation and only what is needed to verify it; the Authorizing Party does not receive the presentation request or the presentations of other credentials. The Authorizing Party has a trust relationship with the Attestation Provider and the Relying Party.

## 3 Flows

Two common flow types are expected in the PaSO ecosystem:

- **First-party flow**: A single party fulfils the roles of Attestation Provider, Relying Party, and Authorizing Party. The Wallet presents the PaSO Credential back to the party that issued it.

- **Third-party flow**: The Relying Party is distinct from the Attestation Provider and Authorizing Party. The Wallet presents the PaSO Credential to the Relying Party, which forwards the proof package to the Authorizing Party.

The Relying Party **SHALL** send a signed [OID4VP] Authorization Request (Request Object per [JAR]). The Wallet **SHALL** reject unsigned PaSO presentation requests.

## 4 Credential Rulebooks

### 4.1 Purpose

A Credential Rulebook is a governance document that defines the rules for a specific PaSO Credential type. Every PaSO Credential type **SHOULD** have a Credential Rulebook.

### 4.2 Contents

A Credential Rulebook **MAY** specify:

- The nature of a PaSO Credential and its applicable contexts,
- attribute structures for the PaSO Credential,
- display rules for the credential in the Wallet,
- references to one or more Transaction Data Type Rulebooks,
- policies for Attestation Providers and Relying Parties,
- issuance requirements (e.g., validity period, binding to wallet attestations),
- holder binding and user authentication requirements: how the credential key is protected and which user authentication releases it,
- verification requirements for the Relying Party and Authorizing Party,
- the embedded disclosure policy, if applicable.

Strong Customer Authentication is established by holder binding: the credential key is held in the Wallet's secure cryptographic environment (possession) and released only after user authentication (knowledge or inherence). The Credential Rulebook of a PaSO Credential used for Strong Customer Authentication **SHALL** specify the holder binding and user authentication requirements by which its presentations meet [PSD2] Article 97. These requirements **SHALL** require user authentication for each use of the credential key: a key that remains usable for a period after an earlier user authentication, such as unlocking the device, does not meet them, because the user is then not authenticated for the transaction being signed.

The Credential Rulebook **SHALL** also specify how the Attestation Provider verifies these requirements at issuance, for example through a key attestation ([OID4VCI] Appendix D) with the `key_storage` and `user_authentication` levels that the rulebook names. A key attestation expresses the attack resistance of the key storage and of the user authentication, not necessarily the release policy of the key; where it does not, the rulebook names what the Attestation Provider relies on for that policy, such as the certification of the Wallet. In the EUDI Wallet context, the key attestation is that of the Wallet Unit Attestation. The authentication methods are thereby a property of the credential key, verified once at issuance. The Wallet does not report them per transaction ([PaSO Risk Signal Registry] Section 1.2).

Attestation Providers and Relying Parties **SHALL** follow the applicable Credential Rulebook.

## 5 Transaction Data Type Rulebooks

### 5.1 Purpose

A Transaction Data Type Rulebook is a governance document that defines a specific transaction data type. It specifies the semantic meaning of all claims and all UI display requirements.

Every transaction data type identifier used with PaSO **SHALL** have a Transaction Data Type Rulebook published by the organisation that owns the identifier, except a type used only with ad-hoc metadata per [PaSO Proof Metadata] Section 5. For such a type, the ad-hoc metadata supplied by the Relying Party is the complete definition of the type for the transaction it accompanies, and the immutability requirement of Section 5.3 does not apply.

### 5.2 Type Identifiers

Each PaSO transaction data type is identified by a URN following this structure:

```
urn:paso:sca:<domain>:<suffix>:<version>
```

Where:

- `<domain>` is an organisation identifier in reverse domain notation (e.g., `com.example`), or `global` for transaction data types defined by PaSO itself,
- `<suffix>` is one or more colon-separated segments identifying the type (e.g., `payment`),
- `<version>` is a version number (e.g., `1`). It **SHALL** be a positive integer without leading zeros and **SHALL** be the final segment of the identifier. New versions of a transaction data type **SHALL** use monotonically increasing integers.

The Wallet identifies PaSO transaction data entries by checking whether the `type` field starts with the prefix `urn:paso:sca:`.

### 5.3 Rulebook Requirements

A Transaction Data Type Rulebook **SHALL** define, for each claim in the transaction data type:

- the semantic meaning of the claim,
- whether the claim is required or optional in the transaction payload,
- whether the claim must be displayed to the user,
- how the claim value is to be rendered when displayed.

A Transaction Data Type Rulebook without a Static Presentation section **MAY** also define the localised UI labels for the consent screen, including at minimum a label for the confirmation action.

A Transaction Data Type Rulebook **MAY** include a **Static Presentation** section. A transaction data type whose rulebook contains a Static Presentation section is always rendered with static rendering, from the rulebook alone, per [PaSO View] Section 5. A Static Presentation section **SHALL** define:

- which claims **SHALL** be displayed in static rendering, and which claims **MAY** be omitted,
- the display obligations for each displayed claim, such as prominence and completeness,
- the meaning of the affirmative action and of the denial action,
- the languages in which the static presentation is available, as [RFC5646] language tags, and which of them is the fallback language,
- for each of these languages, the title of the consent screen, the label of each displayed claim, and the labels of the affirmative and denial actions,
- optionally, for each of these languages, a security hint.

These strings are labels in the sense of [PaSO Proof Metadata] Section 3.3 and **SHALL** conform to its constraints. The title, the action labels and the security hint are subject to the maximum lengths of `transaction_title`, `affirmative_action_label`, `denial_action_label` and `security_hint` respectively; a claim label is subject to the maximum length of a claim `display` entry `name`.

These definitions, including any Static Presentation section, constitute the **semantic structure** of the transaction data type. For any given type identifier, the semantic structure **SHALL** be immutable once published. Changes to the semantic structure **SHALL** require a new version of the type identifier.

The Wallet **SHALL** ensure that all claims designated for display — in static rendering, those that the Static Presentation section requires — have been shown to the user before enabling the confirmation action.

### 5.4 Content Quality

All text displayed to the user **SHALL** be short and easily understandable.

### 5.5 Rulebook Obligations

Conformance to a Transaction Data Type Rulebook is ensured by the parties that construct and verify transaction data:

- The Attestation Provider **SHALL** ensure that the `transaction_data_types` entry it publishes for a transaction data type in the signed credential metadata ([PaSO Proof Metadata] Section 3) is consistent with the rulebook. This includes the claims and which of them are required, and any risk signal profiles that the rulebook references ([PaSO Risk Signals]).
- The Relying Party **SHALL** construct the `payload` of a `transaction_data` entry per the rulebook of its `type`. For a type used only with ad-hoc metadata (Section 5.1), it **SHALL** construct the `payload` per that metadata. Where it supplies ad-hoc metadata ([PaSO Proof Metadata] Section 5) for a type that has a rulebook, it **SHALL** ensure that the metadata is consistent with the rulebook, as the Attestation Provider must for the metadata it publishes. In either case, displayed claim values **SHALL** conform to the maximum lengths of [PaSO View] Section 3.1, including any stricter maximum lengths of the rulebook, and to the character constraints of [PaSO Proof Metadata] Section 3.3.
- The Authorizing Party **SHALL** verify that the `payload` conforms to the rulebook, per [PaSO Proof Verify] Section 3.

A Wallet implements a rulebook by building it in; it does not obtain rulebooks at runtime. The Wallet **SHALL** apply the requirements of every rulebook it implements. For a rulebook it does not implement, the Wallet relies on the credential metadata, which reflects the rulebook by the Attestation Provider's obligation above.

## 6 Holder Binding Proof

### 6.1 SCA Response Claims

The Wallet **SHALL** include the following claims in every PaSO Credential presentation that involves transaction data, embedded in the format-specific proof structure that cryptographically binds the user's consent to the presentation.

| Claim                       | Required    | Description                                                                                                                                                                                                                                   |
|-----------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `jti`                       | yes         | A fresh, cryptographically random value with sufficient entropy per [RFC7519] Section 4.1.7. Unique per presentation. When used for SCA, serves as the Authentication Code per [PSD2].                                                        |
| `display_locale`            | yes         | The locale of the consent screen shown to the user. For dynamic rendering, per [PaSO View] Section 4: the [RFC5646] language tag of the selected `display` and `ui_labels` entries as it appears in the metadata, or the string `default` if the default entries (entries without a `locale`) were shown. For static rendering, per [PaSO View] Section 5.4: the selected language tag of the Static Presentation section of the rulebook, never `default`. Enables deterministic reconstruction of which text was shown. |
| `transaction_data_hash`     | yes         | Hash, computed with `transaction_data_hash_alg`, of the `transaction_data` entry selected for the PaSO Credential, taken over its base64url-encoded string exactly as it appears in the `transaction_data` request parameter. No base64url decoding is performed before hashing.                                                                                                                                                      |
| `transaction_data_hash_alg` | yes         | Hash algorithm identifier, a "Hash Name String" from the IANA "Named Information Hash Algorithm" registry. **SHALL** be `sha-256`, unless the applicable Transaction Data Type Rulebook names another algorithm.                                                                                                                                                                                                |
| `metadata_integrity`        | yes         | The [W3C.SRI] integrity value of the signed credential metadata JWT (per [PaSO Proof Metadata]) relied on during this presentation: the JWT that lists the transaction data type and, in dynamic rendering, is used to display the transaction data, or, where ad-hoc metadata was used, the JWT that authorised the Relying Party to supply it per [PaSO Proof Metadata] Section 5.4. |
| `risk_signals_integrity`    | conditional | The [W3C.SRI] integrity value of the risk signals container that the Wallet sends as the `risk_signals` Authorization Response parameter, computed over the parameter value exactly as transmitted, per [PaSO Risk Signals] Section 5. **REQUIRED** when the signal set resolved for the matched transaction data type contains one or more required signals, per [PaSO Risk Signals] Section 4.1; absent otherwise. The risk signals themselves are not part of the holder binding proof, so the Authorizing Party can delete them after its risk assessment ([PaSO Risk Signals] Section 6.2). Signal types are defined by [PaSO Risk Signal Registry]. |

The `response_mode` of the Authorization Request is not a claim of this section. It is a risk signal type defined by [PaSO Risk Signal Registry] and is carried in the risk signals container ([PaSO Risk Signals] Section 5) when the risk signal set in force requires it. Strong Customer Authentication is established by holder binding per Section 4.2. The authentication methods by which the user released the credential key are verified at issuance per Section 4.2 and are neither a claim of this section nor a risk signal.

The holder binding proof does not bind the Authorization Request as a whole. The Relying Party, the session and the transaction data are bound by the standard claims of the format-specific proof structure (`aud` and `nonce`, or the SessionTranscript) and by `transaction_data_hash`. The proof can therefore be verified without the request and without the presentations of other credentials ([PaSO Proof Verify] Section 2).

These claims are PaSO's representation of the transaction data in the presentation, which [OID4VP] Section 8.4 leaves to the transaction data type. PaSO does not use the `transaction_data_hashes` and `transaction_data_hashes_alg` parameters of [OID4VP] Appendix B.3.3.1.

### 6.2 SD-JWT-VC Profile

For PaSO Credentials in [SD-JWT-VC] format, the Wallet **SHALL** include a Key Binding JWT (KB-JWT). The SCA response claims from Section 6.1 **SHALL** be included as top-level claims in the KB-JWT payload, in addition to the standard KB-JWT claims defined by [OID4VP].

### 6.3 mdoc Profile

For PaSO Credentials in [mdoc] format, the Wallet **SHALL** include device authentication using a device signature (`deviceSignature`). It **SHALL NOT** use a device MAC (`deviceMac`): a MAC keyed to the Relying Party cannot be verified by the Authorizing Party. The SCA response claims **SHALL** be included as device-signed data elements in the `DeviceNameSpaces` structure under the namespace `urn:paso:sca:1`.

| Data element                | CBOR type     |
|-----------------------------|---------------|
| `jti`                       | tstr          |
| `display_locale`            | tstr          |
| `transaction_data_hash`     | bstr          |
| `transaction_data_hash_alg` | tstr          |
| `metadata_integrity`        | tstr          |
| `risk_signals_integrity`    | tstr          |

## 7 Transaction Data Processing

### 7.1 Transaction Data Object

PaSO extends the [OID4VP] `transaction_data` entry with the following parameter:

- **`payload`**: **REQUIRED**. A JSON object containing the transaction details. The structure is defined by the applicable Transaction Data Type Rulebook for the matching `type`.
- **`requires`**: **OPTIONAL**. A non-empty array of credential query identifiers. The entry applies only when the user has also selected a credential for each of them (Section 7.4.3). A Wallet **SHALL** reject a request in which `requires` is present but is not a non-empty array of distinct strings.

### 7.2 Locale Selection

For dynamic rendering, locale selection **SHALL** follow [PaSO View] Section 4. The Wallet renders all `display` and `ui_labels` entries from a single locale, selected with the Lookup matching scheme defined in [RFC4647] Section 3.4. If no locale in its priority list matches, it renders all of them from the default entries (entries without a `locale`); if not every array has a default entry, the entry is not compatible with the credential ([PaSO View] Section 4). The selection **SHALL** be reported in the `display_locale` claim (Section 6.1): the selected metadata `locale` tag, or the string `default`. It reflects the entries actually rendered, not the priority-list locale that led to the selection. For static rendering, `display_locale` is determined per [PaSO View] Section 5.4.

### 7.3 Simple Profile

The simple profile is the minimum PaSO transaction data processing mode and a minimal subset of the advanced profile. All Wallets supporting PaSO **SHALL** implement the simple profile. A Wallet implementing the advanced profile is fully compatible with requests made in the simple profile.

In the simple profile, the presentation request contains exactly one PaSO-targeted `transaction_data` entry, identified by a `type` starting with `urn:paso:sca:`, whose `credential_ids` **SHALL** contain exactly one credential query identifier; that credential query **SHALL NOT** set `multiple` to `true` ([OID4VP] Section 6.1), and the entry **SHALL NOT** carry `requires` (Section 7.1). When `credential_sets` are used, that credential query identifier **SHALL** appear in every option of every credential set that references it, and at least one such credential set **SHALL** be required; the options **SHALL** be transposable as defined in Section 7.4.1. A request that does not meet these conditions is not in the simple profile (Section 7.4).

The Wallet **SHALL**:

1. Identify the credentials in the Wallet that match the credential query.
2. Retain those credentials with which the entry is compatible per Section 7.5. If none remain, the Wallet **SHALL** cease processing and inform the user.
3. If more than one credential remains, let the user select one. The Wallet **SHALL** display the transaction data as rendered with the selected credential's metadata and **SHALL** update the display when the selection changes.
4. Display the transaction data to the user for consent.
5. If the user consents, proceed with the presentation.

### 7.4 Advanced Profile

The advanced profile applies when a presentation request contains a PaSO-targeted `transaction_data` entry and does not meet the conditions of the simple profile (Section 7.3). Wallets **MAY** implement the advanced profile. Credential Rulebooks and Transaction Data Type Rulebooks **MAY** require that the Wallet supports the advanced profile.

A Wallet that does not support the advanced profile **SHALL** reject such a presentation request and **SHALL** inform the user.

#### 7.4.1 Transaction Data and DCQL Credential Sets

The presentation request **MAY** contain multiple PaSO-targeted `transaction_data` entries.

When `credential_sets` are used in the DCQL query ([OID4VP] Section 6.2), all credential query identifiers referenced by PaSO-targeted `transaction_data` entries' `credential_ids` **SHALL** appear within options of the same credential set.

Each inner array within the `options` of the credential set (hereafter called an **alternative**) lists credential query identifiers that **MUST** all be presented together. An alternative **resolves to** a PaSO-targeted `transaction_data` entry if it contains a credential query identifier listed in that entry's `credential_ids`. When an alternative resolves to multiple PaSO-targeted `transaction_data` entries for the same credential, the Wallet **SHALL** apply the first-match selection rule from Section 7.4.2 step 2.

All alternatives that involve a PaSO-targeted `transaction_data` entry **SHALL** be **transposable**. Transposability means that the user's credential choices must be fully independent of each other. Selecting one credential should never constrain which credentials are available in another slot.

Concretely: it must be possible to decompose the alternatives into a set of independent credential slots _S₁_, _S₂_, …, _Sₖ_, where each slot represents one independent choice the user makes. Each slot contains the credentials the user can pick for that choice, and may also allow the user to pick nothing (making that slot optional). A slot contains ∅ when some alternatives contain none of its credential query identifiers. The full list of PaSO-targeted alternatives must be exactly the result of combining every possible selection across all slots.

A Relying Party **SHALL** construct its alternatives so that this holds. If a Wallet detects that the alternatives cannot be decomposed this way, meaning some credential choices are artificially coupled, it **SHALL** stop processing and inform the user.

Alternatives that do not involve any PaSO-targeted `transaction_data` entry are not subject to this requirement.

A presentation request **SHALL** allow exactly one PaSO Credential to be presented:

- When `credential_sets` are used, every alternative of the credential set that contains the credential query identifiers referenced by PaSO-targeted `transaction_data` entries **SHALL** contain exactly one of those identifiers, and that credential set **SHALL NOT** have `required` set to `false` ([OID4VP] Section 6.2).
- When `credential_sets` are not used, the PaSO-targeted `transaction_data` entries **SHALL** together reference exactly one credential query identifier.
- A credential query referenced by a PaSO-targeted `transaction_data` entry **SHALL NOT** set `multiple` to `true` ([OID4VP] Section 6.1).

The credential query identifiers referenced by PaSO-targeted `transaction_data` entries therefore form a single slot without ∅: the **PaSO slot**. If a Wallet detects that a presentation request does not meet these conditions, it **SHALL** stop processing and inform the user.

The Wallet **SHALL** present the PaSO-targeted alternatives to the user as independent choices, one per credential slot. For each slot the user selects one of the available credentials, or none if ∅ is present in that slot. When alternatives resolve to different `transaction_data` entries, the Wallet **SHALL** display the transaction data corresponding to the user's current credential selection. When the user changes a selection that causes a different `transaction_data` entry to apply, the Wallet **SHALL** update the displayed transaction data accordingly.

The ordering of alternatives expresses the Relying Party's preference: the Wallet **SHOULD** derive the display order for each slot from the order in which credential query identifiers first appear across the alternatives. The Wallet **SHOULD** default to the first alternative's selection for each slot, but **MAY** override the default with a credential the user has previously selected in the same context, provided the slot's display order remains as defined by the request.

A presentation request **MAY** combine PaSO Credentials with non-PaSO credentials.

#### 7.4.2 Discovery and Validation

The user selects exactly one PaSO Credential, from the PaSO slot (Section 7.4.1). After resolution, exactly one `transaction_data` entry **SHALL** apply to that credential under the user's current selection (Section 7.4.3). The presentation request **MAY** contain multiple PaSO-targeted `transaction_data` entries provided they conform to the rules in Section 7.4.1.

For the PaSO-targeted entries, the Wallet **SHALL** perform the following steps:

1. The Wallet **SHALL** identify all credentials matching the presentation request that are PaSO Credentials. A credential is a candidate for a PaSO-targeted `transaction_data` entry if the credential matches a credential query whose identifier is listed in that entry's `credential_ids`.
2. For each candidate credential, the Wallet **SHALL** select the first PaSO-targeted `transaction_data` entry (in array order) that targets that credential via `credential_ids`, whose `requires`, if present, is satisfied by the user's current selection (Section 7.4.3), and that is compatible with it per Section 7.5, evaluating the conditions of Section 7.5 in order. If no entry that targets the credential is compatible with it, the credential **SHALL** be excluded. If compatible entries exist but none has its `requires` satisfied, the credential is not excluded, and Section 7.4.3 applies.
3. For each candidate credential, where resolution or verification of an external resource (Section 7.5, condition 4) fails for the selected entry, the entry is incompatible and the Wallet **SHALL** resume the selection in step 2 for the affected credential, continuing with the next `transaction_data` entry in array order that targets that credential. If no compatible entry remains for the credential, the credential **SHALL** be excluded.
4. If at any point during the processing of this section no compatible credentials remain, the Wallet **SHALL** cease processing and inform the user.
5. The Wallet **SHALL** present the remaining compatible credentials as alternatives to the user. For the initially selected credential, the Wallet **SHALL** display the `transaction_data` entry matched in step 2.
6. If the user selects a different credential, or changes the selection in another slot, the Wallet **SHALL** display the `transaction_data` entry that step 2 selects for the new selection. When that entry differs from the one displayed, the displayed content **SHALL** update accordingly.
7. If the user consents, the Wallet **MAY** proceed with the presentation.

The first-match rule of step 2 allows a Relying Party to provide versioned transaction data: a newer `type` can be listed first in the `transaction_data` array, with an older `type` as a fallback for credentials that do not yet support it (Annex A.7).

#### 7.4.3 Conditional Entries

A PaSO-targeted `transaction_data` entry that carries `requires` (Section 7.1) is **conditional**. It applies only when the user has also selected a credential for each credential query identifier in `requires`. A Relying Party can thereby make the transaction data, such as the amount, depend on whether the user presents another credential (Annex A.8).

When any PaSO-targeted entry is conditional, the presentation request **SHALL** meet the following conditions:

- The DCQL query uses `credential_sets`.
- Each identifier in `requires` identifies a credential query of the DCQL query that is not in the PaSO slot (Section 7.4.1) and that appears in options of the credential set containing the PaSO slot.
- Every alternative of that credential set is covered. For the PaSO credential query identifier it contains, at least one PaSO-targeted entry targets that identifier and either carries no `requires` or carries a `requires` whose identifiers are all in the alternative.

If a Wallet detects that a presentation request does not meet these conditions, it **SHALL** stop processing and inform the user.

The `requires` of an entry is satisfied when the user's current selection includes a credential for each of its identifiers. An entry without `requires` is always satisfied. Without conditional entries, Section 7.4.2 step 2 selects the same entry as it would without this section. When the user changes the selection in any slot so that a different entry applies, the Wallet **SHALL** update the displayed transaction data (Section 7.4.2 step 6).

Compatibility (Section 7.5) does not depend on the selection. Where entries compatible with the selected PaSO Credential exist but none has its `requires` satisfied under the current selection, the Wallet **SHALL NOT** allow the user to consent with that selection and **SHALL** inform the user. The other selections remain available.

The `transaction_data_hash` (Section 6.1) is computed over the entry that applies under the selection the user consents to. The hash covers `requires`, so the holder binding proof binds the condition together with the transaction data.

When the matched entry ([PaSO Proof Verify] Section 2.2) is conditional, the Relying Party **SHALL** accept the transaction on the terms of that entry only if the Authorization Response contains a valid presentation for each credential query identifier in `requires`. The Authorizing Party does not receive those presentations ([PaSO Proof Verify] Section 2.1) and does not check the condition.

### 7.5 Entry Compatibility

This section applies to both the simple and the advanced profile. A PaSO-targeted `transaction_data` entry is **compatible** with a credential when all of the following hold:

1. The credential matches a credential query whose identifier is listed in the entry's `credential_ids`.
2. The entry's `type` is among the transaction data types supported by the credential.
3. The `payload` conforms to the definition of that type. A `payload` conforms if it does not contain fields not covered by a claim `path` in the applicable claims metadata (companion `#integrity` fields are covered by the `path` of the claim they accompany), all fields declared as required are present, all display formatting directives are supported by the Wallet, and all values conform to their declared formatting. Where the Wallet implements the rulebook of the `type` (Section 5.5), the `payload` conforms only if, in addition, every field it contains is declared or permitted by the rulebook. Where the rulebook of the `type` contains a Static Presentation section, the rulebook takes the place of the claims metadata in this condition: the `payload` conforms if it conforms to the rulebook ([PaSO View] Section 5.2).
4. Every claim of the `payload` that requires resolution of an external resource with integrity verification has been resolved, and its content verified.

A Wallet **SHALL** reject a request whose `transaction_data` entry contains an object with duplicate member names (compared after unescaping).

Other PaSO specifications define further conditions under which an entry is not compatible with a credential.

Failures during transaction data processing have one of three consequences:

- **Request.** Where the presentation request itself is malformed or untrusted, whatever the credential, the Wallet rejects it: an unsigned request (Section 3), a request in a profile the Wallet does not support (Section 7.4), alternatives that are not transposable or do not form a single PaSO slot (Section 7.4.1), a malformed `requires` (Section 7.1) or one that breaks the conditions of Section 7.4.3, and duplicate member names (above).
- **Credential.** Where the credential itself cannot be used, the Wallet excludes it from further processing: its signed credential metadata JWT is invalid ([PaSO Proof Metadata] Section 7).
- **Entry.** Every other failure in processing a `transaction_data` entry for a credential, in this or any other PaSO specification, makes the entry not compatible with that credential. What follows is decided by Section 7.3 step 2 in the simple profile and by Section 7.4.2 steps 2 to 4 in the advanced profile.

The following summary is informative. For each entry and candidate credential, the Wallet determines the definition of the type as follows:

1. If the entry carries a `metadata` parameter, the Wallet verifies it per [PaSO Proof Metadata] Section 5.3. Invalid ad-hoc metadata makes the entry incompatible, without fallback to the stored credential metadata. Valid ad-hoc metadata is the definition of the type for this transaction: the `payload` is checked against it and, where the Wallet implements a rulebook for the `type`, also against that rulebook (condition 3). The entry is rendered dynamically. If the rulebook of the `type` contains a Static Presentation section, the entry is not compatible ([PaSO View] Section 5.1).
2. Otherwise, the type is supported only if the signed credential metadata lists it (condition 2). The `payload` is checked against that metadata and, where the Wallet implements it, against the rulebook (condition 3). Where the rulebook contains a Static Presentation section, the Wallet must implement that rulebook, and the `payload` is checked against the rulebook alone.
3. The rendering mode follows from the type: static rendering where the rulebook contains a Static Presentation section, and dynamic rendering from the metadata otherwise ([PaSO View] Section 5.1).

## 8 References

| Reference             | Description                                                                                                                |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| [OID4VP]              | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)             |
| [OID4VCI]             | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [PSD2]                | [Directive (EU) 2015/2366 on payment services in the internal market](https://eur-lex.europa.eu/eli/dir/2015/2366/)        |
| [RFC2119]             | [RFC 2119 — Key words for use in RFCs](https://www.rfc-editor.org/rfc/rfc2119.html)                                        |
| [RFC8174]             | [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html)        |
| [RFC4647]             | [RFC 4647 — Matching of Language Tags](https://www.rfc-editor.org/rfc/rfc4647.html)                                        |
| [RFC5646]             | [RFC 5646 — Tags for Identifying Languages](https://www.rfc-editor.org/rfc/rfc5646.html)                                   |
| [RFC7519]             | [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519.html)                                             |
| [SD-JWT-VC]           | [SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)                        |
| [mdoc]                | [ISO/IEC 18013-5:2021 — Mobile driving licence application](https://www.iso.org/standard/69084.html)                       |
| [PaSO Proof Metadata] | [PaSO Proof: Metadata Module](proof/paso-proof-metadata.md)                                                                |
| [PaSO View]           | [PaSO View](paso-view.md)                                                                                                  |
| [PaSO Risk Signals]   | [PaSO Proof: Risk Signals Module](proof/paso-proof-risk-signals.md)                                                         |
| [PaSO Risk Signal Registry] | [PaSO Proof: Risk Signal Registry](proof/paso-proof-risk-signal-registry.md)                                         |
| [PaSO Proof Verify]   | [PaSO Proof: Verify Module](proof/paso-proof-verify.md)                                                                    |
| [JAR]                 | [RFC 9101 — JWT-Secured Authorization Request](https://www.rfc-editor.org/rfc/rfc9101.html)                                |
| [W3C.SRI]             | [Subresource Integrity](https://www.w3.org/TR/SRI/)                                                                        |

## Annex A: Examples

_**Note**: This annex is **informative**._

### A.1 Presentation Request

An [OID4VP] presentation request with PaSO transaction data. The `transaction_data` entry is shown decoded; in the actual request it is base64url-encoded.

**DCQL query:**

```json
{
  "dcql_query": {
    "credentials": [
      {
        "id": "sca_card",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://bank.example/sca/card"] },
        "claims": [
          { "path": ["pan_last_four"] },
          { "path": ["scheme"] }
        ]
      }
    ]
  }
}
```

**Decoded `transaction_data` entry:**

```json
{
  "type": "urn:paso:sca:global:payment:1",
  "credential_ids": ["sca_card"],
  "payload": {
    "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
    "amount": "49.99 EUR",
    "payee": {
      "name": "Shop Inc.",
      "id": "DE98ZZZ09999999999"
    }
  }
}
```

### A.2 KB-JWT Payload (SD-JWT-VC)

This example assumes a risk signal profile requiring the `response_mode` signal is in force; absent such a profile, the `risk_signals_integrity` claim and the `risk_signals` response parameter would both be absent.

```json
{
  "aud": "x509_san_dns:shop.example.com",
  "iat": 1741269093,
  "nonce": "bUtJdjJESWdmTWNjb011YQ",
  "sd_hash": "Re-CtLZfjGLErKy3eSriZ4bBx3AtUH5Q5wsWiiWKIwY",
  "jti": "deeec2b0-3bea-4477-bd5d-e3462a709481",
  "display_locale": "de",
  "transaction_data_hash": "OJcnQQByvV1iTYxiQQQx4dact-TNnSG-Ku_cs_6g55Q",
  "transaction_data_hash_alg": "sha-256",
  "metadata_integrity": "sha256-K3L5x7nMqYdP2fR8vQwJ1bHgT9sUcA4eZpXo6yD0mEk=",
  "risk_signals_integrity": "sha256-PihCz1wjcXo4PccM48BBLu6aODLmcFnKNmjfB9UmrjQ="
}
```

**Authorization Response** (the decrypted `direct_post.jwt` payload):

```json
{
  "vp_token": { "sca_card": ["<Issuer-signed JWT>~<Disclosure>~…~<KB-JWT>"] },
  "risk_signals": "eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6InJzLWVuYy0xIiwiZXBrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYiLCJ4IjoiZ0kwR0FJTEJkdTdUNTNha3JGbU15R2NzRjNuNWRPN01td05CSEtXNVNWMCIsInkiOiJTTFdfeFNmZnpsUFdySEVWSTMwREhNXzRlZ1Z3dDNOUXFlVUQ3bk1GcHBzIn19..48V1_ALb6US04U3b.gpPQoXowP91a8hd5WrIbijiVgw2zn22wZP2MOrHmFzVFbea29IFAk-u0OovdO7QHlvI3MYIT5doF44ObLLsjsjuWkbmbHrG1UK49TaQ2_EWDZZ4MJQo8sNTCtvgeug019rI0-XT3-mv3zaBVh7gSvHsP2xlrH1Bp2d-VUieRSQ.1Ao3Ank-lhV2efytek1Vow"
}
```

The `risk_signals` value is a JWE that encrypts an array containing the `response_mode` envelope, serialised as JSON without whitespace, to the risk signals encryption key of [PaSO Risk Signals] Annex A.6, constructed as in its Annex A.2. `risk_signals_integrity` is the [W3C.SRI] integrity value of the JWE compact string.

### A.3 mdoc DeviceSigned Namespace

CBOR diagnostic notation:

```cbor-diag
"urn:paso:sca:1" : {
  "jti" : "deeec2b0-3bea-4477-bd5d-e3462a709481",
  "display_locale" : "de",
  "transaction_data_hash" : h'3897274100F2BD5D624D8C624104310431E75C76EF...',
  "transaction_data_hash_alg" : "sha-256",
  "metadata_integrity" : "sha256-K3L5x7nMqYdP2fR8vQwJ1bHgT9sUcA4eZpXo6yD0mEk=",
  "risk_signals_integrity" : "sha256-OEx7Qz8lECiLrBHIXd5w8w9RPuHNdNj27W/P9kyaTEU="
}
```

**Authorization Response:**

```json
{
  "vp_token": { "sca_card": ["<base64url DeviceResponse>"] },
  "risk_signals": "2GCEQ6EBA6EFTOPFdfwC2-lEtOFN21h_0WZpMwRH_AbnoANis4Y6JR38GHBx8rj8WdX4fnU-kTs3SdRPafH3Cm16NteCIPIRV4eyJDwdhsLX9TPxlhpTwQOU9Os2zNzfOEWXrnTuYA-2YfaDItsxfIWVMp2Xq059wV6zTJx3h_dEsuxtliVXl2PIIuuTz_hOuFhBl3SNCoGDRKEBOBiiIKQBAiABIVgggI0GAILBdu7T53akrFmMyGcsF3n5dO7MmwNBHKW5SV0iWCBItb_FJ9_OU9ascRUjfQMcz_h6BXC3c1Cp5QPucwWmmwRIcnMtZW5jLTFA"
}
```

The `risk_signals` value is the base64url encoding of a `COSE_Encrypt_Tagged` structure that encrypts an array containing the `response_mode` envelope, encoded as a CBOR array of maps, to the risk signals encryption key of [PaSO Risk Signals] Annex A.6, constructed as in its Annex A.3. `risk_signals_integrity` is the [W3C.SRI] integrity value of the base64url string.

### A.4 Consent Screen

How a Wallet renders the transaction from Annex A.1 with static rendering in `en`, using the strings of the Payment Transaction Data Type Rulebook ([PaSO View] Section 5). The layout is the Wallet's own:

```
┌──────────────────────────────────────────┐
│  Confirm Payment                         │
│                                          │
│  Amount            49.99 EUR             │
│  Payee             Shop Inc.             │
│                                          │
│  ┌──────────────┐  ┌──────────────┐      │
│  │     Pay      │  │    Cancel    │      │
│  └──────────────┘  └──────────────┘      │
└──────────────────────────────────────────┘
```

### A.5 Advanced Profile — Multiple Transaction Data Entries

A Relying Party accepts either a card or an account PaSO Credential, and optionally a PID. Each `transaction_data` entry targets a different credential via `credential_ids`:

```json
{
  "dcql_query": {
    "credentials": [
      {
        "id": "sca_card",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://bank.example/sca/card"] }
      },
      {
        "id": "sca_account",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://bank.example/sca/account"] }
      },
      {
        "id": "pid",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://credentials.example/pid"] },
        "claims": [
          { "path": ["given_name"] },
          { "path": ["family_name"] }
        ]
      }
    ],
    "credential_sets": [
      {
        "options": [
          ["sca_card", "pid"],
          ["sca_card"],
          ["sca_account", "pid"],
          ["sca_account"]
        ]
      }
    ]
  }
}
```

Decoded `transaction_data` entries:

```json
[
  {
    "type": "urn:paso:sca:global:payment:1",
    "credential_ids": ["sca_card"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "49.99 EUR",
      "payee": { "name": "Shop Inc.", "id": "DE98ZZZ09999999999" }
    }
  },
  {
    "type": "urn:paso:sca:global:payment:1",
    "credential_ids": ["sca_account"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "49.99 EUR",
      "payee": { "name": "Shop Inc.", "id": "DE98ZZZ09999999999" }
    }
  }
]
```

The four alternatives decompose into _S₁_ = {`sca_card`, `sca_account`}, _S₂_ = {`pid`, ∅}. _S₁_ is the PaSO slot (Section 7.4.1). The user independently chooses which PaSO Credential to use and whether to include the PID. When the user switches from `sca_card` to `sca_account`, the displayed transaction data updates to reflect the entry matched for that credential.

### A.6 Advanced Profile — Transposability

_**Example (transposable):**_ A Relying Party accepts one PaSO Credential (`sca_card`) and optionally requests a PID from two possible issuers (`pid_1` and `pid_2`):

```json
"options": [
  ["sca_card", "pid_1"],
  ["sca_card", "pid_2"],
  ["sca_card"]
]
```

This decomposes into _S₁_ = {`sca_card`}, _S₂_ = {`pid_1`, `pid_2`, ∅}. The user is presented two independent choices: `sca_card` (mandatory), and optionally which PID to include.

---

_**Counterexample (not transposable):**_ The Relying Party also optionally accepts a `loyalty` credential, but only in combination with `pid_2`:

```json
"options": [
  ["sca_card", "pid_1"],
  ["sca_card", "pid_2", "loyalty"],
  ["sca_card"]
]
```

The only candidate decomposition would be _S₁_ = {`sca_card`}, _S₂_ = {`pid_1`, `pid_2`, ∅}, _S₃_ = {`loyalty`, ∅}, which requires six alternatives, not three. The Relying Party has created an artificial dependency between `loyalty` and `pid_2`. A Wallet **SHALL** reject this request.

To make it transposable, the Relying Party must include all six combinations:

```json
"options": [
  ["sca_card", "pid_1", "loyalty"],
  ["sca_card", "pid_1"],
  ["sca_card", "pid_2", "loyalty"],
  ["sca_card", "pid_2"],
  ["sca_card", "loyalty"],
  ["sca_card"]
]
```

### A.7 Advanced Profile — Versioned Transaction Data

A Relying Party has migrated its transaction type from version 1 to version 2, which adds an optional `reward_points` claim. The Relying Party lists the newer type first so that credentials supporting it use the richer payload, while older credentials fall back to v1:

Decoded `transaction_data` entries:

```json
[
  {
    "type": "urn:paso:sca:com.example.pay:transaction:2",
    "credential_ids": ["sca"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "49.99 EUR",
      "payee": { "name": "Example Shop", "id": "DE98ZZZ09999999999" },
      "reward_points": "150"
    }
  },
  {
    "type": "urn:paso:sca:com.example.pay:transaction:1",
    "credential_ids": ["sca"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "49.99 EUR",
      "payee": { "name": "Example Shop", "id": "DE98ZZZ09999999999" }
    }
  }
]
```

Both entries target the same `credential_ids`. When the Wallet evaluates the user's credential:

- If the credential supports `urn:paso:sca:com.example.pay:transaction:2`, the first entry matches and is selected.
- If the credential only supports `urn:paso:sca:com.example.pay:transaction:1`, the first entry is skipped and the second entry is selected.

This allows the Relying Party to roll out a new transaction data version without breaking compatibility with credentials that have not yet been updated.

### A.8 Advanced Profile — Conditional Transaction Data

A shop gives 15% off to holders of its loyalty card. It requests a card PaSO Credential and, optionally, the loyalty card, which is not a PaSO Credential. The discounted amount is conditional on the loyalty card being presented (Section 7.4.3).

**Request Object payload** (the `transaction_data` entries are base64url-encoded in the actual request):

```json
{
  "iss": "x509_san_dns:shop.example.com",
  "aud": "https://self-issued.me/v2",
  "client_id": "x509_san_dns:shop.example.com",
  "response_type": "vp_token",
  "response_mode": "direct_post.jwt",
  "response_uri": "https://shop.example.com/oid4vp/response",
  "nonce": "bUtJdjJESWdmTWNjb011YQ",
  "state": "c3RhdGUtNDJhYmM",
  "dcql_query": {
    "credentials": [
      {
        "id": "sca_card",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://bank.example/sca/card"] }
      },
      {
        "id": "loyalty",
        "format": "dc+sd-jwt",
        "meta": { "vct_values": ["https://shop.example.com/loyalty"] },
        "claims": [
          { "path": ["member_number"] }
        ]
      }
    ],
    "credential_sets": [
      {
        "options": [
          ["sca_card", "loyalty"],
          ["sca_card"]
        ]
      }
    ]
  },
  "transaction_data": [
    "<base64url of entry 0>",
    "<base64url of entry 1>"
  ]
}
```

Decoded `transaction_data` entries:

```json
[
  {
    "type": "urn:paso:sca:global:payment:1",
    "credential_ids": ["sca_card"],
    "requires": ["loyalty"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "42.49 EUR",
      "payee": { "name": "Shop Inc.", "id": "DE98ZZZ09999999999" }
    }
  },
  {
    "type": "urn:paso:sca:global:payment:1",
    "credential_ids": ["sca_card"],
    "payload": {
      "transaction_id": "ab9c4d5e-6f78-9012-3456-789abcdef012",
      "amount": "49.99 EUR",
      "payee": { "name": "Shop Inc.", "id": "DE98ZZZ09999999999" }
    }
  }
]
```

The Wallet processes the request as follows:

- The alternatives decompose into _S₁_ = {`sca_card`}, the PaSO slot, and _S₂_ = {`loyalty`, ∅}. Every alternative is covered: entry 0 covers the first and entry 1 the second.
- The Wallet preselects the first alternative, so entry 0 applies and the Wallet displays 42.49 EUR. If the user deselects the loyalty card, entry 0's `requires` is no longer satisfied, entry 1 applies, and the display changes to 49.99 EUR.
- With the loyalty card, `vp_token` contains `sca_card` and `loyalty`, and `transaction_data_hash` is computed over entry 0. Without it, `vp_token` contains only `sca_card`, and the hash is computed over entry 1.

The Relying Party accepts 42.49 EUR only if the response contains a valid `loyalty` presentation (Section 7.4.3). The Authorizing Party sees `requires` in the matched entry but does not check it.
