# PaSO and TS12

_This page is informative. It compares PaSO draft-3 with version 1.0.1 (30 January 2026) of [TS12, "Specification of Strong Customer Authentication (SCA) Implementation with the Wallet"][ts12], published by the European Commission for the European Digital Identity Wallet. Where this page and a specification differ, the specification governs._

Section 1 is written for readers without a technical background. Sections 2 to 4 compare the two documents in detail. Section 5 lists questions to the authors of TS12, and Section 6 maps the sections of TS12 to the PaSO documents.

## 1 In brief

When a person pays online, the bank must make sure that it is really its customer, and that the customer agreed to this amount for this recipient. European law calls this Strong Customer Authentication. The European Digital Identity Wallet can do this job: the bank places a digital credential in the wallet, and the wallet shows the payment and asks the person to confirm it.

**What TS12 established.** TS12 is the European Commission's specification for this. It sets out the basic idea, and PaSO shares it: the bank issues a credential into the wallet; a shop or the bank sends the details of a transaction to the wallet; the wallet shows them in the person's language; the person confirms; and the wallet signs a proof that ties the confirmation to exactly these details. TS12 also defines the data for four kinds of transactions: payments, logins, access to account information, and mandates.

**What PaSO adds.** PaSO starts from the same idea and follows it through to the points that count when something goes wrong or something new is needed: what exactly the person saw, who checks the proof and with what, what remains as evidence, and how a new kind of transaction reaches every wallet. It makes rules precise that TS12 leaves open, and it adds parts that TS12 places outside its scope, above all the hand-over of the proof to the bank.

| Question | TS12 | PaSO |
| --- | --- | --- |
| Who may ask the wallet for a payment? | A signed request is recommended. An unsigned one leads to a warning and can still go ahead if the person agrees. | Only a signed request is processed. |
| What does the person see? | Labels supplied by the bank, ranked by importance. Less important details may sit on a second screen or be left out. | For payments, the same wording in every wallet. Everything that matters for the decision is shown in full before the person can confirm. |
| Who checks the proof? | The party that asked for it. The hand-over to the bank is left open. | The bank checks it independently, from a defined package. |
| What reaches the bank? | Left open. | The payment proof only, not other documents the person showed at the same time, such as proof of age. |
| What if there is a dispute? | The wallet notes the transaction number and the recipient. | The wallet keeps the request, the answer and the text that was shown, so the transaction can be replayed. |
| How are kinds of transactions defined? | Four kinds are built in as fixed data formats. Others are optional for wallets. | A bank can describe its own transactions, such as a login or a change of limit, down to the security advice shown, and no wallet update is needed. Standard ones, such as payments, get a complete rulebook that fixes the wording and the checks. |
| How does the bank judge the risk of fraud? | The wallet reports how the person authenticated. | The wallet sends defined risk signals that only the bank can read. |

In a few places PaSO does not refine TS12 but decides differently. Section 4 lists these places and gives the reasons. Because of them, the two cannot be used interchangeably: a wallet or a bank has to support each one separately.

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

## 3 Where PaSO goes further

In the following areas PaSO keeps TS12's approach and adds what TS12 leaves open or places out of scope. Each area states what TS12 says, what PaSO says, and why the difference matters.

### 3.1 Metadata as evidence

- **TS12:** The metadata that defines the consent screen is part of the SD-JWT VC type metadata of the attestation (§2.3, §4.1). Protecting it with integrity claims in the attestation is recommended. Where they are used, any change to the metadata invalidates the attestation, which then has to be issued again (§4.1.2).
- **PaSO:** The metadata is a signed JWT, bound to the credential and its issuer, and the wallet verifies it each time it relies on it. A wallet does not accept a PaSO credential without it ([Metadata §3, §4, §7][metadata]). The wallet renews it from its URI without a new credential ([Metadata §8][metadata]). The proof names the metadata that was relied on by an integrity value ([Core §6.1][core]).
- **Why it matters:** The labels a user saw become part of the evidence, and an issuer can correct a label or add a transaction type without issuing its credentials again.

### 3.2 Display rules

