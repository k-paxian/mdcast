# mdcast implementation guide (for agents)

This guide is for agents building an implementation in a separate repository. It translates the
specification into an ordered workflow; it does not add requirements to this documentation-only
repository. Read it fully before asking implementation questions.

## 0. Sources and authority

The spec lives in https://github.com/k-paxian/mdcast, version **v0.3.0-draft**. Paths below are relative
to its root. Pin the full commit you implement against and record it in `docs/decisions.md` in the
implementation repository.

| Source | Path in the mdcast repo | Status |
|---|---|---|
| Spec | `README.md` | Normative core is §5.0 plus the MUST statements in §5.1–§5.8 |
| Reference implementation notes | `docs/reference-implementation.md` | Informative. NX and Rust examples only. Nothing there is required |
| Fixtures | `fixtures/` | Static test cases. Your conformance test oracle |
| Decision questions | This guide, §2 | Ordered questions for the user |

Rules for the agent:

- This workflow is for building an implementation in a separate repository. Maintaining the spec,
  its documentation, or its fixtures does not require choosing an implementation ecosystem.
- Implement what the spec requires. Where the spec leaves a point open or "free" (§5.4 Open, §7), make a choice, record it in the decisions log, and tell the user.
- Never invent harness file formats from memory. Check each tool's current documentation at implementation time.
- Never add behavior the spec does not describe without recording it as a decision.
- Keep a decisions log in the implementation repo (`docs/decisions.md`). Every answer from the user and every default you apply goes there.
- Follow the specified rendering boundaries: single-pass slots, include-before-EJS ordering,
  explicit include inputs and limits, stage-aware gates, and redacted diagnostics. These are
  requirements, not implementation choices. If another ambiguity remains, describe it to the user
  instead of silently treating a local policy as part of the spec.

Start the decisions log with the spec version, full commit ID, and source URL. For each decision,
record the question or open point, the answer or default, the reason, and the tests that verify it.
Separate spec requirements from implementation policies. Never put credentials or raw private
context values in the log.

## 1. Vocabulary (use the spec's terms exactly)

Canonical content, fragment, directive (include, slot, EJS), stage 1 (package build), stage 2 (consumer render), envelope, manifest, host (root or package), config, content, harness, context, build facts, gate, inventory. Do not use synonyms in code or docs.

## 2. Ask the user, in this order

Ask one question per call, in the order below. Show every option, numbered, with the default marked. Do not skip options.

### Question 1: Which ecosystem? (the core decision)

Offer the ecosystem the consuming repos already use first. If the user is unsure, ask which language their consuming repos are written in.

| # | Ecosystem | Packaging system | Native config file (mdcast host) | Choose when | More info |
|---|---|---|---|---|---|
| 1 | **Node / npm** | npm packages | `package.json`, `nx.json` plugin options | Consumers are Node or NX (**default if consumers are Node or NX**) | https://docs.npmjs.com/about-npm |
| 2 | **Rust / cargo** | crates | `Cargo.toml` `[package.metadata]` | Consumers are Rust. Matches the reference `mdpress` design | https://doc.rust-lang.org/cargo/ |
| 3 | **Python / PyPI** | wheels or sdist | `pyproject.toml` `[tool.*]` table | Consumers are Python | https://packaging.python.org/ |
| 4 | **Java / Maven** | Maven artifacts | `pom.xml` properties, or a standalone file | Consumers are JVM-based | https://maven.apache.org/ |
| 5 | **.NET / NuGet** | NuGet packages | `.csproj` properties, or a standalone file | Consumers are .NET | https://learn.microsoft.com/en-us/nuget/ |
| 6 | **Go modules** | Go module versions | Standalone file only | Consumers are Go | https://go.dev/ref/mod |
| 7 | **Other or mixed** | Follow the selected consumer ecosystem | Follow its existing conventions | Identify the primary consumer ecosystem before deriving implementation defaults | User supplies the ecosystem's documentation |

Git-only delivery is an option in Question 3, not a language ecosystem. Choosing it does not select
or change the engine language. For mixed consumers, establish which ecosystem owns the initial
implementation before moving to Question 2.

### Question 2: Which harnesses (AI tools) to render for?

Each harness has its own file layout. Let the user pick one or more (multi-select).

This list is not an adoption ranking. Availability and output formats change; verify the selected
tools against their current documentation. Record the documentation URLs and the date checked.

