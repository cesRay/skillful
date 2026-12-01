---
name: code-review
description: Reviews the changes for one ticket in a fast-moving, legacy or vibe-coded codebase. Checks that the new code is clean and readable, that comments are short, that every acceptance criterion of the ticket is met, that fallbacks and error handling exist where needed, that the change introduces no bugs, and that tests cover it when the project already has a test tool. Use when the user asks to review a ticket, a PR or a branch against its ticket, for example "review ticket #123", "code review this PR", "does this branch meet the AC".
---

# Code Review

Review the code that one ticket introduces. The codebase is legacy or vibe-coded, has little structure, and the team moves fast. The review must catch real problems without becoming a bottleneck.

## Principles

- **Review the diff, not the codebase.** Existing code is the baseline. Do not ask for refactors outside the ticket scope. Flag existing code only when the change makes it worse.
- **Few findings, each actionable.** Every finding names a file and line, says what is wrong, and says what to do. If a finding has no clear fix, drop it.
- **Two severities only.** A **blocker** must be fixed before merge. A **suggestion** is optional: a matter of taste, a small polish or a nitpick that leaves the code correct either way. When in doubt about taste, it is a suggestion. When you can show that something behaves wrongly, it is a blocker, however small.
- **Match the surrounding style.** Do not impose patterns the project does not use (layers, abstractions, test frameworks, lint rules).
- **Do not change code.** Do not edit code or push. When the review is for a PR, post it on the PR (Step 5). Otherwise, post nothing on GitHub unless the user asks.

## Step 1: Get the ticket and the diff

**Ticket.** Find the ticket from what the user gave you:

- GitHub issue number or URL: `gh issue view <n> --json title,body,comments`
- PR number or URL: `gh pr view <n> --json title,body,closingIssuesReferences`, then fetch each linked issue.
- Other trackers (Linear, Jira, monday.com): use the connected MCP tool if one exists.
- Pasted text: use it as is.
- Nothing given: look for an issue number in the branch name or the PR body. If you still find nothing, ask the user once. If there is no ticket, skip the AC check and say so in the report.

**Diff.**

- PR given: `gh pr diff <n>`
- Otherwise: find the default branch (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, or `main`), then `git diff $(git merge-base HEAD origin/<default>)` to include committed and uncommitted changes.

Read the full changed files where the diff alone does not give enough context.

## Step 2: Extract the acceptance criteria

- If the ticket has an explicit AC (acceptance criteria) list or checklist, use it word for word.
- If it does not, derive short, testable statements from the description and comments. Mark each one **(inferred)**.
- Include AC changes agreed in the ticket comments.

## Step 3: Review the six areas

### 1. Clean, hygienic, readable code

Check the added and changed lines for:

- Names that do not say what the thing is or does (`data2`, `tmp`, `handleStuff`).
- Debug leftovers: `console.log`, `print`, `debugger`, `dd()`, `var_dump`, temporary flags.
- Dead code: unused variables, imports, functions, unreachable branches, commented-out code.
- Duplication inside the diff that a small local function would remove.
- Functions that do too much to follow in one read. Deep nesting that an early return would flatten.
- Magic numbers or strings that need a named constant.
- Files that do not belong in the change (lockfile churn with no dependency change, generated files, local config, secrets).

### 2. Comments

A comment is allowed only when it explains what the code cannot say by itself: complex logic, a non-obvious reason, a workaround. Flag every added comment that breaks one of these rules:

- **Five lines maximum.** A longer comment is a **blocker**: an essay above a function, a block that retells the design, a paragraph of numbers the tests already hold. Ask to cut it to the non-obvious reason, or move the detail to the PR description or the ticket. Report them together with a count ("3 comments over five lines, the longest is 12 lines at `vitest.config.ts:12`").
- **Tracker references are light.** An issue or PR number (`#123`, `GH-123`), a GitHub URL or a commit SHA in a comment is a **suggestion**, never a blocker. Mention it once for the whole PR, not per line. Do not flag it at all when the file already uses that style, or when it is in a test name rather than a comment.
- **No pointers instead of reasons** ("see docs", "per the spec", "as discussed in the ticket"). The comment must say the reason itself. Suggestion.
- **No narration** of what the next line obviously does ("increment counter", "call the API").
- **No change history** ("added for the new flow", "fixed bug", "changed by X"). Git records this.
- **No commented-out code.**

Find long comments first: look for runs of six or more added comment lines in a row (`//`, `#`, `/* */`, docstrings). Check each by hand. A licence header or a generated file is not a violation.

### 3. Acceptance criteria

For each AC, decide one status and cite the evidence (`file:line`, or the test that proves it):

- **Met**: the code does everything the criterion asks.
- **Partial**: some of it is missing. State exactly what.
- **Not met**: no code implements it.
- **Cannot verify**: it depends on something outside the diff (config, data, a third-party service). State what the user must check by hand.

