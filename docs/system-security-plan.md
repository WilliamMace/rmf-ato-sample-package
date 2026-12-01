# System Security Plan — Acme Records Portal (ARP-AWS-001)

**Document type:** System Security Plan (sample)  
**System:** Acme Records Portal  
**System identifier:** ARP-AWS-001  
**Version:** 1.0 (portfolio sample)  
**Date:** 1 December 2026  
**Classification of this document:** Public / Unclassified — all content is fictional and synthetic  
**Control framework:** NIST SP 800-53 Revision 5 (moderate baseline, subset)  
**RMF reference:** NIST SP 800-37 Revision 2  

> This System Security Plan describes a **fictional** cloud application operated by a made-up organization, Acme Civic Services. Names, identifiers, architecture details, and control implementations are invented for a public portfolio. They are not drawn from any real system.

---

## 1. System identification

### 1.1 Purpose and description

The Acme Records Portal (ARP) is a web application that lets constituents of a fictional municipal customer submit and track public records requests, and lets Acme Civic Services clerks triage, redact, and fulfill those requests. The application is hosted in Amazon Web Services (AWS) commercial regions.

ARP provides:

- Constituent self-service accounts (email and password, with multi-factor authentication)
- A request intake and ticketing workflow
- Document upload and download for releasable records
- A clerk workbench for assignment, review, and status updates
- Administrative functions for role assignment and reporting

ARP does **not** process payment cards, health records, or Controlled Unclassified Information (CUI) in this sample design.

### 1.2 System owner and key roles (fictional)

| Role | Name (fictional) | Responsibility |
| --- | --- | --- |
| System owner | Jordan Hale, Director of Digital Services | Business ownership, resource decisions, acceptance of residual risk recommendations |
| Authorizing official (AO) | Morgan Ellis, Chief Information Officer | Authorization decision authority (not exercised in this sample) |
| Information System Security Officer (ISSO) | Priya Shah | Control implementation oversight, POA&M tracking, continuous monitoring reporting |
| Information System Security Manager (ISSM) | Alex Rivera | Security program oversight across Acme applications |
| System administrator | Chris Nguyen | Platform operations, patching, identity operations support |
| Privacy officer | Taylor Brooks | Privacy review of constituent data handling |

Contact details are intentionally omitted from this public sample.

### 1.3 Environment and unique identifier

| Field | Value |
| --- | --- |
| System identifier | ARP-AWS-001 |
| Operation mode | Production (fictional) plus a logically separated staging environment |
| Primary region | AWS `us-east-1` |
| Disaster recovery region | AWS `us-west-2` (pilot light) |
| Identity provider | Acme workforce IdP (SAML 2.0) for employees; Amazon Cognito-style customer identity for constituents (described generically as "Customer IdP") |
| Impact level | Moderate / Moderate / Moderate (C/I/A) |

---

## 2. System categorization

### 2.1 Information types

Using a FIPS 199-style approach, the following information types are in scope:

| Information type | Examples (synthetic) | Confidentiality | Integrity | Availability |
| --- | --- | --- | --- | --- |
| Public records request metadata | Request numbers, dates, status, topic categories | Low | Moderate | Moderate |
| Releasable record files | Already-public or approved-for-release documents | Low | Moderate | Moderate |
| Constituent account data | Name, email address, optional phone number for notifications | Moderate | Moderate | Moderate |
| Workforce account and role data | Clerk name, work email, role assignments, audit actions | Moderate | Moderate | Moderate |
| Security telemetry | Application logs, authentication events, administrative actions | Moderate | Moderate | Moderate |

**Overall system categorization: Moderate.**

Confidentiality is Moderate because constituent and workforce account data is personally identifiable information even when request content is public. Integrity and availability are Moderate because incorrect fulfillment status or prolonged downtime would disrupt a public-facing civic service, but would not reasonably be expected to cause severe or catastrophic harm in this fictional design.

No high-impact information types are in scope.

### 2.2 Authorization boundary

The authorization boundary includes:

- The public web application and application programming interface (API)
- The clerk workbench application
- Application databases and object storage used by ARP
- The AWS Virtual Private Cloud (VPC), subnets, load balancers, and security groups dedicated to ARP
- Customer identity services used by constituents
- Log delivery for ARP CloudTrail, VPC Flow Logs, application logs, and security findings
- Customer-managed encryption keys used by ARP
- The CI/CD pipeline that deploys ARP, limited to the repository, build project, and deployment role for this system

The authorization boundary excludes:

- The corporate office network and corporate productivity suites
- The enterprise identity provider platform itself (treated as a common control / inherited service, with residual interface requirements documented)
- AWS data center physical and foundational controls, inherited from the cloud service provider
- Constituent endpoint devices
- Email delivery as a service beyond ARP's interface to a managed email provider

### 2.3 System environment (high level)

```
                        Internet
                            |
                    AWS WAF + Shield (std)
                            |
                  Application Load Balancer
                     (public subnets)
                            |
            ---------------------------------
            |                               |
     App service (private)          Clerk workbench (private)
            |                               |
            ----------  PostgreSQL (private, Multi-AZ)
                            |
                     Object storage (S3)
                     encrypted with CMK
                            |
         CloudTrail, GuardDuty, log archive (restricted account / bucket)
```

This diagram is a logical sketch of the fictional architecture. It is not a deployment diagram for a real account.

### 2.4 Interconnections (synthetic)

