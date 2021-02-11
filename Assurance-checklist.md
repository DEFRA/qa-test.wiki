(Work in progress)

The Quality Assurance & Test team uses an assurance checklist to help us work consistently across digital services and follow our [quality assurance and test standards](https://github.com/DEFRA/software-development-standards).

If asked to complete a checklist, the tester should self-certify by giving a Red/Amber/Green status to each item in the checklist, with comments and links as needed.

## Agile documentation

1. Services must have a clearly defined project level test strategy (a high level overview not related to other projects or single stories)
1. Project level test strategy accessible by all members of core project team
1. Services must have review their project level test strategy every 6 months or commencing work on new major functionality
1. Services must complete a Test Completion Report before entering BETA Public
1. Service must complete a Test Completion Report when a major change is undertaken
1. Defect management and triage process must be in place and visible and should be determined by the project team
1. Test team and project team must have a clear line of sight to quality assurance risks
1. Project risk register visible to test team
1. Documentation states in scope & out of scope test activities
1. Documentation includes dependencies e.g. data, environment, change freeze
1. Documentation evidences test levels and responsibility for each level
1. Documentation defines activities and responsibility for each activity?
1. Documentation evidences NFRs
1. Define accessibility criteria and justification if there any exceptions from GDS guidance or legislation
1. Test plans and outcomes are visible to all team members
1. User stories and related documents (e.g. for UI) should be stored centrally and accessible from a story management tool (e.g. Jira, Azure devops).
1. There is a documented audit trail of regression testing on live releases (pipeline or document)
1. Test handover documents exist for each service including as a minimum readme.md for each repository that covers: installation, pre-requisites and running of tests

The tester attends and contributes to sprint ceremonies where appropriate 
Dev to test ratio is 2:1
Tests show traceability back to user stories /  requirements and acceptance criteria (a suitable example would be tagging test names with story numbers)
Testers review acceptance criteria on any story before it is developed
The team has default acceptance criteria for each new story - e.g. accessible, consistent with GOV.UK, works across targetted browsers (GDS guidance or internal), no visible performance issues. Document this in test approach or ways of working
Project level test strategy evidences work flow (i.e. clear story board management rules, definition of ready for dev, ready for test, definition of done)
Project team has agreed and documented story review process
Operational acceptance testing has been considered on a risk based basis
Security testing has been considered and it is clear who is taking responsibility fo rthat process
Accessibility testing should be carried out throughout a project and all service must be able to provide auditable proof of accessibility testing for major releases
Smoke tests in place
Testing should evidence coverage of happy and sad paths
80% of tests coverage should be automated
Suitable environments for test scripting and execution with appropriate access are in place
Testers should consider suitability of coverage by test levels (i.e. the test pyramid)
Functional tests executable from pipeline
Functional tests results visible in pipeline
any API tests executable from pipeline
any API test results visible in pipeline
any integration tests executable from pipeline
Performance tests executable from pipeline (desirable) but the whole process (collating results etc. can be labour intensive)
Test code should readable and maintainable
Test repository should be peer reviewed
All tests must be published in version control repositories
manual testing should be considered where automation testing is not feasible
manual test cases should be documented alongside the user story - consider using a test management tool where appropriate
test cases should clearly be marked as executed prior to release
projects using Azure Dev ops for story management should use Azure test case management
Performance testing should be risk based (risks identified by discussion with developers and architects)
Performance NFR's should be in place
Non functional testing strategy based upon NFRs, use cases and environmental factors
load, stress, soak test to be considered and implemented where applicable (risk level, terms of service, environments)
A performance risk review should be considered where load testing is desirable but not possible due to commercial, environmental or terms of service
Consider page weight tests to ensure services work well over radio networks
Performance testing must be done in a like for like environment
Performance testing should consider proving expected scaling results
Performance testing should be managed with operations and development and monitor the impact of other infrastructure components (memory, hard drive, error logs)