# Maximum Lengths for Displayed Claim Values — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Displayed claim values get maximum lengths, a code-point cap and a ban on line-breaking characters. The Wallet's no-truncation rule and its display obligation extend from labels to values, and the denial action is always available. Payment's `payee.name` is limited to 70 and corresponds to the registered name, following SEPA practice.

**Architecture:** Documentation only, one commit per task:
1. Metadata §3.3, the character rules and the label code-point cap.
2. View, which consumes the terms of Task 1.
3. Payment and Core.
4. The changelog.

**Tech Stack:** Markdown, MkDocs Material.

**Spec:** `superpowers/specs/2026-12-15-paso-value-length-limits-design.md`

## Global Constraints

- **Limits, exactly:**

  | Displayed value | Maximum length | Code-point cap |
  |---|---|---|
  | plain text (no `value_type`) | 140 grapheme clusters | 560 |
  | `url` | 200 grapheme clusters | 800 |
  | `iso_currency_amount` | 18 digits in the decimal number, integer and fractional digits together | — |
  | Payment `payee.name` | 70 grapheme clusters | 280 |

  Every label gets a code-point cap of four times its maximum length.
- **Counting:** on the `payload` string as received, before formatting, in extended grapheme clusters per [UAX29]. Each instance after array wildcard expansion counts separately.
- **Banned characters**, in labels and in displayed claim values:
  - C0 and C1 control characters;
  - U+2028 LINE SEPARATOR;
  - U+2029 PARAGRAPH SEPARATOR.

  The existing U+202A–U+202E ban on all `payload` strings is unchanged.
- **Who sets limits:** rulebooks may set lower limits but never higher ones. Metadata cannot set limits.
- **Verify is not changed** (design decision: option b).
- **Headings:** the only new heading is View **§3.1 Value Lengths**, and no section is renumbered.
- **Files that change** (only these):
  - `docs/specifications/proof/paso-proof-metadata.md`
  - `docs/specifications/paso-view.md`
  - `docs/rulebooks/transaction_data/Payment.md`
  - `docs/specifications/paso-core.md`
  - `docs/changelog.md`
- **Build check** (after every task): `.venv/bin/mkdocs build --strict -q -d /tmp/paso13-site-$$` exits 0. Use a per-run directory, because parallel builds into one directory race.

## Review Focus

- **Labels vs values.** The code-point cap and the U+2028/U+2029 ban apply to both. A reader of Metadata §3.3 alone must see that they cover values too, and where the value lengths are defined (Task 1).
- **Static rendering.** Every new View §2 obligation is also in the §5.3 list: the value limits, the character ban, the display obligation for values, the denial action and no truncation (Task 2).
- **A rulebook cannot raise a limit, and metadata cannot set one** (Task 2, §3.1).
- **`payee.name` above 70 characters in the registry** is answered by Payment §2 "corresponds to", not by a longer limit (Task 3).
- **Stale wording.** §6.2 and §5.3 no longer speak of labels only, or of directional characters only (Task 2).

---

### Task 1: Metadata §3.3

**Files:** Modify `docs/specifications/proof/paso-proof-metadata.md` (§3.3 only).

**Interfaces:** Produces the character rules ("C0 or C1 control characters, U+2028 LINE SEPARATOR, or U+2029 PARAGRAPH SEPARATOR") and the cap ("four times its maximum length"), which View cites as [PaSO Proof Metadata] Section 3.3.

- [ ] **RED.** Count the following in the file, in this order:
  1. `U+2028`
  2. `four times its maximum length`
  3. `[PaSO View] Section 3.1`
  4. `Labels **MUST NOT** contain C0 or C1 control characters`

  Expected: `0 0 0 1`.
