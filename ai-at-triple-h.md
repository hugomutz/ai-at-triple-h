# Contractor Operations Platform: Technical Overview

An in-house platform that runs day-to-day operations for a residential contracting company: sales, scheduling, field crews, payroll, payments and accounting. One developer built it from scratch using Codex.

## Starting Point

At the start there was no system to build on. Every process was manual.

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

- **Phone system**
  - A company-run phone system with call recording.
  - Desk-phone caller ID is built from CRM contacts.
- **Call outcome scoring** (AI)
  - A local speech model transcribes each outbound sales call within seconds of hang-up.
  - Versioned rules label the outcome: reached, voicemail, or no answer.
  - Results feed a live office scoreboard and a twice-weekly report.
  - The report holds itself back when fewer than 95% of calls are classified.
- **Call summaries** (AI)
  - A local language model summarizes and tags recorded calls overnight.
  - Voicemail transcripts are proofread by the same model.
- **CRM**
  - A full mirror of the commercial CRM (~610k records from 38 objects), refreshed nightly and count-checked weekly.
  - Each customer gets one timeline of calls, texts and email.
  - New leads are checked for duplicates on arrival.
  - Status: pilot.
- **Appointment checks**
  - Flags addresses that qualify for extra rebate incentives.
  - Texts the rep 15 minutes before each visit.
  - Every 5 minutes, checks whether a rep is heading to the wrong appointment.

## Proposals & Contracts

- **Proposal intake**
  - Pulls proposals from email every 30 minutes.
  - Separates proposals from terms sheets and other attachments.
  - Labels each one as new, newly signed, re-dated or revised, and matches it to a job.
  - Image analysis checks the customer-signature box.
- **Email note reading** (AI)
  - A model suggests a deposit method and follow-ups from the email that came with a proposal.
  - A suggestion is kept only if it quotes the email word for word.
  - It never acts on its own.
- **Scanned proposal reading** (AI)
  - A model transcribes image-only proposals, and every result is flagged for human review.
  - Local OCR reads handwritten signing dates as a cross-check.
  - Prices and dates are compared by code, never by the model.
  - Three models were benchmarked before release. The chosen one read 18 of 18 totals correctly; the two cheaper models missed 3 and 4.
- **One-click contract processing**
  - Runs 12 steps automatically:
    - assigns a job number
    - updates the calendar, job sheet and CRM
    - files the documents to the job record
    - posts the customer and invoices to the accounting system, then reads them back
    - generates the tax-exemption certificate
  - 190 contracts have been processed this way.

## Field Operations

- **Crew scheduling board**
  - A weekly grid of trucks, crews, service calls and time off. It replaced 10 spreadsheet workbooks.
  - Validates each assignment against staff availability and pay rates.
  - Pushes assignments to payroll, job costing and shop TVs within ~15 seconds.
- **Truck tracking**
  - Live GPS positions, mileage and ETAs, using truck-safe routing plus traffic.
  - Nightly checks against the schedule correct a wrong truck assignment under strict rules.
- **Jobsite photos**
  - Offline-capable phone capture that uploads when signal returns.
  - Each photo is stamped with time, location and photographer, and the original is kept.
  - Per-customer galleries with tags, markup, a recoverable trash and permanent off-site backup.
- **Scan filing**
  - Returned paper job sheets are filed to the right job automatically by a printed page code.
- **Handwritten materials sheets** (AI)
  - A model reads the crew's quantities twice and suggests a value only when both reads agree.
  - A person confirms every value.
  - On a 20-sheet test, the two-read rule produced zero wrong suggestions.
- **Install calendar**
  - Hourly linking of install events to jobs, adding the job link, rebate and payment schedule.
  - Every write is audited and reversible.
  - A daily email flags installs missing a required inspection.

## Time & Payroll

- **Missing-punch texts**
  - Each evening, texts any employee with an incomplete timecard.
  - A rule-based parser reads the reply.
  - The system re-checks the payroll system before writing the correction back.
  - **90%** of corrections (249 of 277) land within 15 minutes of the reply.
- **Crew presence check** (AI)
  - Each night, in-cab truck camera clips are pulled for every GPS trip.
  - Local face recognition confirms who rode in which truck.
  - Uncertain matches go to a review screen for a person to confirm.
- **Timecard review**
  - A weekly page places every punch beside GPS and camera evidence.
  - Corrections post to the payroll system through a guarded API with readback.
- **Payroll posting and commissions**
  - Reads the payroll report and books it to accounting.
  - Calculates commissions with a deduction ledger.
  - Produces a nightly wage and commission forecast.

## Payments & Accounting

