# PaSO and TS12

_This page is informative. It compares PaSO draft-3 with version 1.0.1 (30 January 2026) of [TS12, "Specification of Strong Customer Authentication (SCA) Implementation with the Wallet"][ts12], published by the European Commission for the European Digital Identity Wallet. Where this page and a specification differ, the specification governs._

Section 1 is written for readers without a technical background. Section 2 lists what the two documents share. Section 3 takes up ten issues. For each, it puts a question to the authors of TS12 and describes how PaSO handles the issue.

## 1 In brief

When a person pays online, the bank must make sure that it is really its customer, and that the customer agreed to this amount for this recipient. European law calls this Strong Customer Authentication. The European Digital Identity Wallet can do this job: the bank places a digital credential in the wallet, and the wallet shows the payment and asks the person to confirm it.

**What TS12 established.** TS12 is the European Commission's specification for this. It sets out the basic idea, and PaSO shares it: the bank issues a credential into the wallet; a shop or the bank sends the details of a transaction to the wallet; the wallet shows them in the person's language; the person confirms; and the wallet signs a proof that ties the confirmation to exactly these details. TS12 also defines the data for four kinds of transactions: payments, logins, access to account information, and mandates.

**What PaSO adds.** PaSO starts from the same idea and follows it through to the points that count when something goes wrong or something new is needed: what exactly the person saw, what remains as evidence, and how a bank brings its own kinds of transactions into every wallet. It makes rules precise that TS12 leaves open, and it adds parts that TS12 does not have, such as risk signals for the bank.

| Question | TS12 | PaSO |
| --- | --- | --- |
| Which credentials can be used? | The wallet knows two technical formats for credentials. TS12 covers one of them. | Both formats, under the same rules. |
| How does a bank correct the text of a confirmation screen? | Where the text is protected against tampering, by issuing its credentials again. | By publishing a newly signed description. The credentials stay as they are. |
| In which language is the transaction shown? | In a language the bank supplied. Which one is left to the wallet and is not recorded. | In a language chosen by a fixed rule and never mixed. The proof records which one was shown. |
| How does a bank bring in its own transactions, such as a login or a change of limit? | Four kinds are built in, and a login is described by one line of text. Other kinds are optional for wallets. | The bank describes each of its transactions itself: the details, the wording, the translations and the security advice. No wallet update is needed. |
| How does the bank judge the risk of fraud? | The wallet reports how the person authenticated. | The wallet sends defined risk signals that only the bank can read. |
| What if the person can choose between several cards or accounts? | Left open. | It is defined what the wallet shows and what it signs for each choice. |
| What if there is a dispute? | The wallet notes the transaction number and the recipient. | The wallet keeps the request, the answer and the text that was shown, so the transaction can be replayed. |
| How is a standard transaction, such as a payment, defined? | As a data format. | As a complete rulebook that also fixes the wording, what confirming means and what the bank checks. |
| What does the person see? | Details ranked by importance. Less important ones may sit on a second screen or be left out. | Everything that matters for the decision, in full, before the person can confirm. Lengths and formats follow fixed rules. |
| How does the wallet check the data it receives? | Against a description written in a general-purpose schema language. | Against the same simple list of fields that also drives the display. |

PaSO's answers differ from TS12 in the data that is exchanged. The two cannot be used interchangeably: a wallet or a bank has to support each one separately.

## 2 Shared foundation

PaSO takes its foundation from TS12. Both build on OpenID for Verifiable Presentations, and the ideas in the following table are the same in both documents. Section references are to TS12 v1.0.1 and to the PaSO draft-3 documents.

