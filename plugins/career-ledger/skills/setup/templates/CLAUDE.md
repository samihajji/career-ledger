# Career ledger

This directory is **{{NAME}}'s career ledger**: an evidence-backed record of the work they
delivered (accomplishments), what they can do and how well (skills), and who they are
professionally (profile). It's written piece by piece, as work lands. It is **not a CV**: it's
the material a CV is built from.

It's maintained by the `career-ledger` Claude Code plugin:

| Command | What it does |
|---|---|
| `/career-ledger:log [context]` | Records new work or learning, from the prompt and the project you run it in |
| `/career-ledger:catch-up [since]` | Backfills months or years of unrecorded work from git history and notes |
| `/career-ledger:rank [target role]` | Ranks the accomplishments in tiers by weight and CV relevance, and re-ranks them as they change |
| `/career-ledger:update-cv <cv file>` | Refreshes a **copy** of the CV with what's new in the ledger since the last sync |

## Owner

- **Name:** {{NAME}}
- **Identities in git history:** {{IDENTITIES}}
- **Where work lives:** {{WORK_DIRS}}

## Layout

```
CLAUDE.md            this file: owner, rules, layout
README.md            entry point and index
CHANGELOG.md         dated log of every ledger update, newest first, with the CV-SYNC marker
profile/
  summary.md         positioning, themes, intro sentences for the CV
  timeline.md        roles: employer, title, dates, scope
accomplishments/
  README.md          index of every accomplishment, newest first
  PRIORITIZED.md     the same entries ranked in tiers (created by rank)
  <employer>/YYYY-MM-DD-<slug>.md
skills/
  README.md          skills matrix: area, highest level, last used
  <area>.md          one file per area, with sub-skills and evidence
_templates/          shapes for new accomplishment and skill files
```

The layout may evolve: add an employer folder, split a big skill area, add `certifications/`
or `learning/` once there's real content. When it changes, update this section, README.md and
the affected indexes in the same pass.

## Rules

1. **Evidence or it didn't happen.** Every accomplishment cites evidence: commits, PRs or merge
   requests, tickets, documents, dates. Every skill level links to the accomplishments that
   prove it.
2. **Accurate over flattering.** Record what actually happened, including what's still pending
   and what teammates did. Draft CV phrasing may be confident, but never inflated.
3. **No secrets, ever.** No passwords, keys, key IDs, tokens or personal data about others.
   Describe *that* a secret was handled safely, never the secret.
4. **Keep the employer's confidential details out of CV drafts.** The ledger may name internal
   systems for the owner's own memory. `CV bullets (draft)` must be public-safe: no internal
   hostnames, IPs, customer names, unreleased products or non-public figures. Generalize
   ("a 6-node Kubernetes platform", "a payments service").
5. **Absolute dates** (YYYY-MM-DD). Never "yesterday" or "last sprint".
6. **Impact first:** problem and outcome before the how. Use numbers when they're real.
7. **Cross-link** accomplishments and skills, and keep the indexes in step.
8. **Append, don't rewrite history.** Later progress gets a dated `**Update YYYY-MM-DD:**`
   line in the old file, or a new accomplishment if it's distinct work.
9. **One skill scale:** `exposure` (seen it, guided) → `working` (did it with help or
   references) → `proficient` (did it independently, end to end) → `advanced` (designed it,
   taught it, or fixed others' problems with it).
10. **The CV is never edited from a `log` or `catch-up` run.** Only `update-cv` touches a CV,
    and only a copy.
