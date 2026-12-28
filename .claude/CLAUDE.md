# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Стан проєкту

Steam Backlog Investor: вебзастосунок, що показує бібліотеку Steam як інвестиційний портфель. Коду й файлів збірки ще немає. Ідея, метрики, межі MVP і обмеження описані в `docs/project-description.md`: прочитай його перед задачею.

## Запланований стек

Java 25, Spring Boot 4.1, Gradle, PostgreSQL + Flyway, Thymeleaf + HTMX. Тести: JUnit, WireMock, Testcontainers, Playwright; архітектуру контролює ArchUnit. Локальний запуск через Docker Compose.

## Перевірка

`./gradlew check` (запрацює, коли з'явиться Gradle-проєкт). Запускай перед тим, як звітувати про готовність.

## Обмеження домену

Правила даних Steam і метрик для Java-коду та шаблонів: `.claude/rules/domain.md`.

## Безпека

- API-ключ береться лише зі змінної `STEAM_API_KEY` і не потрапляє в git та логи.

## Як працюємо

- Одна задача дорівнює одному невеликому diff, який читається повністю.
- Свою помилку та правило, яке її виправило, записуй у `LESSONS.md`.
