## 19. Open Risks & Mitigations

**Risk: LLM API unavailability during a critical batch processing window**

Mitigation: Async retry with exponential backoff. If LLM API is unavailable for more than 5 minutes, batch processing pauses and the user is notified. Documents already processed retain their results. The batch resumes from the last successful stage when the API recovers. SLA clock pauses during API outage.

**Risk: Prompt degradation as MCA filing formats evolve**

MCA periodically updates form formats and guidance. CA firms change their document templates. The confidence distribution monitoring is the early warning signal. Monthly prompt review sessions are the response mechanism. The versioned prompt architecture means a calibrated rollback is always available if a prompt update degrades accuracy.

**Risk: High reviewer queue volume overwhelming the compliance team**

If the review queue grows faster than reviewer throughput — due to a bad batch or under-calibrated confidence thresholds — downstream consumers are blocked. Mitigation: the confidence threshold is a tunable parameter. If queue volume is consistently high, lower the threshold to reduce queue size. The tradeoff — lower threshold means more documents bypassing review with lower average confidence — must be made explicitly by the compliance team, not automatically by engineering.

**Risk: A wrong link persists through human review undetected**

A reviewer confirms a wrong parent-child link because the system presented it with high confidence and the reviewer didn't check the source documents closely. Mitigation: HIGH severity validation flags are mandatory escalation, not optional review. Arithmetic reconciliation catches a large class of wrong links automatically. Reviewer calibration seeding catches reviewers who are confirming without checking. No system design fully prevents this — the audit trail, dual source attribution, and reviewer accountability are the practical mitigations.

**Risk: Scoped document types appearing in a production batch**

A batch containing FEMA documents or Hindi-language filings. Mitigation: documents that the classification system cannot classify with confidence above 0.50 under any in-scope type generate a `UNSUPPORTED_DOCUMENT_TYPE` flag and route to the manual queue. They are not silently misclassified. The batch report shows the count of unsupported documents and their filenames, prompting the uploader to re-examine what they submitted.

**Risk: The same allotment event generating two PAS-3 filings — an original and an amended version**

This is a real MCA scenario. Mitigation: the `NEAR_DUPLICATE_CONFLICT` detection in Stage 1 catches this at the content similarity level. The reviewer sees both documents side by side with differing fields highlighted. Standard operating procedure for this case — which document is authoritative — must be documented in the annotation guide. The system surfaces it. The human decides.
