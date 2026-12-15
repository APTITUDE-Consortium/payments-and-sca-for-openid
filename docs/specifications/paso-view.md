# PaSO View

## Abstract

This document defines how Wallets render transaction data for user consent. It specifies the generic rendering procedure, the normative set of value types for formatting claim values and labels, the locale selection procedure, and the UI elements used during a transaction.

## 1 Introduction

### 1.1 Overview

[PaSO Proof Metadata] defines how credential metadata carries transaction data type definitions, including claims with `display` arrays and `value_type` hints. This document defines how the Wallet uses that metadata to render transaction data to the user.

This document defines two rendering modes. In **dynamic rendering**, the Wallet renders any transaction data type generically using the metadata alone — no transaction-type-specific logic is required. In **static rendering**, the Wallet shows a purpose-built consent screen whose content, labels and languages are defined by the Transaction Data Type Rulebook, as defined in Section 5. A transaction data type whose rulebook contains a Static Presentation section is always rendered statically. Every other transaction data type is rendered dynamically, and the Wallet **SHALL** be able to render every such type with dynamic rendering.

PaSO View applies to both the simple and the advanced profile defined in [PaSO Core] Section 7. Whenever the user's credential selection changes which credential or `transaction_data` entry applies, the Wallet renders the transaction data anew per this document.

### 1.2 Requirements Notation

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC2119] and [RFC8174] when, and only when, they are written in all capital letters.

## 2 Generic Rendering

This section defines dynamic rendering. Section 5.3 specifies which of its requirements also apply to static rendering.

The Wallet **SHALL** be able to render any transaction data type generically. All claims that have a `display` array **SHALL** be rendered as a sequence of labelled values. Claims without a `display` array **MUST** be internal values irrelevant to the user's consent; the Wallet **MAY** omit them from the consent screen or show them in a separate detailed view.

The display order **SHALL** be the order in which the claims appear in the `claims` array, not the order of fields in the `payload` object.

Each label **SHALL** be rendered as plain text. Each value **SHALL** be formatted according to its `value_type` as defined in Section 3.

The Wallet **SHALL** ensure that all claims with a `display` array, and all populated UI elements — including the `security_hint` where present — have been displayed to the user before enabling the confirmation action. The Wallet **SHALL** make the denial action available at all times, including before all content has been displayed. For a `long_text` value (Section 3), content has been displayed only when the user has opened its dedicated view and the full value has been displayed there.

Relying Parties and Attestation Providers **MUST NOT** use labels, payload values, or hints to obfuscate information relevant to the user's consent.

The Wallet **SHALL** populate the UI elements defined in [PaSO Proof Metadata] Section 3.2 with the localised labels from the credential metadata. When a `security_hint` is present, the Wallet **SHALL** display it exactly as provided.

All labels are subject to the length limits and character constraints defined in [PaSO Proof Metadata] Section 3.3. The Wallet **SHALL** verify these constraints for every label it renders. If any label violates a constraint, the `transaction_data` entry is not compatible and the Wallet **SHALL** exclude it. The Wallet **MUST NOT** truncate, elide, or otherwise shorten a label; it **MAY** wrap a label across multiple lines provided the text remains visible in full. The Wallet **SHALL** likewise exclude a `transaction_data` entry whose displayed claim values contain characters prohibited by [PaSO Proof Metadata] Section 3.3 or exceed the maximum lengths of Section 3.1. The Wallet **MUST NOT** truncate, elide, or otherwise shorten a displayed claim value; it **MAY** wrap a value across multiple lines provided the text remains visible in full.

The Wallet **SHALL** be capable of displaying any label that conforms to the maximum lengths of [PaSO Proof Metadata] Section 3.3, and any displayed claim value that conforms to the maximum lengths of Section 3.1, in full, in every display configuration the Wallet supports — including platform accessibility text scaling. For action labels this **MAY** include wrapping the label across multiple lines, enlarging the control, or reducing the font size within the limits of legibility; the Wallet **MUST NOT** rely on platform default controls that truncate or ellipsize overflowing text. If, despite this, a conforming label or value cannot be displayed in full in the active display configuration, the Wallet **SHALL NOT** proceed with a partially displayed label or value: the `transaction_data` entry **SHALL** be treated as not compatible, and if no compatible entry remains, the Wallet **SHALL** cease processing and inform the user of the reason.

