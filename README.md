# XPath Playground: type a locator, see what it matches

A single-page XPath trainer for teams moving to **Playwright** and **Appium**. Type an XPath and everything it finds lights up on a sample screen. No install, no accounts, nothing leaves your browser.

## How to use it
1. **Pick a topic** on the left: Web basics, iFrames, Pega, Desktop (Appium), JSON / API, or Teresa to Playwright.
2. **Choose an exercise.** Its task appears above the input box.
3. **Type your answer** (XPath, JSONPath or a Playwright-style assertion). Matches highlight live, and you see the matching Playwright or Appium code line.
4. **Press Check.** Stuck? Use Hint, Show answer, or "Copy prompt for AI help" and paste it into any AI chat.

## Topics (250 exercises)
- **Web basics** (40): foundations, predicates and text, axes and tables, challenges, advanced.
- **iFrames** (49): eleven documents: seven sibling frames, nesting up to three levels, two frames with the same name, a frame with no id, tables inside frames. Shows the matching `page.frameLocator(...)` chain.
- **Pega** (17): dynamic ids, a work-area iframe, Test IDs (`data-test-id`), property names, grids.
- **Desktop (Appium)** (16): a drawn Windows-style app screen backed by a simplified UI Automation tree, with the matching `driver.find_element(AppiumBy.XPATH, ...)` call.
- **JSON / API** (85): six response shapes (object, paginated list, top-level array, 401 error, JSON:API, GraphQL). 41 JSONPath exercises (paths, slices, filters, deep search) and 44 assertion exercises (`toBe`, `toEqual`, `toMatchObject`, `toHaveProperty`, regex, asymmetric matchers, `expect.soft`, negative checks). Each assertion must pass on the real response and fail on deliberately broken copies of it.
- **Teresa → Playwright** (43): a searchable reference of Teresa test actions (NLTAs) with the Playwright line each one becomes, plus exercises where you read a Teresa step (action, element, locator, test data) and type the matching Playwright code. Your code runs against a recording stand-in for the page, so it is checked by which locator, method and value it uses.

The Pega and desktop samples are simplified. Confirm real behaviour in your own app (browser DevTools for Pega, Appium Inspector for desktop).

Open `index.html` locally, or use the GitHub Pages link in the repo description.
