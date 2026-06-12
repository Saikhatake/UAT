# UAT Test Suite

A User Acceptance Testing suite for a digital banking web application covering 30 test cases across 5 modules.

## Modules Covered

| Module | TCs | What's Tested |
|---|---|---|
| Account Opening | TC_001–006 | Registration, validation, password policy, mobile number rules |
| Fund Transfer | TC_007–014 | NEFT, IMPS, RTGS, OTP auth, daily limits, beneficiary checks |
| Bill Payment | TC_015–020 | Utility bills, mobile recharge, scheduled payments, receipt download |
| Statement Download | TC_021–025 | PDF/Excel export, date range rules, mini statement |
| Session & Security | TC_026–030 | Session timeout, account lockout, logout, HTTPS enforcement |

## Test Case Structure

Each test case includes: TC ID, Component, Test Scenario, Pre-Conditions, Step-by-step Actions, Input Data, Expected Result, Actual Result, Status, Comments.

## Stats

- Total Test Cases: 30
- Test Types: Positive, Negative, Boundary, Security
- Auth Method: OTP-based 2FA for all transactions
- Tools: Excel (.xlsx) test case tracker

## How to Use

1. Open the Excel file
2. Execute each test case step by step
3. Fill in **Actual Result** and **Status** (Pass / Fail / Blocked) after each run
4. Log any failures as defects with severity P1–P4