| Shared idea | TS12 | PaSO |
| --- | --- | --- |
| A credential issued by the payment service provider, bound to the wallet and presented for Strong Customer Authentication | §2.1, §2.2 | [Core §1.4, §2][core] |
| Dynamic linking through the OpenID4VP `transaction_data` parameter, extended with a `payload` object that carries the transaction details | §2.4, §4.2 | [Core §7.1][core] |
| The issuer's metadata lists, in `transaction_data_types`, the transaction types a credential may be used with | §2.3, §4.1 | [Metadata §3][metadata] |
| Localised labels for each claim, and a catalogue of UI labels with the same four identifiers: `affirmative_action_label`, `denial_action_label`, `transaction_title` and `security_hint` | §3.3.2, §3.3.3 | [Metadata §3.1, §3.2][metadata] |
| The wallet stops when the transaction type is not permitted for the credential or the payload does not conform to its definition | §3.2 | [Core §7.5][core] |
| The transaction is displayed to the user before the user confirms | §3.3.1 | [Core §5.3][core], [View §2][view] |
| A fresh `jti` in the proof serves as the authentication code that PSD2 requires | §3.6 | [Core §6.1][core] |
| Two flows: the wallet presents to the issuer (issuer-requested, first-party) or to another party (third-party-requested, third-party) | §2.1 | [Core §3][core] |
| Rulebooks complement the specification | §1.2 | [Core §4, §5][core] |
| A payment can be combined with other attestations in one request | §3.4 | [Core §7.4][core] |
| The same ISO 20022 codes for the frequency of recurring transactions | §4.3.1 | [View §3][view] |
| The wallet keeps a log of transactions | §5.3 | [Log §3][log] |

PaSO keeps TS12's names where the meaning is the same: the `payload` parameter, the `transaction_data_types` map and the four UI label identifiers are spelled identically in both.

## 3 Ten issues, with questions to the authors of TS12

Each of the following issues arises when TS12 is read with an implementation, a bank's daily operation or a later dispute in mind. Each is stated with the TS12 sections it concerns, followed by a question to the authors of TS12 and by the way PaSO handles it. The questions are meant as contributions to the discussion of TS12. A question does not imply that TS12 could not settle the issue as well, in the document itself or in an SCA Attestation Rulebook.

### 3.1 Credential formats

**The issue.** TS12 v1.0.1 covers the SD-JWT VC format only (§1.2), and its mechanisms are features of that format. An SCA Attestation is recognised, and its transaction types are listed, through the SD-JWT VC type metadata (§3, §2.3, §4.1). The claim metadata extends that of SD-JWT VC (§3.3.2). The metadata is protected with the `#integrity` claims of SD-JWT VC (§4.1.2). The proof is the Key Binding JWT (§3.6).

**Question to the authors of TS12.** How will attestations in another format, such as ISO mdoc, be used for Strong Customer Authentication, when recognition, metadata, integrity protection and proof are each defined through a feature of SD-JWT VC?

**How PaSO handles it.** PaSO defines each concept once, independently of the credential format, and maps it to a format in a short profile.

- Transaction data are recognised by their type identifier, not by a property of the credential ([Core §5.2][core]).
- The metadata is the credential metadata of OpenID4VCI, which exists for every format. The signed metadata names the format and the credential type it belongs to ([Metadata §2, §4][metadata]).
- The claims of the proof are defined once ([Core §6.1][core]). They are carried in the Key Binding JWT for SD-JWT VC and as device-signed data elements for mdoc ([Core §6.2, §6.3][core]).
- Risk signals and the verification by the bank are specified for both formats in the same way ([Risk Signals §5.1, §5.2][risk], [Verify §3][verify]).

### 3.2 Integrity of the metadata

**The issue.** The metadata of an attestation defines the consent screen: which transaction types are permitted and which labels are shown. In TS12 it is published as SD-JWT VC type metadata (§2.3, §4.1.1). It is protected by hash values that the attestation itself carries, and using them is recommended, not required. TS12 states the consequence: any change to the metadata makes the integrity check fail, invalidates the attestation, and makes re-issuance necessary (§4.1.2).

**Question to the authors of TS12.** How does an attestation provider correct a label, add a language or permit a further transaction type without issuing every attestation again? And where the integrity claims are not used, what protects the metadata that defines the consent screen?

**How PaSO handles it.** PaSO protects the metadata with a signature instead of a hash in the credential.

- The attestation provider serves the metadata as a signed JWT ([Metadata §4][metadata]). A wallet does not accept a PaSO credential without it ([Metadata §3][metadata]).
- Each time the wallet relies on the metadata, it verifies the signature, the certificate chain or the issuer's key set, and the expiry. It also verifies that the metadata belongs to the credential: same issuer, same credential type, and the same certificate root and subject, or the same key set ([Metadata §7][metadata]).
- The signed metadata expires, and the wallet renews it from its URI. A change takes effect with the renewal, and the credential stays untouched ([Metadata §4, §8][metadata]).
- The proof names, by an integrity value, the exact metadata the wallet relied on. The text the user saw thereby becomes evidence ([Core §6.1][core]).

### 3.3 Language

