# Changelog

All notable changes to yaml-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.2.0 — 2026-12-05

The manifest says `host_only = true`: the package allocates lists and strings on every call, so a project at the embedded tier that holds it is refused with one error (E4011) in place of the findings of the tier check on each function.  Nothing in the code changes.

### Added

- `YamlLimits` has two members with defaults: `max_items` (1048576) for
  the entries of one mapping or sequence, and `max_total_bytes`
  (64 MiB) for the stream and for a document's scalars with its aliases
  expanded.  `standard()` uses those values and `hardened()` uses 10000
  and 1 MiB; `with_max_items` and `with_max_total_bytes` set them.
- `TooLarge(line, col, what, limit)` is the error for a quantity past
  its limit, and `is_safety_refusal` counts it as one.
- `docs/security.md` lists each entry that reads text, its checks, and
  the assessment of this release.

### Changed

- A read takes time in proportion to the stream.  A mapping's keys are
  checked for a duplicate in one step each; a collection key, where the
  policy allows one, is compared with the mapping's other collection
  keys only.  The size of an anchor's value is counted as it is read.
  A reader fed in small chunks keeps the open document as a few pieces
  and checks it again only when it has doubled in size, so a refusal
  inside an open document may be reported by a later `feed` or by
  `finish`.
- A scalar past `max_scalar_bytes` is `TooLarge`, where it was
  `BadBlockScalar` or `UnterminatedQuote`.  This, the new error arm and
  the new bounds are the reasons for the minor version.
- A byte sequence that encodes a surrogate, a code point past
  U+10FFFF, or a code point in more bytes than it needs is refused as
  not UTF-8.
- Reserved directives are read and set aside rather than kept with the
  next document.

## 0.1.5 — 2026-11-29

### Changed

- `yamlnode` calls `math.max`, `ascii.is_digit` and `ascii.hex_value` in place of its private `max_int` and `is_digit` and the hexadecimal branches of `digit_value`; `yamlparse` calls `ascii.hex_value` in place of its private `hex_digit`. No signature or answer changes. The `novo` floor is `>= 0.26.3`.

## 0.1.4 — 2026-11-03

This release requires novo 0.23.0 or later.

## 0.1.3 — 2026-10-28

The reader's buffer of bytes that end mid-character is held as a list of `u8`, which the 0.22.0 compiler asks for where a `[u8]` is expected (E2052).  No signature and no behaviour changed.

## 0.1.2 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.1.1 — 2026-09-28

The package builds beside a program, or another package, that declares
a variant with the same name as one of `YamlError`'s.  No signature and
no answer changed.

- Four modules built `YamlError` values with bare constructors such as
  `NoSuchKey(...)` without importing the enum.  A bare constructor that
  its own file neither declares nor imports is resolved across the whole
  build (SPEC § 9.4).  A build that also held toml-nv, whose `TomlError`
  declares `NoSuchKey`, `BadEscape`, `DuplicateKey`, `TooDeep` and
  `UnexpectedByte`, was then refused with E2031 inside yaml-nv's
  source; config-nv is such a build.  `yamlkeys`, `yamlparse`,
  `yamlsafe` and `yamlwrite` now import the enum by name, `use
  yamlerror.{ YamlError }`.
- The change was checked with a suite that declares an enum repeating
  every variant name of the package's enums: before it, 61 constructor
  sites were refused, and after it none.  That suite is not shipped,
  for the reason toml-nv 0.1.1 gives: under `novo test`, such an enum
  makes the package's values leak when they are dropped, which is a
  toolchain defect.

## 0.1.0 — 2026-09-28

The first implementation of the interface published as 0.0.1: YAML 1.2
read by recursive descent over chapters 6 to 9 of the specification,
with the safety policy applied while the tree is built, and written in
block style.  Every case of the yaml-test-suite is read as the suite
says, except two that bind one key twice.

Tests cover `yamlread.read_all` over a source that fails, which answers
`Transport`, and over a stream that ends inside a flow sequence.  The
toolchain floor is 0.14.0, the release the bodies were tested on.

### Changed, breaking

- `YamlError` gains `ComplexKey(line, col)`, the refusal of a mapping
  key that is a collection under a policy that does not allow one.
