# Discover the repository contract

Read root and scoped agent instructions before editing. Derive commands from
current configuration; do not assume a language, runner, package manager, branch
name, service, or CI provider.

## Selection and environment

1. Inspect build/package manifests, runner configuration, task wrappers, and CI
   workflows, including reusable jobs, shards, optional lanes, and platform matrices.
2. Locate colocated tests, shared-package tests, browser/integration suites,
   generated cases, smoke tests, and live/QA harnesses within the requested scope.
3. Identify setup/teardown, external services, database engines, credentials,
   network requirements, and supported focused commands. Use documented setup;
   installing dependencies or accessing services must remain within task authority.
4. Record the commands that select candidates and keepers, including direct-file
   developer commands. Verify that moved tests still execute in required lanes.

## Protected contracts

Identify public APIs, adapters, serialization, permissions, tenant isolation,
privacy, persistence, transactions, migrations, concurrency, retries, recovery,
cancellation, defaults, ordering, platform behavior, packaging, and release
contracts actually present. Keep distinct failure modes even when payloads match.
Inspect fixture implementations: an in-memory substitute may not prove the real
storage or lifecycle boundary. Preserve tests of configuration opt-ins and gates.

## Checks and delivery

Use the repository's affected tests, formatting/linting, type/build checks, and
available dependency, unused-file, and unused-export checks as required. Ordinary
PR CI may omit some dead-code phases. Report checks unavailable locally.

Inspect local changes and active processes before work. Never mutate files while
tests use the checkout. Coordinate resource-heavy runs; clean only owned resources.
Keep production seam removal separately justified by runtime callers, published
exports, generated consumers, and supported integrations.

Follow current branch, review, PR-template, and merge policies within existing
authorization. Do not prescribe merge versus rebase universally. Keep audit
evidence in task/PR notes unless repository documentation changes are requested.
Refresh target changes before delivery and move new regression coverage into a
keeper before retiring its old file. Verify checks against the actual final head.
