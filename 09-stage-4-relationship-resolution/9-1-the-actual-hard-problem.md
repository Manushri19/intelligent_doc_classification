### 9.1 The Actual Hard Problem

Most of the document linkages in a well-formatted batch resolve trivially from shared CIN and event date. The design challenge is the remaining percentage which:

An attachment has no CIN — a scanned consent letter with no letterhead, or a valuation report whose cover page lacks the company's CIN.

Two allotment events happened in the same calendar month for the same company — Series B tranche 1 and tranche 2. CIN and month-year match both parents.

An attachment references a Board Resolution by number — "pursuant to Resolution No. 3 of FY 2023-24" — and two candidate parents both reference the same resolution.

A document from a different company was included in the batch. Its CIN groups it with the wrong company because of a data entry error on the uploader's side.

The design must handle all four of these cases without producing a wrong link confidently.