- `YamlReader`'s fields are the state the reader keeps: `line`,
  `doc_index`, `partial`, `pending`, `in_doc`, `doc_lines`,
  `doc_line`, `marked`, `directives`, `anchors` and `failure`.  The
  interface's `col`, `indents`, `nodes`, `failed`, `failed_line` and
  `failed_col` are gone; `failure` holds the refusal whole.
- `yamlkeys.merge` answers a `YamlValue` rather than a `Result`: two
  trees always merge.
- `hardened()` sets `max_alias_uses` to 0, since it turns aliases off.

### Behaviour the interface left open

- A directive other than `%YAML` and `%TAG` is ignored, as section
  6.8.1 says of reserved directives; `BadDirective` is a `%YAML` for a
  version other than 1.x, a second `%YAML`, a malformed `%TAG`, or a
  directive with no document after it.
- An alias under a policy with aliases off is `AliasRepeatExceeded`
  with a limit of 0.  A scalar past `max_scalar_bytes` is
  `UnterminatedQuote` for a quoted one and `BadBlockScalar` otherwise.
- `feed` reads the open document as far as it has arrived, so a
  refusal in its complete lines is reported at once; an unclosed quote
  or bracket waits for the next chunk.
- A reader built with a negative budget refuses the first document that
  reaches it.
- The writer writes a string of several lines as a literal block
  scalar when its first line with text starts with no whitespace, and
  double-quoted otherwise; a mapping is always written in block style.

## 0.0.3 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.2 — 2026-09-10

- **Toolchain floor is 0.8.9**: the bodies and signatures use what 0.8.9 added (`todo()`, a bound effect parameter, the four layers), and the manifest says so instead of letting an older toolchain fail on an undefined function.  No signature changed.

## [0.0.1] — 2026-09-09

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `yamlsafe` — the load-bearing interface. There is no unsafe loader
  to be the default of: one reader, its safety a `YamlLimits` value,
  and that value's `standard()` refusing every tag the core schema does
  not define. Widening it is `allowing(p, ["!Ref"])` — a call with a
  literal list, so the widening appears in the caller's diff. Three
  budgets stop a billion-laughs document: a depth bound, a node bound
  that answers the expansion directly, and a per-anchor bound so the
  refusal can name the anchor doing the damage. `hardened()` turns
  aliases off entirely, which is the right policy for a document that
  arrived from somewhere you do not control.
- `yamlnode` — `YamlValue` with the core schema's six kinds and null,
  `YamlPair` whose key is a NODE because YAML permits a collection as
  one, and `YamlSchema` for which resolution rules apply. `resolve` is
  public, because the rule that keeps Norway a country should be
  testable and quotable rather than buried in a parser.
- `yamlread` — the feed-and-drain reader. A YAML stream is a sequence
  of documents each complete at its terminator, so `feed` hands back
  finished documents while the rest of the stream is still arriving —
  which is why this package has a chunked reader and toml-nv does not.
  `read_all<S: Read[e]>` is the same machine with the pump inside it,
  charged whatever the caller's stream costs (SPEC § 5.6). `parse`
  refuses a multi-document stream rather than silently keeping the
  first, because picking one is how a deployment applies half a
  manifest.
- `yamlkeys` — path access in two channels, a `Result` form that tells
  `NoSuchKey` from `WrongKind` and a `?T` form for optional settings.
  A numeric segment indexes a sequence, which toml-nv's path language
  deliberately does not do. `is_null_at` separates "explicitly
  blanked" from "absent". `merge` does at a call site what YAML 1.1's
  `<<` key does invisibly.
- `yamlwrite` — block style out, under a `YamlWidth` policy that is
  three named cases rather than an integer, because a plain scalar
  with no spaces cannot be folded without changing its value and a
  caller should have said yes to that. `needs_quote` and
  `scalar_to_string` expose the rule a round trip is correct because
  of.
- `yamlerror` — twenty-two reasons, each carrying the line and the byte
  column, or `-1` where there is no such place. `is_safety_refusal`
  separates a file to go and fix from an input that may be hostile.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the API suite reaches `not implemented:
  yaml-nv.<module>.<fn>`. Run it with `--isolate` for one verdict per
  test naming the function it stopped at.
