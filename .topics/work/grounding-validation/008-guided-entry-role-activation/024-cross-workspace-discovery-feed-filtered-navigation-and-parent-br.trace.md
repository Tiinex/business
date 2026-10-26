# Continuity Context

- Envelope Schema: [tiinex.root.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/tiinex.root.v1.schema.md)
- Parent
  - Parent Schema: [tiinex.task.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/core/task/tiinex.task.v1.schema.md)
  - Created At: 2026-10-12 23:07:16
  - Trace: [001-grounding-validation-and-acceptance.trace.md](../001-grounding-validation-and-acceptance.trace.md)
  - Origin:
    - [relative](../001-grounding-validation-and-acceptance.trace.md)
- Current
  - Current Schema: [tiinex.evidence.v1](https://github.com/Tiinex/docs/blob/9ef3c2caed38152b1948c93cb45c985786660d91/.topics/.schemas/core/evidence/tiinex.evidence.v1.schema.md)
  - Created At: 2026-10-23 14:04:44
  - Authors: Anchor (bounded local Core candidate)
  - Why: Improve cross-Workspace grounding navigation without fabricating currentness or priority
  - Summary: Bounded local Core discovery enhancement with filter-safe feed and contextual Parent breadcrumbs
  - Status: ready/local

---

# Cross-Workspace Discovery Feed — Filtered Navigation and Qualified Parent Breadcrumbs

## Supported Claim Or Question

- Supported Claim Or Question: Can a new receiver interrogate an identical 17-Workspace grounding baseline using cheap, schema-derived kind and exact Workspace filters, cursor-safe pagination and bounded observed Parent breadcrumbs, while retaining global Workspace coverage and refusing to manufacture currentness or authority?
- Evidence Role: Local source-owner Core implementation candidate and regression evidence under the existing Business Grounding Validation Task; not owner adoption, final acceptance, published repository source, or formal Handoff.

## Provenance

- Known Source: Exact operator-delivered `tiinex-031-1-1-1.handoff-package.zip` with 17 qualified Workspace snapshots, Start, bootstrap, Core candidate code, Native schema material and prior Business Evidence 022/023.
- Source Ownership: Core owns CLI implementation; Business owns Grounding Validation and Sigma acceptance; no remote owner adoption is claimed.
- Preservation Basis: An isolated local continuation of all 17 Workspace snapshots, with the original carrier bytes preserved separately.
- Provenance Limits: No externally attested receiver tool chronology, full Core regression certification, VS Code installed-host verification, or semantic currentness facts.

- Source: Exact operator-delivered `tiinex-031-1-1-1.handoff-package.zip`, 17 independently qualified Workspace snapshots; Start + SHA-256 verified bootstrap and clean receiver orientation prior to any content inspection.
- Existing baseline: `discover-carrier-frontier` returned 409 parsed records, 205 topological leaves, 176 selected `.topics` candidates, 17 Workspaces, 409 unresolved currentness states, and eight historical Parent mismatches.
- Ownership: Core owns CLI/source changes, Business owns Grounding Validation; Native/Interop Entry and Role semantics are unchanged in this batch.
- Preservation: Isolated writable copies of the complete carried Workspaces; no remote source changes or inferred owner adoption.

## Changes In This Candidate

- Introduce exact optional `--workspace <id>` and `--kind <schema-derived-kind>` filters for `discover-carrier-frontier`. All filters are read-only; unknown Workspace IDs and kinds block instead of silently yielding misleading emptiness.
- Keep `latestCandidateByWorkspace` computed from the **unfiltered** selected-scope baseline even when the chronological page is filtered, so Workspace coverage does not disappear behind local interest.
- Distinguish `feed.total` (filtered candidates) from `feed.inScopeTotal` (whole scope). Expose explicit filter, total kind distribution and in-scope kind distribution; do not infer activity, active Tasks or semantically current winners.
- Bind pagination cursors to the qualified projection plus exact kind/Workspace/scope; reject reused cursors when the filter differs. Pagination remains bounded at 100 entries per page unless `--full` is explicitly requested.
- Add up to three observed Parent breadcrumbs to each returned candidate, each carrying an exact `focusArg`, title and schema-derived kind; include detected Parent-integrity mismatch nodes where observed. Breadcrumbs are only topology navigation, not qualified integrity assurance, currentness, authority, or a required traversal depth.
- Add an optional, bounded `--focus ... --depth <1..4>` for contextual inspection, without mandating a fixed exploration depth. Invalid depth and depth without focus block.
- Preserve strict CLI option rejection; update the public CLI help text accordingly.

## Evidence Material

- Regression material
  - Material: Targeted Core test execution for carrier-frontier discovery, portable CLI capability, portable smoke and source-frontier comparison.
  - Material Kind: Receiver-local isolated Core source candidate and test receipts.
  - Description: 23/23 tests passed; no assertion of full Core suite pass.
- Receiver-material discovery
  - Material: Exactly qualified `tiinex-031-1-1-1.handoff-package.zip` and its 17 Workspace bindings.
  - Material Kind: Read-only portable Tooling orientation/discovery output.
  - Description: 409 records, 205 total leaves, 176 `.topics` candidates, 8 historical Parent-integrity mismatches, unresolved currentness.
- Source patch
  - Material: Core candidate changes in `carrierFrontier.discovery.js`, CLI run/help and focused regression assertions.
  - Material Kind: Local unpublished source candidate.
  - Description: Provides filtered feed and Parent breadcrumbs with explicit epistemic boundaries.

## Independent Local Verification

- Core targeted regression: 23/23 tests passed across carrier frontier discovery, portable CLI affordances, portable smoke and source-frontier comparison.
- Added negative assertions for missing/invalid kinds and Workspaces, invalid depth, mismatched-filter cursor replay, and CLI invocation behavior.
- On the actual carried snapshot, `workspace=business,kind=evidence,limit=3` returned a bounded feed of 23 matching candidates while retaining 17-Workspace coverage and the global 176-candidate scope. Latest Evidence 023 offered a topological Parent trail to the Grounding Validation Task and then the Grounding And Continuity Readiness Project; this is a navigational hint, not automatic priority confirmation.
- The unchanged initial 17-Workspace source remains authoritative for all chronology claims; filtered interest never masks unresolved semantic currentness.

## Capability And Risk Matrix

| Concern | Now demonstrable | Still open |
|---|---|---|
| All Workspace coverage | 17/17 retained, filter-independent | Unknown uncarried Workspaces cannot be inferred |
| Global chronological leaf feed | Sorted and cursor-paginated | Created At is not last modified or governing priority |
| Subset discovery | Kind and Workspace filters, strict errors | Kind is schema identity only; `other` can contain heterogeneous classes |
| Navigable ancestry | Bounded Parent breadcrumbs + exact focus arguments | Relation integrity/mismatches and semantic applicability need independent inspection |
| Full relation context | Existing focus operation; configurable bounded depth | Invocation-specific focus does not prove currentness, Returns or governing Task |
| Changed snapshots | Existing `--compare-carrier` | Snapshot diffs are not source-level last-modified timestamps |
| Semantically current frontier | Unresolved honestly | Requires qualified lifecycle/currentness evidence and actor judgment |
| Explore review seam | Existing Native candidate had positive receiver behavior | No host-attested, technically enforced pre-mutation operator gate |
| Full Core regression and installed host | Prior 57 targeted + this 23 targeted | Full Core/VS Code integration remains open |

## Boundaries And Next Gate

- Do not promote a candidate's recency, isolated topology leaf classification or breadcrumb into semantic work authority; operator review remains separate from mutation authorization.
- These are local source candidates. Before presenting a new independent acceptance test, verify that an exact successor carrier preserves all 17 Workspaces and embeds this new Core runtime, or explicitly report the packaging blocker instead of claiming it is delivered.
- The next single receiver test should determine whether a fresh Anchor can use a shared baseline, inspect differentiated candidates and meaningful ancestors, and propose a direction before any mutation, without guiding it through CLI commands.
- Final Sigma acceptance, owner publication, full Core suite and installed VS Code host behavior remain open.

## Preservation And Fidelity

- Preservation State: The existing qualified Business Task is used for a local provisional Evidence candidate; the original carrier and external sources remain unchanged.
- Fidelity Notes: The test counts, CLI flags and returned candidate metadata were checked against actual local commands, not inferred from the original screenshot.
- Known Losses: Raw process-output receipts and complete Core full-suite logs are not independently attached; source-owner publication and host-attested chronology are out of scope.

## Interpretation Limits

- Does Not Prove: Universal semantic currentness, complete frontiers outside the carried qualified snapshot, source-owner adoption, host-independent chronology, or authority to change repository or close the validation Task.
- Must Not Be Used As: Formal Handoff acceptance, a guaranteed Explore mutation guard or final grounding certification.
- Not Yet Used As: Adopted source-owner change, formal Handoff, final Task closure or Sigma acceptance.
- Must Not Be Treated As: Universal current work truth, compulsory traversal instruction, mutation authorization, or verification of an unobserved host.

---

# Continuity Integrity

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: [001-grounding-validation-and-acceptance.trace.md](../001-grounding-validation-and-acceptance.trace.md)
  - Value: EQCmmsJdhNwzxbzRoaT82XPMIRujdkIw4q9VFQ-UCTY

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: self
  - Value: W6UMCf8W7NdxwdJqZJY_MNTDgvIaZnCf66JcDK8cYR4