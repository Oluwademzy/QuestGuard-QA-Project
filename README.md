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

**Status:** Completed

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

| Metric | Result |
|---|---|
| Total Test Cases | 20 |
| Executed | 20 |
| Passed | 18 |
| Failed | 2 |
| Blocked | 0 |
| Not Executed | 0 |
| Execution Progress | 100% |
| Pass Rate | 90% |
| Defects Reported | 4 |

### Test Execution Progress

| Test Category | Planned | Executed | Passed | Failed | Status |
|---|---|---|---|---|---|
| Happy Path | 5 | 5 | 5 | 0 | Completed |
| Edge Cases | 7 | 7 | 6 | 1 | Completed |
| Negative Testing | 5 | 5 | 5 | 0 | Completed |
| Accessibility | 3 | 3 | 2 | 1 | Completed |
| **Total** | **20** | **20** | **18** | **2** | **Completed** |

### Defects Reported

| Bug ID | Description | Severity | Priority | Status |
|---|---|---|---|---|
| [BUG-001](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/1) | Checkout succeeds with an empty cart | Medium | High | Open |
| [BUG-002](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/2) | Incorrect product images displayed | Medium | High | Open |
| [BUG-003](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/3) | Last name overwrites first name during checkout | High | High | Open |
| [BUG-004](https://github.com/Oluwademzy/QuestGuard-QA-Project/issues/4) | No visible keyboard focus indicator on Login button | Medium | Medium | Open |

### Test Deliverables

- [Test Plan, Test Cases and Execution Report](./QuestGuard-SauceDemo.xlsx)
- [Happy Path Evidence](./Evidence/Happy-Path)
- [Edge Case Evidence](./Evidence/Edge-Cases)
- [Negative Testing Evidence](./Evidence/Negative-Testing)
- [Accessibility Testing Evidence](./Evidence/Accessibility)
- [Exploratory Testing Evidence](./Evidence/Exploratory-Testing)
- [Checkout Defect Evidence](./Evidence/BUG-003)

### Key Findings

- All five happy path test cases passed.
- All five negative test cases passed.
- Six out of seven edge case tests passed.
- Two out of three accessibility tests passed.
- TC-012 failed because entering a last name overwrites the first name for problem_user, preventing checkout.
- TC-019 failed because no visible keyboard focus indicator was observed on the Login button. Further verification of focus behaviour is required.
- Exploratory testing identified two additional defects involving empty cart checkout and incorrect product images.

### Risk Assessment

Checkout remains the highest-risk area due to empty cart order confirmation and customer information input defects.

Incorrect product images may mislead shoppers and affect purchasing decisions.

Keyboard focus visibility requires further investigation to assess its impact on keyboard-only users.

### Recommendations

- Prevent checkout when the shopping cart is empty.
- Ensure product images correspond to their respective products.
- Ensure checkout input fields operate independently.
- Verify keyboard focus visibility across interactive elements.
- Retest reported defects following resolution.
- Perform regression testing on affected functionality.

### Week 1 Conclusion

All 20 planned manual test cases were executed, achieving a 90% pass rate and 100% execution progress.

Four defects were reported through planned and exploratory testing. The findings provide a baseline for defect tracking, retesting and regression testing in Week 2.


## Project Roadmap

| Week | Focus | Status |
|---|---|---|
| Week 1 | Test Planning and Manual Execution | completed |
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

## Internship

This project was built during the remote [QA internship](https://www.skill-me-intern.in/internships/software-testing-qa?utm_source=github&utm_medium=readme&utm_campaign=project_readme) at [SkillMe](https://www.skill-me-intern.in/?utm_source=github&utm_medium=readme). Each weekly milestone was reviewed and approved by the SkillMe team.

[![SkillMe QA internship](https://img.shields.io/static/v1?label=SkillMe&message=QA%20internship&color=4f46e5)](https://www.skill-me-intern.in/portfolio.html?student_id=5187)

Verified Proof of Work: https://www.skill-me-intern.in/portfolio.html?student_id=5187

## Author

**Abdulhafeez Abdullateef**

QA Engineer | Manual Testing | Learning Test Automation

[GitHub Profile](https://github.com/Oluwademzy)


