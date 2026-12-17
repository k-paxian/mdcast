# mdcast reference implementation (informative)

> Informative: these are integration examples, not additional conformance requirements.
> The normative rules are in README §5, with §5.0 taking precedence.

These are architectural notes, not an installation guide. This repository does not ship the
`mdpress` binary or the illustrative `@acme/*` packages. See the
[implementation guide](implementation-guide.md) to build an implementation of v0.3.0-draft.

## Ecosystem envelopes (example)

The engine knows how to process Markdown and manifests. The envelope knows **where the inputs
come from** and **how the resulting package is delivered**. This separation keeps workspace-specific
knowledge out of the rendering rules.

- **Node:** discover workspace projects and installed dependencies using the workspace tool's
  metadata. An Nx adapter can use the project graph; a plain workspace adapter can use declared
  workspace paths. These are envelope choices, not engine features.
- **Rust:** use Cargo metadata to identify workspace members and dependency packages.

In either ecosystem, the envelope discovers every applicable manifest host, constructs a contained,
immutable include map, and passes the engine explicit inputs. It does not grant the engine arbitrary
filesystem access. Build facts and expansion limits are inputs too (§5.1).

```mermaid
flowchart LR
    subgraph ENV["envelope · ecosystem-specific"]
        WALK["Workspace and package metadata"] --> SET["Discovered manifest hosts"]
        INPUTS["Contained include map + build facts + limits"]
    end
    SET --> ENG["Engine · explicit inputs, no discovery"]
    INPUTS --> ENG
```

The engine receives the discovered manifest values and rendering inputs. It does not need to know
whether a project came from Nx, Cargo, or another workspace tool.

## A reference implementation

mdcast was extracted from a lab system with a canonical instruction repository, a Rust renderer
named `mdpress`, an Nx integration, and a self-hosted package registry. That system demonstrates one
way to assemble the architecture. Its language, registry, workspace tool, and directory layout are
not required by the specification.

## Reference implementation examples (NX and Rust)

> Key names are illustrative, not a provisional schema that other implementations must adopt.
> The shared manifest schema remains open (README §5.4).

The same rendering rules can sit behind different ecosystem integrations. The following examples
show discovery, invocation, and distribution in Nx and Cargo; they do not prescribe a toolchain.

For the same target definition, content, and context, changing ecosystems does not change the
intended output layout. Attribution and traceability follow the same rules in both integrations.
This reference reuses the same `mdpress` binary behind both envelopes.

Each envelope distinguishes two workflows:

- **Consume a package:** render its already built content using local config.
- **Build from source:** assemble the shared content first, then render it for local use.

In this reference, `sync --check` re-renders and compares without writing, while `--explain` reports
failed resolution with stage, context-key provenance, and redacted values. The command spellings
are reference choices; the rendering and diagnostic behavior comes from §5.

#### NX — NX.dev monorepo

The **[Nx](https://nx.dev/)** example uses a project graph for discovery, project tags for targeting,
and release groups for lockstep versioning. Other Node workspace integrations can supply equivalent
inputs without using Nx.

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

This reference declares the following host order:

- Inferred package configuration is a less-local layer than explicit package hosts.
- Within explicit package hosts, `project.json` takes precedence over the `nx` field in `package.json`.
- Root hosts form one layer with no declared order. Conflicting scalar values fail; equal values
  agree, lists union, and maps merge key by key.

Root hosts carry config and/or content; package hosts carry content only. Discovery happens in the
envelope, and the engine applies the declared merge rules. Verify the workspace tool's current
configuration behavior when building an adapter rather than assuming this example is its API.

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

The **manifest schema version** and **content-package version** answer different questions. The
first identifies the metadata shape an engine understands; the second identifies the content a
consumer installed. Lockstep content versions across ecosystems are a choice of this reference,
not a requirement of §8.

Git-only distribution can replace the registry in either example. It does not change the engine's
language, the rendering stages, or the manifest interoperability limits of the current draft.
