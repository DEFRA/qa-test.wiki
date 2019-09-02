This page covers the following:

* How we do test automation in Defra
* An overview of test automation in general

## Test automation in Defra

Our default is to create all new test suites using [Webdriver.io](https://webdriver.io/), which is based on Node.JS.

There are some exceptions to this:

* Where a service is developed in another language
* Where a test suite already exists in another language or framework, and it would be a disproportionate burden to port it

Contact the Quality Assurance leadership team if you feel you need to use an alternative framework.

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

## Automation overview

Test automation relies on sending commands to a web driver, to trigger actions in the browser via a tool such as Selenium.  The scope of this page currently covers browser automation,​ but other things can be automated using tools such as HP UFT.

The method we use the most is Cucumber as part of Behaviour Driven Development (BDD), where you collaborate with your team to write test scenarios, before the code is written to pass those scenarios.  The scenarios are written in plain English.  The automated tests you write from these can be run at regular intervals and save considerable time in the long run.

Automation is not a substitute for good manual exploratory testing.  However, once ​an exploratory test needs to be repeated, it's worth automating it to save time later.

## Getting started

You will need the following, as a minimum, to get started:

* An off-network Mac or PC with the ability to access your test environment - you will most likely need access to our Virtual Private Network. Speak to a colleague on a similar project to find out how to access this.
* A [[Github]]​ account, and access to https://github.com/defra .
* Basic familiarity with the Shell (Terminal) or Command Line Interface. [List of Mac Terminal commands​](https://gist.github.com/poopsplat/7195274)
* A script editor, such as [Atom](https://atom.io/), Sublime Text, or Visual Studio.

## Next steps

* Do some basic [[GitHub]] training and set up your machine to use it.
* On a Mac, install Homebrew to make installation of each component much easier.
* Install any dependencies. These depend on the framework you're using - check the Readme in a similar repository to the one you're working from.
* Clone an existing repository and try and get the tests to run, using the instructions in the Readme file.
* Adapt the repository's structure and create your own.
* Get a colleague to review your tests as you make changes. You do this by creating pull requests in GitHub.
* Set up [Browserstack](https://www.browserstack.com/), if carrying out cross-browser testing.
 
## Cucumber test structure

You don’t need to start from scratch.  There are plenty of repositories out there you can copy from and adapt - find the one most similar to your project.  They should all follow a similar structure:

### Features

Features are the top-level statements that drive your tests.  These are written in plain English,​​ in Gherkin format (Given/When/Then).

There are frameworks, such as [Cypress](https://www.cypress.io/) and [Protractor](https://www.protractortest.org/), which can work without Cucumber and Gherkin, and don't need feature files. We have not yet adopted these in Defra.

**Given** reflects the start state of the test, **When** reflects the thing the user does, and **Then** shows the end state.

Best practice is to only have one Given, When and Then per scenario, so you’re only testing one thing at a time.  If you can’t explain each step in a single line, then pad out the Givens and Thens with some Ands.

Each Given/When/Then line finds the exact text within the Step Definitions, and runs that code.

For example, “Given I sign into my account” will look for the text “I sign into my account” in the step definitions.  You need to make sure that there is only one instance of this text, otherwise the tests will generate an error when run.

### Step definitions

The step definition carries out the actions for each feature step.

For example, in the case of “Given I sign into my account”, the step definition might contain code to:
* Open the "Sign in to your account" page.
* Log in, using a “submit” function you’ve defined in your page objects, with the data “user@example.com” and “P@ssword”.
* Check that after you’ve submitted this information, you’re on the right screen.
* This final part where you include assertions (as part of the Then step) - for example, expecting that a header contains certain text:
  `expect(@my_app.welcome_page.heading).to have_text("Welcome, user@example.com")`

The text in each step definition must exactly match the step in the feature.  The main exception to this is if you are using regular expressions or variables in your features, for example, “Given I sign into my account as ‘user_1’ ”.  Copy the syntax from similar tests on other projects.

Steps can also contain code to wait for items to appear, count the number of elements of a particular type, read data from the config file, or check that something exists.

### Page objects

Page objects are specific items on each page that you need to refer back to, to make the tests more easily maintainable. Page object files normally contain the following:

* Objects: These are anything that can be viewed or interacted with on screen, for example, headings, links, buttons and form fields.  Example:
element(:search_button, "#searchButton")​
* Functions: These perform simple tasks such as submitting information.  In Ruby, the syntax of a submit function may translate as: “If you’ve specified a username and password in your step definition, then enter the username into the username field, the password into the password field, and click the submit button”.​

Example function to submit and email and password: 
```ruby
  def submit(args = {})
    email.set(args[:email]) if args.key?(:email)
    password.set(args[:password]) if args.key?(:password)
    submit_button.click
  end
```

You'll need to identify each object uniquely as “the only element, or elements, on screen, which contain given CSS (Cascading Style Sheet) code”.  The easiest way to identify these objects is by using the Chrome extension Selector Gadget.  For example, you could define an element called "heading" as the only element on screen containing the CSS “.heading-large”.
 
Rather than putting lots of code into step definitions, it’s good practice to put repeatable functions into the page objects, or independent helper functions instead, so that you don’t have to keep repeating the code.
 
[More information on page objects](https://martinfowler.com/bliki/PageObject.html)
 
### Config files

The config file (named something like .config.yml) contains automation config, environment URLs, usernames and passwords, and test data.  As such data should not be made public on Github, make sure that this file is included in your .gitignore list.

Instead, you store this file locally.  If you're running someone else's tests, check with the repository owner that you have the most up to date config file, and share it securely.

Alternatively, you can keep config files public and pass through passwords as environment variables instead.

## Browserstack

Once you've got your tests running in a single browser, you can connect your test suite to Browserstack to run in multiple browsers.  You'll see whether each test passes or fails, and you'll be able to watch a video of each test to help diagnose issues.

How you do this depends on your framework.  For example:

* ​In Ruby, you add a "Rakefile" which ​you can instruct to run tests using separate config files in each browser, sequentially.
* In Node.JS, you set a single Browserstack config file containing the configuration for all browsers.  It can run these tests in parallel.
* Be prepared for your test suite behaving differently in each browser.  Initially, you're likely to face more issues with the test suite (false positives), than real defects with the service.  However, by updating your tests, you'll create more resilient code that works on multiple browsers.

## Test repositories

* [Customer](https://github.com/DEFRA/defra-customer-test) (Node.JS)
* [Data returns](https://github.com/DEFRA/data-returns-acceptance-tests) (Node.JS)
* [Flood map for planning](https://github.com/DEFRA/fmp-tests) (Node.JS)
* [Flood risk activity exemptions](https://github.com/DEFRA/flood-risk-acceptance-tests)​ (Ruby)
* [Long term flood risk](https://github.com/DEFRA/ltfri-tests)
* [Rod catch returns](https://github.com/DEFRA/rod-catch-returns-frontend-tests) (Node.JS)
* [Project application and funding service](https://github.com/DEFRA/pafs-acceptance-tests) (Ruby)
* [Waste carriers](https://github.com/DEFRA/waste-carriers-acceptance-tests)​ (Ruby)
* [Waste exemptions](https://github.com/DEFRA/waste-exemptions-acceptance-tests)​ (Ruby)
* [Waste permits acceptance](https://github.com/DEFRA/waste-permits-acceptance-tests) (Node.JS)
* [Waste permits integration](https://github.com/DEFRA/waste-permits-integration-tests) (Node.JS)
* [Water abstraction](https://github.com/DEFRA/water-abstraction-acceptance-tests)​ (Ruby)​

The Ruby-based tests use an in-house framework called [Quke](https://github.com/DEFRA/quke), which helps to manage dependencies so that testers can focus on the tests themselves.