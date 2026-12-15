# mdcast implementation guide (for agents)

This guide tells an agent how to implement the mdcast specification. Read it fully before asking the user anything.

## 0. Sources and authority

The spec lives in the mdcast repository, https://github.com/k-paxian/mdcast (spec version v0.2.0-draft). Paths below are relative to its root. Pin the commit you implement against and record it in `docs/decisions.md`.

| Source | Path in the mdcast repo | Status |
|---|---|---|
| Spec | `README.md` | Normative core is §5.0 plus the MUST statements in §5.1–§5.8 |
| Reference implementation notes | `docs/reference-implementation.md` | Informative. NX and Rust examples only. Nothing there is required |
| Fixtures | `fixtures/` | Static test cases. Your conformance test oracle |
| Decision questions | This guide, §2 | Ordered questions for the user |

Rules for the agent:

- Implement what the spec requires. Where the spec leaves a point open or "free" (§5.4 Open, §7), make a choice, record it in the decisions log, and tell the user.
- Never invent harness file formats from memory. Check each tool's current documentation at implementation time.
- Never add behavior the spec does not describe without recording it as a decision.
- Keep a decisions log in the implementation repo (`docs/decisions.md`). Every answer from the user and every default you apply goes there.

## 1. Vocabulary (use the spec's terms exactly)

Canonical content, fragment, directive (include, slot, EJS), stage 1 (package build), stage 2 (consumer render), envelope, manifest, host (root or package), config, content, harness, context, build facts, gate, inventory. Do not use synonyms in code or docs.

## 2. Ask the user, in this order

Ask one question per call, in the order below. Show every option, numbered, with the default marked. Do not skip options.

### Question 1: Which ecosystem? (the core decision)

Offer the ecosystem the consuming repos already use first. If the user is unsure, ask which language their consuming repos are written in.

| # | Ecosystem | Packaging system | Native config file (mdcast host) | Choose when | More info |
|---|---|---|---|---|---|
| 1 | **Node / npm** | npm packages | `package.json`, `nx.json` plugin options | Consumers are Node or NX. This repo is an NX monorepo (**default if consumers are Node or NX**) | https://docs.npmjs.com/about-npm |
| 2 | **Rust / cargo** | crates | `Cargo.toml` `[package.metadata]` | Consumers are Rust. Matches the reference `mdpress` design | https://doc.rust-lang.org/cargo/ |
| 3 | **Python / PyPI** | wheels or sdist | `pyproject.toml` `[tool.*]` table | Consumers are Python | https://packaging.python.org/ |
| 4 | **Java / Maven** | Maven artifacts | `pom.xml` properties, or a standalone file | Consumers are JVM-based | https://maven.apache.org/ |
| 5 | **.NET / NuGet** | NuGet packages | `.csproj` properties, or a standalone file | Consumers are .NET | https://learn.microsoft.com/en-us/nuget/ |
| 6 | **Go modules** | Go module versions | Standalone file only | Consumers are Go | https://go.dev/ref/mod |
| 7 | **Git only** | git tags, plain files | Standalone file | No registry. Consumers install from a git URL or copy files | https://git-scm.com/doc |

### Question 2: Which harnesses (AI tools) to render for?

Each harness has its own file layout. Let the user pick one or more (multi-select).

Each harness is a separate tool with its own file layout. Ranked by adoption in 2026 (sources: Stack Overflow 2026 survey as cited by MostStarred, npm download counts, and GitHub star counts). Let the user pick one or more (multi-select).

