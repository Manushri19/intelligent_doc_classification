### 16.3 Schema Migration Policy

Additive changes — new optional fields in an extraction schema — are non-breaking and deploy immediately. Historical documents simply have null for the new optional field until reprocessed.

Breaking changes — renaming a field, changing a data type, splitting a classification type — go through a versioned migration with a transition window. During the transition window, both old and new schema versions are valid and the API serves either based on the requesting client's declared schema version. This is standard database migration discipline applied to document schemas.

---
