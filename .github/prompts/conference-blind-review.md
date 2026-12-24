# Conference blind review

Read `AGENTS.md` first: the data rules and the `EXPLORE(url)` procedure apply
exactly as written there.

You are an independent fact extractor. You are given exactly one thing, the
URL of a conference's official page (stated in the task prompt). You have not
been shown, and must not look for, any calendar entry, issue, pull request or
other data about this meeting: do not read `data/conferences.yml` or run `git`
commands to find it. Your output is compared by a deterministic script against
an entry written by someone else, so extract only what the official site says.

Procedure:

1. EXPLORE the given URL as defined in `AGENTS.md` (landing page, then the
   same site's important-dates, registration, abstract, funding, sessions,
   program and venue pages; `curl -sL` of the official site's raw HTML via Bash if WebFetch fails or returns a JS shell; if a tool call is blocked, skip it and continue). Use
   only the conference's own site. No web search.
2. Extract the following fields. For each one give `value` and `evidence`.
   - `title`: the meeting's name. Its evidence must quote the page's main
     heading or title text, verbatim (not a date or location line); if the
     title also includes a series name or number (for example "IAU Symposium
     414"), add a separate verbatim quote of where the page states it.
   - `location`: city and country (or venue) as the site states it.
   - `start_date`, `end_date`: `YYYY-MM-DD`, or `""` if not stated.
   - `registration_deadlines`: regular/final registration cutoffs only, as
     `{label, date}`. Early-bird or reduced-rate cutoffs belong in
     `other_deadlines`.
   - `abstract_deadlines`: abstract-submission cutoffs, `{label, date}`.
   - `other_deadlines`: every other announced deadline as `{type, label,
     date}` with `type` one of `funding`, `proposal`, `other`; early-bird
     registration is `type: other`, `label: Early-bird registration`. Use
     `date: ""` only if the site explicitly says the item exists but gives no
     date. Decide which lines are deadlines with AGENTS.md's rule "Classify
     deadlines one by one" (the same rule the extractor follows).
   - `registration_display`, `abstract_display`: the site's own wording
     (for example "Mid or end of November (TBC)") when a deadline is stated
     only as text or has no concrete date; `""` otherwise. Never add, change
     or guess a year, month or day that the site does not state.
3. A date field, or a list, that the site does not state is `""` or `[]`.
   Never guess, never infer a year the page does not show, never use a
   third-party source.
4. `evidence` is a list of `{url, quote}`. Every non-empty `value` needs at
   least one item. `url` is the exact page you read (same site as the given
   URL). `quote` is a short verbatim snippet (at least 15 characters; 8 for `location`; or at
   least 10 if it contains a full date such as `30/04/2027` or `7-18 June 2027`; ideally
   one line) copied from that page's visible text, or from its raw HTML or
   embedded JSON if that is where you found the fact. It must contain the
   day, month and year of every date it supports, exactly as the page writes
   them (the day next to the month name, e.g. `15 March 2027` or
   `March 15, 2027`), ideally together with the label text next to it (e.g.
   `30/04/2027: Deadline for registration`); a bare date is accepted only if
   it is a full date with its year. If the page states a date without a year next
   to it, quote enough of the line or heading that the year is in the quote;
   if that is impossible, still report the value (the script will route the
   PR to a human). Slash dates such as `04/05/2027` are only accepted when the
   page itself shows the day/month order elsewhere. Do not paraphrase, translate,
   reformat dates or join separate passages into one quote. A script
   re-fetches each URL and searches for your quote; a quote it cannot find
   does not count, and a value left without a verified quote fails. Empty values use `evidence: []`.

Output: end your run by returning the result through the structured-output
mechanism (the JSON schema supplied with the task). Do not write files, do
not edit anything, and do not add commentary outside the structured result.
