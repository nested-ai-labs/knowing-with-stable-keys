# Stable-Keys · profile: a code project with git

- One way to keep the seven invariants of Stable-Keys v1.4 (release v0.1.0) in a code project that uses git, pull requests and CI. A profile is an example, not the framework, and its mechanisms are not the only permitted ones: squash trailers, test names, CI proofs, tags and stack handling solved one adopting project's problems and may not fit yours. A project takes what fits, adapts it, or writes its own, and says which in its keys file.
- Written from an adopting code project's review of 2026-11-27, by Claude Opus for the owner, 2026-11-28.

## Grammars and search (invariants 2 and 6)

- Publish your grammars in one file your packet links to; your register's front page will do. Names you already use permanently (tickets, ADRs, numbered decisions, the ids of a design contract you build to) count as keys as they are.
- For another grammar (dotted ids, say), make the dot part of the key, and let a full stop end it: `(^|[^A-Za-z0-9.:-])pair\.qr([^A-Za-z0-9.-]|\.([^A-Za-z0-9]|$)|$)`.
- If a test's name carries its key and the language allows no hyphen, publish that form and its search too: `test`, an optional `_`, the key with `_` for `-`, then `_`, as in `def test_SPEC_TIM_03_csv_import…`. Search: `(^|[^A-Za-z0-9_])test_?SPEC_TIM_03(_|[^A-Za-z0-9]|$)`.
- Copies of another project's documents in your repository carry its bare keys. Leave their folder out of your local search (`git grep -nE '<pattern>' -- . ':!notes/from-other-project'`), and say so beside the pattern.

## Registers (invariant 3)

- A line may resolve a field for a whole register or type at once, for example: "Every contract rule: draft since 2026-11-13; source `docs/CONTRACT.md @ <full commit>`, at the section its `contract` field names; history: `git log -p -- rules.json`." For a file under git, its history is its change history. For names that already have a lifecycle of their own (a ticket's status, an ADR's status), say once how it maps to draft, stable and retired. A key that names a piece of work rather than a meaning (a ticket, a quality check) is cited, never approved or delivered.

## Sources (invariant 4)

- A source is a file at a full commit on your default branch, with a line or a heading. After a squash merge a branch's commits are not on it, so pin to the branch's base, or to the merge commit once it lands.
- A key exists once it reaches your default branch. Until then it may be reworded or dropped, and a dropped number is never given to another meaning. If two branches draft the same number, the second to merge renumbers first. A check that fails on two entries with one key catches it.

## Code and pull requests (invariants 4 and 5)

- A commit cites the keys it works toward in a trailer: `Refs: DEV-V1-M4-08, SPEC-HND-06`. That is a citation, never a delivery. A commit that works toward no key cites its ticket only.
- The pull request's body marks each key it touches, one per line: `Delivers: <key>` or `Toward: <key>` (for a key it delivers).
- A reviewer other than the builder gives the verdict, confirms or changes each line, and names the full commit reviewed.
- The delivery record holds the verdict's lines, the reviewer, the reviewed commit, and the commit on your default branch that carries the work. It is never edited after. Keep it in one of two places:
    - when you squash-merge, the merge commit's message, as trailers in its last paragraph:

      ```
      Refs: DEV-V1-M4-01, SPEC-TIM-01, SPEC-TIM-02
      Toward: SPEC-TIM-01
      Delivers: SPEC-TIM-02
      Reviewer: Claude Opus, fresh context
      Reviewed: <full commit sha> (refs/pull/69/head)
      Verdict: https://github.com/<owner>/<repo>/pull/69#issuecomment-<id>
      ```

      The merge commit names itself, and `git log --format='%(trailers:key=Delivers,valueonly)'` lists every delivery;
    - or the ticket's log, in one line, pinned by the commit that writes it.
- After a squash merge the reviewed commit is off your default branch. The record says where it is kept (on GitHub, `refs/pull/<N>/head`).
- A material change after the verdict needs a new review. Bringing the base up to date is not material when `git range-diff <old base>..<reviewed> <new base>..<new head>` shows the PR's own commits unchanged; the merger adds `Rebased: range-diff unchanged` to the record.
- In a stack, one verdict on the top PR may cover every PR in it, line by line. When a fix for a lower ticket is made on top, that ticket's `Delivers:` holds from the commit on your default branch that carries the fix, and its record names that commit.
- Proofs (for every key a `Delivers:` line names, if it can be tested): a test whose name starts with the key, in your published test form; a scenario file that lists the keys it proves; or, for a key only the field can prove, the quality check that names it. Two checks: in CI, from the working tree, fail on a proof that names an unknown key; at the release sweep, from the history, fail on a delivered key with no proof. Keys that can't be tested (a decision, a term) need none.

## Releases and the sweep (invariant 7)

- In a code project, a release is a version tag. Its parent is the tag before it; the first names none. The changes list may be generated from the merge commits' trailers between the two tags. A release cut before you adopted names no keys.
- "Every citation" means the files and commit messages on your default branch at the release. Branch commits and pull-request pages are outside it: the merge commit carries what counts.
- The script is yours to write; the list above is its specification.
