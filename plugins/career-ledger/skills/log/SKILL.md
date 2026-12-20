---
name: log
description: Record a piece of finished work or new learning in the user's career ledger, from the prompt and the project the command runs in (git history, notes, docs). Use after finishing a feature, fix, migration, incident, launch or course, or when the user says "log this", "add this to my ledger", "record what I did" or "update my growth record". Never edits a CV.
argument-hint: "[what you did or learned, optional]"
---

# Log work into the career ledger

Turn what the user just did into ledger entries: accomplishments with evidence, skills with
levels, and profile changes. **This never edits a CV.** If the user asks for that, point them
to `/career-ledger:update-cv`.

## 0. Find the ledger

Resolve the path in this order: `$CAREER_LEDGER_DIR`, then the path in
`~/.config/career-ledger/path`, then `~/career-ledger`. If there's no ledger, run the
`setup` skill first. Read the ledger's `CLAUDE.md`: its rules, owner identities and layout
override anything here.

## 1. Gather the context

Use every source that applies:

1. **The user's words** in `$ARGUMENTS` and the conversation: what they did, why, and what
   changed.
2. **The current directory**, if it's a git repository:
   - `git log --all --since=<date after the newest ledger entry for this project> --format='%h|%ad|%an|%ae|%s' --date=short`
     filtered to the owner's identities from the ledger's `CLAUDE.md`. Look at 50+ entries
     if needed.
   - Group commits into pieces of work by merge commits (PR or MR numbers), branch names
     and topics.
   - Read the commit bodies (`git show --stat <hash>`): they carry the *why*.
3. **Nearby notes:** READMEs, docs, runbooks, design notes, changelogs the user wrote. They
   say what was risky, what was learned and what's still pending.
4. **The ledger itself:** `accomplishments/README.md`, `skills/README.md` and the top of
   `CHANGELOG.md`, so nothing is recorded twice.

If you can't state an outcome or cite evidence, ask one short question rather than guess.
Don't invent numbers.

## 2. Decide where each thing goes

| The context shows… | Goes to |
|---|---|
| Delivered work with an outcome | new `accomplishments/<employer>/YYYY-MM-DD-<slug>.md` (date = when it landed) |
| More progress on an existing accomplishment | a dated `**Update YYYY-MM-DD:**` line there; a new file only if it's distinct work |
| A tool, technique or concept used | the matching `skills/<area>.md`: new row, or a higher level with evidence |
| A new area | new `skills/<area>.md` from `_templates/skill-area.md`, plus its row in `skills/README.md` |
| A change of role, title, scope or employer | `profile/timeline.md`, and `profile/summary.md` if the positioning shifts |
| Learning without delivered work (course, lab, reading) | the skill file at `exposure` or `working`, marked "learning" |

Several separate pieces of work → several accomplishment files. Don't merge unrelated work.

## 3. Write it

- Use `_templates/accomplishment.md` for its shape. Lead with impact.
- Credit teammates honestly, and mark what's still open.
- Write 1–3 **public-safe** `CV bullets (draft)`: action verb + what + measurable impact,
  with internal names, hosts, IPs, customers and non-public figures generalized away.
- Skill levels follow the ledger's scale. Raise a level only when the new evidence meets the
  next level's definition, and link that evidence.
- Update `accomplishments/README.md` (newest first) and `skills/README.md` (highest level,
  last used, tools list).
- Add one dated entry at the **top** of `CHANGELOG.md` listing what was added or changed.
  Never move the `CV-SYNC` marker.
- Never write secrets: no keys, key IDs, tokens or passwords, even ones found in the history.

## 4. Report back

In a few lines: the files created or changed, any skill level raised and on what evidence,
and anything left out because it lacked evidence. If the ledger is a git repository, offer
to commit the changes.

If `accomplishments/PRIORITIZED.md` exists and this run added an accomplishment or changed
one's status, say that the ranking is out of date and suggest `/career-ledger:rank`. Don't
re-rank here.
