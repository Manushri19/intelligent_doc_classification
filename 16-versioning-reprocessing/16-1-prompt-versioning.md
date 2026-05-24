### 16.1 Prompt Versioning

All prompts are stored in the database with semantic versioning: `classification_v1.2.0`, `extraction_pas3_v2.0.1`. Every document record stores which prompt version was used for each processing stage. This is not optional — it is the only way to do responsible rollbacks and run regression tests against historical data.

Prompts are also versioned in git alongside system code. Prompt changes go through the same review and merge process as code changes. A prompt change that adds a new document type to the taxonomy is a breaking change — it follows the breaking change deployment process.