**The issue.** In TS12, labels carry a language tag (§3.3.2, §3.3.3), and the wallet stops when localised names or labels are not available (§3.3.1). TS12 does not specify which language the wallet chooses when the user's language is not offered exactly, or whether one screen may combine labels in different languages. The response does not record the language that was shown (§3.6).

**Question to the authors of TS12.** Which language does a wallet choose when several are offered and none matches the user's settings exactly, may a consent screen mix languages, and how can it be established later which text the user saw?

**How PaSO handles it.** PaSO specifies the selection and records its result.

- The wallet keeps an ordered list of the user's languages and matches it against the offered ones with the Lookup scheme of RFC 4647. A user with `de-CH`, for example, is shown `de` ([View §4][view]).
- The whole consent screen comes from one locale, or entirely from default entries when no language matches. All labels of a transaction type have to be offered in the same set of locales ([View §4][view], [Metadata §3.3][metadata]).
- For a statically rendered type, the rulebook lists the languages and names a fallback language ([View §5.4][view]).
- The proof carries the locale that was rendered as `display_locale`, or the value `default` when the default entries were shown ([Core §6.1, §7.2][core]).

### 3.4 A bank's own use cases

**The issue.** A bank applies Strong Customer Authentication to far more than payments: logins, changes of limits, new payees, security settings, mandates. A single bank can have up to several hundred such use cases, each with its own data, wording and translations. TS12 builds four types into every wallet, and a login or a risky action is described by one free-text `action` string and an optional service name (§4.3, §4.3.2). A further type has to be listed, with its schema, claim metadata and labels, in the type metadata of the attestation before it can be used (§3.2, §4.1), and wallets may, but need not, support types beyond the four (§4.3). The labels and the security hint are fixed per type in that metadata (§3.3.3). Where the integrity claims are used, a new or changed type means re-issuance (§4.1.2).

**Question to the authors of TS12.** How does a bank bring several hundred use cases into the wallet, each with its own fields, wording and translations, and how does it change them, without a wallet release and without issuing its attestations again?

**How PaSO handles it.** PaSO has an ad-hoc mode for this ([Metadata §5][metadata]).

- The bank supplies the complete definition of a transaction type with the request itself: the fields, how each is formatted, the labels in each language, the title, the labels of the two actions and the security hint ([Metadata §5.1, §3.1, §3.2][metadata]). The consent screen can thereby fit the individual use case, down to a security hint written for it.
- Every bank can define its own types under its own identifier, and such a type needs no published rulebook ([Core §5.1, §5.2][core]).
- Every wallet renders such a type generically, without code for it ([View §2][view]).
- The mode is confined. Only relying parties that the issuer names in its signed metadata may use it, typically the bank itself, and the wallet authenticates them through the signature of the request ([Metadata §5.2, §5.3][metadata]). It cannot replace a type the issuer has published or a type with a rulebook-defined screen ([Metadata §5.1, §5.3][metadata]). The display rules of Section 3.9 apply unchanged ([Metadata §5.1][metadata]).
- The definition is part of the transaction data that the proof covers, so the proof records what was displayed ([Metadata §5.4][metadata]).

### 3.5 Risk signals

**The issue.** TS12 defines no risk signals. The response carries two fixed claims next to the proof of consent: the response mode of the request and the authentication methods the wallet applied (§3.6). Observations about the device and its environment, which the fraud detection of banks relies on today, have no place in it.

**Question to the authors of TS12.** How do risk-relevant observations, such as the location of the device or an ongoing call, reach the ASPSP? Who decides which of them a wallet has to deliver, and how are they kept from a third party that forwards the response?

**How PaSO handles it.** PaSO defines a framework for risk signals and their processing ([Risk Signals §2][risk]).

- **What is collected.** Signal types are defined in a registry: geolocation, call activity, device motion, screen capture, device basics, app vendor ID and response mode ([Risk Signal Registry §2][registry]). A profile bundles signal types and states for each whether it is required and how old it may be. A credential's signed metadata or a rulebook references the profiles that apply ([Risk Signals §3, §4.1][risk]). PaSO publishes a [default profile][default].
- **What the wallet does.** It reports every required signal, with a status that says why when a value could not be measured ([Risk Signals §2.3, §4.2][risk]).
- **How it travels.** The signals travel next to the presentation, encrypted so that only the party that authorises the transaction can read them, and the proof binds them by an integrity value ([Risk Signals §5, §7][risk], [Core §6.1][core]).
- **What the bank does.** It verifies integrity, completeness and freshness. The risk decision itself remains its own ([Risk Signals §6][risk], [Verify §3][verify]). It may delete the signals after the assessment, and the proof stays verifiable ([Risk Signals §6.2][risk]).

