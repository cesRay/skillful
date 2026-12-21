---
name: code-review
description: Reviews the changes for one ticket in a fast-moving codebase, aiming at zero new tech debt without holding PRs open. Checks that the new code is clean and readable, that comments are short, that every acceptance criterion of the ticket is met, that fallbacks and error handling exist where needed, that the change introduces no bugs and no unmarked debt, and that tests cover it when the project already has a test tool. Writes the review as one colleague to another and shows it as a draft before posting. Use when the user asks to review a ticket, a PR or a branch against its ticket, for example "review ticket #123", "code review this PR", "does this branch meet the AC".
---

# Code Review

Review the code that one ticket introduces. The team moves fast. The review has two goals that pull against each other, and must meet both:

- **Zero new tech debt.** The PR leaves no debt that nobody can see. Each piece of debt is fixed now, or marked in the code so it comes back at the right time.
- **No PR stays open long.** Every finding comes with a way out the author can take in minutes, and the bar does not move between rounds.

## Principles

- **Review the diff, not the codebase.** Existing code is the baseline. Do not ask for refactors outside the ticket scope. Flag existing code only when the change makes it worse.
- **Debt is fixed or marked, never silent.** Debt the diff adds or leaves (area 7) is a **blocker** until it is fixed or marked. A marker is enough to approve. Fixing everything is not the goal; nothing hidden is.
- **Few findings, each actionable.** Every finding names a file and line, says what is wrong, and says what to do. If a finding has no clear fix, drop it.
- **Two severities only.** A **blocker** must be fixed before merge. A **nit** is optional: a matter of taste that leaves the code correct, readable and free of debt either way. When you can show that something behaves wrongly, it is a blocker, however small. When it will cost someone time later, it is debt, not a nit. **At most three nits per review**; drop the weakest.
- **Match the surrounding style.** Do not impose patterns the project does not use (layers, abstractions, test frameworks, lint rules). Follow the project's own rules (CLAUDE.md, contributing docs) where they are stricter than this skill.
- **Do not change code.** Do not edit code or push. Post nothing on GitHub until the user has seen the draft and said yes (Step 5).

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

## Step 3: Review the seven areas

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
- **Tracker references are light.** An issue or PR number (`#123`, `GH-123`), a GitHub URL or a commit SHA in a comment is a **nit**, never a blocker. Mention it once for the whole PR, not per line. Do not flag it at all when the file already uses that style, or when it is in a test name rather than a comment.
- **No pointers instead of reasons** ("see docs", "per the spec", "as discussed in the ticket"). The comment must say the reason itself. Nit.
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

Any AC that is partial or not met is a **blocker**. Also flag behaviour the diff adds that no AC asks for, as a question, so the author can confirm it is intended.

### 4. Fallbacks and error handling

Look at the places where the new code can fail: network and API calls, file and database access, parsing of external input, user input, values that can be null or empty, third-party responses.

Flag:

- An operation that can fail with no handling, where a failure would crash the app or corrupt data. **Blocker** on a critical path. Elsewhere it is debt (area 7): handle it or mark it.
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

A bug is a **blocker** when you can name the input or steps that trigger it, even if its effect is small. Never list a bug you can trigger as optional. If you suspect a bug but cannot show how to trigger it, do not call it a bug: ask the author to check it, as a question, and state what to check.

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
- If the tool is installed but the area of the code has no tests yet, ask for a test only when it is practical to write one with the existing setup. Otherwise ask for a debt marker (area 7).

### 7. Tech debt

Debt is anything in the diff that works today but will cost someone time later. Look for:

- A workaround, a shortcut or a hard-coded value that stands in for the real solution.
- A known gap: a case the code does not handle yet, a feature left half done, a "for now" in the PR description or a comment.
- A contract that depends on the caller doing the right thing, with nothing to enforce it or catch the mistake.
- Code and its docs, spec or comments that now disagree.
- Duplication of logic that already exists elsewhere in the codebase.
- A follow-up promised in the PR or the ticket ("next PR", "later") with no issue.
- A suppression (`noqa`, `eslint-disable`, `@ts-ignore`, `pragma: no cover`, a skipped test) with no reason beside it.

Each one is a **blocker** until it is either:

- **Fixed** in this PR, when the fix is small, or
- **Marked**: a marker in the code at the place of the debt, in the project's format (see its CLAUDE.md, for example `TODO(re-evaluate when <trigger>): <action>`), plus an issue when the work is bigger than the marker can say. With no project format, use `TODO(<trigger>): <action>`. A TODO with no trigger or no action does not count.

Write the exact marker line in the finding, so the author can paste it. Prefer the marker when the fix would grow the PR or needs a decision the author cannot take alone.