- **TS12:** The wallet displays the transaction data "in a clear, understandable and accurate manner". The issuer ranks each parameter in one of four levels of visual importance, and the four UI labels have maximum lengths (§3.3.1, §3.3.3).
- **PaSO:** Every claim designated for display and every UI element has been shown before the confirmation action is enabled. Labels and values are never truncated. Each value has a value type that fixes how it is formatted: an amount, a date, a frequency, an image, a URL, a long text. Labels and values have maximum lengths and must not contain control characters or directional overrides, and one transaction shows at most ten values ([View §2, §3, §3.1][view], [Metadata §3.3][metadata]). The threats behind these rules are set out in [View §6][view].
- **Why it matters:** Two wallets show the same transaction in a comparable way, and text supplied by an issuer or a relying party cannot crowd out or disguise what matters for consent.

### 3.3 Language

- **TS12:** Labels carry a language tag (§3.3.2, §3.3.3). The wallet stops when localised names or labels are not available (§3.3.1). How the wallet chooses among several languages is not specified.
- **PaSO:** The wallet renders the whole consent screen from one locale, selected by a defined lookup, with default entries as the fallback. All labels of a transaction type are offered in the same set of locales. The locale that was shown is recorded in the proof as `display_locale` ([View §4][view], [Metadata §3.3][metadata], [Core §6.1, §7.2][core]).
- **Why it matters:** A consent screen never mixes languages, and it can be established later which text the user saw.

### 3.4 The payment screen

- **TS12:** The labels and UI elements for a payment come from the issuer's attestation metadata, as for any other transaction type (§3.3.1).
- **PaSO:** A type whose rulebook has a Static Presentation section, such as a payment, is rendered from the rulebook alone. The rulebook fixes what is shown and how prominently, what confirming means, and the exact wording in each language ([Core §5.3][core], [View §5][view], [Payment rulebook §3][payment]).
- **Why it matters:** A payment reads the same in every wallet, whichever bank issued the credential.

### 3.5 Contents of the proof

- **TS12:** The Key Binding JWT carries `jti`, `response_mode` and `amr`, next to the transaction data hashes of OpenID4VP (§3.6).
- **PaSO:** The proof carries `jti`, the hash of the transaction data the user approved, `display_locale`, `metadata_integrity` and, where risk signals are required, `risk_signals_integrity` ([Core §6.1][core]). For SD-JWT VC these are claims of the Key Binding JWT; for mdoc they are device-signed data elements ([Core §6.2, §6.3][core]).
- **Why it matters:** The proof records what the user was shown, not only that something was signed, and it can be verified without the request.

### 3.6 Verification by the bank

- **TS12:** In the third-party-requested flow, the communication between the third party and the ASPSP is beyond the scope of the document (§2.1). The relying party verifies the presentation (§5.2, informative).
- **PaSO:** The party that authorises the transaction is a role of its own, the Authorizing Party ([Core §2][core]). The relying party signs a proof package with the PaSO presentation, the approved transaction data and the request parameters the presentation binds. The Authorizing Party verifies it by a defined procedure, without the request ([Verify §2, §3][verify]). PaSO proposes a standard endpoint for the hand-over; a payment scheme may define its own ([Verify §4][verify]). Presentations of other credentials are not forwarded ([Verify §2.1][verify]).
- **Why it matters:** The party that authorises the payment checks the evidence itself and does not rely on the relying party's word. It learns nothing about, for example, an age attestation presented in the same request.

### 3.7 Risk signals

- **TS12:** Two fixed claims serve risk assessment: `response_mode` and `amr` (§3.6).
- **PaSO:** Risk signals are a framework. Signal types are defined in a registry and bundled into profiles, which a credential or a rulebook references. The signals travel next to the presentation, encrypted to the Authorizing Party and bound to the proof by an integrity value. They can be deleted after the risk assessment, and the proof stays verifiable ([Risk Signals §3, §5, §6.2, §7][risk], [Risk Signal Registry][registry], [Core §6.1][core]).
- **Why it matters:** The bank's risk assessment receives observations about the device and its environment that a forwarding relying party cannot read, and that need not be kept with the evidence.

### 3.8 Logging

