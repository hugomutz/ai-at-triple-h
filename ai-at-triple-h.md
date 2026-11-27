# Triple H Contracting Operations Platform: Feature Overview

An in-house operations platform for a home-improvement and energy-efficiency contractor (insulation, Dr. Energy Saver franchise work, utility-rebate home energy assessments, and roofing). It was built with Codex between April and November 2026: about 8,000 commits, roughly 660,000 lines of Python, 210,000 lines of TypeScript/React and 67,000 lines of Swift. It runs on the office PC as a set of web apps, native iPhone apps and about 63 recurring scheduled jobs.

Bullets marked **[AI model]** use a model at runtime to read or interpret information. Everything else is deterministic software. In every model path, the model's output is checked by code or confirmed by a person before anything is written.

## Leads, Calls and Appointments

- **Company phone system.** Task: replaced the hosted phone service with the company's own FreePBX/Telnyx system (ported June 2026). Automates: call recording, desk-phone caller ID built from CRM contacts, and Calls, Caller ID and Repeat Callers pages.
- **Call outcome scoring** **[AI model]**. Task: shows what each outgoing call by the appointment setter achieved. Automates: a local speech model (Whisper) transcribes each call within seconds, and versioned rules label it Spoke to Customer, Left Voicemail, Answered/No Message or Unclassified. In live use, a call was classified 16.5 seconds after hang-up.
- **Call summaries** **[AI model]**. Task: makes recorded calls searchable. Automates: a local LLM summarizes and tags every recorded call overnight and proofreads voicemail transcripts. Speaker-identification models label who spoke.
- **Appointment Center TV.** Task: live office scoreboard. Automates: call attempts, outcomes, appointments set and new leads by brand, refreshed every 5 seconds. The TV PC wakes and sleeps on a weekday schedule.
- **Call report.** Task: twice-weekly PDF call report to the office manager. Automates: the build, an automatic repair pass on unclassified calls, and the email. The report holds itself back and alerts the owner when fewer than 95% of calls are classified.
- **Disadvantaged-community (DAC) check.** Task: flags whether each sales appointment address is in a state disadvantaged community, which changes rebate eligibility. Automates: the lookup for every appointment, plus a text to the salesman 15 minutes before the visit.
- **Wrong-salesman detector.** Task: catches a salesman heading to an appointment assigned to someone else. Automates: a check every 5 minutes on business days.
- **Salesman visit sync.** Task: links sales appointments to jobs for deposit review. Automates: daily weighted-evidence matching between CRM appointments and jobs.

## Customer Records (In-House CRM)

- **Salesforce/i360 mirror.** Task: copies the full CRM history into a database the company owns. Automates: a read-only capture of 610,460 rows from 38 objects, a nightly refresh (40 successful runs, none failed), and a weekly count comparison against Salesforce.
- **In-house CRM.** Task: replacement for the Salesforce/i360 subscription (FastAPI, PostgreSQL, React; about 55,000 lines). Automates: one timeline per customer that combines calls, office texts and email. Lead intake recognizes duplicates. Status: owner-only pilot inside the Office Workspace; staff rollout and the Salesforce switch-off are pending.
- **CRM disaster recovery.** Task: protects the CRM data. Automates: encrypted nightly off-site backup, an automatic restore test, and standby copies on two cloud servers.
- **Customer texting.** Task: two-way SMS with customers from the Office Workspace. Automates: message threading and STOP/consent handling. Status: admin pilot.

## Proposals and Contracts

- **Contracts Fetch.** Task: collects signed proposals that salespeople email to the office. Automates: every 30 minutes it pulls proposal PDFs from Gmail, separates proposals from terms sheets, matches each to an existing job, and labels it new, newly signed, re-dated or updated. Local image code checks the customer-signature box.
- **Email note reading** **[AI model]**. Task: picks up instructions written in the email that came with a proposal. Automates: a hosted LLM suggests a deposit method and follow-ups. A suggestion is kept only if it quotes the email word for word, and it never acts on its own.
- **Scanned proposal reading** **[AI model]**. Task: handles proposals that arrive only as pictures. Automates: a hosted LLM transcribes the pages for the standard parser. Every such contract is flagged for human review, and prices, dates, rebates and addresses are always compared by code, never by the model. Three models were graded against human-checked proposals before release: the selected model got all 18 totals right, while the two cheaper models picked wrong totals on 3 and 4.
- **Signed-date reading** **[AI model]**. Task: reads handwritten signing dates. Automates: local OCR (RapidOCR, Tesseract), cross-checked against the transcription.
- **One-click contract processing.** Task: turns a reviewed contract into a booked job. Automates 12 fixed steps:
  - assigns the Job ID
  - tags the install-calendar event
  - updates the Salesforce sale
  - writes the master job sheet row
  - archives the PDF
  - delivers the documents to the job page
  - queues intake
  - posts the QuickBooks customer and both invoices, then reads them back to confirm
  - generates the NY ST-124 sales-tax certificate

  190 contracts were processed this way from July to November 2026.
