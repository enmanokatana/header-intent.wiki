# Ferrule Wiki

Ferrule infers memory-ownership intent from C source and generates safe,
multi-protocol bindings from it. This wiki documents the research behind the
tool; for installation and usage, see the repository [[README](https://claude.ai/blob/main/README.md)](../../blob/main/README.md).

## Pages

- **[[Motivation](https://claude.ai/chat/Motivation)](Motivation)**, why C type signatures are not enough, and why
  existing binding generators get ownership wrong.
- **[[Approach](https://claude.ai/chat/Approach)](Approach)**, the layered inference pipeline, the capability
  specification, and the fail-safe policy.
- **[[Ownership Inference](https://claude.ai/chat/Ownership-Inference)](Ownership-Inference)**, the origin-classification
  rules, the fixed-point call-graph resolution, and runtime enforcement.
- **[[Handle Idiom Taxonomy](https://claude.ai/chat/Handle-Idiom-Taxonomy)](Handle-Idiom-Taxonomy)**, the distinct
  handle-management conventions found across real C libraries and how each is
  modeled or refused.
- **[[Evaluation](https://claude.ai/chat/Evaluation)](Evaluation)**, the six-library study: coverage, the
  source-analysis before/after, and the defect catalog.
- **[[Limitations](https://claude.ai/chat/Limitations)](Limitations)**, where the analysis stops, honestly.
- **[[Paper](https://claude.ai/chat/Paper)](Paper)**, the accompanying publication and how to cite it.

## The one-paragraph summary

A C signature says a function returns `cJSON *`; it does not say whether the
caller must free that pointer (`cJSON_Parse`) or must not (`cJSON_GetObjectItem`),
and freeing the wrong one corrupts the heap. Ferrule recovers this missing intent
by analyzing the library's own source, records it as an evidenced,
confidence-scored specification, and refuses to bind any function whose safety it
cannot establish. From that one specification it derives bindings for several
protocols, with ownership safety enforced once in a shared core rather than
re-implemented per protocol. Evaluated across six stylistically diverse
libraries, the recurring finding is that binding-safety heuristics validated on
one library misfire on the next; the fail-safe design is what makes that
survivable.