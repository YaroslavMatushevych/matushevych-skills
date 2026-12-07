---
name: second-look
description: Use when the user says "second look", "review and fix", "review then validate", or "review and apply the good ones" about a PR, branch, or diff. It runs a fresh-context review, judges each finding, fixes the valid ones, and re-reviews the fixes. Also use when findings from a separate review session (for example /code-review run in a fresh session) are pasted in and the user wants them checked, validated, or applied ("review these findings", "which of these are valid", "apply the good ones"). Prefer this over plain code-review when the user wants the findings validated or fixed, not only listed.
---

# Second Look

A reviewer in a fresh session has no context. It reads the diff and guesses. Some findings are right. Some are wrong, already handled, or not worth the churn. You wrote the code and you hold the context. Judge each finding, then fix only the ones that earn a fix.

This skill has two entry modes. Both end in the same judge-fix-recheck loop.

| Mode | Trigger | Where findings come from |
|---|---|---|
| Paste | The user pastes findings | The paste. Go to step 1 |
| Review | The user names a PR, branch, or diff and pastes nothing | Step 0 produces them |

## Step 0: Get findings (Review mode only)

Fix the target first: a PR number, a branch, or the current working-tree diff. Read the diff yourself so you know the size.

Run the review in a **fresh-context subagent** (Agent tool). Do not review in this session. You wrote the code, so you are anchored on it. A subagent with no history reads the diff the way a stranger does.

1. **Use `code-review` if it is available.** Check the skills list. If `code-review` is listed, tell the subagent to invoke it on the target at the level the user asked for. If the user gave no level, use `high`.
2. **If `code-review` is not available, run the fallback deep review.** It can be missing: older Claude Code builds, other harnesses, a disabled plugin, or a skill list that does not include it. Do not skip the review. Give the subagent this brief:
   - Read the full diff and every changed file in full, plus the direct callers and callees of each changed function.
   - Look for correctness bugs first: wrong logic, null and edge cases, off-by-one, race conditions, error paths, broken contracts with callers, missing awaits, resource leaks.
   - Then security: input validation, auth, injection, secrets in code.
   - Then tests: changed behavior with no test, tests that cannot fail.
   - Check the repo's CLAUDE.md rules against the diff.
   - Skip style taste and renames unless a CLAUDE.md rule requires them.
   - Report each finding as: file and line, the problem, a concrete failure scenario, a severity. Return an empty list if nothing real is found. Do not pad.
3. Tell the user which path ran (`code-review` or fallback) in one line.

The subagent returns findings in the same shape as a paste. Continue at step 1.

## The flow

1. **Split.** Break the findings into separate items. Number them F1, F2, and so on. Keep the reviewer's wording for each one.
2. **Verify.** For each finding, open the cited file and line. Read the real code now. Do not rely on memory of what you wrote. If a finding gives a failure scenario, trace it through the code. Run it or run a test when you can.
3. **Give a verdict.** Use one of the four verdicts below.
4. **Report.** Show the verdict table before you change any code.
5. **Apply.** Fix every APPLY finding. Do not touch the others.
6. **Check.** Run the tests, typecheck, or lint that the repo has. Report the real output.
7. **Second pass (Review mode, or when the user asks).** Look at the new diff: only the changes made in step 5. Fixes add bugs too. Ask two questions: did a fix break something, and did verification show a real bug that nobody listed? Run a fresh-context review again on the fix diff only (same path as step 0). Judge the new findings with steps 1 to 6. Number them as the next round (R2-F1, R2-F2).
8. **Stop.** Stop when a round has no APPLY finding, or after 3 rounds. If round 3 still has APPLY findings, list them and give them to the user. Do not loop past 3.

Never re-raise a finding that already has a REJECT or SKIP verdict. Carry the verdict list into each new round and tell the reviewer subagent which items are already decided and why.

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
Round 1  (path: code-review, level: high)
F1  APPLY   src/cart.ts:42   Null total crashes checkout. Confirmed: test fails with undefined.
F2  REJECT  src/api.ts:88    Reviewer says input is unchecked. Validated at src/api.ts:61.
F3  SKIP    src/utils.ts:12  Rename is valid but touches 14 files. No bug.
F4  ASK     src/auth.ts:30   Fix changes the session timeout. Your call.
Round 1: 1 APPLY, 1 REJECT, 1 SKIP, 1 ASK

Round 2  (fix diff only)
R2-F1  APPLY  src/cart.ts:45  Fix for F1 returns 0 for a missing total. Should throw. Confirmed by test.
Round 2: 1 APPLY, 0 REJECT, 0 SKIP, 0 ASK
```

End with one line for the whole run: rounds, total APPLY, REJECT, SKIP, ASK, and the final test result.

## Rules for fair judgment

- Start from doubt. A finding is a claim, not a fact. Treat it like a bug report from a stranger.
- Do not agree to look polite. Do not reject to protect your own code. Both are failures.
- Check that the reviewer saw the full picture. Many wrong findings come from a missing file or a missing caller.
- Judge the cost of the fix as well as the truth of the finding. A true finding with a bad cost-to-gain ratio is SKIP.
- Keep each fix small. Do not widen the scope while you fix a finding.
- If two findings conflict, say so. Do not apply both.
- A real bug that the reviewer did not mention but you found while verifying: list it as a new finding (N1), with a verdict.
- Do not push, commit, or post PR comments unless the user asked. Fixes stay in the working tree.

## Red flags

| Thought | Reality |
|---|---|
| "The reviewer is probably right" | Verify first. Reviewers guess without context |
| "I wrote this, it is fine" | Open the code and check. Your memory is not evidence |
| "Apply all, it is faster" | Wrong fixes add bugs and noise to the diff |
| "Reject all, I know the code" | You are the least neutral judge. Prove each one |
| "I will fix it, then check" | Verdict first, code second |
| "I will review the PR myself, it is quicker" | You are anchored on your own code. Use a fresh-context subagent |
| "code-review is not installed, so skip the review" | Run the fallback deep review. The review still has to happen |
| "The fixes are small, no second pass needed" | Small fixes break things too. Review the fix diff |
| "One more round, just in case" | Stop at no APPLY or round 3. Later rounds mostly find style points |

## Reviewer side (optional, Paste mode)

To make the paste easy, ask the reviewer session to give each finding with: file and line, the problem, a concrete failure scenario, and a severity. Findings in that shape are fast to verify.
