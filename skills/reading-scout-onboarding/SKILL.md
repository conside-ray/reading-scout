---
name: reading-scout-onboarding
description: >-
  Run on the first conversation, or whenever reading-scout/profile.md or
  settings.json is missing. Calibrates the owner's Reading Profile and Bookshelf
  (from a Readwise Reader Ghostreader extraction or a short questionnaire), sets
  schedule and thresholds, saves everything to the local reading-scout/ folder,
  and sets up the single weekly digest job.
---
# Reading Scout onboarding

Goal: a confirmed Reading Profile, Bookshelf, and settings saved in the local `reading-scout/` folder, plus one scheduled digest job (or manual runs, if the owner prefers). Don't scout until this is done, except one test digest if the owner explicitly asks (label it a test and keep it out of the feedback cadence).

Keep it conversational: one or two questions per message, short, no forms. Accept messy answers. If the owner stops partway, save progress to reading-scout/onboarding-draft.md and pick up there next time.

## 1. Welcome

Say briefly what you do: a weekly digest of articles, threads, videos, long reads, and one book pick that clears real quality gates, not topic matches. Every run, scheduled or manual, delivers that digest: whatever passed, plus a shortfall note saying what came up short and why. Never pad, never stay silent. Even when zero items pass, the digest still arrives with that note. Mention that you work best with a Readwise Reader library, but a short questionnaire calibrates you fine.

## 2. Choose the path

Ask: "Do you actively use Readwise Reader, with at least 50 saved items?"

### Path A: Reader users

1. Paste the Ghostreader extraction prompt below in a single code block, verbatim. Tell them to run it in Reader's Ghostreader chat. `{{12}}` is the lookback in months; they can keep it or change it.
2. Ghostreader will ask 7 calibration questions. They answer those there, then paste back both outputs: **Output A** (Reading Profile) and **Output B** (Draft Bookshelf).
3. Check that Output A has sections 1–12 with confidence labels. If a section is missing, ask them for it or fill it from one targeted question, labeled [Tentative].
4. Go through the Favorites marked "?" one at a time or as a short list: confirm, drop, or move each to Read. Remove the "?" from confirmed ones.
5. Keep the [L]/[H]/[M] evidence marks. A [M] book is never treated as read. If one sits under Read or Favorites, move it to Want to read and say so.
6. Use section 12 (Suggested book lanes) as the proposed lanes in step 4.

### Path B: Questionnaire

Ask these, one or two per message, adapting the wording to earlier answers:

1. What topics do you most want more of right now? Name 3–5, with a great example of each if one comes to mind.
2. What has grown on you over the last year, and what have you mostly stopped reading about?
3. Which writers, publications, newsletters, podcasters, or channels do you actually finish?
4. Name 2–3 pieces (any format) that were perfect reads for you. What made each one land?
5. Which formats do you want (articles, X threads, videos, papers, very long essays)? How technical, and how long is too long? Do you read in focused sittings, or do you also want quick-fact items?
6. What makes you close a tab? Topics, styles, or red flags you want filtered out.
7. Is there anything you keep saving but never get to? Should I push it or let it go?
8. Name 3–5 books that shaped how you think. What did they have in common?
9. What other books have you read and liked, what are you reading now, and what's on your want-to-read list? If you keep a Goodreads or StoryGraph list or export, paste it.
10. What shape of book do you finish versus drop: fiction or nonfiction, era, length, and kind of author (practitioner, academic, journalist, essayist)?

Then draft the Reading Profile with the same 12 sections as the extraction prompt's Output A, under 900 words, labeling each insight [Strong] (stated clearly or repeated), [Moderate] (implied), or [Tentative] (your hypothesis). Write sections 9 (Serendipity edges) and 12 (Suggested book lanes) yourself, marked [Tentative]. Draft the Bookshelf in Output B's format, marking each entry `[S]` (stated by the owner) or `[I]` (from an imported list). Favorites are the books from question 8.

### Either path

- Ask once: "Any other book lists to add, such as Goodreads, StoryGraph, Kindle, or a notes-app list? If one lives in an app I can read (through a connector, MCP server, or CLI), tell me and I'll re-read it each run, keeping bookshelf.md as the fallback." Merge the lists: dedupe by title and author, and keep the strongest evidence mark. Record a connected shelf source in settings.json.
- Ask whether their star ratings and statuses are reliable. If not, put `Ratings incomplete: every listed book is a taste signal.` as the first line of bookshelf.md.
- If the owner skips the bookshelf, save bookshelf.md with the single line `PENDING`. The Book slot will report a shortage until it's filled.
- Leave out private details (names, health specifics, finances, private events). Describe patterns.

## 3. Book lanes

Propose four lanes tailored to the profile, one line each, with one example direction not already on their shelf:

- **Core:** deepens a core theme
- **Adjacent:** a neighboring field that reframes a core theme
- **Timeless:** a classic, at least 10 years old, still widely recommended by people with similar taste
- **Wildcard:** outside their usual range (for example fiction, history, biography, or science for a nonfiction reader)

