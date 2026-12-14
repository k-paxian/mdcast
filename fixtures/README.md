# mdcast fixtures

Static, language-neutral test cases for the normative core (README §5.0). No engine is required to
author or read them. Any engine, in any language, passes or fails them by running the same checks.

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
  - S1 cases use Gate1: fail if an include or ejs directive remains outside a code fence.
  - S2 cases use Gate2. The inventory is the set of slot keys in `input.md` outside code fences. Gate2
    fails if a slot directive remains outside a code fence, or if an inventory key is absent from
    `context.json`.
- `requires` (optional): an optional family an engine must implement to run the case, for example
  `["ejs"]`. Engines that do not implement the family skip the case.

## Comparison

Compare actual and expected output after normalizing line endings and trailing whitespace on each
line (README §5.0, Comparison). No other normalization is allowed. Tree cases compare each file.

## Scope

Cases cover the normative core: includes, slots, EJS, fences, the gates, and skill directory layout.

Manifest and front matter cases are deferred. The manifest's shape is not yet specified (README §5.4),
so cases built on it would encode a guess.

Each case should test one thing. Pairwise coverage of the directive, stage, and outcome matrix (a
9-case L9 array for four three-level factors) can be added later as a static table. Do not generate
cases at test time.
