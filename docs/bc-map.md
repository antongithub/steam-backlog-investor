# BC map

Planned from `docs/project-description.md`; there is no business code yet.
Dependency rules and architecture decisions live in `ARCHITECTURE.md`.

## Events

These are domain facts, not messages: there is no event bus.

| Event | BC | When it happens |
|---|---|---|
| `LibraryImported` | library | an import by SteamID finished |
| `LibraryImportFailed` | library | Steam returned no data, e.g. "Game details" are private |
| `GameAdded` | library | an import found a game that was not in the library |
| `PlaytimeUpdated` | library | a re-import brought new minutes for a known game |
| `StorePriceUpdated` | pricing | a current price was received from Steam Store |
| `StorePriceUnavailable` | pricing | Steam Store returned no price |
| `PurchasePriceRecorded` | pricing | the user entered the real purchase price |
| `GamePaidOff` | **not assigned** | cost per hour dropped to the threshold or below |

**Why `GamePaidOff` is not assigned.** Its causes are in `library` (playtime) and `pricing`
(price), while the payback rule is in `portfolio`. `portfolio` calculates metrics on request
and stores no previous state, so no module notices the moment a game pays off. For now
"paid off" is a calculated property of a game in the report, not an event.

## Glossary

| BC | Terms |
|---|---|
| library | **OwnedGame**: a game in the Steam library (appId, name, minutes). **Playtime**: minutes played. **SteamId**: whose library is imported. **LibraryImport**: one import run, creates no duplicates |
| pricing | **StorePrice**: current Steam Store price with its time of retrieval. **PurchasePrice**: what the user actually paid, entered by hand. **Estimate (≈)**: a store price used because there is no purchase price |
| portfolio | **Holding**: a game as an investment (value, hours, payback). **CostPerHour**: price / hours played, not calculated for 0 hours. **DeadCapital**: sum of prices of games with 0 hours. **PaybackThreshold**: maximum cost per hour for a paid-off game, $1 by default. **Recommendation**: what to play next |

"Game" alone is ambiguous: use `OwnedGame` or `Holding`. "Price" alone is ambiguous too:
use `StorePrice` or `PurchasePrice`.

**Price rule:** metrics use `PurchasePrice`; if it is not entered, they use `StorePrice` marked `≈`.

## Map

An arrow shows who needs to know about the event. In code the dependency goes the other way:
`portfolio` calls the public API of `library` and `pricing`.

```mermaid
flowchart LR
    library -- "LibraryImported, PlaytimeUpdated" --> portfolio
    pricing -- "StorePriceUpdated, PurchasePriceRecorded" --> portfolio
```

## Structure

One developer changes all BCs.

| BC | Structure now | Why |
|---|---|---|
| library | one flat package, Steam client behind an interface | one entity, simple import logic |
| pricing | one flat package, Steam client behind an interface | two entities, simple logic so far |
| portfolio | one flat package | no stored entities, only calculations |

**First candidate for `domain/app/infra`: pricing.** It depends on an unofficial API that can
change without notice, and it holds two prices with different sources and a rule for choosing
between them. The cache alone is not a reason: it is a technical detail.
