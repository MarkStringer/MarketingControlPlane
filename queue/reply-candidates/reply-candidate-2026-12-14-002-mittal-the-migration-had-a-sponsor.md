---
date: 2026-12-14
status: candidate
author: Mark Stringer
platform: LinkedIn
reply_to: Nikhil Mittal
post_url: https://www.linkedin.com/posts/nikhilkmittal_zeptotechxpress-zeptoengineering-activity-7480178305703436288-vipw
post_summary: >
  Opens "Our frontend builds crossed 20 minutes. The obvious move was to rip out Webpack for
  something faster. We didn't." Before changing any config, the team profiled the whole pipeline
  and found that one plugin, Terser (JavaScript minification), was "eating 13+ minutes of every
  build". "Webpack wasn't the bottleneck." They kept Webpack, replaced Babel with SWC and Terser with
  esbuild, moved CSS optimisation to LightningCSS, parallelised compilation, and fixed a hidden
  problem where AWS CodeArtifact tokens re-authenticating every 12 hours were "quietly busting our
  Docker cache". Result: "20 minutes to 2 minutes", across 20 production apps, 600+ PRs and 5,000+
  CI runs a month. "No migration. No four-week rewrite." The lesson he draws: "we almost skipped
  measurement and went straight to migration — the industry default." Ends with a link in the first
  comment, emoji and Zepto hashtags. Verified by curl of the post page (full articleBody in
  JSON-LD). datePublished 2026-07-07, matching the activity-ID decode; 160 days old. 3,363
  reactions, 94 comments. Deduplication: no Mittal or Zepto file in observed/replies/,
  queue/reply-candidates/ or any reply-scout log. The post_url is the canonical URL from the post
  page; the hub listed it as nikhilkmittal_our-frontend-builds-crossed-20-minutes-the-activity-7480178305703436288-9vl2.
book_themes:
  - point of view is worth 80 IQ points
  - the project is a bet
  - deliver the possible not the fantasy
stance: structural observation
risk: low
notes: >
  Selected because the post names the lesson ("the industry default" is to migrate without
  measuring) but doesn't say why that is the default. The reply gives the mechanism: a migration is
  a project, with a name, a plan, a budget line and someone who gets credit for it, while profiling
  is an afternoon of unglamorous work that might show the project isn't needed. So the migration
  would have been a bet on a diagnosis nobody had made, and Webpack was the suspect because it was
  the big visible thing. It uses "point of view is worth 80 IQ points" for the profiler. Figures
  used (20 minutes, one plugin, the 12-hour token) are all the author's own. No first-person
  anecdote. Adjacent: Payne (2026-05-27, measurement pyramid) is about what to measure, not about
  why organisations prefer starting projects to measuring. Nothing else in the queue covers
  "the project exists because it's fundable, not because it's needed". The post is engineering,
  but the argument is about how work gets chosen, which is squarely book territory.
---

The interesting sentence is near the end. You almost skipped the measurement and went straight to the migration, and that's the industry default.

It's worth asking why it's the default, because it isn't stupidity. A migration is a project. It has a name, a plan, a budget line and someone who gets credit when it lands. Profiling the build is an afternoon nobody thanks you for, and it might tell you the project you were about to start isn't needed.

So the migration would have been a bet on a diagnosis nobody had actually made. Webpack was the suspect because it was the big, visible thing. The culprit turned out to be one plugin, plus a token quietly busting the cache every 12 hours.

Point of view is worth 80 IQ points, and you can get one from a profiler in an afternoon.

The cheapest thing you can do before starting a project is find out whether you need it. It's also the one thing nobody puts in the plan.

---

Of course I'm replying to these posts to market my book - https://link.springer.com/book/10.1007/979-8-8688-2205-6
