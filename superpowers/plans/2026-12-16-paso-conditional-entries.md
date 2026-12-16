# Conditional Transaction Data Entries — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A PaSO-targeted `transaction_data` entry can carry `requires`, a list of non-PaSO credential queries that must also be selected for the entry to apply. Annex A.8 shows a loyalty discount: 42.49 EUR with the loyalty card, 49.99 EUR without it.

**Architecture:** Documentation only. One commit per task:
1. Core normative text.
2. Core Annex A.8, Verify note, Introduction.
3. Changelog and final sweep.

**Tech Stack:** Markdown, MkDocs Material.

**Spec:** `superpowers/specs/2026-12-16-paso-conditional-entries-design.md`

## Global Constraints

- Parameter name: `requires`. New subsection: `#### 7.4.3 Conditional Entries`. New annex: `### A.8 Advanced Profile — Conditional Transaction Data`. No existing section is renumbered.
- Only these files change: `docs/specifications/paso-core.md`, `docs/specifications/proof/paso-proof-verify.md`, `docs/index.md`, `docs/changelog.md`.
- A request without `requires` is processed exactly as today. Existing rules (transposability, single PaSO slot, §7.5 compatibility) are not reworded except where a task says so.
- After every task, `.venv/bin/mkdocs build --strict -d /tmp/paso-site` exits 0.
- Count occurrences with `grep -oF … | wc -l`, not `grep -c`, which counts lines.

## Review Focus

- **Requests without `requires`.** The reworded §7.4.2 step 2 and step 6 must reduce to today's first-match when no entry carries `requires`. Task 1: the reviewer reads both steps with `requires` absent.
- **Runtime gap.** Compatible entries may exist while none has its `requires` satisfied. The card is not excluded; only that selection is blocked. Task 1 puts this in step 2 and §7.4.3, and the RED/GREEN step checks the phrase.
- **Simple-only Wallets.** An entry with `requires` must fall out of the simple profile (§7.3), or a simple-only Wallet would show the discount without the loyalty card. Task 1.
- **A.8 consistency.** The two entries are identical except for `requires` and `amount`, and 42.49 = 49.99 × 0.85 rounded to cents. The options are transposable and satisfy the coverage rule. Task 2 parses and compares the entries.
- **Stale cross-references.** "Section 7.4.2 step 2" is cited by §7.4.1 and A.7, and must still be correct after the step 2 rewording. "the first-match selection rule" must not now contradict §7.4.3. Task 3 sweeps.

---

### Task 1: Core normative text (§7.1, §7.3, §7.4.2, §7.4.3, §7.5)

**Files:** Modify `docs/specifications/paso-core.md`.

**Interfaces:** Produces `requires` (§7.1), "applies" and "conditional" (§7.4.3), and the RP check (§7.4.3). Task 2 cites them as "[PaSO Core] Section 7.4.3", and Task 3 as `[Core §7.1, §7.3, §7.4.2, §7.4.3, §7.5](specifications/paso-core.md)`.

- [ ] **RED**
  - Run: `f=docs/specifications/paso-core.md; for p in '**`requires`**' '7.4.3 Conditional Entries' 'SHALL NOT** carry `requires`' 'none has its `requires` satisfied'; do grep -oF "$p" $f | wc -l; done`
  - Expected: `0 0 0 0`.
- [ ] **§7.1.** After the `payload` bullet, add:

  > - **`requires`**: **OPTIONAL**. A non-empty array of credential query identifiers. The entry applies only when the user has also selected a credential for each of them (Section 7.4.3). A Wallet **SHALL** reject a request in which `requires` is present but is not a non-empty array of distinct strings.

