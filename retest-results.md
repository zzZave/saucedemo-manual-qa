# SauceDemo Retest Results

**Project:** SauceDemo Manual QA Testing  
**Testing Type:** Retesting  
**Environment:** Live SauceDemo application  
**Execution Date:** December 17, 2026

## 1. Retest Results

| Test ID | Related Bug | Test Scenario | Actual Result | Status |
|---|---|---|---|---|
| RT-001 | BUG-001 | Verify product images | All six products displayed the same mismatched bulldog-with-tennis-ball image. | Fail |
| RT-002 | BUG-002 | Enter First Name and Last Name | Last Name input overwrote First Name. | Fail |
| RT-003 | BUG-003 | Complete an order | Clicking Finish produced no response. | Fail |
| RT-004 | BUG-004 | Sort products by price | Changing the dropdown did not correctly sort the products. | Fail |

## 2. Retest Summary

- Total test cases: 4
- Passed: 0
- Failed: 4
- Blocked: 0

## 3. Defect Status

All four previously documented defects remain reproducible during retesting. None can be marked as fixed.

## 4. Testing Limitations

The tests were performed against the live SauceDemo application. No verified developer-fixed build was provided. These results therefore represent defect reproduction, not verification of actual fixes.

## 5. Conclusion

All four original defects remain reproducible. Further testing is required after a corrected build becomes available.