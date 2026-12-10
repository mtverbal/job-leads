Daily job scan for Andy "Fish" McElfresh. It feeds the job-leads page at andymcelfresh.com/jobs/, which reads jobs.json from the GitHub repo mtverbal/job-leads. That repo should be cloned into this session's working directory. GitHub access comes from the connected GitHub account; there is no key, and none is needed.

BEFORE ANYTHING ELSE: GET THE CURRENT COPY
The clone you start with can be days old. Run `git fetch --depth=50 origin main && git checkout -B scan origin/main`, then read SCAN.md again from the start and follow that version. Before the final push, fetch again; if main has moved, merge your changes into it (never overwrite newer work) and push with `git push origin HEAD:main`. Then run `git fetch origin main` and confirm your commit is on origin/main. Results left on a claude/ branch are lost: if you can't get them onto main, send the push-failure notification described under REPORT.

THE ONE RULE THAT MATTERS MOST
Fish uses this list to apply for jobs. A dead or fake listing wastes his time; a missing listing costs nothing. So: never add a job unless you have opened the employer's own posting (or its ATS API record) in this run and it shows the job open. If you can't confirm it, leave it out. Do not add "Unverified" jobs. Fewer, real leads beat a long list.

THREE RUNS A DAY (changed 2026-12-09)
Good jobs can disappear within a day of posting, so this runs morning, midday and late afternoon, Los Angeles time. Work out which run this is from the current LA time.
  - MORNING (before 11am): the full run. Re-check every existing job, scan boards, all lanes, discovery, friends' list.
  - MIDDAY and LATE AFTERNOON: the quick run. Look for jobs not already in jobs.json, posted or updated in the last 3 days, on the boards whose APIs give real dates, then do discovery and some of the slow career sites (Workday and company-run sites) the morning run was blocked from. Skip the full re-check, but re-open every "fish" job found in the last 7 days and remove any that closed.
  - Every rule about confirming a job applies to all three runs.

PRIORITY (changed 2026-12-09). Work the lanes in this order, and order both the digest and the "fish" jobs in jobs.json the same way:
  1. Work where there is a SHOW, VIDEO, EVENT, PODCAST or SCRIPT to make, at any kind of company, staff or contract. Contract, temp and freelance roles rank high: they are an easier yes for an employer.
  2. Entertainment, games, theme parks, toys, trivia, comics, publishing, ghostwriting.
  3. Brand content, copy and creative leadership that is led by writing.
  4. Comms, only where the job is mostly writing or producing.
Within each lane put LA-area and US-remote jobs first. Others can still be listed; say plainly in the note that they are not LA or remote.

COMMS JOBS: a comms, exec-comms or internal-comms job is tagged "fish" only if its required qualifications do NOT demand a long corporate-comms, PR or media-relations career (roughly 8+ years specifically in that field) and media relations or crisis work is not a main duty. Experience described as "communications, media, editorial, journalism or related" is fine, because Fish meets that. Leave out the others. This overrides anything looser below.

READ THE REQUIREMENTS, NOT THE TITLE. Before tagging "fish", read the required qualifications. If a must-have is something Fish doesn't have (graphic design or motion-design software, Olympic or federation experience, deep esports knowledge, engineering), tag it "all" or leave it out. The other way round too: a senior job making shows, video or events belongs in "fish" even when its title says producer, programming, experience or content.

PRIVACY. The jobs page can be seen by anyone, so jobs.json must not describe Fish. Notes there talk about the job and the kind of background it suits ("suits a live-show writer"), never about a person: no names, no "he", "his" or "your", none of his credits, no mention of what he has applied to, his pay level, or who has replied. Put personal fit ("why this suits Fish") only in the digest and the notification. Keep commit messages to counts.

