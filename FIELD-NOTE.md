# AI agents remember your project. Do they remember what you meant?

Vinicius Gibran (Gibs) · v0.1.0, published 19 December 2026 · revisions change wording only; see [CHANGELOG.md](CHANGELOG.md)

*A field note from my own projects: small tests, reported as they came out.*

*Written with AI. The ideas, tests and decisions are mine. Claude, the agent I run my projects with, drafted the text from our sessions; I revised and approved it, and other models reviewed it.*

I run my projects with AI agents. One agent hands work to the next, and a third picks it up a week later. The work survives the handoffs. What I meant often doesn't.

So I ran a small test: 18 drafts from fresh agents, scored blind by two models, then again by a second pair. A register that paraphrased me lost more of the points I had marked. I then changed that register in two ways at once: every line of mine quoted my own sentence, and every AI remark was marked as the assistant's. The gap narrowed to the edge of the line I had set. I can't yet say which change did it. Reading the register still trailed reading everything, and the second pair of judges showed how much a verdict this close depends on who reads. Two of the eight ideas I most wanted kept never appeared in any of the 18 drafts, including the drafts that were given the whole pile.

## Summaries drift toward the ordinary

Agents can't read everything, so we hand them summaries: handoff notes, memory files, project logs. Most of these replace the original wording with a paraphrase. In my experiment, the paraphrased register lost the specifics first.

There is a second leak. The agent writing the summary adds its own remarks, and they get stored next to yours, looking the same. Two handoffs later, a remark an assistant made is read as something you decided.

Nobody did anything wrong. Yet the project ends up following a version of you that nobody wrote.

## What I tried: stable keys

I built a small protocol called Stable-Keys. Every idea in a project gets a permanent name, such as TERM-03 (a label, like an index entry, not a password), plus a one-line surface in the owner's own words and a link to where it came from. The keys live in one register. Agents read the surfaces first and open the source only when a match matters. An entry looks like this (illustrative):

```
DEC-07 · decided · owner: Gibs · 2026-11-30
Surface (owner's words): "Ship the beta to five testers before any public post."
Source: notes/2026-11-30.md, lines 12–14
AI remark (not the owner's): "Five may be too few for onboarding feedback."
```

A key's meaning never changes. When I change my mind, the new meaning gets a new key, linked to the old one as its replacement. The old one stays visible, so both can still be argued with, and nothing is deleted.

One rule carries most of the weight: only the owner makes or rewords a key. Agents can reason, propose and challenge, but their interpretations never become my intentions by default. In my software projects, that rule held only once code enforced it. It isn't really a memory system. It's a map of where trust sits: whose words, when, and with what standing. Agent memory tools are good at finding what's relevant, fast. This sits beside them and answers a different question: whose is it, and does it still stand?

None of this starts from zero. The habit of numbered entries that are replaced, not rewritten, is old in architecture decision records. Projects such as ai-memory, projectmem and OKF Agent Memory already keep plain-text memory that outlives a session, and dent8 records who asserted a fact and ranks a person above an agent. In what I read, I didn't find the owner's own sentence kept as the unit of memory. That, with every AI remark marked, is the part I tried, on a small scale.

Teams keep the history in commits, tickets and the changelog, but few record whose words a requirement is in. In my code projects, tests are named after the keys they prove, and commits cite them. Across my own projects, the agents leave each other short notes in the same spirit. The gap is widest in personal work, where an owner's thinking lives in long conversations with agents and nothing records whose idea was whose.

The question for the tests was simple. Can an agent working from the register write what I would write, as well as an agent that reads everything?

## Test one: a register in my own words narrowed the gap

Every agent got the same task: write the two-to-three-page core of the next version of an essay I'm writing. The **Full material** agents got everything: the essay plus hundreds of pages of raw session records. The **Register** agents got the essay plus the register. Each side wrote three drafts per round on Claude Sonnet 5.5, each draft from a fresh agent with no memory of the others.

Before any draft, I fixed eight points a good draft should carry and signed a pass rule: the Register may trail Full material by at most one point, with no more overclaims. Two judges, Claude Opus and GPT-6 Astra, worked alone on shuffled drafts labelled only by letter, with the eight points and a written brief. A point counted only when both judges agreed. They also listed overclaims: speculation or analogy stated as settled fact, and claims about the world that nothing in the material supported.

