# Podcast Digest

A weekly pipeline that transcribes and summarizes the podcasts I follow, and an LLM-as-judge eval I built to pick the summary prompt based on evidence instead of gut feel.

## Why I built it

The product podcasts I follow run 1-2 hours an episode. I wanted structured summaries I could rely on, and that meant measuring whether a summary was faithful to the episode instead of skimming it and deciding it looked fine.

## What it does

- **Finds new episodes:** checks each show's RSS feed weekly for episodes from the last 14 days.
- **Transcribes:** uses the feed's own transcript when one is published, otherwise OpenAI's gpt-transcribe (chunked for long episodes).
- **Summarizes:** GPT-5.6 Luna turns each transcript into structured JSON (overview, takeaways, quotes, resources) using OpenAI structured outputs, so every summary has the same shape.
- **Publishes:** commits each summary to the repo, which triggers a Vercel rebuild of an Astro reading app with search, unread markers, continue reading and saved episodes.
- **Runs on its own:** a launchd job on my Mac handles sleep, offline periods and retries, and sends a macOS notification with the results.

## How the summary prompt was chosen

The eval is the core of this project. Each prompt version is tested on the same set of episodes and scored the same way.

1. **Same inputs every time:** every prompt version re-summarizes the same episodes from saved transcripts, so the only thing that changes is the prompt (and there's no new transcription cost).
2. **A judge from a different model family:** Claude Opus 5 judges summaries written by an OpenAI model. A model grading its own family tends to inflate scores.
3. **Evidence, not scores:** the judge never gives a number. It lists every problem it finds in four categories: hallucinations, distortions, missed topics and wrong or unsupported names. Each item is tagged trivial, substantive or central.
4. **Scores calculated in code:** fixed rules turn the evidence into 1-5 scores, so the scoring is consistent and auditable. The overall score weights faithfulness 45%, coverage 35% and proper nouns 20%. Faithfulness counts most because a made-up claim misleads the reader, while a missed topic only leaves a gap.
5. **Human calibration:** I review judged episodes, record my own score and compare it with the judge's to check the judge is grading the way I would.
6. **Guarding against gaming:** the easiest way to score well on faithfulness is to say nothing specific. The summary prompt includes explicit coverage guidance so a prompt can't win by being vague.

| Score | Faithfulness | Coverage | Proper nouns |
|---|---|---|---|
| 5 | Nothing flagged | Nothing missed | Nothing flagged |
| 4 | Only trivial issues | Only trivial tangents missed | One trivial issue |
| 3 | 1-2 substantive issues | One substantive topic missed | 2+ trivial or any substantive |
| 2 | 3+ substantive or 1 central | 2+ substantive topics missed | One central name wrong |
| 1 | 2+ central issues | The core subject is missing | Multiple central names wrong |

Eval code stays separate from production. Eval scripts never write to `summaries/`; a version only becomes official when the production pipeline produces it.

## Results

Every prompt version was scored on the same 6 episodes with the current rubric (Claude Opus 5 as judge). Scores are averages out of 5.

| Version | Faithfulness | Coverage | Proper nouns | Overall | Substantive topics missed |
|---|---|---|---|---|---|
| original | 3.83 | 1.67 | 4.50 | 3.21 | 47 (plus 2 central) |
| reprompt | 3.83 | 2.33 | 4.17 | 3.38 | 19 |
| v3 | 3.83 | 2.00 | 4.67 | 3.36 | 26 |
| v4 | 4.00 | 2.00 | 4.50 | **3.40** | 27 |
| v5 | 3.67 | 2.00 | 4.83 | 3.32 | 26 |

What the eval showed:

- **No hallucinations:** across all 30 summaries, the judge found no invented claims.
- **Coverage was the main problem, and the prompt work cut it roughly in half:** substantive topics missed fell from 47 to 19-27, and missed central topics fell from 2 to 0.
- **v4 scored highest overall** and was the only version with no substantive distortions. v5 got names right more often but introduced 3 substantive distortions, so it scores slightly lower.
- **Coverage is still the weakest score,** because the rubric is strict by design: missing 2 substantive topics caps an episode at 2 out of 5. It's the target for the next prompt version.
- **Caveat:** with 6 episodes per version, differences under about 0.1 are within noise.

## Design decisions

- **Evidence-first judging** instead of asking the model for a score, because a list of specific problems can be checked and a bare number can't.
- **Cross-family judge** to avoid self-preference bias.
- **Structured outputs** so the web app can rely on every summary having the same fields.
- **launchd on my Mac instead of GitHub Actions,** because GitHub's runners are blocked from the podcast's Substack feed.
- **Low running cost:** a couple of dollars a month. Transcription is about 97% of the spend, and summarizing costs under a cent per episode.

## Tech stack

Python · OpenAI API (gpt-transcribe, GPT-5.6 Luna, structured outputs) · Anthropic API (Claude Opus 5 judge, Batches API) · Astro · Vercel · launchd

## Running it yourself

This only works for shows with a public RSS feed. Spotify Originals and exclusives don't publish one, so they can't be pulled this way.

### Setup

#### 1. Find your shows' RSS feeds
Most podcasts have a public feed even if you listen on Spotify. Easiest
ways to find it:
- Search "[show name] RSS feed"; many podcast sites link it directly
- Use a lookup tool like [Podcast Index](https://podcastindex.org) or
  [Listen Notes](https://www.listennotes.com) and search the show

#### 2. Configure your shows
Copy `config/shows.example.json` to `config/shows.json` and fill in your
shows:
```json
[
  { "name": "Show Name", "rss_url": "https://actual-feed-url.com/rss" }
]
```

#### 3. Add your OpenAI API key
For transcription and summarization: platform.openai.com → API keys.
Put it in `.env` (`cp .env.example .env`; `.env` is gitignored).

#### 4. Install the weekly job
```bash
scripts/scheduler/install.sh
```
This sets up a launchd job that runs every Wednesday at 19:00 (7 PM) local time. It runs
from its own clone of `main` in `~/Library/Application Support/podcast-digest`
(background jobs can't read `~/Documents`), so it never touches your working
copy. Re-run the installer after changing `.env`. It also creates the
shared transcripts folder (see "Transcripts" below).

#### 5. Commit `config/shows.json`
Make sure your filled-in `config/shows.json` is committed. Unlike API keys,
it's not a secret.

#### 6. Test it
Run it once now instead of waiting for Wednesday (the installer prints the
exact command):
```bash
~/Library/Application\ Support/podcast-digest/venv/bin/python \
  ~/Library/Application\ Support/podcast-digest/repo/scripts/scheduler/weekly_run.py --force
```
Output goes to `~/Library/Logs/podcast-digest/run.log`.

### Project layout
```
config/shows.json          shows to follow (name + RSS feed)
summaries/<show>/*.json    one structured summary per episode (read by the web app)
transcripts/               not in the repo: see "Transcripts" below
web/                       the reading app (Astro), deployed on Vercel
scripts/
  podcast_digest.py        production pipeline
  scheduler/               weekly launchd job for the Mac (install.sh, weekly_run.py)
  backfill.py              summarize older episodes into summaries/
  evals/                   eval tooling, never writes to summaries/
evals/                     gitignored: experimental takes, judge scores, reports
```

### Web app
`web/` is an Astro site that turns every file in `summaries/` into a page:
a library (search, unread markers, continue reading, saved) and a reading
view per episode. It follows the device's light/dark setting. Reading
progress and saves are stored in the browser, so they don't sync between
devices.

Vercel deploys it (project Root Directory: `web`) and rebuilds on every
push, including the pipeline's weekly commit, so new summaries appear on
their own. To run it locally:
```bash
cd web
npm install
npm run dev      # http://localhost:4321
```

### Summary files
Each episode gets exactly one file in `summaries/`, matched by the episode's
guid, so re-processing an episode replaces its file instead of adding another.
A summary file holds:
- episode metadata: show, title, publish date, audio link, episode link,
  artwork, show notes (`description_html`), duration
- `prompt_version` and `summary_model`, so you always know what produced it
- `summary`: `overview`, `takeaways` (heading + detail), `quotes`
  (text + speaker) and `resources` (name + kind)

The model returns the summary as JSON (OpenAI structured outputs), so every
file has the same shape. Artwork, show notes and duration come from the RSS
feed. If any are missing, the next pipeline run fills them in. To do that
without processing new episodes:
```bash
python scripts/podcast_digest.py --refresh-metadata-only
```

### Eval commands
Eval work stays in `evals/` (gitignored) and never touches `summaries/`:
```
evals/runs/<tag>/*.json      one experimental take per folder (full prompt + transcript + summary)
evals/results/<tag>/*.json   judge and human scores for each run
evals/reports/report.md      comparison table
```
Folders starting with `_` (like `evals/results/_archive/`) are ignored.

```bash
# Re-summarize every episode in summaries/ with the current prompt, as a new
# take. Uses the saved transcripts, so there's no transcription cost:
python scripts/evals/resummarize.py --tag v6

# Automated LLM-as-judge pass. JUDGE_MODEL must stay a different model
# from the summarizer; a judge grading its own family inflates scores.
# The judge reports *what* is wrong (hallucinations, distortions,
# missed topics, flagged terms) and how severe each item is; the 1-5
# scores are then derived from that evidence in code, not assigned by
# the model.
python scripts/evals/eval_runs.py judge

# Walk through judged episodes interactively and record your own
# 1-5 score + notes, to calibrate against the judge.
python scripts/evals/eval_runs.py review

# Print (and save to evals/reports/report.md) a table comparing judge vs.
# human scores across every evaluated take.
python scripts/evals/eval_runs.py report
```
When you change the prompt, bump `PROMPT_VERSION` in `podcast_digest.py`.
A take only becomes the official summary when the production pipeline
produces it. Eval scripts never promote anything on their own.

### How it works
1. launchd starts `scripts/scheduler/weekly_run.py` every Wednesday at 19:00.
   If the Mac is asleep then, it runs on the next real wake (not the brief
   background "dark wakes" a sleeping Mac does); if it was off, at the next
   login; if it's offline, it retries hourly until it gets through. If the Mac
   sleeps mid-run and an episode fails, it retries within the hour, reusing
   any transcript it already paid for. A macOS notification reports new
   summaries or errors
2. For each show, it takes the RSS feed's episodes from the last 14 days
   (`LOOKBACK_DAYS`) and skips any that already have a file in
   `summaries/`. An episode that failed has no file, so the next run
   retries it while it's still in the window. For anything older, use
   `scripts/backfill.py`
3. If the feed publishes a usable `<podcast:transcript>` for an episode,
   that's used directly. Otherwise the audio is downloaded and
   transcribed with gpt-transcribe (chunked automatically if over the
   25MB API limit), using the show/episode name as context to improve
   accuracy on names and terms
4. Each transcript is summarized with GPT-5.6 Luna into structured JSON.
   The summary goes to `summaries/` and the transcript to the shared
   transcripts folder
5. `summaries/` is committed and pushed to `main`, so every summary is
   kept permanently. That push makes Vercel rebuild the
   web app, so new summaries appear without a manual deploy

### Transcripts
Transcripts are the shows' content, so they aren't committed. They live in
one shared folder outside the repo,
`~/Library/Application Support/podcast-digest/transcripts`, which both your
working copy and the weekly job's clone use. Set `TRANSCRIPTS_DIR` in `.env`
to put them somewhere else. Each summary file records its transcript's path
relative to that folder (`transcripts/<show>/<file>.txt`).

### Costs
gpt-transcribe is about $0.0045/minute of audio (only charged when a
show doesn't already publish a usable transcript). A handful of
~45-minute episodes per week runs a couple dollars a month; transcription
is ~97% of total spend. GPT-5.6 Luna summarization ($0.20/$1.20 per million
input/output tokens) is under a cent per episode.

### Local testing
```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your key; .env is gitignored
python scripts/podcast_digest.py
python -m unittest discover -s tests   # unit tests
```
