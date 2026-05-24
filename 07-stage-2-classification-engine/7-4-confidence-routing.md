### 7.4 Confidence Routing

```
≥ 0.88      →  Auto-classified. Proceeds to field extraction.
0.70–0.87   →  Classified with flag PENDING_REVIEW.
               Proceeds to extraction and relationship resolution
               but marked as requiring human confirmation before
               downstream consumption.
< 0.70      →  Routed to human review queue before extraction.
               Classification is a suggestion, not a decision.
               Downstream consumption blocked until human confirms.
```

The 0.88 threshold is the starting calibration point. It is a configurable parameter, not a hardcoded constant, and is reviewed weekly for the first 8 weeks of production operation based on actual review queue volume and reviewer override rates. If reviewers are confirming system classifications without changes more than 95% of the time at a given threshold band, the threshold can be lowered to reduce queue volume.

---
