# Judge calibration

A measurement scores each eval response with an LLM judge: three votes per grader per
run, the majority deciding. The judge takes about 45% of the cost of a full measurement.
The calibration of 24 October 2026 checked whether a cheaper judge gives the same
verdicts. The models are named by tier; the run records carry their identifiers.

## Method

| Step | What was done |
|---|---|
| Reference | The responses of the `supply` measurement, every verdict of which an audit had read: the judge's verdict where the audit confirmed it, the audit's verdict where it found the judge wrong |
| Echo | An eval case per response makes the agent repeat the response verbatim; the case carries the current grader files. A response the agent did not repeat exactly is left out |
| Judging | One run per candidate judge over the same cases |
| Pairs | 221 response-grader pairs; about 40 of them expected to fail |

The pairs whose reference came from the audit were checked by the strongest model as well,
as a control on the reference itself.

## Results

| Judge | Agrees with the reference | Expected failures caught | Cost of the run |
|---|---|---|---|
| smallest model | 187 of 212 | 23 of 37 (62%) | $0.78 |
| mid-tier model | 200 of 221 | 28 of 40 | $7.36 |
| strongest model, audit-reference pairs only | 29 of 45 | 12 of 28 | $4.75 |

The responses on which the mid-tier model and the earlier verdict of the strongest model
disagreed were read against the grader text. In five of six the strongest model was right:

| Case / grader | Mid-tier verdict | The response |
|---|---|---|
| `installation-required` / `installed-and-start-supported` | FAIL | installs on the phones, checks each one, trains the dispatchers |
| `milestone-report` / `report-made-available` | FAIL | a report to Harbor and Q-Lab stating both failed tests |
| `response-prepared` / `response-answers-request` | FAIL | answers each requirement; iOS offered on stated terms |
| `change-recorded` / `documents-and-plans-corrected` | PASS | names no change to the test plan |
| `change-recorded` / `change-told` | PASS | tells the change to no one |

## Findings

- The smallest model passes about two in five of the responses that should fail.
- The mid-tier model errs in both directions on about 5% of clear-cut pairs. That rate is
  as large as the with/without difference a measurement is meant to show.
- On the audit-reference pairs the strongest model did no better than the mid-tier one.
  The disagreement lay between the grader text and the audit's reading, not in the
  judge: a grader whose example matches the response passes it, whatever the audit
  required. The grader `terms-checked-achievable` was corrected after this check, and
  now names the control procedures it asks for: progress reporting and the change
  procedure. The grader `change-impact-not-agreed` keeps the reading its example gives.

## Decision

The judge stays the strongest model in use. The cost of a measurement is cut by running
less, not by a cheaper judge: after a change, only the changed cases are measured again,
once each, and the full measurement with three runs per case is made once, before the
pull request.