When claims contain `null` (array wildcard) in their `path`, the Wallet **SHALL** render them using the following recursive rule. For a given set of claims at a given nesting level:

1. Render all claims whose remaining path contains no `null`, in declared order.
2. Group the remaining claims by their shared path prefix up to and including the first `null`. For each such group, in the order of its first declared claim, iterate over the array elements at the `null` position: for each element, apply this rule recursively to the group's claims with the `null` resolved to that element's index.

The Wallet **SHOULD** display the complete transaction data on a single screen. Where this is not feasible, the Wallet **MAY** use scrolling, collapsible sections, or detailed views, provided the user can review the content in its entirety and the Wallet ensures the content has been displayed in full before enabling the confirmation action. A `long_text` value is shown only in its dedicated view (Section 3), never on the consent screen itself.

A `transaction_data` entry **MUST NOT** contain more than 10 displayed claim values. Displayed claim values are the instances, present in the `payload`, of claims that have a `display` array, counted after array wildcard expansion. UI elements do not count toward this limit. The count is the same in dynamic and static rendering, even where static rendering omits a claim. The Wallet **SHALL** be able to render 10 displayed claim values. A `transaction_data` entry that exceeds this limit is not compatible and the Wallet **SHALL** exclude it. A `transaction_data` entry **MUST NOT** contain more than one `long_text` value, counted in the same way; an entry that does is not compatible and the Wallet **SHALL** exclude it.

## 3 Value Types

Each claim metadata object that has a `display` array **MAY** include a `value_type` parameter that indicates how the Wallet **SHALL** format the claim value for display. If `value_type` is omitted, the value is treated as plain text and **MUST** be a string. The `value_type` parameter **MUST NOT** be used on claims without a `display` array.

The Wallet **SHALL** support all value types defined below. A `transaction_data` entry whose displayable claims declare a `value_type` not supported by the Wallet, or whose `payload` values do not conform to the declared `value_type`, is not compatible and the Wallet **SHALL** exclude it.

Labels — the `name` of a claim's `display` entry and the `value` of a `ui_labels` entry — are plain text. Value types apply to claim values only and **MUST NOT** be applied to labels.

<table>
<thead>
<tr><th><code>value_type</code></th><th>Description</th></tr>
</thead>
<tbody>
<tr>
<td><code>boolean</code></td>
<td>The value is a JSON boolean (<code>true</code> or <code>false</code>). The Wallet <b>SHALL</b> display it as a localised human-readable string or a clear and unmistakable graphical representation.</td>
</tr>
<tr>
<td><code>frequency</code></td>
<td markdown="1">

The value is one of the following frequency codes: `INDA` (intraday), `DAIL` (daily), `WEEK` (weekly), `TOWK` (every two weeks), `TWMN` (twice a month), `MNTH` (monthly), `TOMN` (every two months), `QUTR` (quarterly), `FOMN` (every four months), `SEMI` (twice a year), `YEAR` (yearly), `TYEA` (every two years).

The Wallet **SHALL** display it as a human-readable, localised string that accurately and unmistakably represents the frequency.

</td>
</tr>
<tr>
<td><code>image</code></td>
<td markdown="1">

The value is a string containing a resolvable URL or a Data URL per [RFC2397] pointing to an image. Images serve an informational or illustrative purpose; the user is not required to view them to give informed consent.

The image **MUST** be in PNG or JPEG format; an image in any other format makes the `transaction_data` entry not compatible. When resolving a URL, the Wallet **SHALL** send an `Accept` header listing `image/png` and `image/jpeg`.

If the URL is not a Data URL, it **MUST** use the `https` scheme and the `payload` **MUST** contain a sibling claim at the same path suffixed with `#integrity` containing a [W3C.SRI] hash of the image content. The Wallet **SHALL** resolve the URL and verify the content against the `#integrity` value. When resolving, the Wallet **SHALL** enforce a fetch timeout, **SHALL** follow at most 3 redirects, and **SHALL NOT** transmit cookies, credentials, or Wallet-identifying headers. If verification fails, the `transaction_data` entry is not compatible.

An image — the Data URL payload or the resolved content — **MUST NOT** exceed 512 KiB in encoded size, and its decoded dimensions **MUST NOT** exceed 2048 pixels in either direction. A non-conforming image makes the `transaction_data` entry not compatible.

