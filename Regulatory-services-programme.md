## Services

|Service|QA contact|Test repositories|General information|
|---|---|---|---|
|Flood risk activity exemptions|Andrew Hick|[FRAE tests (Ruby)](https://github.com/DEFRA/flood-risk-acceptance-tests)|[FRAE info](https://github.com/DEFRA/ruby-services-team/tree/master/services/frae)|
|Rod catch returns|Howard Davis|[RCR frontend tests (Node.JS)](https://github.com/DEFRA/rod-catch-returns-frontend-tests)||
|Waste carriers|Andrew Hick|[WCR tests (Ruby)](https://github.com/DEFRA/waste-carriers-acceptance-tests)|[Waste carriers info](https://github.com/DEFRA/ruby-services-team/tree/master/services/wcr)|
|Waste exemptions|Andrew Hick|[WEX tests (Ruby)](https://github.com/DEFRA/waste-exemptions-acceptance-tests)|[Waste exemptions info](https://github.com/DEFRA/ruby-services-team/tree/master/services/wex)|
|Waste permits|Amruta Bendre|[WP acceptance tests (Node.JS)](https://github.com/DEFRA/waste-permits-acceptance-tests), [WP integration tests (Node.JS)](https://github.com/DEFRA/waste-permits-integration-tests)||
|Water abstraction|Chandra Goud|[WAB tests (Ruby)](https://github.com/DEFRA/water-abstraction-acceptance-tests)||

The Ruby-based tests use an in-house framework called [Quke](https://github.com/DEFRA/quke), which helps to manage dependencies so that testers can focus on the tests themselves.

## How we test

* Cucumber and Selenium
* Ruby or NodeJS
* Feature, page object, step definitions
* Reuse where possible