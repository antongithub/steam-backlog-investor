# Architecture

Modular monolith, feature-first: one bounded context (BC) equals one package
in `com.example.steambacklog`. The idea and metrics are described in `docs/project-description.md`.

## BC map

An arrow means "calls the public API".

```mermaid
graph LR
    portfolio["portfolio<br/>metrics, report, recommendation"]
    library["library<br/>import, playtime"]
    pricing["pricing<br/>prices, cache, purchase price"]

    portfolio --> library
    portfolio --> pricing
```

| BC | What a "game" is | Responsible for | External source |
|---|---|---|---|
| `library` | appId, name, minutes | import by SteamID, re-import without duplicates | Steam Web API `GetOwnedGames` |
| `pricing` | appId, store price with time of retrieval, purchase price | current price, its cache, manual purchase price | Steam Store `appdetails` |
| `portfolio` | value, hours, payback | metrics, report with filters, sorting and search, recommendation | none |

## Dependency rules

1. Only `portfolio → library` and `portfolio → pricing` are allowed.
2. `library` and `pricing` do not depend on each other or on `portfolio`.
3. Only a module's public API may be called. A module's public types are its API,
   all other classes are package-private.
4. Each table has exactly one owner. A module does not read or modify other modules' tables,
   in particular it does not JOIN them or map JPA relationships to them.
5. Only infrastructure needed by all modules goes into `shared`.
   `shared` does not depend on any BC.

## Structure

```
com.example.steambacklog
├── library/
├── pricing/
├── portfolio/
└── shared/      # created once there is something to put in it
```

Templates are located in `src/main/resources/templates/<module>/`.

Inside, a module is flat. Layers (hexagonal) are added only in a BC where
complex logic appears; at that point rule 3 must be revisited, because package-private does not work
across subpackages. Steam clients are hidden behind an interface.

## Decisions

**`portfolio` gets data through direct calls, not through events.**

- Why: a single user and a small amount of data, while the metrics need up-to-date
  playtime and price at the same time.
- Cost of the decision: `portfolio` depends on two modules.
- Revisit if: a dependency in the opposite direction appears or a module has to be
  extracted into a separate service.

**Architecture rules are enforced with ArchUnit.**

- Why: the project is a single Gradle module, so the compiler does not stop one BC from importing
  another. ArchUnit rules are ordinary JUnit tests that run in `./gradlew check` and check
  dependency direction and cycles between packages.
- Cost of the decision: violations show up only when tests run, not at compile time.
- Revisit if: the number of BCs grows or violations start slipping past the tests.

## Enforcement

Rules 1, 2, 3 and 5 are to be checked by ArchUnit in `./gradlew check`. **There are no tests yet**,
so right now nothing guarantees the rules. ArchUnit cannot check rule 4 for SQL:
it has to be checked in review.

When adding a new BC, update the map and the table.
