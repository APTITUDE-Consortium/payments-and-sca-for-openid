# PaSO and TS12 Comparison Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an informative page that compares PaSO draft-3 with TS12 v1.0.1, shows PaSO as built on TS12 and going further, names the opposites openly, and lists questions to the TS12 authors that PaSO answers.

**Architecture:** One new Markdown page `docs/ts12-comparison.md`, written in three passes (overview, comparison, questions and mapping), plus two small edits (Introduction note, changelog). The content inventory below is the set of facts the page may state; each was checked against TS12 v1.0.1 and the draft-3 documents on 2026-12-16.

**Tech Stack:** Markdown, MkDocs Material (navigation generated from the directory structure), `make build` = `mkdocs build --strict`.

**Spec:** `superpowers/specs/2026-12-16-paso-ts12-comparison-design.md`

## Global Constraints

- The page is informative. No requirement keywords in capitals, except inside quotations of TS12 or PaSO.
- Versions pinned in the status line: PaSO draft-3, TS12 v1.0.1 (2026-01-30).
- TS12 link: `https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md`
- Every statement about TS12 cites a TS12 section ("TS12 §3.6"). Every statement about PaSO links to the governing page with the section in the link text ("[Core §6.1](specifications/paso-core.md)"). No anchors.
- Link targets from `docs/`: `specifications/paso-core.md`, `specifications/paso-view.md`, `specifications/proof/paso-proof-metadata.md`, `specifications/proof/paso-proof-verify.md`, `specifications/proof/paso-proof-log.md`, `specifications/proof/paso-proof-risk-signals.md`, `specifications/proof/paso-proof-risk-signal-registry.md`, `rulebooks/transaction_data/Payment.md`, `index.md`.
- Section 1 ("In brief") contains no identifiers, field names or code formatting.
- Tone: "TS12 says / PaSO says / why it matters". No evaluative adjectives about TS12. TS12 is the baseline.
- The normative PaSO documents are not changed.
- Baseline: `make build` passes before the change and must pass after each task.

## Review Focus

- **A TS12 statement that TS12 does not make.** Each TS12 citation is re-read against the fetched v1.0.1 text in Task 4.
- **A PaSO section number that does not exist or governs something else.** Each PaSO citation is checked against the heading list in Task 4.
- **Jargon in the non-technical opening.** Task 1 greps section 1 for backticks.
- **A departure presented as an advance.** Every item of inventory C appears in section 4 of the page and is not restated in section 3 as an improvement.
- **A question that PaSO does not answer.** Each question in Task 3 carries a PaSO link; a question without one is dropped.

---

## Content inventory

### A. Shared foundation (page section 2)

| Idea | TS12 | PaSO |
|---|---|---|
| A credential issued by the payment service provider, bound to the wallet, presented for SCA | §2.1, §2.2 | Core §1.4, §2 |
| Dynamic linking through OpenID4VP `transaction_data`, extended with a `payload` object | §2.4, §4.2 | Core §7.1 |
| The issuer's metadata lists the permitted transaction types in `transaction_data_types` | §2.3, §4.1 | Metadata §3 |
| Localised claim labels, and a UI label catalogue with the same four identifiers (`affirmative_action_label`, `denial_action_label`, `transaction_title`, `security_hint`) | §3.3.2, §3.3.3 | Metadata §3.1, §3.2 |
| The wallet stops when the type is not permitted or the payload does not conform | §3.2 | Core §7.5 |
| The transaction is displayed before the user confirms | §3.3.1 | Core §5.3, View §2 |
| `jti` in the Key Binding JWT serves as the PSD2 authentication code | §3.6 | Core §6.1 |
| Two flows: issuer-requested / third-party-requested = first-party / third-party | §2.1 | Core §3 |
| Rulebooks complement the specification | §1.2 | Core §4, §5 |
| A payment can be combined with other attestations | §3.4 | Core §7.4.1 |
| The same ISO 20022 frequency codes | §4.3.1 | View §3 |
| The wallet keeps a transaction log | §5.3 | Log §3 |

