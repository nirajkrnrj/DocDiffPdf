<p align="center">
  <img src="docs/assets/banner.svg" alt="DocDiff PDF Compare — see every change between two PDFs, in seconds" width="100%">
</p>

<p align="center">
  <a href="#-try-it-free-for-7-days"><img alt="Free 7-day trial" src="https://img.shields.io/badge/trial-7%20days%20free-16A34A"></a>
  <img alt="Version 2.2" src="https://img.shields.io/badge/version-2.2-2563EB">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0F172A">
  <img alt="Documents stay on your computers" src="https://img.shields.io/badge/documents-stay%20on%20your%20computers-475569">
  <a href="LICENSE.md"><img alt="Commercial license" src="https://img.shields.io/badge/license-commercial-64748B"></a>
</p>

<p align="center">
  <b><a href="#-try-it-free-for-7-days">Try it free</a></b> ·
  <a href="#-see-a-real-comparison">Sample</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-three-ways-to-compare">Desktop, batch &amp; command line</a> ·
  <a href="#-built-for-organisations">For organisations</a> ·
  <a href="docs/features.md">Full feature tour</a> ·
  <a href="#-contact">Contact</a>
</p>

---

**DocDiff** compares two versions of a PDF and shows you exactly what changed: every added,
removed and modified word, side by side, with a list you can click through and a report you can
send. It runs on your own Windows computers — your documents are never uploaded anywhere.

Built for people who review documents for a living: contracts and amendments, policies and
procedures, specifications, regulatory submissions, invoices and statements, technical manuals,
print proofs.

<p align="center">
  <img src="docs/assets/workflow.svg" alt="How it works: pick two PDFs, choose a mode, compare, review, share" width="100%">
</p>

<!--
  SCREENSHOTS: when docs/screenshots/ has real images (shot list: PUBLISHING.md in the private repo),
  remove this comment's start and end lines to show them here.

<p align="center">
  <img src="docs/screenshots/main-window.png" alt="DocDiff desktop app comparing two contract versions" width="100%">
</p>
-->

## 📄 See a real comparison