- **Unified payments**
  - Card, check, bank transfer, app payments, cash and loan funding land in one queue.
  - Each payment gets a job match and a deposit or balance classification.
  - Postings to accounting and the CRM run through one durable queue with readback checks.
  - Payments for a second company are routed to its own books.
- **Card payments**
  - Imported every 30 minutes on weekdays.
  - The deposit is posted automatically once the bank feed confirms it.
- **Check scanning** (AI)
  - Local OCR reads the payer name and suggests the job.
  - A person applies the payment.
- **Utility rebate payments** (AI)
  - Payment-report emails are checked every 5 minutes, and local OCR reads screenshot reports.
  - Nothing posts until the rows match the report total.
  - Each row is matched to one job, and the deposit is matched to the bank feed.
  - Payments, deposits, invoices and the CRM are updated automatically. Ambiguous rows go to a person.
  - **78** reports processed.
- **Refunds**
  - Card refunds are linked to the original payment, with refundable-amount checks and duplicate recovery.
- **Vendor bills**
  - Bills are pulled from email and scans twice a day and split into expense categories by fixed rules.
  - A person approves each one, and the posted bill is read back to confirm it.
- **Supplier reconciliation**
  - Matches supplier payments against open bills and generates the accounting entries.
- **Cash monitoring**
  - Cash position and forecast from the bank feed, three times each weekday.
  - Weekday alerts for missing payments and pricing mismatches.
- **Online payment links**
  - Standalone customer payment pages.
  - Sync every 15 minutes, a health check every 5 minutes and daily backups.

## Rebates & Energy Audits

- **Tablet audit form**
  - Replaced a third-party form service.
  - Builds the audit workbook, the report PDF and the rebate application.
  - Fills the auditor's audit and mileage ledgers.
- **Utility portal automation**
  - A browser robot creates rebate projects in the utility's portal, journaling every step.
  - A daily mirror of portal status.
- **Rebate tracker**
  - Shows each rebate job's stage, from application through payment.
- **Equipment tag reading** (AI)
  - A model reads equipment nameplate photos into the audit form.
  - Tested on 66 real photos across three models. Status: built, not yet enabled.

## Purchasing & Inventory

- **Materials planning**
  - Per-job material quantities, entered beside the customer proposal and priced from the cost sheet.
- **Orders and inventory**
  - Quantities are totaled by install week against on-hand stock to produce the weekly order.
- **Supplier price catalog**
  - Crawled weekly into a local database.

## Reporting

- **Office TV dashboards**
  - Sales board, per-rep performance (sales, leads, closing rate, average sale, goal progress), crew assignments and a live production map.
  - Refreshed every 5 minutes. Only approved screens can open them, so the crew TV never shows sales figures.
- **Owner console**
  - Operations dashboard, payments, financial snapshots and timecard tools, on web and iPhone.

## Infrastructure

- **Stack**
  - Python (FastAPI), TypeScript/React, SwiftUI/UIKit.
  - SQLite and PostgreSQL.
- **Hosting**
  - A single office PC (Windows + Linux) serving web apps through a secure tunnel.
- **Automation**
  - About 63 Windows scheduled tasks, 21 Linux timers and 11 always-on services.
- **Integrations**
  - Accounting, payroll, CRM, card processor, bank feed, email, SMS, GPS and truck cameras.
- **Backups**
  - Encrypted nightly off-site backups with automatic restore tests.

---

## Roadmap

Broad intentions, taken from the active project list.

- **Retire the remaining subscriptions**
  - **CRM:** expand the pilot to staff, then one switch-over day. The old CRM stays read-only for ~90 days, then is cancelled after a full export.
  - **Jobsite photos:** finish the crew rollout and import the existing archive (~262k photos), then cancel the photo service.
- **Move to cloud hosting**
  - Move the main web app off the office PC onto cloud servers, so the CRM can run with no outages from switch-over day.
- **Go native on mobile**
  - Convert the iPhone apps from web wrappers to native screens, page by page: the staff app, the owner console and contract processing.
  - Extend the staff app to iPad.
- **Finish the paperless job file**
  - Print every install packet from the platform, and file returned paperwork by scanning.
  - Bring the tablet audit forms to full production readiness.
  - Give inspection visits ready-made forms, and generate rebate applications automatically.
- **Widen rebate and payment coverage**
  - Add a second utility's percentage-based rebate type.
  - Extend online payment links to the second company.
  - Send customers a guided photo link to collect equipment photos for rebate pre-approval.
- **Harden the platform**
  - A backend maintenance campaign across 20 workstreams.
  - A security camera wall and recordings inside the staff app.
