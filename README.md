# QuestGuard–SauceDemo QA Testing Project

A four-week Quality Assurance project undertaken as part
of my remote QA internship at SkillMe.

This project focuses on testing SauceDemo, a demo
e-commerce web application, covering manual testing,
defect reporting, regression testing, UI automation,
API testing and continuous integration.

## Application Under Test

- Application: [SauceDemo](https://www.saucedemo.com/)
- Application Type: E-commerce Web Application
- Core Flow: Login → Add to Cart → Checkout → Order Confirmation → Logout

## Week 1: Test Planning and Manual Execution

**Status:** In Progress

### Testing Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 Pro |
| Browser | Google Chrome |
| Browser Version | 159.0.8154.113 |
| Architecture | 64-bit |
| Testing Method | Manual Testing |
| Test Management | Microsoft Excel |

### Testing Scope

**In Scope**
- Login functionality
- Shopping cart functionality
- Checkout form validation
- Order total calculations
- Order confirmation
- Logout functionality
- Basic accessibility testing

**Out of Scope**
- Product detail pages
- Product sorting
- Mobile browser testing
- Performance testing
- Security testing
- Visual regression testing

### Test Case Distribution

| Test Category | Number of Cases |
|---|---:|
| Happy Path | 5 |
| Edge Cases | 7 |
| Negative Testing | 5 |
| Accessibility Testing | 3 |
| **Total** | **20** |

### Test Execution Summary

| Metric | Count |
|---|---|
| Total Test Cases | 20 |
| Executed | 12 |
| Passed | 11 |
| Failed | 1 |
| Blocked | 0 |
| Not Executed | 8 |
| Execution Progress | 60% |
| Pass Rate | 91.7% |
| Defects Identified | 3 |

### Test Execution Progress

| Test Category | Planned | Executed | Passed | Failed | Status |
|---|---|---|---|---|---|
| Happy Path | 5 | 5 | 5 | 0 | Completed |
| Edge Cases | 7 | 7 | 6 | 1 | Completed |
| Negative Testing | 5 | 0 | 0 | 0 | Pending |
| Accessibility | 3 | 0 | 0 | 0 | Pending |

### Defects Identified

| Bug ID | Description | Severity | Priority | Status |
|---|---|---|---|---|
| [BUG-001](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/1) | Checkout succeeds with an empty cart | Medium | High | Open |
| [BUG-002](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/2) | Incorrect product images displayed | Medium | High | Open |
| [BUG-003](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/3) | Last name overwrites first name during checkout | High | High | Open |

### Test Deliverables

- [Test Plan, Test Cases and Execution Report](./QuestGuard-SauceDemo.xlsx)
- [Happy Path Evidence](./Evidence/Happy-Path)
- [Edge Case Evidence](./Evidence/Edge-Cases)
- [Exploratory Testing Evidence](./Evidence/Exploratory-Testing)
- [Checkout Defect Evidence](./Evidence/BUG-003)

### Current Findings

All five happy path test cases passed successfully.

Six out of seven edge case test cases passed. TC-012 failed
because entering a last name overwrites the first name,
preventing the affected user from completing checkout.

Two additional defects were identified during exploratory
testing, involving empty cart checkout and incorrect
product images.

All three defects have been documented in GitHub Issues
with supporting evidence.

### Next Steps

- Execute negative test cases.
- Conduct accessibility checks.
- Review outstanding risks.
- Perform regression testing when fixes become available.


## Project Roadmap

| Week | Focus | Status |
|---|---|---|
| Week 1 | Test Planning and Manual Execution | In Progress |
| Week 2 | Bug Reporting and Regression Testing | Pending |
| Week 3 | Playwright UI Automation | Pending |
| Week 4 | API Testing, Coverage and CI | Pending |

## Planned Tools and Technologies

- Microsoft Excel
- Google Chrome
- GitHub
- GitHub Issues
- Python
- Playwright
- Pytest
- Requests
- GitHub Actions

## Author

**Abdulhafeez Abdullateef**

QA Engineer | Manual Testing | Learning Test Automation

[GitHub Profile](https://github.com/Oluwademzy)
