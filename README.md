# Eye Recommend - Invoice Reconciliation

A single-file web tool for extracting vendor invoice data from PDFs and reconciling it against an Eye Recommend detail statement.

**Everything runs in the browser.** No invoice, statement, or PDF is ever uploaded to a server — the page loads, and all processing happens on the local machine. Progress is stored in the browser's own storage.

## Using it

1. Open the page.
2. Pick the clinic and type the month.
3. Drag a folder of invoice PDFs onto the drop zone (or click to choose files).
4. Review the table — rows are marked **AUTO** (read cleanly and math-checked), **REVIEW** (something needs a human look), or **MANUAL** (scanned PDF with no reliable text). Click any row's thumbnail to view the invoice with selectable text.
5. Load the Eye Recommend Detail Statement PDF to reconcile. Matching is live: ✓ matched, ⚠ amounts differ, ✗ on the statement but missing from the folder.
6. Export CSV, export the reconciliation CSV, or print the reconciliation report.

### Reconciliation notes

- Matching compares the invoice total against **both** the statement's Gross and Total Due, because Eye Recommend applies the buying-group discount on the statement.
- Invoice numbers are matched on digits only, so suffixes like `-IN` don't break matching.
- Patient name lines in the statement are skipped entirely and never stored or exported.

### Multiple reconciliations

The sidebar holds separate reconciliations — e.g. *Duncan — February 2026* and *Chemainus — January 2026* — each with its own invoices, statement, filters, and undo history. Use **Save progress** to move work between computers.

## Accuracy

Auto-recorded rows are validated before they're trusted: the total must be read from a labelled line, and where subtotal/discount/handling are all present the arithmetic must agree. Anything that fails is flagged rather than guessed. The tool will leave a field blank before it will fill it with something plausible but wrong.

Scanned invoices without a usable text layer are flagged for manual entry — the built-in viewer keeps the text selectable where the PDF has an OCR layer, so values can be copied rather than retyped.

## Configuration

Vendor rules live in the `VENDORS` array near the top of the `<script>` block: aliases, invoice-number formats, and layout notes. Add a vendor by adding an entry.

Clinic account numbers are in the `ACCT` block directly above it and ship blank in this copy. They're only used to auto-fill the Account column, so the tool works fully without them. Fill them in on an internal copy if you want that convenience — but don't commit real account numbers to a public repository.

## Hosting

The whole app is `index.html` with no build step. GitHub Pages serves it as-is. It can equally be opened straight from disk or a shared drive — the only network dependency is the pdf.js library loaded from a CDN.
