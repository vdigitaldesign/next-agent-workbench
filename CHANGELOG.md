# Changelog

Release contents and adoption notes for Next Agent Workbench. Versioning follows [the release guide](docs/releasing.md).

## Unreleased

### Changed

- Update Next.js and `eslint-config-next` from `16.4.6` to [`16.5.0`](https://github.com/vercel/next.js/releases/tag/v16.5.0).
- Update React and React DOM from `19.3.0` to `19.3.1`, and `eslint-config-next` from `16.4.3` to `16.4.6`.

### Security

- Update the locked `cross-spawn` dependency from `7.0.6` to `7.1.2` to fix [Windows batch-command injection](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) and the related argument-escaping issue. This is a transitive ESLint development dependency; no direct dependency or override is added.
- Update Next.js from `16.4.3` to `16.4.6`, including the [security fixes in `16.4.5`](https://github.com/vercel/next.js/releases/tag/v16.4.5). No application or configuration migration is required for this scaffold.

Known limitation: the existing ESLint development dependency tree still reports [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) through `minimatch`. That dependency tree is unchanged by this update; remediation belongs in a separate tooling update.

## [0.2.0](https://github.com/vdigitaldesign/next-agent-workbench/releases/tag/v0.2.0) - 2026-10-29

### Added

- GitHub Actions checks for pull requests and pushes to main, with documentation, checker, and application checks selected from the changed files.
- README instructions for creating a project from the GitHub template and adapting package metadata, product identity, documentation, and agent rules.

## [0.1.0](https://github.com/vdigitaldesign/next-agent-workbench/releases/tag/v0.1.0) - 2026-10-29

Initial public release.

### Added

- A Next.js App Router scaffold with React, TypeScript, Tailwind CSS, ESLint, and an npm lockfile.
- Shared instructions for Codex and Claude Code covering task scope, authorization, review, manual QA, and handoff between sessions.
- Proportionate verification guidance, concise handoffs that reuse task status, and cleanup of task-owned temporary work.
- A local documentation checker for Markdown structure, repository links, heading anchors, and the shared agent-file contract, with regression tests using Node.js's built-in test runner.
- Documentation rules for current contracts, specifications, decisions, and history, with source ownership and progress synchronization across repository documents or an optional external workspace.
- A focused skill guide with Next.js reference documentation, selected Vercel/Next.js workflows, prerequisites, and fallbacks.
- Contributor guidance, a pull request template, starter versioning and release instructions, and an MIT license.
