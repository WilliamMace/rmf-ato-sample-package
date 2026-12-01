# Control Implementation Matrix — Acme Records Portal (ARP-AWS-001)

**Framework:** NIST SP 800-53 Revision 5  
**Baseline:** Moderate (sample subset — 28 base controls)  
**System:** Acme Records Portal (fictional)  
**Date:** 1 December 2026  

This matrix is a portfolio sample. It is **not** a complete moderate baseline and does not document every control enhancement. Implementation statements describe the intended design of a fictional AWS-hosted application. Status values:

- **Implemented** — the described design is treated as in place in the sample narrative
- **Partially implemented** — a gap remains and is tracked in the POA&M
- **Planned** — not yet in place; tracked in the POA&M
- **Inherited** — primarily satisfied by a common control provider (enterprise or cloud service provider)
- **N/A** — not used in this subset

Inheritance notes use **I** (inherited), **S** (system-specific), or **H** (hybrid).

---

## Access Control (AC)

### AC-2 Account Management — Implemented (H)

**Implementation statement.** Workforce accounts for ARP are created only after a documented access request is approved by the clerk supervisor (standard roles) or by the ISSO (privileged roles). Accounts are provisioned in the enterprise identity provider and landed in ARP through SAML group-to-role mapping (Clerk, Supervisor, Security Administrator, System Administrator). Constituent accounts are self-registered in the customer identity service, require email verification, and have no administrative privileges. The system administrator reviews the workforce role roster quarterly with the ISSO. When the official departure notification is received, workforce access is disabled in the IdP within 24 hours, which revokes ARP access. Shared application accounts are prohibited. A single emergency "break-glass" AWS IAM user exists for disaster recovery; MFA is not yet enforced on that user (see POA&M ARP-POAM-001). Guest or temporary accounts, when required, expire automatically at 30 days.

**Assessment evidence (illustrative, not attached):** IdP group mappings, quarterly review minutes, disablement workflow, break-glass procedure.

### AC-3 Access Enforcement — Implemented (S)

**Implementation statement.** ARP enforces authorization in the application layer. Every API request is authenticated and then checked against the caller's role and the object being accessed. Clerks can view and update only requests assigned to their queue or team. Supervisors can reassign work within the tenant. Constituents can view only their own requests and released files. Security and system administrators have elevated functions that are separately authorized and fully audited. Direct database access from user workstations is not permitted; data-plane access is through the application or through a break-glass procedure. Object storage buckets used for records are private; public ACLs are disabled.

### AC-6 Least Privilege — Implemented (S)

**Implementation statement.** Role definitions follow least privilege. The Clerk role cannot change identity configuration or encryption settings. AWS deployment roles can update only ARP resources in the designated accounts and regions. Read-only SecurityAudit roles are provided to the ISSO for evidence collection. Standing administrative access to production is not granted; operators assume time-bounded roles. Privileged application actions (bulk export, user role change, key rotation initiation) require the Security Administrator or System Administrator role.

### AC-7 Unsuccessful Logon Attempts — Implemented (S)

**Implementation statement.** The customer identity service locks a constituent account for 15 minutes after five consecutive failed authentication attempts and records an authentication-failure event. The enterprise IdP enforces a comparable lockout for workforce users (inherited policy, verified as applicable to ARP groups). Application-layer API authentication failures increment the same counters and are visible in security logs. Lockout notifications are sent to the user email on file. The ISSO is alerted when a privileged workforce account accumulates repeated failures.

### AC-17 Remote Access — Implemented (H)

**Implementation statement.** Constituent and clerk access to ARP is exclusively over HTTPS from the internet, terminated at the load balancer, with a web application firewall in front of the application. There is no native client VPN requirement for standard application use. Administrative remote access to infrastructure uses AWS Systems Manager Session Manager (or an equivalent session-broker pattern) and does not expose inbound SSH or RDP from the internet. Remote administrative sessions require MFA through the enterprise IdP. Remote access usage is logged.

---

## Audit and Accountability (AU)

