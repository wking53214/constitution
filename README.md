# constitution

The Constitution of ≡TACK, Version 4.0, status "Developed Candidate". This repository holds that document, one proposed revision of it (Version 4.1, not ratified), and no code.

- Document: [`CONSTITUTION_v4.0.md`](CONSTITUTION_v4.0.md), a text charter (about 37 KB). Its own header calls it a "Foundational Internal Governance Instrument".
- Naming: the document's own header and closing lines say "≡TACK / STACK" and "STACK GOVERNS AI" (STACK appears 5 times on 4 lines in each of v4.0 and v4.1, ≡TACK 29 times); this README uses ≡TACK throughout. They name the same stack; the text was not changed.
- Last checked 2026-11-15 at commit `c1069b6`; the file list, commit count and amendment-process status were re-checked 2026-12-09 at `0249565`, and the additions below date from 2026-12-04. Owner: William N. King. License: Apache-2.0 (`LICENSE`).
- Proposed revision: [`CONSTITUTION_v4.1.md`](CONSTITUTION_v4.1.md), status "Proposed Candidate, not ratified" (added 2026-12-04). It is v4.0 with one section added, Article VIII Section 5, which covers combining authorities that are each insufficient for an action. It answers the "coalition authority manufacture" finding of a RACE red-team review (2026-10-05). v4.0 is left unchanged because Article XV forbids hidden and unilateral amendment and no amendment process is written down here. Adopting v4.1 is the owner's decision.
- Proposed amendment process: [`AMENDMENT_PROCESS_PROPOSAL.md`](AMENDMENT_PROCESS_PROPOSAL.md), a proposal, not adopted (added 2026-12-04). It drafts the amendment process Article XV defers to, leaves eight questions only the owner can answer as marked OWNER DECISION items with options, and walks v4.1 through the process step by step.
- Owner decisions: [`OWNER_DECISIONS.md`](OWNER_DECISIONS.md), the owner's choices on OD-1 to OD-8 and conflict C2 (2026-12-04). They do not adopt the process or ratify any text.

## Role Within ≡TACK

- **What it is.** The written statement of the rules ≡TACK is meant to be held to: authority must originate legitimately, stay bounded and revocable, and capability does not create authority. It also says enforcement does not create the authority being enforced.
- **What it owns.** The wording of those principles and of the articles below. It is the one place the principles are written down.
- **What the document claims for itself.** Article I declares it the highest internal governing instrument of ≡TACK within its lawful domain, and says the governance instruments and implementations under it are to conform to it. That is a statement in the text. This repository holds no record that the document was adopted, and nothing here checks conformance (INSPECTED 2026-11-18: the repository was then one file in one commit; on 2026-12-09 it holds 7 files in 21 commits).
- **What it does not own.** Any code, test, enforcement or evidence. Nothing in this repository checks that another repository follows it. It does not claim supremacy over external law (its own Article I and V set that limit).
- **Depends on / depended on by.** It imports nothing. CCC cites it as the source of Constitution v4.0 for rule CCC-HISTORY-003 (`CCC/README.md`, `CCC/decisions/DEC-0002_v1.md`, `CCC/IMPLEMENTATION.md`); no repository checks it by machine (checked 2026-12-01 across the 46 public repositories). The CNS repository is the one that holds machine-checked contracts; this document is not one of them.
- **Verified versus declared.** Everything here is declared. No claim in this document has been verified by running anything.
- **Status.** A candidate. Its own status line says "Developed Candidate". Article XV says an amendment needs a formally established amendment process and, with a narrow exception, that no single actor may amend the text alone. It also says a change in practice, interpretation or implementation cannot quietly amend the text. No amendment process is adopted or written down as adopted in this repository (INSPECTED 2026-11-18, re-checked 2026-12-09). The repository now also holds a proposed process (`AMENDMENT_PROCESS_PROPOSAL.md`) and the owner's decisions on it (`OWNER_DECISIONS.md`), both added 2026-12-04, which adopt nothing. Whether one exists elsewhere is UNKNOWN.

## What is in the document

62 numbered articles (counted 2026-11-15), in this order of subject:

- Domain, internal supremacy and its limits, and where authority comes from: Articles I to III.
- Separation of principles, governance and implementation, and the limit of external law: Articles IV and V.
- Truth, evidence, delegation and separation of governance functions, due process: Articles VI to X.
- AI authority, governance infrastructure, security, emergencies: Articles XI to XIV.
- Amendment, anti-capture, no self-escape, reversibility, continuity, dissolution, interpretation, review, minimality: Articles XV to XXV.
- Rules for AI systems about themselves (self-model, self-modification, goals, self-preservation, replication, deception, instrumental power, consciousness claims, internal state, recursion, collective action, influence): Articles XXVI to XXXVIII.
- Later articles on resource control, locks, unknown and future capability, conflicting authority, authority by persistence, escalation or jurisdictional escape, no benevolent exception, interoperability, exit, graceful degradation and final invariants: Articles XXXIX to LXII.

Read the document itself for exact wording. This README summarizes subjects only. It quotes two labels from the document's header (the status and the classification) and nothing from the articles. Besides the 62 articles, the document has a preamble and a closing section, which are not summarized here.

## What this is not

- It is not software, and it is not a verifier. Having a constitution does not mean any system complies with it.
- It is not legal advice or a legally binding instrument by itself.
- Article IV keeps the principles separate from governance and from implementation. A mechanism that enforces a rule does not become constitutional because of that.

## Files and integrity

Files at this commit (hashes computed 2026-12-09; recompute with `sha256sum CONSTITUTION_v4.0.md CONSTITUTION_v4.1.md`):

| File | What it is | Status | SHA-256 |
|---|---|---|---|
| `CONSTITUTION_v4.0.md` | The charter | Developed Candidate, never adopted (OD-1, `OWNER_DECISIONS.md`) | `4b810e0eec071ed2c85f75278b73cc2367d358b145c9dcd74f88f5eae6c32185` |
| `CONSTITUTION_v4.1.md` | v4.0 plus Article VIII Section 5 | Proposed Candidate, not ratified | `c365fa0145756ed8e0805b7066ec0bd5dbe8373879db88863ed34886c927ac88` |
| `AMENDMENT_PROCESS_PROPOSAL.md` | Draft amendment process | Proposal, not adopted | not recorded here |
| `OWNER_DECISIONS.md` | The owner's choices on the proposal | Owner's record; adopts and ratifies nothing | not recorded here |

`CLAUDE.md` holds the standing rules for agent runs, and `LICENSE` is Apache-2.0.

## Is it binding?

No code enforces it, and no repository checks conformance to it. Per `OWNER_DECISIONS.md` (OD-1), no version is in force yet. Treat it as a statement of intent, not as a rule that anything is held to.

## How to cite

Name the version, its status and the file hash, for example: "Constitution of ≡TACK, Version 4.0 (Developed Candidate, not adopted), `CONSTITUTION_v4.0.md`, SHA-256 `4b810e0e...`, repository `wking53214/constitution`." Give the commit as well, because the hash covers one file's bytes and the text can change in a later commit.
