# Changelog

## [1.6.0] - 2027-01-01

### Added
- **Desk section**: open and waiting work plus repos that need a look, colour-coded by area. It reads the NAS-only `/desk/data.json` and stays hidden without it, so no session or project name enters this public repo
- Intel cards and the intel KPI show when each brief was really last updated
- Service tiles open the service, and anything down moves to the top of the board

### Changed
- Long Lab descriptions stop at five lines with a "Show more" button

### Fixed
- Intel cards opened copies last updated in July; they now open the latest scheduled output
- A browser that blocks cross-port requests (an ad blocker, for example) reported every service as down. The board now says "Unknown" and keeps those sweeps out of the history
- The status clock showed the UTC date, a day ahead every evening
- AI Sound Engineer was labelled Live but counted as in progress
- On phones the nav links were squeezed down to a few letters; they now have their own row
- "Email Chris" opened a blank draft. The button now appears only when `services.json` supplies an `email`

## [1.5.1] - 2026-12-19

### Added
- **Family Cookbook**: Lemon Ricotta Pancakes recipe with photo, and a photo for the Crab Boil-Injected Deep Fried Turkey

### Fixed
- Cookbook serving scaling mishandled mixed numbers and ranges (doubling "1½ cups" gave "2½ cups")
- Cookbook step circles were blank; they now show step numbers
- Cookbook header recipe count now follows the recipe list

## [1.5.0] - 2026-12-14

### Added
- **Private Lab cards**: a `labCards` list in the NAS-only `services.json` builds whole cards at runtime, so a project can appear on the hub without its name or text entering this public repo. Entries are escaped text; they count in the KPIs, filters, search and jump palette

## [1.4.1] - 2026-10-29

### Changed
- **Light theme is now the default**: warm cream page, white panels, deeper amber accents and darker status colours tuned for contrast on white. The previous look felt too dark
- Dark theme kept behind a sun/moon toggle in the nav (choice saved per browser as `hub.theme`, applied before first paint so there is no flash), and lifted slightly brighter than 1.4.0
- Shadows, glows and the palette backdrop now come from theme tokens instead of hard-coded black

## [1.4.0] - 2026-10-29

### Changed
- **Hub redesign.** Same Big Poppy identity (amber on near-black, Bricolage / Instrument Sans / Spline Sans Mono), rebuilt on current CSS: cascade layers, `color-mix()`, gradient-edged glass panels, container queries on cards, `text-wrap: balance/pretty`, and scroll-driven reveal and progress bar (`animation-timeline`) with no JS fallback needed — unsupported browsers just show everything
- Hero is now two columns: headline + CTAs beside the live system board, which gains a ticking clock and, on the LAN, a **SYS / NETWORK** row summarising the probe results
- New **pulse strip** of KPI tiles: lab projects (live vs. bench bar), active engagements, daily briefs, services up. Counts are computed from the cards, so they never go stale; the SYS / LAB row now lists the cards marked in-progress automatically

### Added
- **Status is now a dashboard**: reachable gauge, median response time, observed uptime, slowest service, and a tile per service with response time, a sparkline and a 40-sweep up/down history bar. "Sweep now" button and a countdown to the next sweep. History is kept in `localStorage` (per browser, best-effort)
- Lab cards that link to a probed service show its live state and response time in the card header, and turn red when it is down
- Lab **filter chips** (status + category) and search, animated with the View Transitions API where available
- **⌘K / `/` jump palette** over every card: opens the link, or scrolls to and highlights cards that have none
- Scrollspy highlights the current section in the nav

### Fixed
- The Status nav item no longer has to be hidden on phones — the nav scrolls horizontally instead of overflowing the page

### Notes
- Privacy model unchanged: still no LAN address in the tracked tree; `services.json` (NAS-only) supplies both the service list and private card links

## [1.3.0] - 2026-08-07