### B. Where PaSO goes further (page section 3)

| Theme | TS12 says | PaSO says | Why it matters |
|---|---|---|---|
| Metadata as evidence | Type metadata is published per SD-JWT VC; integrity claims are recommended; with them, any metadata change invalidates the attestation and requires re-issuance (§4.1.2) | Metadata is a signed JWT bound to credential and issuer, verified on every use, renewed without re-issuance (Metadata §3, §4, §7, §8); the proof records which metadata was relied on (Core §6.1 `metadata_integrity`) | The text on the consent screen becomes evidence, and it can be corrected without re-issuing credentials |
| Display rules | Visualisation levels 1–4 set by the issuer; length limits for the four UI labels (§3.3.1, §3.3.3) | Everything designated for display is shown in full before confirmation; no truncation; value types; maximum lengths for labels and values; character constraints; at most 10 displayed values (View §2, §3, §3.1; Metadata §3.3); security considerations (View §6) | Two wallets show the same transaction comparably, and labels cannot be used to mislead |
| Language | Labels carry a language tag; no selection rule (§3.3.2, §3.3.3) | One locale for the whole screen, deterministic selection, recorded in the proof (View §4; Core §7.2, §6.1 `display_locale`) | It can be shown later which text the user saw |
| Payments screen | Labels come from the issuer's metadata (§3.3.1) | Static rendering: the rulebook fixes content and wording per language (View §5; Payment rulebook §3) | The same wording for a payment in every wallet |
| Proof contents | `jti`, `response_mode`, `amr`, plus OpenID4VP's transaction data hashes (§3.6) | `jti`, `display_locale`, `transaction_data_hash`, `metadata_integrity`, `risk_signals_integrity` (Core §6.1) | The proof records what was shown, not only that something was signed |
| Verification by the bank | Communication between the third party and the ASPSP is out of scope (§2.1); the relying party verifies (§5.2, informative) | Authorizing Party role (Core §2); proof package signed by the relying party (Verify §2); verification procedure (Verify §3); proposed endpoint (Verify §4) | The bank re-checks the evidence itself and receives nothing else, such as an age attestation presented alongside (Verify §2.1) |
| Risk signals | Two fixed claims, `response_mode` and `amr` (§3.6) | A framework of signal types and profiles, encrypted to the Authorizing Party, bound by an integrity value, deletable after the assessment (Risk Signals §3, §5, §6.2, §7; Registry) | The bank's risk engine gets device data the merchant cannot read |
| Logging | Transaction id, type name, payee name, PISP or AISP name (§5.3) | Request as received, presentation as delivered, signed metadata, resolved resources, wallet version; replay (Log §2, §3, §5) | A past transaction can be reconstructed in a dispute |
| Types and versions | Collision-resistant identifiers; governance out of scope (§2.3); additional types optional for wallets (§4.3) | Owner-scoped versioned URNs (Core §5.2); immutable once published (Core §5.3); versioned fallback (Core §7.4.2); every wallet renders any type generically (View §1.1, §2); ad-hoc metadata for an issuer's own types (Metadata §5) | New transaction types need no wallet update |
| Choice among credentials | Combined requests are possible; details left to rulebooks (§3.4) | Simple and advanced profile, independent choices, exactly one PaSO credential, conditional entries (Core §7.3, §7.4) | It is defined what the wallet shows and signs when the user can choose |
| Credential formats | SD-JWT VC only (§1.2) | SD-JWT VC and mdoc; device signature required, device MAC excluded (Core §6.2, §6.3) | mdoc credentials can be used, and a third party can verify them |
| Replay protection at the bank | `jti` unique per presentation; `iat` may limit the timeframe (§3.6) | Replay cache and a maximum age for the proof (Verify §3 step 4) | The bank cannot check the nonce, so it needs its own rule |

### C. Where PaSO deliberately departs (page section 4)

