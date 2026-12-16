# Changelog

This page lists the changes between published drafts of PaSO. For each draft, it first tells each role what to change in an implementation of the previous draft, then lists the changes document by document.

Every item carries one tag:

- **Breaking**: an implementation of the role that conformed to the previous draft no longer conforms.
- **New**: an optional or additive capability.
- **Clarified**: a resolved ambiguity or restatement; the intended behaviour is unchanged.

Section numbers refer to the current draft.

## draft-3 (changes since draft-2)

Draft-3 is compared with the published draft-2. Changes made and then superseded during the work on draft-3 are not listed; each item describes the draft-3 text.

### What to change

#### Wallet

- **Breaking** Report in `display_locale` the `locale` tag of the rendered entries, or `default`; it is no longer the priority-list locale. In static rendering, report the selected language tag of the rulebook ([Core §6.1, §7.2](specifications/paso-core.md)).
- **Breaking** Always include `metadata_integrity`. Where ad-hoc metadata is used, it identifies the signed credential metadata JWT that authorised the Relying Party ([Core §6.1](specifications/paso-core.md)).
- **Breaking** Implement the new locale selection: one locale or the default entries for the whole consent screen. If neither is available, the entry is not compatible ([View §4](specifications/paso-view.md), [Core §7.2](specifications/paso-core.md)).
- **Breaking** Render labels as plain text. Drop `display_type`, `mini_markdown` and `template:*` ([View §2, §3](specifications/paso-view.md)).
- **Breaking** Accept only PNG and JPEG images, and send `Accept: image/png, image/jpeg` ([View §3](specifications/paso-view.md)).
- **Breaking** Treat an entry with more than 10 displayed claim values as not compatible ([View §2](specifications/paso-view.md)).
- **Breaking** Render a type whose rulebook has a Static Presentation section, such as Payment, only statically, with the rulebook's strings, and use no display data from the credential metadata, including its `security_hint`. If you do not implement that exact type and version, or the entry carries ad-hoc metadata, the entry is not compatible. Select the language by Lookup among the rulebook's languages, fall back to its fallback language, and report the selected tag in `display_locale`, never `default`. This replaces the draft-2 permission for a dedicated UI ([View §5](specifications/paso-view.md), [Payment §3](rulebooks/transaction_data/Payment.md)). Replay of a static presentation must reproduce your Wallet version's presentation ([Log §5](specifications/proof/paso-proof-log.md)).
- **Breaking** Stop accepting issuer-signed ad-hoc metadata JWTs. Accept a plain `metadata` object only from a Relying Party listed in `adhoc_metadata_clients`, only for types the signed credential metadata does not list, and only after the checks of Metadata §5.3 ([Metadata §5](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Reject a request that would let the user present more than one PaSO Credential: more than one PaSO credential query per alternative, an optional PaSO credential set, or `multiple` set to `true` ([Core §7.3, §7.4.1](specifications/paso-core.md)).
- **Breaking** When locale selection fails or no encryption key is available, treat the entry as not compatible and fall back to the next entry, instead of excluding the credential ([Core §7.5](specifications/paso-core.md)).
- **Breaking** Stop sending the `amr` risk signal; the signal type is removed. Release the credential key only after user authentication for each use, as the Credential Rulebook specifies ([Registry §1.2](specifications/proof/paso-proof-risk-signal-registry.md), [Core §4.2](specifications/paso-core.md)).
- **Breaking** Send risk signals as the `risk_signals` Authorization Response parameter next to `vp_token`, always encrypted: a JWE (SD-JWT VC) or a base64url `COSE_Encrypt_Tagged` (mdoc). Put only its integrity value, `risk_signals_integrity`, into the holder binding proof. Encrypt, then hash, then sign. Store the parameter in the log ([Risk Signals §5, §7.4](specifications/proof/paso-proof-risk-signals.md), [Core §6.1](specifications/paso-core.md), [Log §3](specifications/proof/paso-proof-log.md)).
- **Breaking** Always encrypt the risk signals, to a risk signals encryption key from the signed credential metadata, with a fresh ephemeral key and initialisation vector for every container. Ignore any `encrypted` member in profiles or metadata ([Risk Signals §7.2, §7.4, §7.5](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** Stop sending `wallet_instance_version`. Report your version in the new required `wallet_version` member of Device Basics, and record it in the log with each transaction ([Core §6.1](specifications/paso-core.md), [Registry §2.5](specifications/proof/paso-proof-risk-signal-registry.md), [Log §3](specifications/proof/paso-proof-log.md)).
- **Breaking** Stop sending `request_integrity`. The holder binding proof no longer binds the Authorization Request as a whole ([Core §6.1, §6.3](specifications/paso-core.md)).
- **Breaking** For mdoc PaSO Credentials, authenticate with a device signature; a device MAC is no longer allowed ([Core §6.3](specifications/paso-core.md)).
- **Breaking** Resolve the risk signals to collect from the referenced profiles only, and ignore `risk_signals` enumerations. Implement every signal type of each profile you support. When an entry references a profile you do not implement, treat the entry as not compatible instead of reporting `unavailable` ([Risk Signals §4.1, §4.2](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** Report `unsupported` when the device or operating system cannot provide a signal at all, `unavailable` only when a measurement fails for this transaction, and `denied` also when the user has switched a capability off for all apps. Never report a status for a signal type you do not implement ([Risk Signals §2.3](specifications/proof/paso-proof-risk-signals.md), [Registry §2](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** Treat an entry as not compatible when a displayed claim value exceeds its maximum length (140 grapheme clusters for plain text, 200 for `url`, 18 digits for `iso_currency_amount`, or a stricter rulebook limit), has more code points than four times that length, or contains a control character, U+2028 or U+2029; only `long_text` may contain line feeds, at most two in a row. Never truncate a value; display every conforming value in full, or treat the entry as not compatible. Keep the denial action available at all times ([View §2, §3.1, §5.3](specifications/paso-view.md), [Metadata §3.3](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Support the new value type `long_text`. Show only its label and a control on the consent screen, show the full text in a dedicated view, and enable confirmation only after that view has been read. Treat an entry with more than one `long_text` value as not compatible ([View §2, §3, §3.1, §6.6](specifications/paso-view.md)).
- **Breaking** If you implement the advanced profile, process conditional entries. An entry with `requires` applies only when the user has also selected the listed credentials, and the display follows the selection in every slot. Reject a request whose `requires` is malformed or breaks the rules of §7.4.3, including an alternative without an entry that applies. Do not allow consent with a selection that no compatible entry applies to ([Core §7.1, §7.3, §7.4.2, §7.4.3, §7.5](specifications/paso-core.md)).
- **New** For an entry with ad-hoc metadata, collect the signals of the profiles listed in `adhoc_risk_signal_profiles` of the signed credential metadata ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **New** In the simple profile, let the user choose when several credentials match ([Core §7.3](specifications/paso-core.md)).
- **Clarified** Apply rulebook risk signal profiles only for rulebooks you implement; otherwise follow the signed credential metadata ([Core §5.5](specifications/paso-core.md), [Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** Compute `transaction_data_hash` over the entry's base64url string as received, with `sha-256` unless the rulebook names another algorithm ([Core §6.1](specifications/paso-core.md)).
- **Clarified** Display metadata for SD-JWT VC credentials is now defined in Metadata §9; SVG resources are gone ([Metadata §9](specifications/proof/paso-proof-metadata.md)).

#### Relying Party

- **Breaking** Build requests that allow exactly one PaSO Credential: every alternative contains exactly one PaSO-referenced credential query, the PaSO credential set is not optional, and no such query sets `multiple` to `true` ([Core §7.3, §7.4.1](specifications/paso-core.md)).
- **Breaking** Stop sending issuer-signed ad-hoc metadata JWTs. To supply ad-hoc metadata, send a plain `metadata` object; you must be listed in `adhoc_metadata_clients`, the type must not be published in the signed credential metadata, and its rulebook must not have a Static Presentation section, as Payment's does. The object must follow the label and locale rules of Metadata §3.3 ([Metadata §5](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Keep every entry within 10 displayed claim values, and use only PNG or JPEG images ([View §2, §3](specifications/paso-view.md)).
- **Breaking** Build a Payment `payload` with exactly the claims of the rulebook, without additional claims ([Payment §1](rulebooks/transaction_data/Payment.md)).
- **Breaking** The Generic and Mandate transaction data types no longer exist. Use ad-hoc metadata or a rulebook of your own ([Metadata §5](specifications/proof/paso-proof-metadata.md)).
- **Breaking** If you forward proof packages through the proposed endpoint, send a signed envelope JWT (`typ` `paso-proof-envelope+jwt`, your chain in `x5c`), and preferably wrap it in a JWE. Plain JSON is no longer accepted. A payment scheme or rulebook may define its own forwarding mechanism instead ([Verify §4](specifications/proof/paso-proof-verify.md)).
- **Breaking** Capture the `risk_signals` response parameter and forward it unmodified with the proof package, as the `risk_signals` member of the endpoint payload. Generic OpenID4VP libraries ignore unknown response parameters ([Verify §2, §4.1](specifications/proof/paso-proof-verify.md)).
- **Breaking** Forward only the PaSO presentation, not the full `vp_token` and Authorization Request. Build the proof package as a JWT (`typ` `paso-proof-package+jwt`) with the PaSO presentation, the matched `transaction_data` entry, `client_id`, `nonce` and, where they apply, `origin`, `jwk_thumbprint` and `response_uri`. Sign it with the key bound to your `client_id`, whatever the forwarding mechanism. Do not forward other presentations, other entries, the DCQL query or the request ([Verify §2](specifications/proof/paso-proof-verify.md)).
- **Breaking** Keep displayed claim values within their maximum lengths and free of control characters, U+2028 and U+2029. For Payment, keep `payee.name` to 70 grapheme clusters ([View §3.1](specifications/paso-view.md), [Metadata §3.3](specifications/proof/paso-proof-metadata.md), [Core §5.5](specifications/paso-core.md), [Payment §1](rulebooks/transaction_data/Payment.md)).
- **New** A type you use only with ad-hoc metadata needs no rulebook ([Core §5.1](specifications/paso-core.md)).
- **New** Use `long_text` for a displayed value of up to 2,000 grapheme clusters, with line feeds; the user reads it in a dedicated view before confirming ([View §3, §3.1](specifications/paso-view.md)).
- **New** Make transaction data depend on another credential, such as a loyalty discount, with `requires`. Where the matched entry carries `requires`, accept its terms only if the response contains those presentations ([Core §7.4.3, A.8](specifications/paso-core.md)).
- **Clarified** Keep ad-hoc metadata consistent with any rulebook for its type ([Core §5.5](specifications/paso-core.md)).
- **Clarified** In versioned requests, a newer entry that fails locale selection or lacks an encryption key now falls back to the older entry ([Core §7.5](specifications/paso-core.md)).

#### Attestation Provider

- **Breaking** Publish `ui_labels` for every transaction data type rendered dynamically ([Metadata §3, §3.2](specifications/proof/paso-proof-metadata.md)).
- **Breaking** List a type whose rulebook has a Static Presentation section, such as Payment, as an empty object in `transaction_data_types`, without `claims` or `ui_labels`. A Wallet that does not implement the rulebook then treats the entry as not compatible ([Metadata §3](specifications/proof/paso-proof-metadata.md), [View §5.1](specifications/paso-view.md)).
- **Breaking** A Payment `payload` contains exactly the claims of the rulebook. You can no longer add internal claims for Payment ([Payment §1](rulebooks/transaction_data/Payment.md)).
- **Breaking** Give every `display` and `ui_labels` array of a type the same set of locales, with a default entry in all or none of them. Do not use `default` as a `locale` value. Declare at most 10 claims with a `display` array ([Metadata §3.3](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Remove `display_type`, `mini_markdown` and `template:*` from metadata, and SVG templates and images from display resources ([View §2, §3](specifications/paso-view.md)).
- **Breaking** Issuer-signed ad-hoc metadata JWTs are no longer accepted. Authorise Relying Parties through `adhoc_metadata_clients` in the signed credential metadata instead ([Metadata §5.2](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Verify at issuance, as the Credential Rulebook specifies, that the credential key meets its holder binding and user authentication requirements, for example through a key attestation (the Wallet Unit Attestation in the EUDI context). The `amr` signal type is removed ([Core §4.2](specifications/paso-core.md), [Registry §1.2](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** Stop enumerating risk signals (`risk_signals`) for a transaction data type, and reference profiles in `risk_signal_profiles` instead. A tighter `max_age` or an additional signal requires a profile that declares it. Wallets that do not implement a profile you reference cannot use the entry ([Risk Signals §4.1, §4.2](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** Publish `risk_signals_encryption_keys` whenever you reference a risk signal profile, and publish only keys whose private key every Authorizing Party for the credential holds. The `encrypted` flag on `transaction_data_types` is removed ([Risk Signals §7.2, §7.3](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** Keep each label within four times its maximum length in code points, and free of U+2028 and U+2029 ([Metadata §3.3](specifications/proof/paso-proof-metadata.md)).
- **New** List the risk signal profiles for types you support only through ad-hoc metadata in `adhoc_risk_signal_profiles` ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md), [Metadata A.7](specifications/proof/paso-proof-metadata.md)).
- **New** `transaction_data_types` may be empty or omit types. Types you do not publish are reserved for the Relying Parties you authorise ([Metadata §3, §5.2](specifications/proof/paso-proof-metadata.md)).
- **New** Claims metadata may declare `value_type` `long_text` ([View §3](specifications/paso-view.md)).
- **Clarified** Keep the signed credential metadata consistent with the rulebook of each published type ([Core §5.5](specifications/paso-core.md)).
- **Clarified** For SD-JWT VC credentials, integrity-verified Type Metadata may be used for display ([Metadata §9](specifications/proof/paso-proof-metadata.md)).

#### Authorizing Party

- **Breaking** Verify the proof package JWT signed by the Relying Party instead of the Authorization Request: check `typ`, reject any member beyond those defined, check that `vp_token` holds exactly one presentation, and verify the signature with the key bound to `client_id`. The matched entry is the forwarded `transaction_data` entry; check that it targets the presentation's credential query and that its hash equals `transaction_data_hash`, without requiring it to be the first-match entry. Check `aud` and `nonce`, or rebuild the mdoc SessionTranscript, from the package members ([Verify §2, §3](specifications/proof/paso-proof-verify.md)). Accept `sha-256`, or the algorithm the rulebook names ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** Check `display_locale` against the rendering mode, which follows from the type. If the rulebook has a Static Presentation section, the entry was rendered statically: check that it carries no ad-hoc `metadata` and that `display_locale` is one of the rulebook's language tags. Otherwise it is a tag for which every `display` and `ui_labels` array has an entry, or `default` if every array has a default entry. Always check `metadata_integrity` ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** Verify ad-hoc metadata: the client is listed in `adhoc_metadata_clients`, the type is not published, and the object conforms. For types used only with ad-hoc metadata, check the `payload` against that metadata ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** The `amr` risk signal and the `amr` check are removed. SCA rests on holder binding, whose user authentication requirements the Attestation Provider verifies at issuance ([Core §4.2](specifications/paso-core.md), [Verify §3](specifications/proof/paso-proof-verify.md), [Registry §1.2](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** If you expose the proposed endpoint, accept only a signed JWT or a JWE containing one. Verify the signature, `typ` and certificate chain, and respond `401` on failure ([Verify §4](specifications/proof/paso-proof-verify.md)).
- **Breaking** Check the `risk_signals` value against `risk_signals_integrity` before the risk-signal checks, and reject if either is present without the other ([Verify §3](specifications/proof/paso-proof-verify.md), [Risk Signals §6](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** The Wallet version is no longer in the holder binding proof. Read it from `wallet_version` in Device Basics, where a risk signal profile requires that signal ([Core §6.1](specifications/paso-core.md), [Registry §2.5](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** Stop checking `request_integrity`, and stop comparing the `response_mode` risk signal with the request, which you no longer receive. Reject mdoc presentations authenticated with a device MAC. Reject holder binding proofs older than the maximum age that applies (should) ([Core §6.1, §6.3](specifications/paso-core.md), [Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** Resolve the effective signal set from the referenced profiles only, without enumerations, and accept the status `unsupported` ([Risk Signals §2.3, §4.1, §6](specifications/proof/paso-proof-risk-signals.md), [Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** Hold the private key of every published risk signals encryption key. Reject a plaintext risk signals container, decrypt it, and run the risk-signal checks yourself; there is no separate key holder ([Risk Signals §6, §6.1](specifications/proof/paso-proof-risk-signals.md), [Verify §3](specifications/proof/paso-proof-verify.md)).
- **New** You may delete the risk signals after your risk assessment. The retained proof package stays verifiable, and re-verification skips the risk-signal checks ([Risk Signals §6.2](specifications/proof/paso-proof-risk-signals.md), [Verify §3](specifications/proof/paso-proof-verify.md)).
- **Clarified** Keep applying the rulebook's risk signal profiles when verifying, as in draft-2, even where the Wallet does not implement the rulebook and follows the signed credential metadata ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** `transaction_data_hash` is computed over the entry's base64url string as received ([Core §6.1](specifications/paso-core.md)).
- **Clarified** For Payment, `payee.name` must correspond to the registered name; an abbreviation, as in SEPA credit transfers, is acceptable ([Payment §2](rulebooks/transaction_data/Payment.md)).
- **Clarified** `requires` is part of the matched entry and covered by its hash. You do not receive or check the presentations it names ([Verify §2.2](specifications/proof/paso-proof-verify.md), [Core §7.4.3](specifications/paso-core.md)).

#### Rulebook authors

- **Breaking** The Credential Rulebook of a PaSO Credential used for Strong Customer Authentication must specify the holder binding and user authentication requirements by which its presentations meet PSD2 Article 97. They must require user authentication for each use of the key, and the rulebook must specify how the Attestation Provider verifies them at issuance, for example through a key attestation. Do not reference the removed `amr` signal type in risk signal profiles ([Core §4.2](specifications/paso-core.md)).
- **Breaking** The Generic and Mandate rulebooks are removed. Types that relied on them need their own rulebook or ad-hoc metadata ([Core §5.1](specifications/paso-core.md)).
- **Breaking** Reference risk signal profiles; a rulebook no longer enumerates signals directly ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** A rulebook no longer requires encryption of risk signals; it is always required ([Risk Signals §7.2](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** A rulebook may lower the maximum length of a displayed claim value, but must not raise it ([View §3.1](specifications/paso-view.md)).
- **New** A rulebook may include a Static Presentation section, which becomes part of the type's immutable semantic structure. It defines what is shown, the meaning of the actions, and the strings in each of its languages, with a fallback language and an optional security hint. The type is then always rendered statically. The Payment rulebook is an example ([Core §5.3](specifications/paso-core.md), [Payment §3](rulebooks/transaction_data/Payment.md)).
- **New** A rulebook may name a hash algorithm other than `sha-256` for `transaction_data_hash` ([Core §6.1](specifications/paso-core.md)).
- **New** A rulebook may declare a claim as `long_text`, including in a Static Presentation section ([View §3](specifications/paso-view.md)).
- **Clarified** Obligations are stated by role. Wallets build rulebooks in and do not fetch them at runtime, and a type used only with ad-hoc metadata needs no rulebook ([Core §5.1, §5.5](specifications/paso-core.md)).

### Changes by document

#### Introduction

- **Clarified** The overview presents two rendering modes, determined by the type: static rendering from the rulebook for types whose rulebook has a Static Presentation section, and dynamic rendering, which every Wallet supports, for all others ([Introduction §6](index.md)).
- **Clarified** Strong Customer Authentication is attributed to holder binding, not to the `amr` claim. The authentication factors are verified at issuance, not reported with each transaction ([Introduction §4.1, §7 and §9.1](index.md)).
- **Clarified** Generic transaction types, such as login or limit changes, are served by ad-hoc metadata instead of a generic rulebook ([Introduction §6.2, §6.3](index.md)).
- **Clarified** The proof package hand-off uses a proposed endpoint with a signed, optionally encrypted envelope, and a payment scheme may define its own ([Introduction §4.2 and §7.2](index.md)).
- **Clarified** The proof package includes the risk signals when sent, the sequence diagrams show the `risk_signals` response parameter, and risk signals can be deleted while the evidence stays verifiable ([Introduction §4.2, §7 and §9](index.md)).
- **Clarified** The proof package is minimal and signed by the relying party. When a payment is combined with other credentials, the authorizing party receives neither those presentations nor the request. The holder binding proof no longer lists an integrity value over the request ([Introduction §3.1, §4.1, §4.2, §7 and §9.6](index.md)).
- **Clarified** The holder binding proof no longer lists the Wallet version ([Introduction §4.1](index.md)).
- **Clarified** The third-party sequence diagram shows the risk signals beside the proof package as always encrypted to the authorizing party ([Introduction §7.2](index.md)).
- **Clarified** The advanced profile bullet mentions conditional entries ([Introduction §5](index.md)).
- **Clarified** The note on other standardization layers names TS12 and links to the comparison ([Introduction §1.2](index.md)).

#### PaSO Core

- **Breaking** `display_locale` reports the `locale` tag of the rendered metadata entries, or the string `default` when the default entries were rendered. In static rendering it is the selected language tag of the rulebook and never `default` ([Core §6.1](specifications/paso-core.md)).
- **Breaking** The Wallet renders one consent screen from a single locale or entirely from default entries, and `display_locale` reports that selection; it is no longer the priority-list locale ([Core §7.2](specifications/paso-core.md)).
- **Breaking** The Credential Rulebook of a PaSO Credential used for Strong Customer Authentication shall specify the holder binding and user authentication requirements by which its presentations meet PSD2 Article 97. These requirements shall require user authentication for each use of the credential key, and the rulebook shall specify how the Attestation Provider verifies them at issuance, for example through a key attestation per OpenID4VCI Appendix D ([Core §4.2](specifications/paso-core.md)).
- **Breaking** A presentation carries exactly one PaSO Credential. The credential query identifiers referenced by PaSO-targeted entries form a single slot, the PaSO slot. Every alternative of its credential set contains exactly one of them, and that set is not optional. Without `credential_sets`, the PaSO entries reference exactly one credential query. No such query sets `multiple` to `true`. A Wallet rejects a request that breaks these rules ([Core §7.3, §7.4.1](specifications/paso-core.md)).
- **Breaking** Failures have one of three consequences: rejecting the request, excluding the credential, or making the entry not compatible with the credential. A locale-selection failure and a missing encryption key are now entry-level, so the Wallet falls back to the next entry instead of excluding the credential ([Core §7.5](specifications/paso-core.md)).
- **Breaking** The `risk_signals` claim is replaced by `risk_signals_integrity`, the W3C SRI value of the risk signals container sent next to `vp_token`; for mdoc it is a `tstr` data element ([Core §6.1, §6.3](specifications/paso-core.md)).
- **Breaking** `wallet_instance_version` is removed from the SCA response claims; the Relying Party no longer receives the Wallet version ([Core §6.1, §6.3](specifications/paso-core.md)).
- **Breaking** `request_integrity` is removed from the SCA response claims. The proof binds the Relying Party, the session and the transaction data through `aud` and `nonce` or the SessionTranscript, and `transaction_data_hash`, and can be verified without the request ([Core §6.1, §6.3](specifications/paso-core.md)).
- **Breaking** mdoc device authentication uses `deviceSignature`; `deviceMac` is not allowed ([Core §6.3](specifications/paso-core.md)).
- **Breaking** Conditional entries: the new `requires` parameter, §7.4.3 with its request conditions, entry selection under the current selection, blocking a selection that no entry applies to, and the Relying Party's check. Simple-profile requests carry no `requires`. Annex A.8 shows a loyalty discount ([Core §7.1, §7.3, §7.4.2, §7.4.3, §7.5, A.8](specifications/paso-core.md)).
- **Clarified** The Authorizing Party verifies the proof package on its own and does not receive the presentation request or the presentations of other credentials ([Core §2](specifications/paso-core.md)).
- **New** A Transaction Data Type Rulebook may include a Static Presentation section, which defines the static presentation and its strings per language. A type with such a section is always rendered statically; its entry is not compatible if the Wallet does not implement the rulebook or the entry carries ad-hoc metadata. The section is part of the immutable semantic structure of the type ([Core §5.3, §7.5](specifications/paso-core.md)).
- **New** A type used only with ad-hoc metadata needs no rulebook ([Core §5.1](specifications/paso-core.md)).
- **New** In the simple profile, several credentials may match the credential query; the user selects one, and the display follows the selection. The simple profile's boundary is stated exactly, and every other PaSO request is in the advanced profile ([Core §7.3, §7.4](specifications/paso-core.md)).
- **Clarified** Strong Customer Authentication is established by holder binding as required by the Credential Rulebook. The authentication methods are neither an SCA response claim nor a risk signal ([Core §4.2, §6.1](specifications/paso-core.md)).
- **Clarified** `metadata_integrity` is always present. For a type rendered statically, it identifies the signed credential metadata JWT that lists the type. Where ad-hoc metadata is used, it identifies the signed credential metadata JWT that authorised the Relying Party ([Core §6.1](specifications/paso-core.md)).
- **Clarified** `transaction_data_hash` is computed over the base64url string of the entry exactly as received, without decoding. `transaction_data_hash_alg` is `sha-256` unless the rulebook names another algorithm. These claims are PaSO's representation of transaction data under OpenID4VP §8.4; PaSO does not use `transaction_data_hashes` ([Core §6.1](specifications/paso-core.md)).
- **Clarified** Rulebook obligations are stated by role. A Wallet applies the rulebooks it has built in and otherwise relies on the signed credential metadata, which the Attestation Provider keeps consistent with the rulebook ([Core §5.5](specifications/paso-core.md)).
- **Clarified** Entry compatibility is defined once for both profiles, including when a `payload` conforms ([Core §7.5](specifications/paso-core.md)).
- **Clarified** Rulebooks reference risk signal profiles but no longer require encryption, which is always applied. Annex A.2 and A.3 show encrypted risk signals containers ([Core §5.5, Annex A](specifications/paso-core.md)).
- **Clarified** The Relying Party keeps displayed claim values within the limits of View §3.1 and Metadata §3.3 ([Core §5.5](specifications/paso-core.md)).

#### PaSO View

- **Breaking** Labels are plain text. The `display_type` parameter and the value types `mini_markdown` and `template:*` are removed ([View §2, §3](specifications/paso-view.md)).
- **Breaking** A `transaction_data` entry may contain at most 10 displayed claim values; otherwise it is not compatible. This replaces the Wallet-defined bound of at least 200 rendered items ([View §2](specifications/paso-view.md)).
- **Breaking** Images must be PNG or JPEG. SVG is no longer supported, and the Wallet sends `Accept: image/png, image/jpeg` ([View §3](specifications/paso-view.md)).
- **Breaking** Locale selection is redefined. The available tags are the locales present in every considered array. The Wallet applies RFC 4647 Lookup for each locale of its priority list, then falls back to the default entries; if neither succeeds, the entry is not compatible ([View §4](specifications/paso-view.md)).
- **Breaking** Static rendering replaces the draft-2 permission for a dedicated UI. A type whose rulebook has a Static Presentation section is always rendered statically, from the rulebook alone: the Wallet uses the rulebook's strings, in a language selected by Lookup among the rulebook's languages with its fallback language, and no display data from the credential metadata, including `security_hint`. If the Wallet does not implement that exact type and version, or the entry carries ad-hoc metadata, the entry is not compatible. No party chooses the mode ([View §5](specifications/paso-view.md)).
- **Breaking** New §3.1 sets maximum lengths for displayed claim values, with a code-point cap. §2 extends the prohibition of truncation and the display obligation from labels to values, and the denial action is available at all times ([View §2, §3.1, §5.3](specifications/paso-view.md)).
- **New** New value type `long_text` for text of up to 2,000 grapheme clusters, shown in a dedicated view that the user must read before confirming. New §6.6 explains why ([View §2, §3, §3.1, §6.6](specifications/paso-view.md)).
- **Clarified** View applies to both the simple and the advanced profile and no longer requires the advanced profile ([View §1.1](specifications/paso-view.md)).
- **Clarified** Security Considerations move to §6 (new §6.5 on the claim-value limit), References to §7, and Annex A.1 adds locale-selection examples ([View](specifications/paso-view.md)).
- **Clarified** §6.2 covers values as well as labels, and §6.5 notes that bounded values bound the consent screen ([View §6.2, §6.5](specifications/paso-view.md)).

#### Metadata Module

- **Clarified** Ad-hoc metadata is covered by `transaction_data_hash` alone, as part of the entry ([Metadata §5.4](specifications/proof/paso-proof-metadata.md)).
- **Breaking** The issuer-signed ad-hoc metadata JWT (`adhoc-transaction-metadata+jwt`) is removed. Ad-hoc metadata is now a plain `metadata` object in the `transaction_data` entry. Only a Relying Party listed in `adhoc_metadata_clients` may supply it, its authority rests on the signature of the Authorization Request, and it is allowed only for types the signed credential metadata does not list and whose rulebook, where the Wallet implements it, has no Static Presentation section ([Metadata §5](specifications/proof/paso-proof-metadata.md)).
- **Breaking** `ui_labels` is required for every transaction data type rendered dynamically. A type whose rulebook has a Static Presentation section is listed as an empty object, without `claims` or `ui_labels` ([Metadata §3, §3.2](specifications/proof/paso-proof-metadata.md)).
- **Breaking** All `display` and `ui_labels` arrays of a type carry the same set of locales, and either all or none have a default entry. An array has no duplicate locales and at most one default entry. The `locale` value `default` is reserved. At most 10 claims may have a `display` array ([Metadata §3.3](specifications/proof/paso-proof-metadata.md)).
- **Breaking** Labels and displayed claim values must not contain C0 or C1 control characters, U+2028 or U+2029, and a label must not exceed four times its maximum length in code points; a `long_text` value may contain line feeds, at most two in a row ([Metadata §3.3](specifications/proof/paso-proof-metadata.md)).
- **New** `adhoc_metadata_clients` lists the Relying Parties authorised to supply ad-hoc metadata ([Metadata §5.2](specifications/proof/paso-proof-metadata.md)).
- **New** `transaction_data_types` may be empty or omit types. A type the Attestation Provider does not publish is reserved for the Relying Parties it authorises ([Metadata §3](specifications/proof/paso-proof-metadata.md)).
- **Clarified** If locale selection fails for ad-hoc metadata, the entry is not compatible ([Metadata §5.4](specifications/proof/paso-proof-metadata.md)).
- **Clarified** The Wallet may refuse issuance if locale selection fails for the returned metadata ([Metadata §4](specifications/proof/paso-proof-metadata.md)).
- **Clarified** The Annex examples list Payment as an empty object. The examples of dynamic rendering and of ad-hoc metadata use an issuer-defined transfer type, `urn:paso:sca:com.example.bank:transfer:1` ([Metadata Annex A](specifications/proof/paso-proof-metadata.md)).
- **Clarified** Display metadata for SD-JWT VC credentials, previously in the SD-JWT VC and SVG module, is now here: integrity-verified Type Metadata may be used for display, in the priority order of OpenID4VCI §12.2.4 ([Metadata §9](specifications/proof/paso-proof-metadata.md)).
- **Clarified** Annex A.7 publishes the risk signals encryption key of the Authorizing Party ([Metadata Annex A](specifications/proof/paso-proof-metadata.md), [Risk Signals §7.3](specifications/proof/paso-proof-risk-signals.md)).

#### Verify Module

- **Breaking** The ingestion endpoint is a proposal; a payment scheme or rulebook may define another forwarding mechanism. The body is always a signed envelope JWT (`typ` `paso-proof-envelope+jwt`, sender's chain in `x5c`), optionally nested in a JWE (`cty` `JWT`, baseline `ECDH-ES` with `P-256` and `A256GCM`). The plain `application/json` body is removed. The sender may be the Relying Party or a party forwarding on its behalf. `401` means the signature, `typ` or chain failed ([Verify §4](specifications/proof/paso-proof-verify.md)).
- **Breaking** The rendering mode follows from the type. Where the rulebook has a Static Presentation section, the Authorizing Party checks that the entry carries no ad-hoc metadata and that `display_locale` is one of the rulebook's language tags; otherwise it checks `display_locale` against the metadata. It always checks `metadata_integrity`, and verifies ad-hoc metadata: the client is authorised, the type is unpublished, and the object conforms. For types used only with ad-hoc metadata, it checks the `payload` against that metadata. The `amr` check is removed ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** The proof package is a JWT signed by the Relying Party (`typ` `paso-proof-package+jwt`) with the key bound to its `client_id`. It contains only the PaSO presentation, under its credential query identifier, the matched `transaction_data` entry, `client_id`, `nonce` and, where they apply, `origin`, `jwk_thumbprint` and `response_uri`. The Authorization Request, other presentations, other entries and the DCQL query are not forwarded, and the Authorizing Party rejects a package with additional members. Step 1 verifies the package signature instead of the request; step 3 checks `aud` and `nonce`, or rebuilds the mdoc SessionTranscript, from the package; step 4 drops `request_integrity` and adds a maximum age; step 6 no longer compares the `response_mode` signal with the request. The endpoint payload carries the package as `proof_package` ([Verify §2, §3, §4.1](specifications/proof/paso-proof-verify.md)).
- **Breaking** The matched entry is the forwarded entry; its `credential_ids` must contain the presentation's credential query and its hash must equal `transaction_data_hash`. The Authorizing Party does not require it to be the first-match entry. The hash algorithm must be `sha-256` or the one the rulebook names ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Breaking** The `risk_signals` response parameter travels beside the proof package, outside the Relying Party's signature. The Relying Party captures it explicitly, and the endpoint payload carries as `risk_signals`. Step 6 first checks the container against `risk_signals_integrity`. After its risk assessment, the Authorizing Party may delete the container and need not repeat step 6 when re-verifying ([Verify §2, §3, §4.1](specifications/proof/paso-proof-verify.md)).
- **Breaking** Step 6 rejects a plaintext risk signals container and decrypts it with the risk signals encryption key the Authorizing Party holds, then checks the decrypted signals itself ([Verify §3](specifications/proof/paso-proof-verify.md), [Risk Signals §6.1](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** The effective signal set is the union of the referenced profiles ([Verify §3](specifications/proof/paso-proof-verify.md)).
- **Clarified** The Authorizing Party does not check `requires` ([Verify §2.2](specifications/proof/paso-proof-verify.md)).

#### Risk Signals Module

- **Breaking** Risk signals leave the holder binding proof. They travel in a risk signals container, the `risk_signals` Authorization Response parameter next to `vp_token`, always an encrypted structure, and the proof carries only `risk_signals_integrity`. The Wallet encrypts, then hashes, then signs. Verification starts with a container integrity check, and the new §6.2 lets the Authorizing Party delete the container after its risk assessment ([Risk Signals §5, §6, §6.2, §7](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** The effective signal set comes from referenced profiles only. Enumerations in the signed credential metadata and in rulebooks are removed, and ad-hoc metadata carries no risk signal configuration. Profiles for types supported only through ad-hoc metadata come from the new `adhoc_risk_signal_profiles` member of the signed credential metadata ([Risk Signals §3.1, §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** A Wallet implements profiles as a whole. An entry that references a profile the Wallet does not implement is not compatible; a Wallet no longer reports an unimplemented signal as `unavailable` ([Risk Signals §4.2](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** New status `unsupported` for a device or operating system that cannot provide a signal at all. `unavailable` covers failures in the transaction, and `denied` covers a capability switched off for all apps ([Risk Signals §2.2, §2.3, §6](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** Risk signals are always encrypted, to a risk signals encryption key held by the Authorizing Party. The profile `encrypted` member and the metadata `encrypted` flag are removed and are ignored if present. The mdoc container is a `COSE_Encrypt_Tagged` structure ([Risk Signals §3.3, §7](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** An Attestation Provider that references a risk signal profile publishes at least one risk signals encryption key, and only keys whose private key the Authorizing Party holds ([Risk Signals §7.3](specifications/proof/paso-proof-risk-signals.md)).
- **Breaking** §6.1 is now the decryption step. The Authorizing Party decrypts the container and runs every check itself; verification is no longer split with a separate key holder ([Risk Signals §6, §6.1](specifications/proof/paso-proof-risk-signals.md)).
- **New** Annex A.5 publishes the example keys, so the encrypted examples can be reproduced ([Risk Signals Annex A](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** When verifying, the Authorizing Party applies the risk signal profiles of the rulebook, as in draft-2, even where the Wallet does not implement the rulebook ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** A Wallet applies rulebook risk signal profiles only where it implements the rulebook, and otherwise the signed credential metadata ([Risk Signals §4.1](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** Without an integrity-verified encryption key, the entry is not compatible with the credential ([Risk Signals §7.3](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** The risk signals container travels beside the proof package, outside the Relying Party's signature, so deleting it leaves the proof package verifiable ([Risk Signals §6.2](specifications/proof/paso-proof-risk-signals.md)).
- **Clarified** The caution against combining `amr` with encryption (former §7.8) is removed ([Risk Signals §7](specifications/proof/paso-proof-risk-signals.md)).

#### Risk Signal Registry

- **Breaking** Measured signals may report `unsupported`. Device-fact signals report `unsupported` where the platform does not expose the values, and `unavailable` only for a transient failure. Device Motion and Screen Capture report `unsupported` where the device or platform cannot provide the value ([Registry §2, §2.3, §2.4](specifications/proof/paso-proof-risk-signal-registry.md)).
- **New** A profile that includes a measured or device-fact signal type should also include Device Basics, so that `unsupported` can be assessed ([Registry §2](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** The `response_mode` signal is no longer compared with the Authorization Request, which the Authorizing Party does not receive; the Wallet-attested value is authoritative ([Registry §2.7](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** Device Basics gains the required member `wallet_version`; the type keeps `urn:paso:risk:global:device_basics:1`. Device-fact signals may report a property of the Wallet application, and an ecosystem using Device Basics in a third-party flow should require encryption ([Registry §2, §2.5](specifications/proof/paso-proof-risk-signal-registry.md)).
- **Breaking** The Authentication Methods signal type `urn:paso:risk:global:amr:1` is removed, with its `bio_strong` and `bio_weak` values. The authentication methods are a property of the credential key, verified at issuance, and signal types should not be defined for them in any domain. SCA rests on holder binding ([Registry §1.2](specifications/proof/paso-proof-risk-signal-registry.md), [Core §4.2, §6.1](specifications/paso-core.md)).
- **Clarified** Device Basics and App Vendor ID no longer ask ecosystems to require encryption; it is always applied ([Registry §2.5, §2.6](specifications/proof/paso-proof-risk-signal-registry.md)).

#### Log Module

- **Breaking** The Wallet stores the `risk_signals` response parameter with the `vp_token` ([Log §3](specifications/proof/paso-proof-log.md)).
- **Breaking** The Wallet stores its version with each transaction ([Log §3](specifications/proof/paso-proof-log.md)).
- **New** Replay of a statically rendered presentation reproduces the static presentation of the Wallet version recorded in the log, in the language reported in `display_locale` ([Log §5](specifications/proof/paso-proof-log.md)).
- **Clarified** Resolved resources no longer include SVG templates; they are the resources fetched for display, such as remote images ([Log §3](specifications/proof/paso-proof-log.md)).

#### Payment rulebook

- **Breaking** Payment is always rendered statically. A Wallet that does not implement this rulebook cannot process Payment entries. Attestation Providers list Payment as an empty object, without `claims` or `ui_labels`. The `payload` contains exactly the claims of §1; the permission to add internal claims is removed ([Payment §1, §3](rulebooks/transaction_data/Payment.md)).
- **Breaking** `payee.name` is limited to 70 grapheme clusters and must correspond to the registered name; an abbreviation, as in SEPA credit transfers, is acceptable ([Payment §1, §2](rulebooks/transaction_data/Payment.md)).
- **New** Static Presentation section: `amount` and `payee.name` are shown on the same screen as the affirmative action, `payee.logo` may be shown, and the other claims are not shown. The strings are defined in English (fallback), German and French, without a security hint. The examples show static renderings in English and French. References move to §4 ([Payment §3](rulebooks/transaction_data/Payment.md)).

#### Default risk profile

- **Breaking** Only Wallets that implement the profile can be used for types that reference it. A tighter `max_age` requires an additional profile instead of an enumeration, and `unsupported` is among the reported statuses ([Default](rulebooks/risk_profiles/Default.md)).
- **Clarified** The `encrypted` member is removed; encryption no longer depends on the profile ([Default](rulebooks/risk_profiles/Default.md)).

#### PaSO and TS12

- **New** An informative page compares PaSO with TS12 v1.0.1: the shared foundation, where PaSO goes further, where it deliberately departs, and questions to the authors of TS12 ([PaSO and TS12](ts12-comparison.md)).

#### Removed

- The Generic rulebook (`urn:paso:sca:global:generic:*`). Generic use cases use ad-hoc metadata.
- The Mandate rulebook (`urn:paso:sca:global:mandate:*`).
- The SD-JWT VC and SVG module. Its display-metadata rules moved to Metadata §9; SVG images are no longer supported.
- The value types `mini_markdown` and `template:*`, and the `display_type` parameter.
- The issuer-signed ad-hoc metadata JWT (`adhoc-transaction-metadata+jwt`).
- The Authentication Methods risk signal type (`urn:paso:risk:global:amr:1`) and its `bio_strong` and `bio_weak` values.
- Risk signal enumerations (`risk_signals`) in the signed credential metadata and in Transaction Data Type Rulebooks.