- **E-signature and document packets.** Task: sends contracts and job documents for signature and assembles the job packet. Automates: document generation, signing status and filing to the job.

## Jobsite Photos and Field Documentation

- **Office Photos.** Task: replacement for the CompanyCam jobsite-photo subscription. Automates:
  - offline-first capture in the iPhone app, with upload when signal returns
  - a server-side stamp with date, time, GPS location and photographer
  - per-customer galleries that follow a job from audit to install
  - tags, markup, HEIC/Live Photo conversion, NAS storage and permanent cloud backup

  Status: live for office, auditors and sales; the crew rollout is pending.
- **Scan filing.** Task: files paper job sheets. Automates: the office scanner watcher reads the printed page code and attaches each scan to its job.
- **Handwritten materials reading** **[AI model]**. Task: reads crew handwriting on returned materials sheets. Automates: a hosted LLM reads the "Used" column twice, and a value is suggested only when both reads agree. A person confirms every value. On a 20-sheet test, the two-read rule prefilled zero wrong values.
- **Office cameras.** Task: shows the office security cameras in the Office Workspace. Automates: a camera relay service and a native Cameras iPhone app.

## Crew Scheduling, Dispatch and Trucks

- **Crew Board.** Task: daily truck and crew assignment grid. It replaced ten monthly Google workbooks with bound scripts in October 2026. Automates: checking every save against jobs, employee availability and pay rates, and feeding assignments to payroll job-costing, the punch sheets and the shop TVs within about 15 seconds.
- **Install Calendar tagging.** Task: links install-calendar events to jobs. Automates: an hourly match that writes job links, rebate, payment schedule and address into events, with every write audited and reversible. A daily 7 AM email flags installs missing a required test-in.
- **Truck tracking (OneStepGPS).** Task: shows where every truck is. Automates: positions, arrival times, miles and ETAs on the Field screen using truck-safe routing plus traffic. Overnight jobs compare GPS with the board and correct a wrong truck under strict rules.
- **Crew and Field TV screens.** Task: what crews see each morning. Automates: the live crew assignments and a production map on shop TVs.

## Time Clock and Payroll

- **Missing-punch texting.** Task: fixes forgotten clock-ins and clock-outs. Automates: a 9:30 PM text (Monday to Saturday) to each employee with a missing or partial Paychex punch. A rule-based parser reads the reply, and the system re-checks Paychex before writing the correction back. 249 of 277 corrections landed within 15 minutes of the reply.
- **Truck camera presence check** **[AI model]**. Task: verifies who rode in which truck on each leg of a drive. Automates: each night the system pulls in-cab camera clips for every GPS trip, and local face recognition (InsightFace) plus a person counter identifies the occupants. Results appear beside each Paychex punch, and a person confirms uncertain faces in a Face Review screen.
- **Punch review and writeback.** Task: weekly payroll punch review. Automates: the Office Punches page and weekly workbook place every punch beside GPS and camera evidence. Corrected times post to Paychex through a guarded API writeback with readback.
- **Commissions.** Task: salesperson commission payroll. Automates: weekly commission calculation with a deduction ledger. It moved from Google workbooks into the Office Workspace in October 2026.
- **Payroll intake.** Task: books each payroll to accounting. Automates: reads the Paychex payroll PDF and posts the split payroll check to QuickBooks.
- **Wage and commission forecast.** Task: projects upcoming payroll cost. Automates: a nightly forecast.

## Customer Payments and Accounting

