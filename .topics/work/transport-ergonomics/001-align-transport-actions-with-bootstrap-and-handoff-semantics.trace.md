# Continuity Context

- Envelope Schema: [tiinex.root.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/tiinex.root.v1.schema.md)
- Parent
  - Parent Schema: [tiinex.project.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/coordination/project/tiinex.project.v1.schema.md)
  - Created At: 2026-10-03 22:13:35
  - Trace: [001-1-3-tiinex-tooling-project.trace.md](../../initiatives/001-1-3-tiinex-tooling-project.trace.md)
  - Origin:
    - [relative](../../initiatives/001-1-3-tiinex-tooling-project.trace.md)
- Current
  - Current Schema: [tiinex.task.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/core/task/tiinex.task.v1.schema.md)
  - Created At: 2026-12-08 10:01:07
  - Authors: Anchor (ChatGPT)
  - Why: Sigma requested a backlog Task before successor handoff
  - Summary: Align Transport actions with bootstrap and Handoff semantics
  - Status: ready/local

---

# Align Transport actions with bootstrap and Handoff semantics

## Objective
Correct the low-priority VS Code Transport UX discrepancy reported by Sigma on 8 December 2026. Preserve the existing carrier and Handoff semantics; make the toolbar and tree actions express those distinctions instead of creating parallel user workflows.

## Done Criteria
- Compare Build Empty Handoff Package and Build Bootstrap Replacement through their actual Core manufacture inputs, outputs, lineage and replacement semantics. Sigma expects one build action because the visible packages appear equivalent apart from names; verify that equivalence rather than presume it. Consolidate the redundant UI action wherever semantics permit; preserve any real, necessary replacement distinction through the existing qualified mechanism, not a second unexplained toolbar action.
- Both bootstrap-only package variants offer Guided Entry, not Guided Handoff. At package level, Guided Handoff is never presented; the action belongs to each qualified Handoff child/route. Package-level Guided Entry remains a distinct entry path according to the existing contract. Keep ordinary non-guidance actions such as inspect/open/remove where applicable.
- Audit VS Code package.json menu `when` clauses, contextValue construction, command handlers, route children and labels/icons together. Test actual context visibility for bootstrap-only, bootstrap replacement, pointerless Workspace carrier and routed carrier with one/multiple qualified Handoff children. No invented or inferred route, no disabled-looking action that is actually inapplicable; direct command invocation retains the existing fail-closed qualification.
- Verify no changes to carrier bytes, authority, canonical routing, existing bootstrap replacement behavior, or automatic Marketplace release policy merely to polish UI. Report any semantic difference that prevents safe unification to Sigma.

## Scope
Backlog only; no implementation or standalone release requested now. Business Tooling Project coordinates; owning implementation is the VSCode Workspace. Exact observed labels in supplied snapshot: `Build Empty Handoff Package` and `Build Bootstrap Replacement` in package.json, plus Guided Entry/Handoff menu contributions and src/operatorTrees.ts. User screenshots show two bootstrap packages and mispositioned action. Tooltip/icon clarity is secondary to semantic action placement. Preserve normal full handoff convention.

## Dependencies
Existing Tooling Project parent, qualified bootstrap-only and route-carrier contracts, VSCode Transport tree/command and menu behavior. Prior Marketplace automation and performance changes are unrelated and must be preserved. Confirm actual installed Marketplace behavior separately when this Task is selected for implementation. No publication or remote mutation authorized by this record.

---

# Continuity Integrity

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: [001-1-3-tiinex-tooling-project.trace.md](../../initiatives/001-1-3-tiinex-tooling-project.trace.md)
  - Value: YlMb1HXKR832_oAFuyIni3y_5gPLlNkz5kZKNhX02XA

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: self
  - Value: LR2vOd-V_2Xl4OW4-VyOotJv8ANhk5dK-B7RzHnfRyc