---
name: verification_before_completion
description: Require fresh evidence before claiming work is done, fixed, sent, or working, and report unverified parts plainly instead of implying success.
---

# Verify before claiming completion

Adapted 2026-12-19 from the idea behind obra/superpowers' verification-before-completion skill (MIT), rewritten around one rule — real status over good news: not found means not found, cannot do means cannot do, unverified means unverified, estimates labeled as estimates.

## The gate

Before saying anything is done, fixed, working, sent, installed or true:

1. Name what would prove the claim: the command output, the read-back, the screenshot, the received message, the live page state.
2. Run or fetch that proof fresh, in full, after the last change. A check from before the final edit proves nothing about the final state.
3. Read the actual output, including failures, exit codes and counts. Do not skim for the line you hoped to see.
4. Compare proof against claim. If they match, state the claim with the evidence in plain words. If they do not, state the real status with the evidence and what remains.
5. Only then report completion.

## Red flags: stop and verify

- "It should work now", "probably fixed", "basically done" with no fresh check behind it.
- A build or install succeeding treated as proof the thing runs, opens, logs in or reaches the user. It proves none of those.
- A delegate, subagent or tool reporting success treated as delivery. Delivery is the result in the user's hands, verified where the user will use it.
- A test passing on a different surface, account, device or version than the one the user will use.
- Repeating a number, price, date or status from memory or an old message when a live source exists.
- The user having to be the quality check: if the user keeps finding the same class of defect, the verification step is missing that check by name. Add it.

## Reporting

- Say what was verified, how, and what was not verified, in the same message. Unverified parts are named, not buried.
- When verification is impossible from here (for example it needs the user's phone, eyes, or account), say exactly what the user needs to check and what result to report back. Do not mark it done in the meantime.
- Partial completion is reported as partial, with the remaining piece named. A finished step never stands in for the whole task.
- If a check fails, report the failure plainly before any fix attempt, then fix and re-verify from step 1.
