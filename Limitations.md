# Limitations

Stated plainly, because the fail-safe design's credibility rests on being honest
about where it stops.

## Analysis requires a parseable translation unit

Source-level analysis (ownership, lifecycle) needs the implementation to parse as
a single libclang translation unit. A library shipped as an amalgamation (cJSON,
SQLite) satisfies this directly. A multi-file library must be coalesced, Ferrule
supports `--source-dir` to analyze many files and merge facts, but files that
depend on build-generated headers (`pg_config_paths.h`, `git2_features.h`) must
have those headers generated first by running the library's configure step. A
library whose source cannot be made to parse cleanly falls back to type-level
inference, which recovers signatures but no ownership.

## Analysis time scales with call-graph size

Analysis time is dominated not by the number of exported functions but by the
size and connectivity of the internal call graph the fixed point traverses.
Multi-file libraries of comparable source size cluster near 90-100 s regardless
of function count; a large single-translation-unit amalgamation (SQLite, ~250k
lines) takes roughly 28 minutes. The fixed point terminates (capped iterations,
never reached in practice), so growth is super-linear in call-graph size, not
divergent. Analysis is a one-time offline build step, but an incremental
per-file formulation that merges fixed points across translation units is the
clearest outstanding engineering improvement.

## Forwarding is not path-sensitive

The lifecycle-forwarding fixed point promotes a function to `destroys` if a
callee it forwards its handle to is a same-type destructor. It cannot distinguish
*unconditional* destruction from destruction on an *error path only*. On libpng,
several repeatable read functions (`png_read_row` and the read family) reach a
same-type cleanup path on error and are consequently over-classified as
destructors. Distinguishing the two would require control-flow (path) sensitivity
the analysis does not yet have.

## Idioms outside the handle model

Caller-allocated state (zlib's `z_stream`) and reference counting (libgit2) are
not modeled by the create/use/destroy handle vocabulary. Ferrule refuses them
rather than mismodeling them, which is safe, but means their functions are not
bound through the ownership path.

## Scope of the safety property

Ferrule enforces the ownership property (a borrowed handle is never freed) and
the exposability policy. It does not enforce correct call ordering between
functions, thread-safety contracts, or value-range preconditions, all real parts
of many C API contracts, but outside the memory-intent model presented here.

## Evaluation scope

Six libraries spanning five idioms show the generalization gap exists and
recurs, but this is not a statistically controlled sample drawn at random. We
claim existence and recurrence, not a rate: misfiring is common and
library-specific enough that each new library met surfaced one, but a library
with conventions further still than these could break heuristics all six happened
to share.