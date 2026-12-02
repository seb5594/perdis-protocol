# perdis-protocol

The single source of truth for how a **PERDIS** staff-scheduling portal behaves, written down
once so every client reads the same thing the same way.

PERDIS (by INIT Mobility Software Solutions) is the roster system many bus and tram companies in
Germany, Austria and the Netherlands run. Drivers reach their roster through one of two front
ends — the **WebComm** browser portal or the **AppComm** smartphone service. Neither has a
documented interface, so a client has to read the portal the way a browser would.

This repository does not talk to any portal itself. It holds the knowledge that two separate
clients need, so they stay in step:

- the **[Home Assistant integration](https://github.com/seb5594/hass-perdis_roster-integration)** (Python)
- the **perdis-android app** (Kotlin)

## What is in here

| Folder | Contents |
| --- | --- |
| [`spec/`](spec/) | How each portal is reached and read: the login flow, which pages matter, and how their contents map onto the domain model. |
| [`model/`](model/) | The portal-independent domain model both clients produce — the shape of a roster, a shift, the accounts. Language-neutral. |
| [`fixtures/`](fixtures/) | A golden corpus of real-shaped portal answers (HTML and JSON). Both clients run their parsers against these exact files, so "the Python side parses it like this" and "the Kotlin side parses it like that" can never quietly drift apart. |

## How the two clients use it

Both repositories include this one as a **git submodule** and point their parser tests at
`fixtures/`. A fixture is the contract: when a new portal quirk shows up, the fixture that
captures it is added here first, then each client is made to pass it. That keeps one shared
definition of "correct" instead of two that slowly disagree.

```
hass-perdis_roster-integration ──┐
                                 ├── vendors ──► perdis-protocol (spec · model · fixtures)
perdis-android ──────────────────┘
```

## A note on the portals

Everything here was learned by reading public login pages and the portal a signed-in driver
sees — there is no official documentation and no inside knowledge. A portal update can change any
of it at any time. The fixtures are shaped like real answers but carry no real personal data.

## License

[MIT](LICENSE) © seb5594. Not affiliated with, endorsed by or supported by INIT Mobility
Software Solutions GmbH.
