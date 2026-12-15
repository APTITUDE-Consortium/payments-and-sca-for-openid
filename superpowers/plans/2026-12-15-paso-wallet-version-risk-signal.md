# Wallet Version as a Device Basics Member — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `wallet_instance_version` leaves the holder binding proof. The Wallet version becomes the required member `wallet_version` of `urn:paso:risk:global:device_basics:1`, and the Wallet records it in its log for replay.

**Architecture:** Documentation-only. One commit per task: Registry, then Core with Log and the Introduction, then the changelog.

**Tech Stack:** Markdown, MkDocs Material.

**Spec:** `superpowers/specs/2026-12-15-paso-wallet-version-risk-signal-design.md`

## Global Constraints

- Member name: `wallet_version`. Type URN stays `urn:paso:risk:global:device_basics:1`. No section is renumbered.
- After the plan, `wallet_instance_version` appears only in `docs/changelog.md`, where it names the removed claim.
- Only these files change: `docs/specifications/proof/paso-proof-risk-signal-registry.md`, `docs/specifications/paso-core.md`, `docs/specifications/proof/paso-proof-log.md`, `docs/index.md`, `docs/changelog.md`.
- After every task, `.venv/bin/mkdocs build --strict -d /tmp/paso-site` exits 0.
- Count occurrences with `grep -oF … | wc -l`, not `grep -c` (which counts lines).

## Review Focus

- **Broken example JSON.** Removing the `wallet_instance_version` line from Core A.2 must leave valid JSON (no trailing comma problem). Task 2 parses the A.2 block.
- **Unchanged integrity values.** The Core A.2 and A.3 `risk_signals_integrity` values must still match their containers. Task 2 re-checks them.
- **Replay without Device Basics.** Log §3 records the version for every transaction, so replay works even where no profile requires Device Basics. Task 2.
- **Device-fact status rule.** `wallet_version` is a property of the Wallet, not the platform. The §2 device-fact definition must cover it, and the "as provided by the platform" sentence must not claim the platform reports it. Task 1.
- **Stale mentions.** Prose that still says the proof carries the Wallet version. Task 3 sweeps `docs/`.

---

### Task 1: Risk Signal Registry §2 and §2.5

**Files:** Modify `docs/specifications/proof/paso-proof-risk-signal-registry.md`.

**Interfaces:** Produces the member `wallet_version` of Device Basics, which Tasks 2 and 3 cite as "[PaSO Risk Signal Registry] Section 2.5".

- [ ] **RED**
  - Run: `f=docs/specifications/proof/paso-proof-risk-signal-registry.md; for p in 'wallet_version' 'or of the Wallet application' "narrow down the user's device"; do grep -oF "$p" $f | wc -l; done`
  - Expected: `0 0 0`.
- [ ] **§2 intro, device-fact bullet.** "report a property of the device platform." becomes "report a property of the device platform or of the Wallet application."
- [ ] **§2.5 table.** Add as the last row: `` | `wallet_version` | yes | Version of the Wallet application that produces the presentation, as the Wallet application declares it (e.g., `4.1.2`). | ``. Keep the column alignment.
- [ ] **§2.5, the paragraph after the table.** "The Wallet **SHALL** report each value as provided by the platform" becomes "The Wallet **SHALL** report `manufacturer`, `model`, `os_name` and `os_version` as provided by the platform". The rest of the paragraph is unchanged.
- [ ] **§2.5, new last paragraph:**

  > Together, these members narrow down the user's device and Wallet installation, and `wallet_version` lets the issuer detect a change of version, such as a downgrade, for the same App Vendor ID (Section 2.6). An ecosystem that includes this signal type for a transaction data type used in a third-party flow ([PaSO Core] Section 3) **SHOULD** require encryption of the risk signals per [PaSO Risk Signals] Section 7, so that a Relying Party forwarding the proof package cannot use the values to track the user.