- **TS12:** In addition to the general transaction log, the wallet logs the transaction identifier, the name of the transaction type, the payee name and the legal name of a PISP or AISP (§5.3).
- **PaSO:** The wallet stores the request as received, the presentation as delivered, the signed metadata used, every external resource it resolved with its integrity value, and the wallet version. It should be able to replay a past transaction as it happened ([Log §2, §3, §5][log]).
- **Why it matters:** In a dispute, the user can show what was requested, what was displayed and what was signed.

### 3.9 Types and versions

- **TS12:** Attestation providers are expected to use collision-resistant identifiers for transaction types. How identifiers are communicated and governed is beyond the scope of the document (§2.3). Wallets support the four built-in types and may support others (§4.3).
- **PaSO:** A type identifier is a URN that names the owner and the version of the type ([Core §5.2][core]). The meaning of a published type is immutable; a change requires a new version ([Core §5.3][core]). In the advanced profile, a relying party can offer a newer version first and an older one as a fallback ([Core §7.4.2][core]). Every wallet renders any dynamically rendered type from its metadata, without code for that type ([View §1.1, §2][view]).
- **Why it matters:** A new type or version reaches every wallet without a wallet update, and older and newer credentials can both transact during a change. Section 4.9 describes how types are defined.

### 3.10 Choice among credentials

- **TS12:** A request may combine an SCA Attestation with other attestations. Details of such queries may be given in a rulebook (§3.4).
- **PaSO:** In the simple profile, which every wallet supports, a request has one transaction data entry for one credential query. The user picks among the matching credentials, and the display follows the selection ([Core §7.3][core]). In the optional advanced profile, a request offers several entries or credential alternatives as independent choices. Exactly one PaSO credential is presented, and an entry can apply only when another credential is presented with it, for example a lower price with a loyalty card ([Core §7.4][core]).
- **Why it matters:** It is defined what the wallet shows and what it signs when the user has a choice.

### 3.11 Credential formats

- **TS12:** This version covers the SD-JWT VC format only (§1.2).
- **PaSO:** SD-JWT VC and mdoc are both covered. For mdoc, a device signature is required and a device MAC is excluded, because a MAC keyed to the relying party cannot be verified by the Authorizing Party ([Core §6.2, §6.3][core]).
- **Why it matters:** Credentials in the ISO mdoc format can be used for payments, including in the third-party flow.

### 3.12 Replay protection at the bank

- **TS12:** `jti` is unique for each presentation, and a relying party may use `iat` to restrict the time frame in which it accepts the result (§3.6).
- **PaSO:** The Authorizing Party verifies that `jti` is unique and should keep a replay cache. It cannot check that the nonce was fresh, so it should also reject a proof older than a maximum age ([Verify §3][verify]).
- **Why it matters:** The party that authorises the payment has its own rule against a proof being submitted twice.

## 4 Where PaSO deliberately departs, and why

The points in this section are not refinements. Here PaSO decides differently from TS12, and a wallet, a relying party or a bank that implements one of the two does not thereby implement the other. A PaSO wallet recognises PaSO transaction data by the prefix `urn:paso:sca:` of its type ([Core §5.2][core]). A TS12 wallet recognises an SCA Attestation by the `category` of its type metadata (TS12 §3). The metadata channel and the claims of the proof differ as well. Each point gives PaSO's reason.

### 4.1 Unsigned requests

- **TS12:** Signed requests are recommended ("SHOULD"). When a request is not signed, the wallet warns the user and requires explicit confirmation before it continues (§3.1).
- **PaSO:** The relying party signs the request, and the wallet rejects an unsigned PaSO request ([Core §3][core]).
- **Why:** A warning leaves the judgement about the sender to the user and leaves no evidence of who asked. In PaSO the integrity of the request is part of the evidence ([Introduction §3.2][intro]), and later steps rest on the relying party's signing key: it signs the proof package ([Verify §2.2][verify]), and the right to supply ad-hoc metadata is tied to the authenticated client ([Metadata §5.3][metadata]).

### 4.2 Authentication methods

