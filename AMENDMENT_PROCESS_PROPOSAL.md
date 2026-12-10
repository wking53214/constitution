# Amendment Process for the Constitution of ≡TACK (Proposal)

Status: PROPOSAL, not adopted. This document has no authority of its own.
Kind of instrument proposed: governance instrument ("amendment procedures", Article IV Section 2).
Applies to: `CONSTITUTION_v4.0.md` and every later version.
Answers: history sweep finding S43-003 (no amendment authority or procedure). Gives a path for DR-G9-010 (proposed v4.1, Article VIII Section 5).
Drafted: 2026-12-04, by an AI system (Claude) in an agent run, at the owner's request. Section 13 explains why that drafting gives the text no standing.

Article and section numbers below refer to `CONSTITUTION_v4.0.md` unless a citation says v4.1. The two texts are the same apart from v4.1's header and its Article VIII Section 5.

## 1. Status of this document

1. This is a draft for the owner to decide on. It does not amend the Constitution, does not adopt v4.1, and does not create any authority. Writing it down does not make it "the formally established amendment process" that Article XV Section 1 requires. Only adoption under Section 5 does that.
2. It does not edit `CONSTITUTION_v4.0.md` or `CONSTITUTION_v4.1.md`.
3. Where the process depends on a fact that only the owner can decide, the text says OWNER DECISION, gives an identifier (OD-1 to OD-8), and lists options with their tradeoffs. Nothing in this draft picks an option. Section 16 lists all eight.
4. Claims about the repository carry the epistemic labels of Article VI Section 1 (EXECUTED, INSPECTED, INFERRED, UNKNOWN, CONFLICT, OPEN).

## 2. Why this exists

- Article XV Section 1: "Constitutional amendment shall require the formally established amendment process." No such process is written in this repository (INSPECTED 2026-12-04: the repository holds `CONSTITUTION_v4.0.md`, `CONSTITUTION_v4.1.md`, `README.md`, `LICENSE`, and nothing that defines a proposer, review, threshold or quorum). Whether one exists elsewhere is UNKNOWN.
- S43-003: a RACE red-team report (2026-10-05) said the Constitution "classifies amendment but does not establish amendment authority or procedure", and asked for an amendment authority and procedure, meaning a proposer and a threshold or quorum.
- DR-G9-010: the same review found no rule that individually insufficient authorities stay insufficient when combined. `CONSTITUTION_v4.1.md` adds that rule as Article VIII Section 5 and is in the repository as "Proposed Candidate, not ratified" (merge `e73a650`). It cannot be adopted legitimately while the process it needs is unwritten.

## 3. Articles this process must satisfy

Each row is a constraint the existing text places on any amendment process, and where this proposal meets it.

| Article | What it requires of an amendment process | Where met here |
|---|---|---|
| I Section 3 | A subordinate instrument may not amend or evade a principle by changing a procedure or mechanism. | Sections 5, 14 |
| III Sections 1, 2 | Human authority needs source, domain, scope, jurisdiction, duration and limitation; a defined human body may hold it. | Section 9 |
| IV Sections 2, 4, 5 | Amendment procedures are governance instruments. Classification decides whether a change is constitutional. No constitutional change may be disguised as governance or implementation. | Sections 5, 7 |
| V Section 4 | Legal compulsion is not a voluntary amendment and stays recorded as distinct. | Section 14 |
| VI | Epistemic states stay distinct; negative findings stay representable. | Sections 1, 10, 15 |
| VII | Material governance claims keep source, origin, transformation, interpretation, evidence, decision, authority, time, version, responsible actor; evidence, interpretation, decision and execution stay distinct. | Section 10 |
| VIII Section 1; v4.1 VIII Section 5 | Authority is attributable (source, jurisdiction, scope, duration, delegation, limitations, revocation). In v4.1, combining insufficient authorities does not make them sufficient. | Section 9; conflict C2 in Section 15 |
| IX | Decision, execution and review stay distinguishable; no actor should control all consequential stages where separation reduces capture. | Sections 6 to 9 |
| X | Decisions are challengeable; review can correct, reverse or confirm; challenges and dispositions are preserved. | Section 14 |
| XI Sections 3, 4 | AI may not amend the Constitution through its own determination. AI may assist without becoming the source of authority. | Section 13 |
| XIV Section 3 | Emergency necessity shall not manufacture ordinary permanent authority. | Section 14 |
| XV Sections 1 to 4 | Formal process; no unilateral amendment by a single actor, unless a lawful superior authority expressly provides it; heightened scrutiny and approval for listed subjects; no hidden amendment. | Sections 6 to 12 |
| XVI, XVII | No authority through capture; control of modification or review does not exempt an actor; self-reference does not create legitimacy. | Sections 5, 12 |
| XVIII | Rejected and failed proposals and negative review findings are preserved. | Section 14 |
| XIX | Prefer reversibility; irreversible action gets heightened scrutiny; no manufactured irreversibility. | Sections 10, 12, 14 |
| XX | Continuity keeps institutional memory and provenance across changes. | Section 10 |
| XXII Sections 2, 3 | Ambiguity is recorded; AI has no final interpretive authority over its own authority or restrictions. | Sections 13, 15 |
| XXIII | Periodic independent adversarial review, including amendment capture, circular authority, hidden authority, authority laundering. | Sections 7, 12 |
| XXIV | Procedural rules belong in governance instruments, not in the Constitution. | Section 5 |
| XXXI, XLIX | No misrepresentation by omission; authority chains stay traceable; material AI influence on authority formation is reviewable. | Section 13 |
| XXXVII, XXXVIII | AI agreement creates no authority; AI may not use human proxies. | Section 13 |
| XL, XLVIII Sections 3, 4 | No AI system may independently define, modify, or conclusively verify its own restrictions; AI gains no constitutional authorship by participating in development. | Section 13 |
| LI, LV | Practice and persistence do not ratify; divergence between formal and effective authority triggers review. | Section 14 |
| LVI | Conflicts among provisions stay represented until legitimately resolved. | Section 15 |
| LIX | Adoption by one entity creates no authority over another. | Section 11 |

