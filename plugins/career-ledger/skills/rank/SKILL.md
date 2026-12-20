---
name: rank
description: Rank every accomplishment in the career ledger by weight and CV relevance, in tiers, and re-rank when entries are added or change status. Writes accomplishments/PRIORITIZED.md only after the user approves the order. Use when the user asks which work to lead with, wants to prioritize or re-rank their accomplishments, prepares interview stories, or when log or catch-up reports the ranking is stale.
argument-hint: "[target role or job ad, optional]"
---

# Rank the ledger's accomplishments

The chronological index says what happened. The ranking says what to lead with. Propose an
order the user can defend in an interview, agree it with them, then write it down so the next
re-rank starts from it.

## 0. Find the ledger

Resolve the path: `$CAREER_LEDGER_DIR`, then `~/.config/career-ledger/path`, then
`~/career-ledger`. If there's none, run the `setup` skill first. Read its `CLAUDE.md`: its
rules override anything here.

## 1. Read

- Every file under `accomplishments/<employer>/`: title, status, summary, outcome, evidence,
  dated updates and CV bullets.
- `profile/timeline.md` and `profile/summary.md`: the roles and the positioning the owner is
  aiming at.
- `accomplishments/PRIORITIZED.md`, if it exists: the previous order, its criteria and its
  `Last ranked` date.
- With `$ARGUMENTS` (a target role, or a job ad pasted or given as a file): what that role
  asks for.

## 2. Rank

Use the criteria written in the existing file if there is one, so re-ranks stay consistent.
Otherwise use these, in order:

1. **Impact and risk handled:** production or customer impact, money, security, reliability.
2. **Scope and difficulty:** size, number of systems or people, how hard it was.
3. **Fit:** how strongly it shows what the target role is hired for (from the profile, or
   the argument).
4. **Proof:** real numbers, tests, before/after evidence.

Rules:

- Rank in-progress work only on what's already proven, and keep its status visible.
- Don't rank anything without evidence. Point at it instead, and suggest `/career-ledger:log`.
- Never raise an entry by overstating it. A ranking reason restates the entry; it adds nothing.

## 3. Propose

Show the user three tiers: **Lead with these** (about 3–5), **Strong support** and
**Supporting**. Each row gives the rank, the entry, one line of "why it ranks here", and the
status.

On a re-rank, mark each move against the previous file (↑ ↓ = new) and name what caused it:
a status change, a new entry, a dated update.

Ask the user to approve the order or move entries. **Write nothing until they answer.**

With a target role or job ad, show the ranking for that target only. Save it only if the user
asks, as `accomplishments/PRIORITIZED-<target-slug>.md`. The default file stays general.

## 4. Write

1. `accomplishments/PRIORITIZED.md`:
   - a short intro, the criteria, and `_Last ranked: YYYY-MM-DD._` with the reason for the
     next re-rank if one is already known (an entry about to change status);
   - one table per tier:
     `| # | Accomplishment | Why it ranks here | Status |`, each entry linked to its file.
2. If they're missing:
   - a line in `accomplishments/README.md` linking to the ranking;
   - a "See my strongest work first" row in the ledger's `README.md`;
   - `PRIORITIZED.md` in the layout section of the ledger's `CLAUDE.md`.
3. One dated entry at the **top** of `CHANGELOG.md`: "Ranked N accomplishments" or "Re-ranked",
   with the moves. Never move the `CV-SYNC` marker.

## 5. Report back

In a few lines: the top tier, what moved and why, and any entry left unranked for lack of
evidence. If the ledger is a git repository, offer to commit. Suggest
`/career-ledger:update-cv` if the top tier differs from what leads the CV.