- [ ] **Code-point cap.** After the sentence ending "…a maximum of 100 grapheme clusters applies.", append: " A label **MUST NOT** contain more code points than four times its maximum length in grapheme clusters, so that a single grapheme cluster cannot carry an unbounded sequence of combining characters."
- [ ] **Character paragraph.** Replace "Labels **MUST NOT** contain C0 or C1 control characters; this prohibits line breaks within labels — line wrapping is a rendering decision of the Wallet." with:

  > Labels and displayed claim values ([PaSO View] Section 2) **MUST NOT** contain C0 or C1 control characters, U+2028 LINE SEPARATOR, or U+2029 PARAGRAPH SEPARATOR; this prohibits line breaks within them — line wrapping is a rendering decision of the Wallet. The maximum lengths of displayed claim values are defined in [PaSO View] Section 3.1.

  The directional-character sentences that follow are unchanged.
- [ ] **GREEN.** Rerun the counts. Expected: `1 1 1 0`. Then run the build check.
- [ ] **Commit:** `git commit -m "metadata: no line separators in labels and values, code-point cap for labels (#13)" -- docs/specifications/proof/paso-proof-metadata.md`

### Task 2: View §2, §3.1, §5.3, §6.2, §6.5, §7

**Files:** Modify `docs/specifications/paso-view.md`.

**Interfaces:** Consumes the Task 1 wording. Produces **§3.1 Value Lengths**, cited by Tasks 3 and 4 as `[PaSO View] Section 3.1`.

- [ ] **RED.** Count the following, in this order:
  1. `### 3.1 Value Lengths`
  2. `denial action available at all times`
  3. `or otherwise shorten a displayed claim value`
  4. `[UAX29]`
  5. `prohibited directional formatting characters`
  6. `the directional formatting characters prohibited by`

  Expected: `0 0 0 0 1 1`.
- [ ] **§2, the confirmation paragraph.** After "…have been displayed to the user before enabling the confirmation action.", append: " The Wallet **SHALL** make the denial action available at all times, including before all content has been displayed."
- [ ] **§2, the label paragraph.** Replace its last sentence ("The Wallet **SHALL** likewise exclude … Section 3.3.") with:

  > The Wallet **SHALL** likewise exclude a `transaction_data` entry whose displayed claim values contain characters prohibited by [PaSO Proof Metadata] Section 3.3 or exceed the maximum lengths of Section 3.1. The Wallet **MUST NOT** truncate, elide, or otherwise shorten a displayed claim value; it **MAY** wrap a value across multiple lines provided the text remains visible in full.
- [ ] **§2, the capability paragraph.** Make three changes:
  1. "any label that conforms to the maximum lengths of [PaSO Proof Metadata] Section 3.3 in full" becomes "any label that conforms to the maximum lengths of [PaSO Proof Metadata] Section 3.3, and any displayed claim value that conforms to the maximum lengths of Section 3.1, in full".
  2. "a conforming label cannot be displayed in full" becomes "a conforming label or value cannot be displayed in full".
  3. "a partially displayed label" becomes "a partially displayed label or value".
- [ ] **§3.1, new, after the value-type `</table>`.** Insert:

  ```markdown
  ### 3.1 Value Lengths

  The following maximum lengths apply to displayed claim values (Section 2), in dynamic and in static rendering:

  | `value_type`          | Maximum length                                                           |
  |-----------------------|--------------------------------------------------------------------------|
  | none (plain text)     | 140 grapheme clusters                                                    |
  | `url`                 | 200 grapheme clusters                                                    |
  | `iso_currency_amount` | 18 digits in the decimal number, integer and fractional digits together |

  Lengths are counted on the string in the `payload`, as received and before formatting, in extended grapheme clusters as defined in [UAX29]. A value **MUST NOT** contain more code points than four times its maximum length in grapheme clusters: 560 for plain text and 800 for `url`. Each instance of a claim after array wildcard expansion is counted separately. The other value types are bounded by their format; a `label_only` claim displays no value, and `image` values are bounded by their encoded size and dimensions.

  A Transaction Data Type Rulebook **MAY** define a lower maximum length for a claim and **MUST NOT** define a higher one. Neither the credential metadata nor ad-hoc metadata can change a maximum length.

  A `transaction_data` entry with a displayed claim value that exceeds its maximum length is not compatible, and the Wallet **SHALL** exclude it. Relying Parties **SHOULD** keep values substantially shorter than the maxima: the limits are an upper bound for interoperability, not a target.
  ```

  Align the table as shown.