The section opens by stating that the two are not wire-compatible: a wallet recognises PaSO transaction data by the `urn:paso:sca:` prefix and TS12 processing by the `category` of the type metadata, and metadata channel and proof claims differ.

| Point | TS12 | PaSO | Reason PaSO gives |
|---|---|---|---|
| Unsigned requests | Signed requests are a "SHOULD"; an unsigned request proceeds after a warning and confirmation (§3.1) | Requests are signed; the wallet rejects unsigned ones (Core §3) | The relying party's identity is part of the evidence, and the proof package and ad-hoc metadata rest on the request-signing key (Verify §2.2; Metadata §5.5) |
| Authentication methods | `amr` is required in every presentation (§3.6) | Not reported. User authentication for each use of the key is required and verified at issuance (Core §4.2, §6.1; Registry §1.2) | The methods are a property of the key; a self-report per transaction adds no evidence |
| `response_mode` | Required claim (§3.6) | A risk signal, sent only when a profile requires it (Core §6.1) | It is an observation for risk assessment, not part of the consent |
| Identifiers | Issuer-chosen type URIs; built-in schemas `urn:eudi:sca:…:1`; `category` marks the attestation (§2.3, §3, §4.3) | `urn:paso:sca:<domain>:<suffix>:<version>` (Core §5.2) | Ownership and version are part of the name |
| Metadata channel | SD-JWT VC type metadata (§2.3, §4.1) | Signed credential metadata from `credential_metadata_uri`, an OID4VCI extension (Metadata §2–§4); SD-JWT VC type metadata only for credential display (Metadata §9) | The metadata has to be signed, and to work for mdoc as well |
| Payload validation | JSON Schema (§3.2, §4.1) | Claims metadata and, where implemented, the rulebook; no JSON Schema (Core §7.5) | One description drives validation and display |
| Transaction data hash | OpenID4VP `transaction_data_hashes` array (§3.6 example) | A single `transaction_data_hash`; the OpenID4VP parameters are not used (Core §6.1) | Exactly one entry applies to the one PaSO credential (Core §7.4.2) |
| Prominence | Four issuer-set levels; level 4 may be hidden, level 3 may be on a later screen (§3.3.1) | A claim is either displayed, and then shown before confirmation, or internal (Metadata §3.1; View §2); prominence for payments is fixed by the rulebook (Payment rulebook §3.1) | What counts for consent does not depend on an issuer's setting |
| How transaction types are defined *(framing set by the user)* | Four types are built into every wallet, each defined as a data schema: payment, login and risk-based authentication, account access, e-mandate (§4.3). Labels and the security hint come from the attestation's metadata and are the same for every transaction of the type (§3.3.3). A login or risky action is one free-text `action` string (§4.3.2) | Two routes instead of a fixed catalogue. **Ad-hoc metadata** covers the bank's own interactions, such as login, risky actions and general mandates: the bank defines the fields, their formatting, the labels, the confirmation label and the security hint for the individual transaction (Metadata §5, §3.2; View §3, including `long_text` for mandate terms). **Complete rulebooks** cover statically defined use cases and go beyond a data schema: meaning of each claim, display obligations, the meaning of confirming, the exact wording per language, and the bank's checks (Core §5.3; View §5; Payment rulebook §2, §3). Basic Payments is the example published in draft-3 | Ad-hoc: the consent screen fits the action, including a security hint written for it, without a wallet update or a new attestation. Rulebook: a standardised use case is defined end to end, not only as a data format. One factual sentence: draft-3 publishes Basic Payments as the first such rulebook; further use cases follow the same route |
| Payment data | `amount` number plus `currency`; `payee.id` "understood by the payment system" (§4.3.1) | `amount` as one string such as `49.99 EUR`; `payee.id` is a tax or registry number that the Authorizing Party verifies against the name (Payment rulebook §1, §2) | The displayed payee name is checked by the bank |

Not covered by PaSO and said so in the mapping table: request encryption (TS12 §3.5), embedded disclosure policy details (TS12 §3.1; Core §4.2 leaves it to the Credential Rulebook).

