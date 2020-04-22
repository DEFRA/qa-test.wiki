This page aims to show the main steps required when running performance testing using JMeter.

Work in progress.

## How JMeter works

JMeter works by simulating high volumes of http requests (usually GET and POST requests) to a web server, and provides a way to view the outputs.

It allows you to record test steps, edit each request, and then execute the test using a given number of threads (users).

## What you'll need

* An off-network machine. This guide assumes you're using a Mac, but most of the guidance is the same for a PC.
* To record and debug tests, you can install JMeter on your own machine.
* To execute tests, you'll need to run them from a dedicated performance test server. Speak to another member of the QA team to discuss how this was set up.
* Install a recent version of Firefox onto your machine, to help with recording tests.

## Setup

* Ensure that the version of JMeter on the server you'll be executing from, and the version you're writing the tests on, are compatible.
* We recommend using Firefox to record tests.