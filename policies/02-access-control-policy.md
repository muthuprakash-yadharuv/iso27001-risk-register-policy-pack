# Access Control Policy

**Organisation:** [Organisation name]  |  **Owner:** [Role]  |  **Version:** 0.1  |  **Review:** annually

*Template. Maps to Annex A 5.15, 5.16, 5.17, 5.18, 8.2, 8.5.*

## 1. Principles
- **Least privilege:** users get only the access their role needs.
- **Need to know:** access to Confidential information is approved by the asset owner.
- **Individual accountability:** no shared accounts. Each user has a unique ID.

## 2. Joiners, movers and leavers
| Event | Requirement |
|---|---|
| Joiner | Access requested by the manager and approved by the asset owner |
| Mover | Previous access removed within [5] working days; new access approved |
| Leaver | All access disabled on or before the last working day |

## 3. Authentication
- Passphrases of at least [14] characters; no reuse across systems.
- Multi-factor authentication (MFA) is required for email, remote access, cloud consoles and all administrator accounts.
- Credentials are stored only in the approved password manager. Secrets must not be placed in source code.

## 4. Privileged access
- Administrator rights use separate named accounts, not day-to-day accounts.
- Privileged activity is logged and reviewed [monthly].

## 5. Review
Asset owners review user access to their systems every [quarter]. Findings and removals are recorded.
