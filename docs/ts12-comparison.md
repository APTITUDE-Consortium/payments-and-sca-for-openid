# PaSO and TS12

_This page is informative. It compares PaSO draft-3 with version 1.0.1 (30 January 2026) of [TS12, "Specification of Strong Customer Authentication (SCA) Implementation with the Wallet"][ts12], published by the European Commission for the European Digital Identity Wallet. Where this page and a specification differ, the specification governs._

Section 1 is written for readers without a technical background. Sections 2 to 4 compare the two documents in detail. Section 5 lists questions to the authors of TS12, and Section 6 maps the sections of TS12 to the PaSO documents.

## 1 In brief

When a person pays online, the bank must make sure that it is really its customer, and that the customer agreed to this amount for this recipient. European law calls this Strong Customer Authentication. The European Digital Identity Wallet can do this job: the bank places a digital credential in the wallet, and the wallet shows the payment and asks the person to confirm it.

**What TS12 established.** TS12 is the European Commission's specification for this. It sets out the basic idea, and PaSO shares it: the bank issues a credential into the wallet; a shop or the bank sends the details of a transaction to the wallet; the wallet shows them in the person's language; the person confirms; and the wallet signs a proof that ties the confirmation to exactly these details. TS12 also defines the data for four kinds of transactions: payments, logins, access to account information, and mandates.

**What PaSO adds.** PaSO starts from the same idea and follows it through to the points that count when something goes wrong or something new is needed: what exactly the person saw, who checks the proof and with what, what remains as evidence, and how a new kind of transaction reaches every wallet. It makes rules precise that TS12 leaves open, and it adds parts that TS12 places outside its scope, above all the hand-over of the proof to the bank.

| Question | TS12 | PaSO |
|---|---|---|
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
|---|---|---|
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

## 4 Where PaSO deliberately departs, and why

## 5 Questions to the authors of TS12

## 6 Section-by-section mapping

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
