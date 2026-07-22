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
