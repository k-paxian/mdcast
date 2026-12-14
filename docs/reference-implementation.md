# mdcast reference implementation (informative)

> This document is informative. It describes one reference implementation and its ecosystem envelopes.
> The normative core is in README.md §5 and §5.0. Nothing here is required for conformance.

## Ecosystem envelopes (example)

Manifest enumeration is an **ecosystem concern** — a single concern, owned by the envelope. A
per-ecosystem *envelope* enumerates projects — in the repo and in package trees — and hands the
discovered manifest set to the engine, which never walks package trees itself:

- **NX**: walk `node_modules` **and** workspace projects, adapting to the workspace tool in use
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

## A reference implementation

The mdcast concept was extracted from a working lab system. That system — a canonical instructions
repo, a Rust CLI renderer (`mdpress`), an NX plugin for monorepo consumption, and distribution through
a self-hosted package registry — is **one possible reference implementation**, not part of the spec.
The spec mandates no language, no tool, no registry, and no repo layout.

## Reference implementation examples (NX and Rust)

> The key names in these examples are illustrative. The manifest and config host shapes are open (README §5.4, §5.5).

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

#### NX — NX.dev monorepo

The reference NX implementation is an **[NX.dev](https://nx.dev/)** monorepo. NX supplies natively what mdcast needs:
a **project graph** (discovery), **project tags** (identity-based targeting), and **release groups**
(lockstep versioning).

| Concern | Example |
|---|---|
| Package | `@acme/ai-instructions` on an [npm](https://www.npmjs.com/) registry — public, or self-hosted ([Forgejo](https://forgejo.org/), [JFrog](https://jfrog.com/artifactory/), [Verdaccio](https://verdaccio.org/)) |
| Harness declaration | the `nx.json` plugin options — the established config host (the "known place" of §5.5); the root `mdcast.{json,toml,yaml}` stands in only where a repo has no established place |
| Targeting | **NX project tags** (`"tags": ["scope:infra"]` in each `project.json`) — identity, not path |
| Envelope (discovery) | walk the **NX project graph** + `node_modules/**/mdcast.json`; installed instruction packages bundle their own manifest |
| Render invocation | `nx sync` — the plugin registers a **global sync generator**; or `mdpress sync` directly |
| Distribution | publish to the npm registry; consumers `npm install`; **lockstep via an NX release group** |

`nx.json` — the established config host (illustrative); the content manifest lives at
`mdcast.json` (JSON, the NX-native serialization):

```json
{
  "plugins": [
    {
      "plugin": "@acme/mdcast-nx",
      "options": { "harnesses": ["dsh"], "context": { "repo.name": "acme" } }
    }
  ],
  "sync": { "globalGenerators": ["@acme/mdcast-nx:render"], "applyChanges": true }
}
```

Project tags drive targeting — instructions scoped to `scope:infra` reach only matching projects:

```json
{ "name": "infra", "tags": ["scope:infra", "type:lib"] }
```

Each published instruction package may bundle a manifest (`mdcast.{json,toml,yaml}`) carrying catalog tags and pointers (§5.4);
the envelope finds it by walking the project graph and `node_modules` — never the engine.

#### Rust — cargo / workspaces

| Concern | Example |
|---|---|
| Package | `acme-instructions` crate on [crates.io](https://crates.io/) or a private registry (e.g. a [Forgejo](https://forgejo.org/) [cargo](https://doc.rust-lang.org/cargo/) registry, sparse index) |
| Harness declaration | `mdcast.toml` at the repo root — the Rust workspace's established config host (the "known place" of §5.5) |
| Manifest | the shared manifest `mdcast.toml` — the same content as NX, serialized as TOML |
| Envelope (discovery) | `cargo metadata` enumerates workspace members and installed crates; walk each crate's `mdcast.toml` |
| Render invocation | `cargo mdcast sync` — the `mdcast` envelope crate ships a `cargo-mdcast` subcommand (the plain binary spelling `mdcast sync` behaves identically); `--check` is the drift gate |
| Distribution | publish to crates.io / a private registry; consumers fetch via cargo; render is explicit, **not** a `build.rs` |
| Targeting | by crate name / path (Rust has no tag system); `mdcast.toml` targets crates |

```toml
# mdcast.toml — the Rust workspace's established config host: harness + context
harnesses = ["dsh"]

[context]
"repo.name" = "acme-org"
```

The **manifest schema version** lives in the manifest (its shape is open; README §5.4). The **content-package version** is carried separately by the distribution
(lockstep across ecosystems, per §8). The engine reads the manifest and the markdown; the envelope —
not the engine — did the walking to find them (§6.3).