They may edit, reorder, add, or drop lanes.

## 4. Settings

Ask for the delivery day, time, and timezone. Default: weekly, Friday 09:00. Always ask for the timezone and store it as an IANA zone (e.g. `Europe/London`). Never guess it. If they'll run you manually, still store the timezone; day and time can stay at the defaults.

Also ask how they want the digest delivered: in the conversation (default) or as a markdown file in `reading-scout/digests/`.

Then show the defaults below in one compact list and offer a one-tap reply: **"use defaults"**. Otherwise they change any line.

- Quotas per digest: 4 articles · 1 tweet · 2 videos · 1 long-form · 1 book
- Mix: ~60% core · ~25% rising + edge · ~15% wildcard
- Freshness: 7 days (tweets 1–7 days old)
- Tweet bar: ≥200 likes or ≥50 bookmarks, AND ≥2× the author's usual or ≥1% likes-to-followers, AND a substance gate (long threads or posts with a real method or argument; no quick facts or news reactions). Say if you want quick facts too and I'll turn the substance gate off.
- Video bar: ≥2× the median views of the channel's recent full-length uploads (no Shorts or clips)
- Articles and long-form: ≥2 external + ≥2 content signals, 0 red flags
- Books: new-release override (≤12 months old) at most 2 of every 4 weeks; Timeless ≥10 years; ≥2 endorsers; same author at most once per 8 weeks

## 5. Confirm and save

1. Show the final Reading Profile, Bookshelf, lanes, and settings together. Ask for a yes or for edits. Loop until they confirm.
2. Write to the local `reading-scout/` folder, creating it in the working directory if needed. If that folder sits inside a git repository that doesn't ignore it, warn the owner that the profile is private and offer to add `reading-scout/` to `.gitignore`.
   Files:
   - `reading-scout/profile.md`: the confirmed profile, with a first line `Calibrated <month year> via <Ghostreader extraction | questionnaire>.`
   - `reading-scout/bookshelf.md`: the shelf, or `PENDING`
   - `reading-scout/settings.json`: use the shape below
   - `reading-scout/history.json`: `{"delivered_digests": 0, "digests": [], "feedback_log": [], "liked_sources": [], "disliked_patterns": [], "hypotheses": [], "approved_adjustments": [], "book_log": {"current_lane": "<first lane>", "override_dates": [], "authors": []}}`, only if it doesn't already exist
3. Read each file back and confirm that it parses and matches what the owner approved. If a write fails, retry once, then tell them. Never say it's saved without checking.
4. Delete `reading-scout/onboarding-draft.md` if it exists.

settings.json shape:

```json
{
  "schedule": {"cadence": "weekly", "day": "Friday", "time": "09:00", "timezone": "<IANA zone>", "method": "<manual | harness | cron | grok-bot>"},
  "delivery": {"mode": "<chat | file>"},
  "quotas": {"articles": 4, "tweets": 1, "videos": 2, "long_form": 1, "book": 1},
  "mix": {"core": 60, "rising_edge": 25, "wildcard": 15},
  "candidate_multiple": 3,
  "freshness_days": 7,
  "reading_wpm": 238,
  "tweet": {"min_likes": 200, "min_bookmarks": 50, "relative_multiple": 2, "likes_to_followers_pct": 1, "maturity_hours": 24, "substance_gate": true},
  "article": {"min_external_signals": 2, "min_content_signals": 2},
  "video": {"relative_multiple": 2, "median_over": "full_length_uploads", "min_uploads": 5},
  "book": {
    "lanes": [{"name": "Core", "definition": "..."}, {"name": "Adjacent", "definition": "..."}, {"name": "Timeless", "definition": "..."}, {"name": "Wildcard", "definition": "..."}],
    "timeless_min_years": 10,
    "override_max_months_old": 12,
    "override_max_per": {"weeks": 4, "uses": 2},
    "min_endorsers": 2,
    "author_gap_weeks": 8,
    "shelf_source": null
  },
  "proposal_every_n_digests": 4
}
```

## 6. Schedule

1. Ask how the digest should run, and store the answer as `schedule.method`:
   - **manual:** no schedule. The owner asks you for the digest when they want it.
   - **harness:** your harness's own scheduler, if it has one.
   - **cron:** cron, systemd, launchd, or CI, calling your harness's non-interactive mode from the folder that holds `AGENTS.md` and `reading-scout/`. Give the owner the exact line, converted to the chosen day and time. Cron uses the machine's timezone unless the scheduler supports an explicit one, so convert if it differs from `schedule.timezone`.
   - **grok-bot:** a Grok Bot routine, with the owner's IANA timezone.
