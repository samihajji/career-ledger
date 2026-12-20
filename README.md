# career-ledger

**Your CV stopped the day you got the job. Your git history didn't.**

`career-ledger` is a Claude Code plugin that keeps an evidence-backed record of the work you
deliver as it happens, digs up the work you never wrote down, and refreshes your CV from that
record whenever you need it.

No more staring at a two-year-old CV trying to remember what you shipped.

## Why

- You've been in the role for a year or three, and the CV still describes your last job.
- When you finally sit down to update it, you remember the last month and forget the
  migration you led eighteen months ago.
- The proof is already there, scattered across commits, PR descriptions, design docs and
  review notes. Nobody has time to collect it.

The plugin builds a **ledger**: a private folder of Markdown files with one entry per piece of
work (problem, what you did, impact, evidence) and a skills matrix where every level links to
the work that proves it. The CV becomes a view of the ledger, and stops being a memory test.

## How it works

| Command | What it does |
|---|---|
| `/career-ledger:setup` | Creates your ledger (default `~/career-ledger`) and learns your git identities |
| `/career-ledger:catch-up [since]` | **For procrastinators.** Sweeps your repositories' history since a date, clusters commits into candidate accomplishments, asks which matter, and writes them up. Also takes reviews, kudos and tickets |
| `/career-ledger:log [what you did]` | After finishing something: records it from your words, the repository you're in, and its notes |
| `/career-ledger:rank [target role]` | Ranks your accomplishments in tiers by weight and CV relevance, shows what moved since last time and why, and saves the order you approve. `log` and `catch-up` tell you when it's out of date |
| `/career-ledger:update-cv <cv file> [target role]` | Compares your CV with what's new in the ledger, proposes additions, rewrites and removals, and applies the ones you approve to a **dated copy**, then keeps refining that copy as you ask in plain words. Later, name a copy and what to change to revise it again |

A typical first session:

```text
/career-ledger:setup
/career-ledger:catch-up when I joined
/career-ledger:rank
/career-ledger:update-cv ~/Documents/cv.docx
```

Once the copy is written, keep talking to it: "shorten the summary", "fit two pages",
"tailor it to this job ad". Each change is shown before it's applied, and nothing goes in
that the ledger can't back. Days later, pick up where you left off:

```text
/career-ledger:update-cv ~/Documents/cv-2026-03-14.docx make the summary broader
```

After that, run `/career-ledger:log` whenever you finish something worth remembering. It
takes a minute while the details are fresh.

## Install

In Claude Code:

```text
/plugin marketplace add samihajji/career-ledger
/plugin install career-ledger@career-ledger
```

Or from a terminal:

```sh
claude plugin marketplace add samihajji/career-ledger
claude plugin install career-ledger@career-ledger
```

## What the ledger looks like

```text
~/career-ledger/
  CLAUDE.md            owner, rules, layout (so any Claude session understands it)
  README.md            index
  CHANGELOG.md         every update, with a CV-SYNC marker: what's above it is new to the CV
  profile/             summary.md (positioning, intro drafts) · timeline.md (roles)
  accomplishments/     <employer>/YYYY-MM-DD-<slug>.md, one per piece of work
                       PRIORITIZED.md: the same entries ranked in tiers (from rank)
  skills/              <area>.md, sub-skills with level, last used, and evidence links
  _templates/          shapes for new entries
```

Each accomplishment ends with **public-safe CV bullet drafts**, so updating the CV is mostly
choosing, not writing. See [examples/](examples/) for a filled-in (fictional) entry.

## Principles built in

- **Evidence or it didn't happen.** Entries cite commits, PRs, tickets and dates; skill levels
  link to the work that proves them.
- **Accurate over flattering.** Teammates get credit, open items stay open, and numbers are
  never invented.
- **No secrets, and nothing confidential on the CV.** The ledger never stores keys or tokens.
  CV drafts generalize internal names, hosts, customers and non-public figures.
- **You approve everything.** `catch-up` and `update-cv` propose first and write only what
  you pick. The original CV is never overwritten.
- **Your data stays yours.** The ledger is plain Markdown in a folder you choose. Keep it
  private and versioned with git if you like.

## Works with

- Any git host: history is read locally. `gh` or `glab`, if signed in, add PR titles.
- Any job title: git is one source among many. Reviews, kudos, tickets and docs work too.
- CVs in Markdown, LaTeX, HTML, plain text, generator scripts and `.docx` (with a Word skill).
  A PDF is read and rewritten as Markdown.

## Contributing

Issues and pull requests are welcome, especially new CV formats and sources (issue trackers,
calendars, chat exports).

## License

[MIT](LICENSE)
