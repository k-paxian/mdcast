# AGENTS.md

This repository is the mdcast specification. Agents implementing the spec must read the guide before doing any work.

## Read first

- [`docs/implementation-guide.md`](docs/implementation-guide.md): the implementation guide. It has the questions to ask the user, in order, the build steps, the verification rules, and the definition of done.
- [`README.md`](README.md): the normative spec. §5.0 and the MUST statements in §5.1–§5.8 are required.
- [`fixtures/README.md`](fixtures/README.md): the conformance test cases.

## Rules

- Keep this repository specification-only: documentation and static fixtures, including illustrative
  code samples. Do not add implementation code, test runners, CI, or repository-check tooling.
- No repository checks are required here. Implementation verification belongs in implementation repos.
- Ask the user the questions in the guide's §2, in order, one per call. Do not ask about config format, engine language, or EJS. Those follow from the ecosystem answer.
- Record every user answer and every default you apply in `docs/decisions.md` in the implementation repo.
- Do not invent harness file formats. Check each tool's current documentation.
- Do not change the spec in this repo unless the user asks. Spec changes go through the proposal path in §8.
