### 15.1 Three-Tier Monitoring

**Real-time operational metrics — owned by engineering, alert on anomaly:**

Batch processing latency P50, P95, P99. Textract failure rate per batch — alert above 5%. LLM API error rate and P95 latency. Human review queue depth — alert if growing faster than reviewer throughput. Orphan rate per batch — alert above 15%. OCR failure rate.

**Daily accuracy metrics — owned jointly by engineering and product:**

Classification confidence distribution by document type. This is the most important daily metric — a leftward drift in the confidence distribution is a leading indicator of prompt degradation before accuracy drops. Human correction rate by document type — which types are reviewers correcting most often, indicating where prompt improvement is needed. Reviewer override rate overall. Straight-through processing rate — percentage of documents that required zero human intervention.

**Weekly business metrics — owned by product and founding team:**

Cross-batch orphan resolution rate — what percentage of orphans eventually find their parents. Time-to-review for flagged documents — are reviewers keeping pace with the queue. False positive validation flag rate — flags that reviewers dismiss without action indicate rules that need recalibration.
