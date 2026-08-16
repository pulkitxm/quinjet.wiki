# Patterns

Nine cross-cutting syntheses. Each one names the consensus the eighteen
repositories share, the camps where they split and the reasoning on each side,
a comparison across the whole corpus, and a closing checklist a new Rust
project can apply directly.

## Chapters

- [Formatting and Style](Practices-Patterns-Formatting-and-Style): rustfmt camps, nightly
  options, editorconfig, and the formatters around Rust.

- [Lints and Static Analysis](Practices-Patterns-Lints-and-Static-Analysis): lint tables,
  deny versus warn philosophy, clippy.toml knobs, and supply-chain scanners.

- [CI CD Patterns](Practices-Patterns-CI-CD-Patterns): workflow architecture, matrices,
  caching, pinning, hardening, and release pipelines.

- [Project Structure](Practices-Patterns-Project-Structure): single crate versus workspace,
  module conventions, and where large files get split.

- [Testing Strategies](Practices-Patterns-Testing-Strategies): real-binary harnesses,
  snapshots, property tests, fuzzing, and coverage.

- [Error Handling and API Design](Practices-Patterns-Error-Handling-and-API-Design): error
  types, exit codes, panic policy, and API discipline.

- [Rust Language Idioms](Practices-Patterns-Rust-Language-Idioms): zero-copy, newtypes,
  concurrency selection, macros, and unsafe policy.

- [Dependencies, Releases, and Distribution](Practices-Patterns-Dependencies-Release-Distribution):
  dependency hygiene, MSRV, changelogs, and shipping binaries.

- [Documentation Practices](Practices-Patterns-Documentation-Practices): rustdoc gates,
  manuals, templates, and generated references.