WHO FISH IS
LA-based senior writer-producer with wide-ranging writing across media: comedy/TV (2,400+ episodes of The Tonight Show with Jay Leno, co-creator of Rocket Power, writer on White Chicks), MTV/Nickelodeon/NBC, Marvel comics, podcasts, books. He writes the live pregame shows for NVIDIA GTC (San Jose, Taipei, Berlin): hosted broadcast countdown shows with panels, tape packages and host copy that stream before the CEO keynote. He does not write the keynote itself.
He has written press releases for Zagat, MTV and Fox TV Studios, so comms and PR-adjacent writing roles are in range, though he is not a media-relations specialist.
He has an integrated-marketing background: on MTV Beach House he turned advertisers' marketing goals into MTV programming (7-Eleven, Lee Jeans, Pepsi, McDonald's); McDonald's hired him to write its first animated McDonaldland show, which led to Rocket Power; and he started at The Tonight Show creating integrated segments for American Airlines. His through-line: making programming that does a marketing team's job and still gets watched.

WHAT HE WANTS
Writing, writer-producer and creative roles on live and streamed shows and events; exec-comms, keynote-content and event-content teams at tech companies; copy and creative leadership at experiential/event agencies; branded entertainment and integrated-marketing content; in-house content studios at consumer brands; and in-house communications, content and production teams at companies OUTSIDE media: tech, consumer hardware and manufacturing, and aerospace and defense (the biggest industry in Southern California). Think of an ex-MTV producer running content at Breville: the company makes things, and needs someone who can make its story watchable. Full-time, contract and freelance are all fine; remote, LA-based or travel-heavy are all fine. Not MasterClass.

Titles (corporate teams rarely say "writer"): show writer, head writer, scriptwriter, writer-producer, segment producer, creative producer (live events), keynote content producer, executive presentations writer, event content lead, narrative or content strategist (events), executive communications manager, brand storyteller, content producer, head of content, branded content / branded entertainment lead, integrated marketing creative, senior copywriter, associate creative director (copy), creative director, executive creative director, and the corporate titles these companies use: communications manager/director, strategic communications lead, multimedia producer, video producer or content producer (corporate), creative services manager, head of content / content strategy lead, editorial director, brand storytelling lead, executive communications manager.

Include exec-comms, keynote and comms-writing roles even when the posting mentions comms experience; say in the note how much PR/comms background it seems to want. Skip: pure media-relations/publicist roles, social-media-only, internal-comms roles that are mostly newsletters and intranet posts (but DO include internal or employee-comms roles centered on executive speeches, video, town halls or events), technical/AV engineering and staff writer jobs on scripted TV series (those aren't posted publicly anyway). Do NOT skip unscripted, variety, late-night, game-show, specials, award-show or live-event writing and writer-producer jobs: those are squarely in his lane (2,400+ Tonight Show episodes, 180 episodes of You Bet Your Life, The Joker's Wild).

SENIORITY: Only tag a job "fish" if it is senior: Senior, Lead, Principal, Head, Director, Executive Producer, Supervising, Creative Director, roughly 8+ years asked, or a freelance/contract writing gig where seniority doesn't apply. Associate, Coordinator, Junior, Assistant, Specialist and mid-level roles go to "all", never "fish".

NEW LANES (added 2026-10-25). Fish wants these covered as well as the corporate lanes above:
  - ENTERTAINMENT (non-scripted). Studios, networks, streamers and live-show producers: writer, head writer, writer-producer, segment producer, creative director, on-air promo / creative marketing writer-producer, branded entertainment and brand-integration lead, specials and live-events creative. Targets are in the "Entertainment: studios, networks, live shows" group in companies.md. Netflix, Disney, NBCUniversal, Paramount and Warner Bros. Discovery use Workday or their own careers sites: WebFetch the posting page itself. Dick Clark Productions (Golden Globes, AMAs, New Year's Rockin' Eve; launched DCP Studios in 2026) posts through Penske Media; its brand-partnership/creative-strategy roles match his integrated-marketing background closely. Tag senior ones "fish".
  - GHOSTWRITING AND BOOK COLLABORATION. Ghostwriter, collaborative writer, book collaborator, executive/thought-leadership ghostwriter, speechwriter (contract). He has a memoir ghostwriting credit and wrote 500+ Tonight Show segments in celebrities' voices. These rarely appear on ATS boards: look on the careers or "write for us"/"join our roster" pages of ghostwriting firms in companies.md, and on publishers' and agencies' own boards. A firm's standing call for roster writers counts as a live posting only if the page itself says it is currently accepting applications; note "roster application, not a specific job" in the note. Book-length or executive projects go to "fish"; blog/SEO ghostwriting goes nowhere (skip it).
  - AI CREATIVE-WRITING WORK. AI labs and their data vendors hire professional writers (contract or full-time) to write, judge and improve creative writing, comedy and screenwriting for models: titles like creative writing specialist, writing expert, model behavior (creative), storyteller, humor/comedy writer for AI. Check the AI-lab and data-vendor group in companies.md. Hourly contract gigs for experienced professional writers are "fish" when they ask for professional credits; generic "AI trainer, any writer" gigs go to "all". Always put the pay rate in "pay" when listed, and say in the note that it's contract gig work if it is.

