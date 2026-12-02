---
date: 2026-12-02
status: candidate
author: Mark Stringer
platform: LinkedIn
reply_to: Micah Piippo
post_url: https://www.linkedin.com/posts/micahpiippo_uncomfortable-truth-your-updated-schedule-activity-7497955956388048896-bm20
post_summary: >
  Micah Piippo argues that an updated schedule can still lie because the remaining durations may
  not be believable even when actual dates are right. His check is Performance Against Duration
  (PAD), actual duration divided by planned duration for comparable completed activities. If similar
  work runs at 1.2, a schedule showing six months remaining is roughly 7.2 months. He then suggests
  copying the schedule, applying historical PAD to applicable future activities and recalculating.
  Tips: use comparable work, use the average but check the median, focus on critical and
  near-critical work, do not confuse PAD with productivity (the original duration may have been
  bad), compare history with what the recovery plan requires, and use other signals too. Closes with
  "catch bad assumptions before they become bad dates." Verified by direct fetch of the post page
  (full text). Published 2026-08-25, about 99 days old at time of drafting. 47 reactions, comment
  count not shown. Dedup: no match for the author in observed/replies/ or queue/reply-candidates/.
  Five older posts by the same author were rejected unopened in the 2026-11-30 log (published
  before June 2026). This is a different, newer post.
book_themes:
  - bad news is data
  - all projects are swamps
stance: extension
risk: low
notes: >
  The post is practical and mostly right, so the reply concedes that and adds one thing the post
  does not mention: PAD measured on completed activities is censored. The activities running badly
  are still open and have no PAD yet, so the historical factor is likely to understate exactly when
  the schedule is worst. The numbers in the reply (fifty activities at 1.1, one open activity at
  thirty days against ten planned) are a hypothetical illustration, not data from any real
  schedule. Mark should check he is comfortable with the statistical claim, which is the standard
  right-censoring point: it is true that unfinished work cannot contribute a final ratio, and that
  its current elapsed/planned ratio is a lower bound on its final ratio. Estimation has been heavily
  covered in the queue; this is a measurement-bias point, not an estimation-politics one. Adjacent:
  2026-11-26-002 (Horn, the bet comes before the count) and 2026-11-27-003 (Funke, the first revised
  number).
---

The warning not to read PAD as productivity is the right one, and the manager-math version is a good fast check.

One thing I'd add before applying 1.2 to the remaining work. PAD only exists for activities that have finished. The ones running badly are still open, so they aren't in the average yet.

Say the first fifty activities came in at 1.1. Meanwhile one activity is on day thirty of a planned ten. It has no PAD, because it doesn't get one until it ends. Its current ratio is already 3.0 and can only go up.

So the historical factor likely understates exactly when the schedule is in the most trouble. I'd count every open activity that has passed its planned duration at no less than its current ratio, then see what the average does.

The bad news is already visible in the schedule. It just hasn't reached the column yet.

---

Of course I'm replying to these posts to market my book - https://link.springer.com/book/10.1007/979-8-8688-2205-6
