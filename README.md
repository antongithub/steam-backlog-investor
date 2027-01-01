# Steam Backlog Investor

A web application that imports a Steam library and shows what an hour of each game costs,
which purchases have paid off, how much money sits in games never launched,
and what to play next.

## Why I am doing this

1. **Practising agentic engineering.** This is the main goal. I set tasks, write specifications
   and review the results, while an agent writes the code.
2. **A familiar stack.** I am a Java developer, so I spot the agent's mistakes quickly
   and can focus on the process rather than on learning the language.
3. **Personal interest.** The project combines video games and investing, and I will use it myself.

## Status

**Early stage.** There is no business code and no Gradle build yet, so the application cannot be run.
Everything below describes what is planned.

## MVP

- Import a library by SteamID, re-import without duplicates
- Value a game at its current Steam Store price
- Enter the real purchase price by hand
- Portfolio metrics
- "What to play next" recommendation
- One report page with filters, sorting and search

### Metrics

| Metric | Formula |
|---|---|
| Portfolio value | sum of the prices of all games |
| Cost per hour | price / hours played, not calculated for 0 hours |
| Dead capital | sum of the prices of games with 0 hours |
| Active share | games with more than 2 hours / all games |
| Paid off | cost per hour ≤ threshold ($1 by default) |

Metrics use the purchase price. Without one they use the store price, marked `≈`.

### Out of scope for the MVP

Multiple users and sign-in through Steam, a separate React frontend, purchase history import
and other platforms (Epic, GOG, PlayStation).

## Planned stack

Java 25, Spring Boot 4.1, Gradle, PostgreSQL + Flyway, Thymeleaf + HTMX.

Tests: JUnit, WireMock, Testcontainers, Playwright, ArchUnit.

Local run via Docker Compose.

## Documentation

- [Project description](docs/project-description.md)
- [Bounded context map and glossary](docs/bc-map.md)
- [Architecture and decisions](ARCHITECTURE.md)
- [Lessons learned](LESSONS.md)
