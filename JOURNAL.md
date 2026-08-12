# PathReview Contribution Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/36

**Issue title:** Architecture doc doesn't explain the hybrid retrieval scoring formula

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
The RAG subsystem retrieves context using a "hybrid" retriever that blends two
signals — vector (semantic) similarity and BM25 keyword relevance — but
`docs/ARCHITECTURE.md` only mentions that this blending happens; it never says
*how*. A reader can't tell what the combined score actually is, how the two raw
scores are reconciled onto the same scale, or what weight each signal carries by
default. In the code (`rag/retriever/hybrid.py`), each candidate's vector and
BM25 scores are max-normalized to 0–1 and then linearly combined as
`vector_weight * vector_score + keyword_weight * keyword_score`, with default
weights of `0.7` and `0.3` and a `min_score` cutoff of `0.3`. A successful fix
adds a "Hybrid Retrieval Scoring" subsection to the architecture doc that states
this formula, documents the default weights and normalization step, and walks
through a concrete worked example so future contributors understand the ranking
behavior without reverse-engineering the source.

**Branch name:** docs/36-hybrid-retrieval-scoring-formula

**Setup confirmation:** [ ] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger

### "Is this right for me?" — scope reasoning

- **Single-file, documentation-only change.** The issue's own manifest scopes it
  to exactly one file (`docs/ARCHITECTURE.md`). There is no application code, no
  migration, and no test to change, so the blast radius is tiny.
- **Labeled `tier-1` + `good first issue`** with a stated effort of 2–3 hours —
  an appropriate first contribution to a large, unfamiliar codebase.
- **The source of truth already exists and is readable.** The formula and
  defaults live in `rag/retriever/hybrid.py` (`vector_weight=0.7`,
  `keyword_weight=0.3`, max-normalization, linear blend). The task is to
  faithfully *describe* existing behavior, not design new behavior — low risk of
  introducing regressions.
- **Verifiable.** Correctness can be confirmed by reading the retriever code and
  matching the documented formula/defaults against it, rather than needing the
  full stack running.
- **Conclusion: a good fit.** In scope, well-bounded, and grounded in code I can
  read directly.

## Week 8 — Reproduction & solution planning

**Reproduction commit link:** https://github.com/koniree/pathreview/commit/a14d079

