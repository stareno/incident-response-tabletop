# Malware Incident Response Tabletop

**Author:** Moataz Mostafa Ali Ibrahim | **TechBiz SOC training - Task 16** | 20 November 2026

A written tabletop exercise applying incident-response decisions to a fictional malware scenario. No malware was executed and no endpoint isolation, eradication or recovery was performed.

## Scenario and method

The exercise introduces an employee opening `Invoice_Review.xlsm`, followed by an alert describing Excel spawning PowerShell and an outbound connection to `updates.invoice-check.example`. These are fictional inputs, not collected telemetry. The `.example` domain is a documentation placeholder.

I structured a response around preparation, detection and analysis, containment, eradication, recovery, and lessons learned. The report distinguishes short-term isolation from longer-term continuity measures, preserves evidence before destructive changes, and defines L1-to-L2 escalation and recovery approval gates.

## Deliverables

- [Full report and training evidence](reports/Incident-Response-Tabletop.pdf)
- [Searchable report text](reports/Incident-Response-Tabletop.txt)

## Decisions practiced

- Preserve email, process and network evidence, including original timestamps and timezones.
- Validate suspicious Office-to-script activity with context rather than process names alone.
- Apply containment only under approved authority and verify its outcome.
- Escalate credible execution and unclear scope without waiting for proof of exfiltration.
- Separate proposed actions from completed actions; require verified remediation before recovery.

## Framework and limitations

The six teaching stages follow the assignment. The report explains their relationship to the four lifecycle groups in historical NIST SP 800-61 Rev. 2 and notes its replacement by Rev. 3. This is not presented as the current NIST phase taxonomy.

TryHackMe Introduction to SIEM evidence records an earlier room completion reused for the assignment. Relative scenario times are fictional and do not measure response performance.

## Provenance

The report includes references, evidence limitations and disclosure of AI assistance with organization and terminology. Third-party screenshots and platform content retain their original ownership. No live incident, employer system or production response is claimed.
