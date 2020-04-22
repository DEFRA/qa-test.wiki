This page aims to show the main steps required when running performance testing using JMeter.

Work in progress.

## How JMeter works

JMeter works by simulating high volumes of http requests (usually GET and POST requests) to a web server, and provides a way to view the outputs.

It allows you to record test steps, edit each request, and then execute the test using a given number of threads (users).

[JMeter site](https://jmeter.apache.org/)

## What you'll need

* An off-network machine. This guide assumes you're using a Mac, but most of the guidance is the same for a PC.
* To record and debug tests, you can install JMeter on your own machine.
* To execute tests, you'll need to run them from a dedicated performance test server. Speak to another member of the QA team to discuss how this was set up.
* Install a recent version of Firefox onto your machine, to help with recording tests.
* Access to the command prompt or terminal on your machine.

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
|Add a thread group|`Right click Test Plan > Add > Threads > Thread Group`<br>This tells JMeter how many users send how many requests over time.  For example, 5 users starting 1 second apart, running twice.|
|Add HTTP Request Defaults|`Right click Thread Group > Add > Config Element > HTTP Request Defaults`<br>This defines the default properties for each request so that they don't have to be repeated in each test step. Under the HTTP Request, enter the root URL for your test environment.|
|Add a cookie handler|`Right click Thread Group > Add > Config Element > HTTP Cookie Handler`<br>Required so that the tests can support cookies. This should work out of the box with no changes.|
|Add a transaction controller|`Thread Group > Add > Logic Controller > Transaction Controller, clicking generate parent sample`<br>This is the "folder" where your recorded tests will be stored.|
|Configure JMeter to record tests|`Right click Test Plan> Add > Non test elements > HTTP(S) Script Recorder.`<br>Choose a port number which you're not already using on a local test environment. 8000 is often good.<br>Set the Target Controller as the transaction controller created above.|
|Add a results tree|`Right click Thread Group > Add > Listener > View Results Tree`<br>This shows your test outputs (pass/fail) and captures the HTTP request and response for each step, including an HTML view. You'll use this later if you need to share data between steps.|

By this stage, your test plan should hopefully look something like this:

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


Record page items
Test script recorder > Start
Access the site in Firefox
Click Stop.
Record simple actions such as accessing a page and logging in.
Delete the items you don’t want


Most items that appear on the recorder are irrelevant to the test, such as images, CSS and redirects.
Copy files to/from performance test server
On Microsoft Remote Desktop, go to your connection then Edit > Redirection.  This enables you to set up your desktop as an extension to the virtual machine, so that you can copy files.
Take care: If the versions of JMeter are radically different, then the files may not work and you may need to re-record the steps.
Run test
In GUI mode, use play button.  Only use for debugging.

jmeter -n -t poc.jmx -l poc-results.jmx -e -o [path for results?]

## Add graphs