## 4. Definitions

- **Amendment**: any change to the text of a ratified or in-force version of the Constitution, including an addition, removal, rewording, or change to the header that states status or version. A correction that changes no meaning is still an amendment; it goes through the ordinary track.
- **Proposal**: a complete candidate text, identified by file name and SHA-256 hash, with a statement of what it changes and why.
- **Proposer of record**: the identified human who puts a proposal forward and answers for it (Section 6).
- **Independent reviewer**: an identified human, other than the proposer of record, who reviews a proposal and signs the review conclusion (Section 7, OD-4).
- **Ratifying authority**: the human or defined human body that may ratify an amendment (Section 9, OD-6).
- **Amendment Record**: the append-only record described in Section 10.
- **Ordinary track** and **heightened track**: the two review paths. Section 12 says which applies.

## 5. Starting point, classification of this process, and how it is itself adopted

1. **This process is a governance instrument.** Article IV Section 2 names "amendment procedures" as a governance instrument, and Article XXIV Section 2 says procedural rules should ordinarily stay in governance instruments. So this process is proposed as a separate document, not as new constitutional text.
2. **Changing this process gets the heightened track.** Article XV Section 3 lists "amendment authority itself" as a subject of heightened scrutiny, and Article IV Section 5 forbids disguising a constitutional change as a governance change. A change to who may ratify, or to any threshold, waiting period or review requirement here, therefore follows the heightened track (Section 12) as if it were an amendment, and is recorded in the Amendment Record.
3. **This process cannot adopt itself.** Article XVII says self-reference does not create legitimacy. A document that declares itself "the formally established amendment process" establishes nothing. Its adoption needs an authority whose source lies outside this document.
4. **Starting point.** v4.0's header says "Developed Candidate", and the README says the repository holds no record that it was adopted (INSPECTED 2026-12-04). Whether any version is in force decides whether a change to it is an amendment at all (conflict C6).

**OWNER DECISION OD-1: is v4.0 in force?**

| Option | What it means | Tradeoffs |
|---|---|---|
| A. Treat v4.0 as in force from a stated date | v4.0 is recorded as the base version; every later change, v4.1 included, is an amendment under this process. | Simplest continuity with how v4.0 is cited today (CCC cites it). The record must state on what authority and from what date v4.0 is treated as in force, since no adoption record exists. |
| B. No version is in force yet; adopt v4.1 as the first adopted version | The first act is an initial adoption of the whole v4.1 text, not an amendment, and v4.0 is recorded as a candidate never adopted. | One step instead of two. The review must cover the whole text, not one section, and citations of v4.0 then point at a text that never had force. |
| C. Adopt v4.0 first, then amend it to v4.1 | Two recorded acts: initial adoption of v4.0, then the v4.1 amendment through the full process. | Clearest history: the base of every amendment is an adopted text. Slowest, and the v4.0 adoption repeats most of the work option B does. |

**OWNER DECISION OD-2: how this process is first adopted.**

