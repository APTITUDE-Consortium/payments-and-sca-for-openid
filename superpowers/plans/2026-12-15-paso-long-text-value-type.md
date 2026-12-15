# Long Text Value Type — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A new `value_type`, `long_text`, for displayed text of up to 2,000 grapheme clusters. The Wallet shows only its label and a control on the consent screen, shows the full text in a dedicated view, and enables confirmation only after that view has been read (option A).

**Architecture:** Documentation only, one commit per task, on top of the #13 commits (`f0e5db8`):
1. Metadata §3.3, the line-feed exception.
2. View §2, §3, §3.1, §6.6.
3. The changelog.

**Tech Stack:** Markdown, MkDocs Material.

**Spec:** `superpowers/specs/2026-12-15-paso-value-length-limits-design.md`, section "Long text".

## Global Constraints

- **Name, exactly:** `long_text`. The view is the **dedicated view**; the main screen is the **consent screen**.
- **Limits:** 2,000 grapheme clusters, 8,000 code points. At most one `long_text` value per `transaction_data` entry, counted after array wildcard expansion. It counts toward the limit of 10 displayed claim values.
- **Line feeds:** U+000A only, only in `long_text`, never more than two in a row. Every other C0/C1 control character, U+2028 and U+2029 stay banned.
- **No part of the value on the consent screen.** No preview, no first line.
- **Required reading:** confirmation is enabled only after the dedicated view was opened and the full value displayed there.
- **Headings:** the only new heading is View **§6.6 Why Long Text Has a Dedicated View**. No section is renumbered.
- **Files that change** (only these): `docs/specifications/proof/paso-proof-metadata.md`, `docs/specifications/paso-view.md`, `docs/changelog.md`.
- **Build check** (after every task): `.venv/bin/mkdocs build --strict -q -d /tmp/paso13lt-site-$$` exits 0.

## Review Focus

- **A preview sneaks back in.** Nothing in View may permit showing part of a `long_text` value on the consent screen, including in §2's "scrolling, collapsible sections, or detailed views" paragraph (Task 2).
- **Line feeds leak into other values.** The exception in Metadata §3.3 is scoped to `long_text` only (Task 1).
- **Static rendering.** The `long_text` rules live in the §3 value-type row, which §5.3 already applies through "formatted according to their `value_type` per Section 3" (Task 2).
- **Two `long_text` values via an array wildcard.** The count is after expansion (Task 2).
- **Confirmation inside the dedicated view.** It must not be offered there; the denial action must be (Task 2).

---

### Task 1: Metadata §3.3

**Files:** `docs/specifications/proof/paso-proof-metadata.md` (§3.3 only).

- [ ] **RED.** `grep -cF` for `long_text` and `U+000A LINE FEED`. Expected: `0 0`.
- [ ] After "this prohibits line breaks within them — line wrapping is a rendering decision of the Wallet.", insert: " The only exception is a value of `value_type` `long_text` ([PaSO View] Section 3), which **MAY** contain U+000A LINE FEED, never more than two in a row."
- [ ] **GREEN.** Counts `1 1`. Build check.
- [ ] **Commit:** `git commit -m "metadata: line feeds allowed in long_text values only (#13)" -- docs/specifications/proof/paso-proof-metadata.md`

### Task 2: View §2, §3, §3.1, §6.6

**Files:** `docs/specifications/paso-view.md`.

