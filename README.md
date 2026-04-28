# MGT User Fee Calculator Suite - Document Enabled

Static GitHub Pages calculators for user fee diagnostics.

## What is included

- 12 standalone HTML calculators
- MGT logo asset in `assets/mgt-logo.png`
- Optional Budget / ACFR PDF upload in each calculator
- Browser-side PDF text extraction using PDF.js
- Source citation table with document name, page number, nearby text, and confidence flag
- Editable scenario value for every imported field
- Reset-to-source controls
- Source audit CSV export
- Print / Save PDF option

## GitHub Pages deployment

1. Upload every file in this folder to your GitHub repository.
2. Keep `index.html` in the repository root.
3. Go to Settings > Pages.
4. Select Deploy from a branch.
5. Choose `main` and `/root`.
6. Save and wait for the GitHub Pages URL.

## Important limitation

This is a static GitHub Pages implementation. Uploaded PDFs are processed inside the user browser and are not sent to a server. Extraction quality depends on the PDF text layer and document formatting. Scanned PDFs without selectable text usually require OCR, which is not included in this static version.

The calculator should always be framed as a directional diagnostic, not a fee study, legal opinion, or rate adoption recommendation. Users should review and override extracted values before relying on outputs.
