# Acme Records Portal — Sample RMF Authorization Package

This repository is a **fictional, fully synthetic** sample authorization package for a made-up cloud application called the **Acme Records Portal (ARP)**. It is a portfolio artifact that shows how I organize and write Risk Management Framework (RMF) documentation for a moderate-impact system.

It is **not** an authorization package for any real system, organization, or employer. All organization names, people, system identifiers, IP ranges, account IDs, findings, and dates are invented for demonstration.

## Purpose

Hiring managers and technical reviewers can use this package to see:

- How I structure a System Security Plan (SSP) for a cloud-hosted application
- How I map a meaningful subset of [NIST SP 800-53 Revision 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) controls (moderate baseline) to concrete implementation statements
- How I track residual risk in a Plan of Action and Milestones (POA&M)
- How I would describe continuous monitoring and a qualitative risk assessment

The intended audience is reviewers considering ISSO, cloud GRC, or federal cyber-risk roles. The package follows the spirit of [NIST SP 800-37 Revision 2](https://csrc.nist.gov/publications/detail/sp/800-37/rev-2/final) (RMF) and the control language of SP 800-53 Rev. 5. It is **not** a complete moderate baseline, a FedRAMP package, or an official agency template.

## Fictional system at a glance

| Field | Value (synthetic) |
| --- | --- |
| System name | Acme Records Portal (ARP) |
| System identifier | ARP-AWS-001 |
| Owning organization | Acme Civic Services (fictional) |
| Cloud environment | Amazon Web Services, commercial regions `us-east-1` and `us-west-2` |
| System type | Web application (public records request portal) |
| FIPS 199 impact | Moderate (confidentiality, integrity, and availability) |
| Control baseline | NIST SP 800-53 Rev. 5, moderate — **subset of 28 controls** in this sample |
| Data types | Publicly releasable civic records metadata; workforce and constituent account data (name, work email, request identifiers). No payment card data. No Controlled Unclassified Information (CUI) is in scope for this fictional system. |
| Authorization status (story) | Initial authorization in progress; several POA&M items remain open |

## Framework and method

1. **Categorize** the system (FIPS 199 / SP 800-60 style impact analysis) — documented in the SSP.
2. **Select** a moderate baseline, then document a representative control subset in the implementation matrix.
3. **Implement** controls in a commercial AWS architecture (identity provider, VPC, encryption, logging). Implementation statements describe the *intended* design of this fictional system.
4. **Assess** residual risk in the risk assessment summary and POA&M.
5. **Authorize** is out of scope; this is a sample package, not a real authorization decision.
6. **Monitor** through the continuous monitoring plan (reviews, scans, metrics, and reporting cadence).

## Repository structure

```
rmf-ato-sample-package/
├── README.md
├── LICENSE
├── .gitignore
├── artifacts/                      # Placeholder for exported PDFs or reviewer notes
│   └── README.md
└── docs/
    ├── system-security-plan.md     # SSP for the fictional Acme Records Portal
    ├── control-implementation-matrix.md
    ├── poam.md                     # POA&M narrative and instructions
    ├── poam.csv                    # Machine-readable POA&M register
    ├── continuous-monitoring-plan.md
    └── risk-assessment-summary.md
```

## What this sample does not include

- Any content from a real government, military, or employer system
- Controlled Unclassified Information (CUI), classified information, or operational details
- A complete 800-53 moderate baseline (hundreds of controls and enhancements)
- Live scan results, real cloud account identifiers, or production evidence
- Legal advice, an authorization recommendation, or a claim that this package would be accepted by any authorizing official

## How to review

Start with `docs/system-security-plan.md`, then the control implementation matrix, the POA&M, the risk assessment summary, and the continuous monitoring plan. The CSV in `docs/poam.csv` is intended to be opened in a spreadsheet or ingested by simple tracking scripts (see [`Security-Scripts/python/grc-automation`](https://github.com/WilliamMace/Security-Scripts/tree/main/python/grc-automation)).

## License

This sample package is released under the MIT License. NIST publications referenced here are public standards; this repository is not endorsed by NIST, Amazon Web Services, or any agency.

Views my own.
