## Solution plan

**Issue:** [Architecture doc doesn't explain the hybrid retrieval scoring formula](https://github.com/ascherj/pathreview/issues/36)

### Understand

**Expected behavior:** `docs/ARCHITECTURE.md` should let a contributor answer,
without opening `rag/retriever/hybrid.py`, three questions: (1) how are the raw
vector and BM25 scores put on the same scale, (2) how are the two scaled scores
combined into one ranking score, and (3) what are the default weights and
cutoff.

**Actual behavior:** The RAG System subsection (`docs/ARCHITECTURE.md`, line
60) only says "Hybrid retrieval (vector similarity + BM25 keyword) fetches
relevant context" — one sentence, no formula, no weights, no example. This is
not a code bug; it's a doc-completeness gap. The root cause is that the
subsection was written to describe *that* two signals are blended, but was
never updated with the *mechanics* from `hybrid.py` (`HybridRetriever.retrieve`,
lines 28–104): each side's raw scores are max-normalized to 0–1
(`vector_score / vector_scores_max`, `keyword_score / keyword_scores_max`,
lines 58–76), then combined as
`vector_weight * vector_score + keyword_weight * keyword_score` (lines 78–81),
with constructor defaults `vector_weight=0.7`, `keyword_weight=0.3`
(line 14) and a `retrieve()` default `min_score=0.3` (line 29) that drops
anything below that blended score before sorting and truncating to
`max_chunks` (lines 93–97).

### Map

- `docs/ARCHITECTURE.md` — primary file to change. Add a "Hybrid Retrieval
  Scoring" subsection under "RAG System" (after line 60) with the formula,
  default weights/cutoff, the normalization step, and a worked numeric
  example.
- `rag/retriever/hybrid.py` — source of truth only, read-only. Re-check
  `HybridRetriever.__init__` (lines 13–26) and `retrieve()` (lines 28–104) for
  exact variable names/values before finalizing doc wording, so the doc and
  code can't drift.
- `tests/unit/test_architecture_docs.py` — reproduction test added this week
  (asserts the doc contains "Hybrid Retrieval Scoring", the `0.7`/`0.3`
  defaults, a normalization mention, and `min_score`). No code change needed
  here; it should flip from failing to passing once the doc subsection lands.

### Plan

1. Re-read `rag/retriever/hybrid.py` end-to-end one more time immediately
   before writing prose, to pull exact defaults/line behavior rather than
   relying on notes (avoid transcribing a stale number).
2. Draft the "Hybrid Retrieval Scoring" subsection: one paragraph on why two
   signals are blended, the normalization step, the blend formula, and the
   default weights/`min_score` cutoff — matching the existing doc's tone and
   heading level (`###` under "Subsystem Details" → "RAG System").
3. Add a concrete worked example: pick small round numbers (e.g. a chunk with
   raw vector score 0.42 out of a max of 0.6, raw BM25 score 3.1 out of a max
   of 8.0) and walk through normalization → weighting → blended score →
   pass/fail against `min_score=0.3`.
4. Insert the subsection into `docs/ARCHITECTURE.md` directly after the
   existing one-line "RAG System" description (currently line 60), keeping
   the rest of the file untouched.
5. Run `tests/unit/test_architecture_docs.py` to confirm all four assertions
   now pass, and proofread the new subsection against `hybrid.py` line-by-line
   for any numeric or terminology mismatch.

### Inputs & outputs

- **Input:** the existing `docs/ARCHITECTURE.md` file and the current
  behavior of `rag/retriever/hybrid.py` (not modified).
- **Output:** an updated `docs/ARCHITECTURE.md` with a new "Hybrid Retrieval
  Scoring" subsection; no other files change except the reproduction test
  flipping from red to green.

### Risks & unknowns

- **Numeric drift risk:** if I paraphrase from memory/notes instead of the
  live file, the doc could state weights or the cutoff incorrectly. Mitigated
  by re-reading `rag/retriever/hybrid.py` right before writing (step 1) and
  re-checking after (step 5).
- **`HybridRetriever` currently has no callers in the codebase** (confirmed
  via search — it's not instantiated anywhere outside its own module), so
  there's no integration test or running code path to sanity-check the
  documented behavior against; the test file and direct code reading are the
  only verification available.
- **Worked example correctness:** a hand-computed example is easy to get
  subtly wrong (e.g. forgetting a chunk absent from one side scores 0 on that
  side, per lines 66–67 of `hybrid.py`). Need to compute it once by hand and
  double-check against the actual `for chunk_id in all_ids` loop logic
  (lines 65–90) rather than inventing numbers that look plausible.
- **Scope creep:** tempting to also document `keyword_search.py`'s BM25
  internals or `_get_all_chunks`, but the issue is scoped to the scoring
  formula only — staying within `docs/ARCHITECTURE.md` and the blend/weights/
  cutoff keeps the change reviewable.

### Edge cases

- A chunk that only has a vector-search hit (no BM25 match), or vice versa —
  the doc should note it still gets a blended score with the missing side
  treated as 0 (lines 66–67, 73).
- The case where `vector_scores_max` or `keyword_scores_max` is 0 (e.g. no
  results at all on one side) — `hybrid.py` guards this with `if
  vector_scores_max > 0 else 0` (lines 70, 76), which the doc's worked example
  or a short note should mention so a reader doesn't assume a divide-by-zero.
- Boundary case at exactly `min_score = 0.3` — the filter is `>= min_score`
  (line 93), so a chunk scoring exactly 0.3 is kept, not dropped; worth a
  one-line callout since "cutoff" language can misleadingly imply strict `>`.
