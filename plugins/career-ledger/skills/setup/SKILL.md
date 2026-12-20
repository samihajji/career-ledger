---
name: setup
description: Create a career ledger, a private directory that records your accomplishments, skills and roles with evidence, so your CV never goes stale again. Use when the user wants to start tracking their work for their CV, set up a brag document or career log, or when another career-ledger command finds no ledger.
argument-hint: "[directory for the ledger, default ~/career-ledger]"
---

# Set up a career ledger

Create the ledger directory from the templates next to this file, fill in the owner details,
and remember where it is, so `/career-ledger:log`, `/career-ledger:catch-up` and
`/career-ledger:update-cv` can find it from any directory.

## 1. Find out whether a ledger already exists

Resolve the ledger path in this order, and stop at the first that exists:

1. `$CAREER_LEDGER_DIR`;
2. the path stored in `~/.config/career-ledger/path`;
3. `~/career-ledger`.

If a ledger is already there (it has a `CLAUDE.md` mentioning "Career ledger"), don't
overwrite anything. Tell the user where it is and offer `/career-ledger:catch-up` or
`/career-ledger:log` instead.

## 2. Ask for what the templates need

Ask in one message, offering what you can detect as defaults:

- **Where should the ledger live?** Default `$ARGUMENTS` if given, else `~/career-ledger`.
  Recommend a private place: it's for the owner, not for publishing.
- **Name** as it should appear in the ledger.
- **Identities in git history:** default to `git config --global user.name` and
  `user.email`. Ask for others: work emails, old usernames, the name a hosting service
  writes on merge commits. These are how `log` and `catch-up` find the owner's commits.
- **Where work lives:** parent directories that hold their repositories or notes (for
  example `~/work`, `~/projects`). Optional.
- **Current role:** employer, title, start date. Optional; it seeds `profile/timeline.md`.

## 3. Create it

1. Copy `templates/` (next to this file) to the chosen directory, keeping the structure,
   including `_templates/`.
2. Replace `{{NAME}}`, `{{IDENTITIES}}`, `{{WORK_DIRS}}` and `{{DATE}}` (today, YYYY-MM-DD)
   in every copied file.
3. If a current role was given, add its row to `profile/timeline.md`.
4. Save the path: write the absolute ledger path to `~/.config/career-ledger/path`
   (create the directory). Skip this only if the path is the default `~/career-ledger`.
5. Offer `git init` in the ledger, so its history is versioned. Recommend a private
   remote or none: the ledger may hold details the employer considers internal.

## 4. Hand over

Tell the user, briefly:

- where the ledger is;
- that `/career-ledger:catch-up` is the next step if they have months or years of work
  they never recorded (it reads their git history and notes and proposes entries);
- that `/career-ledger:log` from any project, after finishing a piece of work, keeps it
  current from then on;
- that `/career-ledger:rank` orders their accomplishments by what to lead with, once there
  are a few;
- that `/career-ledger:update-cv <path to CV>` refreshes a copy of their CV whenever they
  want.