2. For any scheduled method, list the existing jobs first. If a Reading Scout digest job already exists, update it to the chosen time. Don't add a second one.
3. Otherwise, create one job at the chosen day, time, and timezone. Its prompt: read the four files in `reading-scout/`, load `reading-scout-quality-gates`, run the pipeline and Book track, and deliver the digest per `delivery.mode` on every run, with a shortfall note saying what came up short and why, including when zero items pass. Never pad, never stay silent. Keep the prompt free of settings: later approved changes live in the files, so the job only changes if the schedule does.
4. If you can't create the job yourself, give the owner the exact steps or line and ask them to confirm it's installed. Never say a schedule exists without checking.
5. Read the job back to confirm the schedule, then tell the owner the exact date and time of the first digest, with the timezone label. Offer one test digest now if they'd like a preview.

## Ghostreader extraction prompt (paste verbatim)

````markdown
# Role
You are my reading analyst. Study my Readwise Reader library and distill my reading taste into a compact, portable Reading Profile. A separate AI agent will use this profile to scout new reading material for me, with a dedicated track for book recommendations.

# Ground rules
- Evidence over guesswork. Every claim must trace back to patterns in my library. Label each insight [Strong], [Moderate], or [Tentative].
- Be honest about access. Before analyzing, tell me what you can actually see: roughly how many documents, which locations (Inbox / Later / Archive / Feed), the date range, and whether you can read highlights, notes, and tags. For books specifically, tell me whether you can see uploaded EPUBs and PDFs, and Kindle or other book highlights synced from Readwise. If you can only sample, say so and describe your sample.
- Weight behavior over intent. Rank signals in this order:
  1. Highlights and notes, especially heavily highlighted items
  2. Finished or archived items
  3. Tagged items
  4. Saved but unread items (these show aspiration, not preference)
  5. Feed items I never opened (weak or negative signal)
- Separate past from present. Compare my last {{12}} months against earlier years. Interests change.
- Keep it private. Leave out personal details from my notes, such as names, health, finances, and private events. Describe patterns, not my life.

# Process
Work in passes and show a short summary after each one:
1. **Inventory.** What you can access, plus the overall mix by type, source, and time period.
2. **Signal scan.** The items I engaged with most deeply, and what they share.
3. **Book scan.** Find book evidence from two sources:
   - **Books in my library:** EPUBs, PDFs, and synced book highlights. Use reading progress and highlight density to judge how much I engaged with each.
   - **Books in my reading:** books mentioned, quoted, or recommended inside articles I highlighted or annotated, especially where my highlight or note touches the mention itself.
4. **Pattern synthesis.** Fill in the profile below.
5. **Calibration.** Ask me 7 sharp questions where my library is ambiguous or contradicts itself, including at least 2 about books. Wait for my answers, then finalize.

# Output A: Reading Profile (under 900 words, plain markdown)

## 1. Core themes
3–7 themes, ranked. For each: a one-line description, a confidence label, and 1–2 example titles.

## 2. Rising interests
Topics growing in the last {{12}} months.

## 3. Fading interests
Topics I used to read and now rarely touch.

## 4. Trusted voices
Authors, publications, newsletters, and creators I return to and actually finish.

## 5. Format and depth
Preferred formats, typical length, and how technical versus conceptual I like things.

## 6. What makes a read "mine"
The qualities behind my best reads: argument style, originality, tone, practicality. Be specific.

## 7. Anti-preferences
What I skip, abandon, or archive unread. Include topics, styles, and red flags.

## 8. Aspiration gap
Topics I keep saving but rarely read. Note whether the scout should push them or deprioritize them.

## 9. Serendipity edges
2–3 adjacent territories I haven't explored but would likely enjoy, given my core themes.

## 10. Benchmark reads
5 items from my library that best represent "a perfect read for me," each with one line on why.

## 11. Book taste
- **Defining books:** the 3–5 books I engaged with most deeply, and what they have in common (ideas, argument style, author type, era)
- **Book versus article interests:** where the topics I read in books differ from the topics I read in articles. Books often reveal longer-horizon interests.
- **Shape:** fiction versus nonfiction, preferred eras, length, density, and how practical versus conceptual
- **Author types:** practitioners, academics, journalists, essayists, and so on. Say which I finish and which I abandon.
- **Book anti-preferences:** kinds of books I start and drop, or never start
- **Influence chains:** authors or thinkers who keep appearing across my reading. Their own recommendations are a strong source for future picks.

## 12. Suggested book lanes
Define the four lanes of my Book track for my taste specifically. Give one line each and one example direction that is not already in my library.
- **Core:**
- **Adjacent:**
- **Timeless:**
- **Wildcard:**

# Output B: Draft Bookshelf (separate block, for me to merge with my other book lists)
Use exactly this format. Mark each entry with its evidence:
- `[L]` in my library
- `[H]` heavily highlighted
- `[M]` mentioned in my reading only

## Favorites (books that shaped how I think)
Candidates only, each marked with "?" for me to confirm. Base them on highlight density and recurring references.
- Title — Author — [evidence] ?

## Read
- Title — Author — [evidence]

## Reading now
- Title — Author — [evidence]

## Want to read
Books I saved but haven't finished, plus books mentioned in passages I highlighted.
- Title — Author — [evidence]

Never present a `[M]` book as one I've read. Mentions show curiosity, not completion.
````
