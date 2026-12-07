# Standup Update Workflow

This repo generates content for a recurring team standup. There are two formats
depending on the day of the week — always check which one applies before generating anything.

## Schedule

- Meetings are always at **1:50 PM KST**, every weekday (Mon-Fri).
- Only the Wednesday weekly (`[제당밋] VVSW 스탠딩`) is on Google Calendar. The
  Mon/Tue/Thu dailies still happen even though they aren't on the calendar, so don't
  conclude a VVSW meeting is cancelled just because the calendar has no event for it.
- **Monday, Tuesday, Thursday**: short-form daily update.
- **Wednesday**: weekly recap (covers the full week since last Wednesday's meeting).
- **Friday**: not a standup day (no meeting-format entry above covers it, per the
  Mon/Tue/Thu vs. Wed split) — if asked to generate an update on a Friday, ask the user
  which format applies.
- Every update — daily or weekly — must cover **everything since the last meeting**, not
  just a fixed calendar window. Since meetings don't happen daily, the cutoff is the
  *previous meeting day's* 1:50 PM KST, not "yesterday":
  - Tuesday's update covers since Monday 1:50 PM KST.
  - Thursday's update covers since Tuesday 1:50 PM KST.
  - **Monday's update covers since last Thursday 1:50 PM KST** (skipping the weekend).
  - Wednesday's weekly update covers since last Wednesday 1:50 PM KST.
- Since the cutoff time is now fixed (1:50 PM KST) and the cutoff day is derivable from
  today's weekday, don't ask the user for the meeting time — compute the previous
  meeting date and use `YYYY-MM-DD 13:50` directly in the JQL.

### Thursday: don't rehash what Wednesday's weekly already covered

Thursday's JQL window still starts at Tuesday 1:50 PM KST. That window overlaps with the
Wednesday weekly, so anything already reported there shouldn't be repeated on Thursday.

**`standup.py` handles this automatically.** Every Wednesday weekly run saves a snapshot
of the reported tickets to `weekly_snapshots/YYYY-MM-DD.json` (gitignored, local only).
The next VVSW daily whose window includes that Wednesday applies rules 2–4 below:
- Unchanged tickets move to a "Covered by Wednesday weekly" section. Don't report them.
- Tickets that moved get an `in Wednesday weekly; since then: …` line. Report only that
  new progress.

The snapshot is the last Wednesday run, not the Notion entry itself. If the user edited
the Notion entry by hand, or asks whether it matches, check Notion. Fall back to the
manual steps below only when the script warns `no weekly snapshot` (e.g. the weekly was
generated without the script, or on another machine):

1. Read the user's Wednesday entry on the Notion page **VVSW 주간회의**
   (https://app.notion.com/p/rideflux/VVSW-26a7b7808474800e8e2be31f02399d2a).
   - The page is huge (300k+ chars), so `notion-fetch` dumps it to a file. Read the
     file with Python or grep rather than with the Read tool.
   - Entries are arranged by date, oldest first. Each week is an h3 toggle like
     `10월 5주차 (10/28)`; the date in parentheses is that Wednesday. Inside the week
     toggle, each person has their own toggle (the user's is `에디`). That toggle holds
     the same `KEY: summary [STATUS]` bullet list that this repo generates.
2. Remove a ticket from Thursday's update (bullet list and spoken update) if it appears
   in that Wednesday entry and **nothing has changed since**: same status, and no newly
   merged or opened PR after Wednesday 1:50 PM KST.
3. Keep a ticket if it moved forward after Wednesday's meeting (e.g. `IN PROGRESS` on
   Wednesday but its PR merged since). Report only the new progress, not the background
   that Wednesday already gave.
4. Tickets that aren't in Wednesday's entry at all are reported as usual.
5. If there's no Wednesday entry (holiday, day off, or the user skipped it), skip this
   step and report the full Tuesday-onward window.

### Holidays and days off

- **Korean public holidays cancel the meeting.** When walking back to the previous
  meeting day, skip any date that is a KR public holiday and keep going to the meeting
  day before it (e.g. if Thursday is a holiday, Monday's update covers since Tuesday
  1:50 PM KST). Check with the project venv (uses the `holidays` package):

  ```bash
  .venv/bin/python -c "import holidays, datetime; print(holidays.KR().get(datetime.date(YYYY, M, D)))"
  ```

  Prints the holiday name, or `None` if it's a normal day. This also covers
  substitute holidays (대체공휴일).
- If **today** is a KR public holiday, there's no meeting — mention that to the user
  before generating anything.
- The user may also mention team/company days off that aren't public holidays (e.g.
  "we had off on Friday"). Treat those the same way: skip them as meeting days for the
  cutoff calculation. A day off on a non-standup day (Friday) doesn't change the cutoff.
- Run the Jira scripts with `.venv/bin/python`, not the system `python3` (which lacks
  `requests`/`holidays`).

## VVSW vs. VVP

**Paused as of 2026-12-07: the user is not attending the VVP daily** until that team needs
them again (if ever). Until the user says they're back:

- Only generate VVSW updates. Any request for an "update" means VVSW.
- Don't drop VVP work: it now has no other standup, and it's usually a small part of the
  user's work. `standup.py` folds VVP and ambiguous tickets into the VVSW list while
  `VVP_STANDUP_PAUSED = True`, marked `folded in from VVP (reason)`; report them like any
  other VVSW ticket. If one looks like it belongs to the VVP team rather than to the
  user's own work, ask. When the VVP daily resumes, set `VVP_STANDUP_PAUSED = False`
  (`--split-vvp` restores the split for a single run).
- The rules and the VVP schedule below are kept for when the VVP daily resumes.

When the user attends both: the VVSW one (the format in this file) and the VVP daily
(Slack huddle thread format; see the `vvp-daily-standup` memory). **VVSW updates —
daily, weekly, and the Notion entry — exclude VVP work entirely**; VVP work is reported
only in the VVP daily. Jira has no reliable label/component for this, so classify each
ticket by these signals, in order:

1. **PR repo**: any PR for the ticket is in `RideFlux/RFVVPlatform` → VVP.
2. **Ticket metadata** (for tickets without a PR yet): summary contains `[RF-VVP]` or
   `VVP`, or parent is a VVP epic/story (e.g. VV-2982 `[RF-VVP] 피드백 대응`, VV-3453
   observability) → VVP.
3. Everything else (RideFluxSW CI/merge pipeline, rf_jenkinsfile, rideflux-ci,
   RideFluxK8S, LogManagement, etc.) → VVSW.

If a ticket is genuinely ambiguous (e.g. touches both, or a VVP-adjacent infra change in
a non-VVP repo), ask the user instead of guessing. Run the same Jira/`gh` queries for
both standups and just filter; for a VVP update, the inverse filter applies.

### VVP daily schedule (paused, see above)

`[허들] RFVVPlatform 데일리` — Slack huddle in #o프로젝트_내부_vv_platform
(`C083K70R2GJ`), **every weekday including Friday**:

| Day     | Meeting (KST) | Slackbot reminder |
|---------|---------------|-------------------|
| Monday  | 13:30         | 13:25             |
| Tue–Fri | 11:00         | 10:55             |

- 5 minutes before, Slackbot posts `Reminder: @<group> 5분 뒤에 허들에서 데일리하겠습니다
  진행상황 쓰레드에 적어주세요`. Each person replies **in that reminder's thread**. To find
  it, read the channel around the reminder time (`slack_read_channel` with
  `oldest`/`latest`) and take the Slackbot reminder's `ts`. Afterwards 종우님 usually
  reposts everyone's lines as one combined top-level message. Don't treat that as the
  place to post.
- The cutoff is the **previous VVP meeting's start time**: Monday covers since Friday
  11:00, Tuesday since Monday 13:30, Wed–Fri since the previous day 11:00. Skip KR
  holidays and days off the same way as the VVSW schedule.
- Format: see the `vvp-daily-standup` memory (terse Korean lines in Slack thread style).
  Offer it as an unsent draft reply in the reminder thread
  (`slack_send_message_draft` with `thread_ts`). Don't post it directly.

### Which meeting does "update" mean?

While the VVP daily is paused (see above), always VVSW. When it resumes: if the user asks
for an update without naming the meeting, use the **next upcoming
meeting** based on the current KST time: VVP before 11:00 (13:30 on Mondays), VVSW
before 13:50 on VVSW days. If the next VVP and VVSW meetings are within about 30 minutes
of each other (Monday 13:30 vs. 13:50), or both have already happened today, ask which
one they mean.

## Cross-reference with GitHub PRs (source of truth for completion)

Jira status can lag behind reality (a ticket left "Selected for Development" or "IN
PROGRESS" after its PR already merged). Always cross-check ticket status against actual
merged PRs before finalizing the status used in the bullet list:

```bash
gh search prs --author=eforgacs-rideflux --owner=RideFlux --sort=updated \
  --json number,title,repository,state,closedAt,url --limit 100
```

`standup.py` (below) runs this and applies the rules in this section for you. They're
kept here as the spec it follows.

- PR titles in this org are consistently prefixed with the Jira key (e.g. `[VV-3018]
  ...`), so match on that to pair each PR with its ticket.
- `state` is one of `open`, `merged`, or `closed` (closed without merging — check
  `mergedAt`/use `gh pr view <n> --json state,mergedAt` if ambiguous from search
  results).
- If a PR for a ticket is `merged` but Jira still shows it as open/in-progress, treat the
  ticket as **done** in the bullet list — the merged PR is the source of truth. This lag
  is expected: a Jira automation moves tickets to Done when a release happens, so merged
  tickets sit in `IN PROGRESS` until the next release. Don't flag these as discrepancies
  or ask the user to update Jira manually.
- If a PR is still `open`, keep the ticket's Jira status (e.g. `IN PROGRESS`) as-is —
  don't downgrade based on GitHub alone.
- If a PR was **closed without merging**, don't assume it's a blocker or that work
  stalled — it may simply mean the team decided not to do the work. **Ask the user**
  what happened rather than guessing; don't report it as a blocker/problem unless they
  confirm it actually is one. If they say it was intentionally dropped, note it plainly
  (e.g. "결정: 진행하지 않기로 함") rather than framing it as something blocking them.
- Not every ticket will have a matching PR (e.g. Notion/investigation-only tickets) —
  that's fine, just fall back to the Jira status for those.

## How to get the data: `standup.py`

`standup.py` does the mechanical steps above in one run. It computes the cutoff
(skipping holidays), fetches Jira and `gh` data, matches status against PRs, applies the
VVP/VVSW split and drops noise:

```bash
if [ -f ~/.jira_env ]; then source ~/.jira_env; fi
export JIRA_EMAIL="${JIRA_ID}"
export JIRA_API_TOKEN="${JIRA_TOKEN}"
export JIRA_BASE_URL="https://rideflux.atlassian.net"
.venv/bin/python standup.py --meeting vvsw -v   # or --meeting vvp
```

- Options: `--meeting` defaults to `vvsw`; `--split-vvp` (see "VVSW vs. VVP");
  `--format daily|weekly` (VVSW; required on Fridays), `--day-off YYYY-MM-DD`
  (repeatable, for team days off the user mentions), `--today YYYY-MM-DD` (pretend
  date), `--json` (machine-readable output), `-v`/`--verbose` (details under each
  ticket; always pass it when generating an update, see below).
- Output sections: the requested meeting's tickets, **Ambiguous** (ask the user),
  **Excluded** (the other meeting's tickets, with the classification reason), and
  **Dropped** (only with `-v`). Ambiguous and Excluded are empty for VVSW while the VVP daily is paused,
  since those tickets are folded in.
- Each ticket line is `- KEY: summary [STATUS] — <MM-DD HH:MM> <event>`, with the
  reconciled status (`[DONE]` if a PR merged) and when the work happened (KST): the
  latest merge, else the latest commit, else the latest Jira status move. Use both as-is
  in the bullet list (see "Output format"). Without `-v` that line, plus any `FLAG:`, is
  all it prints; the user runs it that way.
- With `-v`, under each ticket are the Jira status, PRs, new commits, and **other
  people's PR feedback since the cutoff**. Read the
  feedback: a reviewer questioning the approach is worth raising in the update or with
  the user.
- Tickets marked `pulled in by PR activity` have no Jira update since the cutoff but
  had PR activity (commits, comments, merge). A JQL-only query would miss them.
- **Dropped** lists Epics and tickets whose only changes since the cutoff are release
  automation (moved to `Release`), no-ops (`DONE → DONE`), or a **bulk status cleanup**.
  A cleanup is the same person moving 5+ tickets to a done-category status (`DONE`,
  `Canceled`, …) within 60 seconds, like the user closing out stale tickets. A single
  ticket closed by hand is still reported, and so is anything with PR activity. The
  exception is a ticket whose only change is a Jira status move while all its PRs merged
  before the cutoff (e.g. closing a ticket today for work merged last week). That work
  belongs to an earlier update, so it's dropped too. The list is there for spot-checking,
  not reporting.
- `FLAG:` lines (e.g. a PR closed without merging) mean ask the user. See the rules
  above.
- On Wednesdays (real date, no `--today`), the weekly run saves the snapshot used by
  Thursday's dedupe. See the Thursday section above.
- Not covered by the script: the Slack reminder thread. Do that by hand as described
  above.
- Tests: `.venv/bin/python -m unittest test_standup`.
- `jira_standup.py` (plain JQL listing) still works for ad-hoc queries.
  `jira_table.py --update-doc` pushes a markdown table to the configured Google Doc.
  That's a separate, less relevant flow; don't use it unless asked. There are no cron
  jobs anymore (the daily/weekly wrappers were removed in VV-2942 after failing
  silently for months).

## Output format (every update, daily or weekly)

Every update has two parts, always printed in this order:

### 1. Bullet list

One line per Jira ticket, **grouped by topic/theme**, in this format:

```
- KEY: summary [STATUS] — <when it happened, KST>
```

Every bullet ends with a short timestamp showing the work falls inside the window, e.g.
`— 12/4 16:50 머지`, `— 12/7 11:27 커밋, PR 리뷰 중`, `— 12/3 16:32 시작, 12/7 13:42까지
리뷰 반영 커밋`. Take it from the time at the end of the script's ticket line (`merged`
→ 머지; `commit, PR open` → 커밋, PR 리뷰 중). People
have asked whether every listed ticket really happened since the last meeting, and the
timestamps answer that. Start the posted list with `(지난 미팅 M/D HH:MM 이후)`. The
spoken update doesn't need timestamps.

Group by theme/project area (e.g. Jenkins infra, SAD CR automation, GitHub/Slack
notification work, RTV bugs, docs, etc.) rather than raw `updated` order or status. This
applies to every day's bullet list, daily or weekly — not just the Wednesday recap. Within
each topic group, list tickets in whatever order reads naturally (e.g. status or recency);
there's no required sub-sort. This is the same raw-ish list `jira_standup.py` prints —
just grouped by topic instead of by updated date.

### 2. Spoken update (Korean, then English translation)

After the bullet list, print the natural-language spoken version:

- **Korean version first** — this is what actually gets read aloud / posted to Notion.
- **English translation second** — for the user's own review only, not what gets
  posted/spoken.
- **Do not mention Jira ticket numbers** (e.g. VV-3114) anywhere in the spoken update —
  describe the work in plain language only.

## Daily format (Mon/Tue/Thu)

The spoken portion is structured in Korean around three sections, based on tickets
updated since the last meeting:

1. 지난 미팅 이후 한 일 (What I did since the last meeting)
2. 오늘/다음 할 일 (What I plan to do today / next)
3. 블로커 (Any blockers)

Keep it short — this is a spoken daily standup update, not a full report.

## Weekly format (Wed)

Triggered by this recurring Slack reminder:

> Reminder: 30분 후 스탠딩입니다. 스탠딩 전에 노션에 아래 내용을 간단히 작성해주세요!
> 1. 지난 일주일 동안 한 일
> 2. 현재 하고 있는 일 혹은 다음 일주일 동안 할 일
> 3. 겪고 있는 문제나 막힌 일

The spoken portion is structured in Korean around these three sections:

1. 지난 일주일 동안 한 일 (What I did in the past week) — pull from Jira tickets
   updated since last Wednesday's meeting, grouped by theme/project area (e.g. Jenkins
   infra, GitHub/Slack notification work, SAD CR automation, RTV bugs, etc.) rather than
   as a flat list.
2. 현재 하고 있는 일 혹은 다음 일주일 동안 할 일 (What I'm currently doing / plan to do
   next week) — based on tickets still `IN PROGRESS` / `진행중` or `Selected for
   Development` / `개발예정`.
3. 겪고 있는 문제나 막힌 일 (Problems or blockers) — ask the user directly if not
   evident from ticket status/comments; don't fabricate blockers.

## Publishing

Don't push anything to Slack or Google Docs automatically — this is a content generation
aid only, unless the user explicitly asks to publish somewhere.

**Exception: Wednesday weekly → Notion.** On Wednesdays, after generating the update,
add the user's entry to the Notion page **VVSW 주간회의**
(https://app.notion.com/p/rideflux/VVSW-26a7b7808474800e8e2be31f02399d2a) directly
instead of having the user copy-paste it:

- Find this week's h3 toggle (`11월 2주차 (11/11)` style, newest at the bottom of the
  page — see the Thursday section above for how to read the huge fetch dump). Other
  teammates usually create it before the meeting; if it doesn't exist yet, ask the user
  rather than creating the week heading yourself.
- If an `에디` toggle already exists in that week, ask before overwriting it.
- Otherwise insert a new toggle inside the week toggle with `notion-update-page`
  `update_content` (anchor `old_str` on the end of the previous person's toggle, not
  `replace_content` — the page is huge). Contents: first line `에디`, then the
  topic-grouped bullet list only, formatted like previous weeks — a plain topic-label
  line, blank line, then `- KEY: summary [STATUS] — <timestamp>` bullets, with Notion markdown escapes
  (`\_`, `\[`, `\]`, `\*`). Wrap filenames that look like domains (`foo.launch.py`,
  `librf_rti.so`) in backticks, or Notion auto-links them (which also breaks later
  `old_str` matches).
- Tickets/PRs keep moving right up to the meeting. If the user asks for a refresh, re-run
  `standup.py` (this also overwrites the Wednesday snapshot, keeping it in sync with what
  was posted) and patch only the changed lines with targeted
  `update_content` (include the next bullet's key in `old_str` — last week's entry often
  has identical lines).
- Don't post the spoken update (Korean/English) — that stays in the terminal for the
  user to read aloud.
- Leave any other blocks in the week toggle (e.g. teammates' empty placeholder
  `<toggle></toggle>`) untouched.
