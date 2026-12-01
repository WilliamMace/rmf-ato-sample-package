# Risk Assessment Summary — Acme Records Portal (ARP-AWS-001)

**System:** Acme Records Portal (fictional)  
**Assessment date:** 1 December 2026  
**Assessor:** ISSO (fictional: Priya Shah)  
**Method:** Qualitative (likelihood × impact)  
**Scope:** Authorization boundary in the System Security Plan  

This is a synthetic risk assessment for a portfolio sample. It does not describe real threats to a real organization.

## 1. Method

Each risk is rated on a three-point scale for **likelihood** (Low, Moderate, High) and **impact** (Low, Moderate, High). Residual risk assumes current and planned controls in the SSP and POA&M.

| Likelihood | Meaning |
| --- | --- |
| Low | Unlikely in the next year under current conditions |
| Moderate | Plausible in the next year |
| High | Expected or frequently observed in comparable environments |

| Impact | Meaning (for this moderate civic portal) |
| --- | --- |
| Low | Limited disruption or limited exposure of already-public information |
| Moderate | Exposure of constituent or workforce personal data, or a significant service disruption |
| High | Widespread personal-data exposure, loss of integrity of official request records, or prolonged public-service outage |

**Risk combination (qualitative):**

|  | Impact Low | Impact Moderate | Impact High |
| --- | --- | --- | --- |
| Likelihood Low | Low | Low | Moderate |
| Likelihood Moderate | Low | Moderate | High |
| Likelihood High | Moderate | High | High |

Risks rated High require a near-term POA&M or a documented owner acceptance. Moderate risks are scheduled. Low risks are tracked or accepted with routine monitoring.

## 2. Assumptions and limitations

- The threat model is an external, unauthenticated adversary; a malicious or negligent insider with a Clerk role; and opportunistic misuse of overly privileged cloud credentials.
- Physical data-center risk is inherited from the commercial cloud provider and is not assessed in detail here.
- This assessment used the documented design and the synthetic POA&M, not a live penetration test or a complete 800-53 assessment.
- No real scan data, real account identifiers, or real incident records were used.

## 3. Risk register (summary)

| ID | Risk | Threat / scenario | Existing controls | Likelihood | Impact | Residual risk | Treatment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ARP-R-01 | Compromise of the emergency (break-glass) cloud credential | Stolen or leaked long-lived access key; no MFA on the emergency user | Narrow IAM policy; last-used alerting; limited personnel knowledge of the procedure | Moderate | High | High | Reduce — ARP-POAM-001 (enforce MFA, retire access key) |
| ARP-R-02 | Delayed investigation because hot logs expire at 30 days | Security event discovered late; analyst cannot search 31–90 day window without a slow archive restore | Cold archive exists; CloudTrail enabled; weekly reviews | Moderate | Moderate | Moderate | Reduce — ARP-POAM-002 (90-day hot retention). Currently delayed. |
| ARP-R-03 | Unencrypted snapshot of non-production data, or policy bypass that copies production data into that job | Misconfiguration or unsanctioned copy | Production encryption with CMK; policy against production copies; private accounts | Low | Moderate | Low | Reduce — ARP-POAM-003 (enforce snapshot encryption and detection) |
| ARP-R-04 | Credential stuffing or account takeover of a constituent account | Password reuse; phishing | MFA required; lockout after failed attempts; email verification | Low | Moderate | Low | Accept and monitor (IA-2 / IA-8 / AC-7 in place) |
| ARP-R-05 | Unauthorized clerk access to another constituent's request | Role-mapping error or missing object-level check | Application access enforcement; audit logs; role recertification | Low | Moderate | Low | Monitor — include object-level access tests in annual review |
| ARP-R-06 | Known vulnerability in an application dependency remains unpatched past policy | Scanner gap or fail-open pipeline | CI dependency scanning (fail-closed after ARP-POAM-006); weekly scans; SI-2 timelines | Low | Moderate | Low | Monitor — closed historical item; keep fail-closed |
| ARP-R-07 | Configuration drift on the operations jump host | Unapproved package or listening service | Limited use, patching, planned STIG-style scan and integrity monitoring | Moderate | Low | Low | Reduce — ARP-POAM-004 and ARP-POAM-005 |
| ARP-R-08 | Denial of service against the public portal | Volumetric or application-layer attack | WAF, managed load balancer, standard DDoS protections, private data tier | Moderate | Moderate | Moderate | Accept for 12 months with current protections; revisit if abuse increases |
| ARP-R-09 | Accidental exposure of a records bucket or object | Public ACL or policy error | Block public access; private buckets; change control; weekly exposure checks | Low | Moderate | Low | Monitor |
| ARP-R-10 | Insider misuse of Clerk export functions | Excess download of constituent contact data | Role design, audit of exports, supervisor review | Low | Moderate | Low | Monitor — export events in weekly AU-6 review |

## 4. Overall residual risk

After considering implemented controls and the open POA&M, the **overall residual risk for this fictional moderate system is Moderate**. The principal driver of elevated residual risk is ARP-R-01 (break-glass credential), which is scheduled for completion on 15 December 2026 in the sample narrative. Until that item closes, the ISSO would recommend that the system owner treat it as the priority authorization condition.

ARP-R-02 remains a Moderate process risk because the remediation is delayed. ARP-R-08 is a Moderate service-availability risk accepted for a defined period.

## 5. Recommendations (sample)

1. Complete ARP-POAM-001 before any authorization decision in this narrative.
2. Fund and close the 90-day log-retention gap (ARP-POAM-002) and test archive restore.
3. Keep production encryption and public-access guardrails under weekly automated check.
4. Reassess ARP-R-08 if the service becomes a more prominent public target.
5. Repeat this assessment after the break-glass control is changed, and at least annually.

## 6. Record of review

| Version | Date | Notes |
| --- | --- | --- |
| 1.0 | 1 December 2026 | Initial portfolio sample |

Views my own.