### 3.6 Credential choices and alternative transaction data

**The issue.** TS12 notes that a request can combine an SCA Attestation with other attestations, and leaves the details of such queries to rulebooks (§3.4). It does not specify what happens when the user can choose, for example between two cards, or when the transaction data differ with the choice, for example another version of a type for an older attestation, or a lower amount when a loyalty card is presented.

**Question to the authors of TS12.** When the user can choose between credentials, and the transaction data depend on that choice, what does the wallet display, how does the display follow the selection, and which data does the wallet sign?

**How PaSO handles it.** PaSO specifies this in two profiles.

- **Simple profile, for every wallet.** A request carries one transaction data entry for one credential query. The user picks among the matching credentials, and the wallet shows the transaction as rendered for the selected one ([Core §7.3][core]).
- **Advanced profile, optional.** A request carries several entries and uses the credential sets of the query language ([Core §7.4][core]).
    - The alternatives have to be transposable: they decompose into independent choices, so that a selection in one never restricts another. A wallet stops when they do not ([Core §7.4.1][core]).
    - Exactly one PaSO credential is presented ([Core §7.4.1][core]).
    - For the selected credential, the first compatible entry in the order of the request applies. A relying party can thereby offer a newer version of a type first and an older one as a fallback ([Core §7.4.2][core]).
    - An entry can be conditional: it applies only when the user also presents another credential ([Core §7.4.3][core]).
- **In both.** The display follows the selection, and the proof carries the hash of the one entry that applied ([Core §6.1, §7.4.2][core]). Core Annex A.5 to A.8 give worked examples.

### 3.7 Replay of a transaction

**The issue.** For each transaction, a TS12 wallet adds to its general log the transaction identifier, the name of the transaction type, the payee name and the legal name of a PISP or AISP (§5.3). The request, the metadata and labels in force, and the language shown are not among the logged items.

**Question to the authors of TS12.** With which records can a user or a bank reconstruct, months later, what was requested, what the consent screen showed and what was signed?

**How PaSO handles it.** A PaSO wallet keeps what is needed to reconstruct a transaction.

- For each transaction, completed or not: the request as received, the presentation as delivered, the risk signals parameter, every external resource that was fetched with its content and integrity value, the time, and the version of the wallet ([Log §3][log]).
- For each credential: every signed metadata document that was used in a presentation, in all its language variants ([Log §2][log]).
- The proof itself records the locale and the metadata that were used ([Core §6.1][core]).
- From this, a wallet should offer a replay of the request exactly as it happened, with the credential choices the user made. For a statically rendered type, the replay reproduces the screen of the recorded wallet version in the recorded language ([Log §5][log]).

### 3.8 Static and dynamic transaction data

**The issue.** TS12 defines four data schemas in the document itself (§4.3.1 to §4.3.4). All four are processed in the same way: a schema validates the data, and the labels come from the attestation's metadata (§3.2, §3.3.1). A schema defines the structure of the data. The wording of the consent screen, what confirming means and what the ASPSP checks are not part of it. TS12 has no separate path for transaction types that are not standardised.

**Question to the authors of TS12.** For a standardised type such as a payment, where are the wording of the consent screen, the meaning of the confirmation and the checks of the ASPSP defined, so that a payment looks the same and is verified the same everywhere? And how is a type treated that is not standardised?

**How PaSO handles it.** PaSO distinguishes two cases. The transaction type decides which one applies; no party chooses ([View §5.1][view]).

- **Statically defined, by a rulebook.** A Transaction Data Type Rulebook with a Static Presentation section defines the type completely: the meaning of each claim, what is displayed and how prominently, what the affirmative and the denial action mean, and the exact strings in each language ([Core §5.3][core], [View §5][view]). It also defines what the authorising bank verifies. A wallet builds the rulebook in ([Core §5.5][core]), and the issuer's metadata lists the type without any display data ([Metadata §3][metadata]). Basic Payments is the example: it fixes the screen in three languages and has the bank check the payee's identifier against a public register ([Payment rulebook §2, §3][payment]).
- **Dynamically supplied.** Every other type is rendered generically from metadata, which comes from the issuer's signed metadata or, in the ad-hoc mode of Section 3.4, with the request ([View §2][view], [Metadata §3, §5][metadata]). Every wallet supports this ([View §1.1][view]).
- **Outside the specification.** Rulebooks are separate documents with versioned identifiers, and a published type does not change ([Core §5.2, §5.3][core]). A new standardised use case is a new rulebook, not a new version of the specification.

