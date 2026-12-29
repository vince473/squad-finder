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

## Problems we solved

Four problems most builders run into, and how Squad Finder handles them. Every claim here is live in production.

**1. The last-seat race.**
Two players tap the last open spot in the same second. Who gets in? One. Every time. Joining locks that squad in the database, seats one player and closes the door, so a squad can never overfill.

**2. The 60-second handoff.**
When a player drops, the open seat is held for the next player in line for 60 seconds. If they don't claim it, the offer moves to the next person. No seat sits empty, and nobody grabs one they weren't offered.

**3. Payments that unlock only when they're verified.**
Nothing unlocks because the browser says "I paid." Access changes only when PayPal sends a signed event and the signature checks out, and each event is processed exactly once, even if PayPal sends it twice. In our live test, a real payment unlocked the account in 5 seconds. When it was refunded, access shut itself off with no human touching it.

**4. Buttons that die inside TikTok and Instagram.**
Most players open Squad Finder from a link inside an app. Some of those in-app browsers silently skip pop-up "Are you sure?" boxes, so a Cancel or Leave button can look like it does nothing. Every confirmation in Squad Finder is an in-page dialog instead, and it works the same in every browser.

## How it's built

Squad Finder was designed and shipped by a small team: a founder and a game designer, with VCA handling the build, testing, design and launch.

| Layer | Technology |
| --- | --- |
| Front end | React + TypeScript on TanStack Start |
| UI | Tailwind CSS, shadcn/ui |
| Back end | Lovable Cloud (Postgres database, sign-in, server functions) |
| Payments | PayPal checkout and subscriptions |
| Built with | Lovable, Claude Code |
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
