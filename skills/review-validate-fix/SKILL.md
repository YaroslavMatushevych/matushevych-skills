---
name: review-validate-fix
description: Use when findings from a separate review session (for example /code-review run in a fresh session) are pasted into the session that wrote the code, and the user wants them checked, validated, or applied. Also use when the user says "review these findings", "which of these are valid", or "apply the good ones".
---

# Review, Validate, Fix

A reviewer in a fresh session has no context. It reads the diff and guesses. Some findings are right. Some are wrong, already handled, or not worth the churn. You wrote the code and you hold the context. Judge each finding, then fix only the ones that earn a fix.

## The flow

1. **Split.** Break the pasted text into separate findings. Number them F1, F2, and so on. Keep the reviewer's wording for each one.
2. **Verify.** For each finding, open the cited file and line. Read the real code now. Do not rely on memory of what you wrote. If a finding gives a failure scenario, trace it through the code. Run it or run a test when you can.
3. **Give a verdict.** Use one of the four verdicts below.
4. **Report.** Show the verdict table before you change any code.
5. **Apply.** Fix every APPLY finding. Do not touch the others.
6. **Check.** Run the tests, typecheck, or lint that the repo has. Report the real output.

## Verdicts

| Verdict | Meaning | Action |
|---|---|---|
| APPLY | The problem is real and the fix is worth its cost | Fix it |
| REJECT | The reviewer is wrong. The code already handles it, or the scenario cannot happen | Do nothing. Give the proof |
| SKIP | The point is true but not worth doing: style taste, tiny gain, large churn, out of scope | Do nothing. Say why |
| ASK | You cannot decide without the user, for example a product choice or a trade-off | Ask the user |

A verdict needs evidence. "Looks fine" is not evidence. Quote the line (`file:line`), the test output, or the trace that proves it.

## Report format

```
F1  APPLY   src/cart.ts:42   Null total crashes checkout. Confirmed: test fails with undefined.
F2  REJECT  src/api.ts:88    Reviewer says input is unchecked. Validated at src/api.ts:61.
F3  SKIP    src/utils.ts:12  Rename is valid but touches 14 files. No bug.
F4  ASK     src/auth.ts:30   Fix changes the session timeout. Your call.
```

End with one line: how many APPLY, REJECT, SKIP, ASK.

## Rules for fair judgment

- Start from doubt. A finding is a claim, not a fact. Treat it like a bug report from a stranger.
- Do not agree to look polite. Do not reject to protect your own code. Both are failures.
- Check that the reviewer saw the full picture. Many wrong findings come from a missing file or a missing caller.
- Judge the cost of the fix as well as the truth of the finding. A true finding with a bad cost-to-gain ratio is SKIP.
- Keep each fix small. Do not widen the scope while you fix a finding.
- If two findings conflict, say so. Do not apply both.
- A real bug that the reviewer did not mention but you found while verifying: list it as a new finding (N1), with a verdict.

## Red flags

| Thought | Reality |
|---|---|
| "The reviewer is probably right" | Verify first. Reviewers guess without context |
| "I wrote this, it is fine" | Open the code and check. Your memory is not evidence |
| "Apply all, it is faster" | Wrong fixes add bugs and noise to the diff |
| "Reject all, I know the code" | You are the least neutral judge. Prove each one |
| "I will fix it, then check" | Verdict first, code second |

## Reviewer side (optional)

To make the paste easy, ask the reviewer session to give each finding with: file and line, the problem, a concrete failure scenario, and a severity. Findings in that shape are fast to verify.
