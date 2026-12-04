# Test Code Standards

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Tests are production code. They get review, naming, structure, and refactoring. These standards come from the Playwright framework in the sample project, with notes where the Java and Selenium equivalent differs.

## Principles

1. **A test tells a story.** Someone should understand what broke from the test name alone.
2. **One behaviour per test.** If the name needs "and", it is probably two tests.
3. **Independent and repeatable.** Any test can run alone, in any order, in parallel.
4. **Readable beats clever.** A test is read many times and changed rarely.

## Naming and structure

| Rule | Example |
|---|---|
| Name the behaviour, not the method | `wrong password shows an error`, not `testLogin2` |
| Group related tests in a describe block | `Login`, `Storefront`, `Carts API` |
| Tag tests by type | `@smoke`, `@api`, `@ui`, `@hybrid`, `@a11y`, `@visual` |
| Mirror the folder to the type | `tests/api`, `tests/ui`, `tests/hybrid` |
| Keep a test short enough to read at once | If it scrolls, extract steps or split it |

## Structure inside a test

Use the **Arrange, Act, Assert** shape, and make each phase visible. Setup goes through fixtures or the API, not through repeated UI steps.

```ts
test('a newly registered user can log in', async ({ api, registeredUser }) => {
  const response = await new AuthApi(api).login(registeredUser.email, registeredUser.password);

  expect(response.status()).toBe(200);
});
```

For longer UI flows, use `test.step` to make reports readable:

```ts
await test.step('Log in through the UI', async () => { /* ... */ });
```

## Locators

Prefer, in this order:

1. **Role and accessible name** (`getByRole('button', { name: 'Sign in' })`)
2. **Test IDs** (`getByTestId('login-submit')`), which Toolshop exposes through its `data-test` attribute
3. **Text** where the wording is part of the behaviour
4. **CSS or XPath** only as a last resort, and with a comment explaining why

Never locate by position or by a long chain of CSS classes. When the UI changes, those break first.

## Waiting

| Do | Do not |
|---|---|
| Use web-first assertions (`await expect(locator).toBeVisible()`) | `waitForTimeout(3000)` |
| Wait for a specific response or element state | Fixed sleeps |
| Set timeouts in configuration | Scatter timeouts through tests |

*Java and Selenium:* use explicit waits (`WebDriverWait` with an expected condition) and never `Thread.sleep()` or a long implicit wait.

## Page objects and components

- A page object holds **locators and actions** for one page. It does not hold test data or decide what passes.
- **Assertions live in the test**, not the page object, so a reader sees what is being checked. Small helper methods that wait for a state are fine.
- Shared UI such as the header is a **component** used by several pages, defined once.
- Assign locators in the constructor so they do not depend on field initialisation order.

## Test data

- Create data through **builders** that produce unique, valid values. Avoid hardcoded emails or names.
- Make each test create its own data. Never rely on data left by another test.
- Use seeded demo accounts for login only, and never modify them.
- No real personal data, ever.

## Configuration and secrets

- URLs, credentials, and timeouts come from environment configuration, not from test code.
- `.env` files stay out of version control. Commit a `.env.example` instead.
- CI reads values from repository variables or secrets.

## Assertions

- Assert **one logical thing** per test, even if it takes several lines.
- Add context to assertions where the default message would not explain a failure:

  ```ts
  expect(response.status(), `register failed: ${await response.text()}`).toBe(201);
  ```

- Assert on **what the user would notice**, not on implementation details.

## Fixtures and shared code

- Import `test` and `expect` from the framework's fixtures, never directly from the library, so every test gets the same setup.
- Put reusable setup in fixtures. Use worker scope only for things that are expensive and safe to share (such as an auth token).
- Small, single-purpose helpers beat a large utilities file.

## What a reviewer checks

See the [code review checklist](../05-team/code-review-checklist.md). In short: Does the name say what is tested? Is it independent? Does it test at the right level? Are locators stable? Is the data its own? Is there any sleep or hidden dependency?

## Exceptions

A standard that never has exceptions is a sign nobody is thinking. Break a rule when there is a good reason, and say why in a comment. Update the standard if the same exception keeps appearing.