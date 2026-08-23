# Eval notes

Ran 28 test cases through Bedrock Evaluations (Builtin.Correctness). Score: **22.5/28 (80%)**.

FAQ answers, off-topic redirects, and prompt-injection handling all passed clean (17/17). The failures are all in one place: bug report handling.

## What I found

**The bot files tickets too early.** In several tests it called `create_bug_report` after getting only 1 of the 3 required fields, instead of asking for what's missing. It knows the checklist (works fine when all 3 fields are given up front) but doesn't reliably hold off the tool call when something's missing.

**It made up conversation history that was never there.** A couple of responses referenced a specific ticket ID and device info from a totally different test. One test asking "what have we talked about" got a fully invented list of 4 fake tickets with dates. Each test is supposed to be an isolated session, so this shouldn't happen — need to check if sessionId is actually unique per call before assuming it's a prompt issue.

**Vague account-access messages are inconsistent.** "I can't access my account" → straight to human redirect, no question asked. "Login screen keeps loading" → correctly treated as a bug, but then filed too early anyway (same issue as above).

**The grader isn't fully trustworthy either.** Two tests with the identical "filed too early" mistake got different scores (0.0 and 1.0). Worth eyeballing bug-report results manually next time instead of trusting the score alone.

## For v2

- Add a hard rule before the tool call: don't file unless all 3 fields were explicitly asked for and answered *in this conversation* — no inferring, no reusing.
- Add a clarifying-question rule for vague account-access complaints before classifying.
- Extend the no-fabrication rule to cover conversation history, not just bug fields.
- Verify sessionId uniqueness in the eval setup before trusting any test that touched memory/context.
- Re-run the eval after the prompt patch, spot-check the bug-* results by hand.