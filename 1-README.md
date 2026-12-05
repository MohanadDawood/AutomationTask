# AutomationTask

Selenium + TestNG UI automation suite for an e-commerce checkout flow, written in Java with the Page Object Model.

## What this demonstrates

- **Page Object Model.** Page classes in `src/main/java/Dawood/Pageobjects` cover the landing page, product catalogue, cart, checkout, order confirmation and orders. Shared element lookups and waits live in `AbstractComponents/AbstractComponent`.
- **TestNG suites and groups.** Three suite files in `TestSuites` run the same test classes with different group filters (`Purchase`, `ErrorHandling`), with `parallel="tests"` and `thread-count="5"`.
- **Data-driven tests.** `SubmitOrderTest` runs from a `DataProvider` that returns `HashMap` rows, and `DataReader` loads the same JSON test data into a `List<HashMap<String,String>>` with Jackson.
- **Retry for flaky tests.** `TestComponents/Retry` implements `IRetryAnalyzer` with a single retry.
- **Reporting and screenshots.** ExtentReports is configured in `Resources/ExtentReporterNG` and driven by `TestComponents/Listeners`, which logs each test, records failures and captures a screenshot when a test fails.
- **Driver setup.** WebDriverManager resolves the Chrome driver; the browser comes from `Resources/GlobalData.properties` and can be overridden from the command line.

## Project structure

```
pom.xml
TestSuites/              testng.xml, Purchase.xml, ErrorValidationTests.xml
src/main/java/Dawood/
  AbstractComponents/    shared element lookups and waits
  Pageobjects/           page classes for the checkout flow
  Resources/             ExtentReporterNG, GlobalData.properties
src/test/java/Dawood/
  TestComponents/        BaseTest, Listeners, Retry
  Tests/                 SubmitOrderTest, ErrorValidationsTest
  data/                  DataReader and the JSON test data
```

## Requirements

- JDK 11+
- Maven
- Chrome

The Firefox and Edge branches in `BaseTest` exist but expect a local driver path, so Chrome is the supported path today.

## Run locally

```
mvn test
```

Run one suite:

```
mvn test -DsuiteXmlFile=TestSuites/Purchase.xml
```

Override the browser:

```
mvn test -Dbrowser=chrome
```

The Extent report is written to `reports/index.html` in the project root.

## What is planned next

- A GitHub Actions workflow that runs the suite headless on every push, so the tests are checked without a local machine.
- Publishing the Extent report as a build artifact.
- Replacing the hardcoded local driver paths for Firefox and Edge.
- Adding an API layer to the same suite, so UI and API coverage live together.
