---
id: reply-scout-log-2026-12-14
type: agent_log
agent: reply_scout
status: draft
---

# Daily search query

Google: `site:linkedin.com/posts "project management"`

Full URL (past 24 hours): `https://www.google.com/search?q=site%3Alinkedin.com%2Fposts+%22project+management%22&tbs=qdr:d`

Search engines this run: I fetched the Google URL with curl. It returned HTTP 200 with zero `linkedin.com/posts/` links, the same as every run since September. WebSearch with the brief's query (standard mode) returned 19 results, all `/in/` profile pages on country subdomains and no `/posts/` URLs. A second WebSearch (extended mode) with an argumentative opening-line stem, `site:linkedin.com/posts "most projects don't fail because"`, returned 9 real post URLs, but all were between about 380 and 1,400 days old.

Route used instead: curl on LinkedIn top-content hubs. The 12-11 log recommended checking second-level hubs for anything newer than 2026-09-21 before running another full crawl, so I did that only. The hub navigation on `top-content/consulting/` listed 40 parent trees today. I fetched all 40 parents and their 800 second-level hubs, which gave 4,496 distinct post URLs. **The newest was 2026-09-21, so the hubs still haven't refreshed.** I skipped the third-level crawl, since every third-level hub was fetched on 12-10/12-11 against the same frozen pool.

Some second-level posts had never been recorded by activity ID in any log, candidate or observed reply. Earlier runs rejected them "as a set" by slug and didn't list their IDs. About 97 were dated 1 August 2026 or later, and about 286 were dated 1 June or later. I triaged the June-onwards ones by slug and opened 19. Dates were decoded from activity IDs and confirmed against `datePublished` on every post opened. All 19 fetches returned a full articleBody.

# Posts considered
- https://www.linkedin.com/posts/pierre-le-manh-3a4158_the-new-pmp-exam-is-live-it-is-much-more-activity-7480757624892817408-_DaY (2026-07-08): SELECTED. Opened. PMI's CEO says the new PMP exam tests judgement in messy scenarios rather than process knowledge. The reply argues that a scenario question still has a pre-written right answer, and that the judgement calls that matter most (call the fantasy, stop the bet) are rarely among the options. 3,020 reactions, 99 comments.
- https://www.linkedin.com/posts/nikhilkmittal_our-frontend-builds-crossed-20-minutes-the-activity-7480178305703436288-9vl2 (2026-07-07): SELECTED. Opened. Zepto profiled a 20-minute build before migrating off Webpack and found one plugin was the cause. The reply explains why "migrate first" is the industry default: a migration is a fundable project with a sponsor, while measuring might show the project isn't needed. 3,363 reactions, 94 comments.
- https://www.linkedin.com/posts/marcrandolph_i-am-a-wonderful-person-to-pitch-you-walk-activity-7506763840995368960-DXcU (2026-09-18): SELECTED. Opened. Founders judge investors during courtship, when everyone behaves well, so check references with the companies that failed. The reply carries this over to project sponsors: judge them on the first piece of bad news, not at kickoff. 2,277 reactions, 245 comments.
- https://www.linkedin.com/posts/andreashorn1_the-uncomfortable-math-of-ai-transformation-activity-7485580111870787585-VjOI (2026-07-22): REJECTED. Opened. Strongest post opened (13,624 reactions, 1,000 comments; "the strategy quietly stops being anyone's job"), but Horn already has a queued candidate (2026-11-26-002), and the AI pilot/business-case theme is saturated. Best reserve if the Horn candidate is dropped.
- https://www.linkedin.com/posts/kathleenthogan_model-the-transformation-you-expect-employees-activity-7490788720879489024-tm8y (2026-08-05): REJECTED. Opened. Leaders asking for risk while keeping processes that reward predictability. The obvious reply goes through status reporting and green-watermelon, which is already saturated in the queue.
- https://www.linkedin.com/posts/addyosmani_the-new-software-development-lifecycle-with-activity-7472535945221783552-jk84 (2026-06-16): REJECTED. Opened. "The bottleneck isn't typing anymore. It's spec quality." Interesting, but it's a whitepaper launch in AI engineering terms (model plus harness).
- https://www.linkedin.com/posts/its-anu-sharma_im-convinced-the-forward-deployed-engineer-activity-7471894540660969472-Jnzh (2026-06-14): REJECTED. Opened. Forward-deployed engineers extracting SME "head knowledge". Career-role content, and a reply would mostly agree.
- https://www.linkedin.com/posts/andrewyng_one-of-the-new-buzzy-jobs-in-silicon-valley-activity-7467243316431036416-fzyJ (2026-06-01): REJECTED. Opened. FDE versus AI Engineer job market; careers domain.
- https://www.linkedin.com/posts/andrewyng_loop-engineering-is-a-hot-buzzphrase-after-activity-7477753883768029185-Fg8P (2026-06-30): REJECTED. Opened. Agentic coding loops; technical newsletter.
- https://www.linkedin.com/posts/alexwang2911_ai-tools-can-make-iteration-much-faster-activity-7473362642326339585-GfZT (2026-06-18): REJECTED. Opened. Production-readiness checklist ending in a course plug.
- https://www.linkedin.com/posts/josesilesdata_bad-data-engineers-fix-dashboards-good-data-activity-7468995151181553664-3h-5 (2026-06-06): REJECTED. Opened. Ten SQL checks list.
- https://www.linkedin.com/posts/milan-jovanovic_a-user-tells-you-something-went-wrong-when-activity-7479059269527646208--Cks (2026-07-04): REJECTED. Opened. ASP.NET tracing tutorial.
- https://www.linkedin.com/posts/oliver-aust_its-not-how-good-your-idea-is-its-how-activity-7478057893712486402-nlE5 (2026-07-01): REJECTED. Opened. Communication framework list with a branded system.
- https://www.linkedin.com/posts/patricia-yeo-45183127a_i-love-people-who-can-teach-without-making-activity-7480183400511864832-UnTn (2026-07-07): REJECTED. Opened. Generic teaching-without-ego post; agreement only.
- https://www.linkedin.com/posts/maria-ulashchenko-2b8339209_today-i-would-like-to-talk-about-a-problem-activity-7481652806140108800-a0q9 (2026-07-11): REJECTED. Opened. Women's retention in architecture; off-domain advocacy with hashtags.
- https://www.linkedin.com/posts/retielnairb_this-chart-shows-up-in-my-feed-every-week-activity-7485353740972142592-TkTT (2026-07-21): REJECTED. Opened. Colour psychology in branding; off-domain.
- https://www.linkedin.com/posts/kieranjflanagan_after-talking-with-many-high-growth-b2b-companies-activity-7497639974721433600-Wfr7 (2026-08-24): REJECTED. Opened. B2B marketing playbook list.
- https://www.linkedin.com/posts/sharanbirkaur_marketing-careers-arent-dying-because-of-activity-7503303386453217280-N4eE (2026-09-09): REJECTED. Opened. Marketing careers splitting; careers domain, ends in a question.
- https://www.linkedin.com/posts/neerja-birla_i-went-into-my-recent-conversations-with-activity-7507414768635445248-YjZ6 (2026-09-20): REJECTED. Opened. Teaching versus learning; education domain, reflective.
- Remaining ~265 unrecorded second-level posts dated June 2026 or later: REJECTED as a set. Not opened. Skimmed by slug; mostly AI tooling and model news, energy and climate, public policy, health, sport, sales and marketing.
- Remaining ~3,300 unrecorded second-level posts: REJECTED as a set. Not opened. Older than June 2026.
- WebSearch, brief's query (standard): REJECTED as a set. Only `/in/` profile pages, no `/posts/` URLs.
- WebSearch, opening-line stem (extended), 9 post URLs including Otjen, Stevens, HBR, Simmons, Huuskonen, Berg, Fassett, Flyvbjerg and Velamakanni: REJECTED as a set. All more than a year old, several are reshares of the same Flyvbjerg article, and Flyvbjerg is already covered in the queue.
- Google time-filtered URL (curl): REJECTED. Empty results page, no post links.

