# Family Hub

A small, private family organizer PWA: household & vehicle maintenance with auto-recurring
reminders, shared grocery lists by store, weekly meal plan, a kid's sports schedule, bills &
renewals, shared to-dos, and gift ideas.

**No personal data lives in this repo.** This is only the app shell, hosted on GitHub Pages.
All actual lists live in a separate **private** data repo, which the app reads and writes
through the GitHub API using a fine-grained access token you enter once per device
(stored only in that device's browser).

Push notifications are delivered via [ntfy.sh](https://ntfy.sh): a GitHub Actions schedule in
the data repo checks what's due twice a day, and the app itself sends "so-and-so added milk"
style updates when either of you changes a list.

## Set up your own

1. Fork/copy this repo, enable GitHub Pages (Settings → Pages → deploy from branch `main`).
2. Create a **private** repo (e.g. `family-hub-data`) with `data/*.json` files, the reminder
   workflow, and an Actions secret `NTFY_TOPIC` — see the data repo README for the layout.
3. Create a fine-grained personal access token limited to the data repo with
   **Contents: read & write**.
4. Open the Pages URL on each phone, Add to Home Screen, and enter username/repo/token.
