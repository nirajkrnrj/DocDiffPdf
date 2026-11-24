# Changelog

## 2.2.0 — 2026

**New**
- **Smart mode:** exact text comparison plus a visual check of logos, lines, stamps and images;
  scanned pages are compared visually.
- **Command-line tool** (`DocDiffCompare.exe`) for scripts and pipelines, with exit codes,
  `--fail-on-diff`, JSON and summary output.
- **Batch runner** included in the batch / command-line license: folder pairs, watch mode,
  summary CSV with SHA-256 fingerprints, archive / delete / keep processed files.
- **Excel / CSV export** of the list of changes, with Status / Reviewer / Note columns.
- **Windows setup file** for the desktop app (per user without admin rights, or for all users;
  silent install for Intune / Configuration Manager), plus a portable folder. The interface now runs
  on Qt 6.
- **New PDF engine:** pages are read and drawn with PDFium, the PDF engine of Google Chrome.
- **PDF comments:** optionally add every change as a comment to the report.
- **Colour-blind-safe** highlight colours.
- **Fit page** view: step through long documents page by page without scrolling.
- **Cancel** a running comparison (button or Esc).
- **Update notices** and minimum-version control by the license administrator.
- **Logs and support file** for faster support.
- **Offline license files** for closed networks.

**Improved**
- Reports keep the original PDF content: sharper, selectable text and smaller files.
- Clearer messages when a license cannot be checked.
- Options, License, Help and About dialogs redesigned.

**Changed**
- Reports are PDF only (HTML reports removed).
