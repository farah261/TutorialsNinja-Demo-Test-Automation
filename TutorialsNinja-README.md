# TutorialsNinja – Test Automation Project

Solo test automation project for **TutorialsNinja Demo**, a demo e-commerce store (https://tutorialsninja.com/demo/). Completed as part of the QA training program at AXSOS Academy.

The goal was to automate two main user workflows with Selenium WebDriver, using the Page Object Model, and to cover both positive and negative scenarios.

## 🎯 Objectives

- Automate two end-to-end workflows of the store: **Shopping** and **Register**
- Cover valid data and invalid data (empty fields, wrong passwords, large and negative quantities, no search results)
- Keep the code organized with the Page Object Model and TestNG data providers

## 🧪 Workflows Tested

### Workflow 1 – Shopping (`ShoppingTests`)

| # | Scenario |
| --- | --- |
| 1 | Login with valid data |
| 2 | Search for a product and sort the results (Price High > Low) |
| 3 | Add the product to the cart and check it in the cart page |
| 4 | Checkout with an out-of-stock product shows a warning |
| 5 | Update the quantity to a very large number shows a warning |
| 6 | Update the quantity to `0` or a negative number removes the product (data provider: 2 values) |
| 7 | Search with a keyword that has no match shows the "no product" message |
| 8 | Login with invalid data shows an error (data provider: wrong password, unregistered email, empty fields) |

### Workflow 2 – Register (`RegisterTests`)

| # | Scenario |
| --- | --- |
| 1 | Register a new account with valid data |
| 2 | Logout after registering |
| 3 | Login with the new account |
| 4 | Register with an email that already exists shows an error |
| 5 | Register with invalid data shows the right message (data provider: empty first name, privacy policy not accepted, password confirmation mismatch, password too short) |

In total: 13 test methods, which run as 19 test executions because of the data providers. The test cases cover positive, negative and boundary scenarios.

## 🛠️ Tools

- Java 17
- Selenium WebDriver 4.25.0
- TestNG 7.10.2
- Maven
- Page Object Model (POM)
- Explicit waits (`WebDriverWait` with `ExpectedConditions`)
- Eclipse (IDE)
- Git and GitHub
- Google Chrome

## 🧱 Framework Design

- **Page classes** (`BasePage`, `RegisterPage`, `ShoppingPage`): all locators and page actions are inside the page classes; the tests only call methods and assert
- **`BasePage`** holds the driver, the explicit wait, and shared helper methods (`click`, `type`, `getText`, `logout`)
- **`BaseTest`** opens Chrome once per test class and closes it after the class
- **Test dependencies:** steps that need a previous step use TestNG `dependsOnMethods` (for example, the cart tests depend on the login test)
- **Data providers** run the same test with different data (invalid quantities, invalid login, invalid registration)
- **Unique test data:** every run creates a new email address from the current date and time, so registration tests can run again and again
- **Constants** keep titles and expected messages in one place at the top of each test class
- **`testng.xml`** defines the suite with two tests, one for each workflow

## 📊 Results at a Glance

| Metric | Value |
| --- | --- |
| Workflows automated | 2 |
| Test methods | 13 |
| Test runs (from `testng.xml`) | 19 |
| Passed | 19 of 19 |
| Bugs found on the website | 4 |

| Workflow | Test runs | Passed |
| --- | --- | --- |
| Workflow 1 – Shopping | 11 | 11 |
| Workflow 2 – Register | 8 | 8 |

## 🐞 Key Findings

| Bug | Summary | Severity | Priority |
| --- | --- | --- | --- |
| BUG-01 | Password longer than 20 characters is accepted | Medium | Medium |
| BUG-02 | Negative quantity removes the product with no error message | Medium | Medium |
| BUG-03 | Very large quantity is accepted with no upper limit | Low | Low |
| BUG-04 | Out-of-stock product can be added to the cart | Medium | High |

All four are boundary or validation problems found while running the negative tests.

## 🧩 Challenges and Solutions

| Problem | Cause | Solution |
| --- | --- | --- |
| Checkout timed out | The product is out of stock, so checkout is blocked | Turned it into a negative test that checks the site blocks checkout and shows the warning |
| Flaky test after a page reload | Stale element: the test read from the old page before the new one loaded | `wait.ignoring(WebDriverException.class)` in `BasePage`, which retries every 500 ms |
| 21-character password accepted | A website bug, not a code problem | Logged as BUG-01 and kept out of the automated suite |

## ▶️ How to Run

Prerequisites: Java 17, Maven, Google Chrome.

```bash
git clone https://github.com/farah261/TutorialsNinja-Demo-Test-Automation.git
```

Open the project in Eclipse (or IntelliJ), then right-click `testng.xml` and choose **Run As → TestNG Suite**.

> **Note:** The tests run against a public demo site, so they depend on its availability and on its current data and stock.

## 📂 Project Structure

```
src
└── test/java/com/tutorialsninja
    ├── pages
    │   ├── BasePage.java
    │   ├── RegisterPage.java
    │   └── ShoppingPage.java
    └── tests
        ├── BaseTest.java
        ├── RegisterTests.java
        └── ShoppingTests.java
testng.xml
pom.xml
```
