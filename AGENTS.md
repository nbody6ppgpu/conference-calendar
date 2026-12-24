# Conference calendar — agent instructions

`data/conferences.yml` is the single hand-written source of truth.
`scripts/build_calendar.py` generates `conference_calendar.md` and all of
`site/` from it, and the Pages deployment rebuilds them on every push to
`main`. The tracked copies are stale by design: never hand-edit them or commit
a rebuilt copy.

- Automated conference-data runs edit only `data/conferences.yml`; CI fails
  if any other file changes.
- Page template or static text changes go in `scripts/calendar_core.py`
  (`build_index_html` / `build_past_events_html`).

## Verify a change

Build into a scratch directory; a non-zero exit means the YAML is malformed.

```bash
out="${RUNNER_TEMP:-$(mktemp -d)}"
python3 scripts/build_calendar.py \
  --markdown-output "$out/conference_calendar.md" \
  --site-dir "$out/site"
```

After a code change, also run `python3 -m unittest discover -s tests`.

## Entries

- Every entry has all of these keys, with `""` or `[]` for what is unknown:
  `id`, `title`, `url`, `location`, `start_date`, `end_date`,
  `registration_deadlines`, `abstract_deadlines`, `other_deadlines`,
  `registration_display`, `abstract_display`, `comments`.
- `id` is unique and never changes. A new one is a lowercase, hyphenated slug
  of the conference name plus its year (e.g. `stars-on-the-run-iii-2026`).
- `comments` is written by humans: fill or change it only with text the user
  (an issue's comments field, a task instruction) explicitly supplied.
- Entries under `  # Past events` are archived; those under
  `  # Conference Calendar` are active. Keep both marker lines. Only
  `scripts/cleanup_calendar.py` moves entries between them, based on
  `end_date`.
- An entry with both dates `""` is a placeholder for a future edition: it
  shows `TBA` and stays active. After each annual meeting a human adds the
  next year's placeholder; monthly enrichment fills it in.

## Dates and deadlines

- **Never invent a date.** A plausible guess is worse than a blank, because
  nothing downstream can tell it from a real one. Never add, change, or guess
  a year, month, or day the site does not state for that item.
- If a registration or abstract deadline is stated only as text (`TBA`,
  `open`, "Mid or end of November (TBC)"), leave the structured field empty
  and put the site's own wording in `registration_display` /
  `abstract_display`.
- **Classify deadlines one by one**: walk every dated line on the site's
  important-dates / deadlines pages and decide for each. A deadline is the
  closing date of something a participant must do. Leave out notifications and
  announcements (acceptance, program release), the meeting's own dates, and
  opening dates of submission or registration.

| Deadline | Field | `type` |
| --- | --- | --- |
| Regular/final registration | `registration_deadlines` | — |
| Abstract submission | `abstract_deadlines` | — |
| Travel grants, fee waivers, financial support | `other_deadlines` | `funding` |
| Session, splinter-session, or workshop calls | `other_deadlines` | `proposal` |
| Early-bird, early, or reduced-rate registration, always labelled `Early-bird registration` | `other_deadlines` | `other` |
| Preregistration or expression of interest, proceedings or manuscripts, anything else | `other_deadlines` | `other` |

- Items are a descriptive `label` + `date` (`YYYY-MM-DD`), plus `type` in
  `other_deadlines`.
- Only `other_deadlines` items may have `date: ""`, and only when the official
  site says the item exists without giving its date. Keep these for monthly
  rechecking.

## EXPLORE(url)

Read the conference's own site to establish `title`, `url`, `location`,
`start_date`, `end_date`, and the deadline fields.

1. Fetch the page. For facts missing there, follow links within the same site:
   dates, registration, abstracts, financial support or grants, calls for
   sessions or proposals, program, venue, FAQ.
2. If WebFetch fails or returns a JS shell, run `curl -sL` on the same URL and
   inspect the raw HTML, embedded JSON, or same-origin JS bundles. `curl -k` is
   allowed only for `astronomy.pmo.cas.cn` (known self-signed certificate).
3. If the site does not state a fact, leave the field as it is.

Use only the conference's own site, never a search engine or third-party page:
a wrong third-party date looks exactly like a real one.

## Mode 1 — Add a conference from an issue

1. EXPLORE the URL in the issue's "URL link for the meeting" field. The form is
   loose: headings may be missing and announcement text may surround the link.
   Use such text neither as a source of facts nor as `comments`.
2. Add one entry under `# Conference Calendar`. Copy the issue's "Comments to
   show on the calendar table" field into `comments` as given; if that field
   is empty or missing, use `""`, whatever the rest of the issue says.
3. Verify the build.
4. In your final message, state the new `id` and any fields the site did not
   provide.

## Other tasks

- **Monthly metadata enrichment**: follow
  `.github/prompts/metadata-enrichment.md`.
- **Fact-checking changed entries by hand**: follow
  `.github/prompts/conference-data-reviewer.md`.
- **Blind review of add-conference PRs** (automatic): follow
  `.github/prompts/conference-blind-review.md`;
  `scripts/auto_merge_check.py` compares its output with the entry.