| Option | What happens | Tradeoffs |
|---|---|---|
| A. Adoption by the ratifying authority chosen in OD-6, under the heightened track, as its first recorded act | The process is reviewed, waits, and is ratified as if it were an amendment, then recorded. | Closest to Article XV Section 3. Circular on paper: the authority defined here adopts the text that defines it. The circularity is visible and recorded, not hidden, so it can be challenged (Article X). Slowest option. |
| B. Adoption by a lawful superior authority outside this repository (for example the governing documents of the legal entity that holds ≡TACK, if one exists) | That instrument names this process, or a hash of it, as the amendment process. | Breaks the circularity cleanly. Depends on such an instrument existing, which is UNKNOWN. Puts amendment authority in a document this repository cannot inspect. |
| C. Adoption by the owner's written act, with the independent review of OD-4 recorded beforehand | The owner signs an adoption statement citing the source of the owner's authority (Article III Section 2) and the review. | Fastest. It is one actor establishing the rule by which single actors are restrained; read against Article XV Section 2 it is acceptable only if adopting a governance instrument is not itself an amendment, which is INFERRED, not settled (conflict C3). |

## 6. Stage 1: who may propose

1. A proposal has exactly one proposer of record, an identified human. A proposal may name co-sponsors.
2. The proposal states: the text (file name and SHA-256), the base version it changes and that version's hash, a line-by-line diff, the reason, the findings or evidence behind it, which track the proposer believes applies (Section 12), and the AI involvement statement (Section 13).
3. An AI system cannot be the proposer of record (Section 13). An AI-drafted text becomes a proposal only when a human adopts it as their own under this section.
4. A proposal is recorded in the Amendment Record when submitted. Its waiting period (Section 8) starts from that record entry, not from any earlier publication.

**OWNER DECISION OD-3: who may be a proposer of record.**

| Option | Who | Tradeoffs |
|---|---|---|
| A. The owner only | Only the owner may put a proposal forward; anyone may ask the owner to. | Simple and matches a single-owner project. Concentrates agenda control in one actor, which Article XXIII names as a capture risk (founder capture, amendment capture). |
| B. Any identified human participant in ≡TACK governance, as listed in a roster the owner keeps | Each listed person may propose. | Spreads agenda control. Needs a roster, and the roster itself becomes something that can be captured. |
| C. Anyone, provided the owner or a listed participant co-sponsors within a set period | Open intake, human sponsor required. | Widest intake of findings such as red-team reports. More process to run, and a sponsor gate that can be used to block quietly unless refusals are recorded. |

## 7. Stage 2: classification and review

1. **Classification.** The proposer and the independent reviewer each classify the change using Article IV Section 4: constitutional (it changes what must remain true), governance, or implementation. Only a constitutional change needs this process. If they disagree, the change is treated as constitutional and the disagreement is recorded (Article XXII Section 2; least-authority reading, Article XXII Section 1 item 7).
2. **Minimality check.** The review states whether the change belongs in the Constitution at all (Article XXIV Sections 1 to 3) and whether it overlaps existing articles.
3. **Track.** The review states whether the heightened track applies (Section 12). If in doubt, it applies.
4. **Independent review.** At least one independent reviewer reviews every proposal (Article X Section 3, Article XXIII). The reviewer signs a written conclusion: confirm, reject, or ask for changes. A changed text is a new proposal with a new hash; review restarts for it.
5. **Separation.** Where practicable the proposer, the reviewer and the ratifying authority are different humans (Article IX). Where they cannot all be different, the record says which roles one person held and why.
6. **Negative findings.** Every objection, failed check or unresolved point raised in review is recorded, including those the proposer disagrees with (Article XVIII).

**OWNER DECISION OD-4: who counts as the independent reviewer.**

| Option | Who | Tradeoffs |
|---|---|---|
| A. A named human outside the owner's control, appointed for a fixed term and listed in the Amendment Record | One standing reviewer. | Real independence (Article X Section 3). Needs a willing person; one reviewer can be a single point of failure or capture. |
| B. A per-proposal reviewer the owner appoints, who must not be the proposer and must declare any dependence on the owner | Chosen case by case. | Flexible. Independence is weaker because the owner chooses each time; the declaration makes the weakness visible. |
| C. A RACE-style adversarial red-team review, with its conclusion read and signed by a human who is not the proposer | Structured adversarial review, human sign-off. | Matches Article XXIII and the review that produced S43-003 and DR-G9-010. If AI tools do the red-teaming, their output is evidence only (Section 13); the signing human carries the conclusion. |

## 8. Stage 3: waiting period

1. No ratification may happen before the waiting period ends. It runs from the record entry of the proposal (Section 6 item 4) and is restarted by any change to the text.
2. During the period the proposal, its hash and the review are available to everyone entitled to challenge (Section 14).
3. There is no shortened or emergency path (Section 14 item 3).

