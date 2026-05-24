### 8.3 Table Extraction

List of Allottees documents are the most structurally complex. They are primarily tabular, often spanning multiple pages, and the row count and sum of consideration column are validation inputs for the parent PAS-3.

Table extraction uses pdfplumber for native PDFs (preserves cell boundaries) and Textract table extraction mode for scanned documents. Post-extraction, every table is:

Normalized — column headers mapped to schema field names using fuzzy matching against known column name variations. "Name of Allottee", "Allottee Name", "Name" all map to `allottee_name`.

Row-counted — row count stored as an extracted field with the same source attribution structure as any other field.

Summed — numeric columns are summed and stored alongside the row-level data. The sum of the consideration column becomes the `list_total_consideration` field used in validation.

---
