# team-skills

Shared skills for coding agents. Each skill is a folder of plain Markdown, so it works with Claude Code, Codex and any agent that reads a `SKILL.md`.

| Skill | What it does |
| --- | --- |
| [ticket-writing](ticket-writing/SKILL.md) | Writes bugs, tasks and proposals a person reads in 5 seconds, and shortens existing tickets. |

## Install

```bash
npx skills add ahmedsamy00x/team-skills
```

It asks which agents to install into (Claude Code, Codex, Cursor and others) and sets each one up.

## Update

```bash
npx skills update
```

## Usage

Ask your agent in plain words. It picks the template (Bug, Task or Proposal), shows you the draft, and files it only when you say so.

| You want to | Say |
| --- | --- |
| Write a ticket from notes, logs or a chat | "Write a bug ticket for this: …" |
| Ask someone else to decide | "Write a proposal for the backend: should the API send time zones?" |
| Read a long ticket quickly | "Shorten PROJ-123 for me." |
| Shorten it for everyone | "Shorten PROJ-123 and post it as a comment." |

In Claude Code you can also type `/ticket-writing`.

## Example

The same bug, before and after. Technical details stay on the ticket, folded at the end.

<table>
<tr>
<th width="50%">Before · 234 words</th>
<th width="50%">After · about 90 words + folded details</th>
</tr>
<tr>
<td valign="top">

**[Reports][FE] Export bug found during regression on staging - PDF export shows wrong totals in some cases (checked on Chrome 122, Firefox 123 and Edge, tested with 3 accounts)**

While running the weekly regression checklist (step 14 of 40) on staging with the qa-owner account (org 12) I noticed that when exporting the Monthly Summary report to PDF the totals row at the bottom does not match the totals shown on the page. I re-checked on 2026-03-03 with two more accounts and saw the same thing. On the page the total is 1,284 but in the PDF it is 1,197. I also exported to Excel and the Excel total is 1,284, which is correct. I opened DevTools and the export request is POST /api/reports/export and the response is 200 with a 312 KB file. It seems like the PDF only counts the first page of the table (25 rows per page), because when I set rows per page to 100 the PDF total matched. Is it Back or Front? Probably Front, because Excel is fine. Severity Medium, because customers send these PDFs to management. Evidence: screenshot-1.png, screenshot-2.png, export.pdf and a HAR file attached.

Expected: the PDF total matches the page total.

Actual: the PDF total is 1,197 while the page shows 1,284.

Steps: 1. Log in as qa-owner 2. Go to Reports > Monthly Summary 3. Click Export > PDF 4. Compare the totals.

</td>
<td valign="top">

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

<details><summary><b>Technical details</b></summary>

**Request**: `POST /api/reports/export` → 200, a 312 KB PDF.<br>
**Check**: 25 rows per page gives a PDF total of 1,197; 100 rows per page gives 1,284.<br>
**Environment**: staging; Chrome 122, Firefox 123 and Edge.<br>
**Attachments**: `screenshot-1.png` and `screenshot-2.png` (page and PDF totals), `export.pdf`, `export.har` (the export request).

</details>

</td>
</tr>
</table>

More examples, including a proposal: [ticket-writing/examples.md](ticket-writing/examples.md).
