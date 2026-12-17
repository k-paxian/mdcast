![mdcast — Write once. Reach everyone.](assets/banner.png)

# mdcast

> **Write shared instructions once. Publish a version. Render the files each consumer needs.**

mdcast is a documented architecture and specification for distributing Markdown instructions to
AI tools and people. It separates **what the instructions say** from **where they are used** and
**how each tool expects them to be stored**.

An author maintains shared guidance in one place. Each consuming repository selects a package
version, supplies its local values, and renders the appropriate instruction files or human-readable
guides. Generated files identify their source, and re-rendering reveals whether they have drifted.

The design rests on three choices:

- **Transfer the reasoning, not a required product.** Explain the boundaries and tradeoffs so a team
  can implement the design in-house, adapt an existing tool, or replace its renderer later.
- **Reuse the infrastructure.** Deliver content through existing package, build, and review systems
  rather than require a second package ecosystem.
- **Do mechanical work without inference.** Given declared inputs, building, rendering, and
  validation are deterministic operations. They need no model calls or token budget.

**Status: v0.3.0-draft.** This is a specification, not an installable tool. The repository contains
documentation and static fixtures only. The manifest schema is still open (§5.4); the fixtures cover
part, not all, of the contract. `mdpress` is the name used for a reference renderer in the
[implementation notes](docs/reference-implementation.md), not a CLI shipped here.

## Reading paths

