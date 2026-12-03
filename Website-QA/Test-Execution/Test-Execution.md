[Test-Execution.md](https://github.com/user-attachments/files/35802531/Test-Execution.md)
# Test Execution Report

## Application Information

- **Application:** SauceDemo
- **Application URL:** https://www.saucedemo.com/
- **Module:** Login
- **Test Type:** Functional, Negative, UI, Usability, and Validation Testing
- **Execution Date:** Sample Data
- **Execution Status:** Illustrative sample only — not verified against the live application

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

**Overall Result:** Sample Execution Completed – Issues for Investigation

## Test Execution Details

| Test Case ID | Test Scenario | Actual Result (Sample) | Status |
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
| TC-012 | Login with username containing only spaces | Sample result indicates the input was not handled as expected | Fail |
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
| TC-023 | Leading and trailing spaces in username | Sample result indicates inconsistent handling | Fail |
| TC-024 | Login page elements displayed | All required elements visible | Pass |
| TC-025 | Username field placeholder | Expected placeholder displayed | Pass |
| TC-026 | Password field placeholder | Expected placeholder displayed | Pass |
| TC-027 | Login button enabled | Button enabled and clickable | Pass |
| TC-028 | Login error message visibility | Error clearly visible | Pass |
| TC-029 | Login error message can be closed | Error message disappears | Pass |
| TC-030 | Login page layout on browser resize | Elements remain visible and usable | Pass |
| TC-031 | Navigation after successful login | Redirected to Products page | Pass |
| TC-032 | Login page reload behavior | Page reloads correctly | Pass |
| TC-033 | Browser back navigation after login | Sample result indicates an inconsistent previous-page state | Fail |
| TC-034 | Direct access to Products page without login | Sample result indicates protected content may be accessible | Fail |
| TC-035 | Access Products page after logging out | Sample result indicates previously viewed content may remain accessible | Fail |

## Failed Test Cases Summary

| Test Case ID | Issue Description | Severity |
|---|---|---|
| TC-012 | Username containing only whitespace may not be rejected correctly | To Be Confirmed |
| TC-023 | Leading/trailing whitespace handling may be inconsistent | To Be Confirmed |
| TC-033 | Browser back navigation may show an inconsistent page state | To Be Confirmed |
| TC-034 | Direct navigation may expose the Products page without an authenticated session | To Be Confirmed |
| TC-035 | Previously viewed content may remain visible after logout through browser navigation/cache | To Be Confirmed |

## Defect References

The five sample failures are documented as illustrative reports in the [Bug Reports](../Bug-Reports/README.md) section:

- BUG-001 — TC-012: Username containing only whitespace
- BUG-002 — TC-023: Leading/trailing spaces in username
- BUG-003 — TC-033: Browser back navigation after login
- BUG-004 — TC-034: Direct access to Products page without authentication
- BUG-005 — TC-035: Previously viewed content after logout

## Important Notes

- All execution results in this file are sample data for portfolio demonstration.
- No claim is made that these behaviors have been reproduced in the live application.
- The actual result, severity, and priority of each potential defect must be confirmed through execution and evidence collection.
- For TC-034 and TC-035, distinguish server-side authorization failure from browser cache/back-forward behavior before classifying the issue as a security defect.
- Do not present these sample results as verified project or production findings.
