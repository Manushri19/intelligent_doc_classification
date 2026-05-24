### 11.2 Per-Document Output Record

```json
{
  "doc_id": "uuid",
  "batch_id": "batch_20240815_001",
  "file_name": "PAS3_SeriesC_Aug2023.pdf",
  "s3_key": "batches/batch_20240815_001/uuid.pdf",

  "classification": {
    "document_type": "PAS-3",
    "confidence": 0.94,
    "reasoning": "Form PAS-3 identified in bold header, CIN present, allotment date found",
    "prompt_version": "classification_v1.2.0",
    "is_attachment": false
  },

  "extracted_fields": {
    "cin": {
      "value": "U72900MH2018PTC123456",
      "page": 1,
      "raw_text": "CIN: U72900MH2018PTC123456",
      "confidence": 0.99,
      "extraction_method": "pattern_match"
    },
    "total_consideration": {
      "value": 50000000,
      "page": 3,
      "raw_text": "Total consideration received: ₹5,00,00,000",
      "confidence": 0.97,
      "extraction_method": "llm"
    }
  },

  "cluster": {
    "cluster_id": "cluster_001",
    "role": "parent",
    "children": ["uuid_045", "uuid_072", "uuid_103"],
    "linking_confidence": 0.93,
    "linking_signals": ["cin_match", "date_match", "allottee_count_reconciled"]
  },

  "validation_flags": [
    {
      "severity": "MEDIUM",
      "type": "MISSING_CONDITIONAL_ATTACHMENT",
      "message": "Valuation Report not found. Required because class_of_shares is CCPS.",
      "source": null,
      "recommended_action": "Confirm if valuation report was filed separately"
    }
  ],

  "output_status": "pending-review",
  "processing_metadata": {
    "ingestion_at": "2024-08-15T14:22:11Z",
    "classification_at": "2024-08-15T14:23:05Z",
    "extraction_at": "2024-08-15T14:23:48Z",
    "relationship_resolution_at": "2024-08-15T14:24:12Z",
    "validation_at": "2024-08-15T14:24:18Z",
    "extraction_method": "pymupdf"
  }
}
```

---