Because images are informational only, they **MUST NOT** convey information required for the user's consent. The Wallet **SHALL** render images contained within the consent layout; an image **SHALL NOT** overlay or displace other transaction data or Wallet controls. See Section 6.3 for the linkability considerations of resolving remote images.

</td>
</tr>
<tr>
<td><code>iso_date</code></td>
<td>The value is an [ISO8601] date string. The Wallet <b>SHALL</b> display it in a user-friendly localised date format that accurately and unmistakably represents the date.</td>
</tr>
<tr>
<td><code>iso_time</code></td>
<td>The value is an [ISO8601] time string. The Wallet <b>SHALL</b> display it in a user-friendly localised time format that accurately and unmistakably represents the time.</td>
</tr>
<tr>
<td><code>iso_date_time</code></td>
<td>The value is an [ISO8601] date-time string. The Wallet <b>SHALL</b> display it in a user-friendly localised date-time format that accurately and unmistakably represents the date and time.</td>
</tr>
<tr>
<td><code>iso_currency</code></td>
<td>The value is an [ISO4217] Alpha-3 currency code string. The Wallet <b>MAY</b> display it in a user-friendly format (e.g., the currency symbol or full name) that accurately and unmistakably identifies the currency.</td>
</tr>
<tr>
<td><code>iso_currency_amount</code></td>
<td markdown="1">

The value is a string consisting of a decimal number (integer part, decimal point, fractional digits per [ISO4217]) followed by a space and an [ISO4217] Alpha-3 currency code (e.g., `"49.99 EUR"`).

The Wallet **MAY** display it in a user-friendly localised format that accurately and unmistakably represents the amount and currency.

</td>
</tr>
<tr>
<td><code>label_only</code></td>
<td markdown="1">

The Wallet **SHALL** render only the `name` from the locale-matched `display` entry, without any associated value. This type is intended for contexts where no value is needed to convey the meaning, such as informational statements (e.g., "This is a recurring payment").

The claim **MUST NOT** be `mandatory`. The value in the `payload` **MAY** be of any JSON type.

</td>
</tr>
<tr>
<td><code>long_text</code></td>
<td markdown="1">

The value is a string of plain text that is too long to show on the consent screen, such as the terms of a mandate. It **MAY** contain line feeds as permitted by [PaSO Proof Metadata] Section 3.3. The Wallet **SHALL** render each line feed as a line break and **SHALL NOT** interpret any other formatting.

On the consent screen, the Wallet **SHALL** show the claim's label together with a Wallet-controlled control that opens a dedicated view, and **SHALL** indicate whether that view has been read. The Wallet **MUST NOT** show any part of the value on the consent screen.

The Wallet **SHALL** render the dedicated view within its own controls, titled with the claim's label, and **SHALL** show the full value in it. The dedicated view **SHALL** offer a way back to the consent screen and **SHALL NOT** offer the confirmation action; the denial action remains available (Section 2). The Wallet **SHALL NOT** enable the confirmation action until the user has opened the dedicated view and the full value has been displayed there, for example by scrolling to its end. See Section 6.6.

</td>
</tr>
<tr>
<td><code>url</code></td>
<td markdown="1">

The value is a string containing a navigatable URL. URLs serve an informational or illustrative purpose; the user is not required to view them to give informed consent.

The URL **MUST** use the `https` scheme; otherwise the `transaction_data` entry is not compatible.

The Wallet **SHALL** display it as a clearly identifiable link. The Wallet **SHALL** display the full URL to the user; it **MUST NOT** replace or obscure the URL with alternative text. The Wallet **SHOULD** mitigate homograph confusion, e.g. by displaying an internationalised domain name in its punycode form when it contains confusable characters.

The Wallet **SHOULD NOT** make the URL navigable directly from the consent screen. If navigation is offered, it **SHALL** require an explicit user action clearly distinct from the consent actions, and the Wallet **SHOULD** indicate that the user is leaving the Wallet.

</td>
</tr>
</tbody>
</table>

### 3.1 Value Lengths

The following maximum lengths apply to displayed claim values (Section 2), in dynamic and in static rendering:

