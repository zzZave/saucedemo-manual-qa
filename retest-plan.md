# SauceDemo Regression Testing and Retest Plan

## 1. Objective
Verify whether the four previously documented defects have been resolved in a simulated fixed build and check whether related application features continue to work as expected.

## 2. Scope
The retest will cover:
- Product image display
- Checkout form input
- Order completion
- Product sorting
- Related product, cart, and checkout functionality

## 3. Defects for Retesting

| Bug ID | Defect | Expected Result |
|---|---|---|
| BUG-001 | Incorrect product images | Each product displays its corresponding image. |
| BUG-002 | Last Name overwrites First Name | Both fields accept and retain separate values. |
| BUG-003 | Finish button does not work | Clicking Finish displays order confirmation. |
| BUG-004 | Incorrect product sorting | Products are sorted from lowest to highest price. |

## 4. Test Approach
- Perform targeted retesting of all four reported defects.
- Perform regression testing on related functionality.
- Record actual results and test status.
- Use a simulated fixed-build scenario for practice.

## 5. Test Environment
- Application: SauceDemo
- Browser: Mozilla Firefox
- Testing Type: Manual Testing
- Test Data: SauceDemo test accounts

## 6. Limitations
This is a personal QA practice exercise. The fixed-build scenario is simulated and does not represent verified fixes released by the actual application developers.