- **TS12:** The `amr` claim is required in every presentation. It lists at least two authentication factors that the wallet applied, to satisfy the traceability requirements of the PSD2 regulatory technical standards (§3.6).
- **PaSO:** The wallet does not report authentication methods. The Credential Rulebook specifies how the credential key is protected and which user authentication releases it. User authentication is required for each use of the key, and the Attestation Provider verifies these requirements at issuance, for example through a key attestation ([Core §4.2][core]). The methods are neither a claim of the proof nor a risk signal ([Core §6.1][core], [Risk Signal Registry §1.2][registry]).
- **Why:** The authentication methods are a property of the key, fixed and verified at issuance. A report by the wallet with each transaction is a statement of the wallet about itself and adds no evidence to that verification.

### 4.3 Response mode

- **TS12:** `response_mode` is a required claim of the Key Binding JWT (§3.6).
- **PaSO:** The response mode is a risk signal type. It is sent in the risk signals container when a risk signal profile requires it ([Core §6.1][core], [Risk Signal Registry][registry]).
- **Why:** It is an observation for the risk assessment, not part of what the user consented to. As a risk signal it is encrypted to the Authorizing Party and can be deleted after use.

### 4.4 Type identifiers

- **TS12:** A transaction type is identified by a URI that the attestation provider chooses. The built-in schemas are named `urn:eudi:sca:payment:1` and similar (§2.3, §4.3).
- **PaSO:** Every type is named `urn:paso:sca:<domain>:<suffix>:<version>` ([Core §5.2][core]).
- **Why:** The owner and the version of a type can be read from its identifier, which is what the rules on immutability and versioned fallback build on ([Core §5.3][core]).

### 4.5 Metadata channel

- **TS12:** `transaction_data_types` is a parameter of the SD-JWT VC type metadata. Its schema, claim metadata and UI labels are embedded or referenced by URI (§2.3, §4.1).
- **PaSO:** `transaction_data_types` is part of the OpenID4VCI credential metadata, served as a signed JWT from the `credential_metadata_uri` ([Metadata §2–§4][metadata]). SD-JWT VC type metadata may be used only to display the credential itself, and only when integrity-verified ([Metadata §9][metadata]).
- **Why:** Unsigned metadata cannot serve as evidence ([Metadata §1.1][metadata]), and one channel works the same way for SD-JWT VC and mdoc credentials.

### 4.6 Payload validation

- **TS12:** The wallet validates the payload against a JSON Schema that the metadata embeds or references, or against a built-in type (§3.2, §4.1).
- **PaSO:** There is no JSON Schema. A payload conforms when every field is covered by the claims metadata, all required fields are present and all values match their value types. Where the wallet implements the rulebook of the type, the payload is checked against the rulebook as well ([Core §7.5][core]).
- **Why:** One description serves validation and display, so a payload cannot contain a field that the metadata does not describe.

### 4.7 Transaction data hash

- **TS12:** The Key Binding JWT carries the `transaction_data_hashes` array and `transaction_data_hashes_alg` of OpenID4VP (§3.6).
- **PaSO:** The proof carries a single `transaction_data_hash` with `transaction_data_hash_alg`. The OpenID4VP parameters are not used ([Core §6.1][core]).
- **Why:** Exactly one PaSO credential is presented and exactly one transaction data entry applies to it ([Core §7.4][core]). A single hash names the entry the user approved, and the Authorizing Party receives that entry only ([Verify §2.2][verify]).

### 4.8 Prominence of displayed data

- **TS12:** The issuer assigns each parameter one of four levels. A level 3 parameter may be shown on a supplementary screen that the user has to open, a level 4 parameter may be omitted, and the default is level 3 (§3.3.1).
- **PaSO:** There are no levels. A claim either has display information, and is then shown before the user can confirm, or has none, and is then an internal value that is irrelevant to consent ([Metadata §3.1][metadata], [View §2][view]). For payments, the rulebook fixes the prominence: the amount is the most prominent value, and amount and payee are on the same screen as the confirmation ([Payment rulebook §3.1][payment]).
- **Why:** Whether a detail matters for consent is a yes-or-no property of the type, not a graded setting under which a relevant detail may stay unseen.

### 4.9 How transaction types are defined

