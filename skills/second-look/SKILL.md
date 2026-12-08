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

Decide the target first: a PR number or URL, a branch, or the current working-tree diff. For a PR, get the diff with `gh pr diff <number or URL>`. Before you apply any fix, check that the working tree is on the PR branch. If it is not, ask the user before you run `gh pr checkout`. Read the diff yourself so you know the size.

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
3. Tell the subagent to start its report with one line, `Path: code-review` or `Path: fallback`, whichever it really ran. Put that path in your Round 1 header.

The subagent returns findings in the same shape as a paste. Continue at step 1.

## The flow

1. **Split.** Break the findings into separate items. Number them F1, F2, and so on. Keep the reviewer's wording for each one.
2. **Verify.** For each finding, open the cited file and line. Read the real code now. Do not rely on memory of what you wrote. If a finding gives a failure scenario, trace it through the code. Run it or run a test when you can.
3. **Give a verdict.** Use one of the four verdicts below.
4. **Report.** Print the verdict table as its own message, in every round. Make no file change with any tool until it is shown. That includes Edit, Write, and any Bash command that writes files.
5. **Apply.** First check that this round's table is in the conversation. If it is not, print it now. Then fix every APPLY finding. Do not touch the others. Do not stop for ASK findings. Keep going with the rest and carry the ASK items to the final report.
6. **Check.** Run the tests, typecheck, or lint that the repo has. Report the real output.
7. **Next round (both modes, unless the user said not to re-review).** Fixes from round N are reviewed in round N+1. Look at the new diff: only the changes made in step 5. Fixes add bugs too. Ask two questions: did a fix break something, and did verification show a real bug that nobody listed? Run a fresh-context review again on the fix diff only (same path as step 0). Number its findings as the next round (R2-F1, R2-F2). Then run steps 1 to 6 on them. Step 4 applies in full: print this round's table before you fix anything.
8. **Stop.** Stop only when a round has no APPLY finding, or after round 3. A round that applied fixes always gets a next round, until round 3. If round 3 still has APPLY findings, do not apply them. List them and give them to the user. Do not loop past 3.
9. **Final report.** End every run with the final report below. Do not wait for answers to ASK items. List them and finish.

Never re-raise a finding that already has a REJECT or SKIP verdict. Carry the verdict list into each new round and tell the reviewer subagent which items are already decided and why.

## Verdicts

| Verdict | Meaning | Action |
|---|---|---|
| APPLY | The problem is real and the fix is worth its cost | Fix it |
| REJECT | The reviewer is wrong. The code already handles it, or the scenario cannot happen | Do nothing. Give the proof |
| SKIP | The point is true but not worth doing, for one of four named reasons: style only, outside the diff, a new feature (out of scope), or the fix costs more than it gains | Do nothing. Start the reason with the named reason. For churn, name the files and lines |
| ASK | There are two or more sensible designs, no clear default, and the choice is hard to undo or visible to users | Do not stop. Leave it unchanged and list it in the final report with options and a recommendation |

Give each finding one verdict. If a finding has parts that need different verdicts, split it into F5a and F5b. Do not invent labels such as "partial".

A verdict needs evidence. "Looks fine" is not evidence. Quote the line (`file:line`), the test output, or the trace that proves it.

## Report format

Print each round's verdicts as a markdown table. Do not use a code block. A code block keeps long reasons on one line, and they wrap and break the columns.

```
Round 1 (path: code-review, level: high)

| ID | Verdict | Where | Why |
|---|---|---|---|
| F1 | APPLY | src/cart.ts:42 | A null total crashes checkout, and a test fails with undefined. |
| F2 | REJECT | src/api.ts:88 | The reviewer says the input is unchecked, but it is validated at src/api.ts:61. |
| F3 | SKIP | src/utils.ts:12 | Style only: the rename is valid but touches 14 files and fixes no bug. |
| F4 | ASK | src/auth.ts:30 | The fix changes the session timeout, so the choice is yours. |

Round 1: 1 APPLY, 1 REJECT, 1 SKIP, 1 ASK
```

Each Round line must match the rows of its own table.

## Writing each reason

Write each reason as one connected chain of at most 3 sentences: what is wrong, the proof, and what you did about it. Each sentence must follow from the one before. Join them with words such as "so", "because", "but", and "therefore". Do not list facts side by side.

- Name the code in each sentence. Give `file:line` the first time.
- Do not use "it", "this", or "the fix" unless the noun is in the same sentence.
- Say what the problem causes, not only that it exists.
- Put one issue in each row. Split a row that holds two issues.

Before:
```
The status code is not checked. The regex does not handle CDATA. I could not fetch the feed, so I cannot confirm its format. The fix handles RSS either way.
```

After, as two rows:
```
| F7a | APPLY | fetcher.py:23 | The request never checks the HTTP status, so a 404 or 500 returns no stories and logs nothing. I added raise_for_status(). |
| F7b | APPLY | fetcher.py:40 | The title regex skips CDATA, so such titles would arrive as raw markup. The feed host gave no reply from this machine, so the format is unverified, but the fix is harmless. |
```

## Final report

