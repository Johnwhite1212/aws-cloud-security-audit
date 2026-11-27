# AWS Cloud Security Assessment

## Project Overview

This project demonstrates a simulated Governance, Risk, and Compliance (GRC) and cloud security assessment of a fictional organization's assumed AWS environment.

The assessment evaluates 41 internal security controls, documents 20 simulated security findings, analyzes associated risks, develops remediation recommendations, and maps selected findings to the NIST Cybersecurity Framework (CSF) 2.0.

The assessment uses security guidance informed by the CIS Amazon Web Services Foundations Benchmark.

**Important:** This is an independent portfolio simulation. It is not an official CIS assessment, compliance certification, or audit of a production AWS environment.

## Project Objectives

- Evaluate selected AWS cloud security practices.
- Assess identity and access management controls.
- Review logging, monitoring, and data protection requirements.
- Identify potential cloud security weaknesses.
- Document security findings and business impacts.
- Perform risk scoring and risk treatment planning.
- Develop remediation recommendations.
- Map selected findings to NIST CSF 2.0.
- Demonstrate professional GRC assessment documentation.

## Assessment Scope

The assessment includes 41 internal controls across six security domains.

| Security Domain | Controls |
|---|---:|
| Identity and Access Management | 15 |
| Logging and Monitoring | 10 |
| Storage and Data Protection | 5 |
| Network Security | 4 |
| Security Operations | 4 |
| Backup and Recovery | 3 |
| **Total** | **41** |

The first 34 controls address AWS security areas informed by CIS benchmark subject matter. Exact CIS recommendation-level mappings have not been independently verified.

The remaining seven controls are supplemental security practices.

Internal control IDs (CTRL-001 through CTRL-041) are project tracking identifiers and are not official CIS recommendation numbers.

## Framework References

### CIS Amazon Web Services Foundations Benchmark

CIS AWS security guidance informs selected assessment areas, including identity management, logging, storage security, and network configuration.

This project does not claim verified coverage of every CIS recommendation or formal CIS benchmark compliance.

### NIST Cybersecurity Framework 2.0

Selected findings are mapped to relevant NIST CSF 2.0 functions and categories to demonstrate the relationship between technical security concerns and broader cybersecurity risk management.

These mappings are analytical project work, not a certification or independent determination of NIST compliance.

## Project Structure

```text
aws-cloud-security-audit/
|
|-- README.md
|
|-- docs/
|   |-- audit-scope.md
|   |-- cloud-environment-description.md
|
|-- assessments/
|   |-- control-assessment.csv
|   |-- evidence-tracker.csv
|   |-- security-findings.csv
|   |-- risk-register.csv
|   |-- remediation-plan.csv
|   |-- nist-mapping.csv
|
|-- reports/
|   |-- executive-summary.md
|   |-- audit-report.md
|
|-- screenshots/
```

## Assessment Results

### Control Assessment

| Assessment Status | Count |
|---|---:|
| Compliant | 6 |
| Partially Compliant | 12 |
| Noncompliant | 23 |
| **Total** | **41** |

### Security Findings and Risk Assessment

The assessment documents 20 simulated security findings and 20 associated risks.

| Risk Level | Count | Percentage |
|---|---:|---:|
| Critical | 7 | 35% |
| High | 11 | 55% |
| Moderate | 2 | 10% |
| Low | 0 | 0% |
| **Total** | **20** | **100%** |

### Remediation Planning

The project includes 20 proposed remediation actions associated with the identified findings and risks.

| Remediation Priority | Count |
|---|---:|
| Critical | 7 |
| High | 11 |
| Moderate | 2 |
| Low | 0 |
| **Total** | **20** |

All remediation actions are marked **Planned - Not Implemented**, and validation remains **Pending**. These are proposed actions, not completed security improvements.

### Assessment Deliverables

- 41 internal control assessment records.
- 41 simulated evidence tracking records.
- 20 simulated security findings.
- 20 associated risk register entries.
- 20 proposed remediation actions.
- 20 NIST CSF mapping records.
- Executive summary.
- Detailed audit report.

## Risk Assessment Methodology

Risk scores are calculated using:

**Risk Score = Likelihood x Impact**

| Score | Risk Level |
|---|---|
| 1-4 | Low |
| 5-9 | Moderate |
| 10-16 | High |
| 17-25 | Critical |

Each risk includes a proposed treatment strategy and a target residual risk level.

Residual risk targets are proposed objectives, not measured results after completed remediation.

## Key Security Areas

The assessment addresses:

- Root account and privileged IAM security.
- Multi-factor authentication.
- IAM permissions and least privilege.
- Access key management.
- AWS CloudTrail logging.
- CloudWatch monitoring and alerting.
- Amazon S3 security and encryption.
- Network security group configuration.
- Incident response and vulnerability management.
- Backup protection and recovery readiness.

## Tools and Technologies

- Amazon Web Services (AWS) security concepts.
- CIS AWS Foundations Benchmark security guidance.
- NIST Cybersecurity Framework 2.0.
- Microsoft Excel-compatible CSV assessment records.
- PowerShell for data validation and assessment checks.
- Git and GitHub for project version control and portfolio publication.
- Markdown for technical and audit documentation.

## Assessment Limitations

This project is a simulated portfolio exercise.

- No production AWS account was audited.
- No live AWS evidence was collected.
- All evidence records are marked `Simulated - Not Collected`.
- Control assessment statuses are hypothetical.
- Findings and risks are illustrative.
- Remediation actions are proposed and have not been implemented.
- Exact CIS recommendation-level mappings have not been independently verified.
- No formal compliance determination or certification is claimed.

## Professional Skills Demonstrated

This project demonstrates foundational skills in:

- Cloud security control assessment.
- Governance, Risk, and Compliance (GRC).
- Security findings documentation.
- Risk identification and scoring.
- Evidence tracking.
- Remediation planning.
- Framework mapping.
- Audit reporting.
- Technical documentation.
- PowerShell-based CSV validation.

## Conclusion

This project demonstrates how cloud security concerns can be evaluated, documented, prioritized, and translated into actionable remediation recommendations.

It represents a practical portfolio example of the work performed in entry-level GRC, cloud security compliance, and security analyst roles.