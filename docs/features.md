# DocDiff feature tour

[← Back to overview](../README.md)

DocDiff 2.2 · Windows 10/11 · Desktop app, batch runner and command-line tool share one comparison
engine, so a comparison gives the same result in all three.

---

## Comparison modes

| Mode | Best for | What it finds |
|---|---|---|
| **Word** *(default)* | Most documents | Added, removed and changed words. The fastest mode |
| **Character** | Numbers, codes, legal text | Everything Word finds, plus the exact characters that changed inside a word (`2025` → `2026`, `Ltd.` → `Ltd`) |
| **Smart** | Mixed documents: text plus logos, signatures, stamps, tables drawn as lines | The exact text changes **and** a visual check of everything that is not text. Scanned pages are detected and compared visually |
| **Visual** | Drawings, scans, print proofs | A pixel-level comparison of the rendered pages, with a tolerance so anti-aliasing noise is not reported |

Text is compared in the PDF's reading order by default, or top-to-bottom / left-to-right for
documents whose internal order is unusual (some generated forms and reports).

## Seeing the changes

- **Side by side:** original on the left, revision on the right.
- **Colours:** removed in red on the original, added in green on the revision. A **colour-blind
  safe** scheme (vermillion / blue, Okabe-Ito palette) can be chosen; it also prints clearly in
  greyscale. Highlight colours and transparency are adjustable.
- **Change bars:** a coloured bar in the page margin next to every changed line, so changes are
  visible even when zoomed out.
- **Small changes stay visible:** tiny highlights (a full stop, a single digit) are padded to a
  minimum size and outlined.
- **Labels:** each page is labelled with its file and page number.

## Controlling what counts as a change

- **Ignore text patterns:** e.g. dates, times, "Page 3 of 12", reference numbers — any pattern,
  even across several words.
- **Ignore regions:** fixed areas such as a header, footer, stamp or barcode — on all pages or
  specific ones, for one file or both, in points or percent of the page.
- **Compare area:** compare only inside chosen page margins (e.g. skip a letterhead and a generated
  footer); the report shows the compared area as a dotted frame.
- **Page ranges:** choose which pages of each document to compare, e.g. `1-3,5,7`. Pages are paired
  in order, which also lets you line up sections of documents with different lengths.
- **Password-protected PDFs** are supported.

## Reviewing in the desktop app

- **Changes panel** (F2): every change in a list with its page and text; click to jump to it, or
  step through with F3 / Shift+F3, with optional *zoom to change*.
- **Fit page / Fit to width** (Ctrl+0 / Ctrl+2): *Fit page* shows each page pair whole, so you can
  step through a long document with **Next page** (PgDn) without scrolling. Zoom in / out with
  Ctrl+= / Ctrl+-.
- **Cancel** a running comparison with one click or Esc.
- **Light and dark appearance**, remembered per user.
- **Update notices:** a badge appears when your license administrator publishes a new version.

## Reports and exports

| Output | Contents |
|---|---|
| **PDF report** | The page pairs side by side with all highlights and change bars, plus a **summary page** (first or last) with pages compared, changes per page and similarity. Option: include **only the pages with changes**. Reports keep the original PDF content, so text stays selectable and sharp, and files stay small |
| **PDF comments** *(optional)* | Every change added as a comment (sticky note) in the report. Reviewers can reply to, accept or reject changes in Adobe Acrobat / Reader, Microsoft Edge, Foxit and other PDF readers |
| **List of changes — Excel or CSV** (Ctrl+E) | One row per change: pages, type, before / after text, plus **Status** (Open / Accepted / Rejected drop-down), **Reviewer** and **Note** columns for the review, and a summary sheet with the files compared. CSV files open correctly in Excel (UTF-8) and are protected against spreadsheet formula injection |
| **JSON** *(batch / command line)* | Every change with page and position, plus a summary — for your own tools |
| **Batch summary CSV** | One row per document pair: status, pages, similarity, number of changes, and SHA-256 fingerprints of both input files (proof of exactly which files were compared) |

## Automation

- **Batch runner:** every PDF in a `before` folder is compared with the PDF of the same name in
  an `after` folder. Run it once, on a schedule, or let it **watch** for a trigger file (which may
  name the settings to use for that run). Each run gets its own time-stamped folder; processed
  inputs are archived, deleted or kept, as configured.
- **Command-line tool:** one pair per call with clear **exit codes** (0 identical, 1 differences,
  2 error, 3 license problem), `--fail-on-diff`, JSON, Excel / CSV and PDF comments options.

See the [automation guide](automation.md).

## Performance

- Pages are compared **in parallel** on all processor cores.
- Long documents are handled page by page; a comparison can be cancelled at any time.

## Licensing and administration

- Licenses per computer, activated online once; the apps then keep working offline for a
  period set by the license administrator (48 hours by default).
- **Offline license files** for closed networks, optionally tied to one computer and with an
  end date.
- Moving a license to a new computer is a request from inside the app.
- Signed licenses and signed answers: licenses cannot be forged, and a fake license service is
  rejected.
- Local **log files** and a one-click **support file** (logs and system information — never
  documents or license keys).

See the [enterprise guide](enterprise.md) and [security & privacy](security-and-privacy.md).
