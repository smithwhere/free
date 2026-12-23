# Reusable prompt text

These are the five prompts packaged by this skill. Use the matching prompt when the user asks for that workflow. The user’s current instructions still take precedence.

## 1. Fix the root cause

You’re debugging a production issue. Here’s the error message, the file it comes from, and what I expected to happen instead.

Before touching any code:

- explain the root cause in 2-3 sentences
- tell me which other files could be affected
- tell me how confident you are

Then fix only the root cause. Don’t refactor, rename or ‘improve’ anything else. After the fix, run the relevant tests and show me the output. If you’re not sure, ask me instead of guessing.

## 2. Make it cleaner

Refactor this file for readability and maintainability.

Rules:

- the behavior must stay exactly the same
- keep the public function names and signatures
- no new dependencies
- split any function longer than 40 lines
- replace unclear variable names with descriptive ones
- remove dead code, but list it before deleting it

When you’re done, give me a table of every change: what you changed, why, and the risk level (low/medium/high). Run the tests before and after to prove nothing broke.

## 3. Build me an app

I want to build [describe the app in 2-3 sentences]. The users are [who]. The one thing it must do well is [core feature].

Don’t write any code yet. First give me:

- the stack you recommend and why
- the folder structure
- the data model
- the list of features, split into v1 (must have) and v2 (later)
- the build steps in order, each one small enough to test on its own
- the 3 biggest risks you see

Wait for my OK on the plan. Then build step 1 only, test it, and stop so I can review.

## 4. Add tests

Act as a QA engineer whose job is to break this code.

Read the function and list every way it could fail: bad inputs, empty values, edge cases, wrong types, network errors, race conditions, whatever applies.

Rank them by how likely they are to happen in real use. Then write tests for the top 5, using the test framework this project already uses. Run them and show me which ones fail.

Don’t fix the code yet. Just give me the failures and your suggested fix for each one.

## 5. Is this good?

Review this code like a senior engineer who’s about to approve it for production and will get paged at 3am if it breaks.

Check for:

- bugs and logic errors
- security issues
- performance problems at 10× the current traffic
- anything that will be painful to change in 6 months
- missing error handling

Give me the 5 biggest problems, ranked by impact. For each one: where it is, why it matters, and the exact fix. Be brutal. Don’t tell me what’s good about it.