Any AC that is partial or not met is a **blocker**. Also flag behaviour the diff adds that no AC asks for, as a suggestion, so the user can confirm it is intended.

### 4. Fallbacks and error handling

Look at the places where the new code can fail: network and API calls, file and database access, parsing of external input, user input, values that can be null or empty, third-party responses.

Flag:

- An operation that can fail with no handling, where a failure would crash the app or corrupt data. **Blocker** on a critical path, otherwise a suggestion.
- Swallowed errors: empty `catch`, `except: pass`, `.catch(() => {})`, errors logged and then ignored when the caller needs to know.
- Silent fallbacks that hide a failure (returning `[]` or a default value when the user should see an error).
- No user feedback when a user-facing action fails.
- Missing timeouts or retries where the project already uses them elsewhere.

Do not ask for `try/catch` around code that cannot fail, or for defensive checks on values the code already guarantees.

### 5. Bugs

Read each changed line and ask what input or state makes it behave wrongly. Trace the new code into its callers and callees, because in code with little structure a change often breaks a distant consumer. Look for:

- Logic errors: inverted or wrong conditions, off-by-one, wrong operator, wrong variable, missing `await` or `return`.
- Edge cases: empty lists, null or undefined, zero, negative numbers, duplicates, very long input, time zones and dates.
- Broken callers: a changed signature, return type, response shape, event name, route or database column that existing code still uses the old way. Search for every usage (`grep -rn <name>`).
- State and concurrency: shared mutable state, race conditions, double submits, stale caches, effects or listeners that never clean up.
- Data: queries that miss a filter (tenant, user, soft delete), migrations that break existing rows, writes that are not atomic when they must be.
- Security: unvalidated input reaching a query, a shell command or HTML; secrets in code; a missing permission check on a new endpoint or action.

A bug is a **blocker** when you can name the input or steps that trigger it, even if its effect is small. Never list a bug you can trigger as optional. If you suspect a bug but cannot show how to trigger it, do not call it a bug: ask the author to check it, as a suggestion, and state what to check.

### 6. Tests

First, find out whether the project already has a test tool:

- A test dependency (`jest`, `vitest`, `mocha`, `playwright`, `cypress`, `pytest`, `rspec`, `phpunit`, `go test` and so on) in the package manifest.
- A test script (for example `"test"` in `package.json`) or a test config file.
- Existing test files (`*.test.*`, `*.spec.*`, `test_*.py`, `tests/`, `__tests__/`).

**No test tool installed:** skip this area. Do not ask for tests, because setting up a test tool is out of the ticket scope. Write one line in the report: "No test tool installed. Tests skipped."

**Test tool installed:**

- The change must have at least one test that covers its main behaviour, using the tool and patterns the project already uses. A missing test for new or changed logic is a **blocker**. A change with no logic to test (copy, styles, config) does not need one.
- Check that the tests assert the behaviour the AC describes. A test that only checks the code runs, or mocks away the logic under test, does not count.
- Run the tests that touch the change, or the full suite if it is fast. Report the command and the result. A failing test is a **blocker**.
- If the tool is installed but the area of the code has no tests yet, ask for a test only when it is practical to write one with the existing setup. Otherwise write it as a suggestion.

## Step 4: Report

Keep the report short. A reviewer reads it in one minute. Write it in plain English for an international team: most readers are not native English speakers.

- **Under 300 words in total**, summary included. Count before you send.
- **Each change is one or two sentences:** the problem, its effect, the fix. Put the file and line in the change itself, not in a separate note.
- **Notes are at most four bullets, one line each.** Acceptance criteria and tests are two of them. Add another note only when a developer needs it to act on a change.
- Do not report what you checked and found fine. Do not list every file or line when one example and a count is enough ("13 comments, for example `lib/runs.ts:728`").
- **Open with a summary that acknowledges the work**, two or three sentences. Say what the PR adds or changes and what it improves, in concrete terms. Then say which areas the changes are about. Example: "This PR adds a generic button component to the `components/ui` catalog, which gives a cleaner pattern than the old per-page buttons. I would like to suggest some changes about code quality and file structure." With no changes, end the summary with "I have no changes to suggest." No generic praise ("great work"), and do not restate the whole PR description.
- Do not explain your reasoning.
- **Suggest, do not order.** The author must feel free to discuss or disagree. Write each change as a suggestion with its reason: "I suggest…", "Could we…", "What do you think about…", "One option is…". Do not open with a bare command ("Cut this", "Add that", "Remove…"). Where the author may know something you do not (a decision on the ticket, a reason for the choice), ask instead of assuming. Stay clear about what blocks the merge: the tag says it, so the sentence does not need to push.
- **End with an open invitation** of one sentence, for example: "If you see any of these differently, reply on the thread and we can discuss it."
- Short sentences, one idea each. Common words ("use", not "utilise"). No idioms, slang or jokes.
- Omit any section that has nothing to say.
- **The user is the author of their own ticket comments.** Find their login (`gh api user -q .login`). When a point comes from a comment they wrote, write in the first person with the comment's link: "I mentioned in [this comment](<url>) …", never their name ("César asked …"). Get the link from `gh api repos/<owner>/<repo>/issues/<n>/comments --jq '.[] | "\(.user.login) \(.html_url)"'`.

