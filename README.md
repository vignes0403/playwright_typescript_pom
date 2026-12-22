# Playwright TypeScript POM Demo

A minimal Playwright + TypeScript Page Object Model (POM) project automating basic Demoblaze user flows (`SignUp`, `Login`, `Add to Cart`, and `Remove from Cart`).

> **Note:** This is a personal practice repository for learning and organizing Playwright Page Object Model patterns.

## Folder Structure

```text
pom/
├── pages/                  # Page Object classes (locators & user actions)
│   ├── SignUpPage.ts
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   └── CartPage.ts
├── tests/                  # Playwright test specs
│   └── pom-demo.spec.ts
├── playwright.config.ts    # Playwright test runner configuration
├── tsconfig.json           # TypeScript compiler configuration (strict mode)
├── package.json
└── LEARN_TOMORROW.md       # Plain-English study guide across the 5 TS files
```

## Setup & Commands

```bash
# 1. Install dependencies
npm install

# 2. Install Playwright browsers (if not already installed)
npx playwright install

# 3. Type-check TypeScript
npx tsc --noEmit

# 4. List discovered tests
npx playwright test --list

# 5. Run tests (against https://www.demoblaze.com)
npx playwright test

# 6. Open the HTML report after a run
npx playwright show-report
```
