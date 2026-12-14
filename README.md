# MarketLens — Smart Marketplace Search & Real-Time Analytics (CO1 + CO2 + CO3)

This is the continued MarketLens project. CO1 and CO2 remain in the same application; CO3 adds a new **CO3 · Probabilistic structures** workspace using the same product-marketplace context. The project runs locally in a browser and requires no backend, Python, Node.js, package installation, or API key.

## Run the project
1. Extract the ZIP file.
2. Open the `smart-marketplace-search` folder.
3. Double-click `index.html`, or open it with VS Code Live Server.
4. Use a modern browser such as Chrome or Edge.
5. Use the left navigation to open Overview, CO1, CO2, or CO3 experiments.

## CO1 — Baseline algorithm engineering
The original catalogue, linear-search lab, analytics, computational cost models, and reproducibility page are retained from the supplied CO1+CO2 package.

## CO2 — Advanced data structures (Sessions 7–12)
- **L7:** Fenwick point updates/range sums and lazy segment-tree range add/range sum, checked against a naive array.
- **L8:** Path-copying persistent segment-tree snapshots; historical versions remain queryable.
- **L9:** Suffix array and LCP substring search. Uses direct suffix sorting for clarity, not DC3.
- **L10:** Suffix automaton with states, transitions, suffix links and clones.
- **L11:** Heavy-light decomposition path sums with a naive oracle; guided forest cut/link validation rejects cycle-forming links. It is not a full link-cut tree.
- **L12:** Mo's algorithm for offline distinct counts and square-root block range sums.

## CO3 — Probabilistic data structures (Sessions 13–18)
- **L13:** Bloom filter sizing, double-hash bit positions, membership tests and observed false-positive rate. The UI explains scalable, counting and cuckoo-filter variants and why ordinary Bloom bits cannot safely be cleared for deletion.
- **L14:** HyperLogLog register estimator, small-range correction, exact-set comparison, relative error and memory discussion. Uses a compact 32-bit teaching hash.
- **L15:** Count-Min Sketch with width/depth selected from epsilon/delta; compares the point estimate with exact frequency and explains one-sided error for nonnegative updates.
- **L16:** Weighted-centroid quantile demonstration for p50/p95/p99, compared with exact quantiles at a selected compression setting. This is an educational t-digest-style approximation, not a full production t-digest implementation or a strict error guarantee.
- **L17:** MinHash signatures and LSH banding for candidate generation, exact Jaccard verification, plus SimHash Hamming-distance candidates. SimHash distance is not treated as Jaccard similarity.
- **L18:** Misra–Gries and Space-Saving bounded counters compared with exact top-frequency ranking.

## Scope and interpretation
These are browser-based teaching implementations for the CO3 handout's experiments. Probabilistic structures may return approximate results; the UI labels estimates and compares against exact small-fixture oracles where possible. The simplified centroid quantile routine illustrates compression but should not be presented as a full t-digest library. Counting/scalable Bloom and cuckoo filter variants are explained as guided design traces; the executable membership prefilter is the standard Bloom filter. All experiments use sample data entered in the browser; refreshing resets their in-memory state.

## Suggested session artifacts
Use the CO2 and CO3 checklists to record the fixture, parameters, expected versus observed result, and your individual explanation for L07_T07 through L18_T18. For CO3, vary Bloom filter load, HLL precision, Count-Min epsilon/delta, digest compression, similarity threshold and heavy-hitter counter capacity; retain the displayed error/space comparisons in your report.

## Files
- `index.html` — integrated CO1 + CO2 + CO3 interface
- `app.js` — catalogue logic and interactive algorithm implementations
- `styles.css` — responsive dashboard styles
- `README.md` — setup and implementation notes
