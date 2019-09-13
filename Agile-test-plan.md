This is a sample test plan checklist to use on agile projects. The precise format isn't important. What is important is that you consider all angles needed to help your service meet the [service standard](https://www.gov.uk/service-manual/service-standard), and agree it with your team.

## Acceptance criteria (test scenarios)

Define positive and negative acceptance criteria up front, **before** a story is developed.

The Ruby team uses the following default acceptance criteria for new stories:
* Content matches wireframe
* Design matches prototype
* Styles match GOV.UK
* Accessible - meets Web Content Accessibility Guidelines v2.1 levels A and AA
* Works across all supported browsers including IE11 and mobile
* Server-side error validation exists for all fields
* No obvious performance issues (most transactions under 1 second, avoid transactions over 10 seconds)
* No existing functionality has regressed

For each story, it is important to have as many negative scenarios as positive ones. For example, "an admin user can export data" implies that "a standard user cannot export data".

## Accessibility

All web functionality, whether public-facing or not, must be accessible. We have an [[Accessibility]] guide and [[Accessibility checklist]], based on [GOV.UK accessibility guidance](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction).

## Browser and device testing

Test your service on the [GOV.UK set of required browsers](https://www.gov.uk/service-manual/technology/designing-for-different-browsers-and-devices).

We use a mixture of Browserstack and physical devices to do our testing.

Speak to a colleague in the QA team if interested in automated cross-browser testing, as we have a very limited number of licences.

## Bug (defect) management

By default, we use Jira to manage bugs as follows:
* If a bug is as a direct result of a story that's currently in development, then we attach the details to that story.
* If a bug is a regression issue then we raise a separate bug in Jira.

## Code quality testing

All development and test code must undergo regular linting to check that it meets minimum standards.

## Continuous integration (pipeline)

By default we use Jenkins for continuous integration and to manage deployments.

Where possible, automated tests should be built into the team's continuous integration process, so that only working code can be deployed. These can be done for functional testing as well as performance and accessibility.

## Exploratory testing

All stories should undergo a level of manual, exploratory testing based on the perceived level of risk that needs mitigating. This relies on the experience of the tester. If unsure how best to approach this, the speak to a QA colleague to help put together an exploratory test charter.

## High availability testing

With WebOps, test and monitor how the service recovers from servers being deactivated.

## Penetration (security) testing

Carry out a security check that your service is not susceptible to malicious attacks.

## Performance testing

By default, we use JMeter for our performance testing. Any performance test should test for:

* Load - can the service deal with 120% of the likely maximum load?
* Soak - can the service deal with high load for a prolonged period without memory leakage?
* Stress - what is the service's breaking point, and how does it recover?

## Risk management

Share any risks that originate from QA activity with your product manager and ensure that you have sight of the team risk register.

## Unit and API testing

Maintain visibility of the unit and API test approach, and test coverage.

## Usability

Ensure you have sight of the team's user research - the recommendation is to be involved for [2 hours every 6 weeks](https://www.gov.uk/service-manual/user-research/how-user-research-improves-service-design).

[Test your service with users with disabilities](https://www.gov.uk/service-manual/user-research/running-research-sessions-with-people-with-disabilities).