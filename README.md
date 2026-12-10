<!-- Profile README for github.com/orhunakkan. Source: this repo. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Orhun Akkan, AI QA Engineer and test automation engineer, open to new roles. 8+ years testing web apps with Playwright, Cypress and Selenium." src="assets/header-light.svg" width="100%">
</picture>

I'm a QA engineer with 8+ years of test automation across healthcare, finance and consulting. Today I run an
agentic QA process: Claude Code turns acceptance criteria into Playwright tests and drives a real browser through
Playwright MCP to check fixes, all inside guardrails I set. I review every test it writes before it merges.

In my own time I build **[Folio](https://agenticlibrary.app)**, an AI reading app, and
**[Test Automation Hub](https://github.com/orhunakkan/test-automation-hub)**, which tests Folio with three
different frameworks.

**I'm open to new roles** in QA, test automation and AI-assisted quality engineering.
[Message me on LinkedIn](https://www.linkedin.com/in/orhun-akkan/).

## Build it, then test it

```mermaid
flowchart LR
  change["Code change,<br/>test first"] --> gates["Vitest: unit, integration,<br/>component · 80% coverage<br/>on changed lines"]
  gates --> ci["GitHub Actions CI"] --> dev["dev.agenticlibrary.app"]
  dev -. "promoted<br/>by hand" .-> prod["agenticlibrary.app"]
  dev -- "Chromium + Firefox" --> hub
  subgraph hub["Test Automation Hub"]
    direction TB
    sel["Selenium · Java"]
    pw["Playwright · TypeScript"]
    cy["Cypress · JavaScript"]
  end
```

Folio tests itself from the inside, with three test suites and a coverage gate on every change. Test Automation Hub
tests it from the outside, the way a user would: one app, two browsers, three tools.

## Folio

<a href="https://agenticlibrary.app"><img alt="Folio: a calm place to read on any screen. The reader on a laptop and a phone, open at chapter 1 of Pride and Prejudice." src="assets/folio.png" width="100%"></a>

**A calm place to read on any screen.** Free at [agenticlibrary.app](https://agenticlibrary.app), open source under
MIT. [Repo](https://github.com/orhunakkan/agentic-library)
&nbsp;[![CI](https://github.com/orhunakkan/agentic-library/actions/workflows/ci.yml/badge.svg)](https://github.com/orhunakkan/agentic-library/actions/workflows/ci.yml)

- **Ask the AI.** Answers come from the book itself, each linked to its page, and only from the pages you've read.
  Tutor mode, quizzes, flashcards, and an X-Ray of the people and places so far.
- **Listen.** Any book read aloud, sentence by sentence, in a natural voice that runs in the browser and works
  offline. Pair an audiobook with its ebook and switch between them at each chapter.
- **Use it from an agent.** A read-only MCP server lets Claude Code and other agents read your library.
- **Quality built in.** Tests come first. Commits are scanned for secrets, pushes run every suite, and a deploy
  happens only after CI passes.

<sub>TanStack Start · React 19 · TypeScript · Postgres · Vitest · Biome · Claude API · Docker</sub>

## Test Automation Hub

One app, three frameworks. Each covers as many layers of the test pyramid as its tool allows, runs in Docker, and
has an `AGENTS.md` so AI coding agents can work in it safely.
[Repo](https://github.com/orhunakkan/test-automation-hub)

| Framework | Language | Runner and assertions | Latest run |
|---|---|---|---|
| [Selenium](https://github.com/orhunakkan/test-automation-hub/tree/main/selenium-java-framework) | Java | JUnit, AssertJ | [![Selenium](https://github.com/orhunakkan/test-automation-hub/actions/workflows/selenium.yml/badge.svg)](https://github.com/orhunakkan/test-automation-hub/actions/workflows/selenium.yml) |
| [Playwright](https://github.com/orhunakkan/test-automation-hub/tree/main/playwright-typescript-framework) | TypeScript | Playwright Test | [![Playwright](https://github.com/orhunakkan/test-automation-hub/actions/workflows/playwright.yml/badge.svg)](https://github.com/orhunakkan/test-automation-hub/actions/workflows/playwright.yml) |
| [Cypress](https://github.com/orhunakkan/test-automation-hub/tree/main/cypress-javascript-framework) | JavaScript | Mocha, Chai | [![Cypress](https://github.com/orhunakkan/test-automation-hub/actions/workflows/cypress.yml/badge.svg)](https://github.com/orhunakkan/test-automation-hub/actions/workflows/cypress.yml) |

[CAPABILITIES.md](https://github.com/orhunakkan/test-automation-hub/blob/main/CAPABILITIES.md) compares what the
three tools can test, layer by layer, and which free libraries fill the gaps.

## Experience

| Role | Company | Years | Focus |
|---|---|---|---|
| AI QA Engineer | Tapestry Health | 2026 – now | Agentic QA with Claude Code and Playwright MCP, API tests, k6 |
| Test Automation Engineer | Northern Trust | 2024 – 2026 | Playwright framework from scratch, visual regression, CI across environments |
| Senior QA Engineer | Aspirion | 2021 – 2024 | Cypress, API tests, Azure Pipelines regression runs |
| Software Quality Engineer | Slalom Build | 2018 – 2021 | Consulting; Selenium and Java, Cucumber, Rest-Assured |

**UI automation:** Playwright · Cypress · Selenium WebDriver<br>
**API and performance:** Playwright and Cypress API testing · Rest-Assured · Postman · k6<br>
**AI and agents:** Claude Code · Codex · GitHub Copilot · Playwright MCP · Playwright CLI<br>
**Languages:** TypeScript · JavaScript · Java · SQL<br>
**CI/CD and data:** GitHub Actions · Azure Pipelines · Docker · PostgreSQL · MySQL

## Also built

| | |
|---|---|
| [**Soz**](https://github.com/orhunakkan/ubuntu-soz)<br>Offline English and Turkish dictation for Ubuntu, with Whisper on the GPU. | [**Claude Sync**](https://github.com/orhunakkan/claude-sync-app)<br>Syncs Claude Code sessions between machines, end-to-end encrypted. |
| [**Update Hub**](https://github.com/orhunakkan/ubuntu-update-hub)<br>Every Ubuntu update in one window: APT, snap, firmware and releases. | [**Web to App**](https://github.com/orhunakkan/ubuntu-web-to-app)<br>Turns websites into Ubuntu apps with their own dock icon. |
| [**Lumen**](https://github.com/orhunakkan/ubuntu-lumen)<br>RGB lighting control for Ubuntu that follows the system accent color. | [**Adhan**](https://github.com/orhunakkan/adhan-app)<br>An offline-first azan clock PWA for an always-on iPad. |
| [**TIF Creator**](https://github.com/orhunakkan/tif-creator)<br>Builds print-ready DTF gang sheets without Photoshop. | **Small tools**<br>[Kraken LCD](https://github.com/orhunakkan/ubuntu-kraken-lcd) temperatures · [RAM monitor](https://github.com/orhunakkan/ubuntu-ram-monitor) for the top bar |

---

<sub>Chicago area · fluent in English and Turkish · authorized to work in the U.S. without sponsorship</sub>