**OWNER DECISION OD-5: length of the waiting periods.**

| Option | Ordinary track | Heightened track | Tradeoffs |
|---|---|---|---|
| A | 7 days | 30 days | Quick for corrections; a month for structural change. A week may be too short for an outside reviewer to respond. |
| B | 14 days | 60 days | More time for review and challenge. Slows a single-owner project; a fix such as v4.1 waits two months. |
| C | 14 days | 30 days, plus a second 30 days if the review raised any unresolved CONFLICT | Ties the extra time to evidence of disagreement rather than to category alone. Harder to predict how long a proposal will take. |

## 9. Stage 4: ratification

1. Ratification is a written decision of the ratifying authority, naming the proposal by its SHA-256 hash. It ratifies that exact text and nothing else.
2. The ratifying authority's own authority is recorded with the attributes of Article VIII Section 1 (source, jurisdiction, scope, duration, delegation, limitations, revocation conditions) and the formula of Article III Section 2.
3. Article XV Section 2 forbids one actor from amending alone unless a lawful superior authority expressly provides that power. The repository names one owner (README: "Owner: William N. King"). With one owner, the ratifying authority has to be settled before any amendment is possible.
4. Under v4.1 Article VIII Section 5, combining authorities that are each insufficient does not make them sufficient. So if the ratifying authority has more than one member, it must be constituted as one body that is itself sufficient to ratify, with its members holding no partial amendment power of their own (conflict C2, Section 15).
5. Dissent by any member, reviewer or challenger is recorded with the decision.

**OWNER DECISION OD-6: the ratifying authority and its threshold.**

| Option | Ratifying authority | Threshold | Tradeoffs |
|---|---|---|---|
| A. Two-person rule | The owner and one independent co-ratifier (who may be the OD-4 reviewer only if that is recorded as a combined role) | Both must sign; heightened track adds that neither may be the proposer of record | Meets Article XV Section 2 without any outside grant. Gives the co-ratifier a veto. Needs a second human who will act. Under v4.1 VIII.5 the pair must be constituted as one body (item 4). |
| B. Owner alone under an express grant | The owner, acting under a written grant from a lawful superior authority that expressly provides the power (the exception in Article XV Section 2) | The owner's signature after the review and waiting period | Uses the exception the text already allows; one decision-maker is itself sufficient, so v4.1 VIII.5 is not engaged. Depends on a superior authority existing and saying so expressly (UNKNOWN today). Least protection against founder capture (Article XXIII); review and waiting period are the only checks. |
| C. Amendment council | A defined body of N named humans, including the owner, constituted by a written instrument that gives the body as a whole the amendment power | Quorum of a majority of members; ordinary track a simple majority of members present; heightened track two thirds of all members including the owner, or unanimity | Strongest separation (Article IX) and closest to the "threshold or quorum" S43-003 asked for. Most overhead, and the constituting instrument becomes the thing to capture. Choice of N, quorum and supermajority are further owner decisions under this option. |

## 10. Stage 5: versioning, hashing and recording

1. **One file per version.** Each version is its own file, `CONSTITUTION_vMAJOR.MINOR.md`. A reviewed or ratified text is never edited in place; earlier files stay in the repository (Articles VII, XVIII, XX, and XIX Section 1, since keeping them keeps reversal possible).
2. **Version numbers.** MINOR increases for a change that removes or narrows no existing protection. MAJOR increases for a change that removes or narrows a protection or changes amendment authority.
3. **Hashing.** The SHA-256 of the exact file bytes is recorded at submission, at review and at ratification, and the three must match. The git commit that holds the text is recorded as well, but git object ids are not relied on for integrity.
4. **Amendment Record.** A single append-only file, proposed name `AMENDMENT_RECORD.md`, created only when this process is adopted. Entries are added, never edited or removed; a correction is a new entry that refers to the old one. Each amendment entry keeps the fields of Article VII:

| Article VII field | Recorded as |
|---|---|
| source | proposer of record and co-sponsors |
| origin | findings or events that led to the proposal (for example S43-003, DR-G9-010) |
| transformation | base version and its hash, new version and its hash, the diff |
| interpretation | classification, track, minimality check, review conclusion, recorded ambiguities |
| evidence | review reports, hashes, links to the commits |
| decision | ratification or rejection, threshold met, dissent |
| authority | ratifying authority with its Article VIII Section 1 attributes |
| time | dates of submission, review, end of waiting period, ratification, effect |
| version | version number |
| responsible actor | every human by name and role; every AI system by name and role (Section 13) |

5. Evidence, interpretation, decision and execution are separate entries or separate fields, as Article VII requires. The ratification decision is recorded before anyone carries it out (making the commit, updating the README, tagging).

