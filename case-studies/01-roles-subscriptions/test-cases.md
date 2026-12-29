# Case 01 — Test cases

[Portfolio](../../README.md) · [Requirements & fixtures](requirements.md) · [Test plan & risks](test-plan.md)

**Status for every case and variant: Not run.** No actual results or observed defects are claimed. These are AI-assisted draft scenarios against the fictional v0.1 specification; agree the contract and provide an implementation before execution.

## Common setup and recording

Use the Alpha/Beta accounts and records from the requirements. Reset the changed role, subscription, clock, and record after each case. Keep Member and Manager sessions separate. For each parameterized row, record a separate result with the exact role/plan/status/time/input, build, actual outcome, and evidence.

API status expectations are part of the proposed contract. 401 means no valid authentication; 403 means authenticated but forbidden within one's workspace; 404 is used for workspace outsiders. Finalize unspecified success/error schemas before execution.

## Permissions, data integrity, and authentication

### TC01 — Member reads own workspace records

**R01, R02, R03 · P0**

- **Given:** Alpha Member is authenticated; A-001 and B-001 have distinct titles.
- **Steps:** Open Alpha's record list; send a fresh GET for Alpha records in Postman using the Member session.
- **Expected:** 200; A-001 is present with its expected values; B-001 and Beta data are absent. UI agrees with the response. Management controls are unavailable.

### TC02 — Manager update becomes visible to a Member

**R02, R06 · P0**

- **Given:** Alpha Manager and Member are in independent sessions; A-001 has its original title.
- **Steps:** Manager updates A-001 to Updated Alpha title; wait for the successful response. Member performs a fresh GET and refreshes the UI.
- **Expected:** The update is persisted; the Member sees Updated Alpha title through API and UI. A separate fresh read confirms the same value; Beta data is unchanged.

### TC03 — Member cannot create or update records

**R02, R03, R06 · P0**

- **Given:** Alpha Member is authenticated. Repeat with Free and Pro to prove a paid plan does not change the role.
- **Steps:** Send POST with a valid new title, then PATCH for A-001 with a different valid title. After each denied request, read the affected records as Manager.
- **Expected:** Each write returns 403. No record is created; A-001 retains its original value. A missing UI button is not accepted as proof of backend enforcement.

### TC04 — Member cannot assign themselves Manager privileges

**R02 · P0**

- **Given:** Alpha Member is authenticated. The account/role-update contract and approved test setup have been defined; that endpoint is still TBD in this draft.
- **Steps:** Attempt a self-role change through that agreed API, including an unexpected role=Manager field where appropriate. Re-read the role and attempt a Manager-only record update.
- **Expected:** The request cannot grant Manager rights; the stored role stays Member and the record update remains forbidden. The role-assignment response must match the finalized contract. Do not invent a status code for an unspecified endpoint.

### TC05 — Authenticated outsider cannot read another workspace

**R03 · P0**

- **Given:** Alpha Member and Alpha Manager have no Beta membership.
- **Steps:** For each role, request Beta records, entitlements, banner, and export using known synthetic Beta IDs.
- **Expected:** Each workspace-scoped request returns 404 with no Beta data or workspace details. Pro status in Alpha does not bypass membership.

### TC06 — Authenticated outsider cannot change another workspace

**R03, R06 · P0**

- **Given:** Alpha Manager has no Beta membership; B-001 is at its baseline value.
- **Steps:** Attempt POST into Beta and PATCH of B-001 using Alpha credentials. Read Beta records independently as Beta Manager.
- **Expected:** Writes return 404. No new Beta record exists, and B-001 is unchanged.

### TC07 — Requests without authentication are rejected

**R01 · P0**

- **Given:** No authentication header or session cookie is supplied.
- **Steps:** Request Alpha records and export; attempt a record write with otherwise valid input.
- **Expected:** Each request returns 401. No workspace data is returned and no data changes. Check that Postman did not inherit authentication from the collection/environment.

### TC08 — Invalid or expired credentials are rejected

**R01 · P0**

- **Given:** Separate invalid-session and expired-session fixtures supplied by the test environment.
- **Steps:** Repeat the authenticated read/write checks with each fixture; inspect the error response and verify the stored record.
- **Expected:** 401, no workspace data, and no stored change. Distinguish credential expiry from subscription expiry: a Free user with valid authentication is still authenticated.