## Step 4: Write the review

Write the review the way one senior colleague writes to another: direct, specific and warm. It reads like a person who read the code closely, not like a form. Plain English for an international team: most readers are not native English speakers.

### How each finding reads

- **Problem, evidence, fix.** Say what is wrong at `path/file.ts:42`, show how you know, then say what to do. Example: "A crash between `groups.answer` (`:373`) and `set_cap` loses the cap raise. I reproduced it: the retry left the cap at 20, not 35. Key the raise by the group so a retry runs it again."
- **Show the evidence.** Cite the spec or doc line it breaks (`docs/specs/jobs.md:11`), the caller it breaks, or the run you did ("I ran this at this head: …"). A bug you reproduced says so.
- **Give the way out.** One fix, or two options when the author may know something you do not. For debt, write the exact marker line. For a fix of a few lines inside the diff, use a GitHub `suggestion` block in the in-code comment, so the author applies it in one click.
- **Ask direct, plain requests.** "Please route it through `start_job`." "Could we key it by `(org, taxonomy)`?" Ask a question instead when the author may know a reason you do not. No bare orders in a cold tone, no hedging paragraphs.
- **Nits start with "Nit:"** and are one sentence each.
- One or two sentences per finding. More only when the evidence needs it.

### The review body

1. **First line: the verdict and what is left, in plain words.** "Requesting changes, two small things." or "Approving." Then one line of what you read and ran: "Read at `4c57954c` against #602; ran the console stories."
2. **One sentence of specific thanks** when something in the PR is well done: name it ("The compare-and-set writes and their race tests are exactly the pattern we want"). Never generic praise. Skip it when there is nothing specific to say.
3. **The findings,** blockers first, as a short numbered list. Then the nits, if any.
4. **Last line: what gets this approved.** "With those two, this is fine to merge." or "After that I'll approve." Mention CI noise that does not count, if any ("`cerebe/critic` is the billing check and doesn't count").

Keep the body **under 250 words**. Put line-level detail in the in-code comments, not in the body. Do not report what you checked and found fine. Do not use headings, tags in brackets or a risk line in the posted text.

### Round 2 and later

Count the earlier reviews by the user on this PR (`gh pr view <n> --json reviews,comments`). From the second round:

- Open with the earlier findings, each with its status at the new head SHA: **addressed**, **partly** (say what is still open) or **not addressed**. Example: "I checked my three requests from 19 Dec at `acf92bb1`:"
- **The bar does not move.** Add a new finding only on code changed since the last round, or for a bug you can trigger. Do not raise on round 2 a point you could have raised on round 1.
- When all earlier blockers are addressed and nothing new blocks, approve, even with nits open.

### Verdict

- **Approve**: no blockers. Every piece of debt is fixed or marked. Nits may stay open.
- **Request changes**: at least one blocker: a bug, an unmet AC, a missing test, missing error handling on a critical path, a security problem, or unmarked debt.

### Risk (for the user only)

Rate the risk of merging the change as it is now. Tell the user in the terminal; do not put it in the posted review.

- **Low**: small, isolated, easy to undo. Does not touch data, money, authentication or shared code.
- **Medium**: shared code with several callers, a user flow, an external API, or code with no tests around it.
- **High**: authentication, permissions, payments, personal data, schema or migrations, data writes that are hard to undo, or a large change with no tests.

## Step 5: Show the draft, then post

**Never post before the user says yes.** First show the user, in the terminal:

- The verdict and the risk, in one line each, with one line on why.
- The review body, ready to read as it will appear on GitHub.
- Each in-code comment with its `path:line`.

Then ask: "Post it as <Approve | Request changes>?" Change the draft as the user asks, and show it again in full.

On a yes, post one GitHub review that holds the body, the verdict and the in-code comments together:

- **Event:** `APPROVE` or `REQUEST_CHANGES`. If GitHub refuses it (for example, the user is the PR author), post with `COMMENT` and keep the verdict in the first line.
- **In-code comments:** one per finding that points to a line inside the diff, on that line (`side: RIGHT`). GitHub accepts only lines inside a diff hunk. When the problem is on a line outside the hunks, comment on the nearest changed line that causes it, and name the real line. When one problem repeats on many lines, comment on one and give the count.

```bash
gh api repos/<owner>/<repo>/pulls/<n>/reviews --method POST --input review.json
# review.json: {"commit_id": "<head sha>", "event": "REQUEST_CHANGES", "body": "<review>",
#   "comments": [{"path": "lib/runs.ts", "line": 728, "side": "RIGHT", "body": "..."}]}
```

Get the head SHA with `gh pr view <n> --json headRefOid -q .headRefOid`. Write `review.json` in a temporary directory. After posting, give the user the review link.
