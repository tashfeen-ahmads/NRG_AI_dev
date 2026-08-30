# GitHub Profile Achievements — Runbook

Status tracker and exact steps for the badges on the `tashfeen-ahmads` profile.

> All achievements below only count activity in **public** repositories.
> Badges are awarded in batches — allow a few hours, sometimes up to ~24h.

## Status

| Achievement | Requirement | Status |
| --- | --- | --- |
| Pull Shark | 2 merged pull requests | Earned |
| YOLO | Merge your own PR with no review | Earned |
| Quickdraw | Close an issue or PR within 5 minutes of opening it | Earned |
| Pair Extraordinaire | Co-authored commit in a merged PR | In progress |
| Galaxy Brain | 2 answers accepted in Discussions | Manual, needs other people |
| Starstruck | 16+ stars on a repo you created | Manual, needs real users |
| Public Sponsor | Sponsor a developer or project via GitHub Sponsors | Manual, needs payment method |

## Tier thresholds

The first number is the plain badge; the rest add a bronze/silver/gold ring.

| Achievement | Base | Bronze | Silver | Gold |
| --- | --- | --- | --- | --- |
| Pull Shark | 2 | 16 | 128 | 1024 |
| Pair Extraordinaire | 1 | 10 | 24 | 48 |
| Galaxy Brain | 2 | 8 | 16 | 32 |
| Starstruck | 16 | 128 | 512 | 4096 |
| Quickdraw | one-time, no tiers | | | |
| YOLO | one-time, no tiers | | | |
| Public Sponsor | one-time, no tiers | | | |

---

## Quickdraw

Open an issue (or PR) and close it within five minutes. The clock starts at creation
time, so close it immediately. One issue is enough.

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
- The co-author must be a **different** account from the commit author. Listing
  yourself as your own co-author does not award the badge.
- If you squash-merge, GitHub carries the trailers into the squash commit as long as
  they are in the original commits — verify the merge commit body before relying on it.

## Galaxy Brain

Two of your replies must be marked as the accepted answer in a repository discussion.

**This one cannot be self-farmed.** Three constraints, all of which have to hold:

1. The discussion must be in a **repository's** Discussions, not the
   github.com/orgs/community forum. GitHub disabled achievement credit in the
   Community forum specifically to stop coordinated badge farming.
2. The category must use the **Q&A (question/answer) format**. Open-ended and
   Announcement categories have no "Mark as answer" button at all. A category's
   format is fixed at creation but editable in the category settings.
3. Someone **else** must mark your reply as the answer. Answering your own
   discussion and marking it yourself does not count — and worse, existing
   self-marked answers appear to block the badge entirely. If any exist, unmark
   them before expecting the achievement to land.

So the route is: find public repos with active Q&A Discussions in a stack you know
(good hunting grounds: framework and library repos with a "Q&A" or "Help" category),
answer real questions well, and wait for the asker or a maintainer to accept.

Enabling Discussions on your own repo is still worth doing — **Settings → General →
Features → Discussions** — but it earns the badge only once other people are asking
questions there and accepting your answers.

## Starstruck

16 stars on a single repository you created. Stars must come from distinct real
accounts; GitHub removes reciprocal and purchased star rings and can flag the account
for it. What actually works:

- Pick one repo that solves a real problem and polish it: clear README with a
  screenshot or GIF, install instructions, and a one-line description.
- Add relevant **topics** — this is the main discovery surface on GitHub.
- Post it where the audience is: a relevant subreddit, Hacker News (Show HN),
  dev.to / Hashnode write-up, LinkedIn, and any Discord/Slack for the stack it uses.
- Submit to curated "awesome-*" lists that match the topic.

## Public Sponsor

Sponsor any developer or project through GitHub Sponsors. Requires a payment method
on the account; the minimum tier on most profiles is $1/month.

1. Open any profile or org with Sponsors enabled and click **Sponsor**.
2. Pick a tier, and make sure the sponsorship is **public** — a private sponsorship
   does not award the badge.
3. Complete checkout. The badge appears once the first payment is processed.

Existing sponsorships can be flipped from private to public in
**Settings → Billing → Sponsorships**, which also awards the badge.