| `value_type`          | Maximum length                                                          |
|-----------------------|-------------------------------------------------------------------------|
| none (plain text)     | 140 grapheme clusters                                                   |
| `url`                 | 200 grapheme clusters                                                   |
| `long_text`           | 2,000 grapheme clusters                                                 |
| `iso_currency_amount` | 18 digits in the decimal number, integer and fractional digits together |

Lengths are counted on the string in the `payload`, as received and before formatting, in extended grapheme clusters as defined in [UAX29]. A value **MUST NOT** contain more code points than four times its maximum length in grapheme clusters: 560 for plain text, 800 for `url`, and 8,000 for `long_text`. Each instance of a claim after array wildcard expansion is counted separately. The other value types are bounded by their format; a `label_only` claim displays no value, and `image` values are bounded by their encoded size and dimensions.

A Transaction Data Type Rulebook **MAY** define a lower maximum length for a claim and **MUST NOT** define a higher one. Neither the credential metadata nor ad-hoc metadata can change a maximum length.

A `transaction_data` entry with a displayed claim value that exceeds its maximum length is not compatible, and the Wallet **SHALL** exclude it. Relying Parties **SHOULD** keep values substantially shorter than the maxima: the limits are an upper bound for interoperability, not a target.

## 4 Locale Selection

This section applies to dynamic rendering. Language selection in static rendering is defined in Section 5.4.

The Wallet **SHALL** maintain a locale priority list: an ordered sequence of [RFC5646] language tags representing the user's language preferences, in decreasing order of priority.

The Wallet **SHALL** render all `display` entries and `ui_labels` entries of a transaction either from a single locale or entirely from default entries (entries without a `locale`). It **SHALL NOT** combine entries of different locales, or locale-tagged and default entries, on one consent screen.

The arrays considered are the `display` arrays of all `claims` metadata objects that have one, together with all `ui_labels` entry arrays, for the matching transaction data type. The available tags are the `locale` values for which every considered array has an entry, compared case-insensitively.

The Wallet **SHALL** select the locale as follows:

1. For each locale in the priority list, in order, apply the Lookup matching scheme defined in [RFC4647] Section 3.4, using that locale as the language range and the available tags as the set of language tags to match against. On the first match, the matched tag is selected. The Wallet **SHALL** render every considered array from its entry with that tag and **SHALL NOT** continue.
2. If no locale in the priority list produced a match, and every considered array has a default entry, the default entries are selected. The Wallet **SHALL** render every considered array from its default entry.
3. Otherwise, the `transaction_data` entry is not compatible with the credential ([PaSO Core] Section 7.5).

A locale-tagged match for any locale in the priority list takes precedence over the default entries. The Wallet **SHALL NOT** treat a `transaction_data` entry as not compatible solely because the default entries were selected.

The Wallet **SHALL** report the selection in the `display_locale` holder binding proof claim per [PaSO Core]. The reported value is the selected tag as it appears in the metadata `locale` values, or the string `default` if the default entries were selected. It is not the priority-list locale used as the language range.

If the transaction data cannot be presented in the Wallet's current operating language, the Wallet **MAY** switch its entire user interface to another language the user understands for the duration of the PaSO presentation flow.

## 5 Static Rendering

### 5.1 Applicability

If the applicable Transaction Data Type Rulebook of a `transaction_data` entry contains a Static Presentation section per [PaSO Core] Section 5.3, the Wallet **SHALL** render the entry with static rendering and **SHALL NOT** render it with dynamic rendering. Such an entry is not compatible with the credential ([PaSO Core] Section 7.5) if:

1. the Wallet does not implement that rulebook for the exact transaction data type identifier of the entry, including its version; or
2. the entry carries an ad-hoc `metadata` parameter per [PaSO Proof Metadata] Section 5.

Condition 1 needs no knowledge of rulebooks the Wallet does not implement: the Attestation Provider lists such a type in the credential metadata as an empty object, without claims metadata ([PaSO Proof Metadata] Section 3), so a Wallet that does not implement the rulebook cannot render the entry and finds it not compatible ([PaSO Core] Section 7.5).

The Wallet renders every other `transaction_data` entry with dynamic rendering. Neither the Wallet, the Attestation Provider nor the Relying Party chooses the rendering mode: it follows from the transaction data type.

### 5.2 Credential Metadata