| External system | Purpose | Data exchanged | Protection |
| --- | --- | --- | --- |
| Workforce identity provider | Single sign-on for clerks and administrators | SAML assertions (name, email, groups) | TLS 1.2+, signed assertions, MFA required at the IdP |
| Customer identity service | Constituent authentication | Authentication tokens, email | TLS 1.2+, MFA prompted for sign-in |
| Managed email service | Request status notifications | Email address and status text | TLS, no full record attachments in email |
| Vulnerability scanning service | Weekly authenticated and unauthenticated scans | Asset inventory, findings | Restricted service account, results stored encrypted |

No direct interconnection to payment processors or to government classified networks exists in this design.

---

## 3. Applicable laws, policies, and standards (illustrative)

For this sample, Acme Civic Services states that ARP is intended to align with:

- NIST SP 800-53 Revision 5 (control catalog)
- NIST SP 800-37 Revision 2 (RMF life cycle)
- FIPS 199 and FIPS 200 (categorization and minimum security requirements)
- FIPS 140-3 validated cryptography where cryptographic modules are used
- Organizational policies (fictional): Access Control Policy, Incident Response Plan, Configuration Management Policy, Media Protection Policy, and Privacy Policy

This list is illustrative. It is not a claim of certification, FedRAMP authorization, or legal compliance for any real service.

---

## 4. Security control selection

The organizational baseline for ARP is the **NIST SP 800-53 Rev. 5 moderate baseline**.

This sample package documents a **representative subset of 28 base controls** across families AC, AU, CM, IA, IR, RA, SC, and SI. The subset is large enough to show implementation-statement quality, common inheritance patterns, and a few planned or partially implemented controls that feed the POA&M. It is not a substitute for a complete baseline or for control enhancements that a real moderate system would address.

Control implementations, inheritance, and status are recorded in [`control-implementation-matrix.md`](control-implementation-matrix.md).

Common / inherited controls in this sample include cloud-provider physical and environmental protections and a subset of enterprise identity policies. Hybrid controls (for example, account management) have both inherited and system-specific parts.

---

## 5. Implementation overview

The following sections summarize how the fictional system is intended to meet major control themes. Detailed statements live in the control matrix.

### 5.1 Identification, authentication, and access control

Workforce users authenticate through the enterprise IdP with phishing-resistant or OTP-based multi-factor authentication, then assume application roles (Clerk, Supervisor, Security Administrator, System Administrator). Constituents authenticate through the customer identity service with MFA. Authorization is enforced in the application layer using role-based access control. Privileged AWS access uses dedicated IAM roles with MFA and short-lived credentials. A break-glass emergency role exists and is a known POA&M item (MFA enforcement exception). Failed logon attempts are throttled and logged.

### 5.2 Audit and accountability

Application authentication, request-record access, administrative changes, and AWS API activity are logged. Logs are delivered to a restricted log archive bucket. The ISSO (or delegate) reviews security-relevant events on a defined cadence, with GuardDuty and metric alarms for high-priority conditions. Audit record content includes timestamp, user or role identifier, event type, source, and result, subject to the current retention gap documented in the POA&M.

### 5.3 Configuration management

Infrastructure is defined in code (Terraform in a separate portfolio lab repository). Production changes require pull-request review and approval. Baseline images and hardened configuration settings are maintained for application runtimes. Non-essential services and public object access are disabled by default. A configuration deviation (unencrypted non-production snapshot policy) is tracked in the POA&M.

### 5.4 Incident response

ARP follows the Acme Incident Response Plan (fictional companion policy). The ISSO coordinates with operations and the CIO for detection, analysis, containment, eradication, and recovery. Security incidents are reported internally within defined timeframes and, where required by the fictional privacy policy, to affected individuals and contractors. Tabletop exercises are scheduled annually.

### 5.5 Risk assessment and vulnerability management

A qualitative risk assessment is performed at least annually and when significant changes occur (see [`risk-assessment-summary.md`](risk-assessment-summary.md)). Authenticated vulnerability scans run weekly. Critical and high findings have defined remediation timelines. Residual accepted risks are recorded in the POA&M.

### 5.6 System and communications protection

Inbound traffic traverses a web application firewall and load balancer into private application subnets. Administrative access to infrastructure uses a bastion or session-manager pattern; inbound SSH from the internet is not permitted. Data in transit uses TLS 1.2 or higher. Data at rest in databases and object storage is encrypted with customer-managed keys, except for the known snapshot exception in non-production.

### 5.7 System and information integrity

Flaws are remediated according to severity timelines. Malicious code protection runs on CI runners and on any jump-host or operations workstations in scope. System monitoring includes application metrics, CloudTrail, and GuardDuty. Integrity monitoring for critical configuration is planned and not fully implemented (POA&M).

---

## 6. Operational status and authorization story

In this sample narrative, ARP is in the **initial authorization** path. Most sampled controls are implemented. Open items are documented in [`poam.md`](poam.md) and [`poam.csv`](poam.csv). Continuous monitoring activities that would support ongoing authorization are described in [`continuous-monitoring-plan.md`](continuous-monitoring-plan.md).

No authorization decision is requested or implied by this document.

---

## 7. Document administration

| Item | Value |
| --- | --- |
| SSP owner | ISSO (fictional: Priya Shah) |
| Review cycle | At least annually, and upon significant system change |
| Related artifacts | Control implementation matrix, POA&M, risk assessment summary, continuous monitoring plan |
| Distribution | Public portfolio sample only |

## 8. Record of changes

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 1 December 2026 | Initial portfolio sample for the fictional Acme Records Portal |

Views my own.