- [ ] **§7.3, second paragraph.** Change "that credential query **SHALL NOT** set `multiple` to `true` ([OID4VP] Section 6.1)." to "that credential query **SHALL NOT** set `multiple` to `true` ([OID4VP] Section 6.1), and the entry **SHALL NOT** carry `requires` (Section 7.1)."
- [ ] **§7.4.2, first paragraph.** Change "After resolution, exactly one `transaction_data` entry **SHALL** apply to that credential." to "After resolution, exactly one `transaction_data` entry **SHALL** apply to that credential under the user's current selection (Section 7.4.3)."
- [ ] **§7.4.2 step 2.** Replace with:

  > 2. For each candidate credential, the Wallet **SHALL** select the first PaSO-targeted `transaction_data` entry (in array order) that targets that credential via `credential_ids`, whose `requires`, if present, is satisfied by the user's current selection (Section 7.4.3), and that is compatible with it per Section 7.5, evaluating the conditions of Section 7.5 in order. If no entry that targets the credential is compatible with it, the credential **SHALL** be excluded. If compatible entries exist but none has its `requires` satisfied, the credential is not excluded, and Section 7.4.3 applies.

- [ ] **§7.4.2 step 6.** Replace with:

  > 6. If the user selects a different credential, or changes the selection in another slot, the Wallet **SHALL** display the `transaction_data` entry that step 2 selects for the new selection. When that entry differs from the one displayed, the displayed content **SHALL** update accordingly.

- [ ] **§7.4.3 (new),** inserted after §7.4.2's last paragraph (the one ending "(Annex A.7).") and before `### 7.5`:

  > #### 7.4.3 Conditional Entries
  >
  > A PaSO-targeted `transaction_data` entry that carries `requires` (Section 7.1) is **conditional**. It applies only when the user has also selected a credential for each credential query identifier in `requires`. A Relying Party can thereby make the transaction data, such as the amount, depend on whether the user presents another credential (Annex A.8).
  >
  > When any PaSO-targeted entry is conditional, the presentation request **SHALL** meet the following conditions:
  >
  > - The DCQL query uses `credential_sets`.
  > - Each identifier in `requires` identifies a credential query of the DCQL query that is not in the PaSO slot (Section 7.4.1) and that appears in options of the credential set containing the PaSO slot.
  > - Every alternative of that credential set is covered. For the PaSO credential query identifier it contains, at least one PaSO-targeted entry targets that identifier and either carries no `requires` or carries a `requires` whose identifiers are all in the alternative.
  >
  > If a Wallet detects that a presentation request does not meet these conditions, it **SHALL** stop processing and inform the user.
  >
  > The `requires` of an entry is satisfied when the user's current selection includes a credential for each of its identifiers. An entry without `requires` is always satisfied. Without conditional entries, Section 7.4.2 step 2 selects the same entry as it would without this section. When the user changes the selection in any slot so that a different entry applies, the Wallet **SHALL** update the displayed transaction data (Section 7.4.2 step 6).
  >
  > Compatibility (Section 7.5) does not depend on the selection. Where entries compatible with the selected PaSO Credential exist but none has its `requires` satisfied under the current selection, the Wallet **SHALL NOT** allow the user to consent with that selection and **SHALL** inform the user. The other selections remain available.
  >
  > The `transaction_data_hash` (Section 6.1) is computed over the entry that applies under the selection the user consents to. The hash covers `requires`, so the holder binding proof binds the condition together with the transaction data.
  >
  > When the matched entry ([PaSO Proof Verify] Section 2.2) is conditional, the Relying Party **SHALL** accept the transaction on the terms of that entry only if the Authorization Response contains a valid presentation for each credential query identifier in `requires`. The Authorizing Party does not receive those presentations ([PaSO Proof Verify] Section 2.1) and does not check the condition.

