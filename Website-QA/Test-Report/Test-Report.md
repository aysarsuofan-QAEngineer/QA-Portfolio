[Test-Report.md](https://github.com/user-attachments/files/35802555/Test-Report.md)
# Test Report

## 1. Project Information

- **Application:** SauceDemo
- **Application URL:** https://www.saucedemo.com/
- **Tested Module:** Login
- **Testing Type:** Functional, Negative, UI, Usability, and Validation Testing
- **Execution Date:** Sample Data
- **Report Status:** Illustrative portfolio sample — not verified against the live application

## 2. Test Scope

The testing scope covered the Login module, including:

- Valid and invalid login credentials
- Empty input validation
- Locked-out user behavior
- Username and password field validation
- Password masking
- Login page UI elements
- Error message handling
- Browser navigation
- Session management and access control

## 3. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 35 |
| Passed | 30 |
| Failed | 5 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 85.71% |
| Fail Rate | 14.29% |

## 4. Test Results

**Overall Status: Sample Execution Completed – Issues for Investigation**

The illustrative execution data records 30 passed test cases and 5 failed test cases.

The five sample failures are:

| Test Case | Bug Report | Scenario |
|---|---|---|
| TC-012 | BUG-001 | Username containing only whitespace |
| TC-023 | BUG-002 | Leading/trailing spaces in username |
| TC-033 | BUG-003 | Browser back navigation after login |
| TC-034 | BUG-004 | Direct access to Products page without authentication |
| TC-035 | BUG-005 | Previously viewed content after logout |

## 5. Defect Summary

| Category | Count |
|---|---:|
| Sample Failed Test Cases | 5 |
| Confirmed Defects | 0 |
| Defects Requiring Verification | 5 |
| Confirmed Critical | 0 |
| Confirmed Medium | 0 |
| Confirmed Low | 0 |

The five reports are illustrative examples only. Severity and priority have not been confirmed because the reported behavior has not been reproduced and supported with evidence.

## 6. Risks and Limitations

- Results are sample data created for portfolio demonstration.
- Actual application behavior has not been verified for all 35 scenarios.
- The five potential issues require reproduction and investigation.
- No screenshots, recordings, or execution evidence have been attached.
- Testing scope is limited to the Login module.
- Browser cache behavior must be distinguished from server-side authorization when investigating TC-034 and TC-035.

## 7. Conclusion

Based on the illustrative sample data, the Login test suite has an 85.71% pass rate, with five scenarios marked for further investigation.

These figures demonstrate how test execution results and defect reports can be documented. They are not verified findings about the live SauceDemo application.

**Note:** Do not present these results as actual testing outcomes until the test cases have been executed and the findings have been reproduced.
