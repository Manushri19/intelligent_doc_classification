### 12.4 Inter-Reviewer Consistency and Drift

When two reviewers make different decisions on the same document — possible during overlapping shifts or escalation handling — the disagreement is flagged automatically. For LOW severity document types, majority rules. For HIGH severity validation flags on PAS-3 or SH-7, escalation to a senior compliance reviewer is mandatory.

Weekly calibration check: a small set of documents with known correct answers, drawn from the confirmed historical corpus, are seeded invisibly into every reviewer's queue each week. If a reviewer's accuracy on calibration documents drops below 92%, a recalibration session is scheduled. This is standard annotation quality practice and is necessary here because reviewer fatigue and drift are real and because the downstream consequences of wrong reviewer decisions are significant.

All reviewer decisions feed back into the prompt improvement cycle. Every human correction is a labeled data point. Monthly prompt review sessions use the accumulated corrections from the previous month to identify patterns in system errors.

---
