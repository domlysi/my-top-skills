---
name: test-audit
description: >
  Garden the test suite by finding and removing redundant, vacuous, or
  implementation-coupled tests while preserving useful regression coverage.
  Use for test audits, test pruning, duplicate coverage, or reducing CI test
  cost, test consolidation, test review, or preventing brittle tests during
  test authoring. Supports focused cleanups and coordinated audit campaigns.
---

# Test Audit

Reduce execution and maintenance cost while preserving meaningful failure
detection. Investigate aggressively; delete only with evidence. Retaining an
area after review is a valid result. This skill is self-contained; upstream
attribution is in [source notices](references/sources.md).

## Choose the scope

- Focused cleanup: follow this entry point and read the
  [candidate evidence guide](references/audit.md) before editing.
- Multiple owners, agents, or PRs: also read [campaign guide](references/campaign.md). Declare
  whether the work is a targeted sweep or an exhaustive subsystem audit.
- Validation and cost claims: read [references/validation.md](references/validation.md).
- Repository setup, commands, invariants, and delivery: read
  [repository discovery](references/repository.md) alongside repository instructions.

## Decision gate

For every proposed removal, answer:

1. Which observable contract and plausible regression do the assertions cover?
2. Which retained file/case detects that regression through the responsible
   production code? Otherwise, why is the assertion vacuous or contract retired?
3. Does this candidate uniquely cover a transport, permission, lifecycle,
   storage boundary, platform, default, or other independent failure mode?
4. What improves: executions, fixtures, processes, maintenance, or runtime?

Prefer the smallest test that reaches the code responsible for the contract.
A broader suite is not automatically stronger proof. Similarity, size, slowness,
or suspected AI authorship alone never justify deletion.

## Authoring gate and duplication prevention

Apply this gate to tests added or changed during gardening:

- Name the observable contract and credible regression that existing proof misses.
  If a helper passes with its caller broken, exercise the caller's behavior.
  Extend an appropriate owner or table before adding another suite; another layer needs a distinct risk.
- Exercise the responsible production behavior. Do not add a mock that supplies
  the result being asserted or a production hook solely for convenient testing.
- Check observable outcomes that survive behavior-preserving refactors. A
  negative case must reach its named guard with otherwise valid inputs.

For affected shared contracts, check whether retained proof reaches each relevant
production entry point or only a helper/alternate endpoint. Inspect mocks that
replace validators, schema metadata, or form renderers: they cannot prove the
behavior they bypass. Check model-driven field exposure and persistence-to-display
outcomes where relevant. Prefer extending shared case tables across entry points,
with intentional differences explicit. Record gaps without expanding cleanup
into unauthorized product work or claiming a complete feature audit.

For regression tests added to repair a product defect, demonstrate failure on
the pre-fix behavior at the intended assertion and success after the repair.
Report unavailable baseline proof explicitly.

## Focused workflow

1. **Inspect:** pin the base; read candidates, keepers, fixtures, production
   callers, history, and CI routing. Preserve unrelated work.
2. **Plan:** mark retain, repair, consolidate, delete, or defer. Name remaining
   proof and assertions to move; look for redundant suites as well as cases.
3. **Prove:** establish the affected baseline locally or from matching-revision
   CI. Diagnose failures before treating them as cleanup candidates.
4. **Edit:** move unique assertions first, then retire duplicates and unused
   support. Production-seam deletion needs its own caller/contract evidence.
5. **Validate:** run keepers and affected siblings, verify selection, and apply
   the validation guide's intended-failure controls where needed.
6. **Check orphans:** inspect now-unused fixtures, test helpers, imports, exports,
   dependency declarations, and runner registrations. Use repository-provided
   static/dead-code checks where applicable. Remove production seams only with
   separate caller and compatibility evidence.
7. **Review:** reconcile deleted contracts with retained proof. Publish or merge
   only within the task's authorization.

## Completion and reporting

Keep audit decisions, plans, ledgers, and validation evidence in the task and
PR description. Do not create or modify repository documentation, including
audit receipts or reports, unless the human explicitly requests
documentation changes. A test cleanup does not need a repository report.

Report removals and keepers, retained/deferred candidates, checks and limitations,
distinct cases versus repeated executions, and test/support versus production
LOC. Label cost evidence as measured, estimated, or historical; a proven
simplification does not require a measurable speedup.

State the actual endpoint: findings, validated local patch, published PR,
intermediate merge, or landed in the intended target. Stop at the requested
scope/time limit or completed delivery, not a deletion quota. For another pass,
refresh the base and prior findings; revisit retained tests only with new evidence.

## Related skills

Use `testing-pitfalls` for deeper diagnosis of false confidence in assertions,
framework-specific testing skills for runner details, and `test-driven-development`
for product fixes. This skill remains usable without those skills installed.