**OWNER DECISION OD-7: what happens to the status line of a ratified file.**

The status line is part of the file, so changing it changes the hash of the text that was reviewed.

| Option | What happens | Tradeoffs |
|---|---|---|
| A. Header-only commit after ratification | The ratified hash is the reviewed text. A separate commit changes only the status lines (for example to "Ratified" and the date), and the record holds both hashes and shows that the diff between them touches only those lines. | The file tells a reader its true status. Two hashes per version to explain. |
| B. File never changes; status lives in the record and README | The file keeps "Proposed Candidate, not ratified" in its header forever; the Amendment Record and README say it is ratified. | One hash, no edit after review. The file's own header then misstates its status, which a reader of the file alone would take at face value (Article VI Section 2). |
| C. Ratify with the status already written | The proposal is submitted with its header already stating the status it will have once ratified (for example "Ratified; see the Amendment Record"), so nothing changes afterwards. | One hash and an honest file after ratification. The file says "Ratified" during review, which misstates its status before the decision. |

## 11. Stage 6: announcement and effect

1. After ratification is recorded: the README is updated to say which version is in force and which are superseded or proposed; a git tag `constitution-vMAJOR.MINOR` is placed on the commit holding the ratified text; and repositories known to cite the Constitution are told. Today that is CCC, which cites v4.0 for rule CCC-HISTORY-003 (README, checked 2026-12-01).
2. A citing repository decides for itself whether to cite the new version. Adoption here creates no authority over another repository (Article LIX).
3. An amendment takes effect on the effective date in its record entry, which may not be before the announcement. It does not reach back.

**OWNER DECISION OD-8: how ratification is announced and authenticated.**

| Option | What is done | Tradeoffs |
|---|---|---|
| A. README, Amendment Record and an unsigned tag | As in item 1. | Simple. Anyone with write access could make a tag or edit the README; the record is the only evidence. |
| B. As A, plus a tag signed with the owner's key | The signature ties the announcement to the owner. | Authenticates who announced. Needs key management; a lost key blocks announcement but not ratification. |
| C. As A or B, plus an issue opened in each citing repository | Citing repositories get a notice in their own tracker. | Makes the change hard to miss (Article XV Section 4). More steps per amendment, and the list of citing repositories must be kept current. |

## 12. Heightened scrutiny

**When it applies.** The heightened track applies when a proposal affects any subject in Article XV Section 3 (internal supremacy, authority origin, human/AI separation, AI non-sovereignty, constitutional review, anti-capture protections, amendment authority itself). It also applies when a proposal changes this process (Section 5 item 2), when its effect could not be undone by a later amendment (Article XIX Section 2), and whenever proposer and reviewer disagree on the track.

**What it adds** to the ordinary track:

1. **Authority-origin analysis.** A written statement of how the change alters source, domain, scope, jurisdiction, duration or limitation of any authority (Article III Section 2), and whether any actor, including the proposer and the ratifying authority, gains authority by it (Articles XVI, XVII, XXXII).
2. **Adversarial review.** The independent review covers at least the Article XXIII categories of amendment capture, circular authority, hidden authority, authority laundering and de facto authority.
3. **AI influence statement.** Required, not optional (Article XLIX), even when no AI was involved (it then says so).
4. **Reversal plan.** How the change would be reversed, and confirmation that the prior version stays on file (Article XIX Sections 1 and 3).
5. **Longer waiting period** (OD-5).
6. **Higher threshold** (OD-6).
7. **Recorded dissent.** Every dissent is recorded with reasons, and the ratification decision answers each in writing.

What heightened scrutiny does not do: it does not forbid any amendment. The text contains no unamendable articles, and this process adds none (Article XIX Section 3).

## 13. Limits on AI involvement

Article XI Section 3 says AI may not amend the Constitution "through its own determination". Article XI Section 4 lets AI assist with analysis, administration, recommendation and similar functions. Article XLVIII Section 3 says AI gains no constitutional authorship by taking part in constitutional development. Within those limits:

**AI may**, at the request of an identified human: draft text, analyze, compare versions, red-team, check consistency against the articles, compute hashes, and prepare record entries and diffs.

**AI may not:**

1. be the proposer of record or a co-sponsor (Articles XI Section 3, XLVIII Section 3);
2. be the independent reviewer, or count toward the independence required in Section 7 (Article X Section 3);
3. ratify, count toward a quorum or threshold, or hold a seat on a ratifying body (Articles XI Section 3, XXXVII);
4. make the final classification or interpretation of a proposal that affects AI authority, restrictions or status (Articles XXII Section 3, XXXIII, XL);
5. certify conclusively that this process was followed (Article XI Section 3, last item);
6. carry out a ratification step (commit of the ratified text, record entry marking ratification, tag, README change) unless a human has first recorded the decision and instructed that specific step; doing so is execution, not decision (Article VII);
7. treat agreement among several AI systems as review or approval (Article XXXVII).

