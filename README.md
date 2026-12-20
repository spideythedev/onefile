# ONEFILE

A small experiment with a big question: how much useful software can fit inside one HTML file?

ONEFILE is a standalone browser toolkit. The aim is to keep the whole thing in one file, use no libraries, and make every feature easy to check.

This is an experiment, not a world-record claim. If the project ever becomes a record attempt, the rules and the final count will need to be reviewed independently.

## Try it

Open `index.html` in a modern browser. No install, build step, account, or server is needed.

Some browser features depend on permissions or the browser you're using. Those are marked when they aren't available.

## What counts as a feature?

A feature should do a useful job, accept real input, produce an observable result, and have a test that can check it. Renaming the same operation or splitting one operation into tiny pieces doesn't make extra features.

The project will publish its feature list and test cases so anyone can inspect the work.

## Project files

- `index.html` — the standalone app.
- `SPECIFICATION.md` — what the project is trying to prove and how features are counted.
- `CAPABILITIES.md` — the feature list and its current status.
- `auditor/auditor.html` — a separate page for running test vectors against a local copy.
- `METHODOLOGY.md` — how the checks work and where their limits are.

## Ground rules

- One HTML file for the app.
- No external libraries, CDNs, or downloaded code.
- No server required for the core features.
- No hidden feature count.
- Browser-dependent features must say what they need.
- Tests should check behaviour, not just whether a button was clicked.

## Contributing

Ideas, bug reports, test cases, and small improvements are welcome. Please include the browser and steps to reproduce when reporting a bug.

## License

The project license will be added once it has been chosen.
