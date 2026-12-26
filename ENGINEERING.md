# Engineering rules

The rules that today live in each repository's AGENTS.md, written once for the whole
organization. Each repository's AGENTS.md points here and adds only its own commands and paths.
Each rule names what enforces it; "(review)" means only review does.

1. **Same behaviour in every language.** A behaviour change lands in every language of the
   package in the same pull request, and every language passes the spec's cases.
   Enforced by the parity job of each language's CI.
2. **Spec first.** A new rule or a changed rule starts with new cases in `spec/` of capibr/br.
   Cases are never deleted to make a package pass. (review)
3. **Coverage 100%.** Lines, branches, functions and statements for JavaScript; `--min=100` for
   PHP. No threshold is lowered and no file is excluded to get green. Enforced by CI.
4. **Mutation testing.** Infection for PHP, Stryker for JavaScript, with the thresholds in each
   package's config file. Enforced by CI.
5. **Strict types and static analysis.** TypeScript `strict`, `exactOptionalPropertyTypes`;
   PHPStan level 9. No new `ignoreErrors` entries to silence findings. Enforced by CI.
6. **Zero production dependencies.** Tooling goes in dev dependencies. (review)
7. **Conventional Commits** on pull request titles, squash merges only. Enforced by the
   commitlint workflow and the `main` ruleset.
8. **Generated files are not edited by hand:** changelogs, release manifests and anything
   under `.mnema/`. (review)
9. **Compatibility.** Semantic versioning. A removal is announced as deprecated for at least
   6 months first. A government rule that only accepts more inputs is a minor; one that rejects
   inputs accepted before is a major. (review)
10. **Runtimes.** Each package supports the runtime versions their projects still maintain
    with security fixes, and drops one only in a minor release, noted in the changelog. Today:
    Node.js 22, 24 and 26; PHP 8.3, 8.4 and 8.5. Enforced by the CI matrices.
11. **Never:** commit secrets, bypass hooks, loosen a CI gate inside an unrelated change, or
    change one language's tests to make parity pass.
