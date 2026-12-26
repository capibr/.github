# Contributing to Capibr

Thanks for helping. These rules apply to every Capibr repository; a repository's own
CONTRIBUTING.md adds the commands for its languages.

## Before you start

- **A bug:** open an issue with the input, the result you got and the one you expected.
- **A new document or a government rule change:** open a "New document or rule" issue with a
  link to the official source. The cases go into [spec](https://github.com/capibr/br/tree/main/spec) first.
- **A new language:** open a "New language" issue; languages are added in the order explained
  in the roadmap, so a request with use cases helps.
- **A question:** use Discussions, not issues.

## The rules every pull request follows

See [ENGINEERING.md](ENGINEERING.md) for the full list. In short:

1. Every language gives the same answer for every case in the spec.
2. Coverage stays at 100% of lines, and the mutation score does not drop.
3. No production dependencies.
4. The pull request title is a [Conventional Commit](https://www.conventionalcommits.org/):
   merges are squash-only, so the title becomes the commit on `main`.
5. Versions and changelogs come from release-please. Do not edit them by hand.

## Security

Never report a vulnerability in a public issue. Follow [SECURITY.md](SECURITY.md).
