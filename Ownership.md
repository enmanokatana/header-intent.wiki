# Ownership Inference

Ownership is the most consequential inference, because it decides whether a
returned pointer may be freed by the caller. For a function returning `T*`,
Ferrule classifies the *origin* of the returned expression and applies fixed
rules.

## The rules

1. Origin is an **allocation** (`malloc`/`calloc`/an allocator-named function,
   including a function-pointer hook) → **owner = caller**.
2. Origin is a **parameter**, directly or via a traversal rooted in it → **owner
   = library** (borrowed).
3. Pointer is **allocated here but escapes** into another call that takes
   ownership → **owner = library**.
4. Origin is a **call to another function** → propagate that function's verdict.
5. **Unresolved** → **owner = library** (fail-safe).

Because rule 4 makes verdicts mutually dependent, they are computed as a
**fixed point** over the call graph: iterate until nothing changes. This resolves
multi-hop chains a single pass would miss, an allocation several wrappers deep, or
a destructor like SQLite's `sqlite3_close` that frees only through a two-hop
internal chain. A function with several `return`s takes the highest-priority
verdict across all of them, so an early `return NULL` guard cannot mask the real
path.

## Why the rule-5 asymmetry

Guessing *borrowed* when a pointer is really owned leaks memory. Guessing *owned*
when it is really borrowed double-frees and corrupts the heap. Ferrule always
errs toward the leak. The cost is not a leak in the common case: a borrowed
verdict is correct whenever the library retains ownership, and the caller simply
never frees what it never owned. A leak arises only when a genuine ownership-
*transfer* function is misclassified as borrowed. The fail-safe thus converts a
class of heap-corruption bugs into a strictly smaller class of leaks confined to
transfer functions.

## Lineage

The origin classification is a lightweight, source-local points-to analysis in
the tradition of Andersen and Steensgaard, specialized to one question, the
provenance of a returned pointer, rather than a whole-program alias graph. The
owned-versus-borrowed distinction is the one Boyland's alias-burying analysis
draws for unique references; Ferrule recovers it retrospectively from C source
rather than requiring it as a language annotation.

## Runtime enforcement

Static inference is inert without enforcement. A **handle table** records, per
handle, whether it is owned or borrowed, and the ownership check runs *before*
any call into C:

```
if not table.is_owned(handle):
    refuse("handle is BORROWED; freeing it would double-free")
```

Checking before rather than after the C call is not incidental: an earlier design
that checked after invoking the destructor produced, against a real library, an
actual `double free detected` abort. The table also keeps the runtime's view of
liveness synchronized with the library's behavior in both directions, a handle
the library has genuinely freed but the table believes live is a latent
use-after-free, the inverse failure the check prevents.