### AU-2 Event Logging — Implemented (S)

**Implementation statement.** ARP logs, at minimum: authentication success and failure; password and MFA enrollment events; request record create, read, update, release, and delete; role changes; export and download events; and administrative configuration changes. AWS CloudTrail is enabled in all regions used by the account and captures management events for ARP resources. VPC Flow Logs are enabled on the ARP VPC. The event inventory is reviewed annually or upon significant feature change.

### AU-3 Content of Audit Records — Implemented (S)

**Implementation statement.** Application audit records include event type, UTC timestamp, unique actor identifier (user or role), source IP where available, object identifier (for example, request ID), result (success or failure), and correlation identifier. CloudTrail records follow the service's standard record format. Audit records do not contain passwords, full payment data (not in scope), or complete government-issued identifier numbers. Notification email addresses may appear in request-handling logs and are treated as sensitive log fields.

### AU-6 Audit Record Review, Analysis, and Reporting — Partially implemented (S)

**Implementation statement.** GuardDuty and metric alarms notify the operations channel of high-severity findings and selected API anomalies. The ISSO reviews a weekly security log summary and a monthly privileged-access report. A formal documented review checklist exists. **Gap:** log retention in the hot analysis workspace is 30 days, while the organizational policy requires 90 days of readily analyzable security logs (see POA&M ARP-POAM-002). Cold archive exists but is not yet integrated into the standard review workflow.

### AU-12 Audit Record Generation — Implemented (S)

**Implementation statement.** Audit record generation is enabled on the application services, the load balancer access logs, CloudTrail, and the database audit extension for privileged SQL roles. Logging cannot be disabled by Clerk or Supervisor roles. Changes to logging configuration are themselves logged and restricted to System Administrator and Security Administrator roles.

---

## Configuration Management (CM)

### CM-2 Baseline Configuration — Implemented (S)

**Implementation statement.** The production baseline for ARP is defined in version-controlled infrastructure as code and a documented runtime baseline (container image family, required services, hardened settings). Staging is a separate but comparable baseline. Changes to the baseline follow change control (CM-3). The baseline inventory is reviewed at least quarterly.

### CM-3 Configuration Change Control — Implemented (S)

**Implementation statement.** Production changes are introduced through pull requests that require at least one reviewer who is not the author. Emergency changes are permitted under the documented emergency-change procedure and must be retroactively reviewed within two business days. Changes with security impact (identity, encryption, network exposure, logging) require ISSO review before promotion to production. Change records include rationale, risk notes, and rollback.

### CM-6 Configuration Settings — Implemented (S)

**Implementation statement.** Secure configuration settings include: TLS 1.2+ only; private subnets for compute and data; security groups with least-privilege ingress; object storage block-public-access; default encryption; and disabled unused services (for example, no public inbound SSH). Settings are expressed in infrastructure as code and in a short secure-configuration checklist used during reviews.

### CM-7 Least Functionality — Implemented (S)

**Implementation statement.** Application containers run only the services required for ARP. Unused ports are not published. Administrative interfaces are not exposed to the internet. Third-party libraries are reviewed as part of the build pipeline, and unused packages are not included in production images. The staging environment does not share IAM roles or data with production.

---

## Identification and Authentication (IA)

### IA-2 Identification and Authentication (Organizational Users) — Implemented (H)

**Implementation statement.** Organizational users (clerks, supervisors, administrators) are uniquely identified in the enterprise IdP and authenticate with MFA before assuming an ARP role. Shared logons are prohibited. Privileged AWS consoles and APIs also require MFA. Service-to-service authentication uses workload roles, not shared long-lived user keys, except for the documented break-glass user (ARP-POAM-001).

### IA-5 Authenticator Management — Partially implemented (H)

**Implementation statement.** Workforce authenticator policy is inherited from the enterprise IdP (password complexity, rotation guidance, MFA enrollment, and recovery). Constituent passwords must meet a documented complexity policy and are stored only as salted hashes by the customer identity service. API keys and cloud access keys for ARP are prohibited for human users; workload roles issue short-lived credentials. **Gap:** the break-glass IAM user still uses a long-lived access key as a backup to console login, which is not consistent with the authenticator policy (ARP-POAM-001).