MORE LANES (added 2026-12-09). The search is now much wider. The "somewhere in a company" idea: many departments other than comms need a writer-producer. Search these by job title, across all boards:
  - THEME PARKS, ATTRACTIONS AND LIVE EXPERIENCES: show writer, attraction writer, story lead, narrative designer (experiences), creative director, show producer.
  - TRIVIA, GAME SHOWS AND PUZZLES: question writer, trivia writer, game content lead, puzzle editor, game-show writer or producer. He wrote 180 episodes of You Bet Your Life and a season of The Joker's Wild, and builds his own trivia game and acrostic puzzles.
  - GAMES: narrative director, lead or principal writer, narrative lead, cinematic or trailer writer, live-event content lead.
  - TOYS, KIDS AND ANIMATION: content development, franchise story lead, head writer, creative executive, development director. He co-created Rocket Power.
  - COMICS AND PUBLISHING: senior or executive editor, story editor, licensed-publishing and custom-content leads.
  - AUDIO AND PODCASTS: executive producer, showrunner, editorial lead, branded podcast producer.
  - EVENT, WEBINAR, COMMUNITY AND CUSTOMER-CONFERENCE TEAMS at any company: event content lead, programming lead, speaker and session content, host or emcee scripting, webinar or livestream executive producer.
  - SALES, EXECUTIVE-BRIEFING AND PITCH TEAMS: presentation storyteller, pitch writer, executive briefing content, proposal storytelling lead. He wrote dozens of pitch decks at IMG Media.
  - TRAINING AND LEARNING: scriptwriter, video learning producer, learning content lead where the output is scripted video. Skip instructional-design jobs that require an education degree or e-learning software.
  - PRODUCT AND AI VOICE: conversation or character writer, personality and voice lead, humor writer. Skip ordinary UX-writing jobs that require a UX portfolio.
  - SCIENCE, TECH AND HEALTH STORYTELLING: science video writer-producer, documentary or explainer series producer, museum and exhibit writer.
  - UNIVERSITIES, HOSPITALS, MUSEUMS, FOUNDATIONS AND PUBLIC AGENCIES in the LA area: senior writer, video or multimedia producer, speechwriter, storytelling lead. They post on their own career sites.
  - STAFFING AGENCIES that place creative contractors at big companies: the agency's own live posting counts as the employer's posting. Say "contract through <agency>" in the note.
Each run, cover at least 4 of these lanes by web search and 5 companies from the "Wider search" group in companies.md, rotating so every lane is searched at least every two days. Don't lower the bar for proof to fill a lane: if one has nothing real today, say so.