### 3.9 What the consent screen must show

**The issue.** TS12 requires the wallet to display the transaction "in a clear, understandable and accurate manner" (§3.3.1). The issuer assigns each parameter one of four levels: a level 3 parameter may sit on a supplementary screen that the user has to open, a level 4 parameter may be omitted, and level 3 is the default. Maximum lengths exist for the four UI labels only (§3.3.3). TS12 does not specify how a value is formatted, whether a long label or value may be cut, which characters a label may contain, or how many values one screen may carry.

**Question to the authors of TS12.** Which rules make sure that two wallets show the same transaction in a comparable way: how amounts and dates are formatted, what happens to a long label or value, which characters are allowed, and what the user must have seen before the confirmation can be given?

**How PaSO handles it.** PaSO states what is displayed and how.

- **What.** A claim is either relevant to consent, and then has display information, or an internal value. Every claim with display information and every UI element has been shown before the confirmation action is enabled. The denial action is available at all times ([View §2][view], [Metadata §3.1][metadata]).
- **In full.** A wallet never truncates a label or a value. Each has a maximum length, a wallet is able to show anything within the limits in full, and a transaction that exceeds them is not processed ([View §2, §3.1][view], [Metadata §3.3][metadata]).
- **Formatting.** Each displayed value has a value type that fixes how it is formatted: an amount with its currency, a date, a frequency, an image, a URL, a long text. Every wallet supports all value types ([View §3][view]).
- **Limits.** Labels are plain text without control characters or directional overrides ([Metadata §3.3][metadata]). A transaction shows at most ten values, in the order of the metadata, and at most one long text, which has a view of its own that the user opens before confirming ([View §2, §3][view]).
- **Reasons.** The security considerations explain each rule, for example why truncation is prohibited ([View §6][view]).

### 3.10 Describing the payload without JSON Schema

**The issue.** In TS12 the payload is described twice: by a JSON Schema, embedded or referenced by URI, against which the wallet validates it (§3.2, §4.1), and by claim metadata with paths, from which the wallet takes the labels (§3.3.2). A wallet therefore needs a JSON Schema validator. JSON Schema is a large language with several dialects: a schema can reference further schemas by URL, contain regular expressions and combine subschemas.

**Question to the authors of TS12.** Which dialect and which features of JSON Schema does a wallet have to support? May a schema reference further schemas that the wallet has to fetch? And how are the schema and the claim metadata of a type kept consistent?

**How PaSO handles it.** PaSO does not use JSON Schema.

- The payload is described by claims metadata only: a list of claims, each with a path, in the notation that OpenID4VCI and the queries of OpenID4VP already use ([Metadata §3.1][metadata]).
- A payload conforms when it contains no field outside the listed paths, all mandatory claims are present and every value matches its value type ([Core §7.5][core]).
- One description serves validation and display, so the two cannot diverge, and a payload cannot carry a field the metadata does not describe.
- A wallet evaluates no schema language supplied by another party. There are no remote references to resolve, no regular expressions to run and no differences between validators or dialects, which removes a known source of security issues. The size of the description is bounded ([Metadata §3.3][metadata]).
- Rules that a list of paths cannot express belong in the rulebook of the type. A wallet that implements the rulebook applies them, and the authorising bank verifies the payload against the rulebook ([Core §5.5][core], [Verify §3][verify]).

[ts12]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md
[core]: specifications/paso-core.md
[view]: specifications/paso-view.md
[metadata]: specifications/proof/paso-proof-metadata.md
[verify]: specifications/proof/paso-proof-verify.md
[log]: specifications/proof/paso-proof-log.md
[risk]: specifications/proof/paso-proof-risk-signals.md
[registry]: specifications/proof/paso-proof-risk-signal-registry.md
[default]: rulebooks/risk_profiles/Default.md
[payment]: rulebooks/transaction_data/Payment.md