- **Understand the idea:** read [the problem](#1-the-problem), [the idea](#2-the-idea), and
  [the benefits and limits](#3-why-mdcast). No implementation knowledge is needed.
- **Build an implementation:** use the [vocabulary](#4-core-concepts),
  [normative specification](#5-the-specification), [worked example](#66-worked-example-informative),
  and [implementation guide](docs/implementation-guide.md).
- **Explore or contribute:** see the [static fixtures](fixtures/README.md),
  [ecosystem examples](docs/reference-implementation.md), and [contribution guide](CONTRIBUTING.md).

---

## 1. The problem

Imagine that a team maintains the same deployment guidance in several repositories. Developers
read it in a guide; AI tools read it in instruction files and skills. The guidance is shared, but
project names, owners, filenames, and metadata differ.

Copying the text works until something changes:

- **A policy changes.** Every copy needs an update, and a missed copy keeps the old rule.
- **A tool uses a different layout.** The team maintains another version of the same guidance just
  to satisfy that tool's paths and metadata requirements.
- **A repository needs local details.** A project name or team contact becomes another reason to
  fork otherwise shared text.
- **Someone edits a generated file.** The edit may be lost on regeneration, or the file may no
  longer match the source it claims to represent.
- **A reviewer asks where an instruction came from.** Without source and version information,
  answering requires reconstructing its history by hand.

The problem is not Markdown itself. It is the lack of an explicit relationship between **reviewed
source**, **a distributed version**, and **the files consumers actually read**.

## 2. The idea

**Keep the shared text in one source, distribute it as a versioned package, and derive each
consumer's files from that package.**

The lifecycle has five steps:

1. **Author.** Write plain Markdown. Keep names, descriptions, targeting, and other metadata in a
   manifest rather than in tool-specific copies of the text.
2. **Build.** Assemble shared fragments and evaluate any supported build-time template logic. Leave
   placeholders for values that belong to the consuming repository.
3. **Distribute.** Publish through the ecosystem's package mechanism. Consumers select and pin a
   package version, just as they do for a software dependency.
4. **Render.** Supply local values and select target definitions. The renderer fills the placeholders
   and produces each target's paths, filenames, and metadata without forking the shared guidance.
5. **Review and maintain.** Commit the rendered files with source attribution. After an update,
   re-render and compare; a difference reveals stale output or an edit inside a managed region.

```mermaid
flowchart LR
    SRC["Shared Markdown + metadata"] --> BUILD["Package build"]
    BUILD --> PKG["Versioned package"]
    PKG --> RENDER["Consumer render"]
    LOCAL["Local values + target definitions"] --> RENDER
    RENDER --> AG["AI-tool instruction files"]
    RENDER --> HU["Human-readable guides"]
```

### A small example

An author writes this instruction once:

```markdown
Before deploying <!-- slot:project.name -->, run its tests.
```

The `slot` comment marks a value supplied at consumer render time:

| Consumer context | Rendered instruction |
|---|---|
| `project.name = shop` | Before deploying shop, run its tests. |
| `project.name = billing` | Before deploying billing, run its tests. |

The wording is shared; the project name is local. A target definition determines whether the
instruction appears in an AI tool's file or a human-readable guide. Target-specific metadata is
added from the manifest, not copied into the source body. The
[worked example](#66-worked-example-informative) expands this into a complete skill.

### Why two stages?

The package author knows the shared structure. The consumer knows the local context. Resolving each
at the appropriate stage avoids publishing a separate package for every repository.

| Stage | Resolves | Result |
|---|---|---|
| **1 — package build** | Includes of shared fragments and optional EJS template logic | Shared content with consumer slots still present |
| **2 — consumer render** | Slots, target layouts, and target-specific front matter | Consumer files; no build-time template evaluation |

Consumers receive structurally assembled Markdown. They fill slots and apply target definitions;
they do not need to resolve the author's includes or run the author's template logic.

---

## 3. Why mdcast

The benefit is not fewer Markdown files. It is **fewer independently maintained versions of the
same guidance**, with an explicit path from source to output.

| Who benefits | What becomes easier | Mechanism |
|---|---|---|
| Instruction authors | Change shared guidance in one place instead of editing each copy | Canonical Markdown and reusable fragments |
| Consuming teams | Adopt a reviewed version on their own schedule without hard-coding local details into it | Versioned packages and consumer context |
| Teams using several AI tools | Keep the same guidance across different file layouts | Target definitions stored as YAML data |
| Documentation maintainers | Reuse relevant guidance for people and agents | Shared fragments rendered into both kinds of output |
| Reviewers and maintainers | Identify a file's source and notice unregenerated or hand-edited output | Attribution, traceability, and re-render comparison |
| Teams operating the workflow | Repeat mechanical generation without model availability, inference latency, or token charges | A deterministic build and render pipeline |

### Why publish an architecture rather than a tool?

A tool gives a team something it can run. A documented architecture gives it a design it can
understand, evaluate, and implement on its own terms. These are different benefits, not competing
definitions of value.

Adopting a tool also means accepting its integration choices, release cycle, and maintenance path.
That can be the right tradeoff. But a team should be able to keep the underlying design when its
tooling needs change. Keeping the contract outside any one codebase makes those choices explicit
rather than leaving them to be inferred from an implementation.

mdcast's contribution is therefore not a claim that nobody has generated instruction files before.
It is a coherent set of decisions about **what is shared, what stays local, when values are
resolved, and how the result remains traceable**. Those decisions are useful to both people choosing
a system and agents helping build one.

When AI-assisted implementation makes building locally more practical, a reusable design offers
another route to adoption: transfer the reasoning instead of requiring adoption of the original
codebase. A team can start from explicit decisions and expected behavior rather than reconstructing
the architecture from code or asking a model to invent it again. The value is in the quality of
those decisions, not in making the implementation difficult to reproduce.

Implementation independence is not maintenance independence. Building or adapting a renderer still
requires work. It also does not mean that today's implementations are interchangeable: the shared
manifest schema remains open. The benefit is an explicit basis for choosing, adapting, or replacing
an implementation—not a promise of a cost-free switch.

### Reuse the infrastructure; define the missing behavior

Markdown instructions are a new kind of package content, not automatically a reason to create a
new package manager. The design starts by assigning each responsibility to the system that already
owns it:

| Responsibility | Reuse |
|---|---|
| Resolve package versions and transitive dependencies | The consumer ecosystem's package manager and existing pinning or lockfile mechanism |
| Publish, fetch, authenticate, and verify package artifacts | The chosen registry and its established client and integrity mechanisms |
| Build artifacts and track build inputs | The existing build system and release workflow |
| Version and review source and generated changes | Git and the team's existing review process |
| Complete slots, preserve targeting, and emit attributable instruction files | The instruction-specific rendering contract defined here |

An npm envelope uses npm-compatible packaging and the consumer's existing package manager. A Cargo
envelope uses Cargo's package machinery. The instruction manifest describes content and rendering;
it is not a competing authority for package versions or dependency resolution. There is no need
for a parallel mdcast package graph or a second dependency lockfile for the same packages.

Keep **dependency state** separate from **rendered-output state**. A native lockfile answers which
package artifacts were selected. Attribution, slot inventory, and output ownership answer how those
artifacts became consumer files. Rendering may need that additional metadata; it does not need to
resolve the dependencies again.

A package lock also does not make arbitrary rendering deterministic. Exact packages are one input;
build facts, local context, target definitions, and renderer behavior still need explicit rules.
Reuse the established guarantee, then specify the missing one—do not claim either replaces the other.

This boundary reduces the amount of infrastructure a renderer must own and a team must integrate.
The tradeoff is ecosystem-specific envelopes rather than one universal installer. Native tooling's
availability, trust model, and limitations still matter; reuse is a design discipline, not a claim
that every existing system already solves every instruction-specific concern.

### The judgment behind the design

| Choice | Reason | Tradeoff or boundary |
|---|---|---|
| Separate shared text from target metadata | A change in file layout should not require rewriting the guidance | The manifest and source pointers must stay aligned; existing skills may need an authoring conversion |
| Separate package build from consumer render | Resolve shared structure once and local values where they are known | Two stages need a clear package boundary and a carried slot inventory |
| Keep discovery out of the engine | Workspace conventions should not become rendering rules | Each ecosystem still needs an integration layer |
| Describe target layouts as data | Paths and metadata mappings should be inspectable without reading renderer code | A mapping cannot create a capability the target does not support; scoping still has to be preserved |
| Reuse package, build, and review infrastructure | Add instruction-specific rendering without introducing a parallel dependency-management stack | Ecosystems need integration envelopes; native tooling's trust model and limits still apply |
| Use deterministic tooling for mechanical transformations | Avoid repeated inference for decisions already captured in the contract | Authors still need judgment; missing inputs produce diagnostics rather than guessed values |
| Make generated output attributable and reviewable | A reader should be able to connect an instruction to its source and version | More generated files and metadata are maintained; provenance does not prove instruction quality |

These reasons matter more than the particular reference tool. A precise contract lets an
implementation change while preserving the decisions that made the system worth adopting.

### No model calls in the rendering pipeline

AI can help write the guidance, evaluate its design, or build a renderer. None of those uses makes
an LLM a required component of package build or consumer render. Given the declared inputs, an
ordinary program expands includes, fills slots, writes target files, and reports validation failures.
It does not need an agent session to decide what each directive means.

**Use judgment to establish the rules; use deterministic tooling to apply them.** A missing value
stays unresolved and fails its gate instead of triggering a model call to invent an answer.

This is the precise sense in which rendering can be **tokenless**: the core pipeline spends no
inference tokens. Authoring with AI is optional, and a consuming agent still spends context tokens
when it reads the resulting instructions. Package downloads, build execution, and maintenance also
retain their ordinary costs. Optional context providers have their own costs; they are not needed
to turn supplied values into output.

The adoption argument is therefore **a thought-through design, minimal new dependencies, and no
required inference in the repeated workflow**. It is not zero maintenance, zero context cost, or a
guarantee that every team should build its own implementation.

### What the design does—and does not—promise

- **Drift is detectable, not impossible.** A consumer's re-render comparison detects differences
  from the expected managed output. It does not stop someone editing a file or ensure that a
  consumer adopts a newer package version.
- **Shared wording does not guarantee correct behavior.** The instructions still need review.
  mdcast records their provenance; it does not prove that they are safe, correct, or followed by an
  AI tool. Runtime behavior remains the tool's responsibility.
- **Common source does not mean identical output.** Local values, selected entries, target metadata,
  and file layouts can differ. The shared guidance does not need to be copied and maintained again.
- **No mdcast-specific service is required.** Distribution can use existing package infrastructure
  or Git. A team still needs a renderer and integration with its own workflow; this repository
  specifies those contracts rather than supplying a finished product.
- **Fewer new dependencies does not mean no dependencies.** Reuse existing infrastructure and
  suitable libraries where they fit. The aim is to avoid unnecessary new services, package systems,
  and inference requirements—not to replace established components with unmaintained local copies.

mdcast is most useful when guidance is shared across repositories, tools, or audiences. For one
small instruction file with no shared consumers, maintaining it directly may be simpler.

Package registries handle delivery; AI tools define the files they read. mdcast explains and
specifies the rendering and provenance contract between them.
[Appendix A](#appendix-a-prior-art-informative) places that design alongside related tools and
standards. Their existence is useful context, not a requirement for mdcast to invent a different
mechanism for every step.

---

## 4. Core concepts

This vocabulary is a reference for the specification. The overview above does not require learning
every term first.

| Term | Meaning |
|---|---|
| **Canonical content** | The authoritative Markdown source: versioned, reviewed, and free of front matter. |
| **Fragment** | A reusable unit of canonical content, such as an instruction, skill, or guide section. |
| **Directive** | An instruction to the renderer embedded in the source: an include, a slot, or an EJS expression. |
| **Manifest** | The versioned logical model for config and content. It is assembled from hosts, not tied to one file format (§5.4). Its schema is still open in this draft. |
| **Content** | Manifest entries that identify fragments and declare their metadata, targeting, and source-file pointers. |
| **Config** | A consuming repository's selected harnesses and supplied context. It lives in root hosts and is not shipped with content. |
| **Host** | A place where manifest values are written. Root hosts carry config and/or content; package hosts carry content only. Package hosts can also be inferred from package files. |
| **Root** | The directory that owns the workspace configuration; the repository root for a single-repository workspace. |
| **Context** | A map of string values supplied by the consumer for slot resolution. |
| **Build facts** | String values fixed at package build time, available to stage 1 and carried into enriched context. |
| **Include map** | An immutable map of package-root-relative paths to partial text or an unavailability reason, supplied by the envelope. |
| **Limits** | Explicit bounds on include expansion and stage 1 output. They are part of the build inputs. |
| **Enriched context** | Build facts combined with consumer context for stage 2. A build fact takes precedence over a consumer value for the same key. |
| **Harness** | A rendering target defined in YAML: destination paths, filename patterns, front matter conventions, and target-specific metadata. |
| **Front matter** | A metadata block at the top of a Markdown file. When a target requires it, the renderer produces it from the manifest entry. |
| **Render stage** | One of two phases: stage 1 assembles package content; stage 2 produces consumer output. |
| **Render** | Producing output from canonical content and context for each declared harness. |
| **Inventory** | The set of active slot keys in stage 1 output, excluding slots inside code fences. |
| **Gate** | A validation step that rejects an incomplete or invalid result. Rendering preserves unresolved directives; the appropriate gate reports failure. |
| **Engine** | The implementation that processes Markdown and manifests. It does not discover projects or manifest hosts. |
| **Envelope** | The native package and ecosystem-specific integration used to discover and deliver content. Consumers resolve and pin its package version (§6.3). |
| **Extension namespace** | An implementation-owned reverse-domain prefix for additional manifest keys (§5.4). |

**Meta-harness** is a reserved target class for orchestration above individual tools, such as
cross-repository coordination or session memory (§5.5). It is not needed to understand or implement
the basic rendering flow. See [metaharness.tools](https://metaharness.tools/) for that orchestration
sense of the term.

---

## 5. The specification

Conformance language: **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** have the meanings
defined by [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174). Section 5 defines the normative contract;
everything outside it is informative. Section 9 summarizes the requirements but does not add to them.

### 5.0 Normative core in formal notation

This section states the core of §5.1–§5.5 as a grammar, signatures, semantics, and invariants. Where this section
and the prose disagree, this section governs.

**Grammar** (EBNF; `? … ?` denotes informal text):

```
directive = include | slot | ejs ;
include   = "<!-- include:" path " -->" ;
slot      = "<!-- slot:" key " -->" ;
ejs       = "<%" [ "=" | "-" ] expr "%>" ;
path      = ? any text without " -->" ? ;
key       = segment { "." segment } ;
segment   = ? one or more ASCII letters, digits, or "_" ? ;
expr      = ? any text without "%>", evaluated with EJS semantics ? ;
```

**Signatures:**

```
Markdown   = Markdown text; canonical source bodies have no front matter (§5.4)
Context    = map from key to string value, supplied by the consumer and by config (§5.4)
BuildFacts = map from key to string value, fixed when the package is built
Includes   = immutable map from package-relative path to Markdown or an unavailability reason
Limits     = maximum include depth, expansion count, and UTF-8 output bytes per canonical file
Harnesses  = non-empty list of harness definitions (§5.5)
Inventory  = set of keys of slot directives outside code fences in S1 output
Entry      = one manifest item (§5.4)
Hosts      = list of host values, each tagged with its layer (§5.4)
Result     = rendered Markdown (.text) and ordered diagnostics (.diagnostics)
Destination = assembled files (destination path -> bytes) and render diagnostics
Package    = stage 1 files, build facts, limits, and the original slot inventory

S1    : Markdown × Includes × BuildFacts × Limits -> Result
S2    : Markdown × Context × Harness -> Result
Render: Markdown × Context × Harnesses -> Map<Harness, Result>
Gate1 : Result -> {pass, fail}
Gate2 : Harnesses × Map<Harness, Destination> × Inventory × Context -> {pass, fail}
GateM : Manifest × Package -> {pass, fail}  -- manifest checks (§5.4)
Merge : Hosts -> Manifest | fail  -- §5.4; fails on an unresolved conflict
FM    : Entry × Harness -> FrontMatter  -- front matter block (§5.5)
```

These signatures describe one content body. S1 and S2 return its text and diagnostics; Render
applies S2 independently for each harness. File assembly then applies harness paths, front matter,
attribution, and traceability to produce each Destination. Gate2 scans those complete files and
their diagnostics as well as checking the original inventory. Re-rendering the body does not append
another front matter block or another attribution marker.

**Semantics.** These rules define the output. Every conformant engine computes the same text, except
in the free surfaces of §7.

- S1 expands includes first, in source order, depth first. `include(path)` reads only from `Includes`;
  paths remain relative to the package root at every nesting level. Remove exactly one trailing
  line-ending sequence (LF, CRLF, or CR) from the expanded partial before substitution. Missing or
  rejected paths, cycles, and limit violations leave the failing directive verbatim and record a
  diagnostic. §5.1 defines path and limit rules.
- S1 then evaluates the assembled document as one EJS template, with `BuildFacts` in scope. `<% … %>`
  executes template logic; `<%= … %>` emits EJS-escaped text; `<%- … %>` emits unescaped text.
  EJS-produced text is not evaluated again and cannot trigger another include pass. If evaluation
  fails, keep the entire pre-EJS document and record a diagnostic for each active EJS directive.
  An engine without EJS support leaves those directives verbatim. §5.1 defines the input contract.
- S1 does not substitute slots. Slots in content retained by template logic survive unchanged.
- S2 locates slots and code fences in its input once, then replaces each active `slot(key)` with the
  corresponding literal string from `Context`. An empty string is a defined value. A missing or
  unsafe value leaves the directive verbatim and records a diagnostic. Inserted strings are not
  scanned for further substitutions during that render. Active include/EJS directives in S2 input
  are retained and recorded as failures, not evaluated.
- Code-fence contents are opaque. Regions protected in the original source or an included partial
  remain protected throughout S1; any additional fences in the assembled document are protected
  before EJS evaluation. Template logic that would remove, duplicate, or modify a protected region
  is an evaluation failure. S2 preserves its input's protected regions. Gates parse the resulting
  text afresh, so directives exposed or assembled by substitutions are still detected.
- Code fences follow the fenced-code-block rules of CommonMark **0.31.2**, including container
  blocks, tilde fences, fence lengths, and unclosed fences.
- `S1` and `S2` apply to each file of the canonical markdown set (§5.1). Other files are unchanged.
- `FM(e, h)` writes the fields that the front matter convention of `h` selects, in the convention's order,
  with values from `e`. A convention that selects no fields yields no block.
- `Merge(hosts)` gives each scalar key the value from the most local layer that sets it. List-valued keys union
  across all layers. Map-valued keys merge key by key under the same rule. Within one layer, the envelope's
  declared order applies to conflicting scalar values. If no order applies, the merge fails (§5.4).
- `Enriched(f, c)[k]` is `f[k]` if the build-time facts `f` define `k`, and `c[k]` otherwise. Build-time facts
  win over consumer context (§5.2).

**Invariants.** These are the test oracle. An engine's own test suite MAY check them with property-based tests over
generated inputs. The fixtures in this repository stay static (fixtures/README.md).
Worked examples are informative.

- **I1 Determinism:** with conforming inputs and a fixed optional-family capability,
  S1(x, p, f, l) = S1(x, p, f, l), and S2(m, c, h) = S2(m, c, h). Include content and limits are inputs,
  not ambient state. EJS templates obey the deterministic-input contract in §5.1.
- **I2 Stage separability:** S1 takes Markdown, an immutable include map, build facts, and limits.
  It takes no consumer Context and no Harness.
- **I3 Fence literalness:** directives inside protected code-fence regions are never processed.
  Protected text is retained once, in source order, unchanged except for an included partial's
  final line-ending removal under the include rule.
- **I4 Pass-through:** a failed resolution retains the directive verbatim in that pass's output;
  failed EJS evaluation retains the whole pre-EJS document. Later template selection can omit
  unfenced text, but cannot erase an earlier failure diagnostic.
- **I5 Slot preservation:** S1 never resolves a slot. Slots in retained content, including included
  partials, remain verbatim. Template logic can omit unfenced content; that is not slot resolution.
- **I6 Admitted fixed point:** if Gate2 passes for a render, then for every harness h,
  S2(S2(m, c, h).text, c, h).text = S2(m, c, h).text. No fixed point is promised for rejected output.
- **I7 Gate soundness:** Gate1 fails on a stage 1 failure diagnostic or an active include/EJS
  directive in its output; deferred slots are allowed. Gate2 fails on a failure diagnostic, any active
  include/EJS/slot directive in destination output, any original inventory key absent from context,
  unsafe interpolated values, or a destination-path collision (§5.3, §5.8).
- **I8 Harness isolation:** Render(m, c, H)[h] = Render(m, c, [h])[h] for every h in H. A harness's
  output does not depend on the other harnesses declared with it.
- **I9 Path disjointness:** no two harnesses in H write the same destination path. Gate2 fails
  otherwise.

- **I10 Verbatim carriage:** a file outside the canonical markdown set is identical in input and output.
- **I11 Front matter determinism:** `FM(e, h)` depends only on the entry `e` and the harness `h`.
- **I12 Manifest gate soundness:** GateM(M, P) = fail if a manifest pointer does not resolve in P, if the merged
  manifest has two items with the same identity, if it has a core key the engine does not define, if its schema
  version is newer than the engine supports, if a canonical markdown file begins with a front matter block, or if
  a skill's `name` differs from its directory name (Agent Skills specification).
- **I13 Merge precedence:** Merge(hosts) gives each scalar key the value of the most local layer that sets it.
  List-valued keys are the union of all layers. Map-valued keys merge key by key. Within one layer, hosts that set one
  scalar key to different values are ordered by the envelope's declared order. Where no order is declared, Merge
  fails. Equal values do not conflict.
- **I14 Scale invariance:** adding a package to a workspace does not change Merge for any existing package. A change
  to a root host changes the root layer, and through it the merged manifest of every package in that workspace (I15).
- **I15 Input locality:** a package's merged manifest depends only on the root hosts of the workspace that built it,
  its own files, and the shipped manifests of its installed dependencies. It does not depend on any other package's
  local hosts.

**Comparison.** Canonical Markdown is compared after converting CRLF and CR to LF and removing
trailing ASCII spaces and tabs from each line. Blank lines, leading whitespace, and the presence or
absence of the final newline remain significant. No other normalization is permitted. Files outside
the canonical Markdown set are compared as raw bytes (I10).

### 5.1 Canonical content and directives

Canonical content **MUST** be plain markdown with no front matter (§5.4). Directives come in **two families**, handled
separately:

**HTML-comment directives** — transparent to any markdown renderer:

- **Include** — `<!-- include:partials/<name>.md -->`
  pulls a partial document into the source at render time. A shared fragment lives once.
- **Slot** — `<!-- slot:<dotted.key> -->`
  marks a fragment of text to be replaced by renderer-generated content, resolved from the render
  context. Slotted islands **MUST** use HTML comments (not visible delimiters such as `{{var}}`) so
  they remain transparent to any markdown renderer.

HTML comments are the chosen syntax for the two HTML-comment directives for backward compatibility and
transparency. They are part of standard markdown ([CommonMark](https://spec.commonmark.org/)), so editors, forges, and renderers pass them through
unchanged, and a renderer that does not know mdcast ignores them. Canonical files stay valid markdown,
and the directives do not show in rendered output. Visible delimiters such as `{{var}}` break both
properties (§6.4).

**[EJS](https://ejs.co/) directives** — template logic:

- `<% … %>` template logic, `<%= … %>` escaped output, and `<%- … %>` unescaped output, processed as
  a **separate pass** after include expansion. EJS is
  structural and resolves at **stage 1**. EJS is an **optional family**: an engine that does not
  implement it **MUST** keep every EJS directive verbatim and fail the gate (Gate1), so a package
  that uses active EJS renders successfully only on an engine that supports it (§5.0).

This family defines the three tag forms shown above, with plain `%>` closing delimiters. Custom
delimiters, EJS comment/literal-open tags, and whitespace-trimming tag forms are outside this profile.
If encountered outside protected code fences, they **MUST** leave the pre-EJS document unchanged
and make Gate1 fail, rather than being silently interpreted according to a library-specific option.

**EJS input contract.** Canonical EJS templates **MUST** be deterministic functions of the assembled
source and declared build facts. They **MUST NOT** read time, randomness, the environment, the
filesystem, the network, or other ambient state. Supply such information explicitly as build facts
instead. A template with undeclared dependencies is non-conforming input; I1 does not promise
reproducibility for it. This is an authoring requirement, not a claim that an EJS library is a
sandbox. Canonical template code remains trusted build-time code (§5.8).

`<%=` follows EJS's standard XML escaping (`&`, `<`, `>`, `"`, and `'`); `<%-` does not escape the
value. For example, `<%= "<tag>&" %>` produces `&lt;tag&gt;&amp;`, while `<%- "<tag>&" %>` produces
`<tag>&`. Engines **MUST NOT** silently substitute a different escaping convention.

Rendering rules:

- Directives inside **code fences MUST remain literal** — a fenced block is content, not a directive.
- Unresolved include and slot directives **MUST** retain their HTML-comment syntax. Ordinary
  Markdown views hide comments; code examples can show them literally. EJS is visible template
  syntax. Active EJS **MUST NOT** remain in an admitted package; fenced EJS examples stay literal.
- Include paths **MUST** be normalized, package-root-relative POSIX paths. Absolute paths,
  backslashes, colons, empty path segments, and `.` or `..` segments are rejected; no URL decoding
  or path normalization can turn a rejected path into an accepted one.
- The envelope **MUST** construct an immutable include map from UTF-8 files whose resolved paths
  remain inside the package root, including after symlink resolution. It **MUST NOT** expose
  outside-package content through that map. Missing, invalidly encoded, or rejected entries are
  unavailable; an include that names one remains literal, with a failure diagnostic.
- The engine **MUST** detect include cycles on the active expansion stack. Reusing a partial in
  separate branches is allowed. The engine never performs filesystem lookup itself.
- Include depth, expansion count, and output-byte limits **MUST** be explicit stage 1 inputs. Defaults
  are depth **32**, **1,024** include attempts, and **1,048,576** UTF-8 output bytes per canonical file.
  Each limit **MUST** be a positive integer; invalid limits retain the input and fail Gate1.
  Depth counts active include directives; attempts are counted in depth-first source order. A
  rejected attempt is counted too. An include that would exceed a limit remains verbatim. An
  oversized input is retained unchanged with a failure diagnostic. EJS output beyond the byte limit
  is an evaluation failure. Configured limits are recorded with the built package; implementations
  **MUST NOT** silently change them. A separate runtime resource failure fails the build rather than
  producing a successful artifact with different semantics.
- The canonical markdown set is the set of files named by manifest entries, plus `references/**/*.md`
  inside a skill directory. Every other file, including `scripts/` and `assets/`, is carried
  byte-for-byte, and no directive is resolved in it (I10).
- An implementation **MAY** support additional directive families, but **MUST NOT** change the
  semantics of the two defined families.

### 5.2 Two-stage rendering

Rendering happens **twice**, split by what is knowable when:

- **Stage 1 — package build.** The canonical repo's pipeline resolves **includes** and **EJS**
  (structural resolution), using the immutable include map and recorded limits. **Slots are not
  substituted.** Slots in content retained by template logic are what ship in the package.
- **Stage 2 — consumer render.** At the destination, the renderer runs again over the installed
  content with **enriched context**: package build facts combined with values from consumer
  providers. Build facts win when both supply a key. The renderer fills slots and produces output
  for each declared harness.

The split is by knowability: includes and template logic are content structure, fixed at build time;
slots carry context-dependent data knowable only at consumption. A consumer receives structurally resolved,
otherwise inert markdown and runs slot completion only — **no partial resolution, no template engine,
at stage 2**.

```mermaid
flowchart TD
    subgraph S1["stage 1 · package build"]
        C["canonical markdown"] --> RES1["resolve includes + EJS"]
        RES1 --> KEEP["slots left intact"]
    end
    KEEP --> PKG[("package content")]
    subgraph S2["stage 2 · consumer render"]
        PKG --> RES2["resolve slots"]
        CTX["enriched context + declared harnesses"] --> RES2
        RES2 --> OUT["final output"]
    end
```

An implementation **MUST** keep the two stages separable: stage 1 output **MUST** be renderable
independently of any consumer context.

The package **MUST** carry its build facts, stage 1 limits, and the slot inventory derived from the
completed stage 1 files, outside code fences. Stage 2 **MUST** use that original inventory, including
on a second render; it **MUST NOT** reconstruct the inventory from substituted output. Slot values
are literal text, not recursive templates. If a value or a boundary between values creates an
active directive, Gate2 rejects the output rather than expanding it again.

For example, with input `<!-- slot:a -->` and context `a = "<!-- slot:b -->"`, `b = "done"`, one
render produces `<!-- slot:b -->`, not `done`. Gate2 rejects that active slot. A second render might
change the rejected text; that is why I6 applies only to accepted output.

### 5.3 Fault tolerance and validation

Rendering **MUST** be fault-tolerant, like HTML passing unknown markup through rather than erroring:

- A resolution pass **MUST** retain directives it cannot resolve verbatim, rather than guessing a
  value or silently replacing them with empty text. Failed EJS evaluation retains its complete
  input document. The renderer **MUST NOT** fail merely because it encounters unknown content.
- Later template selection can omit unfenced text, but failure diagnostics survive that selection
  (I4). Retained directives **MUST** keep their original spelling. A partial context **SHOULD** still
  yield a mostly complete diagnostic preview, not an accepted incomplete artifact.

Because pass-through can hide holes, **detection is separated from rendering**:

- The renderer **MUST** record a diagnostic and emit a warning for every directive it cannot resolve
  at the current stage. S1 slots are deliberately deferred; they are not failures or warning cases.
- **Gate1** **MUST** fail if include expansion or EJS evaluation recorded a failure, even if later
  template logic removes the failing text. It also fails if an include or EJS directive remains
  outside code fences. Slots alone do not make Gate1 fail.
- **Gate2** **MUST** fail if a render recorded a failure; if an include, EJS, or slot directive remains
  outside code fences in any complete destination file; if an original inventory key is absent from
  enriched context; if an interpolated value fails §5.8; or if destination paths collide. It checks
  output after substitution and after target metadata is added, not just the supplied values.
- A consumer command **MUST NOT** install output or report success when a required gate fails.
  Failed rendered text **MAY** be exposed as a diagnostic preview, clearly marked as unaccepted.
- A package build **MUST NOT** publish content when Gate1 or GateM fails. Successful consumer
  output **MUST** come from a package admitted by both gates. S2 can process arbitrary Markdown
  for previews, but that does not bypass package admission or Gate2.
- **Explain mode** **MUST** identify the stage, source path, directive kind, and reason for each
  failure; directive kind is omitted for failures not tied to a directive. It **MUST** identify the
  context keys present and their provenance: package build facts
  or a consumer provider. Values **MUST** be redacted; raw context values and environment dumps
  **MUST NOT** appear in warnings or explain output. Untrusted diagnostic text **MUST** be escaped
  so it cannot emit terminal controls. Missing provenance is reported as unknown, not invented.
  Use stable error classifications rather than forwarding exception text that may contain values.

Determinism means that identical conforming inputs produce identical results. Idempotence is a
separate property: accepted S2 output has no active directives left to resolve, so a second slot
pass leaves it unchanged (I6). Rejected intermediate output need not be idempotent.

### 5.4 The manifest

The **manifest** is a container for two intents: **config** and **content**. It is a logical model with no
mandated file. Its values are written in **hosts**. An envelope **MUST** discover every host present in the
workspace, at every layer, and merge them. An envelope that cannot discover a host that is present **MUST**
fail closed.

- **Config.** Which harnesses the repository renders, and which context it supplies (§5.5). Config is written
  only in root hosts, and never ships.
- **Content.** Entries that declare shared instructions: identity, front matter, targeting, and pointers. A
  content entry is declared **locally** in a package, or **at the root** for the whole repository. Content
  entries are keyed by identity. An envelope packages content by **referencing** one or more manifests. A reference names a manifest by path,
  or selects a collection of manifests by a discovery filter. The envelope does not copy the content. Its native
  packaging decides which files ship.
- **Root hosts.** The root manifest MAY be written in any of these root hosts: a standalone `mdcast` file in
  JSON, TOML, or YAML; the `options` of the mdcast plugin entry in `nx.json`, where the workspace has one, and no
  other part of `nx.json`; or the `mdcast` field of the root `package.json`. All root hosts form one layer. Root
  hosts MAY carry config and content.
- **Package hosts.** Package hosts carry content only. They MAY be written in a package's own metadata or
  inferred from its files (see inferred configuration, below). The reference implementation names them.
- **Discovery.** Discovery **MUST NOT** stop at the first host found, and no host shadows another by existing.
  Discovery is an ecosystem concern (§6.3).
- **Extension namespaces.** An envelope or implementation that adds keys **MUST** place them under a
  reverse-domain namespace it owns. The core defines no key in a namespace it does not own. An engine
  **MUST** carry namespaced keys it does not implement through unchanged, and **MUST NOT** interpret them.
  Agent Plugins uses the same convention for client-specific extensions (Appendix A).
- **Unknown core keys.** An engine **MUST** fail the gate on a core key it does not define. Core keys are the
  keys of the manifest schema for its schema version. A manifest whose schema version is newer than the
  engine supports **MUST** fail the gate.
- **Extension by addition.** A new host, envelope, content kind, or config key **MUST** be addable without
  changing the merge rules of §5.0. Merge treats every key the same way.
- **Independent resolution and root once.** A package resolves its manifest from the root hosts of the workspace
  that built it, its own files, and the shipped manifests of its installed dependencies (I15). The root layer is
  resolved once per workspace and shared by every package in it. An envelope references root content and never
  copies it, so adding a package does not change another package's result (I14).
- **Layers.** Hosts merge in layers, ordered from most global to most local:
  1. root hosts;
  2. inferred package configuration;
  3. package hosts.

  Dependency content sits outside these layers, under identity collisions below. A more local layer overrides a
  more global one for the same scalar key. Lists union across all layers, so no layer can remove an entry it
  inherits. Map-valued keys, such as context, merge key by key under the same rule. An override is not a conflict.
- **Merge within a layer.** Hosts of one layer merge. A key that two hosts set to the same value agrees. Two hosts
  that set one scalar key to different values are resolved by the envelope's declared order, if it declares one.
  An envelope MAY declare that order, and it **MUST** document it. Where it declares none, the merge **MUST** fail
  closed. The NX reference declares the order of its package hosts, as Nx's merge does, and declares none for root
  hosts (`docs/reference-implementation.md`).
- **Inferred configuration.** A package host MAY be inferred from the package's own files, for example by
  scanning its tree. Inference **MUST** be deterministic and **MUST NOT** read files outside the package.
- **Identity collisions.** Local content overrides root content with the same identity, by the layer rule. Local
  content overrides dependency content with the same identity. Two dependencies that supply the same identity
  **MUST** fail closed. Any other identity collision **MUST** fail closed.
- **Shared content.** A package reaches content from another package only through the ecosystem's dependency
  declaration.
- **Shipped content.** Content ships only when an envelope references it. Config never ships. An envelope's shipped
  content is fixed when it is built. A consumer's config **MUST NOT** change it. The consumer's config changes only
  how that content renders at the consumer (§5.5).
- **One shared schema, native serialization.** Portable manifests **MUST** use one canonical,
  published, versioned schema, whichever host carries them. Until that schema is adopted,
  provisional implementations follow the **Open** rule below and cannot claim manifest portability.
  A host MAY use its ecosystem's native serialization
  (for example JSON, TOML, or YAML). Every serialization **MUST** encode the same data model: strings,
  booleans, numbers, arrays, and tables. Dates, YAML anchors, and other types outside that model **MUST NOT**
  appear. An ecosystem **MUST NOT** invent a different shape. Implementations MAY derive typed bindings from
  the published schema.
- The manifest **MUST** declare its **content** entries — agentsMd, partials, skills, instructions, rules,
  agent personas, guides, decisions — each with an **implementation pointer**; **instruction targeting**
  rides the entries. Harness and context are config (§5.5), not content.
- The manifest **MUST** carry a **schema version**.
- The validation gate **MUST** check that every manifest **pointer resolves**; a stale entry (e.g. a
  renamed skill) **MUST** fail the gate, not pass through silently.
- The manifest's surface **MUST** stay minimal. Where an external plugin standard is present, the
  manifest **MUST NOT** duplicate what that standard already fixes; conformance is an extension on
  top, never a manifest obligation.

Each manifest **entry** captures instruction metadata:

- **identity**, **apply-to targeting**, and **all front matter fields** that the rendered file needs
  (for example name, description, and globs);
- **catalog tags** — `author`, `origin` (first-party vs third-party), `inspiration`, and arbitrary
  labels — enabling filtering and grouping (e.g. "all third-party skills", "everything by a given
  author");
- a **pointer to the local markdown file** where the instruction implementation lives. The manifest
  is the index; the file is the implementation; the discovery pass follows the pointers.

**Open.** Field names, nesting, value types, and the keys each host carries are not yet specified.
How an envelope names the manifests it references is envelope-native. This section defines the
logical requirements, but no serialized schema is normative in this draft.

Implementations **MAY** use a provisional, explicitly versioned schema while that work is open.
They **MUST** label it as implementation-specific and **MUST NOT** claim cross-implementation
manifest interoperability on that basis. A published shared schema, not an ecosystem example,
will establish that interoperability. Rendering conformance claims **MUST** state the spec version,
supported optional families, and provisional schema identifier where applicable.

Canonical files **MUST** be pure markdown with no front matter, whatever their kind (skill, instruction,
rule, agent persona, guide). Every front matter field and every catalog tag **MUST** live in the
manifest entry, so the canonical file stays conformant with the format it targets. The validation gate
**MUST** fail on a canonical file that begins with a front matter block. A harness renders front matter
from the entry when its output format requires it (§5.5). `origin` **SHOULD** double as provenance for
vendored third-party content, feeding attribution/license tracking and the trust model (§5.8).

### 5.5 The harness model

**Harnesses are data, not code.**

- **Config.** The config selects one or more harnesses and supplies context, a map
  from key to string. It is written in root hosts and merged under §5.4. Its shape is open.
- A harness **MUST** be defined as metadata (YAML) covering its vitals: **front matter conventions,
  destination paths, filename patterns, and harness-specific metadata**.
- An implementation **MUST** know its supported harnesses upfront; the definitions **MAY** ship with
  the engine.
- A destination repo **MUST** declare the harnesses it needs, as a non-empty list, in its config. The renderer **MUST** emit **only** what the declared harnesses need.
- Harnesses render **in parallel and independently**. The output for one harness **MUST NOT** depend on
  any other declared harness. Two harnesses **MUST NOT** write the same destination path; the gate
  **MUST** fail if they do (§5.0, Gate2, I8 and I9).
- Config values are merged under §5.4. The render set is the set of harnesses the config declares. How an
  implementation's command selects harnesses is outside this spec.
- **Front matter.** A harness's front matter convention selects the fields written into the block, in order.
  `FM(e, h)` (§5.0) produces the block from the entry, serialized as YAML, delimited by `---` lines, and
  followed by one empty line before the body. A convention that selects no fields produces no block.
- Adding a harness **MUST** be a metadata definition, not engine code. Its front matter mapping is a
  field mapping, not template evaluation, and it runs at stage 2.

```mermaid
flowchart LR
    Y["harness YAML — paths · front matter · filename patterns"] --> ENG["renderer"]
    DECL["destination repo declares harnesses"] --> ENG
    ENG --> OUT["emits only the declared harnesses' outputs"]
```

**Meta-harnesses** ([orchestration sense](https://metaharness.tools/)). The catalog **MAY** hold meta-harness entries — the orchestration layer *above*
harnesses (cross-repo coordination, session memory, routing, policy). Content destined for a
meta-harness is a catalog target like any other: same metadata, same engine. This class is **reserved,
not committed**; adapters **SHOULD** be built only when an implementation actually targets one.

**Scoping preservation.** A harness render **MUST** preserve rule scoping: a scoped instruction
**MUST NOT** fold into always-active root text without its condition. (Glob-scoped rules that degrade
to plain headings when folded into a root file are a known failure mode of format converters.)

### 5.6 Attribution and traceability

- **Attribution markers.** Managed regions **MUST** carry markers stating *who rendered the piece*:
  the content package and version, and the engine version. "Who rendered this piece" **MUST** be
  answerable by reading the file.
- **Traceability README.** Every rendered destination folder **MUST** carry a generated README: a
  traceability matrix linking each rendered file to its canonical source (repo, version, path) and
  back to the rendered destination, with the engine version. A rendered tree **MUST** be auditable by
  reading it, with no tooling.
- **Version mappability.** Published content versions **MUST** map to a canonical commit (a tag on
  the canonical repository), so a version string found anywhere — a node, a log, a lockfile —
  resolves to reviewed source. This is where the spec's provenance ends: signed attestation and
  deployed-state records are a supply-chain concern of the platform and the release pipeline, not
  of the content format.

### 5.7 Drift detection

- A consumer **MUST** carry a drift check: **re-render and diff** against committed output. A stale
  render or a hand-edit inside a managed region **MUST** fail it.
- Rendered output **MUST** carry provenance (content-package and engine versions), so the same check
  surfaces engine drift: a version bump that changes output **MUST** be re-rendered, not patched by
  hand.

### 5.8 Trust model

- **Canonical content is trusted**: org-owned, git-reviewed, published under version control.
- **Context providers are semi-trusted.** Before interpolation, the renderer **MUST** validate every
  used slot value, including values supplied by build facts. A value **MUST** be a string. Reject
  C0 controls (U+0000–U+001F) except TAB (U+0009), LF (U+000A), and CR immediately followed by LF;
  reject DEL and C1 controls (U+007F–U+009F). Reject code points with the Unicode **16.0**
  `Default_Ignorable_Code_Point` property. This fixes the meaning of hidden Unicode independently
  of the implementation's Unicode library version. A rejected value leaves the slot verbatim,
  records a failure, and makes Gate2 fail; it is not silently stripped or normalized.
- **Unicode text is not rejected merely for being non-ASCII.** The rule above permits ordinary
  multilingual text. It deliberately rejects formatting and joiner/variation sequences that use a
  prohibited code point, including some emoji sequences. Empty strings, tabs, and multiline values
  that satisfy the rule are allowed. Character validation does not establish that the text is safe
  or appropriate instruction content; review remains necessary.
- **Diagnostics do not disclose context values.** Key names and provenance explain resolution;
  values stay redacted (§5.3). The same rule applies to build facts used in a failing template.
- **Committed managed output is reviewable.** Source attribution and committed diffs let reviewers
  inspect the instructions mdcast produces. They do not describe every other input an AI tool
  receives or prove that the tool follows the instructions.
- **Shipped engine binaries are verified.** An envelope that bundles the engine **MUST** carry
  checksums (e.g. `SHA256SUMS`); the consumer **MUST** verify them before every render.
- Engine binaries **SHOULD** ship with checksum-pinned artifacts.

---

## 6. Architecture (informative)

This section explains how the pieces fit together. It is guidance, not an additional contract.

### 6.1 Reference flow

```mermaid
flowchart LR
    C[Canonical Markdown + metadata] --> M1[Stage 1 · package build]
    INPUT[Include map + build facts + limits] --> M1
    M1 --> P[Package content + facts + slot inventory]
    P --> M2[stage 2 · consumer render]
    X[Enriched context] --> M2
    H[Declared harnesses + YAML definitions] --> M2
    M2 --> R[Instruction files and guides with provenance]
```

The package carries shared content and the information needed to complete it. Consumer config
supplies local values and selects the output targets; it does not change the already built content.

### 6.2 Patterns

- **Describe target layouts as data.** YAML definitions describe paths and metadata. The shared text
  does not need a separate fork for every AI tool.
- **Target stable identities.** Where the ecosystem provides project identities or tags, use them
  instead of directory names so targeting survives a project move.
- **Separate managed and local text.** Generate the shared portion in managed regions. Keep local
  additions outside those regions rather than editing generated text.
- **Put discovery in the envelope.** The envelope understands workspaces, installed dependencies,
  package roots, and host files. It gives the engine explicit manifests and immutable include inputs.
  The engine processes those inputs without discovering projects or reading arbitrary files.
- **Resolve values where they are known.** Assemble shared structure at build time. Fill local slots
  at consumer render time.

### 6.3 Ecosystem envelopes and reference implementation

Ecosystem envelopes, and one reference implementation with NX and Rust examples, are described in
[docs/reference-implementation.md](docs/reference-implementation.md). They are not part of the
normative core.

### 6.4 Anti-patterns

- Maintaining separate copies of the same guidance for different AI tools.
- Hard-coding consumer-specific names and contacts into a shared package.
- Editing generated regions instead of changing their canonical source.
- Using visible placeholders such as `{{project.name}}` where an invisible HTML-comment slot is
  intended. Optional build-time EJS is a separate, explicitly visible template family.
- Making the engine discover workspace projects or read undeclared include inputs.
- Flattening a scoped rule into always-active text and losing the condition that limited its scope.

### 6.5 Authoring style (informative)

Normative text in this specification follows controlled-language rules inspired by
[ASD-STE100](https://www.asd-ste100.org/) (Simplified Technical English):

- Each defined term from §4 has one meaning and is used only with that meaning. Do not use a synonym
  for a defined term.
- Write short, imperative sentences. Put one requirement in each sentence.
- Use MUST, SHOULD, and MAY only in the RFC 2119 sense, and only in normative text.
- Keep formal statements in §5.0 and explanations in prose.
- Canonical content is written by people. Show directives in readable examples, not just grammar.
  Put block includes on their own lines; put inline slots where their values belong in the sentence.

```markdown
## Install

<!-- include:partials/install-steps.md -->

Project owner: <!-- slot:project.owner -->
Release year: <%= 2026 %>
```

This section adopts general principles only. ASD-STE100 is a copyrighted standard, and its vocabulary
is not reproduced here.

### 6.6 Worked example (informative)

This expands the deployment instruction from §2 into a reusable skill. Package and engine versions,
target names, paths, and attribution wording below are illustrative, not an installation recipe.

**1. Author the shared content.** Package `acme-instructions`, version `1.4.0`, contains two files.
Neither file has front matter.

`skills/deploy/SKILL.md`

```markdown
# Deploy to staging

Before deploying <!-- slot:project.name -->, run its tests.

<!-- include:partials/signoff.md -->
```

`partials/signoff.md`

```markdown
Report the result to <!-- slot:project.owner -->.
```

**2. Declare metadata separately.** The manifest declares these content entries:

- The skill `deploy`, at `skills/deploy/SKILL.md`, with front matter `name: deploy`, `description: Deploy the project to staging after tests pass.`, and tags `author: acme-platform` and `origin: first-party`.
- The partial `signoff`, at `partials/signoff.md`.

The serialized shape is still open (§5.4). These descriptions do not define a JSON or YAML schema.

**3. Build the package.** Stage 1 expands the signoff include. The deployment and signoff sentences
are now one document; both slots remain. The package carries their keys in its inventory, along
with build facts and limits. No consumer-specific project or owner has been substituted.

**4. Supply consumer config.** Repository `shop` selects the `skill-dir` and `agents-md` targets and
supplies `project.name: shop` and `project.owner: payments-team`. This config stays in `shop`; it does
not ship with the shared package.

For this example, `skill-dir` writes `.claude/skills/<name>/SKILL.md` with `name` and `description`
front matter. `agents-md` writes `AGENTS.md` without front matter. Both use the same source body.

**5. Render the files.** An illustrative engine version, `mdpress@0.3.0`, produces the skill file at
`.claude/skills/deploy/SKILL.md`:

```markdown
---
name: deploy
description: Deploy the project to staging after tests pass.
---

<!-- mdcast:begin package=acme-instructions@1.4.0 engine=mdpress@0.3.0 -->
# Deploy to staging

Before deploying shop, run its tests.

Report the result to payments-team.
<!-- mdcast:end -->
```

The `AGENTS.md` target contains the same body and attribution, without front matter:

```markdown
<!-- mdcast:begin package=acme-instructions@1.4.0 engine=mdpress@0.3.0 -->
# Deploy to staging

Before deploying shop, run its tests.

Report the result to payments-team.
<!-- mdcast:end -->
```

Each destination folder also receives a traceability README linking its generated file to the
canonical repository, version `1.4.0`, and `skills/deploy/SKILL.md`, with the engine version (§5.6).

**6. Update deliberately.** To change the shared wording, edit the canonical source and publish a
new package version. A consumer adopts that version and re-renders. The resulting diff shows the
instruction change and its provenance; local text outside the managed region stays local.

---

## 7. Non-goals

mdcast deliberately does **not** standardize:

- **Distribution channels.** Any package registry, git host, or plain file copy can carry packages.
- **Harness internals.** How a harness loads or activates rendered instructions is the harness's
  business.
- **Storage beyond the manifest.** How implementations store canonical content internally.
- **Engine implementation.** Language, parsing strategy, and internal structure are free.
- **Repo layout.** Destination folder structure is defined by the harness, not the spec. Where manifest hosts sit is set by
  §5.4, and the spec sets no other layout rule.
- **Attribution wording and traceability README layout.** Fields required by §5.6 must be present and
  checkable. Their wording and layout are free.
- **Output whitespace beyond the normalization in §5.0.**

These are implementation choices, called **free surfaces** in this specification. Implementations
can differ here while following the same rendering contract. The spec fixes observable behavior,
not a particular toolchain.

---

## 8. Versioning and evolution

- **Spec semver.** The spec is versioned (draft toward `1.0.0`). Changes to the normative
  core (§5) require a version bump; changes to informative sections (§6, §7) are advisory.
- **Evolution through versions, not pins.** The idea improves by revising the spec, never by
  constraining implementations to one tool's choices.
- **Independence from implementations.** The spec versions separately from any engine (e.g.
  `mdpress`). A reference implementation may lag, lead, or diverge from the spec without invalidating
  either.
- **Proposals.** Changes to the normative core **SHOULD** go through a public proposal/discussion
  path, such as a pull request with rationale, alternatives, and compatibility impact. The
  [contribution guide](CONTRIBUTING.md) describes that process; separate proposal documents are not
  required.

---

## 9. Conformance summary

This is a reading checklist for **v0.3.0-draft**, not a second definition of conformance. The rules
in §5 take precedence. An implementation's claim needs to cover all of the following:

1. Treats canonical content as plain markdown with the two directive families (§5.1), keeping
   directives inside code fences literal.
2. Renders in two separable stages with explicit include inputs, recorded limits, and a carried
   slot inventory (§5.1–§5.2).
3. Is fault-tolerant in the renderer and fail-closed at the gate, with an explain mode (§5.3).
4. Discovers every host present in the workspace and merges them into a versioned manifest, with catalog tags and resolving pointers, by override layers (§5.4).
5. Treats harnesses as upfront YAML data, emits only the declared harnesses' output, and preserves
   rule scoping (§5.5).
6. Emits attribution markers and a per-folder traceability README (§5.6).
7. Carries a re-render-diff drift check with provenance (§5.7).
8. Validates used context values, redacts diagnostics, and makes managed output reviewable (§5.8).
9. Maps published versions to canonical commits, so a version string found anywhere resolves to
   reviewed source (§5.6).
10. Keeps the manifest extensible and scalable by construction: extension keys live in reverse-domain
    namespaces, unknown core keys fail the gate, and resolution is independent per package (§5.4, I14, I15).

Use the invariants and comparison rules in §5.0. Worked examples explain the model; the static
fixtures exercise only part of it. Passing those fixtures alone is not a full conformance claim.
Equivalent conforming inputs and supported optional families yield equivalent output, except for
the implementation choices in §7. Provisional manifest schemas are not evidence of interoperability.

## Appendix A: Prior art (informative)

These tools and standards address related parts of instruction distribution. They provide useful
mechanisms, formats, and implementation experience. This is context for the design, not a feature
competition or a claim that mdcast replaces them.

Some also publish specifications. mdcast's value does not depend on being the only specification,
or on every individual mechanism being new. Its purpose is to convey a coherent architecture and
the reasoning behind it, independently of a required implementation.
The references below do not imply that any listed tool conforms to mdcast.

| Project or standard | Role | Relationship to mdcast |
|---|---|---|
| [APM](https://github.com/microsoft/apm), Microsoft's Agent Package Manager | Own manifest, dependency resolution, lockfile, target compilation, and deployment records; also publishes [OpenAPM](https://microsoft.github.io/apm/specs/openapm-v01/) | A broader package-management and deployment boundary. mdcast's reuse-first design leaves package resolution to existing ecosystem tooling and specifies the rendering behavior above it. |
| [Rulesync](https://github.com/dyoshikawa/rulesync) | Generates tool-specific files from unified sources; [declarative sources](https://rulesync.dyoshikawa.com/guide/declarative-sources) support pinned dependencies and experimental npm distribution | An existing combination of shared sources and native-registry delivery, not a mechanism mdcast claims to have invented. |
| [Ruler](https://github.com/intellectronica/ruler) | Centralizes Markdown rules and distributes them to supported coding tools | A related implementation of single-source guidance. mdcast makes its own boundaries and reasons explicit rather than asking readers to adopt a particular CLI. |
| [JFrog Artifactory Agent Packages](https://docs.jfrog.com/artifactory/docs/agent-packages-repositories) | Hosts and distributes agent packages | A delivery mechanism, not a definition of how shared source becomes consumer-specific Markdown. |
| [Agent Plugins](https://agent-plugins.org/) | Defines a vendor-neutral plugin package layout and extension namespaces | A possible output format for a target definition, rather than an alternative to the rendering model. |
| [Agent Skills](https://agentskills.io/) | Defines skill directories and `SKILL.md` metadata | A target format. mdcast keeps the body canonical and adds the required front matter from manifest metadata. |

A package manager answers **which version is installed**. A tool's format answers **which files it
reads**. mdcast defines **how shared source and local context produce those files, and how the files
identify their source**.

## References

**Normative**

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119): key words for requirement levels.
- [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174): clarifies RFC 2119 on capitalization.
- [CommonMark 0.31.2](https://spec.commonmark.org/0.31.2/): fenced-code-block parsing.
- [EJS documentation](https://ejs.co/#docs): semantics of the three EJS tag forms defined in §5.1.
- [Unicode 16.0 derived core properties](https://www.unicode.org/Public/16.0.0/ucd/DerivedCoreProperties.txt):
  the fixed `Default_Ignorable_Code_Point` property used by §5.8.

**Informative**

- [ASD-STE100](https://www.asd-ste100.org/): Simplified Technical English, the basis of the authoring
  style (§6.5).
- [metaharness.tools](https://metaharness.tools/): the orchestration sense of *meta-harness* used for
  the catalog meta-harness class (§4, §5.5).
- [APM](https://github.com/microsoft/apm): related package-management work (Appendix A).
- [Rulesync](https://github.com/dyoshikawa/rulesync): unified source generation and distribution (Appendix A).
- [Ruler](https://github.com/intellectronica/ruler): centralized instruction distribution (Appendix A).
- [JFrog Artifactory Agent Packages](https://docs.jfrog.com/artifactory/docs/agent-packages-repositories): registry support for the APM protocol (Appendix A).
- [Agent Plugins](https://agent-plugins.org/): packaging standard for skills and MCP servers (Appendix A).
- [Agent Skills specification](https://agentskills.io/specification): the `SKILL.md` format and
  directory layout, used for `skill` entries (§5.4).

---

## 10. License

[Apache-2.0](LICENSE) — permissive, with an explicit patent grant. Implement, modify, and distribute
mdcast and any conformant implementation in-house or commercially; no lock-in, no copyleft.

---

*Maintain the shared guidance once. Choose versions deliberately. Make every rendered file traceable.*

Copyright 2026 Alexander Mazuruk. Licensed under the Apache License, Version 2.0 —
see [LICENSE](LICENSE).
