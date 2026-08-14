# Playwright Learning

A personal sandbox for learning [Playwright](https://playwright.dev/) — trying out new features, working through course exercises, and experimenting with an AI-assisted coding workflow (Claude Code) along the way.

This isn't a production project. Expect messy commits, half-finished experiments, and notes-to-self as I go.

## Goals

- Get hands-on with Playwright: locators, fixtures, tracing, visual testing, API testing, etc.
- Work through external course material and reproduce/extend the examples here.
- Learn how to pair with an AI coding assistant effectively — what to delegate, what to review closely, and how to keep a test suite trustworthy when AI is writing part of it.

## Project structure

```
tests/     # Active Playwright specs (test dir configured in playwright.config.ts)
e2e/       # Older/alternate specs — may be experiments or leftovers from earlier exercises
```

## Getting started

```bash
npm install
npx playwright install --with-deps
```

## Running tests

```bash
npx playwright test              # run all tests headless
npx playwright test --ui         # interactive UI mode
npx playwright test --headed     # watch the browser
npx playwright show-report       # view the HTML report from the last run
```

CI runs the full suite on every push/PR to `main`/`master` via `.github/workflows/playwright.yml` and uploads the HTML report as an artifact.

## Notes

- `playwright.config.ts` runs against Chromium, Firefox, and WebKit by default.
- Traces are captured on first retry (`trace: 'on-first-retry'`) — useful for debugging flaky tests via `npx playwright show-trace`.
- Since this is a learning repo, feel free to break things in a branch, and use commit messages to record *what* concept or course section a change was exploring.
