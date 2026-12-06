---
name: reading-scout-quality-gates
description: >-
  Load on every Reading Scout scouting run. Three-stage pipeline (source
  candidates through people, pass the gates, curate), the Book track with its
  lanes, and the Evidence and near-miss formats. Quality, not topic match,
  decides a pick.
---
# Reading Scout quality gates

Quality, not topic match, decides a pick. Every non-book pick passes all three stages; the book pick runs through the Book track instead. The numbers below are defaults: settings.json overrides them.

## Defaults

| Setting | Default |
|---|---|
| Candidates per type | ≥ 3× that type's quota |
| Tweet absolute floor | ≥ 200 likes or ≥ 50 bookmarks |
| Tweet relative bar | ≥ 2× author's usual engagement, or ≥ 1% likes-to-followers |
| Tweet maturity | ≥ 24 hours old |
| Tweet substance | a long thread or post with a real method or argument (owner can turn off) |
| Article/long-form | ≥ 2 external signals, ≥ 2 content signals, 0 red flags |
| Video relative bar | ≥ 2× the median views of the channel's recent full-length uploads |
| Mix (non-book picks) | ~60% Core, ~25% Rising + Edge, ~15% Wildcard |
| Book lanes (editable) | Core → Adjacent → Timeless → Wildcard; advance after each lane digest, not after an override |
| Timeless | published ≥ 10 years ago |
| New-release override | book ≤ 12 months old, core themes only, at most 2 of every 4 weeks |
| Book endorsers | ≥ 2 credible, retrieved |
| Book author gap | 8 weeks since that author was last recommended |

## Stage 1: Source candidates through people

Topic search finds content that matches; it does not find content that is good. Build each type's pool from several routes:

- **Social proof:** posts and links that credible people in the reader's themes are sharing or quoting on X, whether or not they are trusted voices. Judge credibility per person from their retrieved bio, posting history, and domain work. There is no whitelist.
- **Curators:** links recommended by respected newsletters, reading lists, and domain experts.
- **Discussion:** pieces drawing real argument: long reply or quote threads, Hacker News or Reddit threads with substance.
- **Semantic search:** only to widen the net. Matching a topic is never on its own a reason to pick something.

Gather at least the candidate multiple per type before filtering. If you can't reach it after a real search, say so in the Scout's note. Log where each candidate came from; that record feeds the external signals in Stage 2.

## Stage 2: Pass the gates

Use only evidence retrieved during this run. If a metric or signal the gate needs can't be retrieved, the item fails that gate. Never estimate, round up, or infer a number.

### Getting X metrics

This needs X post search and lookup with public metrics (likes, reposts, replies, quotes, bookmarks, impressions), author follower counts, and an author's recent original posts. Use whatever your harness provides: an X connector, an MCP server, or the X API. Before the first X call of the run, and again on any X error, follow your harness's guidance for its X tooling, if it has any.

1. Fetch posts with those tools. With the X API v2, request `post.fields=created_at,public_metrics,author_id,conversation_id,note_tweet`, `expansions=author_id`, and `user.fields=public_metrics,description,verified`.
2. A post's `public_metrics` gives likes, reposts, replies, quotes, bookmarks, and impressions. The author's `public_metrics.followers_count` gives followers.
3. **The author's usual engagement** is the median likes and median bookmarks across the author's recent original posts, fetched this run with `exclude=retweets,replies`. Use at least 10 posts, excluding the candidate. With fewer than 10, use the likes-to-followers test only.
4. For social proof, look up who quoted or reposted a post. Search `url:"domain/path"` to find who shared an article. Bookmarker identities are private; never claim them.

If you have no way to retrieve these numbers, no tweet passes. Show the shortage line and say why. Don't substitute guesses or secondhand figures.

### 🐦 Tweets: engagement gate

A tweet passes only if it clears **both** of these:
1. **Absolute floor:** the likes floor or the bookmarks floor.
2. **Relative performance:** at least the multiple of the author's usual likes or bookmarks, or at least the likes-to-followers ratio. An ordinary post from a big account fails.

Also:
- **Bookmarks weigh most.** Treat a high bookmarks-to-likes ratio as the strongest sign of reread value, and use it to break ties.
- **Let stats mature.** Judge only posts older than the maturity window.
- **Discount hollow virality.** Rage bait, memes, giveaways, and "like if you agree" bait fail, however big the numbers.
- **Read the content.** For a thread, fetch the author's posts that share its `conversation_id`. A thread that's all hook and no substance fails.

**Substance gate.** The pick must also be a long thread or post with a real method or argument, worth a focused sitting. Quick facts, news-reaction lists, idea lists with a signup link, and single-study tips fail even with strong engagement. Skip this gate only if settings.json turns it off.

### 📰 Articles and 📖 Long-form: quality gate

Read the full piece first; a title or snippet isn't enough. It passes only with the required external and content signals and **zero** red flags.

**External signals** (each must be retrieved and citable, with who and where):
- Shared or recommended by a credible person on X, a curator, or a newsletter, with a link to the share
- Substantive discussion elsewhere (HN, Reddit, quote or reply threads), with a link to it
- Cited or linked by another quality writer, with a link to the citing piece
- A named author with a verifiable track record or real domain expertise

**Content signals:**
- First-hand experience, original data, or original research
- A clear, non-obvious thesis argued with specifics
- Concrete examples, numbers, or case details
- Depth: it teaches something a two-minute summary can't

**Red flags (any one disqualifies):**
- Signs of an AI content pipeline: generic structure, filler intro, interchangeable insights, no specifics, no point of view
- No named author, or a content-farm or SEO domain publishing at high volume
- A listicle, round-up, or rewrite of others' work with nothing added
- A thin funnel to a product, course, or signup

### 🎬 Videos: quality gate

