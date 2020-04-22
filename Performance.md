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

## Setup

* Ensure that the version of JMeter on the server you'll be executing from, and the version you're writing the tests on, will be compatible.
* We recommend using [Homebrew](https://brew.sh/) to make it easier to install things onto a Mac.

### Install Jmeter

Assuming you have Homebrew installed, do this from the terminal:

```zsh
brew install jmeter
```

Make a note of the install location. If using Homebrew on a Mac, it will be in the following hidden folder:

```zsh
Macintosh HD/usr/local/Cellar/jmeter
```

It is also worth installing plugins to give you more options to run JMeter tests and view reports.

Follow the instructions on [JMeter Plugins](https://jmeter-plugins.org/install/Install/) to do this.

To run JMeter, simply type the following from any folder in Terminal:

```zsh
jmeter
```

### Create a standard test plan

todo