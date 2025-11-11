# Selenium E2E Testing Guide

This directory contains end-to-end (E2E) tests using Selenium WebDriver.

## Directory Structure

```
e2e/
├── config/           # Configuration files
├── helpers/          # Utility functions and helpers
├── pages/            # Page Object Models
├── tests/            # Test files
└── drivers/          # Browser drivers (if using manual setup)
```

## Setup

### 1. Install Dependencies

```bash
npm install --save-dev selenium-webdriver
```

### 2. Install WebDriver Manager (Recommended)

```bash
npm install --save-dev webdriver-manager
webdriver-manager update
```

### 3. Or Manual Driver Setup

- Download ChromeDriver: https://chromedriver.chromium.org/
- Download GeckoDriver: https://github.com/mozilla/geckodriver/releases
- Place in `e2e/drivers/` or add to system PATH

## Running Tests

### Run All Tests

```bash
npm run e2e
```

### Run Specific Test File

```bash
npx jest e2e/tests/auth.test.js
```

### Run with Specific Browser

```bash
npm run e2e:chrome
```

### Run on Multiple Browsers

```bash
npm run e2e:all
```

## Test Files

### `auth.test.js`

Tests for user authentication:

- Login with valid/invalid credentials
- Registration flow
- Password reset
- Logout

### `recipes.test.js`

Tests for recipe interactions:

- Recipe browsing
- Recipe details
- Bookmarking recipes
- Rating recipes
- Recipe filtering and search

### `profile.test.js`

Tests for user profile:

- Profile display
- Profile editing
- User preferences
- Bookmarked recipes
- My recipes section

## Page Object Models

### `LoginPage`

Methods:

- `navigateTo()` - Go to login page
- `login(email, password)` - Perform login
- `getErrorMessage()` - Get error text
- `clickForgotPassword()` - Click forgot password link
- `clickRegister()` - Click register link

### `DashboardPage`

Methods:

- `navigateTo()` - Go to dashboard
- `isDashboardDisplayed()` - Check if dashboard visible
- `getRecipeCount()` - Get number of recipes
- `clickRecipe(index)` - Click recipe by index
- `clickLogout()` - Logout user

### `RecipePage`

Methods:

- `navigateTo(recipeId)` - Go to recipe detail
- `getRecipeTitle()` - Get recipe title
- `getRecipeDescription()` - Get description
- `clickBookmark()` - Toggle bookmark
- `isBookmarked()` - Check if bookmarked
- `rateRecipe(stars)` - Rate recipe (1-5)

### `ProfilePage`

Methods:

- `navigateTo()` - Go to profile page
- `getUserName()` - Get user's name
- `getUserEmail()` - Get user's email
- `clickEditProfile()` - Enter edit mode
- `updateName(newName)` - Update user name
- `updateBio(newBio)` - Update user bio
- `clickSave()` - Save changes
- `clickCancel()` - Cancel editing

## Helpers

### `waits.js`

Utility functions for waiting:

- `waitForElement()` - Wait for element to be present
- `waitForElementVisible()` - Wait for element to be visible
- `waitForElementClickable()` - Wait for element to be clickable
- `waitForUrlChange()` - Wait for URL to change
- `waitForPageTitle()` - Wait for page title
- `sleep()` - Sleep for milliseconds (use sparingly)

## Best Practices

✅ **DO:**

- Use Page Object Model pattern
- Use explicit waits instead of sleep
- Add `data-testid` attributes to your components
- Test complete user workflows
- Give tests descriptive names
- Clean up after tests (quit driver)

❌ **DON'T:**

- Use hardcoded waits (setTimeout)
- Test implementation details
- Make tests depend on each other
- Test too many things in one test
- Forget to handle async/await

## Example Test Structure

```javascript
describe("Feature Group", () => {
  let driver;
  let page;

  beforeAll(async () => {
    driver = await new Builder().forBrowser("chrome").build();
    page = new MyPage(driver);
  });

  afterAll(async () => {
    await driver.quit();
  });

  test("should do something", async () => {
    await page.navigateTo();
    await page.doAction();
    const result = await page.getResult();
    expect(result).toBe(expectedValue);
  });
});
```

## Locator Strategies

Use in `By` object:

```javascript
By.id("element-id");
By.name("element-name");
By.className("class-name");
By.css("css.selector");
By.xpath("//xpath/expression");
By.linkText("Link Text");
By.partialLinkText("Partial");
```

## Configuration

See `config/test.config.cjs` for settings:

- Base URL
- Browser options
- Timeouts
- Test data
- Reporter settings

## Troubleshooting

| Issue                   | Solution                                |
| ----------------------- | --------------------------------------- |
| `Element not found`     | Check locator, use DevTools to inspect  |
| `Timeout`               | Increase timeout, verify element exists |
| `StaleElementReference` | Re-find element, use explicit waits     |
| `SessionNotCreated`     | Update WebDriver, check browser version |
| `Port already in use`   | Kill existing process or change port    |

## CI/CD Integration

To run tests in CI/CD pipeline:

```yaml
# GitHub Actions example
- name: Run E2E Tests
  run: npm run e2e
  env:
    BASE_URL: ${{ secrets.BASE_URL }}
```

## Resources

- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [Selenium JS API](https://www.selenium.dev/selenium/docs/api/javascript/)
- [Page Object Model](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [Best Practices](https://www.selenium.dev/documentation/test_practices/)