Static rendering does not change how the credential metadata is obtained or which transaction data types a credential supports. The Wallet **SHALL** retrieve and verify the signed credential metadata per [PaSO Proof Metadata], and the transaction data type **SHALL** be listed in its `transaction_data_types`. The entry for that type carries no display data ([PaSO Proof Metadata] Section 3), and the Wallet **SHALL** ignore any that is present: static rendering uses no display data supplied by the Attestation Provider, including any `security_hint`. The `payload` **SHALL** conform to the Transaction Data Type Rulebook.

### 5.3 Presentation Obligations

In static rendering, the Wallet **SHALL** display the content that the Static Presentation section of the rulebook requires, in the manner it requires. It **SHALL** title the consent screen, label the displayed claims, and label the affirmative and denial actions with the strings that the Static Presentation section defines for the language selected per Section 5.4, exactly as defined. If the Static Presentation section defines a security hint, the Wallet **SHALL** display it exactly as defined, in that language; otherwise, the Wallet displays no security hint. The Wallet uses its own layout within the display obligations of the rulebook.

The following requirements of Section 2 apply to static rendering unchanged: all content required for display **SHALL** have been displayed before the confirmation action is enabled; the denial action **SHALL** be available at all times; the Wallet **MUST NOT** truncate, elide, or otherwise shorten any label or displayed claim value, and **SHALL** be capable of displaying any conforming label or value in full; displayed claim values **SHALL** be formatted according to their `value_type` per Section 3; a `transaction_data` entry whose displayed claim values contain prohibited characters or exceed the maximum lengths of Section 3.1 **SHALL** be excluded; and the limit on the number of displayed claim values applies.

### 5.4 Language and `display_locale`

A statically rendered consent screen **SHALL** use a single language, selected from the languages that the Static Presentation section defines.

The Wallet **SHALL** select the language as follows. For each locale in its locale priority list (Section 4), in order, it applies the Lookup matching scheme defined in [RFC4647] Section 3.4, using that locale as the language range and the language tags of the Static Presentation section as the set of language tags to match against. On the first match, the matched tag is selected. If no locale in the priority list produces a match, the fallback language of the Static Presentation section is selected. The language selection never makes a `transaction_data` entry not compatible.

The Wallet **SHALL** report the selected tag, as it appears in the rulebook, in the `display_locale` holder binding proof claim per [PaSO Core]. In static rendering, `display_locale` **SHALL NOT** be `default`.

If the static presentation is not in the Wallet's current operating language, the Wallet **MAY** switch its entire user interface to that language for the duration of the PaSO presentation flow.

## 6 Security Considerations

_**Note**: This section is **informative**._

### 6.1 Metadata as an Injection Channel

Everything the Wallet renders during consent originates outside the Wallet: labels and value types from the Attestation Provider's signed metadata, and — through value formatting — values from the Relying Party's `payload`. The constraints in this document and in [PaSO Proof Metadata] Section 3.3 (length limits, character prohibitions, text-only labels, resource limits, rendering caps) exist to keep this channel from being usable to obfuscate or forge consent content. Wallets should treat every metadata- or payload-supplied string strictly as display data — never as markup beyond the constructs explicitly permitted by the declared value type, and never as code or instructions.

### 6.2 Why Truncation Is Prohibited

Section 2 forbids truncating, eliding, or shortening labels and displayed claim values. Attacker-influenced text truncates to attacker-chosen prefixes: a label or payee name crafted so that platform ellipsis cuts it after "Confirm payment of €1.00" hides the continuation. Divergent, implementation-defined truncation behaviour across Wallets would make such attacks reliable. Exclusion of the entire entry is therefore the only permitted failure mode for oversized content. The maximum lengths of Section 3.1 and [PaSO Proof Metadata] Section 3.3 let every Wallet show such text in full. The code-point cap and the prohibition of line-breaking characters keep a value from occupying more space than its length suggests.

### 6.3 Linkability of Remote Resources

Resolving a remote image URL at consent time reveals the transaction timing and the Wallet's network address to the host serving the image. Attestation Providers and Relying Parties should prefer Data URLs for images. Wallets resolving remote images should be aware of this correlation channel; the considerations of [PaSO Proof Metadata] Section 8 on unlinkability apply in spirit, even though the fetch is triggered by the transaction itself.

### 6.4 Confusable Text and Wallet Chrome Spoofing