### D. Questions to the authors of TS12 (page section 5)

Grouped under four headings. Each question: one or two sentences, the TS12 section, then "PaSO's answer" with links.

**Consent and display**
1. §3.3.1 — How can it be established later which language and which labels the user saw? → Core §6.1; Log §2, §3
2. §3.3.1 — A level-4 parameter may be hidden and a level-3 parameter may sit on a later screen. Who answers for a parameter the user never saw? → View §2; Metadata §3.1
3. §3.3.3 — Only the four UI labels have length limits. May a wallet truncate a long claim label or value, and what limits apply? → View §2, §3.1; Metadata §3.3
4. §3.3.2, §3.3.3 — What prevents labels and hints from imitating wallet controls or hiding text with control or directional characters? → Metadata §3.3; View §6
5. §3.3.2 — Which language does the wallet choose when several are offered and none matches exactly, and may a screen mix languages? → View §4; Metadata §3.3
6. §3.3.2 — How does a wallet format a date, an amount or a yes/no value of a type it was not built for? → View §3

**Evidence and verification**
7. §3.1 — If a wallet may proceed with an unsigned request, what proves later who asked for the payment? → Core §3
8. §3.6 — The wallet reports its own authentication methods. How can the verifier check that report, and must the user authenticate for each transaction? → Core §4.2
9. §2.1 — What does the third party forward to the ASPSP, and how does the ASPSP verify it without the original request? → Core §2; Verify §2, §3
10. §3.4 — When a payment is combined with other attestations, does the ASPSP receive those as well? → Verify §2.1
11. §3.6 — Who keeps replay state for `jti`, and how old may a proof be? → Verify §3
12. §4.1.2 — Without the recommended integrity claims, what protects the metadata that defines the consent screen? With them, how does an issuer correct a label without re-issuing every attestation? → Metadata §3, §4, §7, §8
13. §5.3 — Are a transaction id and a payee name enough for a user to contest a transaction? → Log §2, §3, §5
14. §3.6 — How do risk-relevant observations reach the ASPSP without the merchant reading them, and may they be deleted after use? → Risk Signals §5, §6.2, §7

**Governance and evolution**
15. §2.3 — Who owns a transaction type identifier, may its meaning change after publication, and how do old and new attestations transact during a change? → Core §5.2, §5.3, §7.4.2
16. §4.3 — How does a bank use the wallet for an interaction outside the four built-in types without waiting for wallet releases? → View §2; Metadata §5; Introduction §6.3
17. §4.3.2, §3.3.3 — A login or risky action is one free-text string, and the security hint is fixed in the attestation's metadata. How does a bank show the details of a specific action as separate, formatted fields, with a security hint written for that action? → Metadata §5, §3.2; View §3
18. §4.3.1 — The payment type is defined as a data schema. Where are the wording of the consent screen, the meaning of confirming, and the checks of the ASPSP defined, so that a payment looks and is verified the same everywhere? → Core §5.3; View §5; Payment rulebook §2, §3
19. §4.3.1 — Who checks that the displayed payee name belongs to the payee identifier? → Payment rulebook §2

**Scope**
20. §3.4 — What does the wallet show and sign when the user can choose between credentials with different transaction data? → Core §7.3, §7.4
21. §1.2 — How will mdoc attestations take part, given that a device MAC cannot be verified by a third party? → Core §6.3

### E. Mapping table (page section 6)

