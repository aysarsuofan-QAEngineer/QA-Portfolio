# Test Execution Report

## Application Information

- **Application:** SauceDemo
- **Application URL:** https://www.saucedemo.com/
- **Module:** Login
- **Test Type:** Functional, Negative, UI, Usability, and Validation Testing
- **Execution Date:** Sample Data

## Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 35 |
| Passed | 30 |
| Failed | 5 |
| Blocked | 0 |
| Not Executed | 0 |

**Pass Rate:** 85.71%

**Fail Rate:** 14.29%

**Overall Result:** Completed – Issues Found

## Test Execution Details

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-001 | Login with valid credentials | Redirected to Products page | Pass |
| TC-002 | Login with valid credentials using Enter key | Login successful | Pass |
| TC-003 | Login after refreshing login page | Login successful | Pass |
| TC-004 | Login with different supported user accounts | Login successful | Pass |
| TC-005 | Login with invalid password | Error message displayed | Pass |
| TC-006 | Login with invalid username | Error message displayed | Pass |
| TC-007 | Login with invalid username and password | Error message displayed | Pass |
| TC-008 | Login with locked-out user | Locked-out error displayed | Pass |
| TC-009 | Login with empty username and password | Validation error displayed | Pass |
| TC-010 | Login with empty username | Username validation error displayed | Pass |
| TC-011 | Login with empty password | Password validation error displayed | Pass |
| TC-012 | Login with username containing only spaces | Login rejected | Pass |
| TC-013 | Login with password containing only spaces | Login rejected | Pass |
| TC-014 | Login with username containing special characters | Login rejected | Pass |
| TC-015 | Login with password containing special characters | Login rejected | Pass |
| TC-016 | Username field accepts text input | Text entered correctly | Pass |
| TC-017 | Password field accepts text input | Text entered correctly | Pass |
| TC-018 | Password masking | Password characters masked | Pass |
| TC-019 | Username field accepts long input | Field handles long input | Pass |
| TC-020 | Password field accepts long input | Field handles long input | Pass |
| TC-021 | Username retained after failed login | Username remains populated | Pass |
| TC-022 | Password behavior after failed login | Password field behavior as expected | Pass |
| TC-023 | Leading and trailing spaces in username | Input handled consistently | Fail |
| TC-024 | Login page elements displayed | All required elements visible | Pass |
| TC-025 | Username field placeholder | Expected placeholder displayed | Pass |
| TC-026 | Password field placeholder | Expected placeholder displayed | Pass |
| TC-027 | Login button enabled | Button enabled and clickable | Pass |
| TC-028 | Login error message visibility | Error clearly visible | Pass |
| TC-029 | Login error message can be closed | Error message disappears | Pass |
| TC-030 | Login page layout on browser resize | Elements remain visible and usable | Pass |
| TC-031 | Navigation after successful login | Redirected to Products page | Pass |
| TC-032 | Login page reload behavior | Page reloads correctly | Pass |
| TC-033 | Browser back navigation after login | Previous page displays an inconsistent state | Fail |
| TC-034 | Direct access to Products page without login | Protected page accessible without authentication | Fail |
| TC-035 | Access Products page after logging out | Previous session remains accessible | Fail |

## Failed Test Cases Summary

| Test Case ID | Issue Description | Severity |
|---|---|---|
| TC-023 | Leading and trailing spaces are not handled as expected | Medium |
| TC-033 | Browser back navigation causes an inconsistent application state | Medium |
| TC-034 | Products page can be accessed without authentication | Critical |
| TC-035 | Protected content remains accessible after logout | Critical |
| TC-012 | Username containing only spaces is accepted or handled incorrectly | Medium |

## Defects

Five failed test