### IA-8 Identification and Authentication (Non-Organizational Users) — Implemented (S)

**Implementation statement.** Constituents are unique users in the customer identity service. Registration requires email verification. MFA is required at sign-in. Password reset uses a time-limited, single-use token sent to the verified email address. Constituents are never assigned organizational administrative roles.

---

## Incident Response (IR)

### IR-4 Incident Handling — Implemented (H)

**Implementation statement.** Suspected incidents are handled according to the Acme Incident Response Plan. The on-call operations lead performs initial triage; the ISSO leads security analysis for incidents affecting ARP confidentiality, integrity, or availability. Handling includes detection, analysis, containment, eradication, recovery, and a lessons-learned note for medium and high incidents. Playbooks exist for credential compromise, suspected data exposure, ransomware-like encryption behavior, and service outage.

### IR-6 Incident Reporting — Implemented (H)

**Implementation statement.** Workforce users report suspected incidents through the internal security intake channel (email distribution list and ticketing queue in the fictional plan). The ISSO reports high and critical incidents to the ISSM and CIO within the timeframes in the Incident Response Plan (same business day for critical; 24 hours for high). If constituent personal data is reasonably believed to have been exposed, the privacy officer is engaged to determine notification obligations under the fictional organizational privacy policy. This sample does not prescribe a real statutory notification scheme.

### IR-8 Incident Response Plan — Implemented (H)

**Implementation statement.** A documented Incident Response Plan covers roles, contact paths, severity ratings, evidence handling, and external communication principles. The plan is reviewed annually. A tabletop exercise that includes ARP as a scenario is scheduled at least annually. The current plan version is recorded in the fictional policy library; the plan itself is not stored in this public repository.

---

## Risk Assessment (RA)

### RA-3 Risk Assessment — Implemented (S)

**Implementation statement.** The ISSO leads a qualitative risk assessment at least annually, and upon significant change (new region, new data type, major feature, or material control failure). Likelihood and impact are rated using the scale in [`risk-assessment-summary.md`](risk-assessment-summary.md). Results are briefed to the system owner and inform the POA&M and authorization package.

### RA-5 Vulnerability Monitoring and Scanning — Partially implemented (S)

**Implementation statement.** Weekly authenticated vulnerability scans cover the application runtime and supporting images. Dependency scanning runs in the CI pipeline on each change. Critical findings have a 15-day remediation objective; high findings have 30 days; medium findings have 90 days, unless a documented risk acceptance is approved. **Gap:** host configuration scanning against a STIG-style secure baseline is not yet consistently performed on the operations jump host image (ARP-POAM-004).

---

## System and Communications Protection (SC)

### SC-7 Boundary Protection — Implemented (S)

**Implementation statement.** ARP uses a dedicated VPC. Public subnets contain only the load balancer. Application and data tiers reside in private subnets without public IP assignment. Security groups and network access control lists restrict traffic to required flows. A web application firewall inspects inbound HTTP(S). Outbound traffic from application services is limited to required endpoints (identity, email, patching, logging). Administrative ingress from the internet to compute instances is denied.

### SC-8 Transmission Confidentiality and Integrity — Implemented (S)

**Implementation statement.** All external HTTP traffic is redirected to HTTPS. TLS 1.2 or higher is required on the load balancer and on connections to the database, object storage, and identity services. Internal service-to-service traffic within the VPC uses TLS where the platform supports it. Deprecated ciphers are disabled in the load balancer policy.

### SC-13 Cryptographic Protection — Implemented (S)

**Implementation statement.** Cryptographic protection uses platform-provided TLS and AWS Key Management Service (KMS) customer-managed keys for data at rest. Algorithms and modules are intended to be FIPS 140-3 validated modules as offered by the cloud service provider. Application-level password hashing is performed by the identity service using a modern slow hash (for example, bcrypt or Argon2). ARP application code does not implement custom cryptographic protocols.

