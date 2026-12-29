# Case 01 — Test plan & risk register

[Portfolio](../../README.md) · [Requirements](requirements.md) · [Test cases](test-cases.md)

**Status:** draft v0.1 · Test execution has not started.  
**Purpose:** show a practical testing strategy for the fictional Subscription Workspace feature. Release criteria below are proposed criteria, not a release-readiness statement.

## Objective

Verify that the UI and backend consistently apply role, workspace, and subscription rules; protect workspace data; and preserve correct access when subscription or role state changes.

## Scope

**In scope:** record reads and updates, Member/Manager permissions, workspace isolation, promotional banners, Pro export access, subscription expiry/cancellation, state changes in existing sessions, title validation, and recovery after an entitlements-loading error.

**Out of scope for this draft:** charging cards, PSP/webhook integration, refunds, billing reconciliation, full registration/password-reset/logout flows, complete CSV formatting, native mobile apps, formal accessibility conformance, load testing, penetration testing, and writing an automation framework. These need their own requirements and environments.

## Risk register

Impact and likelihood are qualitative estimates for planning. **P0** means run before lower-priority coverage; **P1** means important regression coverage; **P2** means presentation/support-matrix coverage. These priorities are not bug severities.

| Risk | Failure and user impact | Impact / likelihood | Priority | Coverage |
| --- | --- | --- | --- | --- |
| K01 | A Member gains management access or can modify data | High / Medium | P0 | TC03, TC04, TC19 |
| K02 | Data or export from another workspace is exposed or changed | High / Medium | P0 | TC05, TC06, TC12, TC26 |
| K03 | A request succeeds without a valid authenticated session | High / Medium | P0 | TC07, TC08 |
| K04 | Paid features remain after expiry/downgrade, or disappear before paid access ends | High / High | P0 | TC12–TC18 |
| K05 | UI/session/cache state disagrees with backend after a role or plan change | High / High | P0 | TC14, TC18, TC19, TC26 |
| K06 | Failed/denied writes corrupt data, or successful changes are invisible to Members | High / Medium | P0 | TC02, TC03, TC06, TC25 |
| K07 | Invalid titles are stored or valid boundary input is rejected | Medium / Medium | P1 | TC21–TC23 |
| K08 | A banner misrepresents the current plan or errors hide the true access state | Medium / Medium | P1 | TC09–TC11, TC20, TC24 |

## Approach and order

1. **Review requirements:** resolve the open questions, especially grace periods, consistency guarantees, error contracts, and export scope. Update expected results before executing against a different agreed rule.
2. **Prepare fixtures:** create two workspaces, separate user sessions, distinct records, controllable subscription state, and approved error/time controls.
3. **Build acceptance smoke:** TC01, TC02, TC03, TC05, TC07, TC11, TC12, TC13. Run the defined data variants; do not count a parameterized case as complete if only one variant was run.
4. **Run state and boundary coverage:** expiry at T−1s/T/T+1s, cancellation, upgrades/downgrades, role changes, and existing-session requests.
5. **Run remaining functional/integration coverage:** validation, failed writes, entitlement-loading errors, banner states, and workspace switching.
6. **Explore:** use time-boxed charters below; record the actual time box, paths explored, findings, and remaining gaps.
7. **Retest and regress:** reproduce each fix on a named build; rerun the affected scenarios and the acceptance smoke.

## Test layers and oracles

| Layer | Check | Oracle / evidence |
| --- | --- | --- |
| API | Authorization, response status/body, scope and side effects | Agreed contract, role/plan decision tables, sanitized request/response and correlation ID |
| Web UI | Available controls, banner, error/retry behavior, refresh after state change | Requirements, approved design, screenshot/video, DevTools Network |
| Integration/data | Saved update appears in another session; denied/failed write has no effect | Fresh API reads; approved read-only database query if access/schema are available |
| State transitions | Existing sessions use current server state | Persisted fixture state, controlled server clock, before/after requests |

A 200 response alone is not a pass. Check returned records, workspace IDs, effective plan, expected side effects, and evidence that denied writes did not change data.

## Environment and entry criteria

Execution is **blocked until** the following are available:

- A named training implementation, base URL, build/commit, and final API schema.
- Agreement on R01–R09 and the currently open contract/behavior questions.
- Fixture accounts for Alpha/Beta and separate browser profiles or isolated sessions.
- Known record IDs, baseline content, plan/status reset mechanism, and expected end timestamps.
- A dedicated environment with approved clock/error controls for expiry and recovery cases.
- A supported-browser/device matrix and a place to retain sanitized evidence.

Record browser version, OS, timezone, server time, API/client build, and fixture revision in the test run. Planned tools are Chrome DevTools, Postman, and database/log access where available; no use of these tools on this exercise is claimed yet.

## Exploratory charters

| Charter | Suggested time box | Focus |
| --- | --- | --- |
| Role changes during work | 20 minutes | Open edit form as Manager, change role, submit stale form, compare UI/API/data |
| Subscription changes across tabs | 20 minutes | Keep a Pro tab open through downgrade or expiry; retry export and refresh banner |
| Workspace changes and cached state | 20 minutes | Switch Alpha/Beta; use browser back/forward and reload; check data and entitlements do not cross workspaces |
| Recovery from transient failures | 20 minutes | Fail then restore entitlements/record writes; check messages, retry behavior, and stored data |

## Proposed exit / release criteria

- All agreed P0 cases and all their applicable variants executed; no untriaged P0 failures.
- No unresolved defect permitting unauthorized access, cross-workspace data exposure/change, or data corruption.
- Expiry/cancellation/downgrade and role-change rules validated with existing sessions.
- Impacted fixes retested on the candidate build; acceptance smoke passes.
- P1/P2 gaps and defects documented with impact, workaround, and a named release decision owner.
- Test report includes actual scope, executed variants, results, evidence, limitations, and recommendation.

A case marked Blocked or Not run does not count as passed. QA provides evidence and risk assessment; the designated release owner makes the final release decision.

## Test-run record

For each executed variant, record: run ID, case ID, parameters, build, environment, fixture state, steps actually performed, expected result, actual result, status, evidence link, defect ID, and execution time.

Use **Passed / Failed / Blocked / Not run**. Add a bug report only after observing reproducible behavior; include steps, expected/actual results, environment, impact, sanitized artifacts, and the relevant requirement. This repository currently contains no observed defects or pass-rate claims.
