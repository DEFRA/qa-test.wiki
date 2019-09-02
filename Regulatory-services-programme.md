Our programme covers several Environment Agency services regulating fishing, flooding, waste and water. Our Quality Assurance teams are based in Bristol.

## Services

|Service|QA contact|Test repositories|General information|
|---|---|---|---|
|Flood risk activity exemptions|Andrew Hick|[FRAE tests (Ruby)](https://github.com/DEFRA/flood-risk-acceptance-tests)|[FRAE info](https://github.com/DEFRA/ruby-services-team/tree/master/services/frae)|
|Rod catch returns|Howard Davis|[RCR frontend tests (Node.JS)](https://github.com/DEFRA/rod-catch-returns-frontend-tests)||
|Waste carriers|Andrew Hick|[WCR tests (Ruby)](https://github.com/DEFRA/waste-carriers-acceptance-tests)|[Waste carriers info](https://github.com/DEFRA/ruby-services-team/tree/master/services/wcr)|
|Waste exemptions|Andrew Hick|[WEX tests (Ruby)](https://github.com/DEFRA/waste-exemptions-acceptance-tests)|[Waste exemptions info](https://github.com/DEFRA/ruby-services-team/tree/master/services/wex)|
|Waste permits|Amruta Bendre|[WP acceptance tests (Node.JS)](https://github.com/DEFRA/waste-permits-acceptance-tests), [WP integration tests (Node.JS)](https://github.com/DEFRA/waste-permits-integration-tests)||
|Water abstraction|Chandra Goud|[WAB tests (Ruby)](https://github.com/DEFRA/water-abstraction-acceptance-tests)||

## Test principles

We build and test digital services according to the [GOV.UK service manual](https://www.gov.uk/service-manual). This means that we put our [users first](https://www.gov.uk/service-manual/service-standard/point-1-understand-user-needs) in everything we do, work in [agile](https://www.gov.uk/service-manual/service-standard/point-7-use-agile-ways-of-working), [multidisciplinary](https://www.gov.uk/service-manual/service-standard/point-7-use-agile-ways-of-working) teams and [work in the open](https://www.gov.uk/service-manual/service-standard/point-12-make-new-source-code-open).

## Test planning

Use the sample [[Agile test plan]] as a checklist for what to include when planning testing for beta.

## Automated testing

### Frameworks

If you are creating a new test suite:

* Use the language that the code is being developed in, so that developers can support testing.
* For Ruby on Rails tests, use [Quke](https://github.com/DEFRA/quke), which is an in-house framework based on Capybara.
* For Node.JS, use [Webdriver.io](https://webdriver.io/) for Node.JS tests.
* Keep step definitions and page objects separate, to increase maintainability.
* Never save passwords or user data to the test suite.

Other recommendations:

* Use Cucumber and Gherkin syntax. However, if it's possible to write the tests in a maintainable and intuitive way without it, this is not mandatory.
* Use feature files to call the step definitions.

### Maintainable tests

Whenever you write tests, make it as easy as possible to hand them over to a colleague in future:

* Use a README file to explain how to install the test pack any dependencies.
* Selectively use comments to make your tests easy to understand out of context.
* Make sure any other details on how to test are documented, so you can hand them over. For example, how to refresh data on the test environment, update environment variables or simulate emails.
* Use a linting tool (such as Rubocop) regularly to check code syntax.
* Ensure that the `master` branch is always shippable: all tests and linting pass.
* Get all complex changes reviewed under a pull request.
* Remove redundant code, comments and debugging statements.