# Branch Q

**Source:** [Branch Q](https://queue.uob.com/)  
**Verified:** 19 August 2026

## Public page sequence

1. `Select Branch`
2. `What would you like to do today?`
3. `Select services`
4. `Get your Queue Number`

## Service group labels observed for UOB Main Branch

- Counter Services
- Account Opening
- Investments and Insurance
- Gold

The public response also contained `Fixed Deposit` and `Housing Loan` records that were not rendered as selectable groups in the captured Main Branch page state.

## Service labels observed for UOB Main Branch

| Service group | Selectable service labels observed |
|---|---|
| Counter Services | SME; Personal |
| Account Opening | Personal; SME |
| Investments and Insurance | Investments and Insurance |
| Gold | Sell Gold |

## Other labels displayed on the Main Branch service page

- Appointment for physical gold purchases or Gold Savings Account conversions
- Appointment for collection of online gold purchases
- Currently `n` in Q
- Refresh
- Select another branch

## Time-dependent response observed on the public page

For a branch queried outside its Branch Q issue period, the page returned both:

- Branch operating hours
- Branch Q service available hours

The values are branch-specific and time-dependent. They are not stored as a fixed knowledge entry.

## Public identifiers

The public Branch Q page exposes `branchId` query values in the format `BRANCH2`, `BRANCH3`, and similar values. These are public-page identifiers only. No EVANTEK QMS identifier mapping was available.

