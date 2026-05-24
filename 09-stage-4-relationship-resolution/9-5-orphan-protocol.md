### 9.5 Orphan Protocol

Documents that exit Pass 2 without a confirmed parent are orphans. They are not errors. In a correctly operating system, the expected orphan rate is 3-8% per batch. Orphan rate above 15% is a systemic signal — wrong batch boundary, missing documents from the upload, or a classification error inflating the orphan pool. Alert on this threshold.

Every orphan record is explicit:

```json
{
  "doc_id": "...",
  "classified_type": "List-of-Allottees",
  "orphan_reason": "No PAS-3 found with CIN U72900MH2018PTC123456 and date range 2023-08-01 to 2023-08-31",
  "candidate_parents_considered": [
    {
      "doc_id": "...",
      "dna_similarity": 0.61,
      "rejection_reason": "date_mismatch_17_days"
    }
  ],
  "recommended_action": "Check if parent PAS-3 was uploaded in a previous batch",
  "cross_batch_search_key": "U72900MH2018PTC123456|allotment|2023-08",
  "orphan_window_expires": "2024-11-15"
}
```