The character constraints prohibit directional embedding and override characters, but cannot prevent homoglyphs or text that mimics Wallet UI (e.g., a label reading "✓ Verified by your Wallet"). Wallets should render metadata-supplied content so that it is visually attributable as transaction content and cannot be mistaken for Wallet-generated UI or system dialogs — for example, through clear containment within the consent layout and consistent, Wallet-controlled styling of its own controls.

### 6.5 Why the Number of Displayed Claim Values Is Limited

A user can realistically review only a small number of values before confirming a transaction; a consent screen that lists more invites approval without review. Section 2 therefore fixes the limit at 10 displayed claim values for every Wallet rather than leaving it Wallet-defined: a single limit makes behaviour identical across Wallets, so a transaction cannot be presentable in one Wallet and rejected by another, and every Wallet can design its consent screen for a known maximum. A `transaction_data` entry over the limit is excluded rather than shortened, for the reasons given in Section 6.2. Because Section 3.1 also bounds each value, the limit bounds the consent screen as a whole.

### 6.6 Why Long Text Has a Dedicated View

Long content on the consent screen would push other transaction data out of view and give room for text that imitates Wallet UI (Section 6.4). A `long_text` value is therefore never shown there. A preview is not permitted either, because a shortened value is an attacker-chosen prefix (Section 6.2). The dedicated view is rendered within the Wallet's own controls and titled with the claim's label, so its content is visibly transaction content. The user must open it before confirming, because displayed content is content the user consents to; information the user need not read belongs in a `url`. Allowing at most one `long_text` value per entry keeps the reading effort bounded.

## 7 References

| Reference                      | Description                                                                                                                |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| [PaSO Core]                    | [PaSO Core](paso-core.md)                                                                                                  |
| [PaSO Proof Metadata]          | [PaSO Proof: Metadata Module](proof/paso-proof-metadata.md)                                                                |
| [OID4VCI]                      | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [RFC2119]                      | [RFC 2119 — Key words for use in RFCs](https://www.rfc-editor.org/rfc/rfc2119.html)                                        |
| [RFC8174]                      | [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html)        |
| [RFC4647]                      | [RFC 4647 — Matching of Language Tags](https://www.rfc-editor.org/rfc/rfc4647.html)                                        |
| [RFC5646]                      | [RFC 5646 — Tags for Identifying Languages](https://www.rfc-editor.org/rfc/rfc5646.html)                                   |
| [RFC2397]                      | [RFC 2397 — The "data" URL scheme](https://www.rfc-editor.org/rfc/rfc2397.html)                                            |
| [UAX29]                        | [Unicode Standard Annex #29 — Unicode Text Segmentation](https://www.unicode.org/reports/tr29/)                            |
| [W3C.SRI]                      | [Subresource Integrity](https://www.w3.org/TR/SRI/)                                                                        |
| [ISO8601]                      | [ISO 8601 — Date and time format](https://www.iso.org/iso-8601-date-and-time-format.html)                                  |
| [ISO4217]                      | [ISO 4217 — Currency codes](https://www.iso.org/iso-4217-currency-codes.html)                                              |

## Annex A: Examples

_**Note**: This annex is **informative**._

### A.1 Locale Selection

The following examples apply Section 4 to the transaction data type of [PaSO Proof Metadata] Annex A.6. Every array in that metadata carries entries for `en` and `de` and a default entry, so the available tags are `en` and `de`, and the default entries are available as a fallback.

| Wallet locale priority list | Lookup                                     | Entries rendered | `display_locale` |
|-----------------------------|--------------------------------------------|------------------|------------------|
| `de`, `en`                  | `de` matches `de`                          | `de`             | `de`             |
| `de-CH`                     | `de-CH` truncates to `de`, which matches   | `de`             | `de`             |
| `fr`, `de`                  | `fr` no match; `de` matches                | `de`             | `de`             |
| `fr`                        | no match                                   | default          | `default`        |

In the third row, German is shown although the first preference, `fr`, is unavailable: a locale-tagged match anywhere in the priority list takes precedence over the default entries. In the fourth row, the user sees the issuer's fallback text, and the proof says so: `display_locale` is `default`, not `fr`.

If the same metadata carried no default entries, the fourth row would produce no selection, and the `transaction_data` entry would not be compatible with the credential.
