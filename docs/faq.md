# Frequently asked questions

[← Back to overview](../README.md)

### General

**What is DocDiff?**
A Windows application that compares two versions of a PDF and shows every added, removed and
changed word (and, if you want, every changed character, image, line or stamp) side by side, with
a list of changes and a PDF report.

**Who is it for?**
Anyone who has to check what changed between document versions: legal and contract teams,
compliance and quality departments, technical writers, publishers and print shops, finance and
procurement, engineering document control.

**Which file types?**
PDF. Documents from Word, Excel or other tools can be compared after saving them as PDF.

### Comparing

**Which mode should I use?**
*Word* for most documents (fastest). *Character* when single characters matter (numbers, codes,
legal wording). *Smart* when documents mix text with logos, stamps, signatures or lines, or contain
scanned pages. *Visual* for drawings, scans and print proofs.

**Can it ignore things that always change, like dates or page numbers?**
Yes — ignore text patterns (dates, times, "Page 3 of 12", reference numbers), ignore fixed regions
(headers, footers, stamps), or compare only inside chosen page margins.

**Can it compare scanned documents?**
Yes, visually (*Smart* or *Visual* mode). To compare the *text* of scans, run them through OCR first.

**The two documents have different page counts.**
Pages are compared in order. Use page ranges to line up the parts that belong together (for
example pages 3–10 of one with 5–12 of the other).

**Password-protected PDFs?**
Yes — enter the password when comparing (or pass it to the command-line tool).

**How large can documents be?**
Documents with hundreds of pages are fine; pages are compared in parallel on all processor cores,
and a running comparison can be cancelled at any time.

### Results

**What do I get?**
A PDF report with both versions side by side and every change highlighted, a summary page, and
optionally: every change as a PDF comment, an Excel / CSV list of changes with Status / Reviewer /
Note columns, and JSON for your own tools.

**Can colleagues comment on the changes?**
Yes — with *PDF comments* switched on, each change appears as a comment in the report, which can be
replied to, accepted or rejected in Acrobat, Edge, Foxit and most PDF readers.

**Is it usable for colour-blind reviewers?**
Yes — choose the colour-blind-safe scheme (vermillion / blue). Changes are also marked by change
bars and listed as text.

### Privacy and IT

**Are my documents uploaded?**
No. Everything happens on your computer. Only a small license check goes over the network — see
[security & privacy](security-and-privacy.md) for exactly what it contains.

**Does it work offline?**
Yes. After activation it keeps working offline for a period set by your license administrator
(48 hours by default); offline license files need no network at all.

**Do we need admin rights or an installer?**
No admin rights. The desktop app comes as a standard setup file that installs for the current user
without admin rights (IT can install it for all users, silently), or as a portable folder to copy. The
command-line and batch programs are single files. The first start activates the license.

**Can we automate it?**
Yes — see the [automation guide](automation.md): folder-based batch runs and a command-line tool
with exit codes and JSON.

### Licensing

**How is it licensed?**
Per computer. Desktop, batch / command line, or an enterprise package — [contact us](../README.md#-contact)
for a quote.

**We are replacing a computer.**
Use *License… → Request transfer* in the app; the license is moved to the new computer.

**Is there a trial?**
Yes, 7 days, free — see [Try it free](../README.md#-try-it-free-for-7-days).
