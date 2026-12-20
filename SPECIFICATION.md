# What ONEFILE is trying to do

ONEFILE is an experiment in building a useful collection of browser tools inside a single HTML document.

The app should open directly in a browser. Its core features should not need a server, a package install, a build step, or a third-party script.

## What makes a feature count?

A feature is counted only when all of these are true:

1. It solves a distinct, useful task.
2. It accepts a defined input.
3. It produces a result that can be observed.
4. It has a test with a known expected result.
5. It works in the final published file.
6. It is not just another name or tiny variation of an existing feature.

A button, menu item, label, or code function is not automatically a feature.

## Browser support

Some browser APIs are not available in every browser or when a file is opened locally. If a future feature depends on an API, the app and documentation must say so. An unavailable feature must not be counted as passing.

## How we check things

The app can include quick checks for development, but those checks are not independent proof. A separate test suite should eventually inspect the final HTML and run its own test cases.

For a serious public claim, the final file should be frozen, hashed, tested in documented browser versions, and reviewed by someone who did not build it.

## Current status

The first version is a working starting point, not a completed record attempt. Its tool list and checks will change as the project grows.
