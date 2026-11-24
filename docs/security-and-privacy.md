# Security & privacy

[← Back to overview](../README.md)

DocDiff is designed so that your documents never leave your computers, and so that licensing
cannot be forged or used to track what you work on.

## Your documents

- **Processed locally.** PDFs are opened, compared and reported on the computer running DocDiff.
  There is no cloud processing and no upload.
- **Outputs stay local.** Reports, Excel / CSV lists of changes and JSON files are written where
  you choose — nowhere else.
- **Untrusted content handled safely.** Text from PDFs is treated as untrusted: exported CSV / Excel
  cells are protected against spreadsheet formula injection.
- **Password-protected PDFs** are opened with the password you supply for that comparison; passwords
  are not stored and are masked in logs.

## What the license check sends

At activation and at each periodic check, over HTTPS:

| Sent | Why |
|---|---|
| License key | Which license to check |
| Computer ID — a one-way fingerprint derived from Windows' machine ID and the motherboard ID | Per-computer licensing; the raw IDs are not sent |
| Computer name, Windows version | So the license administrator can recognise their computers |
| Program (desktop / batch / command line) and version | Update notices, minimum-version control |
| Usage counts: number of comparisons and pages | Licensing and capacity planning |

**Never sent:** documents, file names, folder paths, document text, report contents, Windows user
names.

The license service additionally sees the connection's IP address, as any web service does.

## Licensing security

- **Digitally signed.** Every license answer and every offline license file is signed with
  Ed25519. The apps carry only the public key, compiled into the program; they reject anything not
  signed with the matching private key — so licenses cannot be forged and a fake license service
  cannot be substituted.
- **Replay-proof answers.** Each check includes a random value that the signed answer must echo,
  bound to the requesting computer.
- **Clock tampering detected.** Turning the computer's clock back does not extend a license or the
  offline grace period.
- **Encrypted transport.** License checks require HTTPS; certificates are verified.
- **License keys protected at rest.** The license service stores license keys only as keyed
  fingerprints (HMAC-SHA256), never in plain text.

## License administration

- Administrator accounts with roles (Admin / Support / Read-only), strong passwords (scrypt) and
  mandatory two-factor sign-in (authenticator app, with one-time recovery codes).
- Every change and every activation is recorded in an activity log.
- Suspending or revoking a license takes effect at the computers' next check.

## Logs and support files

- Logs are written only on the local computer (`%LOCALAPPDATA%\DocDiff\logs\`), rotated
  automatically.
- They record technical events — start-up, license checks, comparisons (mode, pages, duration),
  errors — but **no document text**. License keys, passwords and tokens are masked before anything is
  written.
- The support file (*About → Save support file…*) contains only those logs and system information
  (Windows, program and component versions). The user decides whether to send it.

## Updates

- The license administrator can announce new versions and block outdated ones; the apps only open
  `https://` download links received in a signed answer.
- Releases are published with SHA-256 checksums (see [Releases](../../../releases)) so downloads can
  be verified.

## Reporting a vulnerability

Please see [SECURITY.md](../SECURITY.md).
