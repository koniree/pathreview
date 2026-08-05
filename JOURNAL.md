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

**PR link:** _(to be filled Sunday, once the draft is marked ready for review)_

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

**Draft PR feedback received from:** _(to be filled Sunday)_

**Next steps:**
- Post the draft PR in the cohort Slack channel and ask for a peer review.
- Address the feedback I agree with, then mark the PR ready for review.
- Fill in the PR link and reviewer above on Sunday.

**Blockers:**
None. The Week 8 blocker (no local pytest environment) is resolved.