- [ ] **§5.3, second paragraph.** Replace it with:

  > The following requirements of Section 2 apply to static rendering unchanged: all content required for display **SHALL** have been displayed before the confirmation action is enabled; the denial action **SHALL** be available at all times; the Wallet **MUST NOT** truncate, elide, or otherwise shorten any label or displayed claim value, and **SHALL** be capable of displaying any conforming label or value in full; displayed claim values **SHALL** be formatted according to their `value_type` per Section 3; a `transaction_data` entry whose displayed claim values contain prohibited characters or exceed the maximum lengths of Section 3.1 **SHALL** be excluded; and the limit on the number of displayed claim values applies.
- [ ] **§6.2.**
  - "Section 2 forbids truncating, eliding, or shortening labels." becomes "Section 2 forbids truncating, eliding, or shortening labels and displayed claim values."
  - "a label crafted so that" becomes "a label or payee name crafted so that".
  - Append: " The maximum lengths of Section 3.1 and [PaSO Proof Metadata] Section 3.3 let every Wallet show such text in full. The code-point cap and the prohibition of line-breaking characters keep a value from occupying more space than its length suggests."
- [ ] **§6.5.** Append to the paragraph: " Because Section 3.1 also bounds each value, the limit bounds the consent screen as a whole."
- [ ] **§7.** Add a `[UAX29]` row after `[RFC2397]`, aligned to the table, with the Description as in Metadata: `[Unicode Standard Annex #29 — Unicode Text Segmentation](https://www.unicode.org/reports/tr29/)`.
- [ ] **GREEN.**
  - Rerun the counts. Expected: `1 1 1 ≥2 0 0`.
  - `rg -n 'shortening labels\.|directional formatting characters' docs/specifications/paso-view.md` returns no output.
  - Run the build check.
- [ ] **Commit:** `git commit -m "view: maximum lengths for displayed claim values, no truncation, denial always available (#13)" -- docs/specifications/paso-view.md`

### Task 3: Payment §1, §2; Core §5.5

**Files:**
- `docs/rulebooks/transaction_data/Payment.md`
- `docs/specifications/paso-core.md`: the §5.5 Relying Party bullet.

**Interfaces:** Consumes `[PaSO View] Section 3.1` from Task 2.

- [ ] **RED.** Count the following, in this order:
  1. In Payment: `At most 70 grapheme clusters`
  2. In Payment: `must correspond to the name`
  3. In Payment: `must match the name`
  4. In Core: `[PaSO View] Section 3.1`

  Expected: `0 0 1 0`.
- [ ] **Payment §1, the `["payee", "name"]` row.** The Description becomes "Name of the Payee to whom the payment is being made. At most 70 grapheme clusters ([PaSO View] Section 3.1)." Pad it to the column width.
- [ ] **Payment §2, item 1.** The second sentence becomes:

  > The `payee.name` must correspond to the name associated with the `payee.id` in those records; as in SEPA credit transfers, an abbreviated form of the registered name is acceptable. Whether the name corresponds is the Authorizing Party's decision, comparable to a close match in a Verification of Payee check.
- [ ] **Core §5.5, the Relying Party bullet.** After "…as the Attestation Provider must for the metadata it publishes.", append: " In either case, displayed claim values **SHALL** conform to the maximum lengths of [PaSO View] Section 3.1, including any stricter maximum lengths of the rulebook, and to the character constraints of [PaSO Proof Metadata] Section 3.3."
- [ ] **GREEN.**
  - Rerun the counts. Expected: `1 1 0 1`.
  - Check that Payment A.1's `"Acme Store"` is still within 70 (it is 10).
  - Run the build check.