A two-page service agreement between two **fictional** companies, before and after a round of
negotiation — and what DocDiff made of it. Download the files, or compare them yourself with the
[free trial](#-try-it-free-for-7-days).

| File | What it is |
|---|---|
| [PDF-Original.pdf](docs/sample/PDF-Original.pdf) | Version 1.0 of the agreement |
| [PDF-Modified.pdf](docs/sample/PDF-Modified.pdf) | Version 1.1, after negotiation |
| [Comparison-Report.pdf](docs/sample/Comparison-Report.pdf) | The DocDiff report (*Smart* mode, with every change as a PDF comment) |
| [Comparison-Changes.xlsx](docs/sample/Comparison-Changes.xlsx) | The list of changes, with Status / Reviewer / Note columns |

Tip: compare the two files in *Word*, *Character* and *Smart* mode to see what each one finds.

## ✨ Features

### Find every change

| Feature | What you get |
|---|---|
| **Four comparison modes** | **Word** (fastest) · **Character** (catches `2025` → `2026` inside a word) · **Smart** (exact text changes *plus* logos, lines, stamps and images; scanned pages compared visually) · **Visual** (pixel-by-pixel, for drawings and scans) |
| **Side-by-side highlights** | Removed content in red on the original, added content in green on the revision, a change bar in the margin next to every changed line, and small changes padded so a single changed digit is still easy to see |
| **Noise filters** | Ignore dates, times, page numbers or any text pattern; ignore fixed regions (headers, footers, stamps); compare only inside chosen page margins |
| **Page ranges** | Compare only the pages you care about, or line up sections from documents of different lengths (e.g. pages 3–10 of one with 5–12 of the other) |
| **Real-world PDFs** | Password-protected files, large documents (pages are compared in parallel), scanned pages |

### Review faster

| Feature | What you get |
|---|---|
| **Changes panel** | Every change in a list — click to jump to it, optionally zooming in on it |
| **Fit page** | Each page pair shown whole, so you can step through a long document with *Next page* without scrolling |
| **Excel / CSV export** | The list of changes with **Status** (Open / Accepted / Rejected), **Reviewer** and **Note** columns — ready for a review meeting or an audit file |
| **PDF comments** | Optionally add every change to the report as a PDF comment, so colleagues can reply to, accept or reject changes in Acrobat, Edge or Foxit |
| **Cancel any time** | Stop a long comparison with one click (or Esc) |
| **Accessible** | Colour-blind-safe colour scheme (vermillion / blue) that also prints clearly in greyscale; light and dark appearance |

### Share the result

| Feature | What you get |
|---|---|
| **PDF report** | Side-by-side pages with highlights, a summary page (pages compared, changes per page, similarity), and an option to include only the pages that changed |
| **Sharp, small reports** | Reports keep the real PDF content (text stays selectable and crisp at any zoom) instead of screenshots |
| **Machine-readable output** | JSON with every change and a summary, for your own tools and dashboards |

See the **[full feature tour](docs/features.md)** for details and settings.

## 🧰 Three ways to compare

One comparison engine, three programs — the same results whichever you use.

| Program | For | What it does |
|---|---|---|
| **DocDiff Desktop** (`DocDiffGUI.exe`) | Reviewers | Pick two PDFs, compare, review the changes, save the report and the list of changes |
| **DocDiff Batch** (`DocDiffBatch.exe`) | Document teams, servers | Compares every PDF in a `before` folder with the PDF of the same name in an `after` folder — once, on a schedule, or automatically whenever a trigger file appears. Writes one report per pair plus a summary CSV (with file fingerprints), and archives the processed files |
| **DocDiff Compare** (`DocDiffCompare.exe`) | Developers, workflows, CI | One pair per call from scripts and schedulers, with clear exit codes (*0 = identical, 1 = differences, 2 = error, 3 = license*) and JSON output |

How to automate comparisons: **[automation guide](docs/automation.md)**

## 🏢 Built for organisations

<p align="center">
  <img src="docs/assets/deployment.svg" alt="Documents are compared on your computers; only license checks go to the license service over HTTPS" width="100%">
</p>

- **Your documents stay with you.** Comparison happens entirely on your computers. The only thing
  that goes over the network is a small license check over HTTPS — no file names, no content.
- **Works offline and in closed networks.** After activation, the apps keep working without a
  connection. For air-gapped sites there are signed **offline license files** — no network at all.
- **Simple, fair licensing.** Licenses are per computer; moving to a new computer is a request
  from inside the app. Licenses and every answer from the license service are digitally signed, so
  they cannot be forged.
- **Controlled updates.** Your users are told when a new version is available, and versions you no
  longer support can be blocked.
- **Supportable.** Each program keeps a local log (no document content, license keys masked), and
  users can create a support file with one click.
- **Easy to roll out.** No admin rights and no runtime to install — a standard setup file for the
  desktop app (or a portable folder), single files for the command-line and batch programs, plus one
  small settings file. Settings for the whole team in one file.

Details for IT and procurement: **[enterprise guide](docs/enterprise.md)** ·
**[security & privacy](docs/security-and-privacy.md)**

## 🧪 Try it free for 7 days

1. **Download** the latest version from **[Releases](../../releases/latest)**.
2. **Get a trial key**: email **YOUR_EMAIL@example.com** with your name and company (or use
   *License… → Start a trial…* in the app). You'll receive a key valid for 7 days — no payment
   details needed.
3. **Paste the key** into *License…* in the app and compare your own documents.

Prefer to see a result first? See the **[sample comparison](#-see-a-real-comparison)**: an original
contract, its revision, and the report DocDiff produced.

## 💼 Licensing & pricing

DocDiff is commercial software, licensed per computer:

| | Desktop | Batch / Command line | Enterprise |
|---|:-:|:-:|:-:|
| Desktop app | ✔ | | ✔ |
| Batch runner and command-line tool | | ✔ | ✔ |
| Offline license files for closed networks | on request | on request | ✔ |
| Help with roll-out and settings | | | ✔ |
| Custom integrations | | | on request |

**Contact us for a quote** — volume and multi-year pricing available.

## ❓ FAQ

<details>
<summary><b>Does DocDiff upload my documents?</b></summary>

No. Documents are opened and compared only on the computer running DocDiff. The license check
sends the license key, an anonymous computer ID, the computer's name, the Windows and app version,
and usage counts (number of comparisons and pages) — never file names or document content. See
[security & privacy](docs/security-and-privacy.md).
</details>

<details>
<summary><b>Does it work without internet?</b></summary>

Yes. After activation the apps keep working offline (by default for 48 hours between checks, set by
your license administrator), and offline license files need no network at all.
</details>

<details>
<summary><b>Can it compare scanned PDFs?</b></summary>

Yes — *Smart* mode compares scanned pages visually, and *Visual* mode compares any pages as images.
For text changes inside scans, run them through OCR first.
</details>

<details>
<summary><b>What if the two documents have a different number of pages?</b></summary>

Pages are compared in order. Use page ranges to line up the parts that belong together, for example
when a new section was inserted near the start.
</details>

<details>
<summary><b>Can we automate it?</b></summary>

Yes — the batch runner watches folders or runs on a schedule, and the command-line tool fits into
any script, scheduler or pipeline. See the [automation guide](docs/automation.md).
</details>

More answers: **[docs/faq.md](docs/faq.md)**

## 💻 System requirements

- Windows 10 or 11, 64-bit
- 4 GB RAM or more (8 GB recommended for documents with hundreds of pages)
- For server licensing: HTTPS access to your license address (see the [enterprise guide](docs/enterprise.md#network-requirements))

## 📬 Contact

Trials, quotes, enterprise roll-outs and integrations: **YOUR_EMAIL@example.com**

Security reports: see [SECURITY.md](SECURITY.md).

---

<sub>DocDiff is commercial software. This repository presents the product, its documentation and
release downloads; the source code is not public. © 2026 DocDiff. See [LICENSE.md](LICENSE.md).</sub>
