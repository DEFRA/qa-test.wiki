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
* We recommend using [Homebrew](https://brew.sh/) to make it easier to install things onto a Mac. The rest of this section assumes you're using this route:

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

Your test plan will need to include several standard elements which need to be set up for any new test:

|Action|Details|
|-----|-----|
|Add a thread group|`Right click Test Plan > Add > Threads > Thread Group`<br>This tells JMeter how many users send how many requests over time.  For example, 5 users starting 1 second apart, running twice.|
|Add HTTP Request Defaults|`Right click Thread Group > Add > Config Element > HTTP Request Defaults`<br>
This defines the default properties for each request so that they don't have to be repeated in each test step. Under the HTTP Request, enter the root URL for your test environment.|
|Add a cookie handler|`Right click Thread Group > Add > Config Element > HTTP Cookie Handler`<br>Required so that the tests can support cookies. This should work out of the box with no changes.|
Add HTTP Request
Thread Group > Add > Sampler > HTTP Request.
Rename and set path to the required URL.  (Home page is just /)
Carries out tasks in the order they appear in the tool.
Add listener
Thread Group > Add > Listener > Graph Results.
Specify where the output will save to.
Stores results in a file and presents data visually
Add logon (if needed)
Add HTTP Request, set method to POST, inspect page code to determine field names possibly using the proxy recorder.  Add username and password.
Ensure you can log on to the website.
Save file
On AWS: Z:/JMeter/Tests/[project]/[test suite name].jmx

On local machine: anywhere.


Add transaction controller
Thread Group > Add > Logic Controller > Transaction Controller, clicking generate parent sample
Carries out a test step
Configure browser
Mac: Firefox > preferences > general > Network Proxy > settings > manual proxy config > HTTP proxy 127.0.0.1, port 8000 (or any available, link suggests 9001), select for all protocols
Enables the browser (Firefox) to use proxy settings.

I’ve tried using FoxyProxy instead but can’t get it working. But setting it manually works.
? Get Firefox to view the certificate
If facing trouble with the certificate, check that the ports match between Firefox and JMeter, then install the certificate from the JMeter /bin folder - it will be called something like ApacheJMeterTemporaryRootCA.crt
http://jmeter.apache.org/usermanual/component_reference.html#install_cert 
Configure JMeter to record scripts
Workbench > Add > Non test elements > HTTP(S) Script Recorder.

Add the same port number as previous step.

Set the Target Controller as the transaction controller created above.
Allows JMeter to record page objects.
Add ‘view results tree’ listener
Thread Group > Add > Listener > View Results Tree

(If it fails, try saving your work and restarting JMeter).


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
