# Owner decisions on the amendment process

Status: decisions of the owner, 2026-12-04, on the eight OWNER DECISION items (OD-1 to OD-8) and conflict C2 in
[`AMENDMENT_PROCESS_PROPOSAL.md`](AMENDMENT_PROCESS_PROPOSAL.md). The owner made each choice; an AI agent wrote this
file down on the owner's instruction (proposal Section 13). The file takes effect as the owner's record when the
owner merges it. It does not adopt the amendment process or ratify any text: those steps follow Section 17.

| Item | Question | Decision | What it means |
|---|---|---|---|
| OD-1 | Is v4.0 in force? | **B** | No version is in force yet. v4.0 is recorded as a candidate never adopted, and v4.1 is adopted whole as the first adopted version. |
| OD-2 | How is the process itself first adopted? | **A** | The ratifying authority chosen in OD-6 adopts it under the heightened track, as its first recorded act. |
| OD-3 | Who may be proposer of record? | **C** | Anyone, provided the owner or a listed participant co-sponsors within a set period; refusals to sponsor are recorded. |
| OD-4 | Who is the independent reviewer? | **C** | An adversarial red-team review, with its conclusion read and signed by a human who is not the proposer. AI output is evidence only. |
| OD-5 | How long are the waiting periods? | **C** | 14 days ordinary track; 30 days heightened track, plus a second 30 days if the review left a conflict unresolved. |
| OD-6 | Who ratifies, and at what threshold? | **A** | Two-person rule: the owner and one independent co-ratifier, constituted as one body; both sign; on the heightened track neither may be the proposer of record. |
| OD-7 | What happens to a ratified file's status line? | **A** | A header-only commit after ratification; the record holds both hashes and shows the diff touches only the status lines. |
| OD-8 | How is ratification announced and authenticated? | **B** | README, Amendment Record, and a tag signed with the owner's key. |
| C2 | v4.1 VIII.5 against XV.2 | **Reword VIII.5** | Settled in the text: a body constituted as a whole is one authority (v4.1, SHA-256 `c365fa0145756ed8e0805b7066ec0bd5dbe8373879db88863ed34886c927ac88`). The review still checks the reading. |

## What these choices require next

- **A second person.** OD-4 and OD-6 need a human other than the owner: the co-ratifier, and a human who signs the
  review conclusion and is not the proposer (the same person may hold both roles only if that is recorded as a
  combined role). The owner has a person in mind (2026-12-04). That person is named in `AMENDMENT_RECORD.md` when it
  is created, not here.
- **A signing key** for the ratification tag (OD-8).
- **The constituting instrument** for the two-person body (OD-6 A, and the C2 reading): a short written act naming
  both members and giving the body as a whole the amendment power.
- Then Section 17 in order: adopt the process (OD-2 A, heightened track: review, 30 days, both sign), create
  `AMENDMENT_RECORD.md` with that adoption as its first entry, then take v4.1 through initial adoption (OD-1 B).