- **TS12:** Four types are built into every wallet, each defined as a data schema: payment confirmation, login and risk-based authentication, payment account information access, and e-mandate (§4.3). The labels, the action labels and the security hint come from the attestation's metadata and are the same for every transaction of a type (§3.3.3). A login or a risky action is described by a free-text `action` string and an optional service name (§4.3.2).
- **PaSO:** Two routes take the place of a fixed catalogue.
    - **Ad-hoc metadata** covers an issuer's own interactions, such as a login, a risky action or a general mandate. A relying party that the issuer authorises in its signed metadata, typically the bank itself, supplies the definition of the type with the request: the fields, their value types and labels, the title, the confirmation label and the security hint ([Metadata §5, §3.2][metadata], [View §3][view]). The definition is bound to one request and can therefore be specific to that transaction ([Metadata §5.5][metadata]). A long text, such as the terms of a mandate, has a value type of its own that the user opens and reads before confirming ([View §3][view]).
    - **Complete rulebooks** cover statically defined use cases. A Transaction Data Type Rulebook defines the meaning of each claim and whether it is required and displayed. With a Static Presentation section it also defines the display obligations, the meaning of confirming and declining, and the exact wording in each language ([Core §5.3][core], [View §5][view]). It further defines what the Authorizing Party checks ([Verify §3][verify]). Basic Payments is the rulebook published in draft-3 ([Payment rulebook][payment]); further use cases follow the same route.
- **Why:** Ad-hoc metadata serves a login, a risky action or a mandate better than a fixed schema does: the consent screen fits the action, including a security hint written for it, without a wallet update and without a new credential. A rulebook defines a standardised use case from the data to the screen to the bank's checks, which goes beyond a data schema.

### 4.10 Payment data

- **TS12:** The payment type has a numeric `amount` and a separate `currency`. `payee.id` is an identifier that the payment system understands. Optional parameters express, among others, an execution date, a recurrence and merchant-initiated payments (§4.3.1).
- **PaSO:** In Basic Payments, `amount` is one string such as `49.99 EUR`. `payee.id` is the payee's national tax identifier or business registry number. The Authorizing Party verifies it against the register and checks that the displayed payee name corresponds to it. A payee logo given as a URL needs an integrity value ([Payment rulebook §1, §2][payment]). Basic Payments describes a single payment; recurring and merchant-initiated payments are not part of this type.
- **Why:** The payee name the user sees is checked against a public register by the party that authorises the payment, and amount and currency form one value that is displayed and hashed together.

## 5 Questions to the authors of TS12

The following questions arise when TS12 is read with an implementation and a later dispute in mind. They are meant as contributions to the discussion of TS12. Each names the TS12 section that raises it and is followed by the way PaSO settles it. A question does not imply that TS12 could not settle it as well; several could be answered in TS12 itself or in an SCA Attestation Rulebook.

### 5.1 Consent and display

**Q1. How can it be established later which language and which labels the user saw?** (TS12 §3.3.1)

_PaSO's answer:_ The proof records the locale that was shown and an integrity value of the metadata the labels came from ([Core §6.1][core]). The wallet keeps that metadata and the request in its log ([Log §2, §3][log]).

**Q2. A level 4 parameter may be omitted, and a level 3 parameter may sit on a screen the user has to open. The issuer sets the level. Who answers for a parameter the user never saw?** (TS12 §3.3.1)

_PaSO's answer:_ There are no levels. A claim that is relevant to consent has display information and has been shown before the confirmation action is enabled. A claim without display information is an internal value ([View §2][view], [Metadata §3.1][metadata]).

**Q3. Maximum lengths are given for the four UI labels only. May a wallet truncate a long claim label or a long value, and which limits apply to them?** (TS12 §3.3.3)

_PaSO's answer:_ A wallet never truncates. Every label and every displayed value has a maximum length, and a wallet is able to show anything within these limits in full. A transaction that exceeds them is not processed ([View §2, §3.1][view], [Metadata §3.3][metadata]).

**Q4. Labels, titles and hints are free text from the attestation provider. What prevents them from imitating wallet controls, or from hiding text with control or directional characters?** (TS12 §3.3.2, §3.3.3)

_PaSO's answer:_ Labels are plain text without formatting, control characters and directional overrides are prohibited, and wallets should render supplied text so that it cannot be mistaken for their own controls ([Metadata §3.3][metadata], [View §6][view]).

