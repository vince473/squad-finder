<p align="center">
  <img src="media/banner.png" alt="Squad Finder: find your squad, every platform" width="720">
</p>

<p align="center">
  <b>Find your squad. Every platform.</b><br>
  <a href="https://squadfinder.vca-os.com"><b>Try it live → squadfinder.vca-os.com</b></a>
</p>

---

## The problem

You're ready to play, and your squad isn't there. Or they're there, and they can't carry their weight.

Every gamer who plays co-op knows that feeling. Squad Finder fixes it: post a hunt or join one, fill your squad across PC, PlayStation and Xbox, and rate who showed up so the good players rise to the top.

> Concept by Nathan Evander, gamer & game designer.

Nathan brought the problem to Vince Carol. Vince's answer: "That's not a post. That's a product." Then the team designed it, engineered it and shipped it.

## What it does

- **Session board:** see open squads for your game, filtered by what you're trying to do (farm runs, chill, learning, carry, speedrun), your rank range, mic and open spots.
- **Post a hunt:** set your goal, squad size, mic preference, vibe and crossplay, and your squad fills itself.
- **Quick Squad:** one tap drops you into a squad that fits.
- **Squad room:** everyone who joined, with the in-game IDs needed to link up.
- **Ratings:** after the session, rate who showed up. Reputation follows players from squad to squad.
- **Crossplay first:** PC, PS5 and Xbox on one board.
- **Game templates:** the board, squad rooms and ratings are shared. Each game adds only its own session form and invite step. Launched with Monster Hunter Wilds, with more games on the way.
- **Free to use,** with an optional upgrade for power users.

## See it

<p align="center">
  <img src="media/demo/squad-finder-demo.gif" alt="Squad Finder demo: home screen, session board and game templates" width="300">
</p>

<p align="center"><a href="media/demo/squad-finder-demo.mp4">Watch the demo clip (MP4)</a></p>

| Home | Session board | Game templates |
| :---: | :---: | :---: |
| <img src="media/screenshots/01-home.png" width="240" alt="Squad Finder home screen"> | <img src="media/screenshots/02-session-board.png" width="240" alt="The session board with filters"> | <img src="media/screenshots/03-game-templates.png" width="240" alt="Game template for the launch game"> |

## Build timeline

Built in days. Launched when gamers were ready for it.

| Date | Milestone |
| --- | --- |
| Oct 21, 2026 | Nathan brings the problem. A clickable prototype is built the same day. |
| Oct 22, 2026 | Production build starts. Within days, the board, squad rooms, ratings, profiles, crossplay and game templates are built. |
| Oct to Dec 2026 | Launch held on purpose, on Nathan's call: the best moment is the holiday season, when the new games drop and players have time to play. |
| Dec 2026 | Payments go live. The first real subscription is paid, then refunded, and the whole cycle runs end to end automatically with no human touching it. |
| Dec 2026 | Launch link shared with a Discord community of 36,000+ gamers, going into the new year. |

## How it's built

Squad Finder was designed and shipped by a small team working with AI: a founder, a game designer, and AI agents for building, testing, design and launch.

| Layer | Technology |
| --- | --- |
| Front end | React + TypeScript on TanStack Start |
| UI | Tailwind CSS, shadcn/ui |
| Back end | Lovable Cloud (Postgres database, sign-in, server functions) |
| Payments | PayPal checkout and subscriptions |
| Built with | Lovable, plus a team of AI agents |
| Hosting | squadfinder.vca-os.com |

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for a diagram of how the pieces talk to each other.

The product's source code is private. This repository is the public showcase.

## Who's behind it

**Squad Finder™ by BOOMBÖKS · Powered by VCA OS**
A BMV Holdings LLC company · © 2026 BMV Holdings LLC

- Concept by Nathan Evander, gamer & game designer.
- Built by Vince Carol and Associates: you bring the problem, we ship the solution. [vca-os.com/boomboks](https://vca-os.com/boomboks)

---

<sub>Squad Finder is an independent product and is not affiliated with, endorsed by or sponsored by any game publisher or platform holder. Game titles and platform names are trademarks of their respective owners and are used only to describe compatibility. See <a href="NOTICE.md">NOTICE.md</a>.</sub>
