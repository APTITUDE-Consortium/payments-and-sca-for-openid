# PaSO: Conditional Transaction Data Entries — Design

Date: 2026-12-16 · Branch: `draft-3` · Size: small change (Core; one note in Verify; `index.md`; changelog) · Origin: user request (loyalty discount example for the advanced profile)

## Intent

A Relying Party wants to offer a lower price when the user also presents a non-PaSO credential. The example: a loyalty card that gives 15% off, so 42.49 EUR with the card and 49.99 EUR without it. The Wallet must show exactly the price that applies to what the user is about to present, and the proof must bind that price.

Today this cannot be expressed, on `draft-3` or on `main`:

- **Entry selection is per PaSO Credential.** Core §7.4.2 step 2 picks the first compatible entry that targets the credential. A non-PaSO slot such as {`loyalty`, ∅} never changes which entry applies.
- **Listing `loyalty` in `credential_ids` fails.** It puts `loyalty` into the PaSO slot, and the one-PaSO-Credential rule (§7.4.1) rejects `["sca_card", "loyalty"]`. A non-PaSO card also cannot sign the entry.
- **Bundled options fail.** An option set such as `[["sca_card"], ["sca_card_lc", "loyalty"]]` is not transposable (§7.4.1, A.6). Even the transposable four-option version does not help, because both queries match the same card and step 2 picks one entry per credential.

## Goals

- **Conditional entry.** A PaSO-targeted entry can state that it applies only when given non-PaSO credentials are also presented.
- **Display follows selection.** The displayed transaction data follows the user's selection in every slot, not only the PaSO slot.
- **Proof binds the condition.** The condition is part of the hashed entry, so the proof binds both the price and the condition it was offered under.
- **No existing rule changes.** Transposability, the single PaSO slot and first-match all stay. A request without the new parameter is processed exactly as today.
- **Checkable request.** The Wallet can tell from the request alone whether every option has an entry that applies.

## Non-goals

- **Conditions on credential contents.** The condition covers only whether a credential is presented, not, for example, a loyalty tier claim.
- **Negative conditions** ("only without the loyalty card"). Array order and first-match already give the fallback.
- **Checks by the Authorizing Party.** It does not receive other presentations (Verify §2.1), so it cannot check the condition. The Relying Party checks it, and the Relying Party is the party that loses money if it doesn't.
- **Simple profile support.** A request using the parameter is in the advanced profile.
- **Price logic.** The 15% is the Relying Party's business logic. The payload carries the final amount, and the global payment type is unchanged.

## Approaches considered

- **Chosen (A): a `requires` parameter on the `transaction_data` entry.** It lists non-PaSO credential queries that must also be selected for the entry to apply. It adds one concept, keeps every rule, and puts the condition inside the signed hash.
- **Rejected (B): bundled options with entries selected per credential query.** It drops transposability for PaSO requests, needs two queries matching the same card, and the Wallet would have to show "card" and "card + loyalty" as one choice. It is a rewrite of the slot model, and goes against the #12 decision not to change transposability.
- **Rejected (C): both prices in one entry, with the Wallet choosing which to show.** The Wallet would need to understand each type's payload, and the proof would not record which price the user saw.

## Design

### Parameter (Core §7.1)

- **`requires`**: **OPTIONAL**. A non-empty array of credential query identifiers. The entry applies only when the user has also selected a credential for each of them. A Wallet **SHALL** reject a request where it is present but not a non-empty array of strings, or contains duplicates.

### Request rules (Core §7.4.3, new subsection "Conditional Entries")

A request in which any PaSO-targeted entry carries `requires`:

- **SHALL** use `credential_sets`.
- Each identifier in `requires` **SHALL** identify a credential query of the DCQL query. That query **SHALL NOT** be in the PaSO slot, meaning it is not referenced by any PaSO-targeted entry's `credential_ids`. It **SHALL** appear in options of the credential set that contains the PaSO slot.
- **Coverage.** For every alternative of that credential set, and for the PaSO credential query identifier it contains, at least one PaSO-targeted entry **SHALL** target that identifier and have no `requires`, or a `requires` all of whose identifiers are in the alternative.

A Wallet that detects a violation **SHALL** stop processing and inform the user. This is a request-level failure (§7.5).

### Wallet behaviour (Core §7.4.2, §7.4.3)

