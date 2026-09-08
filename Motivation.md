# Motivation

## The intent gap

Binding a C library to a higher-level runtime is solved at the level of *types*:
`ctypes`, `cffi`, SWIG, and Clang-AST code generators all turn a header into a
syntactically correct wrapper. It is not solved at the level of *intent*.

Consider two cJSON functions with identical signatures:

```c
cJSON *cJSON_Parse(const char *value);
cJSON *cJSON_GetObjectItem(const cJSON *object, const char *string);
```

`cJSON_Parse` allocates a tree the caller must free. `cJSON_GetObjectItem`
returns a pointer *into* a tree the caller already owns; freeing it corrupts the
heap. Nothing in either signature distinguishes them, so a type-directed
generator treats them identically and gets one of them silently wrong.

The gap recurs in forms unrelated to ownership:

- a non-`const char*` may be a writable output buffer, not an input string;
- an `int` next to a pointer is often that pointer's length, not a scalar;
- a `T**` parameter may exist to hand back a freshly allocated handle, as in
  `sqlite3_open(path, &db)`.

None of these is exotic; all are standard C. None survives a signature-only
binding.

## Why existing tools do not close it

**Manual annotation** (SWIG interface files, Shroud YAML, Microsoft SAL) can
express the intent precisely, but it is a second artifact, written by a human who
understood the memory model, and decoupled from the source, so it drifts as the
library evolves. **Naive generation** (bare `ctypes`/`cffi`) needs no human and no
artifact but is unsafe by construction: it exposes the ABI without modeling
ownership, so nothing stops a caller from double-freeing a borrowed pointer.

Neither infers intent from the one artifact guaranteed to be authoritative and
current: the library's own source.

## Ferrule's position

Infer the intent from the source, attach evidence and a confidence score to every
inferred fact, and **fail safe**: refuse any function whose safety cannot be
established rather than bind it on a guess. The goal is not completeness, static
ownership inference is undecidable in general, but to *know when the analysis does
not know*, and prefer an unbound function with a stated reason over an unsafe
binding.