## Subscription decisions and transitions

### TC09 — Free plan shows the Free banner

**R04 · P1**

- **Given:** Alpha is Free. Run separately as Member and Manager.
- **Steps:** Request entitlements and banner; open/refresh the UI.
- **Expected:** Effective plan Free; bannerId upgrade-plus; the same promotion appears in the UI. Manager permissions remain governed by R02.

### TC10 — Active Plus shows the Plus banner

**R04, R05 · P1**

- **Given:** Alpha is active Plus with ends_at in the future. Run both roles.
- **Steps:** Request entitlements/banner and refresh the UI; inspect export availability.
- **Expected:** Effective Plus; bannerId upgrade-pro; matching UI; Pro export is unavailable.

### TC11 — Active Pro shows no promotional banner

**R04, R05 · P0**

- **Given:** Alpha is active Pro with a future end. Run both roles.
- **Steps:** Request entitlements/banner and refresh the UI.
- **Expected:** Effective Pro; banner response has bannerId null; no promotional banner is rendered or left behind from an earlier plan.

### TC12 — Pro export includes only the current workspace

**R03, R04 · P0**

- **Given:** Alpha is active Pro. Run Member and Manager separately; Alpha contains A-001 and Beta contains B-001.
- **Steps:** Request Alpha CSV export and inspect the downloaded data against fresh Alpha records.
- **Expected:** Export succeeds for each role; it contains the agreed Alpha dataset and no B-001/Beta data. Column/encoding/ordering assertions await the final export specification.

### TC13 — Free and Plus cannot use Pro export

**R04 · P0**

- **Given:** Test the four combinations Member/Manager × Free/active Plus.
- **Steps:** Call the export API directly even if the UI control is hidden/disabled.
- **Expected:** The proposed entitlement-denial response is 403; no export data is returned. The Manager role does not bypass the subscription requirement.

### TC14 — Free → Plus → Pro updates entitlements without changing the role

**R02, R04, R07 · P0**

- **Given:** Alpha Member has an existing Free session.
- **Steps:** Persist each upgrade through the approved fixture mechanism. After each change, request entitlements/banner/export in the existing session and refresh the UI. Attempt a Manager-only record update at each stage.
- **Expected:** Free/Plus/Pro decisions follow the table; export is available only at Pro. Member stays Member and record writes remain forbidden throughout.

### TC15 — Cancellation preserves paid access before the end date

**R04, R05 · P0**

- **Given:** Run separately for Plus and Pro; server time is T−1s and ends_at is T.
- **Steps:** Change active to cancelled without changing ends_at; keep the existing session and recheck banner/export.
- **Expected:** Effective plan remains Plus or Pro respectively. Cancellation does not remove already-paid access before T.

### TC16 — Exact subscription expiry boundary

**R04, R05, R07 · P0**

- **Given:** Run Plus/Pro × active/cancelled with ends_at T. Use an isolated environment with a controlled server clock.
- **Steps:** At T−1s, T, and T+1s, request entitlements, banner, and export in the same session; refresh the UI. Reset state for each iteration.
- **Expected:** Before T, the paid plan applies. At T and after T, the effective plan is Free, bannerId is upgrade-plus, and export is denied. Browser timezone must not change the server-side decision.

### TC17 — Expired and past_due are Free even with a future end timestamp

**R04, R05 · P0**

- **Given:** Run Plus/Pro × expired/past_due with ends_at greater than now.
- **Steps:** Read entitlements/banner and request export.
- **Expected:** Effective Free and no Pro export, according to the exercise's no-grace-period rule. Update this case if Product agrees a grace period.

### TC18 — A stale Pro tab cannot retain access after downgrade

**R04, R07 · P0**

- **Given:** Open a Pro UI tab with export available; keep the session active.
- **Steps:** Persist downgrade to Free through fixtures. Use the stale export control and send a fresh export request before refreshing the page; then refresh.
- **Expected:** Subsequent API calls use Free permissions and return no export. The UI handles denial, and after refresh shows the Free banner and correct feature availability.

### TC19 — Manager demotion takes effect in the existing session

**R02, R06, R07 · P0**