- **Unified Customer Payments.** Task: one place for every payment type (card, check, Zelle, wire, Venmo, cash, loan funding, rebate ACH). Automates: scheduled intake from each source, job-match suggestions, deposit or out-of-pocket classification, and prepared QuickBooks and Salesforce postings through one durable queue with exact readback. Klaus Roofing jobs route to that company's QuickBooks file.
- **CardPointe auto-ingest.** Task: card payments. Automates: an import every 30 minutes on weekdays, and posting of the settlement deposit to the bank once Plaid shows the money arrived.
- **Customer payment links.** Task: lets customers pay online. Automates: a standalone payment-page service with admin, sync every 15 minutes, a health monitor every 5 minutes and daily backups.
- **Check scanning** **[AI model]**. Task: deposits paper checks. Automates: local OCR reads the payer name from each scanned check and suggests the job. A person applies the payment.
- **Utility rebate payments (PSEG)** **[AI model]**. Task: books rebate payments that the utility reports by email, often as screenshots. Automates:
  - a Gmail poll every 5 minutes
  - local OCR on screenshot reports
  - a strict parser that requires the rows to match the report total
  - matching of each project number to one job, and of the deposit to the bank feed
  - QuickBooks payments, deposits and invoices, plus master sheet and Salesforce updates

  Ambiguous rows go to a person. 78 live reports have been processed since May 2026.
- **Refunds.** Task: card refunds linked to the original payment. Automates: refundable-amount checks, recovery from duplicate refunds, and negative receipts in Salesforce.
- **Supplier invoice intake.** Task: books vendor bills. Automates: Gmail and scan-folder intake twice a day, rule-based splitting of invoice lines into expense categories, a QuickBooks bill preview and readback. A person approves each bill.
- **Dr. Energy Saver reconciliation.** Task: matches franchise ACH payments against open bills. Automates: generation of the QuickBooks check import and FIFO bill-credit application.
- **Cash position and forecast.** Task: daily cash view. Automates: Plaid bank snapshots and a cash-flow forecast three times each weekday.
- **Money monitors.** Task: catches missing or mismatched money. Automates: a Missing Payments email every weekday at 8 AM and a report of price and rebate differences against Salesforce.

## Utility Rebates and Home Energy Assessments

- **HEA tablet form.** Task: the auditor's home energy assessment form on a tablet. It replaced Jotform in October 2026. Automates: filling the audit ledger, building the HEA Excel workbook and report PDF, and on request the utility rebate application.
- **Utility portal automation.** Task: utility-portal paperwork. Automates: a journaled browser robot that creates missing HEA project numbers in the portal, and a daily mirror of portal status.
- **Rebate lifecycle page.** Task: shows each rebate job's stage, from application through payment.
- **Equipment tag reading** **[AI model]**. Task: reads equipment rating-tag photos into the HEA form. Automates: a hosted LLM extracts the nameplate fields. It was tested on 66 real photos across three models. Status: built and released, switched off.
- **Auditor mileage and audits ledgers.** Task: moved auditors' personal Google Sheets into the Office Workspace.

## Purchasing, Materials and Inventory

- **Materials page.** Task: weekly material quantities per job. It replaced the production manager's purchase-order Google Sheet. Automates: pricing from the material cost sheet, shown beside the customer proposal.
- **Orders and Inventory.** Task: weekly ordering. Automates: totals each item by install week against on-hand counts to produce the order.
- **Dr. Energy Saver price catalog.** Task: keeps supplier prices current. Automates: a weekly crawl of the catalog into a local database and a Google tab.

## Reporting and Dashboards

- **Sales TV.** Task: live sales reporting on office TVs. Automates: reads the monthly sales workbooks every 5 minutes and shows a sales board, per-rep performance (sales, leads, closing rate, average sale, goal progress) and a production dashboard. Access is limited to specific TVs.
- **Master Web console.** Task: the owner's operations view, covering dashboard, jobs, payments, financials, Paychex and bank changes. Automates: aggregation of data from QuickBooks, Plaid, Salesforce and the tracker.
- **Production tracker.** Task: job costing. Automates: daily ingest of intake, sheets, calendar and Paychex data, and labor-cost profitability output.

## Platform and Apps

- **Office Workspace** (office.triplehcontracting.com). Task: the main staff web app, with job pages, calendar, photos, crew board, punches, materials, rebates, CRM and per-person permissions. Runs as one service behind a Cloudflare tunnel.
- **Native iPhone apps.** Task: mobile access. Four SwiftUI/UIKit apps (Office Workspace, Master UI, Cameras, Contract Extractor) were built in about 3.5 weeks, with private TestFlight builds in November 2026.
- **Scheduler.** Task: runs everything unattended. Automates about 63 recurring Windows scheduled tasks, plus 21 Linux timers and 11 always-on services: texting, payment intake, rebate polling, GPS and camera pipelines, backups, CRM refreshes and reconciliations.