- **Compatibility does not depend on the selection.** §7.5 is unchanged. Step 2 determines, for each candidate credential, the entries that are compatible with it, in array order, with step 3 handling external-resource failures.
- **Applicable entry.** For the current selection, the applicable entry is the first compatible entry, in array order, whose `requires` are all selected. An entry without `requires` is always satisfied. Without any `requires` in the request, this is exactly today's first-match.
- **Exclusion.** A credential is excluded only when no entry is compatible with it, as today.
- **Display.** Steps 5 and 6 display the applicable entry for the current selection. When the user changes a selection in *any* slot so that a different entry applies, the display **SHALL** update.
- **No applicable entry.** Where compatibility removes the fallback at runtime and the current selection has no applicable entry, the Wallet **SHALL NOT** allow consent with that selection and **SHALL** tell the user. Other selections remain available.
- **Proof.** `transaction_data_hash` (§6.1) is over the applicable entry. Nothing else in §6 changes.

### Relying Party (Core §7.4.3)

- When the matched entry (the one whose hash equals `transaction_data_hash`) carries `requires`, the Relying Party **SHALL** accept the transaction at that entry's terms only if the response contains a valid presentation for each identifier in `requires`.
- What the Relying Party does otherwise (refuse, or start a new request at the regular price) is its own business.

### Simple profile (Core §7.3)

- Add to the conditions that the entry carries no `requires`. A request with `requires` falls to §7.4, so a simple-only Wallet rejects it as an unsupported profile.

### Failure levels (Core §7.5)

- **Request:** add "`requires` that is malformed, refers to a query outside the rules of §7.4.3, or leaves an alternative without an applicable entry".
- **Entry:** unchanged. "No applicable entry for the current selection" is not a failure of an entry. It is handled by the rule above.

### Verify

- **§2.2 or §3: informative note.** `requires` is part of the matched entry and therefore covered by its hash. The Authorizing Party does not check that the required credentials were presented: it does not receive them (§2.1), and that check belongs to the Relying Party (Core §7.4.3).
- **No change to the procedure.** Step 2 still matches on `credential_ids` and the hash.

### Example (Core Annex A.8, new: "Advanced Profile — Conditional Transaction Data")

- The full Request Object payload: `client_id`, `response_mode` `direct_post.jwt`, `nonce`, and a DCQL query with `sca_card` and an optional `loyalty`.
- Options `[["sca_card", "loyalty"], ["sca_card"]]`.
- Two decoded entries:
  - entry 0: `requires: ["loyalty"]`, 42.49 EUR;
  - entry 1: 49.99 EUR.
- Walkthrough:
  - slots _S₁_ = {`sca_card`} (PaSO slot), _S₂_ = {`loyalty`, ∅};
  - default selection shows 42.49 EUR;
  - deselecting the loyalty card shows 49.99 EUR;
  - which entry is hashed in each case, and what `vp_token` contains;
  - the Relying Party's check.

### `index.md`

- Line 138 (advanced profile bullet): add one clause saying an entry can be conditional on presenting another credential, for example a loyalty discount.

## Changes

1. **`paso-core.md`**: §7.1 (`requires`), §7.3 (condition), §7.4.2 (steps 2, 5, 6 phrased via the applicable entry), §7.4.3 (new), §7.5 (request failures), Annex A.8 (new).
2. **`paso-proof-verify.md`**: informative note on `requires`.
3. **`docs/index.md`**: line 138.
4. **`docs/changelog.md`**:
   - **New** for Relying Party: conditional entries with `requires`, plus the check that the required presentations are in the response.
   - **Breaking** for Wallets implementing the advanced profile: process `requires`, the coverage check, and display following all slots.
   - **Clarified** for Authorizing Party: `requires` is not checked by it.
   - Matching items per document.

## Calls made (correct if wrong)

- **Name `requires`.** It is short and reads as a condition. Alternatives would be `requires_credential_ids` or `condition_credential_ids`.
- **Identifiers must be in the same credential set as the PaSO slot.** That is where the user's choice actually happens. A query in another required set, or with no `credential_sets` at all, is always presented, so the condition would be meaningless.
- **Coverage is a request-level check.** It can be tested on the request alone and catches Relying Party mistakes before the user sees anything.
- **Runtime "no applicable entry" blocks only that selection,** not the whole credential. Excluding the card would hide a price that is valid for another selection.
- **Breaking for advanced-profile Wallets.** A Wallet that ignores `requires` would show the discounted price without the loyalty card.

## Open points

- None.