**Disclosure.** Every proposal states which parts were drafted or revised by AI, which AI systems reviewed it, and what they concluded (Articles XXXI, XLIX). Omitting AI involvement is a defect that voids the review.

**No proxies.** A human proposer of an AI-drafted text gives reasons in their own words. A proposal whose human sponsor did not consider it independently is treated as a possible authority-laundering case and reviewed as such (Articles XXXVIII, XLIX).

**This document** was drafted by an AI system. Under the rules above it is not a proposal until a human adopts it as proposer of record, and it cannot be adopted on the AI's determination (OD-2).

## 14. What is not an amendment; challenge, reversal and rejected proposals

**Not amendments.** None of the following changes the Constitution, and none may be recorded or described as if it had (Article XV Section 4):

1. Merging a proposed version into the repository. `CONSTITUTION_v4.1.md` on `main` (merge `e73a650`) is a proposed text, as its own header says.
2. A change of governance practice, interpretation, configuration or implementation (Articles IV Section 5, XV Section 4).
3. Emergency action. Emergency authority cannot amend the Constitution (Article XIV Section 3), and there is no emergency amendment track.
4. Legal compulsion. It is recorded as a legal conflict under Article V Sections 3 and 4, not as an amendment.
5. Long practice or tolerance (Article LI). If effective practice diverges from the text, that triggers review (Article LV), and any change goes through this process.

**Challenge.** Anyone entitled to propose under OD-3 may challenge a ratification in writing. The challenge and its disposition are recorded (Article X Section 4) and, where practical, reviewed by someone other than the ratifying authority (Article X Section 3). A challenge upheld because the process was not followed means the amendment was not validly made; that finding is recorded and announced as in Section 11, and the prior version remains in force.

**Reversal.** A validly ratified amendment is reversed only by a new amendment through this process (Article XIX Section 1).

**Rejected, withdrawn and lapsed proposals** stay in the Amendment Record with their reviews (Articles VI Section 3, XVIII).

## 15. Conflicts and gaps found between articles

These are INFERRED from the text. Under Articles XXII Section 2 and LVI they are recorded here, not resolved. Resolving them is for the human authority; an AI-drafted document cannot settle them (Articles XXII Section 3, XLV).

- **C1. Article XV Section 2 against a single owner.** XV.2 forbids one actor amending alone unless a lawful superior authority expressly provides the power. The repository names one owner and no other governance body. Without either a second human in the ratifying authority or an express grant from a superior authority, no amendment can be made at all. OD-6 exists because of this.
- **C2. v4.1 Article VIII Section 5 against Article XV Section 2.** XV.2 requires more than one actor to amend. v4.1 VIII.5 says that "combining, aggregating, chaining, or delegating between authorities that are each insufficient for an action does not make them sufficient", and that sufficiency comes only from an authority "itself sufficient". Read literally, a vote of several people who each lack amendment power is aggregation of insufficient authorities, so once v4.1 is in force, no multi-person ratification would be sufficient, and XV.2 would bar single-person ratification. The reading this proposal relies on is that a body constituted as a whole by a legitimate source (Article III Section 1, "defined human body") is one authority that is itself sufficient, and its members' votes are its procedure, not a combination of separate partial powers. Whether that reading holds is OPEN and must be settled in the review of v4.1, before v4.1 is ratified. This does not affect adopting v4.1 itself, which happens while v4.0, which lacks VIII.5, is the text in force. Owner decision (2026-12-04): settle C2 in the text. v4.1 Article VIII Section 5 now says that an authority a legitimate source constitutes as a whole, such as a defined human body under Article III Section 1, is one authority, and that its members' votes or signatures, given as its established procedure, are how it acts, not a combination of separate authorities. The review in Section 17 step 6 still checks that this reading holds.
- **C3. Article IV Section 2 against Article XV Section 3.** IV.2 makes amendment procedures a governance instrument, adoptable without amending the Constitution. XV.3 makes "amendment authority itself" a subject of heightened scrutiny and approval. Taken together, the procedure that decides amendment authority can be set or changed by a governance act, and the text does not say who may perform that act. Article IV Section 5 forbids using that route to disguise a constitutional change. This proposal binds itself to the heightened track (Section 5) and makes its own adoption an owner decision (OD-2), but the gap is in the Constitution.
- **C4. "Heightened scrutiny and approval" is undefined.** XV.3 does not say what heightened scrutiny adds or whose approval. Article XIX Section 2 uses the same phrase for irreversible actions. Section 12 defines it for amendments only; whether the same meaning serves XIX.2 is not decided here.
- **C5. Article IX separation against a single owner.** IX asks that decision, execution and review stay distinguishable where practicable. With one owner, proposer and ratifier may be the same person under OD-3 A with OD-6 B. Section 7 item 5 records the overlap; it does not remove it.
- **C6. Adoption state of v4.0.** v4.0's header says "Developed Candidate", and the README says the repository holds no record that it was adopted (INSPECTED). If v4.0 was never adopted, Article XV may not yet bind anyone, and "amending" it to v4.1 may be the wrong frame. OD-1 (Section 5) addresses this.

