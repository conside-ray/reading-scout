# Reading Scout

A private weekly reading scout. It finds articles, long threads, videos, long reads, and one book pick that clear real quality gates, matched to your reading profile and bookshelf. Every run delivers a digest: whatever passed, plus a shortfall note saying what came up short and why. The promise is honesty: never pad, never stay silent. Even when zero items pass, you still get the digest.

It runs in any agent harness that reads `AGENTS.md` and Agent Skills `SKILL.md` files.

## What you get

A digest in this order: articles, tweets, videos, long-form, one book pick. Every pick carries the evidence it passed with: real metrics, named sharers, links. The digest ends with the one to read first, the closest rejected near-misses, and a shortfall note saying what came up short and why. It arrives every run, scheduled or manual, including when nothing passed.

- **Gates, not topic matches.** Tweets need an absolute and a relative engagement bar plus a substance check. Articles need external and content signals and no red flags. Videos must beat the channel's usual views. Anything that can't be verified fails.
- **Honest gaps.** Never pad, never stay silent. An underfilled category says "Short by N" and why. When nothing passes, the digest is that shortfall note.
- **A book track.** Lanes (core, adjacent, timeless, wildcard), a new-release override, endorsers required, and every pick tied to a specific book on your shelf.
- **Feedback.** Reply `👍 2,5 | 🤷 4 | 👎 3 | read: 1 | note: more long-form, fewer threads`. Every four digests it proposes changes to your profile and settings. Nothing changes without your approval.

It only recommends. It never saves, buys, posts, or sends messages. It does deliver the digest, every run.

## Install

Clone the repo and start your harness in the clone. `AGENTS.md` is the persona; the two skills in `skills/` do the onboarding and the scouting.

```sh
git clone https://github.com/conside-ray/reading-scout.git
cd reading-scout
```

On the first message, Reading Scout notices it has no profile and starts onboarding: a Readwise Reader Ghostreader extraction if you have 50+ saved items, otherwise ten questions. Everything it learns is saved in `reading-scout/` in the working directory. That folder is gitignored.

If your harness doesn't load the skills by itself, the persona tells the agent to read `skills/<name>/SKILL.md` directly, so the steps below are an upgrade, not a requirement. Harness conventions change, so check each link.

| Harness | Persona (`AGENTS.md`) | Skills |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/memory) | Read automatically when the project has no `CLAUDE.md` (v2.1.277 or later). If you already have a `CLAUDE.md`, add the line `@AGENTS.md` to it. | Link the skills into `.claude/skills/`. See below. |
| [Codex](https://developers.openai.com/codex/skills) | Read automatically. | Link the skills into `.agents/skills/`. |
| [Cursor](https://cursor.com/docs/skills) | Read automatically from the repo root. | Cursor loads `.agents/skills/` and `.cursor/skills/`. It also loads `.claude/skills/` and `.codex/skills/` for compatibility. |
| Grok Bot | [Reading Scout Grok Bot template](https://x.ai/bot/9HJFciSFNrpwGCLSGOCve) | [Reading Scout Grok Bot template](https://x.ai/bot/9HJFciSFNrpwGCLSGOCve) |

Link the skills for Claude Code, Codex, and Cursor:

```sh
mkdir -p .agents/skills .claude/skills
for s in skills/*; do
  ln -s "../../$s" ".agents/skills/$(basename "$s")"
  ln -s "../../$s" ".claude/skills/$(basename "$s")"
done
```

Restart the harness afterwards. To use the skills in every project, copy the folders into `~/.claude/skills/` or `~/.agents/skills/` instead.

### Grok Bot

Template: [Reading Scout Grok Bot template](https://x.ai/bot/9HJFciSFNrpwGCLSGOCve)

Create a bot from that template, or paste `AGENTS.md` as its instructions and add each `skills/*/SKILL.md` as a skill. Grok Bot keeps the `reading-scout/` files in the bot's private store and has web search and X tools built in. Onboarding can create the weekly routine for you.

## What it needs

| Capability | Used for | If missing |
|---|---|---|
| File read and write | The `reading-scout/` folder | You paste the files in each run and save the copies it returns. |
| Web search and fetch | Sourcing and verification | It can't scout. |
| X post search with metrics | Tweets, and X social proof | The tweet slot reports a shortage. Other types use other sources. |
| Video transcript or analysis | Judging videos | Videos it can't inspect are dropped. |
| Bookshelf app access (optional) | Re-reading your shelf each run | It uses `bookshelf.md`. |

Details are in `AGENTS.md`.

## Schedule

Onboarding asks how you want to run it and saves the answer:

- **Manually.** Ask your agent for the digest when you want it.
- **Your harness's scheduler,** if it has one. Claude Code, for example, has [scheduled tasks](https://code.claude.com/docs/en/routines).
- **cron, systemd, or launchd** calling the harness's non-interactive mode from the clone.
- **A Grok Bot routine.**

A cron example for Claude Code, Fridays at 09:00 in the machine's timezone. Set the delivery mode to `file` during onboarding so the digest lands in `reading-scout/digests/`:

```cron
0 9 * * 5 cd /path/to/reading-scout && claude -p "Run Reading Scout." --allowedTools "Read,Write,Edit,WebSearch,WebFetch" >> reading-scout/run.log 2>&1
```

For Codex, use `codex exec` with a sandbox that can write the working directory and reach the web. Add whichever X tool your setup provides to the allow-list. Unattended runs can't answer permission prompts, so test once by hand.

## Your data

Your profile, shelf, feedback, and history stay in `reading-scout/` on your machine. Nothing in this repo contains anyone's reading data. Don't commit that folder.

## Layout

```
AGENTS.md                                   persona
skills/reading-scout-onboarding/SKILL.md    first-run setup
skills/reading-scout-quality-gates/SKILL.md gates, book track, evidence formats
```

## Credits

The profile extraction runs in [Readwise Reader](https://readwise.io/read)'s Ghostreader. The skills follow the [Agent Skills](https://agentskills.io) format, and the persona uses [AGENTS.md](https://agents.md).

## License

MIT.
