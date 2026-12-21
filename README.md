# hope-build-app

## Lead desk

A personal lead capture and automation app (a mini CRM), built as a single HTML page that runs as a Claude artifact.

The live app is private to its owner: https://claude.ai/artifact/6BikR1nArDaktXVSEoejNg

Source: [`lead-desk/index.html`](lead-desk/index.html)

### What it does

- **Capture leads** from a form, or paste an email, DM or call notes and have Claude fill in the fields.
- **Automations**: editable if-then rules run when a lead is created or changes stage. They can add a tag, change the score, move the stage or set a follow-up date.
- **Pipeline board**: New → Contacted → Qualified → Proposal → Won / Lost, with counts, totals and search.
- **Follow-ups due**: a queue of leads due today or overdue.
- **AI follow-up emails** drafted from a lead's details, ready to copy.
- **Public web form**: a Google Form saves responses to a Google Sheet, and Lead desk imports new rows (on open, every 5 minutes while open, or on demand), tags them `web form` and runs the automations.
- **CSV export** of all leads.

### How it runs

The page uses Claude artifact capabilities, so it works fully only when opened as an artifact on claude.ai:

| Capability | Used for |
|---|---|
| `db` | Stores `leads`, `automations` and `settings` (owner-only read and write) |
| `sample` | "Fill from text" and "Draft follow-up email" |
| `downloads` | CSV export |
| `mcp` (Google Sheets `get_values`) | Reading the web form's responses sheet |

Opened anywhere else (for example as a local file), the page still loads, but nothing is saved and the AI and Sheets features are hidden.

### Web form setup

The in-app **Web form** section has step-by-step instructions. In short: create a Google Form with questions titled *Your name*, *Email*, *Phone*, *Company*, *What do you need help with?*, *Approximate budget (USD)*, *How did you hear about me?* and *Anything else?*. Link it to a new sheet (**Responses** → **Link to Sheets**), then paste that sheet's link into Lead desk and click **Connect sheet**. The sheet must belong to the Google account connected to Claude.

### Updating the live app

Edit `lead-desk/index.html`, then republish it to the artifact above.
