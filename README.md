# DataLoom

Data processing portfolio project demonstrating CSV parsing, validation and export.

[Developer portfolio](https://github.com/mustaq888) · [Source repository](https://github.com/mustaq888/csv-data-quality-lab)

## Project documentation

A browser-based private CSV profiler: parse quoted CSV fields, measure missing cells and duplicates, inspect column completeness, trim whitespace, remove duplicate or incomplete rows, and export with basic spreadsheet formula-injection protection.

Run `python3 -m http.server 8000`. Test `node --test data.test.mjs`. No dependencies. Files are read on the user's device; nothing is sent to a server. Input limited to 5 MB; supports comma-separated data with unique nonblank headers, not Excel workbooks or other delimiters.

## Deployed demonstration

[Vercel demo](https://csv-data-quality-lab.vercel.app)

Vercel production build status: READY (checked December 14, 2026). Deployment readiness is not a full functional or database verification.

Automated Node tests: 6 passing on December 14, 2026 (repository test module).
