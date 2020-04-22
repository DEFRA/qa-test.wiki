A web product or Digital Service can behave differently based upon the environment in which they are used.  Although the move from Microsoft to use Chromium for their latest release of Edge, the test community still need to evidence that there are no functional or visual defects arising from the context that web systems operate in.

The GDS  [service standard includes compatibility testing](https://www.gov.uk/service-manual/technology/designing-for-different-browsers-and-devices) as part of the core principles

## BrowserStack
[Browserstack] (https://www.browserstack.com/) is the main stalwart in the Digital Engineer arsenal in DEFRA.  It provides access to real devices rather than rely on emulation.  The product has four main offerings.

BrowserTesting (Live) - The ability to run tests against different devices and browsers
BrowserTesting (Automate) - The ability to run automated testings through CI platforms such as Jenkins/ADO.
MobileAppTesting (Live) - The ability to run tests against different devices
MobileAppTesting (Automate) - The ability to run testing in an automated environment

[Browserstack offer guidance for integration](https://www.browserstack.com/guide) with other tools such as Selenium.

## WebDriver IO
[WebDriverIO] (https://webdriver.io/) is a mature Javascript Automation Framework.  The product is used across the DEFRA estate with [DEFRA WDIO Core code] (https://github.com/DEFRA/defra-wdio-core) available on GitHub. 