### Security
- **No LAN address remains in the tracked tree.** The four Lab cards that still hardcoded the NAS IP — Sonos Lyrics, Groundwork, AgentOS and Lights — moved to the `data-svc-link` pattern Vaultwarden and Tripwire already used, with their URLs added under `links` in the NAS-only `services.json`. Off-network those cards stay unclickable, which is the intent
- `sync-artifacts.sh` no longer embeds the deploy target; it reads `~/.config/claude-artifacts/nas-host` (overridable with `NAS_HOST`), which also keeps the SSH username out of the repo. A missing file degrades to the existing "NAS cron will catch up" warning
- `Artifacts/todo-dashboard` Quick Links now points at `/` instead of the NAS IP — it is served from that same host anyway

- **Git history rewritten** with `git-filter-repo` to purge the addresses from all 54 commits: 261 occurrences of the NAS IP, 37 of the `user@host` deploy target, and one Vaultwarden Tailscale hostname (committed in `feat(hub): add Vaultwarden to the Lab grid` before that card moved to `data-svc-link`) became `NAS-ADDR`, `NAS-USER@NAS-ADDR` and `VAULT-HOST`. Every commit was preserved and the tip's tree hash is unchanged, so no deployed content moved

### Notes
- The rewrite changed every commit SHA. Any other clone needs `git fetch origin && git reset --hard origin/main`; local and NAS clones were both re-pointed
- Force-pushing orphans the old commits but does not delete them — they stay reachable on GitHub by direct SHA (old tip `caf77e5`) until GitHub garbage-collects. Fully expunging them would need a GitHub Support request
- `localhost` cards were left as-is: they expose nothing about the network and those services really do run on the Mac

## [1.2.0] - 2026-07-27

### Added
- Live service health board on the hub — new **Status** section and nav item listing all 10 self-hosted services with up/down, probed from the browser every 30s and on tab focus. Reuses the existing `board`/`led` components and design tokens
- `services.json` support: the service list loads at runtime instead of being hardcoded

### Security
- **The network topology is deliberately not in this repo, which is public.** `index.html` contains the dashboard machinery and zero addresses; the host/port map lives in `services.json`, served only from the NAS and gitignored. Off-network the fetch 404s and the section plus its nav item stay hidden. Verified `raw.githubusercontent.com/.../services.json` returns 404
- Probes use `credentials:'omit'` — CouchDB and ObsidianRemote answer `401 WWW-Authenticate: Basic`, and omitting credentials stops the browser starting an auth negotiation

### Notes
- Pre-existing and unchanged: Lab cards still link to the NAS LAN address on ports 5001/3001/5599, so that address was already public before this release (addressed in 1.3.0)
- nginx serves `index.html` without cache headers; hard-refresh once after a deploy

## [1.1.1] - 2026-07-14

### Added
- Switchboard card (LAB / SWBD) on the hub homepage — local multi-AI project hub (Flask, port 5757); links to localhost like the BCDR card since it runs on the Mac

## [1.1.0] - 2026-07-13

### Added
- `Artifacts/gigplot` — GigPlot, single-file stage plot + input list (tech rider) builder: drag-and-drop stage canvas, multi-plot library, JSON share, PNG export, printable rider
- GigPlot card (LAB / GIG) on the hub homepage
- `gigplot` added to the sync-artifacts.sh allowlist

### Changed
- Hub status board now compares the NAS clone's own git ref against GitHub — the hardcoded `DEPLOYED` SHA (and the bump-on-every-push chore) is gone

### Fixed
- Flushed ~4 weeks of dashboard outputs that were stuck locally because the daily launchd sync was failing (macOS TCC denies rsync in the launchd context; separate fix in progress)

## [1.0.0] - 2026-05-25

### Added
- Initial publish of Claude-generated artifacts and scheduled outputs
- `Artifacts/ai-daily-brief` — AI daily brief dashboard
- `Artifacts/attention-today` — attention/focus dashboard
- `Artifacts/bcdr-ransomware-monitor` — BCDR ransomware monitoring dashboard
- `Artifacts/todo-dashboard` — todo dashboard
- `Scheduled/ai-daily-brief-refresh` — daily brief refresh agent skill
- `Scheduled/bcdr-ransomware-monitor-daily-refresh` — BCDR monitor refresh skill
- `Scheduled/daily-comms-review` — daily communications review skill
- `Scheduled/refresh-dashboard-weather` — weather dashboard refresh skill