- [ ] **§7.5, the "Request." bullet.** Change "alternatives that are not transposable or do not form a single PaSO slot (Section 7.4.1), and duplicate member names (above)." to "alternatives that are not transposable or do not form a single PaSO slot (Section 7.4.1), a malformed `requires` (Section 7.1) or one that breaks the conditions of Section 7.4.3, and duplicate member names (above)."
- [ ] **GREEN**
  - Run the RED command again. Expected: each count ≥ 1.
  - Run: `rg -n '^#### 7\.4\.3|^### 7\.5' docs/specifications/paso-core.md`. Expected: 7.4.3 on an earlier line than 7.5.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "core: conditional transaction data entries (requires)" -- docs/specifications/paso-core.md`

### Task 2: Core Annex A.8, Verify note, Introduction

**Files:** Modify `docs/specifications/paso-core.md`, `docs/specifications/proof/paso-proof-verify.md`, `docs/index.md`.

**Interfaces:** Consumes §7.1 `requires` and §7.4.3 (Task 1).

- [ ] **RED**
  - Run: `grep -oF '### A.8' docs/specifications/paso-core.md | wc -l; grep -oF 'requires' docs/specifications/proof/paso-proof-verify.md | wc -l; grep -oF 'loyalty' docs/index.md | wc -l`
  - Expected: `0 0 0`.
- [ ] **Core A.8,** appended at the end of the file, after A.7's last paragraph. Content, in this order:
  1. Heading `### A.8 Advanced Profile — Conditional Transaction Data`.
  2. Intro paragraph: a shop gives 15% off to holders of its loyalty card; it requests a card PaSO Credential and optionally the loyalty card, which is not a PaSO Credential, and makes the discounted amount conditional on the loyalty card (Section 7.4.3).
  3. `**Request Object payload**` (the `transaction_data` entries are base64url-encoded in the actual request), as a `json` block. Use the exact payload from the design conversation: `iss` and `client_id` `x509_san_dns:shop.example.com`, `aud` `https://self-issued.me/v2`, `response_type` `vp_token`, `response_mode` `direct_post.jwt`, `response_uri` `https://shop.example.com/oid4vp/response`, `nonce` `bUtJdjJESWdmTWNjb011YQ`, `state` `c3RhdGUtNDJhYmM`.
     - `dcql_query` has the credential `sca_card` (`dc+sd-jwt`, `vct_values` `["https://bank.example/sca/card"]`) and the credential `loyalty` (`dc+sd-jwt`, `vct_values` `["https://shop.example.com/loyalty"]`, claims `[{ "path": ["member_number"] }]`).
     - `credential_sets` is `[{ "options": [["sca_card", "loyalty"], ["sca_card"]] }]`.
     - `transaction_data` is `["<base64url of entry 0>", "<base64url of entry 1>"]`.
  4. `Decoded `transaction_data` entries:` as a `json` block. Both entries have `type` `urn:paso:sca:global:payment:1`, `credential_ids` `["sca_card"]`, `transaction_id` `ab9c4d5e-6f78-9012-3456-789abcdef012`, and payee `{ "name": "Shop Inc.", "id": "DE98ZZZ09999999999" }`. Entry 0 adds `"requires": ["loyalty"]` after `credential_ids` and has `amount` `"42.49 EUR"`. Entry 1 has `amount` `"49.99 EUR"`.
  5. Walkthrough paragraph and bullets:
     - The alternatives decompose into _S₁_ = {`sca_card`}, the PaSO slot, and _S₂_ = {`loyalty`, ∅}. Every alternative is covered: entry 0 for the first and entry 1 for the second.
     - The Wallet preselects the first alternative, so entry 0 applies and the Wallet displays 42.49 EUR. If the user deselects the loyalty card, entry 0's `requires` is no longer satisfied, entry 1 applies, and the display changes to 49.99 EUR.
     - With the loyalty card, `vp_token` contains `sca_card` and `loyalty`, and `transaction_data_hash` is computed over entry 0. Without it, `vp_token` contains only `sca_card`, and the hash is over entry 1.
     - Closing sentence: the Relying Party accepts 42.49 EUR only if the response contains a valid `loyalty` presentation (Section 7.4.3). The Authorizing Party sees `requires` in the matched entry but does not check it.
