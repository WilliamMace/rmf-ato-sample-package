# Plan of Action and Milestones (POA&M) — Acme Records Portal

**System:** Acme Records Portal (ARP-AWS-001)  
**Date:** 1 December 2026  
**Owner:** ISSO (fictional: Priya Shah)  
**Register:** [`poam.csv`](poam.csv)

This POA&M is a **synthetic** risk and remediation register for the fictional Acme Records Portal. It demonstrates how I would track weaknesses, delayed remediations, resources, and residual risk. It is not a register for any real system.

## Purpose

The POA&M is the working list of known security weaknesses and planned improvements that remain after control implementation. Items stay open until they are remediated, accepted by the system owner with documented residual risk, or determined to be invalid.

## Status values

| Status | Meaning |
| --- | --- |
| Open | Identified; work not started or not meaningfully underway |
| In progress | Remediation or compensating control work is active |
| Delayed | Scheduled completion date has passed or will be missed |
| Risk accepted | System owner accepted residual risk for a defined period |
| Completed | Weakness remediated and verified |
| Canceled | Item withdrawn (duplicate, invalid, or out of scope) |

## Severity

Severity uses a qualitative scale aligned with the risk assessment: **Critical**, **High**, **Moderate**, **Low**. Severity reflects residual risk if the item is not fixed, not the raw scan score alone.

## How to use the CSV

`poam.csv` is UTF-8, comma-separated, with a header row. Date fields use ISO 8601 (`YYYY-MM-DD`). The companion portfolio repository `grc-automation-scripts` includes a sample `poam_tracker.py` that flags overdue items from this schema.

Columns:

- `poam_id` — stable identifier
- `control_id` — NIST SP 800-53 Rev. 5 control
- `weakness_title` — short name
- `weakness_description` — what is wrong and why it matters
- `severity`
- `status`
- `identified_date`
- `scheduled_completion`
- `actual_completion` — empty if not complete
- `milestone` — current or next milestone
- `resources` — people or tools assigned
- `residual_risk` — residual risk if the item remains unaddressed
- `comments`

## Current snapshot (sample narrative, as of 1 December 2026)

| ID | Control | Title | Severity | Status | Scheduled |
| --- | --- | --- | --- | --- | --- |
| ARP-POAM-001 | IA-5 / AC-2 | Break-glass account lacks MFA and uses a long-lived access key | High | In progress | 2026-12-15 |
| ARP-POAM-002 | AU-6 | Security log hot retention is 30 days versus 90-day policy | Moderate | Delayed | 2026-11-15 |
| ARP-POAM-003 | SC-28 | Non-production snapshot process can produce unencrypted copies | Moderate | Open | 2027-01-31 |
| ARP-POAM-004 | RA-5 | Jump-host image is not yet scanned against a STIG-style baseline | Low | In progress | 2027-02-28 |
| ARP-POAM-005 | SI-4 | Configuration-integrity monitoring not deployed on jump host | Low | Open | 2027-03-31 |
| ARP-POAM-006 | SI-2 | Staging dependency scanner failed open during a pipeline outage (historical) | Moderate | Completed | 2026-10-30 |

Overdue in this snapshot: **ARP-POAM-002**. High-priority open work: **ARP-POAM-001**.

## Review cadence

The ISSO updates the register at least every two weeks and includes a POA&M summary in the monthly continuous monitoring report to the system owner.

Views my own.
