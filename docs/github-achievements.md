# GitHub Profile Achievements — Runbook

Status tracker and exact steps for the badges on the `tashfeen-ahmads` profile.

> All achievements below only count activity in **public** repositories.
> Badges usually appear on the profile within minutes, but can take up to ~24 hours.

## Status

| Achievement | Requirement | Status |
| --- | --- | --- |
| Pull Shark | 2 merged pull requests (bronze) | Earned |
| YOLO | Merge your own PR with no review | Earned |
| Quickdraw | Close an issue or PR within 5 minutes of opening it | Earned |
| Pair Extraordinaire | Co-authored commit in a merged PR | In progress |
| Galaxy Brain | 2 accepted answers in GitHub Discussions | Manual steps below |
| Starstruck | 16+ stars on a repo you created | Manual, needs real users |
| Public Sponsor | Sponsor a developer or project via GitHub Sponsors | Manual, needs payment method |

---

## Quickdraw

Open an issue (or PR) and close it within five minutes. The clock starts at creation
time, so close it immediately. One issue is enough — the badge has no tiers.

## Pair Extraordinaire

A commit inside a merged pull request must carry a `Co-authored-by:` trailer.

```
git commit -m "Your subject line

Co-authored-by: NAME <ID+USERNAME@users.noreply.github.com>"
```

Rules that actually matter:

- The trailer goes in the **commit body**, after a blank line, at the very end.
- The email must resolve to a real GitHub account. The safest form is the account's
  noreply address: `ID+USERNAME@users.noreply.github.com`. Find `ID` at
  `https://api.github.com/users/USERNAME` (the `id` field).
- Co-authoring with **your own** account does not reliably award the badge — use a
  second person's account (or a genuine second account you control).
- If you squash-merge, GitHub carries the trailers into the squash commit as long as
  they are in the original commits — verify the merge commit body before relying on it.
- Tiers: 1 co-authored merged PR = bronze, 10 = silver, 24 = gold.

## Galaxy Brain

Requires two of your Discussions answers to be marked as the accepted answer.

1. Enable Discussions on a public repo: **Settings → General → Features → Discussions**.
2. Create a category with the **Q&A (question / answer)** format, or use the default
   "Q&A" category. Only Q&A-format categories can accept answers — Announcements and
   Open-ended categories cannot, which is the usual reason this badge fails to appear.
3. Post a question, post an answer, then click **Mark as answer** on the answer.
4. Repeat once more for the bronze tier (2 accepted answers).

Notes:

- Answering your own discussion in your own repository is the fastest route, but
  GitHub has tightened this in the past. The durable route is answering real questions
  in other projects' Discussions and having the maintainer accept them.
- Tiers: 2 accepted answers = bronze, 8 = silver, 16 = gold.

## Starstruck

16 stars on a single repository you created. There is no shortcut — stars must come
from distinct real accounts, and GitHub removes rings of reciprocal/purchased stars
(and can flag the account for it). What actually works:

- Pick one repo that solves a real problem and polish it: clear README with a
  screenshot or GIF, install instructions, and a one-line description.
- Add relevant **topics** — this is the main discovery surface on GitHub.
- Post it where the audience is: a relevant subreddit, Hacker News (Show HN),
  dev.to / Hashnode write-up, LinkedIn, and any Discord/Slack for the stack it uses.
- Submit to curated "awesome-*" lists that match the topic.
- Tiers: 16 stars = bronze, 128 = silver, 512 = gold.

## Public Sponsor

Sponsor any developer or project through GitHub Sponsors. Requires a payment method
on the account; the minimum tier on most profiles is $1/month.

1. Open any profile or org with Sponsors enabled and click **Sponsor**.
2. Pick a tier, and make sure the sponsorship is **public** — a private sponsorship
   does not award the badge.
3. Complete checkout. The badge appears once the first payment is processed.

Existing sponsorships can be flipped from private to public in
**Settings → Billing → Sponsorships**, which also awards the badge.