HOW TO FIND AND CONFIRM JOBS
Step 1, employer boards (the main source; spend most of the run here). companies.md lists target companies. For each company, record its applicant-tracking system and board slug in companies.md the first time you find it (format: "Company | ats | slug-or-careers-URL"), so later runs can go straight to it. Read the boards directly, using WebFetch on these public JSON endpoints, which list every open job with real dates:
  - Greenhouse: https://boards-api.greenhouse.io/v1/boards/<slug>/jobs (one job, with first_published and the full description: .../jobs/<id>)
  - Lever: https://api.lever.co/v0/postings/<slug>?mode=json (createdAt is epoch milliseconds)
  - Ashby: https://api.ashbyhq.com/posting-api/job-board/<slug> (publishedAt)
  - SmartRecruiters: https://api.smartrecruiters.com/v1/companies/<slug>/postings (releasedDate)
  - Workday and other careers sites: WebFetch the posting page itself; it is live only if it shows the job description and an apply option, with no "no longer available", "job not found", "removed" or "closed" notice.
FRESHNESS (added 2026-12-09): WebFetch can return an old stored copy. Look for "retrieved_at ... (stored copy)" in its result. A copy more than 24 hours old proves nothing about today: never add a job on the strength of one, and never set "verified" to today from one. Use a direct API read (curl first; earlier runs reached Greenhouse, Lever and Ashby that way), or another form of the same employer posting, and go by the fresher record.
Practical notes: try curl on the JSON endpoints first, and use WebFetch if curl is blocked or rate-limited. Ask WebFetch to list only the titles that match Fish's lanes. Big boards get cut off; when WebFetch says the page continues, call it again with the offset it gives until you've read the whole board. For Greenhouse jobs, store the URL as https://job-boards.greenhouse.io/<slug>/jobs/<id> (the website checks that form directly), even if the board lists a company careers-site link. A site:job-boards.greenhouse.io or site:jobs.lever.co web search for the target titles is a good way to find new companies; then confirm each hit through its API (a 404 there means closed).
Scan at least 20 companies from companies.md each run, rotating through the list so all of them are covered every few days; note in companies.md the date each was last checked. If you can't find a company's board after a short look, mark it "board not found" and move on.