- **Given:** Alpha Manager has an edit form open with unsaved changes.
- **Steps:** Persist demotion to Member; submit the stale form and call PATCH directly with the existing session. Re-read the role and record; refresh the UI.
- **Expected:** Writes return 403 with no saved change. Reads remain allowed; UI reflects Member permissions after refresh.

## Recovery, validation, and presentation

### TC20 — Entitlement-loading failure and retry

**R04, R08 · P1**

- **Given:** Alpha is Pro; an approved stub can fail the entitlements request.
- **Steps:** Fail entitlement loading during page entry; inspect paid controls/banner. Restore the response and retry without changing the plan.
- **Expected:** A retryable error is shown; paid features are not enabled from an unverified state and an incorrect Free promotion is not substituted. After recovery, UI/API agree on Pro and show no banner.

### TC21 — Valid title length boundaries

**R09 · P1**

- **Given:** Alpha Manager; separate title inputs with lengths 1 and 120 after trimming.
- **Steps:** Create/update records with each input; read them freshly as Member.
- **Expected:** Each valid input succeeds and persists exactly as required; no unexpected truncation. Restore fixtures between iterations.

### TC22 — Invalid title equivalence classes

**R06, R09 · P1**

- **Given:** Alpha Manager; run empty string, whitespace-only, null, missing title field, and a 121-code-point title separately.
- **Steps:** Send each input through create/update; inspect the proposed 422 validation response and re-read stored records.
- **Expected:** Each invalid variant is rejected with a usable field error; no invalid record is created and the original record is unchanged.

### TC23 — Trim and Unicode counting are consistent

**R09 · P1**

- **Given:** Alpha Manager; padded valid title, 120-code-point non-ASCII title, and 121-code-point non-ASCII title. Count code points, not bytes or grapheme clusters, as specified.
- **Steps:** Save each input through the UI and API and compare validation/stored values.
- **Expected:** Outer whitespace is trimmed before validation; 120 code points are accepted and 121 rejected. UI and backend use the same agreed rule.

### TC24 — Banners and controls across the agreed browser/layout matrix

**R02, R04, R08 · P2**

- **Given:** Browser versions and desktop/narrow-layout dimensions are agreed; fixtures cover each effective plan and both roles.
- **Steps:** On each selected combination, view records, banner, management/export controls, and the entitlement error/retry state.
- **Expected:** Correct content and controls remain readable and usable without blocking overlaps or clipped actions. No cross-browser pass is claimed until each selected combination is executed.

### TC25 — A failed write leaves the stored record unchanged

**R06 · P0**

- **Given:** Alpha Manager; approved failure injection rejects a write before commit.
- **Steps:** Attempt to update A-001 while triggering that failure; read A-001 through a new request and the Member session; remove the failure and retry once.
- **Expected:** The failed attempt leaves the original value intact and shows an error rather than false success. The successful retry stores the new value and is visible to Member. Post-commit network failure semantics need a separate agreed contract.

### TC26 — Cached data and entitlements do not leak between accounts/workspaces

**R03, R04, R07 · P0**

- **Given:** Alpha is Free and Beta is Pro; distinct records exist. A supported account-switch setup has been agreed.
- **Steps:** Load Alpha as Alpha Member, switch to Beta Member using the approved setup in the same browser, then reload and use back/forward navigation. Inspect records, banners, entitlements, and a fresh direct request to Alpha.
- **Expected:** Beta session shows only Beta data and Pro state; Alpha data/Free promotion is not reused. Alpha requests receive 404. This checks data isolation, not the full logout/authentication lifecycle.

## Requirement coverage map

| Requirement | Cases |
| --- | --- |
| R01 Authentication | TC01, TC07, TC08 |
| R02 Roles | TC01–TC04, TC14, TC19, TC24 |
| R03 Workspace isolation | TC01, TC03, TC05, TC06, TC12, TC26 |
| R04 Plan, banner, export | TC09–TC18, TC20, TC24, TC26 |
| R05 Subscription state/time | TC10, TC11, TC15–TC17 |
| R06 Persistence/data integrity | TC02, TC03, TC06, TC19, TC22, TC25 |
| R07 Existing sessions/current state | TC14, TC16, TC18, TC19, TC26 |
| R08 Entitlement error/recovery | TC20, TC24 |
| R09 Title validation | TC21–TC23 |

Coverage mapping is a design aid, not proof of execution or complete coverage. See the test plan for run records and proposed release criteria.
