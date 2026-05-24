### 7.1 Philosophy

LLM-first classification with rules as hard-constraint vetoes. This is the deliberate inversion of a traditional cascade where rules run first and LLM is a fallback.

The reason: Any good extraction and reasoning model with a well-engineered prompt classifies Indian MCA filings at 90-94% accuracy out of the box on documents it has never seen. A custom fine-tuned classifier trained on 500 labeled documents from a single startup's document set would achieve < 90% accuracy and would fail with false confidence on novel edge cases. The LLM is more accurate, more honest about uncertainty, and requires no training data the team doesn't have yet.

The economics justify this at scale: classifying 1000 documents with best of open/closed source models at approximately 1200 tokens per classification prompt costs approximately $3-5 per batch. At multiple batches per day, this is under $500 per month. The engineering cost of building and maintaining a custom classifier is orders of magnitude higher.
