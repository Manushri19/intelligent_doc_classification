### 12.3 Reviewer Training

An annotation guide is written and reviewed by the compliance team before the first reviewer is onboarded. The guide contains:

For every document type: one clear positive example and one edge case example. The discriminating signals a human uses to distinguish it from the most commonly confused type.

For linking decisions: explicit criteria — "if you can find the CIN and allotment date in the attachment and they match the parent, confirm. If you can only find one of the two, flag as uncertain."

For validation flags: guidance on when a discrepancy is a data entry error in the original filing versus a system extraction error. These require different remediation paths.

The annotation guide is a living document, versioned in git alongside the system code. Every time a novel edge case appears in production that isn't covered, the guide is updated.