- [ ] **GREEN**
  - Run the RED command again. Expected: each count ≥ 1.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "registry: wallet_version in device basics (#27)" -- docs/specifications/proof/paso-proof-risk-signal-registry.md`

### Task 2: Core, Log, Introduction

**Files:** Modify `docs/specifications/paso-core.md`, `docs/specifications/proof/paso-proof-log.md`, `docs/index.md`.

**Interfaces:** Consumes Registry §2.5 `wallet_version` (Task 1).

- [ ] **RED**
  - Run: `grep -oF 'wallet_instance_version' docs/specifications/paso-core.md docs/specifications/proof/paso-proof-log.md | wc -l; grep -oF "and the wallet's version" docs/index.md | wc -l; grep -oF 'The version' docs/specifications/proof/paso-proof-log.md | wc -l`
  - Expected: `5 1 0`.
- [ ] **Core §6.1 and §6.3.** Delete the `wallet_instance_version` row from both tables.
- [ ] **Core A.2 and A.3.** Delete the `wallet_instance_version` line from the KB-JWT payload and from the namespace. Each removed line ends with a comma and is followed by `risk_signals_integrity`, so no other comma changes.
- [ ] **Log §3.** After item 4, add:

  > 5. **The version** of the Wallet application that produced the presentation. Where a risk signal profile requires Device Basics, this is the value reported in its `wallet_version` member ([PaSO Risk Signal Registry] Section 2.5).

  If Log has no `[PaSO Risk Signal Registry]` reference, add the row `| [PaSO Risk Signal Registry] | [PaSO Proof: Risk Signal Registry](paso-proof-risk-signal-registry.md) |` to §6.
- [ ] **Log §5.** "the Wallet version identified by `wallet_instance_version`" becomes "the Wallet version recorded for the transaction (Section 3)".
- [ ] **index.md l.107.** "- the locale that was actually shown to the user, and the wallet's version." becomes "- the locale that was actually shown to the user."
- [ ] **GREEN**
  - Run the RED command again. Expected: `0 0 1`.
  - Run: `python3 -I -c 'import re,json,hashlib,base64; s=open("docs/specifications/paso-core.md").read().split("### A.2 ",1)[1].split("### A.3",1)[0]; b=re.findall(r"```json\n(.*?)\n```",s,re.S); [json.loads(x) for x in b]; print("A.2 JSON ok", len(b))'`. Expected: `A.2 JSON ok 2`.
  - Recompute both Core integrity values over their containers with the #16 check command (`python3 -I -c 'import sys,hashlib,base64; s=sys.argv[1]; print("sha256-"+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())' '<container>'`). Expected: they still equal `sha256-sPbLRQD9oJm6FKhiqemPry6b8xl6u1hL77P7EzQBfsI=` (A.2) and `sha256-x2zKEDun5ldiJyMXeevj346Ou2xqsBRAPolaM3dACLo=` (A.3).
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "core, log, intro: wallet version leaves the proof (#27)" -- docs/specifications/paso-core.md docs/specifications/proof/paso-proof-log.md docs/index.md`

### Task 3: Changelog and final sweep

**Files:** Modify `docs/changelog.md`.

- [ ] **RED**
  - Run: `grep -oF 'wallet_version' docs/changelog.md | wc -l`. Expected: `0`.
- [ ] **What to change.** Add, in the existing style, at the end of each role's Breaking items:
  - **Wallet — Breaking:** Stop sending `wallet_instance_version`. Report your version in the new required `wallet_version` member of Device Basics, and record it in the log with each transaction ([Core §6.1](specifications/paso-core.md), [Registry §2.5](specifications/proof/paso-proof-risk-signal-registry.md), [Log §3](specifications/proof/paso-proof-log.md)).
  - **Authorizing Party — Breaking:** The Wallet version is no longer in the holder binding proof. Read it from `wallet_version` in Device Basics, where a risk signal profile requires that signal ([Core §6.1](specifications/paso-core.md), [Registry §2.5](specifications/proof/paso-proof-risk-signal-registry.md)).
- [ ] **Changes by document.**
  - PaSO Core — Breaking: `wallet_instance_version` is removed from the SCA response claims; the Relying Party no longer receives the Wallet version ([Core §6.1, §6.3](specifications/paso-core.md)).
  - Risk Signal Registry — Breaking, as the first item: Device Basics gains the required member `wallet_version`; the type keeps `urn:paso:risk:global:device_basics:1`. Device-fact signals may report a property of the Wallet application, and an ecosystem using Device Basics in a third-party flow should require encryption ([Registry §2, §2.5](specifications/proof/paso-proof-risk-signal-registry.md)).
  - Log Module — Breaking: the Wallet stores its version with each transaction ([Log §3](specifications/proof/paso-proof-log.md)).
  - Log Module, the existing **New** item (l.156): "the Wallet version recorded in `wallet_instance_version`" becomes "the Wallet version recorded in the log".
  - Introduction — Clarified: the holder binding proof no longer lists the Wallet version ([Introduction §4.1](index.md)).
- [ ] **Final sweep**
  - Run: `rg -n 'wallet_instance_version' docs -g '!changelog.md'`. Expected: no output.
  - Run: `rg -n "wallet's version|recorded in .wallet_instance_version" docs`. Expected: no output.
  - Run: `.venv/bin/mkdocs build --strict -d /tmp/paso-site`. Expected: exit 0.
- [ ] **Commit:** `git commit -m "changelog: wallet version as device basics member (#27)" -- docs/changelog.md`