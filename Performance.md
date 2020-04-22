This page covers setting up and running performance testing using JMeter.

Work in progress.

JMeter is open-source software and works by simulating high volumes of http requests (usually GET and POST requests) to a web server, and provides a way to view the outputs.

It allows you to record test steps, edit each request, and then execute the test using a given number of threads (users).

[JMeter site](https://jmeter.apache.org/)

## What you'll need

* An off-network machine. This guide assumes you're using a Mac, but most of the guidance is the same for a PC.
* To record and debug tests, you can install JMeter on your own machine.
* To execute tests, you'll need to run them from a dedicated performance test server. Speak to another member of the QA team to discuss how this was set up.
* Install a recent version of Firefox onto your machine, to help with recording tests.
* Access to the command prompt or terminal on your machine.
* A livelike preproduction environment, with stubs for any external services - for example Ordnance Survey address lookups.

## Install JMeter

* Ensure that the version of JMeter on the server you'll be executing from, and the version you're writing the tests on, will be compatible.
* We recommend using [Homebrew](https://brew.sh/) to make it easier to install things onto a Mac. The rest of this section assumes you're using this route.

In Terminal, type:

```zsh
brew install jmeter
```

JMeter will be installed in the following hidden folder. The shortcut to view hidden files in Finder is `Cmd Shift .` :

```zsh
Macintosh HD/usr/local/Cellar/jmeter
```

It is also worth installing plugins to give you more options to run JMeter tests and view reports. Follow the instructions on [JMeter Plugins](https://jmeter-plugins.org/install/Install/) to do this.

To run JMeter, simply type `jmeter` from any folder in Terminal.

## Create a standard test plan

Your test plan will need to include several standard elements which need to be set up for any new test.

You will need to use the JMeter GUI (graphical user interface) to record and debug scripts, but not to execute full performance tests. This is because the GUI uses a lot of memory itself and usually becomes unresponsive when a large number of tests have been run and are stored in memory.

Remember to save the whole test plan regularly in case JMeter crashes. This will be a file with extension .jmx.

|Action|Details|
|-----|-----|
|Add a thread group|`Right click Test Plan > Add > Threads > Thread Group`<br><br>This tells JMeter how many users send how many requests over time.  For example, 5 users starting 1 second apart, running twice.|
|Add HTTP Request Defaults|`Right click Thread Group > Add > Config Element > HTTP Request Defaults`<br><br>This defines the default properties for each request so that they don't have to be repeated in each test step. Under the HTTP Request, enter the root URL for your test environment.|
|Add a cookie handler|`Right click Thread Group > Add > Config Element > HTTP Cookie Handler`<br><br>Required so that the tests can support cookies. This should work out of the box with no changes.|
|Add a transaction controller|`Thread Group > Add > Logic Controller > Transaction Controller, clicking generate parent sample`<br><br>This is the "folder" where your recorded tests will be stored.|
|Configure JMeter to record tests|`Right click Test Plan> Add > Non test elements > HTTP(S) Script Recorder.`<br><br>Choose a port number which you're not already using on a local test environment. 8000 is often good.<br>Set the Target Controller as the transaction controller created above.|
|Add a results tree|`Right click Thread Group > Add > Listener > View Results Tree`<br><br>This shows your test outputs (pass/fail) and captures the HTTP request and response for each step, including an HTML view. You'll use this later if you need to share data between steps.|

At this stage, your test plan should hopefully look something like this:

![JMeter test plan tree](https://github.com/DEFRA/qa-test/blob/master/images/jmeter-test-plan.png)

## Configure Firefox to record tests

### Set the proxy

To record tests, you'll need to configure a proxy in Firefox through which requests and responses can be read by JMeter.

On Firefox, go to preferences > general > network settings and set:

* HTTP proxy 127.0.0.1
* Port 8000 (or whichever one you chose for the HTTP Test Script Recorder), including for HTTPS.

There is a tool called FoxyProxy which allows for quick proxy switching, but I haven't been able to get this working.

### Trust the JMeter certificate

For Firefox to allow you to record tests, you need to trust the certificate issued by JMeter. In the JMeter recorder, click Start and you'll see a window giving details of the certificate. This will be stored in JMeter's install directory, under `/bin`.

You'll need Firefox to trust the Apache certificate authority. [Certificate instructions](https://jmeter.apache.org/usermanual/component_reference.html#install_cert)

## Set up your test environment

You will want to run performance tests in an environment which is as close to live as possible. In most of our services this is the preproduction environment.

However, it is important that you do not send large numbers of calls to any external services, as this will break the licence agreement we have with them. For example, if your service includes an address lookup, it is most likely calling Ordnance Survey. This is usually fine in functional testing with small volumes, but not for performance testing.

Speak to your developers to work out how to mock responses for any external services.

## Record a test

Once you're satisfied that Firefox can record tests, go to the Test Script Recorder and click Start.

Carry out the main steps you plan to run in Firefox and click Stop when finished.

## Delete the items you don't want

At each step, JMeter will generate more files than you actually need to run the tests.

You should be able to delete the following:

* Google Analytics and Google Tag Manager requests. Check the server name under the requests and delete them.
* Anything generated by the browser. For example, Firefox may send telemetry data for its own analytics.
* GET requests. Each recorded page may include both a GET and POST request, but you will only need the POST requests to rerun the tests.
* Redirects. Some services include automatic redirects as part of a journey. For example, there might be a session token included in the URL, and accessing the /start link redirects to /(token)/start. You should make the POST request from the original URL in JMeter and ignore the redirect URL.

If you accidentally delete something you needed, you can always re-record that step and drag it to the right place.

## Make the tests repeatable

(Add more detail)

## Add assertions

While the intent of a performance test is not to test functionality, it is useful to add a SMALL number of assertions into a performance test to ensure that it is on the right track. For example, this might be a check that you can see the text "Registration complete" at the end of a journey.

(Add more detail)



## Run a test from the command line

Once you're happy that the test will run using a small number of users, the next step is to trigger the test from the Command Line Interface (CLI mode). [Explanation of terms used in CLI mode](https://jmeter.apache.org/usermanual/get-started.html#non-gui)

In Terminal, navigate to (Jmeter version)/bin and enter the following. This assumes that the tests are stored in a folder called Tests which is two folders up from the JMeter folder, but your configuration may be different.

```zsh
jmeter -n -t "../../Tests/project-name/Testplan.jmx" -l ../../Tests/project-name/testresults.jtl
```

This will produce a raw reports file that you can open up in JMeter after you finish testing.

To generate a full HTML report as well, create an empty htmlreport folder in your test folder and use:

```zsh
jmeter -n -t "../../Tests/project-name/Testplan.jmx" -l ../../Tests/water-abstraction/testresults.jtl -e -o  "../../Tests/water-abstraction/htmlreport"
```

Remember to use straight quotes (not smart quotes) here, and make sure that the paths actually point to the correct folder and file.

If you are regenerating the HTML report then remember to move the original one first, otherwise it may get overwritten or cause an error.

Don’t open the HTML report in IE11 - it comes up blank. It should work in Firefox.

## Upload the tests to GitHub

JMeter tests are stored in a private repository. Contact another member of the team for access.

Most items that appear on the recorder are irrelevant to the test, such as images, CSS and redirects.
Copy files to/from performance test server
On Microsoft Remote Desktop, go to your connection then Edit > Redirection.  This enables you to set up your desktop as an extension to the virtual machine, so that you can copy files.
Take care: If the versions of JMeter are radically different, then the files may not work and you may need to re-record the steps.
Run test
In GUI mode, use play button.  Only use for debugging.

jmeter -n -t poc.jmx -l poc-results.jmx -e -o [path for results?]

## Add graphs

## Review the results