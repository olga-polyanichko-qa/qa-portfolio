# QA Portfolio — Olga Polyanichko

**Manual testing · Web & Mobile · REST API · Risk-based test design**

This portfolio shows how I turn product requirements into focused, reproducible checks. My professional background includes Yandex Routing, ConnectWise Replibit, and mobile dating products. [More about my experience](https://github.com/olga-polyanichko-qa).

## Start here

### Case study 01 — Roles, subscriptions & feature access

A fictional B2B workspace product with Member/Manager roles and Free/Plus/Pro subscriptions. The exercise separates role permissions from paid features and covers UI/API consistency, subscription expiry, and workspace isolation.

| Artifact | What to look for |
| --- | --- |
| [Requirements & analysis](case-studies/01-roles-subscriptions/requirements.md) | Role/plan decision tables, explicit assumptions, test data, and questions for product/development |
| [Test plan & risks](case-studies/01-roles-subscriptions/test-plan.md) | Scope, risk priorities, test approach, release criteria, and evidence requirements |
| [Test cases](case-studies/01-roles-subscriptions/test-cases.md) | Positive, negative, boundary, state-transition, and integration scenarios with requirement traceability |

**Status:** initial test-design draft; all cases are **Not run**. This is a fictional practice specification, not a deployed application or a claim of completed product testing. Review and hands-on execution are the next steps.

## How to read the work

1. Read the requirements and decision tables to understand the expected behavior.
2. Check how risks affect the testing order and release criteria.
3. Follow the requirement IDs into the test cases and expected results.
4. Distinguish expected behavior from observed results: actual results require a named environment, build, and evidence.

## Next additions

- Review and refine the first case study through a walkthrough.
- Add an executed case against an available training application, with an environment record and test report.
- Add a Postman collection with setup/run instructions and sanitized results.
- Add SQL data-validation examples with sample data and expected query output.
- Develop small Python automation exercises as a learning project.

## Working principles

- Test the business rules behind the interface, including how state changes affect other users and sessions.
- Make assumptions and unresolved questions visible before testing.
- Prioritize by user impact and technical risk.
- Keep scenarios reproducible and connect findings to evidence.

Practice materials use synthetic data and contain no internal employer documentation. Initial documentation was prepared with AI assistance and is a draft for review and practical validation. Automation exercises will be labeled as learning work.
