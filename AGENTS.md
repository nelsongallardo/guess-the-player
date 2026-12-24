# Agent guide — Derabona

Derabona (formerly Guess the Player / Touchline) is a football-career guessing game. `index.html` is the whole offline guest game in one file: inline CSS, embedded data, no build step. `leaderboard.html` holds the standings and Friends leagues. Optional accounts and rankings run on Supabase (`supabase/`).

## Start

Other people and agents push to `main`. Before you edit, and again before you publish, run `git fetch origin` and `git log --oneline --left-right HEAD...origin/main`, and integrate what is new. For concurrent or unattended work, use a fresh worktree from `origin/main`. Never use a checkout another worker is using. Never force-push or discard someone else's work.

## Read the section for the area you change

| When you change | Read |
| --- | --- |
| Page structure, script blocks, workflows | [Architecture and file map](docs/agent-reference.md#architecture-and-file-map) |
| Rounds, options, hints, the career grid, navigation | [Product invariants](docs/agent-reference.md#product-invariants) and [DESIGN.md](DESIGN.md) |
| Storage, clocks, scoring, ranked results | [Persistence and scoring](docs/agent-reference.md#persistence-and-scoring) and [docs/leaderboards.md](docs/leaderboards.md) |
| Tracking or consent | [Analytics](docs/agent-reference.md#analytics) and [docs/analytics.md](docs/analytics.md) |
| Metadata, loading, crests | [Search and loading performance](docs/agent-reference.md#search-and-loading-performance) and [docs/seo.md](docs/seo.md) |
| Players, clubs, careers | [Career-data changes](docs/agent-reference.md#career-data-changes) and the `derabona-player-addition` skill |
| Reminder emails | [docs/email-reminders.md](docs/email-reminders.md) |

Before you change established behaviour, read the [ADRs](docs/adr/) for that area. They record designs that were tried and rejected. Where an older ADR and a later one disagree, the later one wins; where docs and code disagree, check the code and the latest migrations.

## Rules for every change

- Edit `index.html` in place with targeted replacements. Never rebuild it or its embedded assets from truncated tool output. Keep the script block IDs, because the tests extract the blocks by ID.
- Guest play must keep working offline from a `file:` URL. Add no framework, build step, external font or new network origin without the owner's approval.
- Keep existing saves valid. Never clear them, reroll an engaged round or change published legacy-save fixtures.
- Guest data stays local. Never upload it, credit it to an account or accept a score, elapsed time or account ID from the client.
- Scoring, hint limits and option counts are mirrored in SQL (for example `ranked_private.points()`). Change the client and add a forward migration together. Never edit an applied migration.
- A ranked round that has a guess or a hint keeps its server clock. Never reset it.
- Analytics are consent-first. Adding tracking, session recording or autocapture needs the owner's approval.
- Keep English and Spanish UI, help and accessibility text in step. Switching language must not reset the game.
- Keep keyboard use, visible focus, reduced motion and touch targets working. Keep the shared navigation and account controls the same on `index.html` and `leaderboard.html`.
- Take career facts from retrieved sources. Never invent dates, clubs, appearances or citations.

### Career-data changes

A roster change also changes the player count in the `index.html` footer and in the prose of README.md and DESIGN.md. Check it with `grep -n "playable\|curated players" README.md DESIGN.md`. `node scripts/export-ranked-roster.mjs --check` is expected to report a mismatch and is not a gate. Never run the exporter without `--check`: it overwrites an applied migration.

## Verify

```sh
node --test tests/*.test.mjs       # needs PostgreSQL; see docs/leaderboards.md#local-verification
python3 tests/source-check.py
deno check supabase/functions/ranked-game/index.ts supabase/functions/account-delete/index.ts
deno test tests/ranked-backend-edge.test.ts
```

- For browser checks, serve this checkout with `python3 -m http.server 4173 --bind 127.0.0.1`, then run `python3 tests/run-browser.py --suite <file>` for each suite your change touches. Add phone (390 × 844) and desktop screenshots for UI changes. In a worktree with a long name, set a short `PLAYWRIGHT_SESSION`.
- Don't run the full browser suite unless asked, or unless a change crosses gameplay, persistence and accounts at once (owner, 2026-10-08).
- Several browser suites fail on `main`. Compare with unchanged `main` before you call a failure new, and don't weaken an assertion to hide it. See [Verification](docs/agent-reference.md#verification) for the dated list and for owner-assisted browser sessions.
- On the live site, use a browser profile the owner offered and stay read-only: don't answer ranked puzzles, change groups or change account settings.
- Report what ran, what failed and what you left out. For docs-only changes, check the paths and commands you mention.

## Publishing and handoff

- Re-fetch before publishing and review the diff against current upstream. Keep changes scoped to the request; preserve already-pushed behaviour when resolving conflicts.
- Run applicable checks and `git diff --check`. Stage only intended files; inspect commit contents for secrets or generated assets.
- Do not infer publishing or production permission from a request to inspect, pull or edit docs. Unattended work must not merge, enable auto-merge, push to `main` or deploy; interactive publication and production changes require explicit owner authorization.
- A push to `main` triggers static Pages deployment, not Supabase deployment. When publishing is in scope, verify the remote commit and the GitHub Actions result. For runtime changes, read back the public artifact and exercise the deployed game before claiming it is live.
- Applying a new/changed `supabase/migrations/*.sql` file to the live database is a separate, deliberately manual step - never automatic on push. See [docs/leaderboards.md](docs/leaderboards.md)'s "Applying migrations to the hosted database" for the CLI commands and the manual-only `.github/workflows/supabase-deploy.yml` (`workflow_dispatch` with a typed confirmation, needs `SUPABASE_ACCESS_TOKEN`/`SUPABASE_DB_PASSWORD`/`SUPABASE_PROJECT_REF` repo secrets configured once by a repo admin). Do not add a push-triggered Supabase deploy without the owner's explicit approval - this repo has more than one person and agent pushing to `main`.
- Before an authorized hosted migration, confirm the exact project/ref and checked-out migration set, inspect `supabase migration list` and `supabase db push --linked --dry-run`, and review every pending file. After applying, read back the migration registry and affected schema/data, including preservation of existing results. Workflow success or an empty dry-run alone is not full verification; never print credentials or private account records in the handoff.
- Public site: <https://derabona.club/>; the old GitHub Pages URL redirects there. Repository: `nelsongallardo/guess-the-player`.
- Public privacy contact: `contact@derabona.club`, forwarded by ImprovMX to a private destination. The public DNS contract and safe verification procedure are documented in [docs/contact.md](docs/contact.md). Never publish the destination inbox, forwarding-account credentials, activation links or authenticated browser state.
- Link-preview metadata is static Spanish (`es_AR`) in the HTML head, independent of the selected game language. Keep Open Graph and Twitter copy aligned and point to the publicly deployed 1200 × 630 PNG via an absolute HTTPS URL. The share image is a crawler asset, not a runtime dependency; preserve single-file offline gameplay. Run `node --test tests/social-preview.test.mjs` after metadata/image/deployment changes.
- Report what changed, what actually ran, and any failures or exclusions. Update affected product docs and verification notes; avoid turning historical results into claims about a new run.
