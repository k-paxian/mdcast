![mdcast — Write once. Reach everyone.](assets/banner.png)

# mdcast

> **mdcast** — the markdown instruction distribution architecture:
> write instructions once, render them to any harness and any audience, with zero drift.

**Status: v0.2.0-draft** — a conceptual architecture and specification. Implementation-agnostic:
this document defines *contracts*, not a tool. Build your own implementation in-house (org or home
lab), or use a reference one. The spec is deliberately narrow so the idea can keep evolving without
being held back by implementation detail.

```
mdcast   ← this document: the concept + the spec (the architecture)
  └── mdpress   ← a reference CLI / rendering engine (the "press" that strikes the impressions)
```

---

## 1. The problem

AI instructions — `AGENTS.md`, skills, hooks, rules, guides — have become load-bearing software.
They are programs for an LLM: they change behaviour, they carry policy, and when they drift or
contradict, agents make mistakes. Yet most teams manage them like prose:

- **Copy-paste across repos.** The same convention is hand-copied into every repository; within a
  year they contradict each other and nobody knows which is current.
- **Fork-per-harness.** The same instruction is rewritten for Claude Code, Cursor, Copilot,
  OpenCode, DSH… because each harness wants a different filename, front matter, and folder.
- **Drift between source and artifact.** The "real" instructions live in one place; the rendered
  ones live in many; edits to either vanish or silently diverge.
- **Two audiences, zero reuse.** The same knowledge is needed by agents *and* by people (docs,
  guides), and it is written twice.
- **Troubles without traces.** Half the story is code; the other half — the instructions — is
  managed as sporadic, hand-managed text snapshots. When a deviation or a security breach sits on a
  node, the instruction state cannot be traced back: which state was in effect there, when it
  changed, and to which reviewed source it resolves. Runtime behavior — why an agent deviated — is
  the harness's record, not the instruction layer's.

## 2. The idea

Treat instructions like code, and distribute them like packages:

- **One canonical source.** Plain markdown, front-matter-free, versioned, reviewed in git.
- **Two-stage rendering.** Structure is resolved once at *package build* time; context-dependent
  values are resolved at *consumer render* time. Each stage only does what it can know.
- **Harnesses are data.** A harness is a YAML definition (paths, front matter, filename patterns),
  not code. Adding a harness is a definition, never a migration.
- **Distribution through native registries.** Instructions ship as versioned packages through the
  package registries you already run — no new infrastructure, no SaaS, no vendor.
- **Zero drift by construction.** Rendered output carries attribution; a re-render diff detects any
  divergence between source and artifact.

