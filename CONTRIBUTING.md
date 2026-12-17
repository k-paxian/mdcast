# Contributing to mdcast

mdcast is a specification, not a renderer implementation. Keep changes implementation-agnostic;
do not introduce a language, registry, harness layout, or manifest schema as an implicit requirement.

## What to read

- [README.md](README.md): the spec. §5 is normative; §5.0 takes precedence over conflicting prose.
- [Implementation guide](docs/implementation-guide.md): guidance for implementation authors.
- [Fixture documentation](fixtures/README.md): the static test format and its limits.

## Scope

Keep this repository documentation-only, with static fixtures as examples of the contract.
Implementation code, test runners, automated repository checks, and CI belong in implementation
repositories, not here. No local tooling or automated checks are required to contribute.

Describe the current design and its reasoning, not the chronology of edits. Git history records
changes; do not add changelogs or version-by-version change summaries to the documentation.

## Explain architectural decisions

The design and its reasoning are the primary artifact. A contribution should help readers make a
better decision, not merely make the feature list longer.

For a significant design choice, explain:

- **The problem:** what becomes difficult without this boundary or rule?
- **The judgment:** why choose this approach over a simpler or established alternative?
- **The tradeoff:** what complexity, restriction, or maintenance responsibility does it introduce?
- **The existing owner:** can a package manager, build system, registry, or review workflow already
  carry this responsibility? Explain why any new mechanism is needed instead of creating a second
  authority for the same state.
- **The contract:** what observable behavior needs to survive a change of implementation?
- **The freedom:** what can a team choose without depending on one tool's roadmap?
- **The recurring cost:** does this require another service, model call, or dependency where a
  deterministic operation or existing component would suffice? Keep optional AI assistance distinct
  from what the build and render pipeline actually requires.

Related tools can demonstrate useful mechanisms without disqualifying the architecture. Do not
claim novelty where the value is clarity, composition, or an explicit tradeoff. Conversely, do not
add an implementation-specific policy to the normative core merely to make the spec look complete.
Explain why it belongs in the shared contract rather than in an example or local configuration.

## Add or change a fixture

1. Choose one behavior already defined by the normative core. Name the case `s1-<name>` or
   `s2-<name>` and explain it in `case.json`.
2. Supply the input and expected output as static files. Derive the expectation from the spec, not
   from one renderer's current output. Do not regenerate golden files blindly.
3. List the invariants exercised. Supply the expected gate result, including negative cases. A label
   such as I1 or I6 tells an implementation runner to check determinism or a second render; it is
   not evidence that the invariant holds for all possible inputs.
4. For S2, supply `context.json`, even when it is `{}`. For S1, supply `facts.json` only if needed.
5. Mark EJS-dependent cases with `"requires": ["ejs"]`. A fenced EJS example does not require an EJS
   implementation: it stays literal on every engine.
6. For tree cases, list the canonical files explicitly. Include carried files that would change if
   an engine incorrectly processed everything as markdown.
7. Review meaningful blank lines and final newlines; broad formatting tools can alter fixture
   semantics.

Do not encode an unresolved interpretation as a conformance fixture. Explain the reproducer and
alternatives in a pull request first. Manifest/front matter fixtures remain deferred while the
shared schema is open.

## Propose a contract change

For changes to §5, use a pull request to discuss the current rule, a minimal counterexample, the
proposed rule, alternatives, compatibility impact, and fixture implications. Separate proposal
documents are not required. Record the decision in the updated specification rather than keeping
accepted alternatives in a parallel document.

After review, update the normative text, related guidance, fixtures, and spec version together, as
required by §8. Proposed behavior is not part of the contract until accepted. Editorial fixes do not
silently revise the normative contract.

## Pull request checklist

- [ ] Defined terms match the vocabulary in README §4.
- [ ] Normative changes explain their rationale and compatibility impact, with the required version change.
- [ ] Examples and implementation policies are clearly distinguished from requirements.
- [ ] New fixture expectations are traceable to existing normative text.
- [ ] New external claims include primary sources rather than unsupported rankings or assumptions.
