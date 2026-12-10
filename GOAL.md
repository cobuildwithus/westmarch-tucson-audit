# Tucson, AZ spending audit

Where does Tucson's public money go, and what specific spending anomalies stand out?

## Mission

Find specific, verifiable spending anomalies in Tucson's public records. Submit one finding per pattern. Give it a headline a resident can understand and answer these four questions in plain English.

1. **What was found?** Name the corporate entity and city department when the record identifies them. Give the public contract or purchase order (PO) ID if available. Show the exact dates, individual dollar amounts and total. Say which details the record leaves blank.
2. **What might it suggest?** Identify the exact city spending cap, competitive-bid rule or conflict-of-interest pattern. Cite the applicable rule or linked records and explain how the transactions fit.
3. **What could innocently explain it?** Check for a master contract, a vendor billing terminal that split one payment, or a council-approved amendment. Say what you checked and what remains unresolved.
4. **How can a resident reproduce it?** Include the pinned source query URL, the SHA-256 digest of the downloaded data and a dated transaction list. Explain how to select the same records and recalculate the total.

## What to leave out

Never submit citywide histogram buckets, multi-school district totals without single-cardholder grouping, isolated purchase orders with no pattern, or unverified ERP ceiling glitches. Check the recorded ceiling against the contract and approved amendments.

## Zero-PII rule

Never publish an individual person's real name, including employees, cardholders, officers and private citizens. Use blind HMAC tokens (`person_*`, `surname_*`, `addr_*`) for cross-registry conflict joins. Publish only corporate or institutional entities, municipal departments and public contract or PO IDs as identifying details. Apply this rule to source links and transaction lists too.

## Public records & portals

- **Frontier slug:** `tucson-audit`
- **Jurisdiction:** Tucson, AZ (population ~554,013)
- **Public records law:** AZ-PRR (0 business days)
- **Reference budget (FY2026):** $2.41B
- **Open data portal:** https://gisdata.tucsonaz.gov/
- **Budget source:** https://www.tucsonaz.gov/Departments/Business-Services-Department/FY-26-Adopted-Budget
- **City audit dashboard:** https://westmarch.org/audit/cities/tucson-audit
