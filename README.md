# Oregon Trail RPG

> **What are we willing to spend, and what do we refuse to lose, to get these people to Oregon?**

Five ordinary people put everything they own into one wagon and point it west. Nobody in that wagon is a hero. One of them is going because of a promise made to a dying woman. One is going because there is nothing left behind them worth the return trip. They will not all agree about what to do at the river, and some may never arrive.

This is a survival tabletop RPG about the 2,000 miles between wanting a life and having one — a fictionalized 1848 journey where the calendar is a countdown, the food barrel is an argument waiting to happen, and every mile is paid for in something. You choose what to risk, whom to help, and which promises survive contact with the road. Death is permanent. Every player keeps playing.

**Version 0.10 — playtest edition.** One GM and 1–5 players controlling five travelers (6 people at the full table), or solo. Seven chapters, targeting 6–8 sessions; duration and balance await real-table evidence. Familiar d20 checks, no D&D books required.

[Open the single-file handbook](docs/handbook.html) for the complete packet with subsection navigation and print styling. Choose **Play tonight** to read or print the river packet, character sheets, table references, and short observation form without the development records. Rebuild with `python3 tools/build_handbook.py` (dependency: `tools/requirements.txt`).

## [The Names We Carry · Start the 1848 campaign](docs/BROADSIDE.md)

A woman hears her own name read aloud on a list of the dead. She wants a correction sent home. A printer wants a story to sell. Two thousand miles later, your wagon has one chance to put its account into print.

For a new game choose **Start 1848 campaign** in Trailmaster. Use the [1848 road book](docs/SEASON.md) and [table card](docs/sheets/season_card.md) for revised mileage, markets, meals, travel and care. Existing saves and the standalone Dashboard use classic rules.

Start with [table boundaries](docs/SESSION_ZERO.md), then read the opening on the barrel. Follow the seven linked chapters and keep one spoken line on the people ledger. The [historical notes](docs/HISTORY.md) identify the evidence behind each stop and the liberties taken for play. The river one-shot remains available separately.

## What changed in v0.10

The river now weighs a two-day labor agreement against a departing carrier and a personal meeting. Seven chapters carry individual opportunities into later consequences, vary their major scenes, and leave room for humor and pleasure. NPCs keep their own plans. Each role has a new technique option, while the table sheets reduce repeated transcription. Starter resources and basic danger values remain the baseline for testing. See [revision status](docs/UPDATE-IDEAS.md) for the full change-to-evidence map.

## Play tonight

A wagon queue, a ferryman's posted price, and a schoolteacher counting coins she doesn't have enough of. Start with the [quickstart](docs/QUICKSTART.md), hand out the [five pregens](docs/PREGENS.md), and run [The River Between](docs/RIVER_CHAPTER.md). Read all four crossing offers from the [river decision card](docs/sheets/river_decision_card.md). It also gives the GM the procedures for rest, ramp labor, and weather. Use the [quick observation sheet](docs/sheets/playtest_observer.md) to record the first table's experience.

## Player companion for iPad

The [player app](docs/PLAYER_APP.md) provides local character saves, pregens, health and condition tracking, personal notes, bounded labeled undo, and 8 MiB backup/import. When stored data is damaged, recovery offers separate portable backups and raw exports while preserving valid travelers. It can be installed from an HTTPS host for offline Home Screen use. Each device keeps its own sheets; shared wagon state stays with the table. Hosting and real-iPad acceptance remain separate steps. Rebuild the player rules from the manuscript with `python3 tools/build_player_rules.py` and package the static offline distribution with `python3 tools/package_player.py`.

## Local game website and GM Dashboard

Run `./trail` from this repository to open the Hugo site at `http://localhost:1313/`. It introduces the game and five travelers, links the complete instructions and player sheets, includes a streamlined **GM Dashboard** (`/dashboard/`) built for running *The River Between* with 5 players (step-by-step story teleprompter, first-time GM setup checklist, quick FAQ, contextual act-by-act coaching, toggleable help mode, large-print player handouts, one-tap river crossing actions, 5-traveler tracker, and playtest notes export), and provides a browser-saved **Trailmaster ledger** (`/trailmaster/`) for full-campaign supplies, decisions, and daily records with day draft preservation and Web Locks concurrency control. The instructions have an illustrated cover and the site includes a companion camp scene. Setup, backup behavior, and source details are in `website/README.md`. Build locally with `hugo`; output goes to `dist/site/`. Nothing is published by starting or building the site.

## The full journey

- [Core rules](seed.md) — how the road charges you, and what it cannot take
- [Seven-chapter campaign](docs/CAMPAIGN.md) — plains, rivers, mountains, desert, and the last decision at The Dalles
- [Recurring people](docs/PEOPLE.md) — people with their own plans who remember what you did
- [Complete packet index](docs/README.md) — sheets, examples, solo play, and table agreements
- [Playtest protocol](docs/PLAYTEST.md) — measure choices, participation, accounting, and what players remember
- [Project roadmap](roadmap.md) — trajectory from v0.10 playtest through v1.0 release
- [Change record](CHANGELOG.md) — history of design changes and migrations

## Modules

1. [Events and hazards](01_events_and_hazards.md) — every danger arrives with a warning and two prices
2. [Backgrounds and learning](02_character_backgrounds.md) — what you knew before, and what the trail teaches
3. [Forts and trading](03_settlements_and_trading.md) — three days of walls, prices, and other people's needs
4. [Indigenous communities and encounters](04_native_encounters.md) — the land was never empty
5. [Camp life](05_camp_life.md) — the fire, the mending, and the things said after dark
6. [Weather](06_weather_and_environment.md) — the one thing at the table you cannot bargain with
7. [Routes and finale](07_route_variants.md) — the river or the mountain, and what arrives with you

The setting includes existing Indigenous communities and the consequences of emigrant movement. Game distances, economics, medical rules, and scenario people are abstractions and fiction. See [historical framing and sources](docs/HISTORY.md); no specialist review or endorsement is claimed.

## License and provenance

The repository's existing license declaration is retained: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Earlier drafts described their resolution mechanics as derived from the d20/5e SRD. This revision is not a legal provenance review; confirm any required third-party attribution before public distribution. No publication is part of this local playtest revision.