1. **Claude Code** (default): https://code.claude.com/docs/en/overview
2. **Codex CLI** (OpenAI): https://github.com/openai/codex
3. **OpenCode** (vendor-neutral, MIT): https://opencode.ai/docs/
4. **DeepSeek Harness** (`dsh`, MIT, developer preview): https://github.com/deepseek-ai/deepseek-harness
5. **GitHub Copilot CLI**: https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli
6. **Cursor CLI**: https://cursor.com/cli
7. **Gemini CLI** (Apache-2.0): https://github.com/google-gemini/gemini-cli
8. **Pi** (Earendil, MIT, minimal harness): https://github.com/earendil-works/pi
9. **Hermes Agent** (Nous Research, MIT): https://github.com/NousResearch/hermes-agent
10. **Qwen Code** (Alibaba, Apache-2.0): https://github.com/QwenLM/qwen-code
11. **Kimi Code** (Moonshot AI): https://github.com/MoonshotAI/kimi-cli
12. **Mistral Vibe** (Mistral AI, Apache-2.0): https://github.com/mistralai/mistral-vibe
13. **Cline** (Apache-2.0, VS Code and JetBrains): https://cline.bot/
14. **Aider** (open source, terminal): https://aider.chat/
15. **Other** (user names it and gives a URL)

Output formats, not harnesses. Offer these as separate checkboxes, because several harnesses read them:

- **`AGENTS.md`** (cross-tool instructions file, read by Codex, OpenCode, and others): https://agents.md/
- **Agent Skills** (`SKILL.md` folders): https://agentskills.io/

### Question 3: How to share packages?

Offer only the registries that support the ecosystem chosen in Question 1. Check each registry's supported formats before offering it.

1. **GitHub Packages**, hosted with GitHub: https://docs.github.com/en/packages
2. **GitLab Package Registry**, hosted with GitLab: https://docs.gitlab.com/user/packages/package_registry/
3. **Forgejo package registry**, self-hosted, Gitea family: https://forgejo.org/docs/latest/user/packages/
4. **JFrog Artifactory**, self-hosted or cloud, many ecosystems: https://jfrog.com/artifactory/
5. **Verdaccio**, self-hosted, npm only: https://www.verdaccio.org/docs/what-is-verdaccio/
6. **Public registry** (npmjs.com, crates.io, PyPI, Maven Central, NuGet.org): https://www.npmjs.com/, https://crates.io/, https://pypi.org/, https://central.sonatype.com/, https://www.nuget.org/
7. **Git only**, tag a version and install from the git URL: https://git-scm.com/doc
8. **Defer publishing: local use only** (default)

Do not ask about these. Derive them from the ecosystem:

| Decision | Derived as |
|---|---|
| Config file format | The ecosystem's native config file (npm: `package.json` / `nx.json`; cargo: `Cargo.toml`; PyPI: `pyproject.toml`; Maven: `pom.xml` or standalone; NuGet: `.csproj` or standalone; Go: standalone file, YAML by default) |
| Engine language | The primary language already used by the selected consumers; follow existing conventions where an ecosystem supports several languages |
| EJS support | Use a compatible library if available, preserving the spec's escaping, pass order, and fence rules. Otherwise retain active EJS and fail Gate1; record the unsupported family |
| Canonical content location | Example content in the implementation repo for a prototype; record the actual source repo before distribution. This spec repo is not a production instruction catalog |

Resolve unclear consumer conventions as part of Question 1. Do not silently choose a language
because the user selected Git distribution, a registry, or a particular AI tool.

## 3. Architecture

The spec separates the **engine** from the **envelope** (§6.2, §6.3):

- **Engine** processes Markdown, manifests, immutable include inputs, build facts, and limits. It
  runs the stages, gates, and merge. It never discovers packages or reads arbitrary files.
- **Envelope** is ecosystem-specific. It discovers projects and manifest hosts, constructs the safe
  include map, and passes explicit inputs to the engine. It also handles packaging and distribution.
- **Harness definitions** are data (YAML), not code. The engine loads them.
- **CLI** runs `sync`, `sync --check`, and `--explain`.

Keep these boundaries in code. The spec's invariant I15 (input locality) depends on them.

## 4. Build order

Work in this order. Each step has a test gate before the next step begins.

### Step 1. Engine: directives and stage 1

Directive grammar (§5.0):

