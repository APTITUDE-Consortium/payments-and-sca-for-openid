# PaSO: Maximum Lengths for Displayed Claim Values — Design

Date: 2026-12-15 · Branch: `draft-3` · Size: small-to-medium change (View, Metadata, Payment; one sentence in Core) · Origin: [issue #13](https://github.com/APTITUDE-Consortium/payments-and-sca-for-openid/issues/13)

## Intent

Labels have maximum lengths (Metadata §3.3), but displayed claim values do not. The Wallet must still show every value in full. As a result:

- A single long value, such as a 2,000-character `payee.name`, can push the rest of the consent screen off screen.
- It can carry text that imitates Wallet UI (View §6.4).
- It breaks Payment §3.1, which requires `amount` and `payee.name` to be visible on the same screen as the affirmative action.

The limit of 10 displayed values does not help when one value is unbounded.

The fix gives every consent screen a known worst case, so Wallets can be built and certified against it:

- bounded values;
- a ban on line-breaking characters;
- a cap on the size of a grapheme cluster;
- the same display obligation for values that already applies to labels.

## Goals

- **Bounded size.** Every displayed claim value is bounded, in grapheme clusters and in code points.
- **No line breaks.** Displayed values cannot contain line-breaking or control characters.
- **Display obligation.** The Wallet can show every conforming value in full, in every display configuration it supports. Otherwise the entry is not compatible, exactly as for labels.
- **No truncation, in both modes.** Truncating a value is prohibited explicitly in §2, which §5.3 already assumes.
- **Denial always available.** The denial action is available at all times, in both rendering modes.
- **`payee.name`.** It fits SEPA practice: at most 70, and it *corresponds to* the registered name rather than matching it exactly.
- **Long text.** Content that is legitimately longer than 140, such as mandate terms, has its own value type, `long_text`. The Wallet shows it in a dedicated view, and the user must read it before confirming. The main consent screen stays short.

## Non-goals

- **Rechecking by the Authorizing Party.** Display constraints stay a Wallet obligation, as for labels today; Verify is unchanged (decided: option b). Payment's 70 is still checked by the Authorizing Party, because it is part of payload conformance to the rulebook (Verify step 5).
- **Limits set in metadata.** Neither credential metadata nor ad-hoc metadata can set or change a value limit. Only rulebooks can, consistent with #17.
- **Images.** They are already bounded by encoded size and pixel dimensions (View §3). #12 tracks Data-URL-only images.
- **Homoglyphs and confusable text.** View §6.4 remains informative.

## Review of the issue

The argument holds. Changes to the proposal:

1. **Grapheme clusters alone are not a bound.**
   - Line breaks are allowed in values, so 140 clusters of `\n` fill 140 lines.
   - A single extended grapheme cluster ([UAX29]) can carry any number of combining marks.

   The design adds a character ban and a code-point cap.
2. **`url` and `iso_currency_amount` are unbounded too.** Both get limits. The other typed values are bounded by their format.
3. **A display obligation for values.** Without it the limit cannot be tested in certification.
4. **`payee.name` at 70 would conflict with Payment §2,** which requires an exact match with the registered name. Registered legal names can exceed 70. Following SEPA practice, the name must *correspond to* the registered name, and abbreviations are allowed.

## Approaches considered

- **Chosen: grapheme limits per value type, plus a code-point cap of 4× and a character ban.** It is one counting rule, easy to test, and it covers the stacked-combining-marks case and total size.
- **Rejected: the Stream-Safe Text Format (UAX #15, at most 30 non-starters in a row).** It targets stacking directly but does not bound total size, and it is harder to explain and test.
- **Rejected: rechecking by the Authorizing Party in Verify (option a).** Decided against: display constraints remain a Wallet obligation.
- **Rejected for `payee.name`: a limit of 140 with exact matching.** It departs from SEPA's 70-character beneficiary name and still fails for longer registered names.
- **Chosen for long content: a `long_text` value type with a dedicated view that must be read (option A).** It matches the existing rule that all displayed content is shown before confirmation.
- **Rejected for long content: `long_text` as informational, like `url` and `image` (option B).** A `url` already does that job, and consent-relevant terms could be placed where nobody reads them.
- **Rejected for long content: a preview on the main screen.** A first line or "…more" is the attacker-chosen prefix that View §6.2 warns about.

## Design

### Value limits (View §3, new subsection after the value-type table)

| Displayed value | Maximum length |
|---|---|
| Plain text (no `value_type`) | 140 grapheme clusters |
| `url` | 200 grapheme clusters |
| `iso_currency_amount` | at most 18 digits in the decimal number |

How limits are counted and applied:

- Every grapheme limit carries a code-point cap of 4× the limit: 560 code points for plain text and 800 for `url`.
- Lengths are counted on the `payload` string as received, before formatting.
- Each instance after array wildcard expansion is counted separately.
- Other value types are bounded by their format. `label_only` displays no value. `image` is bounded by its own rules.
- A Transaction Data Type Rulebook **MAY** set a stricter limit for a claim. It **MUST NOT** set a looser one.
- A value over its limit makes the `transaction_data` entry not compatible.
- These rules apply in both rendering modes.

### Characters (Metadata §3.3)

- **Labels.** Labels already **MUST NOT** contain C0 or C1 control characters. U+2028 LINE SEPARATOR and U+2029 PARAGRAPH SEPARATOR are added to this ban.
- **Displayed claim values.** The same ban now applies to displayed claim values.
- **Code-point cap for labels.** Every label maximum gets a code-point cap of 4× the maximum. This includes the default of 100 for rulebook-defined UI elements.
- **Directional characters.** The existing ban on U+202A–U+202E in all `payload` strings is unchanged.

### Display obligations (View §2, §5.3, §6.2)

**§2:**
- The Wallet **MUST NOT** truncate, elide or otherwise shorten a displayed claim value. It **MAY** wrap it.
- The Wallet **SHALL** be capable of displaying any conforming value in full, in every display configuration it supports, including accessibility text scaling. Where it cannot, the entry is not compatible. This is the label rule, extended to values.
- The exclusion sentence covers the new character ban and the value limits.
- The denial action **SHALL** be available at all times, including before all content has been displayed.

**§5.3:** its list gains the value limits, the character ban and the always-available denial action.

**§6.2:** the reasoning covers values as well as labels.

### Long text (View §2, §3, §3.1, §5.3, §6; Metadata §3.3)

A new `value_type`, `long_text`, decided as option A (required reading):

- **Value.** A string of at most 2,000 grapheme clusters, with the 4× code-point cap (8,000). It is listed in the §3.1 table.
- **Line feeds.** U+000A LINE FEED is permitted in `long_text` values only, and never more than two in a row. All other C0 and C1 control characters, U+2028 and U+2029 remain banned. This is the one exception to the Metadata §3.3 ban.
- **Main screen.** The Wallet shows the claim's label and a Wallet-controlled control that opens the dedicated view. It **MUST NOT** show any part of the value on the main screen. The control indicates whether the text has been read.
- **Dedicated view.** Wallet-controlled, titled with the claim's label, showing the full text as plain text with each line feed rendered as a line break. It offers a way back to the main screen and no confirmation action. The denial action remains available, per §2.
- **Required reading.** The Wallet enables the confirmation action only after the user has opened the dedicated view and the full text has been displayed there, for example by scrolling to its end. For `long_text`, "displayed in full" means in the dedicated view, which may scroll.
- **Count.** A `transaction_data` entry **MUST NOT** contain more than one `long_text` value, counted after array wildcard expansion; otherwise it is not compatible. The value counts toward the limit of 10 displayed claim values.
- **Static rendering.** A rulebook may declare a claim as `long_text`; the dedicated view is then titled with the rulebook's label string. §5.3 needs no new rule beyond the existing reference to Section 3.
- **Security consideration (View §6.6, new).** Why long text has no preview, why it is shown inside Wallet chrome, and why it must be read.

### Payment rulebook

- **§1:** `payee.name` has a maximum length of 70 grapheme clusters, the SEPA beneficiary name length (ISO 20022 `Max70Text`).
- **§2:** `payee.name` corresponds to the name registered for `payee.id`; an abbreviation, as used in SEPA credit transfers, is acceptable. Whether the name corresponds is decided by the Authorizing Party, as with a "close match" in Verification of Payee.
- The type identifier stays `urn:paso:sca:global:payment:1`, because the draft is unpublished.

### Core §5.5

The Relying Party constructs the `payload` within the value limits of [PaSO View] Section 3 and of the rulebook.

## Changes

1. **`paso-view.md`**: §2, §3 (new "Value Lengths" subsection), §5.3, §6.2; §7 references gain [UAX29] if absent.
2. **`paso-proof-metadata.md`**: §3.3.
3. **`docs/rulebooks/transaction_data/Payment.md`**: §1, §2.
4. **`paso-core.md`**: §5.5, the Relying Party bullet.
5. **Long text (follow-up commits):** `paso-view.md` §2, §3 (new `long_text` row), §3.1, §6.6 (new); `paso-proof-metadata.md` §3.3 (line-feed exception); `docs/changelog.md`.
6. **`docs/changelog.md`**:
   - **Breaking** for Wallet: value limits, the character ban and the display obligation; the denial action is always available.
   - **Breaking** for Relying Party: payloads within the limits; `payee.name` at most 70.
   - **Breaking** for Attestation Provider: the label code-point cap and the U+2028/U+2029 ban.
   - **Clarified** for Authorizing Party: `payee.name` matching.
   - **Breaking** for Rulebook authors, who **MUST NOT** loosen the default limits.
   - Matching items per document.

## Calls made (correct if wrong)

- **140 / 200 / 18.** 140 is ISO 20022 `Max140Text`, the SEPA remittance length. 200 for `url` covers realistic merchant URLs. 18 digits is the `totalDigits` of ISO 20022 amounts.
- **4× code-point cap.** Real text averages well under 2 code points per cluster.
- **The character ban covers displayed values only,** not every `payload` string. Non-displayed fields carry no display risk.
- **The label code-point cap is a breaking change for Attestation Providers** only in theory: no realistic label exceeds it.
- **`long_text` at 2,000 grapheme clusters.** Long enough for mandate terms or a detailed purpose, short enough to read on a phone before confirming.
- **At most one `long_text` per entry.** It keeps the worst case at one dedicated view, and two long texts would be one too many to read before paying.
- **At most two line feeds in a row.** Allows paragraphs, but not blank screens of whitespace.
- **Adding `long_text` is Breaking for Wallets,** because View §3 requires Wallets to support every value type.

## Open points

- None. Image limits are tracked in #12.