### 10.3 Regulatory Period Checks

PAS-3 must be filed within 15 days of the date of allotment under Section 42 of the Companies Act 2013. If the extracted date of allotment and the PDF creation date or filing date suggest a breach of this window, generate a `REGULATORY_PERIOD_BREACH` flag at HIGH severity.

PAS-5 date must precede PAS-3 date for the same allotment event. If both are classified and linked, verify temporal ordering. If PAS-5 date is after PAS-3 date, generate `TEMPORAL_ORDERING_VIOLATION` flag.
