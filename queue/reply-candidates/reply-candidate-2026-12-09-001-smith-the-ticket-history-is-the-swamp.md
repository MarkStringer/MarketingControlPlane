---
date: 2026-12-09
status: candidate
author: Mark Stringer
platform: LinkedIn
reply_to: Ryan Smith
post_url: https://www.linkedin.com/posts/ryansmithcio_eleven-months-ago-we-were-weeks-away-from-activity-7489332238921125888-Rxxy
post_summary: >
  A CIO's account of an EHR consolidation: nine platforms into one across 34 hospitals and 400
  clinics. Expecting a flood of tickets, they put 40 clinical informatics staff on manual triage,
  then built an AI triage agent weeks before go-live "not as a strategy but as a necessity." A week
  in, it was outperforming the informatics team in the highest-volume areas, so they switched it on
  and moved most of the 40 to at-the-elbow support. Over the last six months: about 321,000 incident
  tickets, about 201,000 touched by the agent (roughly 63 percent), about 15 percent routed with no
  human touch, close to 22,000 hours returned. The agent fills in category, service, urgency,
  summary and suggested team, flags sentiment, and scores change requests against historical
  outcomes. Lessons: routing accuracy doesn't scale linearly, and opening it to 400-plus assignment
  groups "gets messy fast because teams overlap in the work they actually do." Last line: "For
  years, teams resolved tickets they did not own simply because they knew how, and that teaches the
  model who did the work rather than who should have." Verified by curl of the post page (full
  articleBody). datePublished 2026-08-01, matching the activity-ID decode; 130 days old. 217
  reactions, 21 comments. Deduplication: no Smith/ryansmithcio file in observed/replies/,
  queue/reply-candidates/ or agent-logs/.
book_themes:
  - all projects are swamps
  - point of view is worth 80 IQ points
stance: reframe
risk: low
notes: >
  Selected because the post's closing lesson is framed as model bias, and the reply reframes it as
  the most useful thing the project produced. The mechanism: assignment groups are the official
  map, the ticket history is the swamp (the informal ownership, workarounds and favours nobody
  writes down), and a model trained on history has accidentally drawn the second map. "Correcting"
  routing back to official owners can strip out an informal safety net, so the first question is
  which map is wrong, not how to fix the model. Grounded in the book's swamp and stakeholder-map
  chapter. Uses only figures from the post (rounded to "hundreds of thousands" to avoid misquoting
  321,000 vs 201,000). No first-person anecdote. The post is 130 days old, so the thread is quiet.
  Adjacent: Lezhnev (2026-11-30) is about undocumented practice behind "just like today" in
  requirements; this one is about what operational data reveals after go-live, which nothing in
  the queue covers.
---

Routing accuracy not scaling in a straight line is the kind of lesson you only get by switching the thing on. And 22,000 hours back with the informatics team standing next to nurses is a real result.

But the line I keep coming back to is the last one. Teams fixed tickets they didn't own because they knew how, so the model learned who did the work rather than who should have.

I'm not sure that's bias. It might be the first accurate map you've had.

The assignment groups are the org chart. The ticket history is the swamp. Every workaround, every favour, every team that quietly picked something up because the owning team couldn't. Nobody writes that down. Now a model has, by accident, from hundreds of thousands of tickets.

So the question isn't only how to correct the model. It's which of the two maps is wrong. Some of that work should go back to its owners. Some owners stopped being able to do it years ago, and routing it to them "correctly" removes a safety net nobody knew was holding the place up.

A model that learns the informal organisation is a nuisance for routing and a gift for anyone trying to find out how the place actually runs.

---

Of course I'm replying to these posts to market my book - https://link.springer.com/book/10.1007/979-8-8688-2205-6
