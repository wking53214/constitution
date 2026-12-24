# constitution

The Constitution of ≡TACK, Version 4.0, status "Developed Candidate". This repository holds that document, one proposed revision of it (Version 4.1, not ratified), and no code.

- Document: [`CONSTITUTION_v4.0.md`](CONSTITUTION_v4.0.md), a text charter (about 37 KB). Its own header calls it a "Foundational Internal Governance Instrument".
- Naming: the document's own header and closing lines say "≡TACK / STACK" and "STACK GOVERNS AI" (STACK appears 5 times on 4 lines in each of v4.0 and v4.1, ≡TACK 29 times); this README uses ≡TACK throughout. They name the same stack; the text was not changed.
- Facts in this README are as of commit `f3ef562` (2026-12-09) unless a line gives its own date. Owner: William N. King. License: Apache-2.0 (`LICENSE`).
- Proposed revision: [`CONSTITUTION_v4.1.md`](CONSTITUTION_v4.1.md), status "Proposed Candidate, not ratified" (added 2026-12-04). It is v4.0 with one section added, Article VIII Section 5, which covers combining authorities that are each insufficient for an action. It answers the "coalition authority manufacture" finding (DR-G9-010) of a RACE red-team review (2026-10-05). That review is REPORTED only: this repository holds no copy of it and gives no link to one. v4.0 is left unchanged because Article XV forbids hidden and unilateral amendment and no amendment process has been adopted. Adopting v4.1 is the owner's decision.
- Proposed amendment process: [`AMENDMENT_PROCESS_PROPOSAL.md`](AMENDMENT_PROCESS_PROPOSAL.md), a proposal, not adopted (added 2026-12-04). It drafts the amendment process Article XV defers to, leaves eight questions only the owner can answer as marked OWNER DECISION items with options, and walks v4.1 through the process step by step.
- Portfolio index: [`PORTFOLIO_INDEX.md`](PORTFOLIO_INDEX.md), a map of the public ≡TACK repositories and which links between them are real (added 2026-12-23). It is documentation only: it holds no authority and is not part of the Constitution.
- Owner decisions: [`OWNER_DECISIONS.md`](OWNER_DECISIONS.md), the owner's choices on OD-1 to OD-8 and conflict C2 (2026-12-04). They do not adopt the process or ratify any text.

## Role Within ≡TACK

- **What it is.** The written statement of the rules ≡TACK is meant to be held to: authority must originate legitimately, stay bounded and revocable, and capability does not create authority. It also says enforcement does not create the authority being enforced.
- **What it owns.** The wording of those principles and of the articles below. It is the authoritative text of the principles; other repositories (CCC, for one) restate parts of them.
- **What the document claims for itself.** Article I declares it the highest internal governing instrument of ≡TACK within its lawful domain, and says the governance instruments and implementations under it are to conform to it. That is a statement in the text. This repository holds no record that the document was adopted, and nothing here checks conformance (INSPECTED 2026-11-18: the repository was then one file in one commit; at `f3ef562` it holds 7 files in 26 commits).
- **What it does not own.** Any code, test, enforcement or evidence. Nothing in this repository checks that another repository follows it. It does not claim supremacy over external law (its own Article I and V set that limit).
- **Depends on / depended on by.** It imports nothing. CCC cites it: rule CCC-HISTORY-003 carries the source label `CONSTITUTION_v4.0` and Article XVIII (`CCC/ccc/constitutional_rules.py`), which a CCC test asserts as a string without reading this text, and CCC's `README.md`, `IMPLEMENTATION.md` and `decisions/DEC-0002_v1.md` refer to v4.0 in prose. No repository checks its text or hashes by machine (a search of local clones of the ≡TACK repositories for the two file hashes found none on 2026-12-10). The CNS repository is the one that holds machine-checked contracts; this document is not one of them.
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
- Later articles on resource control, locks, unknown and future capability, conflicting authority, authority by persistence, escalation or jurisdictional escape, no benevolent exception, interoperability, exit, graceful degradation and final invariants: Articles XXXIX to LXII. This group also covers governance termination (XLIII), unresolved moral conflict (XLVI), non-manufacture of ultimate authority (XLVII), separation of ≡TACK and AI (XLVIII), authority laundering (XLIX), anti-indispensability (L), identity continuity (LIV), de facto authority (LV), conflict preservation (LVI) and governance boundary integrity (LVIII).

Read the document itself for exact wording. This README summarizes subjects only. It quotes two labels from the document's header (the status and the classification) and nothing from the articles. Besides the 62 articles, the document has a preamble and a closing section, which are not summarized here.

## What this is not

- It is not software, and it is not a verifier. Having a constitution does not mean any system complies with it.
- It is not legal advice or a legally binding instrument by itself.
- Article IV keeps the principles separate from governance and from implementation. A mechanism that enforces a rule does not become constitutional because of that.

## Files and integrity

Files at this commit (hashes computed 2026-12-09; recompute with `sha256sum CONSTITUTION_v4.0.md CONSTITUTION_v4.1.md AMENDMENT_PROCESS_PROPOSAL.md OWNER_DECISIONS.md`; the last two were computed 2026-12-10 for the files as committed with this README):

| File | What it is | Status | SHA-256 |
|---|---|---|---|
| `CONSTITUTION_v4.0.md` | The charter | Developed Candidate, never adopted (OD-1, `OWNER_DECISIONS.md`) | `4b810e0eec071ed2c85f75278b73cc2367d358b145c9dcd74f88f5eae6c32185` |
| `CONSTITUTION_v4.1.md` | v4.0 plus Article VIII Section 5 | Proposed Candidate, not ratified | `c365fa0145756ed8e0805b7066ec0bd5dbe8373879db88863ed34886c927ac88` |
| `AMENDMENT_PROCESS_PROPOSAL.md` | Draft amendment process | Proposal, not adopted | `9dd3e9d51f3390dbb0bf0b713fe62c673c7a5cbcd75937973c6e628126e79279` |
| `OWNER_DECISIONS.md` | The owner's choices on the proposal | Owner's record; adopts and ratifies nothing | `3c7eb56c60e73f39b46ccf7ff215b5bf5f7ecc69408eb57cb3ae5067e9e2527b` |

`CLAUDE.md` holds the standing rules for agent runs, and `LICENSE` is Apache-2.0.

The repository has no tags, signed or otherwise (checked 2026-12-10); OD-8 calls for a tag signed with the owner's key at ratification. Until then these hashes are only as trustworthy as the repository history.

## Is it binding?

No code enforces it, and no repository checks conformance to it. Per `OWNER_DECISIONS.md` (OD-1), no version is in force yet. Treat it as a statement of intent, not as a rule that anything is held to.

## How a change is proposed

Through the process in [`AMENDMENT_PROCESS_PROPOSAL.md`](AMENDMENT_PROCESS_PROPOSAL.md) (Section 6 for proposals, Section 17 for the path v4.1 takes), once that process is adopted. Before it can be adopted, `OWNER_DECISIONS.md` lists what is still needed: a second person, a signing key, and the instrument that constitutes the two-person ratifying body.

## How to cite

Name the version, its status and the file hash, for example: "Constitution of ≡TACK, Version 4.0 (Developed Candidate, not adopted), `CONSTITUTION_v4.0.md`, SHA-256 `4b810e0e...`, repository `wking53214/constitution`." Give the commit as well, because the hash covers one file's bytes and the text can change in a later commit.
