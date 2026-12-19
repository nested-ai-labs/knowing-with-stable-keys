# Stable-Keys

**Keys of meaning, not API keys.** A small protocol that keeps an owner's own words, and a record of whose words are whose, as work passes between AI agents and people.

> Experimental. A field note, not a product. Issues are read weekly.
>
> v0.1.0: built and used by one owner across several projects run with AI agents, and open for testing and criticism. The story and the tests behind it: [FIELD-NOTE.md](FIELD-NOTE.md).

## The problem

You work with AI agents. One hands work to the next, and a third picks it up a week later. The work survives the handoffs. What you meant often doesn't.

- **Summaries drift.** Handoff notes, memory files and logs mostly replace your wording with a paraphrase, and the specifics go first.
- **Remarks get promoted.** The agent writing a summary adds its own remarks next to yours, looking the same. Two handoffs later, a remark it made reads as something you decided.
- **Old answers stay alive.** A superseded decision is retrieved as readily as the current one.

Nobody did anything wrong. Yet the project ends up following a version of you that nobody wrote.

## The idea

Give every decision, requirement and open question a **permanent name**, and keep the owner's **own words** next to it.

```
DEC-07 · decided · owner · 2026-11-30
Surface (owner's words): "Ship the beta to five testers before any public post."
Source: notes/2026-11-30.md, lines 12–14
AI remark (not the owner's): "Five may be too few for onboarding feedback."
```

*An illustrative entry.*

Agents read the one-line **surface** first, and open the **source** only when a match matters. They may reason, propose and challenge, but their interpretations never become the owner's intentions by default. Stable-Keys isn't a memory store. It's a map of where trust sits: whose words, from when, and with what standing.

## The seven rules

1. **Permanent.** A key is never renamed or reused, and it names one thing. Its meaning never changes. A new meaning gets a new key, linked to the old one, which may stay visible.
2. **Findable whole.** Each key type has an exact search, so a search for `DEC-07` finds that key and nothing else.
3. **Listed.** Every key is in a register, of any shape, that resolves its surface, its state with the date, its source, its approval, what replaced it, and its history.
4. **Resolvable.** Every citation names a key that exists. Every source is immutable and precisely resolvable: a commit, a file and its lines.
5. **Vouched for by another.** Only the owner makes a key stable, rewords it or retires it, in a record with the owner's own words. In those records, a line stating the owner's view quotes the owner, and every AI remark says whose it is. Only someone other than the builder accepts a delivery.
6. **Readable across projects.** Projects publish their key types and where their register is, so others can cite `project:KEY`.
7. **Traceable through versions.** Each release has a fixed identity, names its parent, and lists its changes by key.

Privacy comes first: keys point to personal details and never hold them.

## Start in five minutes

1. Create `REGISTER.md` in your repo.
2. Write your three most important current decisions as entries like the one above. Quote yourself exactly.
3. Tell your agent, in its instructions file: *"Read the register's surfaces first. Cite keys. Quote the owner; mark your own remarks as yours. Never reword a key; propose a new one."*
4. Keep the names you already have (ticket ids, ADR numbers) as keys rather than renaming them.

Teams often have most of this already: commits, tickets and a changelog carry the history. Stable-Keys adds the missing piece, the decision in its owner's words, with a status and a date.

## How it relates to RAG and agent memory

| | Agent memory and RAG tools | Stable-Keys |
|---|---|---|
| Question it answers | What text looks like my question? | What is this text: whose, which decision, still current? |
| Unit | A chunk or an extracted fact | A key: one meaning, cut by its owner |
| Measured by | Recall of facts and token cost | Owner's words kept, remarks attributed, status respected |

They compose: search to *land* on the nearest surface, then follow the keys to *move*. Index decisions as first-class items with an author, a date and a status, and rank by status and recency, not only similarity.

## What the tests showed

Two small tests (three runs), in one project with one owner, judged blind by two models (Claude Opus and GPT-6 Astra), then test one again by a second pair (Fable 5.2 and Astra 6.3). Fresh agents (Claude Sonnet 5.5) each wrote the core of a document from different material. Eight target ideas were fixed before the runs, and a point counted only when both judges agreed.

- **Quoting the owner and marking AI remarks** narrowed the gap to agents with full access: 2.00 → 3.00 of 8 points against 4.00 (3.33 against 4.00 under the second pair). Both changes were made together, so which one did the work is still open. A drop in overclaims seen by the first pair didn't hold under the second, so it isn't claimed.
- **Verdicts this close depend on who reads.** Each judge was steady against itself, but the second pair read one strict and one broad, and moved one reading across the line.
- **Even full access recovered only about half the points.** What an agent can find matters as much as what it's given.
- **The most unusual ideas got lost:** across 18 drafts, two never appeared and a third appeared once.
- **No token saving was shown** at this scale. Reading less (7% fewer tokens) was swamped by fixed costs.

It's a field note, not a benchmark; the full account is in [FIELD-NOTE.md](FIELD-NOTE.md). Next: separate quoting from marking, test real chains of handoffs, and compare session compaction with a structured wake-up from the register.

## Related work

Stable-Keys borrows ideas, never code. Credited here:

- [OpenViking](https://github.com/volcengine/OpenViking): tiered context, loaded only as deep as needed.
- [Zep / Graphiti](https://github.com/getzep/graphiti): facts with validity periods.
- [Letta](https://github.com/letta-ai/letta): agents managing their own memory, with dream-style consolidation.
- [Mem0](https://github.com/mem0ai/mem0): extracted, consolidated memories.
- [dent8](https://github.com/xyzzylabs/dent8): provenance- and authority-governed agent memory, the closest neighbour found so far.

The field note names a few more neighbours in its related-work paragraph.

## Status

- Version v0.1.0, experimental (protocol v1.4). In this repository: the [specification](STABLE-KEYS.md), the [starter](STABLE-KEYS-STARTER.md), a [profile for code projects](STABLE-KEYS-CODE.md), an [example register](examples/REGISTER.md), and the [field note](FIELD-NOTE.md). A research profile comes later.
- The field note is versioned with the repository: revisions change wording only, never its claims, numbers or sections, and each is listed in the [changelog](CHANGELOG.md).
- Licence: [MIT](LICENSE).
- Feedback welcome, as an issue: what fit, what didn't, and what it cost.