The same canonical markdown renders **to agents** (into a harness's expected layout) and **to people**
(into docs and guides). Write once; render everywhere.

```mermaid
flowchart LR
    SRC["canonical markdown — written once, versioned"] --> R["mdcast render"]
    R --> AG["agents — any harness"]
    R --> HU["people — docs and guides"]
```

---

## 3. Why mdcast

Five claims define the design. Prior art, and how mdcast differs from it, is in
[Appendix A](#appendix-a-prior-art-informative).

1. **One source, derived outputs.** The canonical markdown is the only file people edit. Every
   rendered file is derived from it, and a re-render diff shows any divergence (§5.7).
2. **Harnesses are data.** A new harness is a YAML definition, not a migration (§5.5).
3. **Context stays out of the source.** Slots keep per-consumer values out of canonical content. Stage 1
   handles build-time structure, and stage 2 handles consumer values (§5.2).
4. **Readable without tooling.** Canonical files are plain markdown with HTML-comment directives.
   Forges, editors, and renderers handle them as they are (§5.1).
5. **A spec, not a product.** The normative core is small and implementation-agnostic. Anyone can
   implement it, and no vendor sits in the path (§5.0, §7).

---

## 4. Core concepts

| Term | Meaning |
|---|---|
| **Canonical content** | The authoritative, front-matter-free markdown source, held in a canonical repo and versioned. |
| **Fragment** | One unit of canonical markdown (an instruction, a skill, a hook, a guide section). Fragments are reusable across render targets. |
| **Directive** | A markup instruction to the renderer: an *include*, a *slot*, or an *EJS* expression. |
| **Render stage** | One pass of mdcast rendering. There are two: **stage 1** (package build) and **stage 2** (consumer render). |
| **Envelope** | The ecosystem-centric wrapper around packaging and delivery — an npm package for the NX ecosystem, a crate for Rust, etc. It knows how to enumerate projects regardless of repo layout, and the discovery phase of the manifest sits inside the envelope (§6.3). The truly versioned artifact: consumers resolve and pin envelope versions, not the canonical markdown. |
| **Manifest** | The container for two intents, config and content. It is a logical model, not a file. Its values are written in hosts, discovered and merged (§5.4). It has one solid schema and a schema version. |
| **Host** | A place where manifest values are written. Root hosts sit at the root and MAY carry config and content. Package hosts sit in a package's own metadata or are inferred from its files, and carry content only. |
| **Root** | The top directory of the workspace that owns the repository's workspace config. For a single-repo workspace, it is the repository root. |
| **Config** | The harnesses a repository renders and the context it supplies (§5.5). Config is written only in root hosts, and never ships. |
| **Content** | Entries that declare shared instructions: identity, front matter, targeting, and pointers. Declared locally in a package, or at the root for the whole repository. An envelope ships content by referencing one or more manifests. |
| **Extension namespace** | A reverse-domain prefix that an envelope or implementation owns, under which it places its own manifest keys (§5.4). |
| **Harness** | A rendering target defined as data (YAML): its paths, front matter, filename patterns. A destination declares a list of harnesses, rendered in parallel. |
| **Meta-harness** | The orchestration layer *above* harnesses (cross-repo coordination, session memory, policy). A catalog target class, reserved. See [metaharness.tools](https://metaharness.tools/) for the orchestration sense; the harness-optimization sense is out of scope. |
| **Render** | The act of producing destination output from canonical content + context, for each declared harness. |
| **Enriched context** | The composite of build-time facts and consumer-side providers used to resolve slots at stage 2. |

---

## 5. The specification

Conformance language: **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY** are to be read as
in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), as updated by [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174). A conformant implementation is one whose *normative core* (§5) behaves as specified (§9). Everything
outside §5 is informative.

### 5.0 Normative core in formal notation

This section states the core of §5.1–§5.5 as a grammar, signatures, semantics, and invariants. Where this section
and the prose disagree, this section governs.

**Grammar** (EBNF; `? … ?` denotes informal text):

```
directive = include | slot | ejs ;
include   = "<!-- include:" path " -->" ;
slot      = "<!-- slot:" key " -->" ;
ejs       = "<%" [ "=" ] expr "%>" ;
path      = ? any text without " -->" ? ;
key       = ? dotted identifier, segments of letters, digits, and "_" ? ;
expr      = ? any text without "%>", evaluated with EJS semantics ? ;
```

**Signatures:**

```
Markdown   = plain markdown text without front matter
Context    = map from key to string value, supplied by the consumer and by config (§5.4)
BuildFacts = map from key to string value, fixed when the package is built
Harnesses  = non-empty list of harness definitions (§5.5)
Inventory  = set of keys of slot directives outside code fences in S1 output
Entry      = one manifest item (§5.4)
Hosts      = list of host values, each tagged with its layer (§5.4)
Package    = output of S1

S1    : Markdown × BuildFacts -> Package          -- resolves include and ejs; keeps slot directives
S2    : Markdown × Context × Harness -> Markdown  -- resolves slot directives for one harness
Render: Markdown × Context × Harnesses -> Map<Harness, Markdown>  -- S2 applied to each harness
Gate1 : Markdown -> {pass, fail}                  -- after S1
Gate2 : Harnesses × Map<Harness, Markdown> × Inventory × Context -> {pass, fail}  -- after S2, over all harnesses
GateM : Manifest × Package -> {pass, fail}  -- manifest checks (§5.4)
Merge : Hosts -> Manifest | fail  -- §5.4; fails on an unresolved conflict
FM    : Entry × Harness -> FrontMatter  -- front matter block (§5.5)
```

S2 accepts any markdown, so re-rendering is defined. Both gates run as stated in §5.3.

**Semantics.** These rules define the output. Every conformant engine computes the same text, except
in the free surfaces of §7.

- `include(path)` is replaced by the partial's content, with these rules applied to that content
  recursively. One trailing newline of the partial is removed before substitution.
- `ejs(expr)` is replaced by the result of evaluating `expr` in S1, with `BuildFacts` in scope. For
  `<%= expr %>`, the value is inserted as text. Other forms follow EJS semantics. If evaluation fails,
  the directive is kept verbatim. EJS is an optional family (§5.1): an engine that does not implement
  it keeps every `ejs` directive verbatim, which makes Gate1 fail.
- `slot(key)` is replaced in S2 by `Context[key]` if the key is defined. Otherwise the directive is
  kept verbatim.
- Any directive inside a code fence is never replaced.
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

- **I1 Determinism:** S1(x, f) = S1(x, f), and S2(m, c, h) = S2(m, c, h).
- **I2 Stage separability:** S1 takes only BuildFacts and the Markdown. It takes no Context and no Harness.
- **I3 Fence literalness:** a directive inside a code fence appears unchanged in S1(x) and in S2 output.
- **I4 Pass-through:** an unresolved directive appears verbatim in the output.
- **I5 Slot preservation:** S1 keeps every slot directive outside code fences. A slot in an included
  partial survives S1.
- **I6 Fixed point:** S2(S2(m, c, h), c, h) = S2(m, c, h).
- **I7 Gate soundness:** Gate1(S1(x, f)) = fail if an include or ejs directive remains outside a code
  fence. Gate2(H, Render(m, c, H), i, c) = fail if a slot directive remains outside a code fence, or if a key
  in Inventory i is absent from c.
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

**Comparison.** Outputs are compared after normalizing line endings and trailing whitespace on each
line. No other normalization is permitted.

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

- `<% … %>` expressions (conditionals, loops, evaluation), processed as a **separate pass**. EJS is
  structural and resolves at **stage 1**. EJS is an **optional family**: an engine that does not
  implement it **MUST** keep every EJS directive verbatim and fail the gate (Gate1), so a package
  that uses EJS renders only on an engine that supports it (§5.0).

Rendering rules:

- Directives inside **code fences MUST remain literal** — a fenced block is content, not a directive.
- The HTML-comment family **MUST** be invisible in any conformant markdown renderer (the transparency
  invariant). EJS is not transparent by design; it is resolved away at stage 1 and **MUST NOT**
  appear in shipped package content except as a pass-through hole (§5.3).
- Include paths are relative to the package root.
- The canonical markdown set is the set of files named by manifest entries, plus `references/**/*.md`
  inside a skill directory. Every other file, including `scripts/` and `assets/`, is carried
  byte-for-byte, and no directive is resolved in it (I10).
- An implementation **MAY** support additional directive families, but **MUST NOT** change the
  semantics of the two defined families.

### 5.2 Two-stage rendering

Rendering happens **twice**, split by what is knowable when:

- **Stage 1 — package build.** The canonical repo's pipeline resolves **includes** and **EJS**
  (structural resolution). **Slotted islands are left intact.** The output of stage 1 is what ships
  in the package.
- **Stage 2 — consumer render.** At the destination, the renderer runs again over the installed
  content with an **enriched context** — build-time facts embedded in the package, augmented by
  consumer-side providers (repo, workspace tooling), where a build-time fact wins over a provider for the same key — resolving **slotted islands** into final output
  **for each declared harness**.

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

### 5.3 Fault tolerance and validation

Rendering **MUST** be fault-tolerant, like HTML passing unknown markup through rather than erroring:

- Unresolved slot keys, includes, and EJS expressions **MUST** pass through as-is at whatever stage
  meets them. The renderer **MUST NOT** fail on content it does not recognize.
- Directives **MUST** survive in the output, so rendered markdown stays valid and the HTML-comment
  family stays transparent. A partial context **SHOULD** still yield a mostly complete document.

Because pass-through can hide holes, **detection is separated from rendering**:

- The renderer **MUST** log a warning for every unresolved directive.
- A **validation gate** **MUST** fail on unresolved directives. Fail-closed discipline lives at the
  **gate**, not in the renderer. The gate **MUST** run at every rendering phase (stage 1 and stage 2),
  checked against the slot inventory the package carries.
- An **explain mode** **MUST** report, for every unresolved directive, the **stage that left it
  unresolved** and the **context present at that stage**.

Rendering **MUST** be deterministic: the same content and the same context yield the same output at
each stage. This is what makes the consumer render step **idempotent**.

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
- **One schema, native serialization.** The manifest **MUST** have **one solid schema**: one canonical shape,
  published and versioned, whichever host carries it. A host MAY use its ecosystem's native serialization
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

**Open.** The field names, nesting, and value types of the manifest are not yet specified, and neither are
the keys each host carries. How an envelope names the manifests it references is envelope-native and not specified here. Until these are decided, the requirements in this section define the
manifest. No schema is normative yet. The requirement that the manifest follow one solid schema stands, and
that schema is still to be designed.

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
- **Context providers are semi-trusted**: slot values from repo-local files or tool data are
  interpolated into instructions that agents then follow. The gate **MUST** sanity-check interpolated
  values (rejecting control characters and hidden Unicode).
- **Committed rendered output is itself a security property**: everything that lands in agent context
  passes git review before it can run.
- **Shipped engine binaries are verified.** An envelope that bundles the engine **MUST** carry
  checksums (e.g. `SHA256SUMS`); the consumer **MUST** verify them before every render.
- Engine binaries **SHOULD** ship with checksum-pinned artifacts.

---

## 6. Architecture (informative)

This section is **guidance, not contract**. It shows one coherent way to assemble the normative core.

### 6.1 Reference flow

```mermaid
flowchart LR
    C[canonical markdown — includes + EJS + slots] --> M1[stage 1 · package build]
    M1 --> P[package content — slots intact]
    P --> M2[stage 2 · consumer render]
    X[enriched context — package facts + repo / workspace providers] --> M2
    H[harness declarations + YAML definitions] --> M2
    M2 --> R[rendered output for each declared harness]
```

### 6.2 Patterns

- **Harness-as-data.** Harnesses are YAML; the engine stays harness-agnostic.
- **Identity over location.** Bind instructions to entities (workspace-project tags), not paths — so
  bindings survive project moves across folders.
- **Managed / local separation.** The render writes the shared portion; local additions live beside it
  and are never overwritten. Nearest-wins precedence.
- **Engine / envelope boundary.** The engine knows *manifests and markdown*; discovery — finding AI
  manifests, in the repo and in package trees — is ecosystem knowledge and lives in an
  **envelope**, never in the engine.
- **Two-stage knowability.** Structure at build time; context at consumption time.

### 6.3 Ecosystem envelopes and reference implementation

Ecosystem envelopes, and one reference implementation with NX and Rust examples, are described in
[docs/reference-implementation.md](docs/reference-implementation.md). They are not part of the
normative core.

### 6.4 Anti-patterns

- **Visible template delimiters** in canonical content — they leak into raw and rendered views.
- **Per-harness forks** of the canonical text — drift by construction.
- **Copy-paste** of the shared layer into each repo — no versioning, no drift detection.
- **Engine-walks-trees** — in-repo or package; leaks discovery into the engine.
- **Folding scoped rules into root files** without their condition — silent over-application.

### 6.5 Authoring style (informative)

Normative text in this specification follows controlled-language rules inspired by
[ASD-STE100](https://www.asd-ste100.org/) (Simplified Technical English):

- Each defined term from §4 has one meaning and is used only with that meaning. Do not use a synonym
  for a defined term.
- Write short, imperative sentences. Put one requirement in each sentence.
- Use MUST, SHOULD, and MAY only in the RFC 2119 sense, and only in normative text.
- Keep formal statements in §5.0 and explanations in prose.
- Canonical content is written by people. Directives are part of the surface that authors read and
  type, so keep them readable in raw source. Put each directive on its own line, and show each one in
  an example, not only in the grammar.

```markdown
## Install

<!-- include:partials/install-steps.md -->

Project owner: <!-- slot:project.owner -->
Release year: <%= 2026 %>
```

This section adopts general principles only. ASD-STE100 is a copyrighted standard, and its vocabulary
is not reproduced here.

### 6.6 Worked example (informative)

One canonical skill, rendered for two harnesses. The harness names and paths are illustrative.

**Canonical package** (`acme-instructions`, pure markdown):

`skills/deploy/SKILL.md`

```markdown
# Deploy to staging

Run the release script for <!-- slot:project.name -->.

<!-- include:partials/signoff.md -->
```

`partials/signoff.md`

```markdown
Report the result to <!-- slot:project.owner -->.
```

**Content** of `acme-instructions`, declared locally in the package (the one place front matter lives). It declares two entries:

- The skill `deploy`, at `skills/deploy/SKILL.md`, with front matter `name: deploy`, `description: Deploy the project to staging after tests pass.`, and tags `author: acme-platform` and `origin: first-party`.
- The partial `signoff`, at `partials/signoff.md`.

Its shape, and the host that carries it, are open (§5.4).

**Config** of `shop` selects the harnesses `skill-dir` and `agents-md`, and supplies `project.name: shop` and `project.owner: payments-team`. It is written in a root host of `shop` and never ships.

**Harnesses.** `skill-dir` writes `.claude/skills/<name>/SKILL.md` with the front matter fields `name` and `description`. `agents-md` writes `AGENTS.md` with no front matter.

**Rendered output**, `skill-dir`, at `.claude/skills/deploy/SKILL.md`:

```markdown
---
name: deploy
description: Deploy the project to staging after tests pass.
---

# Deploy to staging

Run the release script for shop.

Report the result to payments-team.
```

**Rendered output**, `agents-md`, at `AGENTS.md`:

```markdown
# Deploy to staging

Run the release script for shop.

Report the result to payments-team.
```

Attribution markers and the traceability README (§5.6) are omitted for brevity. Both outputs must
carry them.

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

These are **free surfaces**: they can improve without a spec change. The normative core is kept
narrow — a small interoperability floor — so the idea can evolve through versions rather than fossilize
in implementation detail.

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
  path, so the concept evolves in the open.

---

## 9. Conformance summary

An implementation conforms to mdcast **v0.2.0** if it:

1. Treats canonical content as plain markdown with the two directive families (§5.1), keeping
   directives inside code fences literal.
2. Renders in two separable stages — structure at build, context at consumption (§5.2).
3. Is fault-tolerant in the renderer and fail-closed at the gate, with an explain mode (§5.3).
4. Discovers every host present in the workspace and merges them into a versioned manifest, with catalog tags and resolving pointers, by override layers (§5.4).
5. Treats harnesses as upfront YAML data, emits only the declared harnesses' output, and preserves
   rule scoping (§5.5).
6. Emits attribution markers and a per-folder traceability README (§5.6).
7. Carries a re-render-diff drift check with provenance (§5.7).
8. Applies the trust model: semi-trusted context sanity-checked, committed output reviewed (§5.8).
9. Maps published versions to canonical commits, so a version string found anywhere resolves to
   reviewed source (§5.6).
10. Keeps the manifest extensible and scalable by construction: extension keys live in reverse-domain
    namespaces, unknown core keys fail the gate, and resolution is independent per package (§5.4, I14, I15).

Conformance is checked against the invariants in §5.0 and the worked examples, compared after the
normalization in §5.0. Two conformant implementations rendering the same canonical content, harness,
and context **MUST** produce the same output, except in the free surfaces of §7.

## Appendix A: Prior art (informative)

Several projects already treat agent instructions as versioned artifacts. The descriptions below come
from their public documentation.

- **[APM](https://github.com/microsoft/apm)** (Microsoft's Agent Package Manager) is the closest prior
  art. `apm.yml` declares agent primitives, and `apm install` writes each one in each target harness's
  format. `apm.lock.yaml` records the source commit and a SHA-256 hash for each deployed file. APM
  validates agent frontmatter per target ([apm#581](https://github.com/microsoft/apm/issues/581), closed
  through #1513). Per-target frontmatter transformation
  is still a proposal. Git sources pin refs, and registry packages use SemVer. APM publishes its formats
  as an open specification, OpenAPM v0.1, with conformance tests. mdcast differs in two-stage rendering,
  plain-markdown canonical content, a dual audience (agents and people), and harnesses as data.
- **[JFrog Artifactory](https://docs.jfrog.com/artifactory/docs/agent-packages-repositories)** hosts
  Agent Packages repositories for the APM protocol. Packages are `.zip` archives laid out as
  `<owner>/<name>/<name>-<version>.zip`, and registry dependencies require a SemVer version. The
  documentation covers storage, publishing, and installation. It does not cover authoring or rendering.
- **[Agent Plugins](https://agent-plugins.org/)** is a vendor-neutral packaging standard, version 1.0.0.
  A plugin is a directory with `plugin.json`, `skills/`, and `mcp.json`. Its initial technical steering
  committee includes Amazon, Cursor, Microsoft, OpenAI, and Vercel. Client-specific features go in
  reverse-domain extension namespaces. A harness can emit this layout, so Agent Plugins is a harness
  target, not a competing format.
- **[Agent Skills](https://agentskills.io/)** is the open format for `SKILL.md`. Its front matter requires
  `name` and `description`, and a skill directory may contain `scripts/`, `references/`, and `assets/`.
  A canonical skill in mdcast is pure markdown. The harness adds the required front matter at render
  time, from the manifest entry (§5.4).

The common floor is that instructions and skills are software: version them, render them, and detect
drift. The projects above cover parts of that floor. mdcast's contribution is the rendering contract
between one canonical source and many harnesses.

## References

**Normative**

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119): key words for requirement levels.
- [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174): clarifies RFC 2119 on capitalization.

**Informative**

- [EJS](https://ejs.co/): embedded JavaScript templates, the optional EJS directive family (§5.1).
- [CommonMark](https://spec.commonmark.org/): the markdown dialect whose raw HTML handling makes the
  HTML-comment directives transparent (§5.1).
- [ASD-STE100](https://www.asd-ste100.org/): Simplified Technical English, the basis of the authoring
  style (§6.5).
- [metaharness.tools](https://metaharness.tools/): the orchestration sense of *meta-harness* used for
  the catalog meta-harness class (§4, §5.5).
- [APM](https://github.com/microsoft/apm): the closest prior art (Appendix A).
- [JFrog Artifactory Agent Packages](https://docs.jfrog.com/artifactory/docs/agent-packages-repositories): registry support for the APM protocol (Appendix A).
- [Agent Plugins](https://agent-plugins.org/): packaging standard for skills and MCP servers (Appendix A).
- [Agent Skills specification](https://agentskills.io/specification): the `SKILL.md` format and
  directory layout, used for `skill` entries (§5.4).

---

## 10. License

[Apache-2.0](LICENSE) — permissive, with an explicit patent grant. Implement, modify, and distribute
mdcast and any conformant implementation in-house or commercially; no lock-in, no copyleft.

---

*mdcast is a concept and specification. Build it, fork it, render your instructions with it — the
source of truth is the markdown you write once.*

Copyright 2026 Alexander Mazuruk. Licensed under the Apache License, Version 2.0 —
see [LICENSE](LICENSE).