1. **Claude Code** (default): https://code.claude.com/docs/en/overview
2. **Codex CLI** (OpenAI): https://github.com/openai/codex
3. **OpenCode** (vendor-neutral, MIT): https://opencode.ai/docs/
4. **DeepSeek Harness** (`dsh`, MIT, developer preview): https://github.com/deepseek-ai/deepseek-harness
5. **GitHub Copilot CLI**: https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli
6. **Cursor CLI**: https://cursor.com/cli
7. **Gemini CLI** (Apache-2.0; consumer access moved to Antigravity CLI `agy` in June 2026): https://github.com/google-gemini/gemini-cli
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
5. **Verdaccio**, self-hosted, npm only; this repo's tooling already uses it for `@cct/*`: https://www.verdaccio.org/docs/what-is-verdaccio/
6. **Public registry** (npmjs.com, crates.io, PyPI, Maven Central, NuGet.org): https://www.npmjs.com/, https://crates.io/, https://pypi.org/, https://central.sonatype.com/, https://www.nuget.org/
7. **Git only**, tag a version and install from the git URL: https://git-scm.com/doc
8. **Defer publishing: local use only** (default)

Do not ask about these. Derive them from the ecosystem:

| Decision | Derived as |
|---|---|
| Config file format | The ecosystem's native config file (npm: `package.json` / `nx.json`; cargo: `Cargo.toml`; PyPI: `pyproject.toml`; Maven: `pom.xml` or standalone; NuGet: `.csproj` or standalone; Go and git-only: standalone file, YAML by default) |
| Engine language | The ecosystem's language |
| EJS support | Use the ecosystem's solid EJS-compatible library if one exists. Otherwise fail EJS directives at Gate1 and record it |
| Canonical content location | This repo for v1 |

Ask about the config format or engine language only if the ecosystem offers more than one reasonable choice.

## 3. Architecture

The spec separates the **engine** from the **envelope** (§6.2, §6.3):

- **Engine** handles manifests and markdown only. It parses directives, runs stage 1 and stage 2, runs gates, and merges manifests. It never walks the file tree or discovers packages.
- **Envelope** is ecosystem-specific. It enumerates projects, finds every manifest host (root and package), and hands the set to the engine. It also handles packaging and distribution.
- **Harness definitions** are data (YAML), not code. The engine loads them.
- **CLI** runs `sync`, `sync --check`, and `--explain`.

Keep these boundaries in code. The spec's invariant I15 (input locality) depends on them.

## 4. Build order

Work in this order. Each step has a test gate before the next step begins.

### Step 1. Engine: directives and stage 1

Directive grammar (§5.0):

- Include: `<!-- include:<path> -->`, path relative to the package root.
- Slot: `<!-- slot:<key> -->`, key is a dotted identifier (segments of letters, digits, underscore).
- EJS: `<%= expr %>` or `<% expr %>`. Optional family.

Stage 1 (`S1(markdown, buildFacts)`):

1. Find directives outside code fences. Use a CommonMark-compliant parser to detect fences.
2. Replace each include with its partial, applying the same rules recursively. Remove one trailing newline from the partial before substitution.
3. Evaluate EJS with build facts in scope. On failure, keep the directive verbatim.
4. Keep every slot directive (I5), including slots that come from included partials.
5. Never change anything inside a code fence (I3).

Stage 1 takes only the markdown and build facts. It must not read context or harness (I2).

Fixtures to pass: `s1-include-basic`, `s1-include-keeps-slot`, `s1-fence-literal`, `s1-ejs-output` (requires EJS), `s1-skill-tree`.

### Step 2. Engine: stage 2

Stage 2 (`S2(markdown, context, harness)`):

1. Replace each slot with `context[key]` if the key is defined.
2. If the key is not defined, keep the directive verbatim (I4).
3. Never change anything inside a code fence (I3).
4. Include and EJS are not resolved at stage 2. Stage 2 runs slot completion only.
5. Output must be idempotent: `S2(S2(m)) = S2(m)` (I6).

Fixtures to pass: `s2-slot-resolved`, `s2-slot-unresolved`, `s2-fence-literal`.

### Step 3. Gates

- **Gate1** (after stage 1): fail if any include or EJS directive remains outside a code fence (I7).
- **Gate2** (after stage 2): fail if a slot directive remains outside a code fence, or if any key in the inventory is missing from context. The inventory is the set of slot keys in the stage 1 output outside fences (I7).
- **GateM** (manifest, see Step 4): see the list in Step 4.
- Each unresolved directive produces a warning. The renderer itself never fails on unknown content (§5.3). Only the gate fails the run.

