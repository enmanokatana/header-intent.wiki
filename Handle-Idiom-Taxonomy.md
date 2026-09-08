<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Handle Idiom Taxonomy</h1>
<p>Running Ferrule across six stylistically diverse libraries surfaced several
<em>distinct</em> conventions for how a C library manages handles. This taxonomy is a
research result in its own right: it maps the idiom space, and for each idiom,
whether Ferrule models it or correctly refuses it.</p>

Idiom | Example | Library | Ferrule
-- | -- | -- | --
Library-allocated, returned handle | cJSON *cJSON_Parse(...) | cJSON, libpng, libpq | modeled (creates/uses/destroys inferred)
Library-allocated, out-parameter handle | int sqlite3_open(path, sqlite3 **db) | SQLite | modeled (OUT_HANDLE role)
Caller-allocated state, library-initialized | int deflateInit(z_stream *strm) | zlib | refused (no library-managed handle to track)
Reference-counted objects | git_*_dup / git_*_free | libgit2 | not modeled; correctly not mismodeled


<h2>Why the split matters</h2>
<p>The first two idioms are the ones Ferrule's ownership model was built for: the
library allocates, hands out, and later frees a handle, so there is a
create/use/destroy lifecycle to recover. Source analysis on libpq recovered the
complete <code>PGconn</code> and <code>PGresult</code> lifecycles (<code>PQconnectdb: creates</code>, <code>PQfinish: destroys</code>, <code>PQclear: destroys</code>); on libpng it recovered 219 of 246 functions'
verdicts, the 27 without one being pure computational helpers that touch no
handle.</p>
<p>The third idiom, zlib's <code>z_stream</code>, is the instructive contrast. The caller
declares the struct on its own stack and passes its address in; the library only
initializes state inside it. There is no library-allocated handle, so Ferrule
produces <em>no</em> lifecycle verdicts, correctly, and refuses the stateful functions
rather than inventing a lifecycle. This is the fail-safe discriminating rather
than rubber-stamping: it produces ownership facts precisely when the idiom has
library-managed handles and abstains when it does not.</p>
<h2>The generalization lesson</h2>
<p>Each library added exposed a convention a heuristic tuned on the previous ones
misfired on: SQLite's camelCase internal allocators, its context-first
deallocator <code>sqlite3DbFree(db, p)</code>, libpq's <code>pqClearAsyncResult(conn)</code> freeing
<code>conn-&gt;result</code> rather than <code>conn</code>. The taxonomy is the constructive framing of
that lesson: rather than "heuristics do not generalize," it is "here are the
idioms that exist, here is which we handle, and here is exactly why the boundary
is where it is."</p></body></html><!--EndFragment-->
</body>
</html>