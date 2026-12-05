# Security

yaml-nv reads documents that may come from outside a program: a
webhook body, a deployment file in a repository someone else controls,
a configuration file a user edits.  This page says where that text
enters the package, what the package checks, and what the caller gets
when a check fails.

## Untrusted input

| Entry | Sender | Limits | At the limit | Reach |
|---|---|---|---|---|
| `yamlread.parse`, `parse_stream`, `check`: YAML 1.2 text | whoever wrote the stream | the `YamlLimits` the caller passes, checked as the parser reads: the stream at most `max_total_bytes`; nesting at most `max_depth`; one scalar at most `max_scalar_bytes`; one mapping or sequence at most `max_items` entries; the nodes of a document, aliases expanded, at most `max_nodes`; the bytes of a document's scalars, aliases expanded, at most `max_total_bytes`; one anchor expanded at most `max_alias_uses` times; tags only from the core schema and `allowed_tags`; aliases and collection keys only where the policy allows them; no key twice in a mapping | `Err(YamlError)` with the line and the column: `TooLarge`, `TooDeep`, `AliasBudgetExceeded`, `AliasRepeatExceeded`, `UnsafeTag`, `ComplexKey` or `DuplicateKey` | none: no effect, no FFI, no raw pointer |
| `yamlread.parse_bytes`, `read_all`, and `feed` with bytes | as above, or whoever produces the stream | the size of the stream first; then each byte: a zero byte, and a sequence that is not the shortest UTF-8 form of a code point that is neither a surrogate nor past U+10FFFF, are refused; then as above | `Err(UnexpectedByte)` at the byte, or as above; `read_all` stops reading at the first refusal | the caller's `Read` implementation, through the effect it declares |
| `yamlread.feed_str`, `feed`, `finish`: a stream in chunks | as above | the same; the open document is checked each time it has doubled in size, and whole when it ends | the reader keeps the first refusal, and `error` and `finish` answer it | none |

`standard()` sets `max_depth` 64, `max_nodes` 1000000,
`max_alias_uses` 1000, `max_scalar_bytes` 4 MiB, `max_items` 1048576
and `max_total_bytes` 64 MiB.  `hardened()` sets 16, 10000, aliases
off, 64 KiB, 10000 and 1 MiB.

The package sits in the `core` layer.  It declares no effect of its
own, calls no FFI function and holds no raw pointer.

Two readings are choices rather than limits.  An integer outside 64
bits is the string it was written as, which is what the core schema
makes of a scalar it cannot resolve.  A merge key, `<<`, is an ordinary
key: its value is not merged into the mapping, so a document cannot
use it to multiply entries.

### What a read costs

| Reader | Time | Memory beyond the text and the tree |
|---|---|---|
| `parse`, `parse_stream`, `parse_bytes`, `read_all` | one pass over the stream; each key is checked for a duplicate in one step; a collection key, where allowed, is compared with the mapping's other collection keys | one integer per line, a map of the keys of each open mapping, and the anchors with their sizes |
| `feed` and `feed_str` | in proportion to the stream, whatever the size of the chunks | the open document as a few pieces, at most one more than the bits of its size |
| `yamlwrite` | one pass over the tree, with an alias's value written where each alias stood | the text it writes |

The parser is recursive over nesting, so `max_depth` bounds its stack.
A tree read with aliases shares the anchored value between its uses;
a caller that walks it, or writes it, visits each use, which
`max_nodes` and `max_total_bytes` bound.

## Assessment

| | |
|---|---|
| Date | 2026-12-05 |
| Commit read | `df8a784`, yaml-nv 0.1.5 |
| Read | every file under `src/`, whole |

What was tried: documents of n, 2n, 4n and 8n block keys, integer keys,
flow keys, sequence entries, anchors with aliases, nested mappings,
quoted and folded scalar lines and documents, each read whole and fed
in chunks of 64 bytes, under a timer; every new `YamlLimits` member at
its value and one past it; aliases of an anchored scalar and collection
counted against the byte limit; a key given twice in every scalar kind
and as a collection; a valid stream cut at every byte; each kind of
opening left unclosed; bytes that are not UTF-8 and a zero byte; the
yaml-test-suite corpus; and 3000 streams changed at random from a fixed
seed, read as bytes, in chunks of seven bytes and as text, with a time
check and an address-space limit.  The cases are in
`tests/limits_tests.nv`, `tests/growth_tests.nv`,
`tests/hostile_tests.nv` and `tests/mutation_tests.nv`.

Corrected in 0.2.0:

- A mapping's keys are checked for a duplicate in one step each.
- The size of an anchor's value is counted as the value is read, and
  an anchor is recorded with one lookup.
- A reader fed in chunks keeps its state as a few pieces and checks the
  open document only when it has doubled, and `read_all` stops at the
  first refusal.
- `max_items` and `max_total_bytes` bound a collection, the stream and
  the scalars of a document with its aliases expanded.
- A scalar past its bound is `TooLarge`.
- The UTF-8 check refuses encoded surrogates, code points past
  U+10FFFF and sequences longer than the code point needs.
- Reserved directives are set aside as they are read.

Nothing found is open.