- [ ] **Verify §2.2, the `transaction_data` bullet.** Append: " Where the entry carries `requires` ([PaSO Core] Section 7.4.3), the presentations it names are not forwarded (Section 2.1); the Authorizing Party does not check that they were presented."
- [ ] **index.md l.138.** After "A consistency property ensures these choices are genuinely independent rather than artificially coupled." append " An entry can also apply only when the user presents another credential alongside, for example a lower price with a loyalty card."
- [ ] **GREEN**
  - Run the RED command again. Expected: `1`, ≥ `1`, `1`.
  - Run: `python3 -I -c 'import re,json; s=open("docs/specifications/paso-core.md").read().split("### A.8 ",1)[1]; b=[json.loads(x) for x in re.findall(r"```json\n(.*?)\n```",s,re.S)]; r,e=b; assert r["dcql_query"]["credential_sets"][0]["options"]==[["sca_card","loyalty"],["sca_card"]]; assert e[0]["requires"]==["loyalty"] and "requires" not in e[1]; a={k:v for k,v in e[0].items() if k!="requires"}; a["payload"]=dict(a["payload"],amount=None); c=dict(e[1]); c["payload"]=dict(c["payload"],amount=None); assert a==c; assert e[0]["payload"]["amount"]=="42.49 EUR" and e[1]["payload"]["amount"]=="49.99 EUR" and round(49.99*0.85,2)==42.49; print("A.8 ok")'`. Expected: `A.8 ok`.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "core, verify, intro: conditional entries example and notes" -- docs/specifications/paso-core.md docs/specifications/proof/paso-proof-verify.md docs/index.md`

### Task 3: Changelog and final sweep

**Files:** Modify `docs/changelog.md`.

- [ ] **RED**
  - Run: `grep -oF 'requires`' docs/changelog.md | wc -l`. Expected: `0`.
- [ ] **What to change.** In the draft-3 section, add in the existing style, placing each item at the end of its tag group (Breaking, then New, then Clarified):
  - **Wallet — Breaking:** If you implement the advanced profile, process conditional entries. An entry with `requires` applies only when the user has also selected the listed credentials, and the display follows the selection in every slot. Reject a request whose `requires` is malformed or breaks the rules of §7.4.3, including an alternative without an entry that applies. Do not allow consent with a selection that no compatible entry applies to ([Core §7.1, §7.3, §7.4.2, §7.4.3, §7.5](specifications/paso-core.md)).
  - **Relying Party — New:** Make transaction data depend on another credential, such as a loyalty discount, with `requires`. Where the matched entry carries `requires`, accept its terms only if the response contains those presentations ([Core §7.4.3, A.8](specifications/paso-core.md)).
  - **Authorizing Party — Clarified:** `requires` is part of the matched entry and covered by its hash. You do not receive or check the presentations it names ([Verify §2.2](specifications/proof/paso-proof-verify.md), [Core §7.4.3](specifications/paso-core.md)).
- [ ] **Changes by document.**
  - PaSO Core — Breaking: conditional entries. The new `requires` parameter, §7.4.3 with its request conditions, entry selection under the current selection, blocking a selection that no entry applies to, and the Relying Party's check. Simple-profile requests carry no `requires`. Annex A.8 shows a loyalty discount ([Core §7.1, §7.3, §7.4.2, §7.4.3, §7.5, A.8](specifications/paso-core.md)).
  - Verify Module — Clarified: the Authorizing Party does not check `requires` ([Verify §2.2](specifications/proof/paso-proof-verify.md)).
  - Introduction — Clarified: the advanced profile bullet mentions conditional entries ([Introduction](index.md)).
- [ ] **Final sweep**
  - Run: `rg -n 'first-match|7\.4\.2 step 2|7\.4\.3' docs`. Expected: every hit is consistent with the Task 1 wording. In particular, §7.4.1 "first-match selection rule from Section 7.4.2 step 2" and A.7 still hold. Fix any hit that describes selection as depending on the credential alone.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "changelog: conditional transaction data entries" -- docs/changelog.md`