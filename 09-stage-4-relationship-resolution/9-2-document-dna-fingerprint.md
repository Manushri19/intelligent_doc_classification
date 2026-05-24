### 9.2 Document DNA Fingerprint

Before relationship resolution begins, every document receives a Document DNA object — a structured feature vector built from all extracted signals combined with structural signals:

```python
DocumentDNA = {
    # Hard identifiers — highest weight in matching
    "cin": extracted_cin,                         # 0.30
    "event_date": normalized_event_date,          # 0.20

    # Soft identifiers — medium weight
    "round_series": "Series C",                   # 0.15
    "total_consideration": 50000000,              # 0.12
    "allottee_count": 8,                          # 0.08

    # Stylometric signals — low weight but discriminative
    "ca_firm_template_hash": "a3f2...",           # 0.06
    "document_author_metadata": "...",            # 0.04

    # Document type
    "classified_type": "PAS-3",
    "is_attachment": False,
    "probable_parent_type": None
}
```

The weighting values above represent the relative contribution of each signal to the composite match score used in Pass 1. They are starting calibration values, empirically adjusted during the first 8 weeks of production operation.
