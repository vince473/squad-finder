# Squad Finder architecture

Squad Finder is a web application. Players use it in any phone or desktop browser, with nothing to install. Game sessions themselves happen inside each game: Squad Finder gets the right players together and hands them the IDs they need to link up in-game.

```mermaid
flowchart LR
    P["Players<br/>phone or desktop browser"] --> W["Squad Finder web app<br/>React + TypeScript<br/>TanStack Start"]
    W --> S["Server functions"]
    S --> DB[("Postgres database<br/>profiles, sessions,<br/>squads, ratings")]
    S --> A["Sign-in"]
    S --> PP["PayPal<br/>checkout and subscriptions"]
    PP -. "payment updates" .-> S
    W -. "players link up<br/>using shared in-game IDs" .-> G["The game itself<br/>PC · PS5 · Xbox"]
```

## The pieces

| Piece | What it does |
| --- | --- |
| Web app | The board, posting, Quick Squad, squad rooms, profiles and ratings. Built mobile-first, since most players open it from a Discord link on their phone. |
| Server functions | Handle every action that changes data, so the browser never writes to the database directly. |
| Database | Stores player profiles, open sessions, who joined which squad, and ratings. |
| Sign-in | Player accounts. |
| PayPal | Runs checkout for the optional upgrade. PayPal tells the server when a payment, cancellation or refund happens, and the player's account updates on its own. |
| Game templates | Each game defines its own session form and invite step. Everything else (board, squad room, ratings) is shared, so adding a game doesn't mean rebuilding the product. |

## What isn't here

The product's source code, business rules and payment handling are private and stay off GitHub. This repository shows what Squad Finder is and how it fits together, not how to copy it.
