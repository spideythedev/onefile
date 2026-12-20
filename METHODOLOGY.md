# How we check ONEFILE

The checks are deliberately kept separate from the app.

## Current auditor

Open `auditor.html`, choose a local copy of `index.html`, and run the audit.

It checks for external script and stylesheet references, remote imports, remote media, and inline event handlers. It then loads the selected page in a sandboxed frame and runs known input/output cases against the tool registry. It also checks for duplicate IDs and malformed registry entries. The two time-based tools are checked by output format rather than an exact timestamp.

The auditor blocks network connections with a content security policy and gives the frame no same-origin access to the auditor page.

## Limits

The current test set covers all 31 listed tools, plus two registry checks. After a successful run, the auditor also calculates the selected file's SHA-256 hash and lets you export the results as JSON. Passing these cases only shows that the tested examples work; it does not prove that every edge case works or that the tools are distinct. It does not prove that every feature is useful or unique, and it does not replace a full security review. A determined author could change the app or the auditor. The results should be checked against the published source and reviewed by someone independent before any formal claim is made.

## Keeping results honest

- Publish the exact file that was tested.
- Record its SHA-256 hash.
- Keep the test vectors public.
- Report failures as well as passes.
- Don't count unsupported browser features as passing.
- Have another person review the final inventory.
