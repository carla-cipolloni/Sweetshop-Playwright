# Sweetshop — Playwright + TypeScript Regression Suite

A Playwright/TypeScript port of my Sweetshop Selenium/Java/TestNG
automation project, targeting [sweetshop.vivrichards.co.uk](https://sweetshop.vivrichards.co.uk/) which is a small e-commerce demo site built specifically for QA practice.

Built to learn TypeScript syntax by re-implementing
test logic I'd already designed once, rather than learning a new tool
and a new application at the same time.

## About the site

This is a purpose-built practice site (Bootstrap-based, no backend
persistence beyond the session), not a real store:

- `/sweets` — browse products, each with a name, description, price,
  and an "Add to Basket" button. No search feature.
- `/basket` — checkout form: delivery method, promo code, billing
  address, and payment details.
- `/login` — has real seeded test accounts:
  - `oneorder@sweetshop.local` (1 previous order)
  - `twoorders@sweetshop.local` (2 previous orders)
  - `fiveorders@sweetshop.local` (5 previous orders)
  - password for all: any characters on a querty keyboard

## Why port an existing project instead of starting over?

The goal wasn't to write new test cases but to translate my proven automation logic (Page Object Model structure, state change validation, edge-case coverage) into a new language and framework. This way, it's focused on Playwright/Typescript mechanics instead of re-designing tests.

## What's different from the Selenium version

| Selenium/Java                                  | Playwright/TypeScript                                     |
| ---------------------------------------------- | --------------------------------------------------------- |
| Explicit `WebDriverWait` + expected conditions | Built-in auto-waiting on actionability                    |
| TestNG `@Test`, `@BeforeMethod` annotations    | `test()`, `test.describe()`, fixtures                     |
| TestNG HTML reports                            | Playwright's built-in HTML reporter                       |
| Manual browser driver management               | Managed browser binaries via `npx playwright install`     |
| POM classes extend a base driver wrapper       | POM classes extend a `BasePage` holding the `Page` object |

## Setup

```bash
npm install
npx playwright install
```

## Running the tests

```bash
npm test              # headless run
npm run test:headed   # watch the browser execute
npm run test:ui       # Playwright's interactive UI mode, great for debugging
npm run report         # open the HTML report from the last run
```
