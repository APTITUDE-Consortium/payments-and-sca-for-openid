# PaSO: Comparison with TS12 — Design

Date: 2026-12-16 · Size: small change (one new page, two small edits)

## Intent

The European Commission has published TS12, "Specification of Strong Customer Authentication (SCA) Implementation with the Wallet". PaSO addresses the same problem, and the PaSO documentation never names TS12. A reader who knows TS12 cannot tell how the two relate. The new page shows that PaSO is built on the foundation and ideas of TS12, advances them and makes them more specific. **Readers (user): non-technical people first, then technical readers, including the authors of TS12.**

Reading of the purpose (my call, not contradicted by the user): the page positions PaSO in the EUDI discussion as the constructive next step after TS12, not as a rival.

## Goals

- A new informative page that compares the current PaSO draft with TS12 *(user)*.
- It illustrates how PaSO builds on TS12's foundation and ideas, advances them and makes them more specific *(user)*.
- It contains a list of valid questions to the authors of TS12 that PaSO answers *(user)*.
- It starts with a high-level view that non-technical readers can follow, and goes into detail later *(user)*.
- It names openly the points where PaSO does the opposite of TS12, and says why *(user's decision)*.

## Non-goals

- **Changes to the normative PaSO documents.** The page only describes them.
- **A compatibility or migration profile** between TS12 and PaSO. The page states that the two are not wire-compatible; it does not bridge them.
- **A review of TS12 as a whole.** Only the parts PaSO also covers are compared.

## Anti-goals

- **A page that reads as an attack on TS12.** TS12 is the baseline; the tone stays respectful.
- **A claim that cannot be checked.** Every statement about TS12 cites a TS12 section, and every statement about PaSO links to the PaSO section that governs it.
- **Glossing over incompatibility.** A TS12-literate reader will find the opposites anyway.

## Approaches considered

- **Chosen: name the opposites openly** (user's pick). A dedicated section "Where PaSO deliberately departs, and why". It keeps the page credible and supplies the strongest questions.
- **Rejected: fold the opposites into the "advancing" story.** Smoother to read, but it invites the charge of hiding that the two are not compatible.
- **Rejected: a section inside the Introduction.** The Introduction is already long, and a comparison pinned to a TS12 version ages differently from a conceptual introduction.

## The page

`docs/ts12-comparison.md`, title "PaSO and TS12", at the top level beside Introduction and Changelog. Structure, as approved:

1. **Status line.** Informative; compares PaSO draft-3 with TS12 v1.0.1 (2026-01-30), with a link to TS12.
2. **In brief.** One screen in plain language: what TS12 established, what PaSO adds. A small table of everyday questions (for example "Who checks the proof?", "What if there is a dispute?"). No field names.
3. **Shared foundation.** What PaSO takes over from TS12.
4. **Where PaSO goes further**, by theme: request integrity, metadata as evidence, display, proof contents, verification by the bank, logging, risk signals, extensibility and versioning, credential formats. Each theme: what TS12 says, what PaSO says, why it matters.
5. **Where PaSO deliberately departs, and why.** At least: per-transaction reporting of authentication methods (`amr`), unsigned requests, type identifiers and the metadata channel, and how transaction types are defined. States plainly that the two are not wire-compatible.
   - **How transaction types are defined** *(framing set by the user)*: TS12 builds four types into every wallet as data schemas. PaSO takes two routes instead. Ad-hoc metadata covers use cases such as login, risky actions and general mandates, and does so better, because the bank can shape the consent screen for the individual transaction, for example its security hint. Complete rulebooks cover statically defined use cases and go beyond a static data schema; Basic Payments is the example. The page does not describe PaSO's catalogue as smaller.
6. **Questions to the authors of TS12.** Each question names the TS12 section that raises it and gives PaSO's answer with a link.
7. **Section-by-section mapping table** for implementers: TS12 section → PaSO document and section.

## Other edits

- **Introduction, the note in "The gap OpenID4VP leaves open".** It alludes to TS12 without naming it and calls PaSO "an alternative" to be used "in its place". Reworded to name TS12, to match the framing of the new page, and to link to it.
- **Changelog.** One line for the new page under draft-3.

## Calls made (correct if wrong)

- **File name and place:** `docs/ts12-comparison.md`, top level. The navigation is generated from the directory structure, so no `mkdocs.yml` change is needed.
- **Versions are pinned** in the status line. TS12 v1.0.1 is what the Commission's `main` branch holds on 2026-12-16.
- **Links** follow the changelog convention: relative Markdown links to the module pages with the section number in the link text (for example "Core §6.1"), no anchors. TS12 sections are cited by number ("TS12 §3.6") with one link to the document in the status line.
- **Opposites appear twice on purpose:** explained in section 5, and turned into questions in section 6.
- **The in-brief section uses no identifiers or field names.** Technical terms start with the shared foundation.
- **Tone:** "TS12 says / PaSO says / why it matters". No adjectives about TS12.

## Left to the builder

- The exact list of themes, departures and questions, as the sources support them. Every item must be traceable to a TS12 section and a PaSO section.
- The wording of the reworded Introduction note.
- Whether a diagram helps the in-brief section. Mermaid is available.

## Verification

- `mkdocs build` succeeds and the page appears in the navigation.
- Every relative link on the page resolves.
- Every TS12 statement was checked against TS12 v1.0.1, and every PaSO statement against the current documents.