- [ ] **Commit:** `git commit -m "payment, core: payee.name at most 70 and corresponds to the registered name; relying party within value limits (#13)" -- docs/rulebooks/transaction_data/Payment.md docs/specifications/paso-core.md`

### Task 4: Changelog

**Files:** `docs/changelog.md`.

Follow the house style: one tag per item, Breaking before New before Clarified within each section, and links per section. Insert each item after the last item with the same tag in its section.

- [ ] **RED.** `grep -cF '§3.1](specifications/paso-view.md)' docs/changelog.md`. Expected: `0`.
- [ ] **What to change → Wallet (Breaking):** "Treat an entry as not compatible when a displayed claim value exceeds its maximum length (140 grapheme clusters for plain text, 200 for `url`, 18 digits for `iso_currency_amount`, or a stricter rulebook limit), has more code points than four times that length, or contains a control character, U+2028 or U+2029. Never truncate a value; display every conforming value in full, or treat the entry as not compatible. Keep the denial action available at all times ([View §2, §3.1, §5.3](specifications/paso-view.md), [Metadata §3.3](specifications/proof/paso-proof-metadata.md))."
- [ ] **→ Relying Party (Breaking):** "Keep displayed claim values within their maximum lengths and free of control characters, U+2028 and U+2029. For Payment, keep `payee.name` to 70 grapheme clusters ([View §3.1](specifications/paso-view.md), [Metadata §3.3](specifications/proof/paso-proof-metadata.md), [Core §5.5](specifications/paso-core.md), [Payment §1](rulebooks/transaction_data/Payment.md))."
- [ ] **→ Attestation Provider (Breaking):** "Keep each label within four times its maximum length in code points, and free of U+2028 and U+2029 ([Metadata §3.3](specifications/proof/paso-proof-metadata.md))."
- [ ] **→ Authorizing Party (Clarified):** "For Payment, `payee.name` must correspond to the registered name; an abbreviation, as in SEPA credit transfers, is acceptable ([Payment §2](rulebooks/transaction_data/Payment.md))."
- [ ] **→ Rulebook authors (Breaking):** "A rulebook may lower the maximum length of a displayed claim value, but must not raise it ([View §3.1](specifications/paso-view.md))."
- [ ] **Changes by document:**
  - **PaSO View (Breaking):** "New §3.1 sets maximum lengths for displayed claim values, with a code-point cap. §2 extends the prohibition of truncation and the display obligation from labels to values, and the denial action is available at all times ([View §2, §3.1, §5.3](specifications/paso-view.md))."
  - **PaSO View (Clarified):** "§6.2 covers values as well as labels, and §6.5 notes that bounded values bound the consent screen ([View §6.2, §6.5](specifications/paso-view.md))."
  - **Metadata Module (Breaking):** "Labels and displayed claim values must not contain C0 or C1 control characters, U+2028 or U+2029, and a label must not exceed four times its maximum length in code points ([Metadata §3.3](specifications/proof/paso-proof-metadata.md))."
  - **PaSO Core (Clarified):** "The Relying Party keeps displayed claim values within the limits of View §3.1 and Metadata §3.3 ([Core §5.5](specifications/paso-core.md))."
  - **Payment rulebook (Breaking):** "`payee.name` is limited to 70 grapheme clusters and must correspond to the registered name; an abbreviation, as in SEPA credit transfers, is acceptable ([Payment §1, §2](rulebooks/transaction_data/Payment.md))."
- [ ] **GREEN.**
  - The RED count is now at least `3`.
  - `rg -n 'shortening labels\.|must match the name' docs -g '!changelog.md'` returns no output.
  - Run the build check.
- [ ] **Commit:** `git commit -m "changelog: maximum lengths for displayed claim values (#13)" -- docs/changelog.md`