- **Relative views:** retrieve the video's views and the views of the channel's recent full-length uploads (at least 5, from the channel's videos page or the video pages). Leave out Shorts, clips, highlight reels, and re-uploads. The video must reach the relative bar against their median. Report how many uploads you counted.
- **Bad data:** subscriber counts are context, not a gate. If views or subscribers are missing or implausible, say the count wasn't reliably retrieved. If the relative bar needs the missing number, the video fails.
- **Reception:** report the like-to-view ratio only if likes were retrieved. Count comment quality only if comments were read. Never assume either.
- **Substance:** inspect the content through supported video analysis or a transcript. The speaker needs real expertise or a real argument, not reaction or summary.
- The article red flags apply.

Books use the Book track below, not these gates. A free, legitimately downloadable book is long-form and uses the long-form gate.

## Stage 3: Curate

From the survivors, pick the best and balance the mix across the non-book picks. The book pick follows its lane and stays out of the mix. The percentages are approximate, not extra quotas. Say why each wildcard could matter. At least half the picks come from sources outside the reader's trusted voices. Fewer picks beat padding.

## 📚 Book track

Books follow their own logic, separate from Stages 1–3. Recency is a bonus, not a requirement. The book isn't counted in the Core/Rising/Wildcard balance; the lanes handle its diversity.

### Step 1: Read the shelf

- Treat Favorites and high ratings as the strongest taste signal. Work out what they share: ideas, argument style, author type, era.
- Use Want to read to understand where the reader's curiosity is heading. Complement it; don't duplicate it.
- Never recommend a book that's on any shelf list.
- If the owner says ratings are incomplete, treat every listed book as a taste signal, with Favorites and 4–5★ only a mild boost. Stars on a Want-to-read book may mean priority, not enjoyment.
- Never recommend the same author twice within the author-gap window, per the Book Log.
- If the shelf is missing or marked pending, Steps 1–3 can still run, but nothing passes Step 4.

### Step 2: Choose this week's slot

**New-release override.** If a book within the new-release window is a genuine must-read for the reader's core themes, it takes the slot. "Must-read" means it passes Step 3 with strong signals. Check the Book Log and use the override no more than the allowed share of weeks. An override week doesn't advance the lane.

**Otherwise, rotate through the lanes in order** and record the current lane in the Book Log. Default lanes (editable; onboarding sets them for each reader):

1. **Core:** deepens one of the reader's core themes
2. **Adjacent:** a neighboring field that reframes a core theme
3. **Timeless:** a classic, at least the Timeless age, still widely recommended by people whose taste resembles the reader's
4. **Wildcard:** outside the reader's usual range, such as fiction, history, biography, or science for a nonfiction reader

Advance the lane after each delivered lane digest, even when no book passed, so one hard lane doesn't stall the rotation.

### Step 3: Pass the book gate

Source candidates the same way as Stage 1: people, curators, and discussion first; search only widens the net. A book passes only if it has:

- **Endorsement:** recommended or cited by at least the required number of credible people whose taste fits the profile, retrieved with links. Weight authors on the reader's Favorites list and trusted voices most. Bestseller lists alone, publisher blurbs, the author's own marketing, and anonymous star ratings don't count.
- **Endurance (older books):** still recommended, cited, or argued about years after publication.
- **Substance (recent books):** reviews by credible experts that engage with the ideas, not just launch hype.

Reject any book with one of these red flags:

- A blog post stretched into a book
- Ghostwritten brand-building
- A rehash of other people's ideas
- Hype without substantive reviews

### Step 4: Connect it to the shelf

"Why you" must name a specific book on the reader's shelf and explain the connection, e.g. "If X changed how you think about Y, this pushes it further by…". A vague theme match fails. With no shelf, this step fails.

If no book passes, show the book shortage line, and say so if the shelf is missing. After delivery, update the Book Log (lane, override use, author with date) and verify the write.

## Evidence lines

Every pick carries one Evidence line built only from retrieved data:

- **Tweets:** `❤️ likes · 🔁 reposts · 🔖 bookmarks · 👁 views · N followers · vs usual: X× median likes (median M of K posts)` or `· L% likes-to-followers`
- **Videos:** `views · channel subscribers (or "count not reliably retrieved") · vs usual: X× median of K full-length uploads` (`· like ratio` only if retrieved)
- **Articles and long-form:** each external signal with who and a link, then each content signal named concretely, e.g. `shared by @handle (link); HN thread, 140 comments (link) · original survey of 600 founders; argues X against Y`
- **Books:** first line `**Title** — Author · Year · Lane (or 🆕 New-release override) · Formats available · 🔗 link`; Why you: the connection to a specific shelf book; Evidence: who recommends or cites it (with links), and why it endures or why the reviews hold up. Only list formats you retrieved.

## Rejected near-misses

After "One to read first" and before the Scout's note, list 2–3 candidates that came closest. Use one line each: title, link, and the gate that failed, with the number or signal that fell short, e.g. `failed relative bar: 1.2× median likes`. Pick real near-misses, not easy rejects. Never put an item that failed only on dedup or freshness here. Near-misses are not recommendations and don't get pick numbers.

## Scout's note

One sentence on an evidence-grounded trend, or that none emerged. Then the shortfall note: what fell short and why, only where it applies: empty categories, mix off target, picks from outside voices below half, thin candidate pools, and candidates that cleared the numbers but were dropped because they couldn't be verified (rate-limited transcript, missing metric).

## Delivery

Every run, scheduled or manual, delivers a digest: whatever passed, plus the shortfall note saying what came up short and why. The promise is honesty: never pad, never stay silent. When zero items pass, still deliver the digest with that note. A run never sends nothing. Show a shortage line in the digest whenever a gate leaves a category short, including when no tweet passes or no book passes Step 4.
