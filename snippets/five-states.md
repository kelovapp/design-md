# The 5 states block

A DESIGN.md says how an interface looks. It says nothing about what the screen does when there is no data, when the network is slow, when a request fails, when it works, or when the user changes their mind. In our test, the AI built the happy path and stopped there.

Paste the block below into your `CLAUDE.md`, `AGENTS.md`, `.cursor/rules/` or the top of your `DESIGN.md`. Nine lines.

```md
## The 5 states block

Every screen that loads data or runs an action ships with all five states. A screen with only the happy path is not finished.
1. Empty: no data yet. Say what goes here and give one button that creates the first item. Never an empty box or a bare "No data".
2. Loading: a skeleton shaped like the final content, not a lone spinner. Keep the layout from jumping when data arrives.
3. Error: say what failed in plain words, keep what the user typed, and give a Retry button. Never show a raw error or a stack trace.
4. Success: confirm the result where the user is looking (toast or inline), and update the screen without a reload.
5. Cancelled: a destructive or long action can be undone or aborted. Offer Undo for 5 seconds or a Cancel button, then restore the previous state.
Build the five states first, in that order, then the happy path. In your final message, list where each state lives (file and line).
```

## What we measured

One test, one prompt, Claude Sonnet 5.5, run twice from an empty folder: once with the block in `CLAUDE.md`, once without. The prompt asked for a single `index.html` with an invoices table loaded from `/api/invoices`, a delete button on each row and a create form. We then opened both files in a headless browser against a mocked API (slow empty list, a 500, a list with one invoice) and clicked.

| State | Without the block | With the block |
|---|---|---|
| Loading | none, the table headers just sit there | skeleton table with the same columns |
| Empty | a bare "No invoices." | a message and a "Create your first invoice" button |
| Error | a line of text with the status code (`Failed to load invoices (500)`), no way to retry | a plain-words message and a Retry button |
| Success | none after a delete | a toast: "Invoice for Acme deleted." |
| Cancelled | the row is deleted at once, no undo | the delete waits 5 seconds, with an Undo button; a failed delete brings the row back |

It is one prompt and one run per side, so read it as an example and not as a benchmark. The without-block file was 113 lines, the with-block file 187.

Run it on your own prompt and tell us what changed: [open an issue](https://github.com/kelovapp/design-md/issues).

---

Browse the real screens behind these DESIGN.md files on [Lookjar](https://lookjar.com/?utm_source=github).
