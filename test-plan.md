# Test Plan · saucedemo.com

## 1. Objective

Verify the main user journey of the saucedemo web shop (login, product listing, cart and checkout) and confirm that each flow behaves as a normal online store should, for every supported test account.

## 2. Scope

**In scope**
- Login: valid credentials, wrong password, empty fields, locked-out user
- Product listing: display, and all four sort options
- Cart: add, remove, badge count, contents after navigation
- Checkout: required-field validation, order completion, item total and tax

**Out of scope**
- Performance and load behaviour
- Security testing
- API testing
- Mobile native apps
- Backend and database

## 3. Environment

- Browser: Chrome on Windows
- Site: https://www.saucedemo.com
- Accounts: `standard_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user`, `locked_out_user`
- Password for all accounts: `secret_sauce`

## 4. Approach

- Scripted test cases for the main flows, written and executed in this repository
- Exploratory testing around each flow to find what the scripted cases miss
- Every suspected defect is compared against `standard_user` before it is reported, to separate a real defect from seeded demo behaviour
- Defects are documented with steps to reproduce, expected vs actual, environment, severity and priority

## 5. Entry criteria

- The site is reachable and the login page loads
- The test accounts are available
- Test cases for a flow are written before that flow is executed

## 6. Exit criteria

- All planned test cases have been executed
- No open Blocker or Critical defect
- Every defect found is documented and reproducible
- Any defect left open is listed with its severity and priority

## 7. Risks

- The site is a demo built with deliberate defects, so some odd behaviour is intentional. Comparing against `standard_user` is the only reliable way to tell the difference.
- No access to requirements, so "expected result" is judged from how a normal online store should behave.
- One browser and one operating system only, so rendering and compatibility issues will be missed.
- No backend access, so data-level defects cannot be confirmed.