- Include: `<!-- include:<path> -->`, path relative to the package root.
- Slot: `<!-- slot:<key> -->`, key is a dotted identifier (segments of letters, digits, underscore).
- EJS: `<% expr %>` for logic, `<%= expr %>` for escaped output, and `<%- expr %>` for unescaped
  output, with plain `%>` closing delimiters. Other EJS tag forms are outside this draft's profile.
  Optional family.

Stage 1 (`S1(markdown, includes, buildFacts, limits)`):

1. Find directives outside code fences. Use CommonMark 0.31.2 fence rules, including container blocks.
2. Expand includes depth first in source order, reading only the supplied include map. Remove one
   trailing line-ending sequence from each expanded partial. Enforce normalized package-relative
   paths, cycle detection, and the explicit depth/count/byte limits (§5.1). Retain a failed directive
   verbatim and record the failure.
3. Evaluate the assembled document as one EJS template. Do not re-evaluate generated EJS or expand
   generated includes. On evaluation failure, retain the entire pre-EJS document. Templates are
   trusted code and must obey the deterministic-input contract; a library alone is not a sandbox.
4. Do not substitute slots. Slots in content retained by template logic survive unchanged (I5).
5. Preserve protected fenced regions once, in source order (I3), allowing only the include rule's
   removal of a partial's final line ending. Template logic that would remove, duplicate, or change
   a protected region is an evaluation failure.
6. Return text and diagnostics. After Gate1 passes, carry the completed files' slot inventory,
   build facts, and limits into the package.

Stage 1 takes no consumer context or harness (I2). Include content and limits are explicit inputs,
so changing either is a change to the build, not an exception to determinism.

