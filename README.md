# Hi, I'm Klismam 👋 — QA Automation Engineer

**2+ years in QA, 1+ year in test automation** · web, REST API, Android and Windows desktop · Remote from Brazil (UTC-3) · English: B2 · Open to remote and hybrid roles

I make releases safer by building automated test suites that catch real bugs and explain why a test failed, so teams spend minutes on diagnosis instead of hours. I have built them in production for a B2B CRM, a native Android app and a legacy Windows ERP. I also build products test-first, like the Android game below. I started testing as a systems analyst, kept doing it as an implementation analyst, helped set up the company's dedicated QA practice, and moved into automation from there. I also test AI-powered systems (LLM evaluation and prompt injection) and use AI coding agents under written, linted rules.

**Selected results**

* **Production web CRM:** 1,190 automated tests (E2E + API contracts + load) that run offline on mocks or against the live backend, with a weekly job that detects when the mocks drift from the real API.
* **Production Android and Windows apps:** real defects found and documented (3 confirmed app bugs and regressions; 2 ERP defects kept as red-on-purpose scenarios); ERP spec time cut from 4m18s to 1m55s.
* **Flaky tests fixed at the cause, not retried:** two WebKit timing races measured and handled, failure rate ~7% → 0 in 151 runs, with no retries or sleeps.
* **Faster triage:** every red test is labeled with its root-cause category and the next step to take.
* **Money is never lost or sent twice:** 20 parallel retries → 1 debit, in [pytest-wallet-api-suite](https://github.com/Kal9941/pytest-wallet-api-suite).
* **No deadlocks between parallel transfers:** 50 crossed transfers → 0 deadlocks, in the same suite.
* **AI support assistant evaluated:** the cases cover groundedness, honest refusals and prompt injection (direct and indirect), and the evaluation itself is tested before the model.

> **2,547+ public tests** — UI end-to-end (web + Android), API contracts, unit and database tests, plus a [live Allure report](https://kal9941.github.io/appium-save-the-stickman/). I use AI coding agents under written, linted rules; the test design and the decisions are mine.

---

## 💸 Featured: pytest Wallet API Suite — a digital wallet, tested from unit to load

A multi-currency wallet made of two Python services, built test-first with its own suite. The tests check that money is never lost, never sent twice, and never sent when the fraud check cannot answer.

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[pytest-wallet-api-suite](https://github.com/Kal9941/pytest-wallet-api-suite)** | FastAPI · PostgreSQL 17 · pytest · Playwright · Pact · Testcontainers | 462+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/pytest-wallet-api-suite/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/pytest-wallet-api-suite/actions/workflows/ci.yml) | 921+ executions; consumer-driven contract (Pact) between the wallet and antifraud services; OWASP ZAP on every pull request; Schemathesis fuzzing; BOLA checks; Locust load with a p95 gate; Playwright on 3 browsers; axe-core WCAG 2.2 AA; real PostgreSQL via Testcontainers; [live Allure report](https://kal9941.github.io/pytest-wallet-api-suite/); [bugs found and fixed](https://github.com/Kal9941/pytest-wallet-api-suite#bugs-found-and-fixed) |

## 🧭 Testing an AI assistant

A support assistant that answers from a FAQ, and the suite that checks whether it invents facts, admits what it does not know and resists prompt injection.

**Status:** in progress, v0.3 of v1.0

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[llm-assistant-eval-suite](https://github.com/Kal9941/llm-assistant-eval-suite)** | promptfoo · Claude (official Anthropic SDK) · FastAPI · pytest | 295+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/llm-assistant-eval-suite/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/llm-assistant-eval-suite/actions/workflows/ci.yml) | 40 evaluation cases in 6 risk categories, not counted as tests; two prompts compared; exact checks plus an LLM judge; evaluation proven with scripted assistants |

## 🪢 Save the Stickman — a real product, tested end to end

A guest-first Android hangman game (*Salve o Boneco*; UI in Portuguese, English and Spanish, with production still in Portuguese only) where the hidden word and the score live in Postgres, never on the device. The app, the database and the E2E suite are separate repositories that exchange test requests and findings through queues their AI agents watch.

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[app-save-the-stickman](https://github.com/Kal9941/app-save-the-stickman)** | Kotlin Multiplatform · Jetpack Compose · Supabase | 545+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/app-save-the-stickman/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/app-save-the-stickman/actions/workflows/ci.yml) | Untrusted client: game and score only through server RPCs; every failure mapped to Offline / Unauthorized / Contract / Unknown; WCAG AA contrast asserted; selector inventory guarded by a unit test |
| **[db-save-the-stickman](https://github.com/Kal9941/db-save-the-stickman)** | Supabase · PostgreSQL 17 · pgTAP | 668+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/db-save-the-stickman/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/db-save-the-stickman/actions/workflows/ci.yml) | RLS default deny on every table, writes only through `security definer` RPCs; rate limit, anti-farm, streaks, rankings and account deletion; private word pool (900 Portuguese, 600 English and 600 Spanish words) |
| **[appium-save-the-stickman](https://github.com/Kal9941/appium-save-the-stickman)** | Appium 3.9 · WebdriverIO · Cucumber · Allure | 100+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/appium-save-the-stickman/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/appium-save-the-stickman/actions/workflows/ci.yml) | Real Supabase backend, no mocks: expected texts read from live config tables; random-word oracle (hit XOR miss); SHA-256-checked APKs; video + logcat on failure; [live Allure report](https://kal9941.github.io/appium-save-the-stickman/) |

## ✅ Same scope, three frameworks

The SauceDemo + JSONPlaceholder scope is implemented three times — **Cypress**, **Playwright** and **Selenium** — with matching scenario titles, so the tools can be compared side by side.

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[playwright-e2e-suite](https://github.com/Kal9941/playwright-e2e-suite)** | Playwright 1.66 · TypeScript · Zod | 173+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/playwright-e2e-suite/playwright.yml?branch=main&label=CI)](https://github.com/Kal9941/playwright-e2e-suite/actions/workflows/playwright.yml) | 351+ executions on 3 engines + 2 phones; failure trace; WebKit races measured and handled (~7% → 151/151) |
| **[selenium-java-cucumber-suite](https://github.com/Kal9941/selenium-java-cucumber-suite)** | Selenium 4.54 · Java 21 · Cucumber · REST Assured | 155+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/selenium-java-cucumber-suite/selenium.yml?branch=main&label=CI)](https://github.com/Kal9941/selenium-java-cucumber-suite/actions/workflows/selenium.yml) | 312+ executions on Chrome, Firefox and Edge; WebDriver BiDi capture; JSON Schema contracts |
| **[cypress-bdd-suite](https://github.com/Kal9941/cypress-bdd-suite)** | Cypress 15 · Cucumber · Allure · k6 | 149+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/cypress-bdd-suite/cypress.yml?branch=main&label=CI)](https://github.com/Kal9941/cypress-bdd-suite/actions/workflows/cypress.yml) | 310+ executions on Chrome, Firefox and Edge; network stubbing, accessibility and pixel-exact visual checks; k6 SLA gate (p95 < 500 ms on reads); [live Allure report](https://kal9941.github.io/cypress-bdd-suite/) |

## 🤖 Tooling

| Project | Stack | Tests | CI | Highlights |
| :--- | :--- | ---: | :---: | :--- |
| **[agents-context-framework](https://github.com/Kal9941/agents-context-framework)** | Markdown · Node.js | 124+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kal9941/agents-context-framework/ci.yml?branch=main&label=CI)](https://github.com/Kal9941/agents-context-framework/actions/workflows/ci.yml) | Project memory for AI coding agents, checked by a linter; the part read at startup is 53% to 87% smaller than the full memory, measured on 10 projects |

---

## 🔒 Employer work — case studies

Built for an employer: the code is private and the numbers cannot be checked here. The [case studies](https://github.com/Kal9941/qa-automation-case-studies) describe the architecture and the measured results.

| Project | Stack | Tests | Highlights |
| :--- | :--- | ---: | :--- |
| **[Web CRM platform](https://github.com/Kal9941/qa-automation-case-studies#1--web-crm-platform--e2e-api-contracts--load)** | Cypress 15 · k6 · Zod | 1,190 | Web E2E + direct API contracts; every spec runs offline on mocks or against the live backend; weekly mock drift check |
| **[Native Android app](https://github.com/Kal9941/qa-automation-case-studies#2--native-android-app--jetpack-compose)** | Appium 3.8 · UiAutomator2 · WebdriverIO · Cucumber | 198 | Android Jetpack Compose app against its real backend; no XPath; zeroed app state before each scenario |
| **[Legacy Windows ERP](https://github.com/Kal9941/qa-automation-case-studies#3--legacy-windows-erp--win32--delphi-vcl)** | Appium Windows Driver · WebdriverIO · Cucumber | 24 | Delphi VCL ERP; spec time 4m18s → 1m55s; prices checked against a calculation model that reads the database |

Public and private together: 3,959+ automated tests, not counting the 124+ tests of agents-context-framework itself.

---

## 🛠️ Toolbox

Cypress · Playwright · Selenium · Appium · WebdriverIO · Cucumber / Gherkin · pytest · k6 · Locust · REST Assured · Postman / Newman · Pact · Hypothesis · Schemathesis · OWASP ZAP · promptfoo · Anthropic SDK · axe-core · Zod · JSON Schema · Allure · pgTAP · Testcontainers · TypeScript · JavaScript · Java · Python · Kotlin · Jetpack Compose · FastAPI · Supabase · PostgreSQL · Docker · GitHub Actions · Jira · Scrum

---

## 👤 Contact

**Klismam Monteiro** — QA Automation Engineer
* **LinkedIn:** [klismam-monteiro](https://www.linkedin.com/in/klismam-monteiro-17bb37201)
* **GitHub:** [@Kal9941](https://github.com/Kal9941)
* **Email:** [klismammonteiro1994@gmail.com](mailto:klismammonteiro1994@gmail.com)
