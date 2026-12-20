# How we check ONEFILE

The checks are deliberately kept separate from the app.

## Current auditor

Open `auditor.html`, choose a local copy of `index.html`, and run the audit.

It performs a few static checks, then loads the selected page in a sandboxed frame and runs a small set of known input/output test vectors against the tool registry.

The auditor blocks network connections with a content security policy and gives the frame no same-origin access to the auditor page.

## Limits

This is an early development tool. It does not prove that every feature is useful or unique, and it does not replace a full security review. A determined author could change the app or the auditor. The results should be checked against the published source and reviewed by someone independent before any formal claim is made.

## Keeping results honest

- Publish the exact file that was tested.
- Record its SHA-256 hash.
- Keep the test vectors public.
- Report failures as well as passes.
- Don't count unsupported browser features as passing.
- Have another person review the final inventory.