**Q5. Which language does the wallet choose when several are offered and none matches the user's settings exactly, and may a consent screen mix languages?** (TS12 §3.3.2)

_PaSO's answer:_ The wallet selects one locale by a defined lookup and renders the whole screen from it, or entirely from default entries. All labels of a type are provided in the same set of locales ([View §4][view], [Metadata §3.3][metadata]).

**Q6. The claim metadata gives a label and a description. How does a wallet format a date, an amount or a yes-or-no value of a transaction type it was not built for?** (TS12 §3.3.2)

_PaSO's answer:_ Each displayed claim declares a value type, and every wallet supports all value types. A value that does not conform to its type makes the transaction incompatible ([View §3][view]).

### 5.2 Evidence and verification

**Q7. If a wallet may proceed with an unsigned request after a warning, what proves later who asked for the payment?** (TS12 §3.1)

_PaSO's answer:_ Requests are signed, and the wallet rejects an unsigned one ([Core §3][core]).

**Q8. The wallet reports its own authentication methods. How can a verifier check that report, and must the user authenticate for each transaction or may a key that was unlocked earlier sign?** (TS12 §3.6)

_PaSO's answer:_ The methods are not reported. The Credential Rulebook requires user authentication for each use of the key, and the Attestation Provider verifies the protection of the key at issuance ([Core §4.2][core]).

**Q9. In the third-party-requested flow, what does the third party forward to the ASPSP, and how does the ASPSP verify it without the original request?** (TS12 §2.1)

_PaSO's answer:_ The relying party forwards a signed proof package with a defined content, and the Authorizing Party verifies it by a defined procedure that needs no other input ([Core §2][core], [Verify §2, §3][verify]).

**Q10. When a payment is combined with other attestations, such as proof of age, does the ASPSP receive those as well?** (TS12 §3.4)

_PaSO's answer:_ No. The relying party does not forward presentations of other credentials, the query or the request, and the Authorizing Party rejects a package that contains more than is defined ([Verify §2.1, §3][verify]).

**Q11. Who keeps replay state for `jti`, and how old may a proof be when it is verified by a party that did not issue the nonce?** (TS12 §3.6)

_PaSO's answer:_ The Authorizing Party verifies that `jti` is unique and applies a maximum age set by the rulebook or by its policy ([Verify §3][verify]).

**Q12. Integrity protection of the metadata is recommended, not required. Without it, what protects the metadata that defines the consent screen? With it, how does an issuer correct a label without issuing every attestation again?** (TS12 §4.1.2)

_PaSO's answer:_ The metadata is always a signed JWT that the wallet verifies on each use, and it is renewed without a new credential ([Metadata §3, §4, §7, §8][metadata]).

**Q13. Are a transaction identifier and a payee name enough for a user to contest a transaction?** (TS12 §5.3)

_PaSO's answer:_ The wallet keeps the request, the presentation, the metadata and the resolved resources, so that the transaction can be replayed ([Log §2, §3, §5][log]).

**Q14. How do observations that are relevant to risk reach the ASPSP without the merchant being able to read them, and may they be deleted after use?** (TS12 §3.6)

_PaSO's answer:_ Risk signals are encrypted to the Authorizing Party and travel next to the presentation, bound to it by an integrity value. They can be deleted after the risk assessment ([Risk Signals §5, §6.2, §7][risk]).

### 5.3 Governance and evolution

**Q15. Who owns a transaction type identifier, may its meaning change after publication, and how do older and newer attestations transact during a change?** (TS12 §2.3)

_PaSO's answer:_ The identifier names its owner and version, a published type is immutable, and a relying party can offer a newer version with an older one as a fallback ([Core §5.2, §5.3, §7.4.2][core]).

**Q16. How does a bank use the wallet for an interaction outside the four built-in types without waiting for wallet releases?** (TS12 §4.3)

_PaSO's answer:_ Every wallet renders any type from its metadata, and a bank can supply that metadata with the request for its own interactions ([View §2][view], [Metadata §5][metadata], [Introduction §6.3][intro]).