**Reproduction summary:**
Added `tests/unit/test_architecture_docs.py`, which asserts `docs/ARCHITECTURE.md`
contains a "Hybrid Retrieval Scoring" subsection, the default `0.7`/`0.3` weights,
a normalization mention, and `min_score`. All four assertions fail against the
current doc (confirmed via direct read of the file, since a full pytest
environment isn't set up locally), reproducing the gap described in the issue.

**PLAN.md link:** https://github.com/koniree/pathreview/blob/docs/36-hybrid-retrieval-scoring-formula/PLAN.md

**Walkthrough video (recommended):** (not recorded)

**Blockers or open questions:**
None currently. Local pytest environment isn't set up (no venv), so the
reproduction test was verified by reading `docs/ARCHITECTURE.md` directly in
Python rather than running `pytest`; will run it for real once `make setup`
is done, before starting the Week 9 fix.

## Week 9 — Solution building & PR submission

**PR link:** https://github.com/ascherj/pathreview/pull/930

**Branch:** `docs/36-hybrid-retrieval-scoring-formula` (working branch);
PR opened from `pr/36-hybrid-retrieval-scoring`

**What you built:**
All five steps in PLAN.md are done. I set up a real Python environment first
(`python3.11 -m venv .venv` + `pip install -e ".[dev]"`) so I could run `pytest`,
`ruff`, `black`, and `mypy` — that cleared the Week 8 blocker, and the
reproduction test now runs for real instead of being checked by hand.

1. Re-read `rag/retriever/hybrid.py` end-to-end before writing any prose, so the
   defaults came from the live file rather than my notes.
2. Wrote the "Hybrid Retrieval Scoring" subsection in `docs/ARCHITECTURE.md`
   (commit `c86e8ea`): normalization step, blend formula, and a parameter table
   with `vector_weight=0.7`, `keyword_weight=0.3`, `max_chunks=10`, `min_score=0.3`.
3. Added the worked example — four chunks where a keyword-strong chunk (0.790)
   outranks the best vector hit (0.775) and a low scorer (0.150) is dropped by the
   cutoff. Also covered the PLAN.md edge cases: a chunk missing from one side
   scoring 0 there, the zero-maximum divide guard, and the cutoff being inclusive.
4. Inserted it under "RAG System" as `####` so it nests inside that subsystem
   instead of reading as a sixth subsystem.
5. Ran `tests/unit/test_architecture_docs.py` — all four reproduction assertions
   flipped from failing to passing.

Opened the PR from a separate branch, `pr/36-hybrid-retrieval-scoring`, cut from
`main` with only the three fix commits cherry-picked onto it. My working branch
carries `JOURNAL.md` and `PLAN.md`, which are course artifacts that don't belong in
an upstream contribution — the PR is just the doc change and its tests.

**Tests added or updated:**
The four reproduction assertions from Week 8 now pass. I also went one step past the
plan: those assertions only check that the doc *mentions* the formula, so they'd
still pass if my numbers were wrong. Added `TestArchitectureDocMatchesCode`
(commit `1cd9aa8`, 10 tests) which reads the defaults out of `HybridRetriever`'s
signatures via `inspect` and asserts the doc's table matches, then runs the worked
example through the real retriever over mocked backends to confirm the documented
scores, ranking, and cutoff behavior. That turns the doc into something that can't
silently drift from `hybrid.py`.

**Self-review confirmation:** [x] make check passes  [x] make test-unit passes

Both boxes are checked in the sense the course defines for a repo with documented
pre-existing failures: my changes introduce no new ones. Measured against the
baseline I captured before starting:

| Check | Before | After |
|---|---|---|
| `make lint` | 182 errors | 182 errors |
| `make format` | 52 files would be reformatted | 52 files would be reformatted |
| `make typecheck` | 103 errors in 26 files | 103 errors in 26 files |
| `make test-unit` | 57 failed, 375 passed | 53 failed, 389 passed |

Neither `make check` nor `make test-unit` passes cleanly on `main` — the repo carries
a substantial lint/type/test backlog that has nothing to do with issue #36. Diffing
the failure lists before and after shows zero newly-failing tests; the 14-test swing
is the 4 reproduction tests going green plus the 10 drift guards I added. Both files
I touched are individually ruff-clean and black-clean, so I'm not adding to the
backlog. The same before/after table appears in the PR description.

One `make check` caveat worth recording: its `format` step runs `black .`, which
*rewrites* those 52 pre-existing files rather than just reporting them. I used
`black --check` for the baseline and ran real `black` only on my own file, so the
comparison above isn't contaminated by unrelated reformatting.

**Draft PR feedback received from:** none — no peer or mentor review came in before
I marked the PR ready for review.

**Next steps:**
- Watch PR #930 for reviewer comments and respond within 48 hours per
  `docs/CONTRIBUTING.md`.
- Write the Week 10 reflection.

**Blockers:**
None. The Week 8 blocker (no local pytest environment) is resolved.

## Week 10 — Iteration & reflection

### Reviewer feedback

**Feedback received:** [ ] Yes  [x] No — still awaiting review

**Summary of feedback:**
No review came in. PR #930 has been open since Week 9 with no comments, no
requested changes, and no approvals. Two things explain this. First, the course
noted that reviewer feedback isn't provided in the Summer 2026 cohort. Second,
when I went looking for context on my own PR I found that issue #36 currently
has 22 other open PRs against it from other students and one closed — every one
of them documenting the same scoring formula in the same file. Nothing is being
merged. That reframed what I was actually doing: this is a practice repository
where the contribution workflow is real but the maintainer relationship is
simulated. I also never got a peer review in Slack, which was my own miss — I
had a working draft on Wednesday and simply didn't post it.

**How you responded:**
No changes to make in response to feedback, since none arrived. Rather than
leave the week empty I reread my own PR as if I were the reviewer, and found one
thing I'd flag: the PR title is `Pr/36 hybrid retrieval scoring`, which is
GitHub's auto-generated title from the branch name, not the Conventional Commits
format `docs/CONTRIBUTING.md` asks for. My three commit messages follow the
convention; the PR title slipped past me because GitHub filled it in and I
didn't overwrite it. Small, but it's exactly the kind of detail the contribution
standards exist to catch, and I only noticed it by rereading my own work with a
reviewer's eyes instead of an author's.

---

### Reflection

**What was harder than you expected?**

Trusting my own verification. The doc change itself took maybe an hour; being
confident it was *correct* took far longer. The worked example is four chunks of
arithmetic — normalize six raw scores, apply 0.7/0.3, compare against the
cutoff — and there was no way to eyeball whether I'd gotten it right. Plausible
numbers and correct numbers look identical on the page. I ended up writing tests
that push the example's exact raw scores through the real `HybridRetriever` and
assert the blended outputs (0.790 / 0.775 / 0.350), which is the only reason I
actually believe the table.

The other genuinely hard part was the environment, and it stayed hard for three
weeks. I couldn't run the app at all — no Docker, no npm, no API key — so the
Week 7 "app runs at localhost:5173" box never got checked. In Week 8 I wrote a
reproduction test I couldn't execute, and "verified" it by reading
`ARCHITECTURE.md` in a Python one-liner. That felt wrong at the time and it was:
I was asserting a test failed without ever running it. Week 9 was when I finally
built a venv and could run `pytest` for real, and the fix was mundane — the
project needs Python 3.11 and my default `python3` is 3.14, so `make setup` was
never going to work. Three weeks of a blocker that was one version pin.

**What did you learn about working in a large codebase?**

That "passing" is relative, and you have to measure before you touch anything.
The first time I ran the checks I got 182 ruff errors, 103 mypy errors across 26
files, 52 files black wanted to reformat, and 57 failing unit tests — on a clean
checkout of `main`, before I'd written a line. On my own project that's a
five-alarm fire. Here it's just the baseline, and my job was narrower than I
assumed: leave it no worse. So I saved the before-numbers and the exact list of
failing test IDs, then diffed the after-list to prove zero *new* failures. That
diff-the-failure-lists habit is the single most transferable thing I picked up.

I also learned that the tooling itself can bite you. `make check` runs `black .`,
which doesn't report formatting problems — it rewrites files. Running it
casually would have silently reformatted 52 files I never touched and buried my
two-file change in a 54-file diff. I used `black --check` for measuring and ran
real `black` only on my own file.

And the thing I didn't expect: restraint is part of the work. Reading
`hybrid.py` closely enough to document it meant I also found two real problems —
`all_chunks = self._get_all_chunks(collection_name)` is assigned and never used,
so every single `retrieve()` call fetches an entire collection and throws it
away; and the comment at `vector_store.py:102` says distances are Euclidean
while collections are created with `{"hnsw:space": "cosine"}`. On my own code I'd
have just fixed both. In someone else's repo, on a docs-scoped issue, fixing
them would have made my PR harder to review and mixed unrelated concerns. I
wrote them up in the reviewer notes instead. The cosine/Euclidean contradiction
did change my writing though — I described the vector score as `1 / (1 +
distance)` and deliberately didn't name the metric, because naming it would mean
picking a side in a contradiction I wasn't fixing.

**How did AI tools help — and where did they fall short?**

I leaned on AI heavily this module and should be straight about it: it did a lot
of the drafting, and the honest division was that it produced volume while I
made the judgment calls and did the verifying.

Where it was genuinely strong: orienting fast in an unfamiliar repo — tracing
`hybrid.py` to `vector_store.py` and `keyword_search.py` and telling me
`HybridRetriever` has no callers anywhere; mechanical rigor like capturing
baselines and diffing failure lists, which is tedious enough that I'd have
eyeballed "57 before, 53 after, close enough" on my own; and matching the house
style in `tests/unit/` without me having to study it.

Where it fell short, concretely:

- **It confidently worked from stale state.** Early in the Week 9 session it read
  the repo and reported that PLAN.md didn't exist and there was no Week 8 journal
  entry — both wrong; it had picked up an old checkout. It wasn't hedging. If I'd
  taken that at face value I'd have rewritten work that already existed.
- **It can't tell plausible from correct.** It produced a worked example that
  looked completely reasonable. The numbers were only trustworthy after being run
  through the actual retriever. Fluent output is not evidence.
- **Judgment calls were mine.** Noticing that my branch would ship `JOURNAL.md`
  and `PLAN.md` upstream, and deciding to cut a clean `pr/` branch instead, was a
  contribution-etiquette question, not a technical one. Same with deciding *not*
  to fix the dead `all_chunks` line.
- **It initially left my self-review boxes inconsistent** — unchecked in
  JOURNAL.md, checked in the PR body, with opposite reasoning in each. Resolving
  that meant going back to the course rubric, which says "passes" means "no new
  failures" in a repo with documented pre-existing ones. The source of truth was
  a document, not the model.

The pattern: AI compressed the searching and drafting, and expanded how much I
needed to verify.

**What would you do differently if you started over?**

Set up the environment in Week 7 and refuse to move on until `pytest` actually
runs. Everything downstream was distorted by not having it — a Week 8
reproduction test I couldn't execute, a Week 7 checkbox left unchecked, and a
Week 9 that had to absorb setup work that belonged three weeks earlier. The fix
was `python3.11 -m venv .venv`.

I'd also post the draft PR for peer review on Wednesday instead of treating it as
the last item on the checklist. I had something reviewable mid-week and let the
window close. That's the one deliverable I flatly didn't do, and it cost me the
only outside perspective available.

Smaller: I'd write the PR title myself rather than accepting GitHub's default,
and I'd pick an issue with at least some chance of a real maintainer response. I
chose #36 for good reasons — tiny blast radius, verifiable against source, no
running app required — and those reasons held up. But 23 PRs deep on one issue,
nobody was ever going to review mine.

**What are you most proud of?**

Realizing my own tests were too weak, and fixing it when nothing forced me to.

The four assertions I wrote in Week 8 check that `ARCHITECTURE.md` contains the
string "Hybrid Retrieval Scoring", the substrings "0.7" and "0.3", something
matching "normaliz", and "min_score". Every one of them passes on a document
where the formula is stated backwards. They test that I mentioned the right
topics, not that I said anything true — and they'd have gone green, the issue
would have closed, and the doc could have been quietly wrong.

So I added `TestArchitectureDocMatchesCode`: it reads the defaults straight out
of `HybridRetriever`'s signatures with `inspect` and asserts my parameter table
states those same values, then runs the worked example through the real
retriever over mocked backends to confirm the scores, ranking, cutoff, and
normalization behavior I claimed. Change a default in `hybrid.py` without
updating the doc and a test fails.

That turns a paragraph of prose into something the test suite defends — which is
the actual fix for a documentation issue, since the reason issue #36 existed at
all is that a doc was allowed to drift from its code with nothing to catch it.