| TS12 | PaSO |
|---|---|
| §1.2 Scope, rulebooks | Core §1.2, §4, §5 |
| §2.1 Process flows | Core §2, §3; Introduction §7 |
| §2.2 SCA Attestations | Core §1.4, §4 |
| §2.3, §4.1 Attestation metadata | Metadata §2–§4 |
| §2.4, §4.2 Transaction data object | Core §7.1 |
| §3 Recognising an SCA Attestation (`category`) | Core §5.2; Metadata §3 |
| §3.1 Disclosure policy, signed request | Core §3, §4.2 |
| §3.2 Discovery and validation | Core §7.3–§7.5 |
| §3.3.1 Display message rendering | View §2, §5 |
| §3.3.2 Claim metadata | Metadata §3.1; View §3 |
| §3.3.3 UI elements catalogue | Metadata §3.2, §3.3 |
| §3.4 Combined presentation | Core §7.4; Verify §2.1 |
| §3.5 Request encryption | Not addressed by PaSO; OpenID4VP applies |
| §3.6 Presentation response | Core §6; Risk Signals §5 |
| §4.1.1, §4.1.2 Metadata retrieval and integrity | Metadata §2, §6–§8 |
| §4.3.1 Payment confirmation | Payment rulebook |
| §4.3.2–§4.3.4 Login, account access, e-mandate | Ad-hoc metadata (Metadata §5) with dynamic rendering (View §2, §3), or a rulebook of the type's owner (Core §5) |
| §5.1 Issuance | Core §1.2, §4.2 |
| §5.2 Revocation | Verify §3 |
| §5.3 Transaction log | Log §2–§5 |

---

### Task 1: Page skeleton, status line, "In brief", "Shared foundation"

**Files:**
- Create: `docs/ts12-comparison.md`

- [ ] **Step 1: Create the page** with H1 `# PaSO and TS12` and these H2 headings in order: `## 1 In brief`, `## 2 Shared foundation`, `## 3 Where PaSO goes further`, `## 4 Where PaSO deliberately departs, and why`, `## 5 Questions to the authors of TS12`, `## 6 Section-by-section mapping`. Above section 1: a status paragraph (informative; PaSO draft-3; TS12 v1.0.1 of 2026-01-30 with the link from Global Constraints; where the two differ in wording, the specifications govern).

- [ ] **Step 2: Write section 1** for a reader without technical background, at most one screen: two short paragraphs (what TS12 established; what PaSO adds), then this table, then one sentence saying that PaSO differs from TS12 in some places and section 4 lists them.

| Question | TS12 | PaSO |
|---|---|---|
| Who may ask the wallet for a payment? | A signed request is recommended; an unsigned one triggers a warning | Only a signed request is processed |
| What does the person see? | Labels supplied by the bank, ordered by importance | For payments, the same wording in every wallet; everything relevant shown in full before confirming |
| Who checks the proof? | The party that asked; the hand-over to the bank is left open | The bank checks it independently, from a defined package |
| What reaches the bank? | Left open | The payment proof only, not other documents shown at the same time |
| What if there is a dispute? | The wallet notes the transaction number and the payee | The wallet keeps the request, the answer and the text shown, so the transaction can be replayed |
| How are kinds of transactions defined? | Four kinds are built in as fixed data formats; others are optional for wallets | A bank can describe its own transactions, such as a login or a limit change, down to the security advice shown. Standard ones, such as payments, get a complete rulebook that fixes wording and checks. No wallet update is needed for the first |
| How does the bank judge fraud risk? | The wallet reports how the person authenticated | Defined risk signals that only the bank can read |

- [ ] **Step 3: Write section 2** from inventory A: a short lead-in, then the inventory table with PaSO cells as links.

- [ ] **Step 4: Verify**

Run: `make build 2>&1 | tail -3` — Expected: "Documentation built", no WARNING.
Run: `awk '/^## 1 /,/^## 2 /' docs/ts12-comparison.md | grep -c '\`'` — Expected: `0`.

- [ ] **Step 5: Commit**

```bash
git add docs/ts12-comparison.md
git commit -m "ts12-comparison: overview and shared foundation"
```

### Task 2: "Where PaSO goes further" and "Where PaSO deliberately departs"

**Files:**
- Modify: `docs/ts12-comparison.md`

- [ ] **Step 1: Write section 3** from inventory B: one H3 per theme, numbered 3.1 onward, each with three labelled lines ("TS12", "PaSO", "Why it matters") carrying the citations of the inventory row.

