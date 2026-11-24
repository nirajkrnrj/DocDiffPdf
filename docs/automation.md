# Automating comparisons

[← Back to overview](../README.md)

Two console programs use the same engine as the desktop app:

| Program | Compares | Typical use |
|---|---|---|
| **DocDiff Batch** (`DocDiffBatch.exe`) | Whole folders: each file in a *before* folder with the file of the same name in an *after* folder | Nightly runs, document-processing servers, hand-off folders |
| **DocDiff Compare** (`DocDiffCompare.exe`) | One pair per call | Scripts, schedulers, CI/CD pipelines, other applications |

Both need a valid license (see the [enterprise guide](enterprise.md)) and use your organisation's
comparison settings (ignore rules, colours, report options).

---

## Batch runner

**How it works**

- Put the original PDFs in a *before* folder and the revised ones in an *after* folder, with the
  same file names. Files are paired by name (upper / lower case ignored).
- Run it once, on a schedule (e.g. Windows Task Scheduler), or let it **watch** a trigger folder:
  dropping a trigger file starts a run. A trigger file can name the settings to use for that run,
  so one watcher can serve several kinds of documents.
- Folders can be local or on network shares.

**What each run produces** — a time-stamped folder containing:

- one PDF report per document pair;
- optionally an Excel or CSV list of changes and a JSON file per pair;
- a **summary CSV**: status, pages, average similarity, number of changes, SHA-256 fingerprints of
  both input files and the program version — an audit record of exactly which files were compared.

**After a successful comparison** the input files are archived, deleted, or left in place — your
choice. Files present on only one side are listed as skipped, or can stop the run (strict mode).

---

## Command-line tool

One document pair per call, for use from any script, scheduler, build pipeline or application.

| Option | Meaning |
|---|---|
| `--output` | The PDF report |
| `--mode` | Comparison mode: word, chars, smart or pixel |
| `--changes` | Also export the list of changes (Excel or CSV) |
| `--comments` | Add every change as a PDF comment in the report |
| `--color-scheme` | Standard or colour-blind-safe colours |
| `--json` | Machine-readable list of changes |
| `--summary-json` | One line of JSON: status, report, pages, changes, similarity, duration, exit code |
| `--fail-on-diff` | Report differences through the exit code (for pipelines) |
| `--password1`, `--password2` | Passwords of protected PDFs |
| `--config` | Settings file (ignore rules, colours, …) |
| `--quiet` | Print only errors |
| `--license-status`, `--version` | Show license / version |

### Exit codes

| Code | Meaning |
|:-:|---|
| `0` | Done; with `--fail-on-diff`: the documents are identical |
| `1` | With `--fail-on-diff`: the documents differ (the report is written) |
| `2` | Error (file missing, not a PDF, wrong password, invalid settings, …) |
| `3` | No valid license, or this version is no longer supported |

Typical uses: stop a release when a controlled document changed unexpectedly; compare documents
as they arrive in a document-management workflow; produce comparison reports from your own
application.

---

## Logs

Each program writes a log on the local computer, rotated automatically. Logs record start-up,
license checks, each comparison (mode, pages, duration) and errors — never document text. License
keys and passwords are masked.

Need help fitting DocDiff into your workflow? [Contact us](../README.md#-contact).
