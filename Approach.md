# Approach

Ferrule transforms a C library into bindings in four stages: a layered static
analysis (L0-L2), an evidenced capability specification, a fail-safe policy, and
thin per-protocol emitters sharing one enforcement point.

## The capability specification

Every inferred fact is *evidenced*: it carries the analysis layer that produced
it, a confidence score in [0,1], and a flag for whether it was behaviorally
confirmed against the compiled `.so`. Each parameter has a **role** (scalar,
string, array, length_of, buffer, handle, out_handle, opaque) and an **intent**
(in, out, inout). Each function has a **lifecycle** relating it to a handle type
(creates, uses, destroys) and, where relevant, an **owner** (caller, library).
The vocabulary is deliberately minimal: just enough to decide whether a function
can be exposed safely and how to marshal it.

## The pipeline

- **L0, signature extraction.** libclang, with canonical typedef resolution and
  header-scoping so a library's own declarations are analyzed, not the libc it
  transitively includes. A non-`const char*` is treated as a writable buffer, not
  a string, because binding it immutably while C writes through it is corruption.
- **L1, const-ness to intent.** `const T*` is read-only (in); non-`const T*`
  defaults to out, pending refinement.
- **L2, idiom analysis.** Def-use (a pointer read before written is really in);
  array/length pairing (loop-bound or adjacency evidence, via AST pattern
  matching, not a full CFG); handle lifecycle; ownership (see
  [[Ownership Inference](https://claude.ai/chat/Ownership-Inference)](Ownership-Inference)); and the out-parameter-handle idiom
  (`int f(..., T **out)`).
- **Fusion.** Per-layer facts merge; agreement compounds confidence, conflict is
  recorded rather than silently resolved.
- **Behavioral verification.** Inferred out/inout writes are confirmed by calling
  the real `.so`. The probe uses fixed sentinel values, never fuzzing and never
  uninitialized memory; it only probes all-scalar signatures (so a synthetic
  value can never be dereferenced into a crash), and it never invokes a function
  with no out-parameter to confirm (such a call could only trigger side effects,
  which for a stateful library can be destructive).

## The fail-safe threshold

One policy decision, `check_exposable`, gates every function. A function is
**refused**, with a stated reason, if any parameter is opaque (unresolved
pointer, callback, writable buffer), if it returns a raw `void*` that is not a
managed handle, or if a safety-relevant fact is below its confidence threshold
and was not verified. Refusal is the default response to uncertainty, and every
refusal is attributable to a specific gap, which makes the refused set
interpretable rather than a residue.

## Protocol-agnostic emitters

A **core** holds marshalling, the handle table, and ownership enforcement.
**Emitters** (MCP, Python, gRPC) are thin adapters mapping the core's neutral
capabilities into one protocol's type system; none contains safety logic. The
decision of *what* is safe to expose is made once, upstream of all of them.