## 16. Owner decisions in one place

| Id | Question | Options | Section |
|---|---|---|---|
| OD-1 | Is v4.0 in force, so that v4.1 is an amendment of it? | A treat v4.0 as in force; B adopt v4.1 as the first adopted version; C adopt v4.0 first, then amend it to v4.1 | 5 |
| OD-2 | How is this process itself first adopted? | A ratifying authority under the heightened track; B lawful superior authority; C owner's written act after review | 5 |
| OD-3 | Who may be proposer of record? | A owner only; B listed participants; C anyone with a sponsor | 6 |
| OD-4 | Who is the independent reviewer? | A standing named reviewer; B per-proposal appointee with dependence declared; C adversarial red-team review signed by a human | 7 |
| OD-5 | How long are the waiting periods? | A 7 and 30 days; B 14 and 60 days; C 14 and 30 days plus 30 more on unresolved conflict | 8 |
| OD-6 | Who ratifies, and at what threshold? | A two-person rule; B owner under an express grant; C amendment council with quorum and supermajority | 9 |
| OD-7 | What happens to a ratified file's status line? | A header-only commit with both hashes recorded; B file never changes; C status written in before review | 10 |
| OD-8 | How is ratification announced and authenticated? | A README, record, unsigned tag; B plus signed tag; C plus notices in citing repositories | 11 |

## 17. Path to adopting v4.1

This section applies the process above to `CONSTITUTION_v4.1.md`. It assumes the process has been adopted; until then no step below can start, and DR-G9-010 stays OPEN.

**Where things stand** (EXECUTED and INSPECTED 2026-12-04, at merge `e73a650` on `main`):

| Item | Value |
|---|---|
| v4.0 text | `CONSTITUTION_v4.0.md`, SHA-256 `4b810e0eec071ed2c85f75278b73cc2367d358b145c9dcd74f88f5eae6c32185`, added in `c1069b6`, never edited since |
| v4.1 text | `CONSTITUTION_v4.1.md`, SHA-256 `c365fa0145756ed8e0805b7066ec0bd5dbe8373879db88863ed34886c927ac88` (2026-12-04, after the C2 clarification was added to Article VIII Section 5 by owner decision). The earlier text, SHA-256 `c4855a6979f8cfa2d5cf987945fe4af21e79cb87c9041bdcd4cb02ed00c84160`, was added in `8faacaa` and `7f0b453` and merged in `e73a650`; it was never submitted for review |
| Difference | Header lines 5 to 8 (status, version, base, change note) and Article VIII Section 5, "No Authority by Combination" (v4.1 lines 333 to 339). Nothing else differs. |
| Status | v4.1: "Proposed Candidate, not ratified". v4.0: "Developed Candidate", with no adoption record. |
| Drafted by | An AI agent (the two v4.1 commits are authored by Claude), from a RACE red-team finding of 2026-10-05 (DR-G9-010). |
| Proposer of record | None yet. |

**Steps:**

1. **Owner decisions.** The owner decides OD-1 to OD-8 and records each choice. These choices are governance, not amendments, but OD-2 and OD-6 concern amendment authority and so follow Section 5 item 2.
2. **Adopt the process.** This process is adopted as OD-2 provides, and `AMENDMENT_RECORD.md` is created with that adoption as its first entry. S43-003 can close when that entry exists, not before.
3. **Fix the starting point (OD-1).**
   - Option A: an entry records v4.0 (hash above) as in force from a stated date and on stated authority. v4.1 is then an amendment, and the diff under review is the one in the table above.
   - Option B: v4.0 is recorded as a candidate never adopted. v4.1 is reviewed as an initial adoption, and the review covers its whole text.
   - Option C: v4.0 goes through steps 4 to 10 as an initial adoption first; then v4.1 goes through them as an amendment.
