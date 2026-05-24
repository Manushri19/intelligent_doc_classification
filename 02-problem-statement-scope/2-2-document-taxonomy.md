### 2.2 Document Taxonomy

The following document types are in scope for Version 1. This taxonomy is stored as a versioned configuration schema, not hardcoded in model prompts, so it can be updated as MCA21 filing norms evolve without system redeployment.

**Primary Filing Types (Parents):**

SH-7 — Return of Alteration of Share Capital. Filed after capital restructuring events including sub-division, consolidation, and conversion of shares. Key fields: CIN, date of alteration, old and new authorized capital, old and new paid-up capital, nature of alteration, shareholder resolution reference. Typical page count 3-5.

PAS-3 — Return of Allotment. Filed within 15 days of allotment completion under Section 42 or Section 62 of the Companies Act 2013. Key fields: CIN, date of allotment, class of shares, number of shares allotted, face value, premium, total consideration, number of allottees, PAS-5 reference number, Board Resolution date. Typical page count 4-6.

PAS-5 — Record of Private Placement Offer. Filed before allotment, recording the offer made under Section 42. Key fields: CIN, PPOA number, date of offer, class of shares, offer amount. Must temporally precede the linked PAS-3. Typical page count 3-4.

MGT-14 — Filing of Resolutions and Agreements with ROC. Filed for Board and shareholder resolutions that require MCA registration. Key fields: CIN, type of resolution, meeting date, Section reference. Typical page count 2-8.

CCP Conversion — Compulsorily Convertible Preference share conversion notice. Filed on or around the conversion date. Key fields: CIN, class being converted, conversion ratio, conversion date, resulting equity shares, holder details. Typical page count 3-8.

EGM/AGM Minutes — Minutes of Extraordinary or Annual General Meetings. Key fields: meeting date, venue, quorum, agenda items, resolutions passed. Typical page count 5-20.

Board Resolution — Standalone Board Resolution document. Key fields: meeting date, resolution text, directors present, resolution number. Typical page count 2-6.

**Attachment Types (Children):**

List of Allottees — Tabular schedule of allottees accompanying PAS-3. Contains name, address, PAN, number of shares, and consideration per allottee. Row count must match allottee count in parent PAS-3. Typical page count 1-50+ depending on allottee count.

Valuation Report — Fair value certificate from a registered valuer. Mandatory for allotments to foreign investors and preference share issuances. Key fields: valuation date, methodology, fair value per share, valuer registration number.

Consent Letters — Individual allottee consent for private placement under Section 42. One letter per allottee. Typically 1-2 pages each, sometimes batched into a single PDF.

Auditor Certificate — Paid-up capital confirmation from statutory auditor. Accompanies SH-7. Key fields: auditor registration number, capital confirmation statement.

Private Placement Offer Letter — Formal offer document accompanying PAS-5.

**Known Parent-Child Cardinality Rules:**

```
PAS-3   →  [1] List of Allottees (mandatory)
        →  [0-1] Valuation Report (mandatory for FDI or preference shares)
        →  [n] Consent Letters (one per allottee under Section 42)
        →  [0-1] Board Resolution authorizing allotment

PAS-5   →  [1] Private Placement Offer Letter
        →  [0-1] Board Resolution approving offer

SH-7    →  [1] Board or Shareholder Resolution
        →  [0-1] Auditor Certificate

CCP     →  [1] Conversion Notice
        →  [1] Board Resolution
        →  [0-1] Updated allotment schedule

MGT-14  →  [1..n] Actual resolution text or meeting minutes
```