- [ ] **Step 2: Write section 4** from inventory C: the opening statement on wire compatibility, then one H3 per point with "TS12", "PaSO", "Why". The point on how transaction types are defined follows the user's framing: ad-hoc metadata for login, risky actions and general mandates, with the per-transaction security hint as the example; complete rulebooks for statically defined use cases, with Basic Payments as the example. It does not describe PaSO's catalogue as smaller.

- [ ] **Step 3: Verify**

Run: `make build 2>&1 | tail -3` — Expected: no WARNING.
Run: `grep -c '^### 4\.' docs/ts12-comparison.md` — Expected: `10`.

- [ ] **Step 4: Commit**

```bash
git add docs/ts12-comparison.md
git commit -m "ts12-comparison: advances and deliberate departures"
```

### Task 3: "Questions to the authors of TS12" and the mapping table

**Files:**
- Modify: `docs/ts12-comparison.md`

- [ ] **Step 1: Write section 5** from inventory D: a lead-in saying the questions are meant as contributions to the TS12 discussion, four H3 groups, questions numbered 1–21 continuously, each followed by "PaSO's answer:" with links.

- [ ] **Step 2: Write section 6** from inventory E, PaSO cells as links.

- [ ] **Step 3: Verify**

Run: `make build 2>&1 | tail -3` — Expected: no WARNING.
Run: `grep -c "PaSO's answer" docs/ts12-comparison.md` — Expected: `21`.

- [ ] **Step 4: Commit**

```bash
git add docs/ts12-comparison.md
git commit -m "ts12-comparison: questions to the TS12 authors and section mapping"
```

### Task 4: Introduction note, changelog, fact check

**Files:**
- Modify: `docs/index.md` (the blockquote "A note on standardization layers" in section 1.2)
- Modify: `docs/changelog.md` (draft-3, "Changes by document")

- [ ] **Step 1: Replace the Introduction note** with exactly:

```markdown
> **PaSO and TS12.** The European Commission's technical specification TS12, "Specification of Strong Customer Authentication (SCA) Implementation with the Wallet", addresses this gap for the EUDI Wallet: it defines transaction data schemas, display rules and response claims on top of OpenID4VP. PaSO builds on the same foundation and addresses the same concerns — standardized transaction data, mandatory and faithful display, governed consent, and enforced dynamic linking. It goes further in what the proof must contain, how it is verified and how new transaction types are added, and it differs from TS12 in some places, so the two are not interchangeable on the wire. [PaSO and TS12](ts12-comparison.md) compares them in detail.
```

- [ ] **Step 2: Add changelog entries.** Under `#### Introduction`, append: `- **Clarified** The note on other standardization layers names TS12 and links to the comparison ([Introduction §1.2](index.md)).` After the last document block and before `#### Removed`, add `#### PaSO and TS12` with: `- **New** An informative page compares PaSO with TS12 v1.0.1: the shared foundation, where PaSO goes further, where it deliberately departs, and questions to the authors of TS12 ([PaSO and TS12](ts12-comparison.md)).`

- [ ] **Step 3: Fact check.** For every "TS12 §x" on the page, re-read that section in the fetched TS12 v1.0.1 text and confirm the statement. For every PaSO link text "§x", confirm the heading exists in the linked file (`grep -n '^#\{2,4\} x ' <file>`) and governs the statement. Fix or remove what fails.

- [ ] **Step 4: Verify**

Run: `make build 2>&1 | tail -3` — Expected: no WARNING.
Run: `grep -o '](\([^)h][^)]*\.md\))' docs/ts12-comparison.md | sort -u | sed 's/^](//;s/)$//' | while read f; do test -f "docs/$f" || echo "MISSING $f"; done` — Expected: no output.
Run: `grep -c 'ts12-comparison.md' docs/index.md docs/changelog.md` — Expected: `1` each.
Run: `git diff --stat HEAD -- docs/specifications docs/rulebooks` — Expected: no output.

- [ ] **Step 5: Commit**

```bash
git add docs/index.md docs/changelog.md docs/ts12-comparison.md
git commit -m "intro, changelog: name TS12 and link the comparison"
```