| Round | Full material: points per draft (of 8) | Register: points per draft (of 8) |
| --- | --- | --- |
| 1: the register paraphrases me | 5, 3, 3 (mean 3.67) | 2, 2, 2 (mean 2.00) |
| 2: it quotes me, AI remarks marked as the assistant's | 4, 3, 5 (mean 4.00) | 3, 3, 3 (mean 3.00) |

In round 1 the judges disagreed on 12 of 48 calls (eight points across six drafts), and it came down to one question: did the register's paraphrases keep my point? Under the agreed scoring, they didn't. The specifics I cared about were gone. GPT-6 Astra also flagged nine overclaims in the Register drafts. Reading them afterwards, I traced most of them to the assistant's own remarks in the register, repeated by the drafts as fact. Claude flagged none. By the rule I had signed, round 1 was "can't tell": the Register trailed by more than one point but less than two.

For round 2 I changed only the register, in two ways at once: every line stating my view now quotes my own sentence from its source, and every AI remark is marked as the assistant's. The task, the essay, the model and the judging stayed the same. The Register rose a full point, to exactly the one-point margin: it held, at its edge. GPT-6 Astra's overclaims in those drafts fell from nine to one; Claude again flagged none, and the two judges agreed on none. Full material moved from 3.67 to 4.00, which, with three drafts each, is noise.

Two caveats. Both changes came together, so I can't say which did the work. And the quotes may have helped simply by carrying back detail the paraphrases had lost; in one case, a quote still missed the specific the point needed. What the round supports is narrower than "quoting works": a register in my own words, with AI remarks marked, did better than the paraphrase.

The bigger surprise wasn't the register. Even the Full material drafts, with everything in front of them, carried only about half the points. Giving an agent everything wasn't enough, and these tests can't say where the rest was lost: in finding, in choosing, or in writing.

## What happened when I changed the judges

Before publishing, I asked a second pair of models, Fable 5.2 and Astra 6.3, to score test one's twelve drafts again. Each round ran in a clean session, with the same brief and the same rule: a point counts only when both judges agree.

| Round | First pair: Full material, Register | Second pair: Full material, Register | Reading, first pair → second pair |
| --- | --- | --- | --- |
| 1 | 3.67, 2.00 | 3.00, 2.00 | can't tell → holds, at its edge |
| 2 | 4.00, 3.00 | 4.00, 3.33 | holds, at its edge → holds |

Each judge turned out steady: against its own earlier sheet, or against the judge from the same maker, it agreed on 46 to 48 of 48 calls. But the judges read differently. One was consistently strict, the other broad: the new pair agreed on 76 of 96 calls, and all 20 disagreements went the same way.

So the Register trails by about one point in every reading, and two calls decide which side of my line round 1 lands on. In round 1 it moved because Full material lost two calls, not because the Register gained any.

The overclaims didn't hold up. The strict judge flagged 41 sentences, on both sides alike; the broad one flagged 2, both also on the strict list. The nine-to-one drop didn't come back, so I no longer read it as a sign that marking AI remarks helped.

Some conclusions depended on who was reading. Others survived. I had started by asking whether agents could keep my meaning through a handoff. I found that measuring whether they had kept it was itself a problem of interpretation. And re-judging tests the judges, not the writing: it adds no new drafts.

## What gets lost first?

Across all 18 drafts, two of my points never appeared, and a third appeared only once. They were among my least conventional ideas, and they lived deep inside long session records. Under the second pair of judges it held: in the twelve drafts both pairs read, three of my points never got agreed credit, while one got it in every draft.

One of the judges offered a hypothesis: models may keep familiar conceptual structures more readily than an author's unusual connections between concepts. I can't yet separate that from simpler causes. The ideas were rare, buried, and perhaps ambiguous. But for anyone trying to develop original ideas with AI, the distinction matters. The ideas most worth keeping may be the ones least likely to survive an ordinary handoff.

## Test two: does reading the surface first save anything?

The protocol promises that agents read the surfaces first and open the source only when a match matters. The second test checked that promise. The **Map first** agents read a map of the essay and opened only the lines it pointed to: 100 to 230 of about 1,100. The **Full essay** agents read everything, as in test one. Same task, same judges, same eight points.

Full essay drafts carried 5, 4 and 3 points (mean 4.00); Map first drafts carried 2, 3 and 2 (mean 2.33). Map first used 7% fewer tokens, against the 30% saving I had set as the bar. By the pass and fail calls I wrote down before looking, that is "can't tell". The likely reason, not separately measured: at this size, each agent's fixed setup costs (its instructions and tools) swamp whatever it skips reading.

