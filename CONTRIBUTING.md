# Contributing

Thanks for helping people keep their CVs honest and current. Issues and pull requests are
welcome, especially new CV formats and new sources of evidence (issue trackers, calendars,
chat exports).

## How to propose a change

1. Open an issue first for anything larger than a fix, so we can agree on the approach.
2. Fork the repository and create a branch: `feat/<short-name>`, `fix/<short-name>` or
   `docs/<short-name>`.
3. Keep commits small, with [Conventional Commits](https://www.conventionalcommits.org/)
   messages (`feat(log): …`, `fix(update-cv): …`, `docs: …`).
4. Open a pull request against `main` and fill in the template.

## Try your change locally

```sh
claude plugin validate .
claude plugin validate plugins/career-ledger
claude --plugin-dir ./plugins/career-ledger     # start a session with your version loaded
```

Then run the command you changed on a throwaway ledger
(`CAREER_LEDGER_DIR=/tmp/test-ledger`) and, for `update-cv`, a sample CV.

## Rules for skills and templates

- Skills tell Claude what to do; keep them short, ordered and testable.
- The ledger's rules (evidence, accuracy, no secrets, public-safe CV drafts, user approval
  before writing) are the point of the plugin. Don't weaken them.
- Examples must be fictional. No real people, employers or personal data.

## Review and merging

- `main` is protected: changes land only through pull requests, with passing checks and the
  maintainer's review. Force pushes and branch deletion are blocked for everyone.
- Pull requests are squash-merged, so the PR title becomes the commit message: write it as a
  Conventional Commit.