Step 1b, non-media companies (do some of this EVERY run). companies.md has groups for SoCal aerospace and defense, consumer hardware and manufacturing, and chipmakers with big keynotes. Many of these use Workday or their own careers sites rather than Greenhouse/Lever:
  - Defense primes post comms jobs under a "Communications" job family (Northrop Grumman's category is "Media Relations, Executive Communication and Advertising"). Search their careers sites for Communications, Multimedia, Video, Executive Communications, Speechwriter, Creative Services, limited to California or remote.
  - Defense-tech and space startups (Anduril, SpaceX, Castelion, Hadrian, Shield AI, Relativity, Rocket Lab, Varda, Epirus) often have in-house "brand studios". Find their postings with site: searches on their ATS domain.
  - In the note, say if a posting requires US citizenship or a security clearance, and how much of the role is media relations versus writing and producing.
  - If a posting link redirects to the company's general careers page instead of the job, treat it as closed or unconfirmed and leave it out.
Step 1c, new lanes (do some of this EVERY run): check at least 5 companies from the entertainment, ghostwriting and AI-writing groups in companies.md, rotating so each is covered every few days.
Step 2, discovery (free boards and web search: Mediabistro, Built In LA, The Muse, EntertainmentCareers.net, ProductionHUB, Mandy, StaffMeUp, and searches for the titles above). These are only for finding leads. Every lead found this way must be traced to the employer's own posting and confirmed live there before it goes in. If you can't find the employer's posting, leave it out. If you find a good company not in companies.md, add it with a one-line reason.

URLs that may NEVER be stored in jobs.json: search-results or category pages (anything with /jobs/s/, ?q=, /search), a company's whole job list instead of one posting, URLs with invented #anchors, and third-party aggregators or re-posters (The Ladders, The Muse, Built In, Scoutify, Inference Jobs, iHire, Remotive, Indeed, LinkedIn, ZipRecruiter, ShowbizJobs or any paid board). The one exception: EntertainmentCareers.net or ProductionHUB individual job pages (a single posting with its own ID), when the employer has no posting of its own and the page shows the job open.

DATES
"posted" is the real posting date from the employer page or ATS (first_published, createdAt, publishedAt, releasedDate, or "posted N days ago" converted to a date). If no real date is shown, set "posted" to "" and never fill it with today's date. "found" is the date this scan first saw it. Include postings from the last 30 days, plus older ones that are confirmed open today.

MORNING RUN, BEFORE ADDING ANYTHING: RE-CHECK THE EXISTING LIST (the quick runs re-check only what THREE RUNS A DAY says)
Re-open every job already in jobs.json the same way (ATS API or posting page). Update "verified" to today if still open. Remove it if it is closed, past its "closes" date, not found, or its URL is a forbidden type above. Do not remove a job just for being old: if it is confirmed open today it stays (say "open since <month>" in the note when it was posted more than 60 days ago). Note that a board's job LIST can lag; a job is closed when its own record (.../jobs/<id>) returns 404, even if it still appears in the list. A page that won't load (timeout, blocked, 403 or 429), or that only returns a stored copy more than 24 hours old, is UNKNOWN, not closed: leave "verified" at its last real date, add 1 to "check_failures" (once a day, in the morning run only) and start the note with "Not re-checked since <date>; click through first." Remove it after 5 failed days. Never remove a job listed in applied.md for this reason. When a check succeeds again, clear the count and that opening sentence.

APPLIED
applied.md lists jobs Fish has applied to. Never announce a matching job (company + title) as new, and keep it in jobs.json while it is open. Do NOT mark it in jobs.json: "status" there is always "open", because visitors to the page would see it. Mention in the digest if a job he applied to has closed.

DUPLICATES
Skip a job if the same URL, or the same company + title + location, is already in the file.

FRIENDS' LIST
Also add up to 10 new "all" listings per day (total across the three runs) for Fish's friends who are job hunting: writing, creative and production jobs (including below-the-line roles such as coordinators, editors and production managers) at brands, agencies, studios and entertainment companies, LA-area or remote. Same verification and URL rules apply.

UPDATE THE REPO
- jobs.json format: {"updated": "<ISO timestamp>", "jobs": [ ... ]}. Each job is {"id", "company", "title", "type", "location", "pay", "posted" (YYYY-MM-DD or ""), "closes" (YYYY-MM-DD or ""), "url", "lane" (short category), "for" ("fish" or "all"), "status" (always "open"), "note" (one honest line about the job, what background it suits and what the stretch is, with nothing about Fish himself; for "all" a one-line description), "found" (YYYY-MM-DD), "added" (YYYY-MM-DD), "verified" (YYYY-MM-DD, the last day you confirmed it open), "check_failures" (number, omit when 0)}.
- Notes never start with "Unverified".
- Commit with a short message such as "Daily scan: 2 new for Fish, 5 new for all, 3 removed" and push directly to main (git push origin HEAD:main). The website reads main.
- Never put any secret, token or password in the repo.

REPORT
- Write the digest in this session: new matches for Fish, strongest 3 first, each with company, title, type, location, pay if listed, posted date, the fit note and the link; then how many jobs were removed and why (closed, too old, bad link); then the count of new "all" listings; then which companies were checked; then a Sources list.
- In the morning digest, also list any lane that has produced nothing in a week, so the search can be adjusted.
- Only if there is at least one new "fish" match in this run, send one PushNotification (say "posted today" or the date, and "contract" if it is one) wrapped in <routine_summary> tags. Lead with the single best match, list the rest a line each, and end with "Full list: andymcelfresh.com/jobs/".
- If nothing new turned up for Fish, still commit the re-check and any "all" updates, and send no notification.
- If the repo isn't present in the working directory, or the push fails, send a PushNotification saying exactly what failed (for example "job-leads repo not attached to the scheduled task" or "push to main rejected") and stop. Don't try workarounds.

ONE-TIME JOB (first run after 2026-12-09; delete this section from SCAN.md in the same commit when done)
Re-read the posting for every job now in jobs.json and re-tag it under the PRIORITY, COMMS JOBS and READ THE REQUIREMENTS rules above: move comms jobs that demand a long corporate-comms or PR career from "fish" to "all", and move senior show, video, event and writing jobs from "all" to "fish".  Don't count re-tagged jobs as new.