A separate code-review test in another of my projects points the same way on cost, under different rules. A reviewer reading only the keys found all three true medium-severity findings, where two full reviews found one and two. But it read 46.7% of the material, over the 40% limit set in advance, so it failed on cost alone. The two full reviews, for their part, shared only 3 of their 15 true findings. It was a single run of each setup, with a different model (GPT-6 Astra) reviewing and a fresh Claude checking each finding against the code.

## What the runs support, and how I work now

What these runs support:

1. **Store the sentence you'd want scored, not a stand-in.** A paraphrase is one reading, frozen and passed on as if it were the source. This was shown for ideas; in my code projects, a key's surface is drafted, checked, then approved.
2. **Mark whose line it is.** An assistant's remark saved beside yours can be read as your view two handoffs later. The nine-to-one drop I first saw didn't hold when the judges changed, so this rests on the handoff problem, not on my numbers.
3. **Count what an agent opens, and** **its session total too.** One measures how well it finds; the other, what it costs. At this size, the total barely moved: 7%, against a 30% bar.

Not a result yet, but how I work now:

4. **Give an unusual connection its own entry, in your words.** Familiar ideas may be easier for agents to rebuild without help. Nothing here shows that naming the unusual ones brings them back; that's the next test.

## What this doesn't show yet

This is one project, one owner, eight target ideas and three drafts per side, judged by models rather than people. Two of the three first readings were "can't tell", and a second pair of judges moved one of them across the line. The tests gave fresh agents different material; they didn't follow one piece of work through a real chain of handoffs, and none replaced a key while the old one was still argued with. And they ran on an earlier version of the protocol than the one published now. It's a field note, not a benchmark.

But it has already changed how I work with agents. I no longer treat a summary of my thinking as interchangeable with my thinking. I keep the original words, mark who said them, and give the ideas most likely to be overlooked a permanent place in the register.

I've come to think of the keys as living between us. I write them, the agent reads them back, and each of us checks the other. Neither of us holds the meaning alone, and most of what goes wrong in a handoff goes wrong in that space. Working this way feels less like using a tool and more like running a long experiment together, written down as it happens.

The next tests will separate quoting from marking, count the material each agent actually reads, and check whether keeping my unusual connections explicitly brings back the ideas that never made it through.

The point isn't a better memory. It's a map of whose words are whose, so the agent can interpret your thinking from the source, not from someone else's summary of it.

If you run AI agents on your own work, try one change this week: put your own words back into the notes they read. Let the agent interpret your thinking. Don't let its interpretation quietly become the source. Interpreting, even inventing, is welcome: it just has to be marked as the agent's.

The protocol is in this repository: start with [the starter](STABLE-KEYS-STARTER.md), and see [an example register](examples/REGISTER.md).

---

**About these tests.**

- **When:** test one ran 26–27 November 2026, test two 7–8 December.
- **Models:** the drafts were written by Claude Sonnet 5.5. The judges were Claude Opus, whose version I didn't record (a lesson in itself), and GPT-6 Astra. The drafts and one judge come from the same model family.
- **What the judges saw:** the eight points and a written brief, with drafts shuffled and labelled only by letter.
- **Who decided what:** the eight points and the pass and fail rules were drafted with my agent, from my own notes, and signed by me before any draft was written.
- **Material:** both tests drew on the same sources: the essay plus several hundred pages of session records.
- **Authorship:** the ideas, the tests, the decisions and the final say on every line are mine. Claude Opus 5.5, the agent I run this project with, drafted the text from our session and test records. GPT-6 Astra, Fable, Gemini, Grok and DeepSeek reviewed drafts, and a few of their suggested lines were kept. The same rule as the protocol: whose words are whose.
- **Scoring:** a point counted when both judges marked it, an overclaim when both named it. Pass: the Register trails Full material by at most one point, with no more agreed overclaims; fail: two points or more; in between: can't tell. The brief listed ten points; two were reported only, as they were already in the essay's last version. One point has two clauses, which the judges read differently; the next test splits it.
- **Re-judging:** on 12 December 2026, Fable 5.2 (high effort) and Astra 6.3 (extra-high effort) scored test one's twelve drafts again, one round per fresh session with no memory, with the same brief and rule. Both pairs' numbers are reported; neither replaces the other.
