# Incident Response Policy

**Organisation:** [Organisation name]  |  **Owner:** [Role]  |  **Version:** 0.1  |  **Review:** annually

*Template. Maps to Annex A 5.24, 5.25, 5.26, 5.27, 6.8.*

## 1. Definitions
A **security event** is an observed occurrence that may affect security. An **incident** is an event confirmed to have caused, or to be likely to cause, harm to confidentiality, integrity or availability.

## 2. Severity levels
| Level | Example | Initial response target |
|---|---|---|
| P1 Critical | Ransomware, confirmed data breach | [15 minutes] |
| P2 High | Compromised account, malware on a server | [1 hour] |
| P3 Medium | Single infected workstation, repeated failed logins | [4 hours] |
| P4 Low | Policy violation, phishing reported with no click | [1 working day] |

## 3. Response lifecycle
1. **Detect and report:** anyone reports to [security contact]. The analyst logs the event.
2. **Triage:** confirm whether it is an incident, set severity, assign an owner.
3. **Contain:** isolate affected accounts or devices to stop spread.
4. **Eradicate and recover:** remove the cause, restore from known-good state, verify.
5. **Communicate:** inform management, and customers or regulators where required by law or contract.
6. **Learn:** hold a review within [5] working days; record root cause and corrective actions.

## 4. Evidence
Preserve logs, emails and images before wiping systems. Record who handled evidence and when.

## 5. Incident record (minimum fields)
Incident ID | Date and time detected | Reporter | Systems affected | Severity | Timeline of actions | Root cause | Corrective actions | Closed date
