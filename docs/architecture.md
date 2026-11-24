# How DocDiff is built

[← Back to overview](../README.md)

```
┌────────────────┐  ┌────────────────┐  ┌──────────────────┐
│ Desktop app    │  │ Batch runner   │  │ Command-line tool│
│ DocDiffGUI.exe │  │ DocDiffBatch   │  │ DocDiffCompare   │
└───────┬────────┘  └───────┬────────┘  └────────┬─────────┘
        └──────────────┬────┴─────────────────────┘
                       ▼
          ┌──────────────────────────┐
          │ Shared comparison engine │   word · character · smart · visual
          └────────────┬─────────────┘
       ┌───────────────┼────────────────┬─────────────────┐
       ▼               ▼                ▼                 ▼
   PDF report    Excel / CSV list   PDF comments        JSON
       
          ┌──────────────────────────┐        HTTPS, signed answers
          │ Licensing (all programs) │ ◄────────────────────────────►  License service
          └──────────────────────────┘        (or offline license file)
```

- **One engine, three programs.** The desktop app, the batch runner and the command-line tool use
  the same comparison engine and the same settings file format, so a comparison gives the same
  result whichever program runs it.
- **Local processing.** Documents are read, compared and reported on the local computer; pages are
  processed in parallel.
- **Licensing.** Each program checks its license at start-up (and the desktop app periodically):
  a signed offline license file, or a signed answer from the license service, cached for offline
  use. See [security & privacy](security-and-privacy.md).
- **Settings.** `config.yaml` next to the program (comparison and report options, ignore rules,
  batch behaviour) and `license.config` (license key and address).
