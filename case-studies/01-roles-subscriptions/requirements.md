# Case 01 — Requirements & analysis

[Portfolio](../../README.md) · [Test plan](test-plan.md) · [Test cases](test-cases.md)

**Product:** Subscription Workspace (fictional B2B web application)  
**Status:** practice specification v0.1; AI-assisted draft for review. No application has been deployed or tested.

## Product context

Teams share records in separate workspaces. A user has a role within a workspace; each workspace has its own subscription. The UI displays a promotional banner and offers CSV export depending on the effective plan.

The exercise focuses on the interaction between **role permissions**, **subscription entitlements**, **workspace boundaries**, and **state changes**.

## Requirements / explicit exercise assumptions

These are proposed rules for this exercise, not descriptions of an employer's product. They must be agreed or adapted before executing tests against an implementation.

| ID | Rule |
| --- | --- |
| R01 | Workspace APIs require an authenticated session. Missing, invalid, or expired credentials receive 401 with no workspace data. |
| R02 | Members can read records in their workspace. Managers can read, create, and update them. Members cannot create or update records and cannot promote themselves. A subscription never grants a management role. |
| R03 | A user cannot access another workspace without membership. For an authenticated outsider, workspace-scoped reads and writes return 404 without revealing records or workspace details. A Member attempting a Manager-only operation in their own workspace receives 403 and makes no change. |
| R04 | Effective Free: banner ID upgrade-plus; Effective Plus: banner ID upgrade-pro; Effective Pro: no banner. CSV export is available only for Effective Pro, to both Member and Manager. The API enforces the same rules as the UI. |
| R05 | Active and cancelled Plus/Pro subscriptions retain paid access while now < ends_at. At now >= ends_at, or when status is expired or past_due, the effective plan is Free. Cancellation means renewal is cancelled; access continues until ends_at. All comparisons use server-side UTC. |
| R06 | After a successful Manager update, the next fresh record read by a Member in the same workspace returns the saved values. A denied or failed write leaves the stored record unchanged. |
| R07 | The next API request after a persisted role or plan change uses current server permissions and entitlements, even in an existing session. After refresh, the UI matches current state. A stale visible control cannot grant access. |
| R08 | If entitlements cannot be loaded, the UI shows a retryable error, enables no paid feature based on an unverified value, and does not replace the unknown state with a misleading Free promotion. After a successful retry it shows the correct state. |
| R09 | Record titles are trimmed before validation and must contain 1–120 Unicode code points after trimming. Blank, whitespace-only, missing, null, or overlong titles receive a validation error (proposed API status 422), with no stored change. |

## Role decision table

Role and plan are independent dimensions. Both rules must allow an operation when it depends on both dimensions.

| Operation | Member | Manager | Unauthenticated / outsider |
| --- | --- | --- | --- |
| Read own workspace records | Allow | Allow | Deny |
| Create/update own workspace record | Deny | Allow | Deny |
| Self-promote to Manager | Deny | Not part of this feature | Deny |
| Export own workspace records | Pro only | Pro only | Deny |
| Read/change another workspace | Deny without membership | Deny without membership | Deny |

## Plan decision table

| Stored plan | Status | Time condition | Effective plan | Banner ID | CSV export |
| --- | --- | --- | --- | --- | --- |
| Free | — | — | Free | upgrade-plus | Deny |
| Plus | active / cancelled | now < ends_at | Plus | upgrade-pro | Deny |
| Pro | active / cancelled | now < ends_at | Pro | none | Allow |
| Plus / Pro | active / cancelled | now >= ends_at | Free | upgrade-plus | Deny |
| Plus / Pro | expired / past_due | any | Free | upgrade-plus | Deny |

### State transitions worth testing

- Free → active Plus → active Pro: banner and export change; role stays the same.
- Active Pro → cancelled Pro before expiry: Pro access remains.
- Cancelled Pro → expiry boundary: export becomes unavailable and the Free banner appears.
- Manager → Member while signed in: subsequent writes are denied; reads remain available.
- Entitlements loading → error → successful retry: UI never assumes a paid entitlement.

## Proposed API surface

This is a contract sketch for discussion, **not a live API**. The exact schema must be finalized with an implementation before a runnable Postman collection is added.

| Method and path | Purpose / expected rule |
| --- | --- |
| GET /v1/workspaces/{workspace_id}/records | Read records; authenticated workspace members only |
| POST /v1/workspaces/{workspace_id}/records | Create a record; Manager only; title validation |
| PATCH /v1/workspaces/{workspace_id}/records/{record_id} | Update a record; Manager only; title validation |
| GET /v1/workspaces/{workspace_id}/entitlements | Read effective plan and export availability for the current workspace |
| GET /v1/workspaces/{workspace_id}/banner | 200 with bannerId upgrade-plus, upgrade-pro, or null according to the plan |
| GET /v1/workspaces/{workspace_id}/exports/records | Pro members only; denied when role/workspace/subscription rules fail |

Test setup changes to roles, subscriptions, and time require an approved fixture mechanism; they are not ordinary Member capabilities.

## Synthetic fixtures

| Fixture | Workspace / role | Purpose |
| --- | --- | --- |
| alpha-member@example.test | Alpha / Member | Read and denied-write checks |
| alpha-manager@example.test | Alpha / Manager | Valid record updates and role transitions |
| beta-member@example.test | Beta / Member | Independent-workspace control |
| beta-manager@example.test | Beta / Manager | Prepare and verify Beta data |
| Alpha record A-001 | title: Original Alpha title | Check saved data and unchanged data after denied writes |
| Beta record B-001 | title: Original Beta title | Isolation control |

Before each case, reset Alpha to the required plan/status and restore the baseline role/data. Beta stays Pro and has distinct records. Sessions for Alpha Member and Alpha Manager must be independent.

For expiry checks, use a controlled server clock and **T = 2030-01-15T12:00:00Z**. Test T−1 second, T, and T+1 second. Do not change the clock on a shared environment.

## Questions to resolve before execution

| Question | Why it matters | Draft assumption / next action |
| --- | --- | --- |
| Is past_due immediately downgraded, or is there a grace period? | Changes the state table and release-critical expectations | Immediate Free in this exercise; confirm with Product |
| Is a cancelled subscription accessible until its paid end date? | Prevents accidental loss of already-paid access | Yes; confirm cancellation semantics |
| How quickly must state changes reach all service instances? | Determines whether propagation delay is a defect | Next request is authoritative here; confirm architecture/consistency guarantees |
| What is the response for an outsider: 403 or 404? | Affects contract assertions and information exposure | 404 here; agree and document consistently |
| What is the export format and data scope? | Needed to validate complete and correctly scoped output | Own workspace only; encoding, columns, ordering, and limits are not specified yet |
| What are the session revocation and logout guarantees? | Needed for deeper session lifecycle testing | Not defined; finalize before extending R01 |
| What browser/device versions are supported? | Determines representative UI coverage | Confirm support matrix; do not claim cross-browser completion |

## Test-design rationale

- **Decision tables:** role × plan × membership prevents treating Pro as an authorization role.
- **Equivalence classes:** active/cancelled/expired/past_due states; valid/blank/missing/overlong titles; authenticated/unauthenticated/outsider sessions.
- **Boundary values:** the subscription end instant and title lengths 0, 1, 120, and 121 after trimming.
- **State transitions:** upgrades, cancellation, expiry, demotion, and recovery after an entitlement-loading error.
- **Risk-based selection:** protect data and paid-feature rules first, then verify banner presentation and UI behavior.