### Step 4. Manifest and merge

Do this after the user answers Question 1, and after you have drafted the manifest schema. The spec does not define the schema (§5.4 "Open"). You design it, record it as schema version 1, and show it to the user for review before freezing it.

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
- **Managed regions**: generated content lives in marked blocks. Text outside the markers must never be overwritten (§6.2).

### Step 7. Trust and safety (§5.8)

- Canonical content is trusted.
- Context values are semi-trusted. The gate must reject control characters and hidden Unicode (zero-width characters, bidi overrides) in interpolated values. Define the exact character set and record it.
- If you ship the engine as a binary, ship checksums (`SHA256SUMS`) and verify them before every render.
- Include paths must stay inside the package root. Reject `..` and absolute paths.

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

Runner behavior:

1. For each case, run the stage named in `case.json`.
2. For S1 cases, pass `facts.json` as build facts when present.
3. For S2 cases, pass `context.json` as context.
4. Run the gate named in `case.json` and check its result.
5. Compare the output with `expected.md`, or each file under `expected/` for tree cases. Normalize line endings and trailing whitespace on each line before comparing. Do not normalize anything else.

Current coverage: 8 cases, covering S1 include, slot, EJS, fence, and skill-tree behavior, and S2 slot resolution, unresolved slots, and fences. The fixtures do not cover manifests or front matter, which are explicitly deferred.

### Gaps you must cover yourself

Write tests for these, and label them as project tests, not spec conformance:

- Manifest and merge rules (I12, I13, I14, I15)
- Harness isolation and path disjointness (I8, I9)
- Front matter determinism (I11)
- Idempotence of stage 2 under varied inputs (I6, beyond the one fixture)
- Gate behavior for each GateM condition

Optional: property-based tests of invariants I1–I15 (§5.0).

## 6. Free surfaces (choose and record)

These parts are free (§7). Choose a format, record it in the decisions log, and keep it stable:

- Attribution marker wording and syntax
- Traceability README layout
- CLI command names and flags (beyond `sync`, `sync --check`, `--explain`)
- Explain output format
- Harness YAML field names
- The manifest schema itself (§5.4 "Open"). This is required work, not a free surface. Design it and version it.

## 7. Common mistakes (check before finishing)

- Visible template delimiters such as `{{var}}` in canonical content. Use HTML comments for directives (§5.1, §6.4).
- Per-harness forks of canonical text. Output must come from one source (§6.4).
- Copying shared content into each repo instead of referencing it (§6.4).
- Engine walking the file tree. Discovery belongs in the envelope (§6.2).
- Folding a scoped rule into a root file without its condition (§6.4).
- Stage 1 reading context or harness (I2).
- Stage 2 resolving includes or EJS (§5.2).
- The renderer failing on unknown content. Only the gate may fail (§5.3).
- Adding manifest keys outside a reverse-domain namespace (§5.4).
- Dates or YAML anchors in the manifest (§5.4).
- Putting front matter in canonical files. It is generated from the manifest entry (§5.4).
- Config shipping inside the package (§5.4).

## 8. Definition of done

- [ ] User answered Questions 1–3, and the answers are in `docs/decisions.md`.
- [ ] Engine passes all 8 fixture cases that its language supports, with the gate result from each `case.json`.
- [ ] Gate1, Gate2, and GateM each have tests for their failure conditions.
- [ ] Manifest schema v1 is drafted, reviewed by the user, and versioned.
- [ ] Merge rules have tests for I13, I14, and I15.
- [ ] Each declared harness has a YAML definition checked against its current documentation.
- [ ] `sync --check` detects a hand edit inside a managed region.
- [ ] Context sanitization rejects control characters and hidden Unicode.
- [ ] Traceability README and attribution markers are generated and tested.
- [ ] Distribution works for the chosen option from Question 3.
- [ ] Every free-surface choice is recorded in `docs/decisions.md`.
