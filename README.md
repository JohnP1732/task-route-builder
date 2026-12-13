# Task Route Builder

A one-page phone tool for handyman and moving jobs booked through apps like TaskRabbit. Paste the task details from the job email, pick where you're starting from, and get three Google Maps driving links:

1. **Start to Location 1**, with an "arrive by" time that leaves a parking cushion before the task starts
2. **Location 1 to Location 2**, when the task has two stops
3. **Last stop to home**, to get out of the neighborhood

**Open the tool:** https://johnp1732.github.io/task-route-builder/app/  
**Read the docs:** https://johnp1732.github.io/task-route-builder/

## Why it exists

Task emails list the address or addresses and the start time, but turning that into directions means copying each address into Maps by hand, figuring out when to leave, and repeating it for each leg. Partners on the same job each repeat the work. This page does it in one paste, and you can copy or share the links so everyone on the job has the same routes.

## Key points

- **No install, no account, no AI.** It's a single HTML page that runs in the phone's browser. 
- **Nothing leaves the phone.** The page has no server. The home address and the current job are saved only in that browser.
- **Survives a reload.** The current job stays on the page until you tap **End task** twice.
- **Copy, share or email.** The summary and all links come as plain text, ready for a text message, a note, or an email draft.

## Repository layout

| Path | What it is |
|---|---|
| `docs/app/index.html` | The tool. Everything (HTML, CSS, JavaScript) is in this one file. |
| `docs/*.md` | The documentation site pages |
| `mkdocs.yml` | Docs site settings (MkDocs Material) |
| `.github/workflows/deploy.yml` | Builds and publishes the site to GitHub Pages on every push to `main` |

## Status

Version 1 works with the task email format seen so far (labelled lines: Task Number, Date, Arrival Time, Where, Hands). See [How it works](docs/how-it-works.md) for the parsing rules and their limits.

Not affiliated with or endorsed by TaskRabbit or Google.
