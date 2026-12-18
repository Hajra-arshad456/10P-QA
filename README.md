# QA Internship Assignments

This repository contains my QA internship assignments. The first two assignments focus on requirements analysis and test planning for an Online Book Store. The third focuses on finding and reporting bugs on public demo websites.

## Submissions

| Assignment | File |
| --- | --- |
| 1. Requirements Analysis | [Requirements Analysis document](Assignment%20No%201%20Requirements%20Analysis.docx) |
| 2. Test Planning and Execution | [Assignment 2 ZIP archive](Assignment2.zip) |
| 3. Bug Reporting | [Bug Reports and Release Notes workbook](Assignment3_Bug_Reports.xlsx) |

## Assignment 1 — Requirements Analysis

For this assignment, I analyzed what customers and administrators need from an Online Book Store. I followed the customer journey from creating an account and finding a book to checking out and receiving an order confirmation. I also looked at how administrators would manage book listings, stock, and order statuses.

The document includes:

- Functional requirements for registration, login, book browsing and search, the shopping cart, checkout, and orders.
- Non-functional requirements for areas such as usability, performance, security, and availability.
- User stories and Given–When–Then acceptance criteria that describe how features should behave.
- A sprint plan and product backlog that show which features should be handled first.

## Assignment 2 — Test Planning and Execution

This assignment builds on the bookstore requirements. The high-level test plan explains what to test, how to test it, and what needs to be ready before testing starts. It also covers the test environment, objectives, testing types, entry and exit criteria, risks, assumptions, and deliverables.

The testing scope includes registration, login, browsing and searching for books, viewing book details, updating the cart, checking out, and receiving an order confirmation. Each test case records an ID, scenario, steps, expected result, priority, and test type. The plan covers smoke, regression, and negative testing and identifies cases that could be automated later.

The assignment uses Testworthy to organize cases into suites, create a test run, and record results as **Pass**, **Fail**, or **Blocked**. The required outputs include an execution report and a CSV export containing case IDs, steps, expected results, and status.

Download and extract [Assignment2.zip](Assignment2.zip) to review the submission.

## Assignment 3 — Bug Reporting

I tested ParaBank, OpenCart, OrangeHRM, Buggy Cars Rating, and TutorialsNinja in Chrome and documented **six verified bugs**.

For example, OpenCart displayed a success message after I tried adding zero iPhones, even though the cart stayed empty. TutorialsNinja let me add an iPhone marked out of stock and only warned me when I opened the cart. On OrangeHRM, pressing Tab from the Login button skipped the password reset control.

The Excel workbook contains two tabs:

- **Bug Reports** gives each issue an ID and records its description, reproduction steps, expected and actual results, severity, priority, environment, status, and page URL.
- **Release Notes** summarizes the bug count, the high-severity issue, the main functional problems, and what worked during testing.
