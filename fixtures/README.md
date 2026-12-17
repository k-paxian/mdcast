# mdcast fixtures

Static, language-neutral examples for the v0.3.0-draft normative core (README §5.0). Each case gives
inputs, expected text, and an expected gate result. No engine is required to author or read them;
implementation authors run them in their own repositories.

## Layout

A case is either a single-file case or a tree case.

Single-file cases (S1 and S2):

```
fixtures/
  <stage>-<name>/
    case.json        stage under test, invariants exercised, gate expectation
    input.md         input to the stage (S1: canonical markdown; S2: package markdown)
    context.json     consumer context for S2 cases (absent for S1 cases)
    facts.json       build-time facts for S1 cases (optional; absent means empty)
    partials/        partials referenced by include directives, paths relative to the package root
    expected.md      expected output of the stage
```

Tree cases (a package directory, for skill layouts):

```
    input/           package tree; include paths are relative to its root
    expected/        expected package tree after S1
```

Tree cases currently exercise S1. Their `case.json` includes `canonical`: the exact list of markdown
files the runner processes, using package-root-relative POSIX paths. It includes both manifest-named
files and skill references for the case. This list is fixture-runner metadata, not a manifest schema.
The runner must not infer the canonical set from the `.md` extension: markdown assets can be carried
files too. `s1-skill-tree` demonstrates this distinction.

`<stage>` is `s1` or `s2`. Case names are lowercase and hyphenated.

## case.json

```json
{
  "description": "Slot inside a fenced block stays literal at S2",
  "stage": "S2",
  "invariants": ["I3", "I1"],
  "gate": "pass"
}
```

- `stage`: `S1` or `S2`.
- `invariants`: the §5.0 invariants this case exercises. A case that exercises none is not useful.
- `gate`: the expected result of the gate for this stage, applied to `expected.md` (or to `expected/`
  for tree cases).
  - S1 cases use Gate1: fail on a stage 1 failure diagnostic or an active include/EJS in output.
    Deferred slots are allowed.
  - S2 cases use Gate2. The inventory is the set of slot keys in `input.md` outside code fences. Gate2
    fails on render failures, active include/EJS/slot directives in complete output, missing inventory
    keys, unsafe interpolated values, or path collisions (§5.3). These single-target cases supply no
    build facts, so enriched context is just `context.json`.
- `requires` (optional): an optional family an engine must implement to run the case, for example
  `["ejs"]`. Engines that do not implement the family skip the case.
- `description`: a non-empty explanation of the behavior under test.
- `canonical` (tree cases only): a non-empty list of unique paths to canonical markdown. Every path
  must be present in both `input/` and `expected/`. Absolute paths, `..` segments, backslashes,
  redundant path separators, and symlinks are not allowed in fixture paths.

Metadata uses only these fields. `invariants` is a non-empty list of unique identifiers from I1–I15;
`requires`, when present, is a non-empty list of unique supported optional families (currently EJS).
JSON objects must not have duplicate keys. Context and facts are JSON objects with string values;
an empty string is defined, not missing. S2 always supplies `context.json`, even if it is `{}`. S1
may supply `facts.json`; omission means `{}`. Do not use `facts.json` for S2 or `context.json` for S1.

## Comparison

Compare the result's `.text` with expected canonical Markdown after converting CRLF/CR to LF and
removing trailing ASCII spaces and tabs from each line (README §5.0, Comparison). No other
normalization is allowed. Keep blank lines, leading whitespace, and the presence or absence of the
final newline significant. Pass the complete result, including diagnostics, to the gate.

Tree cases require identical relative file sets. Compare canonical files as markdown, but compare
every other file as raw bytes (I10), without newline normalization or text decoding. Missing files
and unexpected extra files fail comparison.

## Guidance for implementation runners

Runners belong in implementation repositories. This repository provides static cases only; no
runner or automated repository checks are required here.

1. Run the declared stage with the case's context or build facts. For S1, construct the immutable
   include map from the case's package root (the case directory for single-file cases, `input/` for
   tree cases) and supply the default limits from §5.1.
2. Compare output and expected files as described above.
3. Run the stage's gate and compare its result to `gate`. For S2, derive inventory from the original
   input outside fences, not from the already substituted output.
4. Repeat identical explicit inputs for I1. For I6, re-render only Gate2-passing S2 text with the same
   context and harness. Reuse the original S1 inventory on a second render. Rejected output need
   not be a fixed point.
5. Report passes, failures, and unsupported-family skips separately. Do not silently count a skip as
   a pass. A single-input case exercises an invariant; it does not prove it universally.

## Coverage

The suite contains 25 static cases. EJS evaluation cases require the optional EJS family; fenced
EJS stays literal and does not require that family.

| Cases | Behavior | Expected gate |
|---|---|---|
| `s1-include-basic`, `s1-include-recursive` | Basic and recursive includes; package-root-relative paths | pass |
| `s1-include-empty`, `s1-include-trailing-newline` | Empty partials and removal of exactly one newline | pass |
| `s1-include-unresolved` | Missing includes survive unchanged | fail |
| `s1-include-keeps-slot`, `s1-slot-preserved` | Slots survive S1, including slots in partials | pass |
| `s1-ejs-output`, `s1-ejs-facts` | EJS expressions and build facts (requires EJS) | pass |
| `s1-ejs-unresolved` | Failing EJS evaluation survives unchanged (requires EJS) | fail |
| `s1-fence-literal`, `s1-fence-tilde`, `s1-fence-long`, `s1-fence-unclosed`, `s1-fence-container` | Backtick, tilde, longer, unclosed, and block-quote fences | pass |
| `s1-skill-tree` | Canonical skill/references processing and verbatim asset/script carriage | pass |
| `s2-slot-resolved`, `s2-slot-empty`, `s2-slot-repeated` | Defined, empty, and repeated slot values | pass |
| `s2-slot-unresolved` | Missing context leaves a literal slot | fail |
| `s2-fence-literal`, `s2-fence-tilde`, `s2-fence-long`, `s2-fence-unclosed`, `s2-fence-container` | Fence literalness and exclusion of fenced slots from inventory | pass |

## Scope

Cases cover the normative core: includes, slots, EJS, fences, the gates, and skill directory layout.

Coverage is partial. I8/I9 (harness behavior) and I11–I15 (front matter and manifests) require further
tests; so do attribution, traceability, context safety, explain output, and drift detection.

Include limits and containment, EJS escaping and pass order, and directive-bearing slot values also
need broader implementation coverage. The static cases do not cover every rule in the specification.

Manifest and front matter cases are deferred. The manifest's shape is not yet specified (README §5.4),
so cases built on it would encode a guess.

Each case should test one thing. Pairwise coverage of the directive, stage, and outcome matrix (a
9-case L9 array for four three-level factors) can be added later as a static table. Do not generate
cases at test time.
