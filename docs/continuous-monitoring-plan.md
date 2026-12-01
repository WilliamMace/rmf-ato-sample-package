# Continuous Monitoring Plan — Acme Records Portal (ARP-AWS-001)

**System:** Acme Records Portal (fictional)  
**Date:** 1 December 2026  
**Owner:** ISSO (fictional: Priya Shah)  
**Related documents:** System Security Plan, POA&M, risk assessment summary  

This plan describes how Acme Civic Services would *continuously monitor* the fictional Acme Records Portal in support of ongoing risk management, consistent with the spirit of NIST SP 800-37 Rev. 2 and NIST SP 800-137 (Information Security Continuous Monitoring). It is a sample, not an operational monitoring program for a real system.

## 1. Purpose and scope

Continuous monitoring provides ongoing awareness of vulnerabilities, control effectiveness, and residual risk so the system owner can make timely decisions. Scope is the ARP authorization boundary defined in the SSP: application services, identity interfaces, logging and key management, and the supporting AWS VPC.

Inherited enterprise and cloud-provider controls are monitored by their owners; ARP monitors the interfaces and any system-specific evidence that those inheritances still apply.

## 2. Roles

| Role | Monitoring responsibilities |
| --- | --- |
| System owner | Receives the monthly risk package; decides on risk acceptance and resources |
| ISSO | Operates this plan; maintains the POA&M; reports metrics and exceptions |
| System administrator | Patching, account changes, configuration management evidence |
| Security engineering | Detection engineering, log retention, scanner operations |
| Privacy officer | Reviews incidents and changes that affect constituent personal data |

## 3. Monitoring strategy

Controls are grouped by how frequently they are checked and by evidence source (automated telemetry, scheduled assessment, or manual review). High-volatility controls (vulnerability posture, privileged access, encryption settings, boundary changes) are monitored more often than stable policy controls (for example, the existence of an incident response plan).

## 4. Ongoing activities and frequency

| Activity | Frequency | Primary control(s) | Evidence / output |
| --- | --- | --- | --- |
| GuardDuty and high-priority alarm triage | Continuous / daily | SI-4, IR-4, AU-6 | Ticket or incident record for true positives |
| CloudTrail and application security log review (privileged and failed access) | Weekly | AU-6, AU-2, AC-6 | Weekly review checklist |
| Vulnerability and dependency scanning | Weekly (runtime); every change (CI) | RA-5, SI-2 | Scan reports, remediation aging |
| Privileged account and break-glass use review | Monthly (quarterly full roster review) | AC-2, AC-6, IA-2 | Account review log |
| Access recertification for Clerk and Supervisor roles | Quarterly | AC-2 | Recertification record |
| Configuration baseline drift review (infrastructure as code vs. live) | Monthly | CM-2, CM-6, SC-7 | Drift report |
| Encryption and public-exposure checks (buckets, snapshots, security groups) | Weekly automated | SC-28, SC-7, CM-6 | Config/scan exceptions |
| POA&M update | At least biweekly | RA-3 (program) | Updated register |
| Tabletop / IR plan review | Annual (plan review annual; tabletop annual) | IR-8, IR-4 | After-action notes |
| Security awareness and role-based training completion | Quarterly metric; training per policy cycle | Related program control (not in the 28-control subset) | Completion report |
| Formal risk assessment | Annual, and on significant change | RA-3 | Risk assessment summary |
| SSP and control matrix review | Annual, and on significant change | Program documentation | Updated SSP |

## 5. Metrics

The monthly report to the system owner includes at least:

1. Open POA&M items by severity, including overdue count
2. Vulnerability counts by severity and age (past remediation objective)
3. Privileged account review completion (percent completed on time)
4. Security training completion for ARP workforce roles (percent)
5. Failed or canceled backups and failed log-delivery checks (count)
6. High or critical incidents in the period (count and status)
7. Configuration exceptions still open (unencrypted storage, public exposure, MFA exceptions)

Metric sources may be spreadsheets or a simple dashboard. A companion portfolio repository, `continuous-monitoring-dashboard`, shows a synthetic example of patch/configuration compliance, account review, and training metrics.

## 6. Reporting and outstanding issues

- **Weekly:** ISSO review notes retained internally.
- **Monthly:** One-page security package to the system owner (metrics, new risks, POA&M changes, requested decisions).
- **Immediate:** Critical vulnerabilities, suspected incidents, and broken audit logging are reported the same day they are confirmed.

Outstanding issues that affect monitoring effectiveness (log hot retention, jump-host configuration scanning, integrity monitoring) are already in the POA&M and are called out in the monthly package until closed.

## 7. Change triggers

The following events trigger an out-of-cycle review of this plan, the risk assessment, and affected controls:

- New region, new identity provider, or new data type
- Material outage or security incident
- Loss of a significant inherited control
- Authorization boundary change

## 8. Records

Monitoring records for this fictional system would be retained for at least one year, or longer if an open incident or risk-acceptance memo requires it. This public repository does not contain operational records.

Views my own.
