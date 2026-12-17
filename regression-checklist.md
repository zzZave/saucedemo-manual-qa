# SauceDemo Regression Testing Checklist

**Project:** SauceDemo Manual QA Testing  
**Testing Type:** Regression Testing  
**Application:** SauceDemo  
**Environment:** Live SauceDemo Application  
**Browser:** Mozilla Firefox  
**Test Account:** standard_user  
**Execution Date:** December 17, 2026

## Test Checklist

| Test ID | Feature | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| REG-001 | Login | Log in using standard_user | User reaches the Products page. | Successfully logged in and reached the Products page. | Passed |
| REG-002 | Product Listing | View product inventory | Six products are displayed. | All six products were displayed. | Passed |
| REG-003 | Product Sorting | Sort products by Name (A to Z) | Products appear alphabetically. | Products were displayed in the correct alphabetical order. | Passed |
| REG-004 | Shopping Cart | Add a product to cart | Cart badge displays 1. | Cart badge displayed 1 after adding Sauce Labs Backpack. | Passed |
| REG-005 | Shopping Cart | Remove the product | Cart badge updates and item is removed. | Cart badge disappeared after removing the product. | Passed |
| REG-006 | Checkout | Complete checkout with standard_user | Order confirmation appears. | Checkout completed and the order confirmation message appeared. | Passed |
| REG-007 | Navigation | Log out using the side menu | User returns to login page. | Successfully returned to the login page. | Passed |

## Execution Summary

- Total Test Cases: 7
- Executed: 7
- Passed: 7
- Failed: 0
- Blocked: 0
- Not Run: 0
- Pass Rate: 100%

## Test Environment

- Application: SauceDemo
- Browser: Mozilla Firefox
- Testing Type: Manual Regression Testing
- Test Account: standard_user
- Testing Method: Manual execution and observation

## Conclusion

All seven regression test cases passed successfully. The tested core functionalities, including login, product listing, product sorting, shopping cart operations, checkout, and logout, worked as expected during this test cycle.

The regression checklist confirms that these standard user workflows functioned correctly during testing.

**Limitation:** This testing was performed on the live SauceDemo application. No verified developer-fixed build was provided. Therefore, this test cycle does not confirm that the four previously documented defects have been fixed.

## Related Project Documentation

- `README.md`
- `test-plan.md`
- `test-cases.xlsx`
- `bug-reports.md`
- `retest-plan.md`
- `retest-results.md`
- `regression-checklist.md`