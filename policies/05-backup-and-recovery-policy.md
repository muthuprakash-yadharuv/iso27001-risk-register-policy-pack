# Backup and Recovery Policy

**Organisation:** [Organisation name]  |  **Owner:** [Role]  |  **Version:** 0.1  |  **Review:** annually

*Template. Maps to Annex A 8.13, 5.29, 5.30.*

## 1. Requirements
| Item | Requirement |
|---|---|
| Scope | Production databases, source code, file servers, configuration |
| Frequency | Daily incremental, weekly full [adjust to business need] |
| Retention | [30] days online, [12] months archived |
| Location | At least one copy stored offsite or in a separate account |
| Protection | Encrypted; backup credentials separate from production; immutable copy where possible |

## 2. Recovery objectives
| System | RTO (restore within) | RPO (max data loss) |
|---|---|---|
| Production web application | [4 hours] | [24 hours] |
| Customer database | [4 hours] | [1 hour] |
| File and email | [8 hours] | [24 hours] |

## 3. Testing
- Restore a sample from each system at least [quarterly].
- Record date, system, result and time taken. Fix any failure and retest.

## 4. Monitoring
Failed backup jobs raise an alert and are fixed within [1 working day].