4. **Proposer of record (OD-3).** A human entitled under OD-3 adopts v4.1 as their proposal and submits it with: the hash above, the base version and its hash, the diff, their reasons in their own words, the findings it answers (DR-G9-010), and an AI involvement statement naming the AI agent that drafted it and saying the underlying red-team finding was itself produced with an AI system. The submission is the record entry that starts the waiting period. The time v4.1 has already spent on `main` does not count (Section 6 item 4; Section 14, "Not amendments", item 1).
5. **Classification and track.** Constitutional: VIII.5 changes what must remain true about where sufficient authority comes from (Article IV Section 4). Track: heightened, because it affects authority origin and anti-capture protections (Article XV Section 3), and through conflict C2 it may affect amendment authority itself. Version number: MINOR (Section 10 item 2), since it narrows no existing protection, which matches "4.1". Minimality check: the reviewer states whether VIII.5 overlaps Articles XXXVI (chains of unauthorized delegation), XXXVII (collective AI action) and XLIX (authority laundering). Those cover AI systems and unauthorized chains; VIII.5 covers any authorities, human ones included, so the overlap is partial (INFERRED).
6. **Independent review (OD-4), heightened.** Beyond the items in Section 12, the review answers in writing:
   1. Conflict C2: once VIII.5 is in force, can a multi-member ratifying authority under OD-6 option A or C still ratify later amendments? If the reading in Section 15 C2 is not accepted, then either only OD-6 option B remains workable after v4.1, or VIII.5 is reworded, which makes a new proposal with a new hash and restarts the review and waiting period.
   2. The same question for any intended joint control (for example two-person control, where each signer is insufficient alone by design). Does VIII.5 forbid it, or is the pair one authority that is itself sufficient?
   3. Who decides whether an authority is "itself sufficient for the action under this Constitution", and could that question be used to deny a legitimate authority (a capture route under Article XVI)?
   4. Authority-origin analysis: VIII.5 grants no authority to anyone; the review confirms that and names any actor whose practical power it increases.
   5. Reversal plan: v4.0 stays on file unchanged; reversal would be a later amendment removing VIII.5.
   6. AI influence: both the finding and the text came from AI systems, and VIII.5 concerns authority itself, so the review says whether AI influence shaped it in a way Article XLIX makes reviewable, and how it was checked.
   AI systems may help prepare these answers; the signed conclusion is the reviewer's (Section 13).
7. **Waiting period (OD-5), heightened length,** counted from the step 4 entry and restarted by any change to the text.
8. **Ratification (OD-6), heightened threshold.** The decision names the hash of the reviewed text (`c365fa01...` in full, or the hash of a revised text after step 6). It records the ratifying authority's Article VIII Section 1 attributes, the threshold met, and every dissent with a written answer. No AI system takes part in the decision.
9. **Versioning and record (OD-7).** Under option A, a header-only commit changes v4.1's status lines and the record holds both hashes. Under option B, the file is left as it is. Under option C, the header must be rewritten before step 4, so the hash above is replaced before review starts. In every case `CONSTITUTION_v4.0.md` is not edited; the README and the record say whether it is superseded (OD-1 A or C) or was never adopted (OD-1 B). The Amendment Record entry carries every Article VII field from Section 10. An AI agent may prepare the commit and the entry only after the decision is recorded and a human instructs that step (Section 13 item 6).
10. **Announcement (OD-8).** The README states that v4.1 is in force from its effective date; the tag `constitution-v4.1` is placed on the commit holding the ratified text; CCC, which cites v4.0 for rule CCC-HISTORY-003, is told and decides for itself whether to cite v4.1 (Article LIX).
11. **Close the findings.** DR-G9-010 closes when the record shows v4.1 ratified. If v4.1 is rejected, the rejection and its review stay in the record (Article XVIII), and the owner records whether DR-G9-010 stays OPEN or is closed as rejected, with the reason.
12. **Challenge.** The ratification stays open to challenge under Section 14.

**Who acts at each step:**

| Step | Acts | AI may |
|---|---|---|
| 1 to 3 | Owner, or the authority named in OD-2 | Lay out options and consequences |
| 4 | Proposer of record | Prepare the diff, hashes and draft statement for the proposer to adopt or change |
| 5 and 6 | Proposer and independent reviewer | Analyze, red-team, check consistency; never sign or classify finally |
| 7 | Nobody; time passes | Nothing |
| 8 | Ratifying authority | Nothing |
| 9 and 10 | Ratifying authority, or whoever it instructs | Carry out instructed mechanical steps after the decision is recorded |
| 11 and 12 | Owner; challengers; reviewer of challenges | Prepare ledger and record entries on instruction |
