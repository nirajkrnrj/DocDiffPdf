# DocDiff for organisations

[← Back to overview](../README.md)

A guide for IT, security and procurement teams: how DocDiff is rolled out, licensed and supported.

<p align="center">
  <img src="assets/deployment.svg" alt="Documents are compared on your computers; only license checks go to the license service over HTTPS" width="100%">
</p>

## At a glance

| Topic | Summary |
|---|---|
| **Platform** | Windows 10 / 11, 64-bit |
| **Installation** | Desktop app: a standard Windows setup file (per user without admin rights, or for all users; silent install with `/ALLUSERS /VERYSILENT`), or a portable folder to copy. Command-line and batch programs: a single `.exe` each. Plus a small settings file. No runtime, no services |
| **Where documents are processed** | Only on the computer running DocDiff. Nothing is uploaded |
| **Network** | Outbound HTTPS to the license address only; nothing inbound. Offline license files for closed networks |
| **Licensing** | Per computer; signed licenses; transfers on request from inside the app |
| **Logs** | Local, rotated, no document content, secrets masked; one-click support file |

## Deployment models

| Model | Programs | Notes |
|---|---|---|
| **Reviewer workstations** | Desktop app | Copy the program folder to the PC or start it from a file share |
| **Document-processing server / VM** | Batch runner | Watches folders (local or network shares) or runs as a scheduled task |
| **Integration in workflows / CI** | Command-line tool | Called by scripts, schedulers, build pipelines, other applications |
| **Closed / air-gapped networks** | All | Offline license files: no network connection at all |

## Rolling it out

Each program lives in its own folder with these files:

| File | What it is |
|---|---|
| `DocDiffGUI.exe` (with its libraries, installed by the setup file), `DocDiffBatch.exe` or `DocDiffCompare.exe` | The program |
| `license.config` | Your license key and license address — both supplied with your license (or an offline license file for closed networks) |
| `config.yaml` | Optional: your organisation's comparison settings |

Distribute it with your usual tools (Intune, Configuration Manager, Group Policy file copy, a
software share). The first start on each computer activates it automatically.

**Organisation-wide settings** go in `config.yaml` next to the program: comparison mode, colours
(including the colour-blind scheme), ignore patterns (dates, reference numbers…), ignored regions
(headers, footers, stamps), compare area, report options, PDF comments, and for the batch runner
what happens to processed files. Each user's own choices in the desktop app (last folders, window
layout, appearance) are kept in their Windows profile.

## Licensing

- **Per computer.** On first start each computer activates against your license; the license
  administrator sees every computer, its app version and usage.
- **Offline grace period.** After each successful check the apps keep working without a connection
  for a period set by the license administrator (48 hours by default) — laptops on the road and
  short outages are no problem.
- **Offline license files** for networks without internet: a signed file, optionally tied to one
  computer and with an end date. No network traffic at all.
- **Moving to another computer** is a request from *License…* in the app (or `--request-transfer`
  in the command-line tools); the administrator approves it.
- **Tamper-proof.** Licenses and every answer from the license service are signed (Ed25519). The
  apps accept only answers signed for your installation, so licenses cannot be forged or a fake
  license service substituted.
- **Version control.** The license administrator can announce new versions (users see an
  *Update available* notice with release notes and a download link) and block versions that are no
  longer supported, e.g. after a security fix.
- **Want the license service inside your own network?** Ask us.

## Network requirements

| Direction | Destination | Port | Purpose |
|---|---|---|---|
| Outbound | the license address in `license.config` | 443 (HTTPS) | Activation, periodic license check, update notices |
| Inbound | — | — | Nothing |

Each check is a single small request (a few kilobytes): at start-up and every few hours for the
desktop app, at the start and end of a run for the batch and command-line tools.

- **Proxy:** the apps use the proxy configured in Windows (manual proxy settings). Automatic
  configuration scripts (PAC / WPAD) are not evaluated; if you rely on them, allow the license
  address directly.
- **Web filters** (e.g. Cisco Umbrella, Zscaler): allow the license address.
- **HTTPS inspection:** exclude the license address from inspection. (The answers are signed, so
  inspection would not reveal or change anything useful — but the apps verify the server's
  certificate against the public certificate authorities.)
- If the license address cannot be reached at all, use offline license files.

## Data protection

- Documents, reports and exports never leave the computer.
- License checks contain: the license key, an anonymous computer ID, the computer name, Windows and
  app version, and usage counts (number of comparisons and pages). No file names, no document
  content, no user names.
- Logs stay on the computer, contain no document text, and mask license keys and passwords.

Details: [security & privacy](security-and-privacy.md).

## Support

- **Logs:** `%LOCALAPPDATA%\DocDiff\logs\` — start-up details, license checks, each comparison (mode,
  pages, duration) and every error. Rotated automatically.
- **Support file:** in the desktop app, *About → Save support file…* creates a zip with the logs and
  system information (no documents, no license keys) to send to support.
- **Clear errors:** the command-line tools return documented exit codes and tell the user where
  the log is.

## Accessibility

- Colour-blind-safe highlight colours (Okabe-Ito vermillion / blue), readable in greyscale prints.
- Changes are also marked by position (change bars) and listed as text, not by colour alone.
- Full keyboard operation (shortcuts for files, compare, next / previous change and page, zoom,
  save, export).
- Light and dark appearance.

## Procurement checklist

| Question | Answer |
|---|---|
| Are documents sent to a cloud service? | No — processed locally only |
| Does it need admin rights? | No. The desktop app installs per user without admin rights (or for all users by IT), or can be copied as a folder; the command-line and batch programs are single files |
| Does it need inbound firewall rules? | No |
| Can it run without internet? | Yes — offline grace period, or offline license files |
| How are licenses protected? | Digital signatures (Ed25519); per-computer activation |
| What data does the vendor receive? | License key, anonymous computer ID, computer name, versions, usage counts |
| Can versions be controlled centrally? | Yes — update notices and minimum version |
| Audit trail of comparisons? | Batch summary CSV with SHA-256 of every input file; Excel / CSV change lists with reviewer status |
| Support process? | Local logs and one-click support file; email support |

Questions or a security questionnaire to fill in? **YOUR_EMAIL@example.com**