# Replies drafted
- queue/reply-candidates/reply-candidate-2026-12-14-001-le-manh-none-of-the-above.md
- queue/reply-candidates/reply-candidate-2026-12-14-002-mittal-the-migration-had-a-sponsor.md
- queue/reply-candidates/reply-candidate-2026-12-14-003-randolph-check-the-sponsor-in-the-bad-quarter.md

# Notes
- **A second Reply Scout session appears to have run at the same time as this one** and used the same scratch directory, /tmp/rs1214. Files I didn't create (l1/, l2slugs.txt, posts_l2.txt) appeared there, and shared files were overwritten mid-run. My first freshness check therefore counted that session's second-level hub files. I redid the whole check in a private directory (/tmp/rs1214-mine-5c6p), and every figure in this log comes from that rerun. When this log was written, that session hadn't committed anything or written any 2026-12-14 file to the queue. If it commits later, check for duplicate selections and a clashing log filename. Future runs should use `mktemp -d` rather than a fixed /tmp path.
- Supply: the hub pool has been frozen at 2026-09-21 since at least 12-03. The three selections are 87 to 160 days old. The unrecorded second-level posts mined today were a one-off: they're now recorded by ID, so tomorrow's run will find almost nothing new unless LinkedIn refreshes the hubs. It's worth asking Mark whether a daily run on a frozen pool is still useful, or whether to move to a weekly freshness check.
- Le Manh is medium risk only because he's PMI's CEO and the reply comments on the PMP. It concedes the direction and doesn't describe the exam's question formats, which we haven't verified.
- None of the three drafts has a first-person anecdote or a figure that isn't in the post. No em-dashes or hashtags in any reply body.
- No reply has been recorded as posted in observed/replies/ since 13 April 2026, so please do the daily LinkedIn search by hand.
- The SessionStart marketing critic hook failed again (Anthropic API credit balance too low).
