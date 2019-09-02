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

## Test plan

Testing for the beta phase of a service should include the following as a minimum:

### Unit and API testing

Maintain visibility of the unit and API test approach, and test coverage.

### Exploratory testing and acceptance criteria

All stories should undergo a level of manual, exploratory testing based on the perceived level of risk that needs mitigating.

Define positive and negative acceptance criteria up front, **before** a story is developed.

The Ruby team uses the following default acceptance criteria for new stories:
* Content matches wireframe
* Design matches prototype
* Styles match GOV.UK
* Accessible - meets Web Content Accessibility Guidelines v2.1 levels A and AA
* Works across all supported browsers including IE11 and mobile
* Server-side error validation exists for all fields
* No obvious performance issues (most transactions under 1 second, avoid transactions over 10 seconds)
* No existing functionality is regressed

### Accessibility

All web functionality, whether public-facing or not, must be accessible. Our [[Accessibility]] guide and [[Accessibility checklist]] will help with this - these are based on [GOV.UK accessibility guidance](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction).

### Browser and device testing

Test your service on the [GOV.UK set of required browsers](https://www.gov.uk/service-manual/technology/designing-for-different-browsers-and-devices).

We use a mixture of Browserstack and physical devices to do our testing.

### Performance testing

By default, we use JMeter for our performance testing. Any performance test should test for:

* Load - can the service deal with 120% of the likely maximum load?
* Soak - can the service deal with high load for a prolonged period without memory leakage?
* Stress - what is the service's breaking point, and how does it recover?

### Penetration testing

Carry out a security check that your service is not susceptible to malicious attacks.

### Code quality testing

All development and test code should undergo regular linting to check that it meets minimum standards.

### Continuous integration

Where possible, build in automated tests into the deployment tool.

### Usability

Ensure you have sight of the team's user research - the recommendation is to be involved for [2 hours every 6 weeks](https://www.gov.uk/service-manual/user-research/how-user-research-improves-service-design).

Ensure that users with access needs have had the opportunity to test your service and feed back.

### High availability testing

With WebOps, test and monitor how the service recovers from servers being deactivated.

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