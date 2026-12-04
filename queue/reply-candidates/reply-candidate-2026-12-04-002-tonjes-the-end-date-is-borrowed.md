---
date: 2026-12-04
status: candidate
author: Mark Stringer
platform: LinkedIn
reply_to: chris tonjes
post_url: https://www.linkedin.com/posts/chris-tonjes-50416a4_how-we-left-the-mainframe-in-150-days-activity-7502826223581118464-Hn9b
post_summary: >
  Post shares the author's article "How We Left the Mainframe in 150 Days": a 1984 COBOL unemployment
  tax system (about $110M a year in collections) moved to Azure via the Raincode COBOL compiler in 120
  days after 30 days of discovery, with no change to what staff saw. Key plays: separate
  re-platforming from modernization (no business logic touched); "a bridge platform without a hard end
  date is not a bridge; it is a new legacy system"; the Raincode licence "goes away the day our
  replacement system goes live"; leaving early avoided the "last tenant" penalty. Hardest lesson:
  "Discovery finds what is enumerable. It misses what is ambient" (CICS record locking nobody had
  documented surfaced in testing). Warns against quoting "150 days" to a boss; speed came from a simple
  stack plus an experienced migration expert and staff with institutional memory. Now, "with no
  deadline pressure", they can run a real procurement for the replacement. Verified by curl of the
  post (opening paragraph only) and of the linked Pulse article (full text). Post published
  2026-09-07 per datePublished, about 88 days old. 135 reactions, 29 comments. Author dedup: no prior
  candidate, observed reply or log entry for Tonjes.
book_themes:
  - all projects are swamps
  - the project is a bet
stance: structural observation
risk: low
notes: >
  The author is unusually candid and already warns against copying the timeline, so agreeing with
  the warning adds nothing. The reply credits the "ambient" line as a description of the swamp and
  the re-platform/modernize split as a way to keep the bet survivable. Then it makes the one
  structural point the article leaves open: the bridge's "hard end date" is defined as the
  replacement's go-live, so it moves with the thing it is meant to pressure, and the article says
  deadline pressure on the replacement was deliberately removed. Mark should check the article or
  comments before posting in case the author has a fixed date elsewhere (for example a licence term
  or a contractual sunset); if so, drop the third and fourth paragraphs. The article is about a
  public-sector system, so keep the tone collegial. Uses "licence" (British spelling).
---

"Discovery finds what is enumerable. It misses what is ambient." That's the best description of a project swamp I've read in a while. Nobody documented the locking because nobody ever had to. It was the floor.

And separating re-platforming from modernization is why the swamp didn't swallow you. You kept the bet small enough that being wrong about the floor was survivable.

One thing I'd watch. You say a bridge without a hard end date is a new legacy system, and I agree. But the Raincode licence ends the day the replacement goes live. That isn't an end date. It's a date borrowed from the project it's meant to put pressure on, so if the replacement slips, the bridge's end slips with it.

You also took the deadline pressure off the replacement on purpose. Right call for the migration. But it leaves the bridge with nothing pushing it toward its own end.

The first phase worked because it was a small, honest bet. The second one needs a date of its own.

---

Of course I'm replying to these posts to market my book - https://link.springer.com/book/10.1007/979-8-8688-2205-6
