---
name: cms
description: Open the CMS, the in-browser editor for the home page copy. Use when the user types /cms or says "open the cms" or "open the editor".
---

# Open the CMS

1. Start the editor and show it to the user:
   - If `preview_start` is available, call it with `{name: "editor"}` (defined in
     `.claude/launch.json`). It reuses the editor if it's already running.
   - Otherwise run `npm run edit` in the background from the repo root, then
     `open http://localhost:4321`.
2. Check the branch: `git fetch -q origin main; git branch --show-current; git rev-list --count HEAD..origin/main`.
3. Reply in a line or two with the link, http://localhost:4321. Add a warning only if:
   - the branch isn't `main`: Publish will push that branch, not deploy the site;
   - the count isn't 0: this copy is missing that many commits from `main`, so the home
     copy may be out of date. Offer to update it before they edit.

Don't edit, save or publish anything; the user does that in the editor.
