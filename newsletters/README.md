# Demo newsletters

Each folder is one newsletter, fully described by five reviewable files and nothing else:

| file | what it is | who edits it |
|---|---|---|
| `description.md` | the brief: name, reader, cadence, where drafts land | the customer |
| `sources.txt` | one source per line: `URL [type=rss\|page] [origin=press\|brand]` | onboarding, then `./demo.sh <name> check` |
| `criteria.md` | what matters to these readers — the importance agent's prompt | the customer |
| `sections.yaml` | the structure: sections, item styles, tiers, category routing, `intro`/`commentary` flags | onboarding |
| `voice.md` | how it sounds (optional; the packaged default is plain and professional) | the customer |
| `env.overrides` | the settings that wire those in and isolate state; **no secrets** | onboarding |

Secrets live once, in `.env.demo.base` (gitignored): API keys, the staging WordPress
credentials, Supabase. `demo.sh` appends a demo's `env.overrides` to it.

## What ships, and keeping your own newsletter private

Only `example/` is in the repository: a weekday tech digest, the starting point for
your own (`wayr onboard <slug> --from example`, below). Everything else under
`newsletters/` is **gitignored**, so the folder you make is never committed to a
public fork by accident. That folder is your editorial work (sources, what your
readers care about, your voice) and holds no secrets. Keys always live in gitignored
`.env*` files and, in production, in the Modal secret (`scripts/modal_secret.py`).

Three ways to keep it:

1. **On your machine only.** Nothing to set up; back it up yourself.
2. **Committed in your fork.** Add `!newsletters/<slug>/` to `.gitignore`. Anyone who
   can read the fork can read it.
3. **In a private repository laid over your clone.** This is how wayrtoday.com runs its
   production config, its demos and its evaluation data. A bare repository uses the
   clone as its working tree and tracks only your private paths, so the files sit
   exactly where the code expects them and nothing is copied back and forth:

   ```bash
   # once, from the root of your clone
   git init --bare -b main ../my-newsletter-private.git
   pgit() { git --git-dir=../my-newsletter-private.git --work-tree=. "$@"; }   # add to your shell rc
   pgit config status.showUntrackedFiles no      # it tracks a few paths, not the whole tree
   pgit add -f newsletters/<slug>                # -f: this repo's .gitignore hides the path
   pgit commit -m "My newsletter"
   pgit remote add origin <your private repo URL> && pgit push -u origin main

   # on another machine, after cloning this repo
   git clone --bare <your private repo URL> ../my-newsletter-private.git
   pgit config status.showUntrackedFiles no && pgit checkout
   ```

   `git status` shows the code; `pgit status` shows your files. New private files need
   `pgit add -f`. The same repository can carry evaluation fixtures
   (`wayr/evaluation/*/test_cases.json`, `history.json`), which are gitignored too.

Use real files, not symlinks: `deploy.sh` uploads `newsletters/` from disk into the
Modal image, and Modal does not follow a symlinked folder.

The other names in this guide and in `demo.sh` (`wayr-daily`, `ai-daily`, `tech-links`,
`austin-local`, `own-site`, `nyc-local`) and the production `wayrtoday` are the
author's own folders, kept the third way. [docs/demo-guide.md](../docs/demo-guide.md)
describes what each one demonstrates.

## Running one

```bash
./demo.sh <name> env        # assemble .env.demo-<name>, show the resolved config
./demo.sh <name> check      # do the feeds deliver stories? (any new or changed sources file)
./demo.sh <name> prework    # discover → classify → score into the pool   (wayr-daily: `import`)
./demo.sh <name> plan       # what the next issue would take; nothing runs
./demo.sh <name> dump       # scored candidates as CSV — tune criteria/thresholds from it
./demo.sh <name> preview    # HTML under data/<name>/; nothing pushed or recorded
./demo.sh <name> draft      # compile, push a draft to staging, record the run
./demo.sh <name> day        # prework (or import) + draft, in one go
./demo.sh <name> reset      # cold start (never for wayr-daily)
```

Every run ends with a *Spend this run* line per agent. Typical: a 300-story cold start
≈ $0.35, a steady-state day ≈ $0.10, a compile ≈ $0.01 (GPT-6 Luna, September 2026).

## Reading a run

- Prework log: `Skipped N item(s) older than …` (freshness at admission), the
  classification funnel, `Using feed text …` (page refused, feed stood in), the spend.
- Compile log: `Window dedup: collapsed N of M` and each `Window duplicate: … → kept …`,
  `Selected from N candidates`, per-section counts, `Unplaced: N` (the schema's caps
  working, not a leak), the draft id.
- `data/<name>/newsletter_candidates_<date>.csv` after `dump`: the score spread. If
  everything sits at 0.5, the criteria's calibration block is the lever.

## Onboarding a new one

```bash
poetry run wayr onboard fintech-weekly --from example             # prompts for the rest
poetry run wayr onboard fintech-weekly --from example --answers answers.json   # what a form would post
```

`onboard` writes the folder from a few answers — name, one line, readers, cadence,
feed URLs, what matters most / less — starting from the demo closest in shape: its
`sections.yaml` and `voice.md` are copied, `criteria.md` is written in the customer's own
words, `env.overrides` gets the paths, category and cadence. Everything is plain text to
review before the first run. Or copy the closest folder by hand and edit the five files. `scripts/find_feeds.py`
turns a domain list or a set of issue URLs into a validated `sources.txt`;
`scripts/describe_newsletter.py` reads an existing newsletter's issues and reports the
structure to encode in `sections.yaml`. Then `./demo.sh <name> check`, `prework`, `dump`,
`preview`, `draft`.
