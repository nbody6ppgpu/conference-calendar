# Conference Calendar

Astronomy conferences and their deadlines: **<https://nbody6ppgpu.github.io/conference-calendar/>**

## Get deadline reminders

In your calendar app, choose "Subscribe to calendar via URL" and paste:

```
https://nbody6ppgpu.github.io/conference-calendar/conference_calendar.ics
```

The feed contains every dated deadline (registration, abstract, funding, etc.), with alarms 7 days and 1 day before. Some apps ignore alarms in subscribed calendars, so set a default reminder there too. The feed does not contain the meetings themselves.

## Add a conference

[Open an issue](https://github.com/nbody6ppgpu/conference-calendar/issues/new?template=add-a-new-meeting.md) with the conference link, keeping `[new]` in the title. AI does the rest. If nothing happens, mention @kaiwu-astro in the issue.

## Maintain

Edit only `data/conferences.yml`; a push to `main` rebuilds and deploys the site. To check a change locally:

```bash
python3 -m pip install -r requirements.txt
out="$(mktemp -d)"
python3 scripts/build_calendar.py --markdown-output "$out/conference_calendar.md" --site-dir "$out/site"
python3 -m unittest discover -s tests
```

The automation lives in `.github/workflows/`:

- **New issue**: Claude opens a PR with the entry. A second, independent Claude run checks it against the conference site, and the PR merges only if the two agree and the automatic checks pass. Otherwise it is labelled `needs-human`. Only issues by repository members, collaborators and explicitly trusted logins can auto-merge.
- **Monthly**: a PR archives past meetings and fills in newly announced dates.

Data rules, for humans and agents alike, are in [`AGENTS.md`](AGENTS.md).

<details>
<summary>Repository settings the automation needs</summary>

- Pages source: "GitHub Actions".
- The Claude GitHub App installed, and secret `CLAUDE_CODE_OAUTH_TOKEN`.
- Secrets `CALENDAR_BOT_APP_ID` and `CALENDAR_BOT_APP_PRIVATE_KEY`: the `conference-calendar-bot` GitHub App, with read and write access to Contents, Issues and Pull requests.
- Optional variable `AUTO_MERGE_CONFERENCE`: `off` disables auto-merge.
- Optional variable `AUTO_MERGE_TRUSTED_ISSUE_AUTHORS`: comma-separated extra logins whose issues may auto-merge.

</details>