```
## Review Round <X>

**Verdict:** APPROVED | CHANGES REQUESTED
**Risk:** LOW | MEDIUM | HIGH
**Reason:** <one or more categories, for example: Comment rules, Bug found>

<Summary: two or three sentences that acknowledge the work, then name the areas of the suggested changes.>

### Suggested changes:
1. **[Before merge · <category>]** <What you noticed, why it matters and what you suggest, in one or two sentences, with `path/file.ts:42`.>
2. **[Optional · <category>]** <...>

<One-sentence invitation to discuss.>

### Notes
- **Acceptance criteria:** <n> of <m> met. <Name only the ones that are partial, not met or cannot be verified, in one line.>
- **Tests:** <command and result in one line, or "No test tool installed. Tests skipped.">
- <Optional: one line a developer needs to act on a change, or one thing to watch after merge.>
```

**Round number.** Count the earlier "Review Round" reports for this ticket: in the PR reviews and comments (`gh pr view <n> --json reviews,comments`) or in this conversation. The new report is that count plus one. With no earlier report, it is Round 1. In Round 2 and later, check first whether each earlier required change is fixed. List only what is still open or new.

**Verdict.**

- **APPROVED**: no blockers. Optional changes can still be listed, but only taste, polish and nitpicks. An approval never lists a bug, a missing test or an unmet AC.
- **CHANGES REQUESTED**: at least one blocker. Every blocker is a **[Before merge]** change. Every suggestion is **[Optional]**.

**Reason.** Give each change one category, and list every category in the report once, required ones first. Omit the line when there are no changes. Use these categories:

- **Code hygiene**: names, dead code, debug leftovers, duplication, files that do not belong (area 1).
- **Comment rules**: a comment that breaks a rule in area 2.
- **Acceptance criteria unmet**: an AC that is partial or not met (area 3).
- **Missing error handling**: area 4.
- **Bug found**: area 5, except security. A change in this category is always **[Before merge]**.
- **Security**: unvalidated input, secrets, a missing permission check.
- **Performance**: slow or repeated work the change adds.
- **Missing or failing tests**: area 6.

**Risk.** Rate the risk of merging this change as it is now, not the quality of the code.

- **LOW**: small, isolated change. Easy to undo. Does not touch data, money, authentication or shared code. Example: a text change, a style fix, a new field on one screen.
- **MEDIUM**: touches shared code with several callers, a user flow, an external API, or code with no tests around it. A bug would affect users but would be easy to fix.
- **HIGH**: touches authentication, permissions, payments, personal data, database schema or migrations, or data writes that are hard to undo. Or the change is large and has no tests. A bug could lose data, expose data or stop a core flow.

An APPROVED change can still be HIGH risk. Say what to watch after the merge in one note.

## Step 5: Post the review on the PR

Do this step only when the review is for a PR. Post one GitHub review that holds the summary, the verdict and the in-code comments together:

- **Body:** the report from Step 4.
- **Verdict:** `REQUEST_CHANGES` for CHANGES REQUESTED, `APPROVE` for APPROVED. If GitHub refuses the event (for example, the user is the PR author), post with `COMMENT` and keep the verdict line in the body.
- **In-code comments:** add one when a change points to a line inside the diff. Put it on that line (a line in the new file, `side: RIGHT`), and start it with the same tag as the change, for example `[Before merge · Comment rules]`. Use the same suggesting tone. Keep it to one or two sentences. GitHub accepts only lines inside a diff hunk. When the problem is on a line outside the hunks, put the comment on the nearest changed line that causes it, and name the real line. When one problem repeats on many lines, comment on one line and give the count. Do not add an in-code comment for a change that is not about a specific line (a missing test, an acceptance criterion).

```bash
gh api repos/<owner>/<repo>/pulls/<n>/reviews --method POST --input review.json
# review.json: {"commit_id": "<head sha>", "event": "REQUEST_CHANGES", "body": "<report>",
#   "comments": [{"path": "lib/runs.ts", "line": 728, "side": "RIGHT", "body": "**[Before merge · Comment rules]** ..."}]}
```

Get the head SHA with `gh pr view <n> --json headRefOid -q .headRefOid`. Write `review.json` in a temporary directory. After posting, give the user the review link.

After the report, offer to fix the required changes.
