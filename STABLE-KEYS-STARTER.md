# Stable-Keys · starter

- For: a project Manager adopting Stable-Keys, with its owner. Stable-Keys v1.4, release v0.1.0, an experimental release. The spec, [STABLE-KEYS.md](STABLE-KEYS.md) in this repository, has the reasons; this page is what you need.
- Drafted by Claude Opus for the owner, 2026-11-28.

## The idea

A map for building maps. Give every requirement, decision and open question a permanent name, and link the names. A task follows its keys, not the whole document, and the keys stay tied to what the owner actually decided. Stable-Keys sets what must always hold; your project decides how. Keep identity permanent, meaning explicit, authority accountable, and everything else negotiable.

## What must always hold

1. **Permanent.** A key is never renamed or reused, and names one thing. Its meaning never changes under it, even as a draft. A new meaning gets a new key; the old one may stay, linked to the new.
2. **Findable whole.** You publish each key grammar and an exact search for it, which skips other projects' keys.
3. **Listed.** Every key is in a register, of any shape, which resolves its surface, its state with the date, its source, its approval, what replaced it, and its history.
4. **Resolvable.** Every citation names a key that exists. Every source, and every delivery record, is immutable and precisely resolvable.
5. **Vouched for by another.** Only the owner makes a key stable, rewords it or retires it, by approving its wording in a record with his words; he can't delegate it. A key that quotes wording he already explicitly approved in a pinned record is approved by that record. Only a reviewer other than the builder accepts a delivery. In the register and approval records, a line stating the owner's view quotes his words, and an AI's remark says whose it is.
6. **Readable across projects.** You publish your types, searches and where your register is, so others can cite `project:KEY`.
7. **Traceable through versions.** Each release has a fixed identity, names its parent (the first names none), and lists its changes by key. At each release you check the seven, and record what you couldn't verify.

Privacy comes first: keys point to personal details and never hold them, and quotes from private material stay inside the project.

## Recommended

None of these is required; each makes the seven easier.

- Name the version you follow in your project's handoff or readme: "Stable-Keys v0.1.0 (protocol v1.4)".
- For `TYPE-NN`, search with `grep -E '(^|[^A-Za-z0-9:-])SPEC-DEC-06([^A-Za-z0-9-]|$)'`. List the names you already use permanently (tickets, ADRs) as keys rather than renaming them.
- A key exists once it reaches your shared record (in git, the default branch). Before that it's a candidate: reword or drop it freely, but never reuse a dropped number.
- Key the owner's decisions and the current phase's acceptance lines first, and the rest as work reaches it. Bring drafts to the owner before work builds on them.
- Start from a profile, if one fits: [STABLE-KEYS-CODE.md](STABLE-KEYS-CODE.md) for a code project with git; a research profile comes later. See also [an example register](examples/REGISTER.md). Take what fits; where nothing here says, your project decides.
- If you'd like the framework to learn from your use, open an issue here: what fit, what didn't, what it cost.
