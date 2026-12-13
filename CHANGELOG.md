# Changelog

## 1.4.0 — 2026-12-13

- Added the optional `security` module. `SECURITY-TESTING.md` pairs each security rule with the test that proves it: secrets and access, including how to choose a secret manager; automated gates; validation, fail-closed and data-level authorization rules; resilience; and the changes that require a manual review or penetration test. `INCIDENT-RUNBOOK.md` is a one-page plan for revoking credentials, isolating a service, preserving evidence and holding a blameless review. `.github/workflows/secret-scan.yml` scans the whole Git history on pushes to `main` and on pull requests, with a pinned, checksum-verified scanner that never prints a secret.
- The guardrails and tool policy now keep secret files such as `.env*` out of an agent's reach and treat model output as untrusted input. The evaluation plan gains an unsafe-output case, and `INFRASTRUCTURE.md` prefers secrets injected at runtime for local configuration.
- The installed `npm audit` workflow now uses the current major version, v7, of its three GitHub actions.
- `OPEN-SOURCE.md` gains checks that a first outside user would otherwise find: addresses in commit trailers, hooks and documented commands run from the folder the documentation names, CI that runs the README's commands on every supported operating system, screenshots taken from the build being published, and a stated place for questions, bugs and vulnerabilities.
- `AGENTS.md` says that a file which only imports or links it is a pointer and not a copy, that a rule which must always apply belongs in the root file, and how to credit a tool where addresses are not allowed in commit messages.

## 1.3.0 — 2026-12-05

- Added the optional `regulated` module. `governance/REGULATED-SYSTEMS.md` applies only to projects under GDPR, SOC 2 or ISO 27001 commitments, the EU Cyber Resilience Act, DORA or the EU AI Act. It starts with the decisions to record, then covers supply chain, privacy, extensions, incidents, exit, AI systems and honest compliance wording.
- The constitution now forbids claiming compliance or a certification that no current audit supports, and points regulated deployments to the new module. The skills policy forbids fetching extensions at runtime in regulated or production environments.
- The installed `npm audit` workflow now runs on pushes to `main`, pull requests and weekly, installs without lifecycle scripts, verifies registry signatures, and fails when the audit fails.

## 1.2.0 — 2026-12-05

- Added the optional `open-source` module. `OPEN-SOURCE.md` applies only when a private or commercial repository is about to be published. It starts with an interview of the owner, then lists checks and ends in a sign-off gate that blocks publication until it is complete.
- Updated locked dependencies so `npm audit` reports no vulnerabilities.

## 1.1.0 — 2026-10-20

- Removed the `CLAUDE.md` template. `AGENTS.md` is now the single, tool-agnostic instruction file; its useful guidance (explicit assumptions, spec-first task tracking, style matching, orphan cleanup) moved into `AGENTS.md`.

## 1.0.0 — 2026-08-29

- Added equivalent Bash and PowerShell installers.
- Added preflight conflict detection and timestamped backups for forced replacement.
- Added selectable evaluation, infrastructure, NemoClaw, and MCP modules.
- Added an installation state record and post-copy verification.
- Made the MCP server self-contained and verified it against installed project artifacts.
- Replaced automatic dependency mutation with a read-only dependency audit workflow.
- Added Linux and Windows bootstrap smoke tests.
- Added a complete installation and adoption guide.
