# mdcast reference implementation (informative)

> This document is informative. It describes one reference implementation and its ecosystem envelopes.
> The normative core is in README.md §5 and §5.0. Nothing here is required for conformance.

## Ecosystem envelopes (example)

Manifest enumeration is an **ecosystem concern** — a single concern, owned by the envelope. A
per-ecosystem *envelope* enumerates projects — in the repo and in package trees — and hands the
discovered manifest set to the engine, which never walks package trees itself:

- **NX**: walk `node_modules` **and** workspace projects, adapting to the workspace tool in use
  (project-graph for NX-style tools, inference for Turborepo-style, globs for plain workspaces). New workspace tools are pluggable adapters, never engine changes.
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

> The key names in these examples are illustrative. The manifest's shape and its hosts are open (README §5.4, §5.5).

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
| Config | the `options` of the mdcast plugin entry in `nx.json`, a root host (§5.4, §5.5) |
| Content, local | the `nx` field of `package.json`, `project.json`, or inferred project configuration (package hosts) |
| Content, root | a standalone `mdcast` file, the `options` of the mdcast plugin entry in `nx.json`, or the root `package.json` `mdcast` field (root hosts) |
| Packaging | the npm package's own file list decides what ships; the package references one or more manifests by path or discovery filter (§5.4) |
| Targeting | **NX project tags** (`"tags": ["scope:infra"]` in each `project.json`) — identity, not path |
| Envelope (discovery) | walk the **NX project graph**, the root, and installed dependencies; discover every manifest host and merge them (§5.4) |
| Render invocation | `nx sync` — the plugin registers a **global sync generator**; or `mdpress sync` directly |
| Distribution | publish to the npm registry; consumers `npm install`; **lockstep via an NX release group** |

`nx.json`, a root host (illustrative). The mdcast host is the `options` of the mdcast plugin entry, and no other part of `nx.json` is read:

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

Package content sits in package hosts, and root content sits in root hosts. An envelope packages content by reference to the root manifest (§5.4).

Within one layer, the NX envelope orders hosts as Nx does: the `project.json` file overrides the `nx` field of `package.json`, and both override inferred configuration. Nx's own merge is last-writer-wins by plugin order (`packages/nx/src/project-graph/plugins/get-plugins.ts`, `packages/nx/src/project-graph/utils/project-configuration-utils.ts`). mdcast keeps that order, and fails closed only where no order is declared. Root hosts (the standalone mdcast file, the mdcast plugin `options` in `nx.json`, and the root `package.json` mdcast field) form one layer with no declared order. Their lists union, and a conflicting scalar key among them fails closed. Config is written only in root hosts, and package hosts carry content only. Map-valued keys such as context merge key by key.
The envelope discovers every host and merges them. The engine never walks the tree (§6.3).

#### Rust — cargo / workspaces

| Concern | Example |
|---|---|
| Package | `acme-instructions` crate on [crates.io](https://crates.io/) or a private registry (e.g. a [Forgejo](https://forgejo.org/) [cargo](https://doc.rust-lang.org/cargo/) registry, sparse index) |
| Config | open: the Cargo root hosts are not yet chosen (§5.4, §5.5) |
| Content and packaging | open: the Cargo hosts are not yet chosen (§5.4) |
| Envelope (discovery) | `cargo metadata` enumerates workspace members and installed crates; the envelope discovers each crate's manifest hosts |
| Render invocation | `cargo mdcast sync` — the `mdcast` envelope crate ships a `cargo-mdcast` subcommand (the plain binary spelling `mdcast sync` behaves identically); `--check` is the drift gate |
| Distribution | publish to crates.io / a private registry; consumers fetch via cargo; render is explicit, **not** a `build.rs` |
| Targeting | by crate name / path (Rust has no tag system) |

No Cargo host layout is shown until the Rust hosts are chosen.

The **manifest schema version** lives in the manifest (its shape is open; README §5.4). The **content-package version** is carried separately by the distribution
(lockstep across ecosystems, per §8). The engine reads the manifest and the markdown; the envelope —
not the engine — did the walking to find them (§6.3).

