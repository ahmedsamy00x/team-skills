---
name: ticket-writing
description: Short tickets a person reads in 5 seconds (bugs, tasks, proposals) for Jira or any tracker. Use when writing or filing a ticket, or when asked to shorten, summarise or rewrite an existing one.
---

# Ticket writing

Every ticket passes the **5-second test**: someone opening it knows what goes wrong (or what to do), where, and what "done" looks like, within 5 seconds. Every rule below serves that test.

## Modes

**Write**: the user hands you notes, findings, logs or a conversation.

1. Pick the template: **Bug** (something is broken), **Task** (a change to make) or **Proposal** (a decision someone else makes).
2. Fill it from what the user gave. When the template needs a fact you don't have (where it happens, the expected result), ask for it.
3. Run the checklist, then show the draft. File it only when the user says so.

**Shorten**: the user points you at an existing ticket.

1. Read all of it: description, every field, comments.
2. Rewrite it in the template that fits, keeping every fact the reader needs.
3. Show it in chat. Post it as a comment titled "Short version" only when asked. The reporter's description stays as written.

The work is done when the draft passes every checklist line.

## Rules

1. **Title**: `[Product][FE/BE] What goes wrong, where`, in the user's words. Add FE or BE when you know which side owns it.
2. **Symptom first**: the first sentence is what the user sees, with one real example: a URL, a record, a value.
3. **One home per fact**: when the tracker has fields for Expected, Actual or Steps, those facts live there and nowhere else. The description carries the rest.
4. **One example, not the dataset**: logs, counts, run IDs and screenshots go in attachments. The text quotes the one line that proves the point.
5. **The problem, not the investigation**: every line describes the problem or the fix. How it was found, with which tool, and when it was re-checked stay in your notes.
6. **Known or labelled**: a cause or fix goes in when it is known. A guess starts with "Guess:".
7. **Plain words**: short sentences, one idea per bullet, everyday words.
8. **Under 150 words** in the description.

## Templates

Bug:

```markdown
**[Product][FE/BE] What goes wrong, where**

**What happens**
1–3 sentences, with one real example.

**Expected** (its own field when the tracker has one)
One sentence.

**Steps** (its own field when the tracker has one)
1. Up to 5 steps, starting from a URL or a page name.

**Note** (optional)
A known cause or fix, or a labelled guess. Point to the attachments.
```

Task:

```markdown
**[Product][FE/BE] Verb + the change**

**Why**
1–2 sentences: what is wrong or missing today.

**What to do**
- One bullet per change.

**Done when**
- One bullet per check someone can run.
```

Proposal:

```markdown
**[Product][FE/BE] The decision to make**

**The problem**
1–3 sentences, with one example.

**Options**
- **A.** What it is, and its catch.
- **B.** What it is, and its catch.

**Next step**
Which do you prefer? What happens once you choose.
```

A Proposal lays out options and leaves the choice to its reader.

## Checklist

- [ ] The title names what goes wrong and where.
- [ ] The first sentence is the symptom, with one real example.
- [ ] Each fact appears once, in its own field where one exists.
- [ ] Data and logs are in attachments; the text quotes one line at most.
- [ ] Every line is about the problem or the fix.
- [ ] The description is under 150 words.
- [ ] The 5-second test passes: what, where, and what "done" looks like.

## Filing

When filing through an API or a tool, the same text can render differently in different fields: Markdown in one, wiki markup in another, literal backticks where code sits inside bold. Read the ticket back once it is filed and fix what didn't render.

For a worked before and after, read [examples.md](examples.md).