After the last round, print the final report as markdown, not as a code block. Start with one plain sentence: how many findings were fixed out of the total, and how many need the user. Then one table for each outcome. Leave out an empty one.

```
Fixed 2 of 5 findings. 1 needs your decision.

### Fixed (2)
| ID | Verdict | Where | What was wrong, and what changed |
|---|---|---|---|
| F1 | APPLY | src/cart.ts:42 | A null total crashed checkout, so I added a null check. |
| R2-F1 | APPLY | src/cart.ts:45 | The fix for F1 returned 0 for a missing total and hid the error, so it now throws. |

### No change (2)
| ID | Verdict | Where | Why nothing changed |
|---|---|---|---|
| F2 | REJECT | src/api.ts:88 | The input is already validated at src/api.ts:61. |
| F3 | SKIP | src/utils.ts:12 | Style only: the rename touches 14 files and fixes no bug. |

### Still open (1)
| ID | Verdict | Where | Why it is open |
|---|---|---|---|
| F4 | ASK | src/auth.ts:30 | The fix changes the session timeout, so it needs your decision. |

**Verdicts:** 2 APPLY, 1 REJECT, 1 SKIP, 1 ASK. **Outcome:** 2 fixed, 2 no change, 1 open. 3 rounds. Tests: 14 passed.

**Needs your decision** (the run did not wait for it)
- F4: A, keep the 30 minute timeout. B, raise it to 60. Recommended: A, because B changes login behavior for every user.

**Not applied (round limit)**
- R3-F1: In src/cart.ts:50, change `return 0` to `throw`, because callers now handle the error. Run /second-look again to continue.

**Suggestions (out of scope, not done)**
- Security first, then the rest. Add a retry for the Telegram call, with a simple backoff in one function.

**Unverified**
- F7: I could not reach the feed host from this machine. Check it yourself.
```

FIXED holds APPLY rows that are done. NO CHANGE holds REJECT and SKIP rows. STILL OPEN holds ASK rows and APPLY rows that were not applied. Each row keeps its verdict word, so the reader sees both the decision and the outcome. Every count must match the rows. N-findings count too, and the counts cover all rounds. Print the final test result on the Outcome line. List security gaps first under Suggestions.

## Rules for fair judgment

- Start from doubt. A finding is a claim, not a fact. Treat it like a bug report from a stranger.
- Do not agree to look polite. Do not reject to protect your own code. Both are failures.
- Check that the reviewer saw the full picture. Many wrong findings come from a missing file or a missing caller.
- A SKIP needs a real reason. "Outside the diff" is valid only for lines the diff did not change. A changed line is never old code. "The author chose it" is not a reason. Before the final report, re-read every SKIP. If the code is in the diff and the problem is real, change it to APPLY.
- Judge the cost of the fix as well as the truth of the finding. A true finding with a bad cost-to-gain ratio is SKIP.
- Fix the finding fully and no more. Do not refactor unrelated code.
- If two findings conflict, say so. Do not apply both.
- A real bug that the reviewer did not mention but you found while verifying: list it as a new finding (N1), with a verdict. It counts in the totals.
- Stay inside the scope of the task. Fix what the code already promises or needs: broken behavior, and missing pieces that the diff itself points to, such as a button with no handler or a config value that nothing reads. Use the smallest change that makes it work. You may add code for that.
- Finish what your fix touches. If a fix changes something that other code relies on, or that is copied elsewhere (a callback name, a function signature, a config key, a duplicated handler), update every place, or show proof that the other place is dead, with `file:line`. A gap your fix creates is part of the fix, so it never goes under Suggestions. If you cannot tell which copy is live, update both when the change is small. Otherwise list the gap under Unverified.
- Do not build what nobody asked for: new features, new subsystems, wider hardening. If the finding is true, give it SKIP and list it under Suggestions in the final report, with a design you would recommend.
- If an in-scope fix has more than one sensible design, pick the one you would recommend, apply it, and say why. Use ASK only when the choice is hard to undo or visible to users and you have no clear default.
- "Needs your decision" holds ASK items only. An APPLY finding stopped by the round limit goes under "Not applied (round limit)", with the exact change. It is a to-do, not a question.
- ASK is rare. If many findings are ASK, you are asking too much. Decide.
- If you cannot check a finding (no network, no credentials, no access), do not REJECT or SKIP it for that reason. Write "unverified" in the reason, and list it under Unverified in the final report for the user to check.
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
| "The other copy is probably dead, so I leave it" | Prove it is dead with `file:line`, or update it. A leftover gap goes under Unverified at the least, never Suggestions |
| "I can build this too while I am here" | Out of scope. SKIP it and list it under Suggestions |
| "I will ask, to be safe" | ASK is rare and never stops the run. If the choice is cheap to undo, pick a default |
| "Skip it, the fix is big" | Name the files and lines in the reason. A big fix for a real bug is still APPLY |
| "I cannot check it, so SKIP" | Write "unverified" and list it for the user |
| "One more round, just in case" | Stop at no APPLY or round 3. Later rounds often find only style points |

## Reviewer side (optional, Paste mode)

To make the paste easy, ask the reviewer session to give each finding with: file and line, the problem, a concrete failure scenario, and a severity. Findings in that shape are fast to verify.