### SC-28 Protection of Information at Rest — Partially implemented (S)

**Implementation statement.** Production databases and object storage buckets are encrypted at rest with a customer-managed KMS key. Automated backups of production inherit encryption. **Gap:** a non-production snapshot copy process can produce unencrypted snapshots, which violates the organizational encryption standard even though production data is not copied to that path by policy (ARP-POAM-003).

---

## System and Information Integrity (SI)

### SI-2 Flaw Remediation — Implemented (S)

**Implementation statement.** Flaws identified through scanning, dependency alerts, vendor advisories, or incident reviews are logged, prioritized by severity, and remediated on the timelines in RA-5. Production images are rebuilt rather than patched in place when feasible. Emergency out-of-band remediation is permitted for actively exploited vulnerabilities. Remediation status is reported in the monthly security package.

### SI-3 Malicious Code Protection — Implemented (H)

**Implementation statement.** CI runners and operations jump hosts run endpoint protection with current signatures and log findings to the central security channel. Uploaded constituent files are scanned before they are made available to clerks. Executable content is not an accepted records format in the default policy; blocked types are rejected at upload.

### SI-4 System Monitoring — Partially implemented (S)

**Implementation statement.** Monitoring includes application health metrics, load balancer logs, CloudTrail, GuardDuty, and selected CloudWatch alarms (authorization failures, KMS key disable attempts, security group changes, and GuardDuty high-severity findings). The ISSO receives a weekly digest. **Gap:** file-integrity / configuration-integrity monitoring on the operations jump host is planned but not deployed (ARP-POAM-005).

---

## Summary status

| Control | Title | Status | Inheritance |
| --- | --- | --- | --- |
| AC-2 | Account Management | Implemented | Hybrid |
| AC-3 | Access Enforcement | Implemented | System-specific |
| AC-6 | Least Privilege | Implemented | System-specific |
| AC-7 | Unsuccessful Logon Attempts | Implemented | System-specific |
| AC-17 | Remote Access | Implemented | Hybrid |
| AU-2 | Event Logging | Implemented | System-specific |
| AU-3 | Content of Audit Records | Implemented | System-specific |
| AU-6 | Audit Record Review, Analysis, and Reporting | Partially implemented | System-specific |
| AU-12 | Audit Record Generation | Implemented | System-specific |
| CM-2 | Baseline Configuration | Implemented | System-specific |
| CM-3 | Configuration Change Control | Implemented | System-specific |
| CM-6 | Configuration Settings | Implemented | System-specific |
| CM-7 | Least Functionality | Implemented | System-specific |
| IA-2 | Identification and Authentication (Organizational Users) | Implemented | Hybrid |
| IA-5 | Authenticator Management | Partially implemented | Hybrid |
| IA-8 | Identification and Authentication (Non-Organizational Users) | Implemented | System-specific |
| IR-4 | Incident Handling | Implemented | Hybrid |
| IR-6 | Incident Reporting | Implemented | Hybrid |
| IR-8 | Incident Response Plan | Implemented | Hybrid |
| RA-3 | Risk Assessment | Implemented | System-specific |
| RA-5 | Vulnerability Monitoring and Scanning | Partially implemented | System-specific |
| SC-7 | Boundary Protection | Implemented | System-specific |
| SC-8 | Transmission Confidentiality and Integrity | Implemented | System-specific |
| SC-13 | Cryptographic Protection | Implemented | System-specific |
| SC-28 | Protection of Information at Rest | Partially implemented | System-specific |
| SI-2 | Flaw Remediation | Implemented | System-specific |
| SI-3 | Malicious Code Protection | Implemented | Hybrid |
| SI-4 | System Monitoring | Partially implemented | System-specific |

**Counts in this subset:** 22 implemented, 6 partially implemented, 0 planned, 0 not applicable.

Related open items are in [`poam.csv`](poam.csv).

Views my own.
