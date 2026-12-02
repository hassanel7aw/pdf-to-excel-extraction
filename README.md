# PDF / Table to Excel | تفريغ PDF والجداول إلى Excel

Sample project for my data extraction service. **The invoices are fictional.**

- `sample_invoices.pdf`: a 15-row invoice register (the input)
- `extracted_invoices.xlsx`: the same rows as a real Excel table with a Total formula and a grand total

## How it was checked
Each row was extracted from the PDF text, then compared with the source: invoice number, quantity and unit price match on all 15 rows. Totals are formulas, so the client can audit them.

## Scope I work to
Scanned or photographed pages are typed or extracted and then checked by eye. Unreadable cells are marked, never guessed.

## الخلاصة
تحويل جدول PDF لجدول Excel حقيقي بصيغ جمع، ومراجعة كل صف مع الأصل.
