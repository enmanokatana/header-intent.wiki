# Evaluation
 
Ferrule was evaluated in two stages: **development** libraries it was built
against interactively (cJSON, SQLite), and **held-out** libraries the frozen
analysis was run on without per-library tuning (zlib, libpng, libpq, libgit2).
 
Versions: cJSON 1.7.19, SQLite 3.45.1, zlib 1.3, libpng 1.6.43,
libpq (PostgreSQL) 16.15, libgit2 1.7.2.
 
## Coverage and lifecycle recovery
 
| Library | Idiom | Bound/Total | Lifecycle verdicts |
|---|---|---|---|
| zlib | caller-allocated state | 21/81 | 0 (correct: no library handle) |
| libpng | return-handle + callbacks | 154/246 | 219 (6 creates, 6 destroys, 207 uses) |
| libpq | opaque context handle | 121/165 | 138 |
| libgit2 | reference-counted | 30/834 (type-level only) | 0 (type-level only) |
 
The libpng "Lifecycle" denominator is the handle-touching subset, not the whole
API: 219 of 246 functions received a verdict, and the 27 without one are pure
computational helpers (`png_get_uint_32` and similar) that correctly receive
none.
 
## The source-analysis before/after (libpq)
 
Run on libpq with only its header and `.so`, Ferrule produces **0** lifecycle
verdicts. Adding source analysis, on the identical library, produces **138**.
Header, symbols, and policy are held constant, so the delta is attributable
solely to the source-level layer, a controlled isolation of what source analysis
contributes.
 
## Defect catalog
 
Across the evaluation, 15 analyzer defects surfaced, 7 of them exploitable
memory-safety errors. On cJSON alone: 7 defects (4 memory-safety) plus a
parser-truncation failure. On SQLite: a new binding idiom needed (OUT_HANDLE),
camelCase allocator names unrecognized, a context-argument deallocator misread,
a multi-hop destructor missed, a verification probe with a destructive global
side effect. The held-out expansion surfaced two more: libpq's cross-type free
misread as destroying the connection (a use-after-free-class misclassification
neither original library exposed), and a pointer-to-scalar type the ctype
registry did not name.
 
The asymmetry across the catalog is the headline: cJSON's defects were balanced
between too-conservative and unsafe; the held-out libraries' were almost all
too-conservative (the fail-safe direction), with the two dangerous ones both
*caught*, one by end-to-end testing, one by the breadth expansion, and both now
pinned by regression tests. Expanding the pool did not merely add coverage
numbers; it found real bugs a two-library evaluation could not.
 
## Reproducing
 
```bash
sudo bash eval/setup_libs.sh
bash eval/run_eval.sh
python3 eval/aggregate.py eval_results/*/spec.yaml
```
 
Some libraries need build-generated headers before their source parses
(`pg_config_paths.h` for libpq, `git2_features.h` for libgit2); `eval/`
documents the per-library setup.