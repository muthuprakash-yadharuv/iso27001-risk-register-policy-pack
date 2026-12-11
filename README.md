# ISO 27001 Risk Register and Policy Pack

A learning and portfolio project: a working **risk register**, **Annex A control mapping** and **policy templates** aligned to ISO/IEC 27001:2022, using a fictional 50-person IT services company as the example.

> All organisation data in this repo is illustrative. It is not a certified ISMS or legal advice.

## What is inside

| File | Description |
|---|---|
| `ISO27001_Risk_Register.xlsx` | Workbook with Dashboard, Settings, Assets, Risk Register and Control Mapping sheets |
| `policies/01-information-security-policy.md` | Top-level policy (Annex A 5.1) |
| `policies/02-access-control-policy.md` | Joiner / mover / leaver, MFA, privileged access |
| `policies/03-acceptable-use-policy.md` | Devices, BYOD, email, remote working |
| `policies/04-incident-response-policy.md` | Severity levels and response lifecycle |
| `policies/05-backup-and-recovery-policy.md` | Backup, RTO / RPO and restore testing |

## How the workbook works

- **Assets:** 12 sample assets with owner, classification and C / I / A values.
- **Risk Register:** 17 sample risks. Score = Likelihood (1-5) x Impact (1-5). Ratings (Low / Medium / High / Critical) come from thresholds on the **Settings** sheet.
- **Treatment:** each risk has a treatment option, mapped Annex A controls, a planned action and a target residual score.
- **Risk appetite:** a setting (default 9) flags risks whose target residual score is still too high. In the sample, one risk (R02) remains above appetite on purpose.
- **Control Mapping:** 44 Annex A controls with applicability, justification, status, and a live count of how many risks each control addresses.
- **Dashboard:** counts by rating, inherent and target residual 5x5 heatmaps, and a chart.

All scores, ratings and counts are formulas, so changing a likelihood, an impact or a threshold updates everything.

## Use it for your own organisation

1. Replace the sample assets on **Assets**.
2. Replace the sample risks on **Risk Register** (blue cells are inputs, black are formulas).
3. List Annex A control IDs as comma-separated values, for example `5.15, 8.5`.
4. Update applicability and status on **Control Mapping**.
5. Adapt the policies in `policies/` and replace every `[bracketed]` value.

## Limitations

- The control mapping covers 44 of the 93 Annex A controls. A real Statement of Applicability must address all 93.
- Risk methods vary. Clause 6.1.2 requires you to define and document your own criteria.
- Policy templates need review by someone responsible for your organisation's legal and contractual duties.

## License

MIT