Fixtures to pass: all S1 cases. Cases that evaluate EJS require the optional EJS family; fenced EJS
does not. See the [coverage table](../fixtures/README.md#coverage) for the full list.

### Step 2. Engine: stage 2

Stage 2 (`S2(markdown, context, harness)`):

1. Form enriched context from package build facts and consumer values; build facts win on a shared key.
2. Locate slots and fences in the original input once. Replace each active slot with its defined,
   validated string value, including an empty string. Do not expand directive-looking inserted text.
3. If a key is missing or its value fails §5.8, keep the slot verbatim and record a failure (I4).
4. Preserve fenced regions (I3). Retain active include/EJS directives without evaluating them and
   record their presence as failures.
5. Apply the target's metadata and attribution, then run Gate2 on complete output and the original
   package inventory. Only Gate2-passing output is required to be idempotent (I6).

Fixtures to pass: all S2 cases, including empty/repeated values and each fence form.

### Step 3. Gates

- **Gate1**: fail on any stage 1 failure diagnostic or active include/EJS in output. Deliberately
  deferred slots are allowed and do not produce warnings.
- **Gate2**: fail on render failures, any active include/EJS/slot in complete output, missing original
  inventory keys in enriched context, unsafe interpolated values, or destination-path collisions.
- **GateM** (manifest, see Step 4): see the list in Step 4.
- Failures remain failures even if later template logic or output formatting hides the original
  text. Emit redacted, escaped diagnostics (§5.3); do not print raw context values.
- Do not publish a package that fails Gate1 or GateM, and do not install consumer output when any
  required gate fails. A clearly marked failed preview is not accepted output.

### Step 4. Manifest and merge

Do this after the user answers Question 1, and after you have drafted the manifest schema. The spec
does not define the schema (§5.4 "Open"). Draft an implementation schema, record its version, and show
it to the user for review before freezing it. Label it provisional: a schema chosen by one
implementation is not the published mdcast schema. Cross-implementation manifest interoperability
remains open until the shared schema is agreed.

The manifest must declare content entries. Each entry needs an identity, an implementation pointer to a markdown file, apply-to targeting, front matter fields, and catalog tags (`author`, `origin`, `inspiration`, labels). The manifest carries a schema version.

Merge rules (`Merge`, I13):

- Layers, from most global to most local: root hosts, inferred package configuration, package hosts.
- For a scalar key, the most local layer that sets it wins.
- Lists are the union of all layers. No layer can remove an inherited entry.
- Maps merge key by key under the same rule.
- Within one layer, two hosts that set one scalar key to different values are ordered by the envelope's declared order. If no order is declared, the merge fails.
- Equal values never conflict.
- Adding a package never changes the merge result for any other package (I14).
- A package's merged manifest depends only on the root hosts, its own files, and the shipped manifests of its installed dependencies (I15).

Identity collisions:

- Local content overrides root content with the same identity.
- Local content overrides dependency content with the same identity.
- Two dependencies that supply the same identity fail.
- Any other identity collision fails.

GateM fails if any of these hold:

- A manifest pointer does not resolve.
- The merged manifest has two items with the same identity.
- The manifest contains a core key the engine does not define.
- The schema version is newer than the engine supports.
- A canonical markdown file begins with a front matter block (§5.4).
- A skill's `name` differs from its directory name (Agent Skills specification, I12).

Extension keys go in reverse-domain namespaces that the implementer owns. The engine carries unknown namespaced keys through unchanged and does not interpret them (§5.4).

The manifest uses only strings, booleans, numbers, arrays, and tables. Dates and YAML anchors are not allowed (§5.4).

### Step 5. Harnesses

- One YAML definition per harness. It covers destination paths, front matter convention (which fields, in what order), filename patterns, and harness-specific metadata (§5.5).
- Render harnesses in parallel and independently. Output for one harness must not depend on another (I8).
- Two harnesses must not write the same destination path. Gate2 fails if they do (I9).
- The engine emits only what the declared harnesses need.
- Front matter `FM(entry, harness)` (I11):
  - Written from the manifest entry, never from the canonical file.
  - Fields in the convention's order, serialized as YAML between `---` lines, followed by one empty line.
  - A convention that selects no fields produces no block.
- Scoping preservation (§5.5): a scoped rule must not be folded into always-active root text without its condition.
- Verify every harness's current format from its own documentation before writing its YAML.

Config (§5.5): the config selects the harnesses and supplies context (a string-to-string map). Config lives only in root hosts and never ships.

### Step 6. Attribution, traceability, and drift

- **Attribution markers** (§5.6): every managed region states the content package and version, and the engine version.
- **Traceability README** (§5.6): one per rendered folder. It maps each rendered file to its canonical source (repo, version, path) and back to the destination.
- **Drift check** (§5.7): `sync --check` re-renders in memory, diffs against committed output, exits non-zero on any difference, and never writes. A hand edit inside a managed region fails it.
- **Explain mode** (§5.3): for each unresolved directive, report the stage that left it unresolved and the context present at that stage.
- Report context keys and provenance, but redact all values. Escape diagnostic text and test that
  provider secrets, template facts, and terminal controls do not leak (§5.3).
- **Managed regions**: generated content lives in marked blocks. Text outside the markers must never be overwritten (§6.2).

### Step 7. Trust and safety (§5.8)

- Canonical content is trusted.
- Validate used slot values against §5.8 before interpolation, including build-fact values. Its
  fixed Unicode 16.0 property and control-character exceptions are normative, not local defaults.
  A rejected value stays as a literal slot with a failure diagnostic; never strip characters silently.
- If you ship the engine as a binary, ship checksums (`SHA256SUMS`) and verify them before every render.
- Construct the include map only from UTF-8 files contained in the package root, including after
  symlink resolution. Test rejected paths, unavailable files, cycles, and limit failures. The default
  per-file limits are depth 32, 1,024 include attempts, and 1,048,576 UTF-8 output bytes; record any
  explicitly configured alternatives with the package.

### Step 8. Distribution and versioning

Follow the user's answer to Question 3.

- Content versions map to a canonical git commit through a tag (§5.6).
- Use SemVer for each content package.
- The envelope ships only content that a manifest references (§5.4). Config never ships.
- Consumers pin the envelope version, not the canonical markdown (§4, Envelope).

## 5. Verification

### Fixtures

Layout (`fixtures/README.md`):

- Single-file case: `case.json`, `input.md`, `context.json` (S2 only), `facts.json` (S1 only, optional), `partials/`, `expected.md`.
- Tree case: `input/` (package tree) and `expected/` (expected tree after S1).
- `case.json` gives the stage, the invariants exercised, and the expected gate result. A `requires` field lists optional families (for example `["ejs"]`). Skip the case if the engine does not implement that family.
- A tree case declares its exact canonical markdown set in `case.json`'s `canonical` list. This is
  test-harness input, not a proposed manifest schema. Every other file is carried byte-for-byte.

Runner behavior:

1. For each case, run the stage named in `case.json`.
2. For S1 cases, pass `facts.json` as build facts when present.
3. For S2 cases, pass `context.json` as context.
4. Run the gate named in `case.json` and check its result.
5. Compare the result's `.text` with `expected.md`, or the canonical files under `expected/` for tree
   cases. Convert CRLF/CR to LF and remove trailing ASCII spaces/tabs per §5.0; do not normalize
   anything else. Pass diagnostics to the gate too. Require identical relative file sets in tree
   cases, and compare non-canonical files as bytes (I10), without text decoding or normalization.
6. Re-run Gate2-passing S2 output to check I6. Re-run each stage with identical explicit inputs to
   check I1. Do not require rejected output to be a fixed point. A single golden-file comparison
   does not establish either invariant for all inputs.

See the [fixture coverage table](../fixtures/README.md#coverage) for the current cases. Report passed,
failed, and skipped cases separately, including the optional family responsible for each skip.
The fixtures do not cover manifests or front matter, which are explicitly deferred. Implement the
runner and project-specific tests in the implementation repo, not in this specification repo.

### Gaps you must cover yourself

Write tests for these, and label them as project tests, not spec conformance:

- Manifest and merge rules (I12, I13, I14, I15)
- Harness isolation and path disjointness (I8, I9)
- Front matter determinism (I11)
- Idempotence of stage 2 under varied inputs (I6, beyond the static fixtures)
- Gate behavior for each GateM condition
- Include cycles, declared depth/count/byte limits, and package-root containment (§5.1)
- Single-pass chained or cyclic slot values, directive tokens assembled across boundaries, and
  context-created fence boundaries; rejected output need not satisfy I6
- Standard escaped/unescaped EJS output, deterministic inputs, pass ordering, and fenced-region
  preservation across template control flow
- Context safety, explain-output redaction, attribution, traceability, and drift-check non-mutation

Optional: property-based tests of invariants I1–I15 (§5.0).

## 6. Free surfaces (choose and record)

These parts are free (§7). Choose a format, record it in the decisions log, and keep it stable:

- Attribution marker wording and syntax
- Traceability README layout
- CLI command names and flags (beyond `sync`, `sync --check`, `--explain`)
- Explain output layout, within the required redaction and provenance rules
- Harness YAML field names
- The provisional implementation schema (§5.4 "Open"). Version and label it explicitly; it is not
  evidence that manifests are portable to other implementations.

## 7. Common mistakes (check before finishing)

- Visible slot delimiters such as `{{var}}`. Use HTML comments for includes and slots; optional
  build-time EJS is a separate family (§5.1, §6.4).
- Per-harness forks of canonical text. Output must come from one source (§6.4).
- Copying shared content into each repo instead of referencing it (§6.4).
- Engine walking the file tree. Discovery belongs in the envelope (§6.2).
- Folding a scoped rule into a root file without its condition (§6.4).
- Stage 1 reading context or harness (I2).
- Stage 2 resolving includes or EJS (§5.2).
- Recursively expanding inserted slot values, rebuilding inventory from output, or promising I6
  for rejected renders (§5.0–§5.3).
- Evaluating EJS before includes, changing its escaping convention, or reading undeclared ambient
  state from a template (§5.1).
- The renderer failing on unknown content. Only the gate may fail (§5.3).
- Adding manifest keys outside a reverse-domain namespace (§5.4).
- Dates or YAML anchors in the manifest (§5.4).
- Putting front matter in canonical files. It is generated from the manifest entry (§5.4).
- Config shipping inside the package (§5.4).

## 8. Definition of done

- [ ] User answered Questions 1–3, and the answers are in `docs/decisions.md`.
- [ ] Engine passes every fixture case at the pinned spec commit for each family it supports, with the gate result from each `case.json`; skipped families are reported.
- [ ] Gate1, Gate2, and GateM each have tests for their failure conditions.
- [ ] The provisional implementation schema is drafted, reviewed by the user, versioned, and clearly distinguished from a future published mdcast schema.
- [ ] Merge rules have tests for I13, I14, and I15.
- [ ] Each declared harness has a YAML definition checked against its current documentation.
- [ ] `sync --check` detects a hand edit inside a managed region.
- [ ] Used context values follow the exact §5.8 policy, and diagnostics redact values and escape controls.
- [ ] Traceability README and attribution markers are generated and tested.
- [ ] Distribution works for the chosen option from Question 3.
- [ ] Every free-surface choice is recorded in `docs/decisions.md`.