- [ ] **RED.** `grep -cF` for: `<td><code>long_text</code></td>`, `| \`long_text\``, `### 6.6 Why Long Text Has a Dedicated View`, `more than one \`long_text\` value`, `8,000 for \`long_text\``. Expected: `0 0 0 0 0`.
- [ ] **§2, confirmation paragraph.** After "…including before all content has been displayed.", append: " For a `long_text` value (Section 3), content has been displayed only when the user has opened its dedicated view and the full value has been displayed there."
- [ ] **§2, single-screen paragraph.** After "…before enabling the confirmation action." at the end of the paragraph that begins "The Wallet **SHOULD** display the complete transaction data on a single screen.", append: " A `long_text` value is shown only in its dedicated view (Section 3), never on the consent screen itself."
- [ ] **§2, 10-value paragraph.** Append: " A `transaction_data` entry **MUST NOT** contain more than one `long_text` value, counted in the same way; an entry that does is not compatible and the Wallet **SHALL** exclude it."
- [ ] **§3, new table row** between the `label_only` row and the `url` row:

  ```html
  <tr>
  <td><code>long_text</code></td>
  <td markdown="1">

  The value is a string of plain text that is too long to show on the consent screen, such as the terms of a mandate. It **MAY** contain line feeds as permitted by [PaSO Proof Metadata] Section 3.3. The Wallet **SHALL** render each line feed as a line break and **SHALL NOT** interpret any other formatting.

  On the consent screen, the Wallet **SHALL** show the claim's label together with a Wallet-controlled control that opens a dedicated view, and **SHALL** indicate whether that view has been read. The Wallet **MUST NOT** show any part of the value on the consent screen.

  The Wallet **SHALL** render the dedicated view within its own controls, titled with the claim's label, and **SHALL** show the full value in it. The dedicated view **SHALL** offer a way back to the consent screen and **SHALL NOT** offer the confirmation action; the denial action remains available (Section 2). The Wallet **SHALL NOT** enable the confirmation action until the user has opened the dedicated view and the full value has been displayed there, for example by scrolling to its end. See Section 6.6.

  </td>
  </tr>
  ```
- [ ] **§3.1.** Add the row `` | `long_text` | 2,000 grapheme clusters | `` after `url`, aligned to the table. "560 for plain text and 800 for `url`" becomes "560 for plain text, 800 for `url`, and 8,000 for `long_text`".
- [ ] **§6.6, new, after §6.5:**

  > ### 6.6 Why Long Text Has a Dedicated View
  >
  > Long content on the consent screen would push other transaction data out of view and give room for text that imitates Wallet UI (Section 6.4). A `long_text` value is therefore never shown there. A preview is not permitted either, because a shortened value is an attacker-chosen prefix (Section 6.2). The dedicated view is rendered within the Wallet's own controls and titled with the claim's label, so its content is visibly transaction content. The user must open it before confirming, because displayed content is content the user consents to; information the user need not read belongs in a `url`. Allowing at most one `long_text` value per entry keeps the reading effort bounded.
- [ ] **GREEN.**
  - Counts `1 1 1 1 1`.
  - `rg -n 'long_text' docs/specifications/paso-view.md | wc -l` is at least 8.
  - Build check, and `grep -c '<code>long_text</code>' /tmp/paso13lt-site-*/specifications/paso-view/index.html` is at least 1 (the row renders inside the HTML table).
- [ ] **Commit:** `git commit -m "view: long_text value type shown in a dedicated view that must be read (#13)" -- docs/specifications/paso-view.md`

### Task 3: Changelog

**Files:** `docs/changelog.md`. Insert each item after the last item with the same tag in its section; modify existing items by exact text.

- [ ] **RED.** `grep -c 'long_text' docs/changelog.md`. Expected: `0`.
- [ ] **Modify** the #13 Wallet item: "or contains a control character, U+2028 or U+2029." becomes "or contains a control character, U+2028 or U+2029; only `long_text` may contain line feeds, at most two in a row."
- [ ] **Modify** the #13 Metadata Module item: "…four times its maximum length in code points" is followed by "; a `long_text` value may contain line feeds, at most two in a row" before the link.
- [ ] **Wallet (Breaking):** "Support the new value type `long_text`. Show only its label and a control on the consent screen, show the full text in a dedicated view, and enable confirmation only after that view has been read. Treat an entry with more than one `long_text` value as not compatible ([View §2, §3, §3.1, §6.6](specifications/paso-view.md))."
- [ ] **Relying Party (New):** "Use `long_text` for a displayed value of up to 2,000 grapheme clusters, with line feeds; the user reads it in a dedicated view before confirming ([View §3, §3.1](specifications/paso-view.md))."
- [ ] **Attestation Provider (New):** "Claims metadata may declare `value_type` `long_text` ([View §3](specifications/paso-view.md))."
- [ ] **Rulebook authors (New):** "A rulebook may declare a claim as `long_text`, including in a Static Presentation section ([View §3](specifications/paso-view.md))."
- [ ] **PaSO View (New):** "New value type `long_text` for text of up to 2,000 grapheme clusters, shown in a dedicated view that the user must read before confirming. New §6.6 explains why ([View §2, §3, §3.1, §6.6](specifications/paso-view.md))."
- [ ] **GREEN.** `grep -c 'long_text' docs/changelog.md` is at least 7. Build check.
- [ ] **Commit:** `git commit -m "changelog: long_text value type (#13)" -- docs/changelog.md`