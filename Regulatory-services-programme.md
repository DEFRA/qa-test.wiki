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

Across the programme, we use Jira to manage our work. The evidence that a story or bug has undergone QA is that the story is agreed by the team's product manager and marked as Done.

## Test planning

Use the sample [[Agile test plan]] as a checklist for what to include when planning testing for beta.

We use Jira to track our work and bugs. We use different methods including Scrum and Kanban based on what works best for each team.

## Automated testing

Across the programme, we use a mixture of Node.JS and Ruby-on-Rails based frameworks with Cucumber.

By default, we follow the Defra [[Automation]] strategy, with the following exceptions:

* The Ruby team uses [Quke](https://github.com/DEFRA/quke) for its services, which is a Ruby-on-Rails based framework based on Capybara.
* The Water Abstraction team also uses Quke even though the service is developed in Node.JS. This was built based on the knowledge and experience of the Bristol QA team at the time. 