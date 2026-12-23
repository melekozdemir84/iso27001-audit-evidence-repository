# Evidence Validation Checklist

Simulated portfolio document. Fictional content, created to demonstrate how submitted
evidence is checked before a control is concluded on.

This checklist is applied to **every piece of evidence** received against a control,
before the reviewer records a conclusion. It operationalises the evidence quality rules
in the repository README.

---

## How to use

One pass per artefact. Record the artefact reference, the control it supports, and the
reviewer. Any **No** stops the conclusion: either request better evidence, or record a
finding. A conclusion is never reached on an artefact that failed a gate.

| Field | Value |
|---|---|
| Control reference | |
| Artefact reference / filename | |
| Evidence type | Design / Operating |
| Date received | |
| Reviewer | |
| Conclusion | Accepted / Rejected / Accepted with finding |

---

## 1. Relevant

- [ ] The artefact supports **this** control, not an adjacent one.
- [ ] It answers the specific control objective, not the general subject area.
- [ ] If it is offered against more than one control, the part that applies to each is identified.

## 2. Complete

- [ ] The full artefact is provided, not an extract or a screenshot of one screen.
- [ ] Every field the reviewer needs is populated.
- [ ] Where a population was sampled, the sampling basis and the population size are stated.
- [ ] Rejected or exception cases are included, not only successful ones.

## 3. Accurate

- [ ] Figures, counts and dates in the artefact agree with the system it came from.
- [ ] The artefact agrees with other evidence already accepted for this control.
- [ ] Any discrepancy is explained in writing, not left to inference.

## 4. Authorised

- [ ] The approver is named and had the authority to approve.
- [ ] The approval is recorded, not verbal or implied.
- [ ] The approver is not the same person as the requester, where segregation applies.

## 5. Current

- [ ] The artefact falls inside the period under review.
- [ ] A policy or procedure is the version in force during that period.
- [ ] Evidence older than the review period is accepted only with a documented reason.

## 6. Traceable to source

- [ ] The originating system or record is identified.
- [ ] The artefact can be reproduced from that source if challenged.
- [ ] Extraction date, extractor and filter criteria are recorded.
- [ ] Where a conclusion cites a sample, **the sample itself is retained as a file**, not only described in prose.

## 7. Sufficient to support the conclusion

- [ ] Design evidence shows the control is **defined**; operating evidence shows it **ran**.
- [ ] Both are present where the control requires both.
- [ ] The evidence demonstrates operation **across the period**, not on a single date.
- [ ] A control owner or vendor statement is **not** accepted as proof that a control operated.

---

## Common reasons evidence is rejected

| Reason | What to request instead |
|---|---|
| Screenshot of a configuration page with no date or system identifier | Export with timestamp and source system |
| Policy provided as proof the control operated | Operating evidence: tickets, logs, review records |
| "Confirmed complete" email from the owner | The underlying record showing it was completed |
| Sample results with no population | Population count and the sampling method |
| Evidence dated after the review period | Evidence from within the period |
| A conclusion citing a sample that is not attached | The sample file itself |

---

## Reviewer note

The most frequent failure in practice is not a missing control. It is a control that
operates correctly but cannot be shown to have operated. Evidence is prepared for a
reader who was not present and who will not take the reviewer's word for it.
