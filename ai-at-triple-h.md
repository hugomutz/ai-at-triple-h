# Contractor Operations Platform: Technical Overview

I'm the bookkeeper at **Triple H Contracting**, a residential home-improvement and energy-efficiency contractor on Long Island, New York. The company does insulation, roofing and home energy audits for utility rebate programs. Since April 2026 I've used Codex to automate most of my own bookkeeping job, and I'm now almost full time as the company's automation developer.

The company has given me **full authority to reshape day-to-day business activities** and to **use any and all data at my disposal** to do it. This platform is the result: it runs sales, scheduling, field crews, payroll, payments and accounting, and I built it from scratch.

## Starting Point

When I started, there was no system to build on. Every process was manual.

| Before | After |
|---|---|
| No job IDs, so nothing tied a sale, crew, payment and invoice together | Every job gets an ID at contract signing, and every system keys off it |
| No central job view; data lived in spreadsheets, email and paper | Web and iPhone apps show one record per job and customer |
| Every payment entered and posted by hand | Payments are imported on a schedule, matched to jobs and posted with readback checks |
| Contracts retyped into accounting, the calendar and job sheets | One click turns a reviewed contract into a booked job |
| Crews scheduled in spreadsheets; timecards fixed by phone | A scheduling board feeds payroll, and timecard fixes happen by text |

**Legend:** **(AI)** marks a feature where a model reads or interprets input at runtime. Model output is always checked by code or confirmed by a person before anything is saved. All other features are deterministic software.

---

## Development Stats

| Metric | Value |
|---|---|
| Timeline | Apr 10 – Nov 26, 2026 (~7.5 months) |
| Commits | **7,963** |
| Avg. commits per workday | **48** (86 since Sep 2026) |
| Avg. commits per week | 241 |
| Peak day | 445 commits |
| Code | ~660k lines Python · ~210k TypeScript/React · ~68k Swift |
| Test code | ~690k lines across 1,350+ test files |
| Deliverables | 6 web apps · 4 native iPhone apps · ~63 scheduled jobs · 11 always-on services |

---

## Sales & Customers

- **Call outcome scoring** (AI)
  - A local speech model transcribes outbound sales calls within seconds.
  - Rules label each outcome (reached, voicemail, no answer).
  - Results feed a live office scoreboard and a twice-weekly report.
- **Call summaries** (AI)
  - A local language model summarizes and tags recorded calls overnight.
- **CRM**
  - A full mirror of the commercial CRM (~610k records), refreshed nightly and count-checked weekly.
  - Each customer gets one timeline of calls, texts and email.
  - Status: pilot.
- **Appointment checks**
  - Flags addresses that qualify for extra incentives.
  - Texts the rep before each visit.
  - Detects a rep heading to the wrong appointment.

## Proposals & Contracts

- **Proposal intake**
  - Pulls signed proposals from email every 30 minutes.
  - Classifies each one (new, signed, revised) and matches it to a job.
- **Scanned proposal reading** (AI)
  - A model transcribes image-only proposals, and every result is flagged for human review.
  - Prices and dates are compared by code, never by the model.
  - Three models were benchmarked before release. The chosen one read 18 of 18 totals correctly.
- **One-click contract processing**
  - Runs 12 steps automatically:
    - assigns a job number
    - updates the calendar, job sheet and CRM
    - files the documents
    - posts invoices to the accounting system and verifies them
    - generates the tax-exemption certificate
  - 190 contracts have been processed this way.

## Field Operations

- **Crew scheduling board**
  - Replaced 10 spreadsheet workbooks.
  - Validates each assignment against staff availability and pay rates.
  - Pushes assignments to payroll, job costing and shop TVs within ~15 seconds.
- **Truck tracking**
  - Shows live GPS positions and ETAs.
  - Nightly checks against the schedule correct a wrong truck assignment.
- **Jobsite photos**
  - Offline-capable phone capture.
  - Each photo is stamped with time, location and photographer.
  - Per-customer galleries with permanent backup.
- **Handwritten materials sheets** (AI)
  - A model reads the crew's quantities twice and suggests a value only when both reads agree.
  - A person confirms every value.
- **Calendar tagging**
  - Hourly linking of install events to jobs.
  - Every write is audited and reversible.

## Time & Payroll

- **Missing-punch texts**
  - Texts any employee with an incomplete timecard each evening.
  - A rule-based parser reads the reply, and the correction is written back to the payroll system.
  - **90%** of corrections (249 of 277) land within 15 minutes.
- **Crew presence check** (AI)
  - Local face recognition on in-cab truck camera clips confirms who rode in which truck.
  - Results appear beside each timecard for review.
- **Payroll posting and commissions**
  - Reads the payroll report and books it to accounting.
  - Calculates commissions with a deduction ledger.

## Payments & Accounting

- **Unified payments**
  - Card, check, bank transfer, app payments and loan funding land in one queue.
  - Each payment gets a job match, then posts to accounting and the CRM, with a readback check.
- **Card payments**
  - Imported every 30 minutes.
  - The deposit is posted automatically once the bank feed confirms it.
- **Check scanning** (AI)
  - Local OCR reads the payer name and suggests the job.
- **Utility rebate payments** (AI)
  - Screenshot payment reports are read by local OCR.
  - Nothing posts until the rows match the report total.
  - **78** reports processed.
- **Vendor bills**
  - Bills are pulled from email and scans and split into expense categories.
  - A person approves each one before it posts.
- **Cash monitoring**
  - Daily cash position and forecast.
  - Weekday alerts for missing payments and pricing mismatches.
- **Online payment links**
  - Standalone customer payment pages with health monitoring and daily backups.

## Rebates & Energy Audits

- **Tablet audit form**
  - Replaced a third-party form service.
  - Builds the audit workbook, the report PDF and the rebate application.
- **Utility portal automation**
  - A browser robot creates and tracks rebate projects in the utility's portal.
- **Equipment tag reading** (AI)
  - A model reads equipment nameplate photos.
  - Tested on 66 real photos. Status: built, not yet enabled.

## Purchasing & Reporting

- **Materials and inventory**
  - Weekly per-job quantities, totaled by install week against stock to produce orders.
- **Supplier price catalog**
  - Crawled weekly into a local database.
- **Office dashboards**
  - Live sales, rep performance, crew and production screens on office TVs.

## Infrastructure

- **Hosting:** a single office PC running web services behind a secure tunnel.
- **Automation:** about 63 Windows scheduled tasks, 21 Linux timers and 11 always-on services.
- **Backups:** encrypted off-site backups with automatic restore tests.
