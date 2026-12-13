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
  node, the whole picture cannot be traced back: which instruction state was in effect there, when
  it changed, and why the agent deviated.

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

## 3. Why mdcast — the differentiators

1. **Zero drift.** Single canonical source; rendered output is attributed and re-render-diffable.
   Source and artifact cannot silently diverge.
2. **Zero repetitiveness.** One markdown fragment can be included into AI instructions *and* into
   human-facing docs. No second copy for the second audience.
3. **Instructions are code.** They inherit the code-management playbook: semver, lockfiles,
   registries, validation gates, provenance, audit — not just a shared drive of `.md` files.
4. **Dual audience.** Agents and humans are two render targets over one source.
5. **Scalable.** From one repo to an org-wide catalogue; from a home lab to a fleet.
6. **Zero-effort distribution and propagation.** Change a fragment once; ship it across the
   boundaries of audiences and ecosystems.
7. **Provenance and auditability.** Every rendered region says *who rendered it and from which
   version* — answerable by reading the file, with no tooling.
8. **Human-readable by construction.** Canonical content is valid markdown everywhere; the source is
   auditable in any forge with zero tooling.
9. **Harness-agnostic and future-proof.** Harnesses churn monthly; instructions outlive them. A new
   harness is a YAML definition, never a migration.
10. **Local sovereignty.** Shared never stomps local. Managed and local regions are separated;
    local additions are preserved. Adoption is non-destructive.
11. **Tolerant renderer, strict gate.** The renderer degrades gracefully (unknown directives pass
    through); the validation gate fails closed. Holes are loud in review, gentle in use.
12. **No lock-in by construction.** The artifact *is a spec*. Anyone can implement it in-house. No
    runtime, no service, no vendor to adopt or escape.
13. **Coupled to the code, not snapshotted into an artifact.** mdcast treats instructions as *source*,
    not a published artifact: markdown lives in the versioned flow — git, PR, review — like the code,
    and is *composed* from reusable fragments (mix and match via includes/EJS), so one fragment feeds an
    agent harness, a human doc, and another instruction set. Repo-specific instructions live *in* the
    repo they describe; shared ones couple through the canonical package; the rendered output is a
    *derived* artifact a re-render diff keeps honest. A specialized registry artifact — an APM package,
    an Artifactory Agent Packages/Skills entry — does the opposite: a separately versioned object whose
    lifecycle is *independent* of the code's. The code moves on; the artifact does not follow. That
    drift is structural, not incidental.

### Prior art — grounding the concept

mdcast does not invent the premise that *agent instructions are distributable artifacts*. It builds
on a landscape that has converged on it:

- **[APM](https://github.com/microsoft/apm) (Microsoft's Agent Package Manager)** is the closest prior art: a dependency manager for the
  agent supply chain. It declares agent primitives once (instructions, skills, hooks, MCP servers)
  and `apm install` writes each into every target harness's native format, with a lockfile (commit +
  per-file SHA-256), `apm audit` drift detection, and org policy. **mdcast shares APM's premises** —
  artifacts as versioned dependencies, harness-agnostic source, drift detection, lockfile integrity —
  **and extends where APM stops.** APM does single-stage *format conversion* and explicitly declines
  intra-file front-matter transformation ([apm#581](https://github.com/microsoft/apm/issues/581)); it pins git refs, not semver; its source is a
  bespoke `.apm/` format aimed at agent harnesses only. mdcast adds **two-stage contextual rendering**
  (structure at build, context at consumption), **plain-markdown canonical content** (valid and
  auditable anywhere), a **dual audience** (agents *and* humans), **registry-based semver with
  lockstep** across ecosystems, and **harnesses-as-data**. The two are complementary: APM governs
  *what gets installed*; mdcast governs *how instructions are authored, rendered, and kept drift-free*.

- **[JFrog Artifactory](https://jfrog.com/artifactory/)** made the category concrete for the
  enterprise: it introduced **dedicated package types for agent artifacts** —
  [Agent Packages](https://docs.jfrog.com/artifactory/docs/agent-packages-repositories) (skills,
  plugins, prompts, hooks, MCP servers, instructions, agents, on the APM protocol),
  [Skills](https://docs.jfrog.com/artifactory/docs/skills-repositories) (ClawHub-compatible,
  `SKILL.md`), and Agent Plugins repositories — governed through the
  [AI Catalog](https://docs.jfrog.com/ai-ml/docs/jfrog-ai-catalog-overview). These went **GA on
  Artifactory 7.177.x (Nov 2026)**, so agent assets are managed *alongside Docker images and npm
  packages, with the same permissions and audit trail*. This independently validates mdcast's premise —
  agent artifacts are first-class, versioned, governed supply-chain artifacts — and mdcast's
  registry-based distribution rides the same wave: an Agent-Skills-conformant skill or an Agent Plugins
  envelope can be published to these enterprise repository types.

- **[Agent Plugins](https://agent-plugins.org/)** is the vendor-neutral *packaging* standard (v1.0.0; TSC from
  AWS, Cursor, Microsoft, OpenAI, Vercel) for bundling skills and MCP servers into a portable plugin
  (`plugin.json` + `skills/` + `mcp.json`). mdcast's portable skills are already Agent-Skills-shaped,
  and a package **optionally emits an Agent Plugins envelope** (§5.4) so conforming clients install
  the portable core directly. Agent Plugins standardizes the *box*; mdcast standardizes the *content
  pipeline* around it. (v1 scopes out hooks, rules, and instructions — mdcast reaches those via
  harness render.)

- **[Agent Skills](https://agentskills.io/)** is the open format for `SKILL.md` and its directory layout
  (`scripts/`, `references/`, `assets/`). mdcast's canonical skills conform to it; catalog tags live
  as package-level metadata (§5.4), never in SKILL.md front matter, so skill files stay conformant.

The common floor: **instructions and skills are software — version them, render them, detect drift.**
APM, JFrog, Agent Plugins, and Agent Skills each establish a piece of that floor. mdcast's contribution
is the *rendering and distribution architecture* the floor implies but that no single tool above yet
provides end to end.

---

## 4. Core concepts

| Term | Meaning |
|---|---|
| **Canonical content** | The authoritative, front-matter-free markdown source, held in a canonical repo and versioned. |
| **Fragment** | One unit of canonical markdown (an instruction, a skill, a hook, a guide section). Fragments are reusable across render targets. |
| **Directive** | A markup instruction to the renderer: an *include*, a *slot*, or an *EJS* expression. |
| **Render stage** | One pass of mdcast rendering. There are two: **stage 1** (package build) and **stage 2** (consumer render). |
| **Envelope** | The ecosystem-centric wrapper around packaging and delivery — an npm package for JS, a crate for Rust, etc. It knows how to enumerate projects regardless of repo layout, and the discovery phase of the manifest sits inside the envelope (§6.3). The truly versioned artifact: consumers resolve and pin envelope versions, not the canonical markdown. |
| **Manifest** | The content manifest: one canonical file — `mdcast/mdcast.json`, beside the shared content it declares (agentsMd, partials, skills, decisions; implementation pointers; schema version). One solid schema; the extension is free, the schema is not. A package ships a copy at the same relative place. |
| **Config host** | Where harness + context + local additions live: the repo's established workspace config wins — `nx.json` plugin options for an NX workspace, `mdcast.toml` for a Rust workspace (*project.json if it exists*); the root `mdcast.json` stands in as the host where the repo has no established place. One host per repo; two fail closed. |
| **Harness** | A rendering target defined as data (YAML): its paths, front matter, filename patterns. |
| **Meta-harness** | The orchestration layer *above* harnesses (cross-repo coordination, session memory, policy). A catalog target class, reserved. |
| **Render** | The act of producing destination output from canonical content + context, for a declared harness. |
| **Enriched context** | The composite of build-time facts and consumer-side providers used to resolve slots at stage 2. |

---

## 5. The specification

Conformance language: **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY** are to be read as
in RFC 2119. A conformant implementation is one whose *normative core* (§5) behaves as specified, so
that **two independent implementations render the same canonical content to the same output** given
the same harness and context. Everything outside §5 is informative.

### 5.1 Canonical content and directives

Canonical content **MUST** be plain markdown. Directives come in **two families**, handled
separately:

**HTML-comment directives** — transparent to any markdown renderer:

- **Include** — `<!-- include:partials/<name>.md -->`
  pulls a partial document into the source at render time. A shared fragment lives once.
- **Slot** — `<!-- slot:<dotted.key> -->`
  marks a fragment of text to be replaced by renderer-generated content, resolved from the render
  context. Slotted islands **MUST** use HTML comments (not visible delimiters such as `{{var}}`) so
  they remain transparent to any markdown renderer.

**EJS directives** — template logic:

- `<% … %>` expressions (conditionals, loops, evaluation), processed as a **separate pass**. EJS is
  structural and resolves at **stage 1**.

Rendering rules:

- Directives inside **code fences MUST remain literal** — a fenced block is content, not a directive.
- The HTML-comment family **MUST** be invisible in any conformant markdown renderer (the transparency
  invariant). EJS is not transparent by design; it is resolved away at stage 1 and **MUST NOT**
  appear in shipped package content except as a pass-through hole (§5.3).
- An implementation **MAY** support additional directive families, but **MUST NOT** change the
  semantics of the two defined families.

### 5.2 Two-stage rendering

Rendering happens **twice**, split by what is knowable when:

- **Stage 1 — package build.** The canonical repo's pipeline resolves **includes** and **EJS**
  (structural resolution). **Slotted islands are left intact.** The output of stage 1 is what ships
  in the package.
- **Stage 2 — consumer render.** At the destination, the renderer runs again over the installed
  content with an **enriched context** — build-time facts embedded in the package, augmented by
  consumer-side providers (repo, workspace tooling) — resolving **slotted islands** into final output
  **for the declared harness**.

The split is by knowability: includes and template logic are content structure, fixed at build time;
slots carry context-dependent data knowable only at consumption. A consumer receives structurally
resolved, otherwise inert markdown and runs slot completion only — **no partial resolution, no
template engine, at stage 2**.

```mermaid
flowchart TD
    subgraph S1["stage 1 · package build"]
        C["canonical markdown"] --> RES1["resolve includes + EJS"]
        RES1 --> KEEP["slots left intact"]
    end
    KEEP --> PKG[("package content")]
    subgraph S2["stage 2 · consumer render"]
        PKG --> RES2["resolve slots"]
        CTX["enriched context + declared harness"] --> RES2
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

Discovery at stage 2 is driven by a **cross-technological manifest** — the destination-side
counterpart to the canonical package. The package says *what* is shared; the manifest says *what it
contains*; the repo's **config host** (§5.5) says *how it renders here* — harness and context.

- The manifest **MUST** have **one solid schema** — one canonical shape, published and versioned —
  and **one canonical file**, `mdcast/mdcast.json`, beside the shared content it declares. The
  extension is free where a host exists, but the manifest itself has one name; an ecosystem
  **MUST NOT** invent a different shape. Implementations MAY derive typed bindings from the
  published schema.
- The manifest **MUST** declare the shared **content** — agentsMd, partials, skills, decisions —
  each entry with an **implementation pointer**; **instruction targeting** rides the entries.
  Harness and context live in the repo's config host (§5.5), not in the manifest.
- The manifest **MUST** carry a **schema version**.
- The validation gate **MUST** check that every manifest **pointer resolves**; a stale entry (e.g. a
  renamed skill) **MUST** fail the gate, not pass through silently.
- The manifest's surface **MUST** stay minimal. Where an external plugin standard is present, the
  manifest **MUST NOT** duplicate what that standard already fixes; conformance is an extension on
  top, never a manifest obligation.

Each manifest **entry** captures instruction metadata:

- **identity**, **apply-to targeting**, **front matter fields**;
- **catalog tags** — `author`, `origin` (first-party vs third-party), `inspiration`, and arbitrary
  labels — enabling filtering and grouping (e.g. "all third-party skills", "everything by a given
  author");
- a **pointer to the local markdown file** where the instruction implementation lives. The manifest
  is the index; the file is the implementation; the discovery pass follows the pointers.

Catalog tags **MUST** be package-level metadata, not embedded in skill front matter, so skill files
stay conformant with the skill format they target. `origin` **SHOULD** double as provenance for
vendored third-party content, feeding attribution/license tracking and the trust model (§5.8).

Manifests **MAY** be discovered from installed packages as well as the repo root (a workspace library
can carry its own manifest), but **manifest enumeration is an ecosystem concern, not an engine
concern** — see §6.3.

### 5.5 The harness model

**Harnesses are data, not code.**

- A harness **MUST** be defined as metadata (YAML) covering its vitals: **front matter conventions,
  destination paths, filename patterns, and harness-specific metadata**.
- An implementation **MUST** know its supported harnesses upfront; the definitions **MAY** ship with
  the engine.
- A destination repo **MUST** declare the harness it needs, in a **config host** — one per repo.
  The renderer **MUST** emit **only** what the declared harness needs.
- The config host is the repo's **established workspace config** where one exists — the NX
  analogue of *project.json if it exists*: `nx.json` plugin options for an NX workspace,
  `mdcast.toml` for a Rust workspace. Where the repo has no established place, the root
  `mdcast.json` **stands in** as the host (harness + context only). Two hosts at once **MUST**
  fail closed — the same values in two files are a drift source. CLI flags **MAY** override the
  host (`--harness` wins) or augment its context (`--set` entries land after the host's context,
  nearest-wins).
- Adding a harness **MUST** be a metadata definition, not engine code.

```mermaid
flowchart LR
    Y["harness YAML — paths · front matter · filename patterns"] --> ENG["renderer"]
    DECL["destination repo declares harness"] --> ENG
    ENG --> OUT["emits only that harness's output"]
```

**Meta-harnesses.** The catalog **MAY** hold meta-harness entries — the orchestration layer *above*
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
- **Deployed-state attestation.** File-level markers answer "who rendered this piece" at the
  destination; forensics needs the answer from the node itself. Every render target **MUST** emit a
  machine-readable attestation committed beside the rendered layer: content-package version and its
  checksum, engine version, render checksum, and the render time. Every deploy target **MUST** state,
  from the node: those fields plus the destination commit and the deploy time — the record a node
  under investigation answers from without the repo. (The render cannot state its own carrying
  commit — the commit that carries the attestation does not exist yet at render time — which is why
  the commit lives in the deploy record.) Published content versions **MUST** be mappable to a
  canonical commit (a tag on the canonical repository), so a version string found on a node resolves
  to reviewed source. The attestation stops at the instruction layer the node was given: session and
  runtime behavior are the harness's record, not mdcast's.

### 5.7 Drift detection

- A consumer **MUST** carry a drift check: **re-render and diff** against committed output. A stale
  render or a hand-edit inside a managed region **MUST** fail it.
- Rendered output **MUST** carry provenance (content-package and engine versions), so the same check
  surfaces engine drift: a version bump that changes output **MUST** be re-rendered, not patched by
  hand. The attestation's render time is excluded from that comparison — a fresh
  render re-attests; a new timestamp is not drift.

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
    H[harness declaration + YAML definition] --> M2
    M2 --> R[rendered output for the declared harness]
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

### 6.3 Ecosystem envelopes (example)

Manifest enumeration is an **ecosystem concern** — a single concern, owned by the envelope. A
per-ecosystem *envelope* enumerates projects — in the repo and in package trees — and hands the
discovered manifest set to the engine, which never walks package trees itself:

- **JS**: walk `node_modules` **and** workspace projects, adapting to the workspace tool in use
  (project-graph for NX-style tools, inference for Turborepo-style, globs for plain workspaces, or a
  generic manifest fallback). New workspace tools are pluggable adapters, never engine changes.
- **Rust**: use cargo's workspace/metadata machinery, cargo workspaces included.

```mermaid
flowchart LR
    subgraph ENV["envelope · ecosystem-specific"]
        WALK["enumerate projects — repo · node_modules · cargo · workspace tool"] --> SET["discovered manifest set"]
    end
    SET --> ENG["engine · ecosystem-agnostic — manifests + markdown only"]
```

The manifest is the only touchpoint: the envelope enumerates projects and discovers manifests;
there is no engine-side discovery.

### 6.4 Anti-patterns

- **Visible template delimiters** in canonical content — they leak into raw and rendered views.
- **Per-harness forks** of the canonical text — drift by construction.
- **Copy-paste** of the shared layer into each repo — no versioning, no drift detection.
- **Engine-walks-trees** — in-repo or package; leaks discovery into the engine.
- **Folding scoped rules into root files** without their condition — silent over-application.

### 6.5 A reference implementation

The mdcast concept was extracted from a working lab system. That system — a canonical instructions
repo, a Rust CLI renderer (`mdpress`), an NX plugin for monorepo consumption, and distribution through
a self-hosted package registry — is **one possible reference implementation**, not part of the spec.
The spec mandates no language, no tool, no registry, and no repo layout.

### 6.6 Reference implementation examples (JS and Rust)

The normative core is implementation-agnostic; the **ecosystem-specific plumbing** — envelope
discovery, render invocation, distribution — looks like this in two ecosystems.
**These are examples, not requirements.** Any stack honoring §5 may differ.

Common to both: the **output** is governed by the harness definition (§5.5), not the ecosystem —
same attribution markers (§5.6), same traceability README, same harness layout. Only the plumbing
differs, and the engine (`mdpress`) is the same binary in both. Both envelopes auto-detect their
mode — **consumer** (render from the installed package's shipped content) vs **dogfood** (build the
package from source with the bundled engine, then render) — and carry the drift gate as `sync
--check`: re-render, diff against committed output, never write. `--explain` reports unresolved
directives with stage and context attribution.

#### JS — NX.dev monorepo

The reference JS implementation is an **[NX.dev](https://nx.dev/)** monorepo. NX supplies natively what mdcast needs:
a **project graph** (discovery), **project tags** (identity-based targeting), and **release groups**
(lockstep versioning).

| Concern | Example |
|---|---|
| Package | `@acme/ai-instructions` on an [npm](https://www.npmjs.com/) registry — public, or self-hosted ([Forgejo](https://forgejo.org/), [JFrog](https://jfrog.com/artifactory/), [Verdaccio](https://verdaccio.org/)) |
| Harness declaration | the `nx.json` plugin options — the established config host (the "known place" of §5.5); the root `mdcast.json` stands in only where a repo has no established place |
| Targeting | **NX project tags** (`"tags": ["scope:infra"]` in each `project.json`) — identity, not path |
| Envelope (discovery) | walk the **NX project graph** + `node_modules/**/mdcast.json`; installed instruction packages bundle their own `mdcast.json` |
| Render invocation | `nx sync` — the plugin registers a **global sync generator**; or `mdpress sync` directly |
| Distribution | publish to the npm registry; consumers `npm install`; **lockstep via an NX release group** |

`nx.json` — the established config host (illustrative); the content manifest lives at
`mdcast/mdcast.json`:

```json
{
  "plugins": [
    {
      "plugin": "@acme/mdcast-nx",
      "options": { "harness": "dsh", "context": { "repo.name": "acme" } }
    }
  ],
  "sync": { "globalGenerators": ["@acme/mdcast-nx:render"], "applyChanges": true }
}
```

Project tags drive targeting — instructions scoped to `scope:infra` reach only matching projects:

```json
{ "name": "infra", "tags": ["scope:infra", "type:lib"] }
```

Each published instruction package may bundle an `mdcast.json` carrying catalog tags and pointers (§5.4);
the envelope finds it by walking the project graph and `node_modules` — never the engine.

#### Rust — cargo / workspaces

| Concern | Example |
|---|---|
| Package | `acme-instructions` crate on [crates.io](https://crates.io/) or a private registry (e.g. a [Forgejo](https://forgejo.org/) [cargo](https://doc.rust-lang.org/cargo/) registry, sparse index) |
| Harness declaration | `mdcast.toml` at the repo root — the Rust workspace's established config host (the "known place" of §5.5) |
| Manifest | the shared manifest `mdcast/mdcast.json` — the same file as JS, beside the content |
| Envelope (discovery) | `cargo metadata` enumerates workspace members and installed crates; walk each crate's `mdcast/mdcast.json` |
| Render invocation | `cargo mdcast sync` — the `mdcast` envelope crate ships a `cargo-mdcast` subcommand (the plain binary spelling `mdcast sync` behaves identically); `--check` is the drift gate |
| Distribution | publish to crates.io / a private registry; consumers fetch via cargo; render is explicit, **not** a `build.rs` |
| Targeting | by crate name / path (Rust has no tag system); `mdcast.json` targets crates |

```toml
# mdcast.toml — the Rust workspace's established config host: harness + context
harness = "dsh"

[context]
"repo.name" = "acme-org"
```

The **manifest schema version** lives in the manifest — the `version` field of
`mdcast/mdcast.json`, at the package or the repo root. The **content-package version** is carried separately by the distribution
(lockstep across ecosystems, per §8). The engine reads the manifest and the markdown; the envelope —
not the engine — did the walking to find them (§6.3).

---

## 7. Non-goals

mdcast deliberately does **not** standardize:

- **Distribution channels.** Any package registry, git host, or plain file copy can carry packages.
- **Harness internals.** How a harness loads or activates rendered instructions is the harness's
  business.
- **Storage beyond the manifest.** How implementations store canonical content internally.
- **Engine implementation.** Language, parsing strategy, and internal structure are free.
- **Repo layout.** Destination folder structure is defined by the harness, not the spec.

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
4. Reads a versioned manifest with catalog tags and resolving pointers (§5.4).
5. Treats harnesses as upfront YAML data, emits only the declared harness's output, and preserves
   rule scoping (§5.5).
6. Emits attribution markers and a per-folder traceability README (§5.6).
7. Carries a re-render-diff drift check with provenance (§5.7).
8. Applies the trust model: semi-trusted context sanity-checked, committed output reviewed (§5.8).
9. States the deployed instruction provenance from the node itself — an attestation committed
   beside the rendered layer (package version + checksum, engine version, render checksum,
   destination commit, time), with published versions tag-mappable to canonical commits (§5.6).

Two conformant implementations rendering the same canonical content, harness, and context **MUST**
produce the same output.

---

## 10. License

[Apache-2.0](LICENSE) — permissive, with an explicit patent grant. Implement, modify, and distribute
mdcast and any conformant implementation in-house or commercially; no lock-in, no copyleft.

---

*mdcast is a concept and specification. Build it, fork it, render your instructions with it — the
source of truth is the markdown you write once.*

Copyright 2026 Alexander Mazuruk. Licensed under the Apache License, Version 2.0 —
see [LICENSE](LICENSE).
