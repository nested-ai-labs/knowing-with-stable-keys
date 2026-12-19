# Register · example

*An illustrative register for a made-up project: a small app's beta. The owner, the dates and the decisions are invented.*

Key grammar: `TYPE-NN` (`DEC` decision, `REQ` requirement, `Q` open question). Exact search: `grep -E '(^|[^A-Za-z0-9:-])DEC-07([^A-Za-z0-9-]|$)'`.
Sources live in `notes/`, pinned by commit. Approvals are recorded in `notes/approvals.md`.

---

**DEC-07** · stable · owner: Rita · 2026-11-30
Surface (owner's words): "Ship the beta to five testers before any public post."
Source: `notes/2026-11-30.md` @ `<commit>`, lines 12–14
Approved: 2026-11-30, `notes/approvals.md`, "Yes, DEC-07 as written."
AI remark (the agent's, not the owner's): "Five may be too few for onboarding feedback."

**DEC-09** · stable · owner: Rita · 2026-12-04 · replaces DEC-04
Surface (owner's words): "Testers get the beta on Friday 11 December, not the 4th."
Source: `notes/2026-12-04.md` @ `<commit>`, line 3
Approved: 2026-12-04, `notes/approvals.md`, "DEC-09 ok, the 4th is off."

**DEC-04** · replaced by DEC-09 · 2026-12-04
Surface (owner's words): "Testers get the beta on Friday 4 December."
Source: `notes/2026-11-20.md` @ `<commit>`, line 8
Kept visible, so the change and its reason can still be read and argued with.

**REQ-02** · draft · 2026-12-05
Surface (owner's words): "A tester can send feedback without leaving the app."
Source: `notes/2026-12-05.md` @ `<commit>`, line 21
Not approved yet: work may build on it, but its wording can still change.

**Q-03** · open · 2026-12-05
Surface (owner's words): "Do testers see each other's feedback?"
Source: `notes/2026-12-05.md` @ `<commit>`, line 24
AI remark (the agent's, not the owner's): "Shared feedback may bias testers; consider hiding it until they've sent their own."

---

What the agent does with it: it reads the surfaces first, cites keys (`Refs: DEC-09`), opens a source only when a match matters, quotes the owner, and marks its own remarks as its own. It never rewords a key; it proposes a new one.
