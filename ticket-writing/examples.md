# Examples

## Bug: before (234 words)

```text
[Reports][FE] Export bug found during regression on staging - PDF export shows wrong totals in some cases (checked on Chrome 122, Firefox 123 and Edge, tested with 3 accounts)

While running the weekly regression checklist (step 14 of 40) on staging with the qa-owner account (org 12) I noticed that when exporting the Monthly Summary report to PDF the totals row at the bottom does not match the totals shown on the page. I re-checked on 2026-03-03 with two more accounts and saw the same thing. On the page the total is 1,284 but in the PDF it is 1,197. I also exported to Excel and the Excel total is 1,284, which is correct. I opened DevTools and the export request is POST /api/reports/export and the response is 200 with a 312 KB file. It seems like the PDF only counts the first page of the table (25 rows per page), because when I set rows per page to 100 the PDF total matched. Is it Back or Front? Probably Front, because Excel is fine. Severity Medium, because customers send these PDFs to management. Evidence: screenshot-1.png, screenshot-2.png, export.pdf and a HAR file attached.

Expected: the PDF total matches the page total.
Actual: the PDF total is 1,197 while the page shows 1,284.
Steps: 1. Log in as qa-owner 2. Go to Reports > Monthly Summary 3. Click Export > PDF 4. Compare the totals.
```

## Bug: after (about 90 words, plus folded details)

```markdown
**[Reports][FE] PDF export totals only the rows on the current page**

**What happens**
Monthly Summary shows a total of 1,284; its PDF export shows 1,197. The PDF sums only the 25 rows on the current page. Excel exports are correct.

**Expected**
The PDF total matches the page total.

**Steps**
1. Open Reports → Monthly Summary (25 rows per page).
2. Export → PDF.
3. Compare the PDF's totals row with the page.

**Note**
Guess: the PDF reads the current page instead of all rows. With 100 rows per page the totals match.

<details><summary>Technical details</summary>

**Request**: `POST /api/reports/export` → 200, a 312 KB PDF.
**Check**: 25 rows per page gives a PDF total of 1,197; 100 rows per page gives 1,284.
**Environment**: staging; Chrome 122, Firefox 123 and Edge.
**Attachments**: `screenshot-1.png` and `screenshot-2.png` (page and PDF totals), `export.pdf`, `export.har` (the export request).

</details>
```

What changed:

- The title names the fault, not the session that found it.
- The checklist step, the accounts and the re-check date are gone: none of them helps a reader fix it.
- The request, the rows-per-page check, the browsers and the attachments moved into Technical details, folded under the short part.
- Expected and Steps each appear once.
- "Probably Front" became the `[FE]` tag, and the cause is labelled as a guess.

## Proposal (about 90 words)

```markdown
**[Reports][BE] Export dates: pick how the API sends time zones**

**The problem**
Export timestamps have no time zone (`2026-03-03T01:30:00`, which is UTC), so a user in New York sees 3 Mar for something that happened on their 2 Mar.

**Options**
- **A.** The API adds `Z` to every timestamp. Clear for every client; a backend change.
- **B.** The front end reads zone-less times as UTC. No backend work; the rule lives only in front-end code.

**Next step**
Which do you prefer? Once you choose, we will match the front end and ship both together.
```
