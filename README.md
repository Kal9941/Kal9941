# Hi, I'm Klismam 👋 — QA Automation Engineer

I build test suites that explain their own failures: expected values computed from independent oracles, strict API contracts, failure classifiers that name the root cause, and AI coding agents that work under written, linted rules. I also ship the product side: an Android game with its own database, both test-first.

> **1,187 public tests, green in CI on every repository below** — 268 UI end-to-end (web + Android) · 29 API contract · 500 unit · 390 database assertions (pgTAP) · plus a [live Allure report](https://kal9941.github.io/appium-save-the-stickman/). Every number links to code you can run.

---

## ✅ Verify it yourself

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[playwright-e2e-portfolio](https://github.com/Kal9941/playwright-e2e-portfolio)** | Playwright 1.65 · TypeScript · Zod | 159 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/playwright-e2e-portfolio/playwright.yml?branch=main&label=CI)](https://github.com/Kal9941/playwright-e2e-portfolio/actions/workflows/playwright.yml) | 327 executions on 3 engines + 2 phones; failure trace; WebKit races measured and handled (~7% → 151/151) |
| **[selenium-java-cucumber-suite](https://github.com/Kal9941/selenium-java-cucumber-suite)** | Selenium 4.54 · Java 21 · Cucumber · REST Assured | 87 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/selenium-java-cucumber-suite/selenium.yml?branch=main&label=CI)](https://github.com/Kal9941/selenium-java-cucumber-suite/actions/workflows/selenium.yml) | 171 executions on Chrome, Firefox and Edge; WebDriver BiDi capture; JSON Schema contracts |
| **[qa-cypress-portfolio](https://github.com/Kal9941/qa-cypress-portfolio)** | Cypress 15 · Cucumber · k6 | 70 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/qa-cypress-portfolio/cypress.yml?branch=main&label=CI)](https://github.com/Kal9941/qa-cypress-portfolio/actions/workflows/cypress.yml) | BDD web + API, catalog-based oracles, k6 SLA gate (p95 < 500 ms) |
| **[agents-context-framework](https://github.com/Kal9941/agents-context-framework)** | Markdown · Node.js | — | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/agents-context-framework/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/agents-context-framework/actions/workflows/ci.yml) | Persistent memory and governance for AI coding agents; startup context 44% to 90% smaller, measured on these projects |

The SauceDemo + JSONPlaceholder scope is implemented three times — **Cypress**, **Playwright** and **Selenium** — with matching scenario titles, so the tools can be compared side by side.

### 🪢 Save the Stickman — one product, three repositories

A guest-first Android hangman game (UI in pt-BR, *Salve o Boneco*) where the hidden word and the score live in Postgres, never on the device. The app, the database and the E2E suite are separate repositories that exchange test requests and findings through queues their AI agents watch.

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[app-save-the-stickman](https://github.com/Kal9941/app-save-the-stickman)** | Kotlin Multiplatform · Jetpack Compose · Supabase | 398 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/app-save-the-stickman/ci.yml?branch=master&label=CI)](https://github.com/Kal9941/app-save-the-stickman/actions/workflows/ci.yml) | Untrusted client: game and score only through server RPCs; every failure mapped to Offline / Unauthorized / Contract / Unknown; WCAG AA contrast asserted; selector inventory guarded by a unit test |
| **[db-save-the-stickman](https://github.com/Kal9941/db-save-the-stickman)** | Supabase · PostgreSQL 17 · pgTAP | 417 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/db-save-the-stickman/ci.yml?branch=master&label=CI)](https://github.com/Kal9941/db-save-the-stickman/actions/workflows/ci.yml) | RLS default deny on every table, writes only through `security definer` RPCs; rate limit, anti-farm, streaks, rankings and account deletion; private 900-word pool |
| **[appium-save-the-stickman](https://github.com/Kal9941/appium-save-the-stickman)** | Appium 3.9 · WebdriverIO · Cucumber · Allure | 56 | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/appium-save-the-stickman/ci.yml?branch=master&label=CI)](https://github.com/Kal9941/appium-save-the-stickman/actions/workflows/ci.yml) | Real Supabase backend, no mocks: expected texts read from live config tables; random-word oracle (hit XOR miss); SHA-256-checked APKs; video + logcat on failure; [live Allure report](https://kal9941.github.io/appium-save-the-stickman/) |

---

## 🔒 Employer work — case studies

Built for an employer: the code is private and the numbers cannot be checked here. The [case studies](https://github.com/Kal9941/qa-automation-case-studies) describe the architecture and the measured results.

| Project | Stack | Tests | Highlights |
| :--- | :--- | ---: | :--- |
| **[Web CRM platform](https://github.com/Kal9941/qa-automation-case-studies#1--web-crm-platform--e2e-api-contracts--load)** | Cypress 15 · k6 · Zod | 1,190 | Web E2E + direct API contracts; every spec runs offline on mocks or against the live backend; weekly mock drift check |
| **[Native Android app](https://github.com/Kal9941/qa-automation-case-studies#2--native-android-app--jetpack-compose)** | Appium 3.8 · UiAutomator2 · WebdriverIO · Cucumber | 198 | Android Jetpack Compose app against its real backend; no XPath; zeroed app state before each scenario |
| **[Legacy Windows ERP](https://github.com/Kal9941/qa-automation-case-studies#3--legacy-windows-erp--win32--delphi-vcl)** | Appium Windows Driver · WebdriverIO · Cucumber | 24 | Delphi VCL ERP; spec time 4m18s → 1m55s; prices checked against a calculation model that reads the database |

Public and private together: 2,599 automated tests.

---

## 🛠️ Toolbox

Cypress · Playwright · Selenium · Appium · WebdriverIO · Cucumber / Gherkin · k6 · REST Assured · Zod · JSON Schema · Allure · pgTAP · TypeScript · JavaScript · Java · Kotlin · Jetpack Compose · Supabase · PostgreSQL · GitHub Actions

---

## 👤 Contact

**Klismam Monteiro** — QA Automation Engineer
* **LinkedIn:** [klismam-monteiro](https://www.linkedin.com/in/klismam-monteiro-17bb37201)
* **GitHub:** [@Kal9941](https://github.com/Kal9941)
* **Email:** [klismammonteiro1994@gmail.com](mailto:klismammonteiro1994@gmail.com)
