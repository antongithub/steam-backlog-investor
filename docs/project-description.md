# Steam Backlog Investor

> Your Steam library as an investment portfolio.

## Idea

A web application imports a Steam library and shows it as a portfolio:
what an hour of a game costs, which purchases have "paid off", how much money sits
in games I have never launched, and what is worth playing next.

## Why I am doing this

1. **Practising agentic engineering.** This is the main goal. I set tasks, write
   specifications and review the results, while an agent writes the code.
2. **A familiar stack.** I am a senior Java developer, so I spot the agent's mistakes quickly
   and can focus on the process rather than on learning the language.
3. **Personal interest.** The project combines video games and investing, and I will
   use it myself.

Making money is not a goal of the project.

## What the MVP does

- Imports a library by SteamID, re-imports without duplicates
- Estimates a game's value from its current store price
- Manual entry of the real purchase price
- Portfolio metrics
- "What to play next" recommendation
- One report page with filters, sorting and search

### Metrics

| Metric | Formula |
|---|---|
| Portfolio value | sum of the prices of all games |
| Cost per hour | price / hours played |
| Dead capital | sum of the prices of games with 0 hours |
| Active share | games with > 2 h / all games |
| Paid off | cost per hour ≤ threshold ($1 by default) |

### Out of MVP scope

- Multiple users and sign-in through Steam
- A separate React frontend
- Purchase history import
- Other platforms (Epic, GOG, PlayStation)

## Stack

| Part | Technology |
|---|---|
| Language | Java 25 (LTS) |
| Framework | Spring Boot 4.1 |
| Database | PostgreSQL + Flyway |
| UI | Thymeleaf + HTMX |
| Tests | JUnit, WireMock, Testcontainers, Playwright |
| Architecture enforcement | ArchUnit |
| Build | Gradle |
| Local run | Docker Compose |

## Data sources

- **Steam Web API** (`GetOwnedGames`): games and playtime
- **Steam Store** (`appdetails`): current prices. The endpoint is unofficial, so
  responses are cached

## Constraints

- The Steam API does not provide the purchase price, so estimates are marked `≈` in the UI
- "Game details" in the Steam privacy settings must be public
- Steam returns time in minutes, not hours
- Cost per hour is not calculated for games with 0 hours
- The API key is stored only in the `STEAM_API_KEY` variable and never ends up
  in git or logs

## How I work with the agent

- I don't fix code by hand; I refine the specification, rules or tests instead
- One task equals one small diff that I read in full
- The agent checks itself with `./gradlew check`
- I record the agent's mistakes and the rules that fixed them in `LESSONS.md`

## Definition of done

I open the page, see up-to-date data for my library and within a minute
understand what to play next.

## After the MVP

- [ ] **Portfolio history:** daily snapshots, charts, annual report
- [ ] **Pre-purchase advisor:** a verdict from a link to a game
- [ ] **MCP server:** portfolio access for AI agents
