# Test Plan: SauceDemo

**Tester:** Joshua Dave Danganan
**Date:** December 2026

## 1. Objective
Check that the main shopping features of SauceDemo work as expected.

## 2. Scope
**In scope:** Login, Products, Cart, Checkout, Menu and Logout.
**Out of scope:** Performance testing, security testing, mobile devices.

## 3. Test Types
- Functional testing
- Negative testing (invalid inputs and empty fields)
- Basic UI checks
- Retesting of failed cases

## 4. Test Environment
- Site: https://www.saucedemo.com
- Browser: Google Chrome (latest)
- OS: Windows 11

## 5. Test Data
- Users: standard_user, locked_out_user, problem_user, error_user
- Password: the shared password shown on the login page
- Checkout details: Josh / Tester / 1000

## 6. Tools
- Google Sheets or Excel for test cases
- Chrome DevTools to check console errors
- GitHub for documentation

## 7. Entry and Exit Criteria
- **Entry:** The site loads and the test cases are written.
- **Exit:** All test cases are run, results are recorded, and bugs are logged.

## 8. Deliverables
- Test plan (this file)
- Test cases with results (test-cases.xlsx)
- Bug reports (bug-reports.md)

## 9. Risks
- SauceDemo is a public demo site and may change.
- Some users (problem_user, error_user) have bugs built in on purpose.
