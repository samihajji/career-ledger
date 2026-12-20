---
name: catch-up
description: Backfill a career ledger with months or years of work the user never wrote down, by sweeping git history across their repositories plus any notes, reviews or kudos they provide, then proposing entries for them to approve. Use when someone has had a job for a long time without updating their CV, asks "what have I actually done since…", wants a brag document from scratch, or before a performance review or job search.
argument-hint: "[since date or event, e.g. 2024-03-01 or 'when I joined']"
---

# Catch up on unrecorded work

For people whose CV stopped at the day they got the job. Rebuild the record from what already
exists, let the user choose what matters, then write it into the ledger the same way `log`
does.

## 0. Find the ledger

Resolve the path: `$CAREER_LEDGER_DIR`, then `~/.config/career-ledger/path`, then
`~/career-ledger`. If there's none, run the `setup` skill first. Read its `CLAUDE.md` for
the owner's identities, work directories and rules.

## 1. Set the window

- **Since:** `$ARGUMENTS` if it's a date. Otherwise ask: when the CV was last updated, or the
  start date of the current role from `profile/timeline.md`.
- **Until:** today.

## 2. Collect raw material

1. **Find repositories** under the ledger's work directories, plus the current directory:
   `find <dirs> -maxdepth 4 -type d -name .git -prune`. Show the list and let the user drop
   any that aren't theirs to mine.
2. **Read history per repository**, all branches, the owner's identities only, in the
   window:
   `git -C <repo> log --all --since=<since> --author=<id1> --author=<id2> --format='%h|%ad|%an|%s' --date=short`.
   Include merge commits from the hosting service: they carry PR or MR numbers.
3. **Ask for material git can't see**, and accept any of it pasted or as file paths:
   performance reviews, promotion write-ups, kudos messages, tickets or issue exports,
   design docs, incident reports, talks, certificates, mentoring.
4. If a hosting CLI is authenticated (`gh`, `glab`), you may list the owner's merged PRs or
   MRs in the window for titles and descriptions. Read-only.

## 3. Cluster into candidate accomplishments

- Group commits by PR or MR, branch, then topic and time. A candidate is one coherent piece of
  work with an outcome: a feature, migration, fix of something serious, automation, a
  launch, an incident handled.
- Drop noise: version bumps, formatting, typo fixes, merges of main, generated commits.
- For each candidate, read the key commit bodies and any linked notes to find the problem,
  the outcome and the scale.

Show the user **one table**, oldest first:

| # | When | Repo | Candidate | Evidence | Likely impact | Confidence |
|---|---|---|---|---|---|---|

Then ask which to record, which to merge, and what impact they remember that the history
doesn't show (numbers, who it helped). **Write nothing until they've chosen.** For long
windows, work through one quarter or one repository at a time.

## 4. Write the chosen entries

For each chosen candidate, follow the `log` skill's steps 2–3: an accomplishment file
dated when the work landed, skill rows with evidence, the indexes, and the profile timeline
if roles changed in the window. Respect the ledger's rules: no secrets, public-safe CV
drafts, accurate over flattering.

Add a single `CHANGELOG.md` entry at the top: "Catch-up <since>–<until>", listing everything
added. Don't move the CV-SYNC marker.

## 5. Report back

Summarize: how many repositories and commits were read, candidates found, entries written,
skill areas created or raised. If `accomplishments/PRIORITIZED.md` exists, say it's now out of
date. End by suggesting `/career-ledger:rank` to put the new entries in order, then
`/career-ledger:update-cv <path to CV>`.
