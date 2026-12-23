# Exception Record — Template

Simulated portfolio document. Fictional content, created to demonstrate how a
documented departure from a control requirement is recorded, approved and reviewed.

An exception is a **time-limited, approved** departure from a stated requirement. An
undocumented departure is not an exception; it is a finding.

---

## Record

| Field | Value |
|---|---|
| Exception ID | EXC-YYYY-NN |
| Control reference | e.g. A.5.18 Access rights |
| Requirement being excepted | Quote the specific requirement, not the control title |
| Requested by | Name and role |
| Date requested | YYYY-MM-DD |
| Business reason | Why the requirement cannot be met now |
| Scope | Systems, accounts or records covered. State what is **not** covered |
| Risk if granted | Impact and likelihood, in the same terms as the risk register |
| Compensating controls | What reduces the risk while the exception is open, and who operates it |
| Evidence that compensating controls operate | Artefact reference |
| Approved by | Name and role. Must have authority for the risk level |
| Date approved | YYYY-MM-DD |
| **Expiry date** | YYYY-MM-DD — mandatory. An exception without an expiry is not an exception |
| Review frequency | e.g. monthly while open |
| Linked risk register entry | Risk ID |
| Status | Open / Extended / Closed / Withdrawn |
| Closure evidence | How the requirement was finally met, with artefact reference |

---

## Rules

1. **An expiry date is mandatory.** A departure with no end date is a permanent control gap and should be raised as a finding instead.
2. **The approver must be able to accept the risk.** If the risk exceeds their authority, it escalates.
3. **Compensating controls are evidenced, not asserted.** A stated intention to monitor is not a compensating control.
4. **Extension is a new decision.** Extending an exception requires the same approval as granting it, with a written reason for the extension.
5. **Closure requires evidence** that the original requirement is now met — not simply that the exception expired.
6. **Every open exception appears in the risk register** and in the period status report.

---

## Worked example

| Field | Value |
|---|---|
| Exception ID | EXC-2026-03 |
| Control reference | A.5.18 Access rights |
| Requirement being excepted | Quarterly access recertification for the legacy reporting application |
| Requested by | Application Owner, Finance Systems |
| Date requested | 2026-02-10 |
| Business reason | The legacy application cannot export an entitlement report; a manual extract takes two weeks of effort per cycle. Replacement is scheduled for Q4 2026. |
| Scope | Legacy reporting application only (14 named accounts). Does not cover the replacement platform or any other Finance system. |
| Risk if granted | Moderate. Stale entitlements may persist for up to two additional quarters. Read-only application; no payment or master-data change capability. |
| Compensating controls | Monthly review of the 14 accounts against the HR active-employee list, performed by the Application Owner. All accounts restricted to read-only. |
| Evidence that compensating controls operate | Monthly review records retained under 04-control-evidence |
| Approved by | Security Manager |
| Date approved | 2026-02-14 |
| Expiry date | 2026-12-31 |
| Review frequency | Monthly while open |
| Linked risk register entry | R-07 |
| Status | Open |
| Closure evidence | Pending — closure requires the first completed recertification cycle on the replacement platform |