**Q17. A login or a risky action is described by one free-text string, and the security hint is fixed in the attestation's metadata. How does a bank show the details of a specific action as separate, formatted fields, with a security hint written for that action?** (TS12 §4.3.2, §3.3.3)

_PaSO's answer:_ With ad-hoc metadata the bank defines the fields, their value types and labels, and the security hint for the individual transaction ([Metadata §5, §3.2][metadata], [View §3][view]).

**Q18. The payment type is defined as a data schema. Where are the wording of the consent screen, the meaning of confirming and the checks of the ASPSP defined, so that a payment looks the same and is verified the same everywhere?** (TS12 §4.3.1)

_PaSO's answer:_ In the rulebook of the type. Basic Payments fixes the displayed claims, the wording in each language, the meaning of the actions and the verification by the Authorizing Party ([Core §5.3][core], [View §5][view], [Payment rulebook §2, §3][payment]).

**Q19. Who checks that the displayed payee name belongs to the payee identifier?** (TS12 §4.3.1)

_PaSO's answer:_ The Authorizing Party verifies the identifier against the tax authority or business register and decides whether the name corresponds ([Payment rulebook §2][payment]).

### 5.4 Scope

**Q20. What does the wallet show and sign when the user can choose between credentials for which the transaction data differ?** (TS12 §3.4)

_PaSO's answer:_ The wallet displays the entry that applies to the current selection, updates the display when the selection changes, and signs the hash of that one entry ([Core §7.3, §7.4][core]).

**Q21. How will attestations in the mdoc format take part, given that a device MAC cannot be verified by a third party?** (TS12 §1.2)

_PaSO's answer:_ The proof claims are device-signed data elements, and a device signature is required ([Core §6.3][core]).

## 6 Section-by-section mapping

For readers who know TS12, the table shows where each of its sections has its counterpart in PaSO.

| TS12 | PaSO |
| --- | --- |
| §1.2 Scope and rulebooks | [Core §1.2, §4, §5][core] |
| §2.1 Process flows | [Core §2, §3][core], [Introduction §7][intro] |
| §2.2 SCA Attestations | [Core §1.4, §4][core] |
| §2.3, §4.1 Attestation metadata | [Metadata §2–§4][metadata] |
| §2.4, §4.2 Transaction data object | [Core §7.1][core] |
| §3 Recognising an SCA Attestation | [Core §5.2][core], [Metadata §3][metadata] |
| §3.1 Disclosure policy and signed request | [Core §3, §4.2][core] |
| §3.2 Discovery and validation | [Core §7.3–§7.5][core] |
| §3.3.1 Display message rendering | [View §2, §5][view] |
| §3.3.2 Claim metadata | [Metadata §3.1][metadata], [View §3][view] |
| §3.3.3 UI elements catalogue | [Metadata §3.2, §3.3][metadata] |
| §3.4 Combined presentation | [Core §7.4][core], [Verify §2.1][verify] |
| §3.5 Request encryption | Not addressed by PaSO; OpenID4VP applies |
| §3.6 Presentation response | [Core §6][core], [Risk Signals §5][risk] |
| §4.1.1, §4.1.2 Metadata retrieval and integrity | [Metadata §2, §6–§8][metadata] |
| §4.3.1 Payment confirmation | [Payment rulebook][payment] |
| §4.3.2–§4.3.4 Login, account access, e-mandate | Ad-hoc metadata ([Metadata §5][metadata]) with dynamic rendering ([View §2, §3][view]), or a rulebook of the type's owner ([Core §5][core]) |
| §5.1 Issuance | [Core §1.2, §4.2][core] |
| §5.2 Revocation | [Verify §3][verify] |
| §5.3 Transaction log | [Log §2–§5][log] |

[ts12]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md
[intro]: index.md
[core]: specifications/paso-core.md
[view]: specifications/paso-view.md
[metadata]: specifications/proof/paso-proof-metadata.md
[verify]: specifications/proof/paso-proof-verify.md
[log]: specifications/proof/paso-proof-log.md
[risk]: specifications/proof/paso-proof-risk-signals.md
[registry]: specifications/proof/paso-proof-risk-signal-registry.md
[payment]: rulebooks/transaction_data/Payment.md
