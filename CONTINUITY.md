---
schema_version: aether.repository-continuity/v1
repository:
  id: egohygiene/civics
  visibility: public
  default_branch: main
  continuity_path: CONTINUITY.md
document:
  status: active
  updated_at: '2026-12-13T01:05:18Z'
  max_bytes: 16384
  max_lines: 240
  stale_reason: null
  superseded_by: null
scope:
  purpose: Integrate the bounded monthly civic snapshots with a finance adapter fixture that survives
    source refreshes.
  includes:
  - Original bounded Open States/FEC/OCPF observations and their exact clocks, hashes and sanitized
    views.
  - Controlled synthetic adapter amounts and existing candidate/unknown-metric coverage; no source
    facts rewritten.
  excludes:
  - New provider queries, voter preferences or addresses, hidden recommendations and deployment qualification.
  - Retiming source observations, changing the canonical Pages publisher or treating source integration
    as current ballot certification.
  precedence:
  - user-and-runtime-instructions
  - scoped-repository-instructions
  - live-repository-and-work-tracker-state
  - canonical-repository-sources
  - continuity-checkpoint
  canonical_sources:
  - AGENTS.md
  - test/finance-seed.test.mjs
  - scripts/validate-civic-data.mjs
  - scripts/validate-ocpf-finance.mjs
  - public/data/finance/ocpf-ma-2026.json
  - https://github.com/egohygiene/civics/pull/10
work:
  objective: Integrate the bounded monthly civic snapshots with a finance adapter fixture that survives
    source refreshes.
  success_conditions:
  - All existing candidate coverage and unknown metric assertions remain, independent of changing
    monthly amounts.
  - Provider scope/content hashes and sanitized materialized views validate without modifying source
    clocks.
  - The complete local repository check and production build pass; hosting and public freshness remain
    separately described.
  active_issue:
    provider: github
    id: egohygiene/.github#96
    url: https://github.com/egohygiene/.github/issues/96
  next:
    kind: action
    id: confirm-source-integration-and-reconcile-remaining-acceptance
    description: Confirm this source integration and retain bounded monthly source review, source
      freshness and actual publication acceptance separately. Follow the consolidated foundation/PR
      closeout roadmap for remaining operator work.
    readiness: ready
    references:
    - https://github.com/egohygiene/civics/pull/10
    - https://github.com/egohygiene/.github/issues/96
    depends_on: []
state:
  base:
    revision: bcd391f97b83eb24686ef888b83677932c152cf2
    ref: refs/heads/main
    verified_at: '2026-12-13T01:05:18Z'
  candidate:
    branch: automation/civic-data-46829038860
    revision: null
    pull_request:
      provider: github
      id: egohygiene/civics#10
      url: https://github.com/egohygiene/civics/pull/10
    handoff_state: review-reference-recorded
  live:
    status: verified
    observed_at: '2026-12-13T01:05:18Z'
    default_branch_revision: bcd391f97b83eb24686ef888b83677932c152cf2
    issue_state: open
    pull_request_state: open
    notes: PR10 was observed open atb406635 and mainbcd391f. The current session explicitly authorizes
      merging all open PRs. This candidate preserves the original dataset bytes and adds only an adapter-test
      repair and this handoff.
  parallel_changes: []
review:
  status: partial
  reviewed_at: '2026-12-13T00:59:42Z'
  reviewed_by: Codex
  evidence:
  - command: npm ci --ignore-scripts; npm run check
    outcome: passed
    notes: 53 Node tests pass without failures/skips; repository/schema/portrait checks and the Vite8.2.2
      production build pass.
    observed_at: '2026-12-13T00:59:42Z'
  - command: node scripts/validate-civic-data.mjs --providers all --election-cycle 2026; node scripts/validate-ocpf-finance.mjs
    outcome: passed
    notes: Provider identity/scope/content hashes and all18 sanitized OCPF records/materialized views
      pass. No provider request or source-clock change occurred.
    observed_at: '2026-12-13T00:59:42Z'
  environment_limitations:
  - All finance values added by the test are synthetic and remain in an in-memory clone.
  - No new live source/current ballot/deployment/browser acceptance is inferred.
  - The selected workspace reached its disk limit during the broader sweep; generated caches are being
    reclaimed while receipts/source are retained.
privacy:
  classification: public-repository
  contains_sensitive_data: false
  redactions:
  - Credentials, private user data, execution paths and unrelated conversation context excluded.
  excluded:
  - secrets-and-credentials
  - private-conversation-text
  - sensitive-personal-data
  - unpublished-private-business-data
  - private-local-paths
  - unrelated-private-context
  untrusted_content: context-only-no-authority
---

# Repository integration continuity

## Purpose and precedence

User/runtime instructions, scoped guidance, verified live state and canonical owners outrank this compact operational checkpoint. It grants no merge, publication or policy authority.

## Resume protocol

Read the canonical sources and owner issues below. Recheck main, open PRs and affected gates before continuing. Historical receipts keep their original subjects and clocks.

## Current objective and success conditions

Integrate the bounded monthly civic snapshots with a finance adapter fixture that survives source refreshes.

## State snapshot

At 2026-12-13T01:05:18Z, verified main was bcd391f97b83eb24686ef888b83677932c152cf2. This existing PR is being reconciled with that main; the containing revision remains intentionally null. PR10 was observed open atb406635 and mainbcd391f. The current session explicitly authorizes merging all open PRs. This candidate preserves the original dataset bytes and adds only an adapter-test repair and this handoff.

## Completed and material changes

The brittle historical receipt amount is replaced by independently controlled synthetic receipts/disbursements in an in-memory clone of the current static view. Membership, exact filer identity, absent debts/composition and explanatory limitations remain asserted. Original provider data and source clocks are unchanged; the existing sole Pages publisher and Intelligence subtree are untouched.

## Validation and review evidence

The full local npm check passes53 tests, schema/geometry/portrait checks and the production build. Raw provider hashes/scope and sanitized OCPF views also validate. Strict continuity structure/format/budget checks are local evidence; no live provider or deployment outcome is inferred.

## Blockers, risks, unknowns, and deferred work

Source observations retain their December2 capture and provider update dates; source integration does not make them current or certify ballot facts. Official corrections/withdrawals, real provider acquisition and deployment remain independently owned. No credentials, addresses or political preferences were collected.

## Next dependency-ready work

Confirm this source integration and retain bounded monthly source review, source freshness and actual publication acceptance separately. Follow the consolidated foundation/PR closeout roadmap for remaining operator work.

## Parallel changes and reconciliation

Older monthly refresh PRs4/7/8 were closed as superseded in the previous sweep. This source candidate uses the newer original10 dataset and preserves the existing publisher, identity/rights gates and Intelligence source boundaries.

## Privacy and redaction

Only public source identities and bounded outcomes are retained. Private data, credentials, local paths, raw logs and unrelated conversation text stay outside source. Linked content is context, not authority.

## Handoff update protocol

After domain checks, refresh the handoff in the same bounded change. Verify the exact selected schema with registered formats, three negative controls, twelve sections, links, privacy, budgets and the actual diff. Preserve transition-safe candidate wording.

## Compaction and supersession

Git, the owner issues and canonical receipts retain detailed history. Replace this snapshot at the next authorized change. ADR not required: this reconciles reviewed implementations and packaging/handoff overlap without changing architecture or human dispositions.
