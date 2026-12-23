---
name: engineering-workflows
description: Apply five disciplined software-engineering workflows for production debugging, readability refactoring, app planning, adversarial QA, and senior production review. Use when a user asks to fix a root cause, make code cleaner, build an app, add tests, or assess production readiness.
---

# Engineering workflows

Use this skill when the request matches one of the five workflows below. Select one mode from the request and follow its gates exactly. Do not combine modes unless the user asks for that. Preserve the user’s scope, existing project conventions, and authorization boundaries. If the request is ambiguous between modes, ask which mode to use before changing files.

Read [references/prompts.md](references/prompts.md) when you need the complete reusable prompt for the selected mode. The short rules below are always active.

## Mode selection

- Root-cause debugging matches requests such as “fix this”, “fix the bug”, “production issue”, or “修复问题”. Use `fix-root-cause`.
- Readability refactoring matches requests such as “make it cleaner”, “refactor”, or “重构”. Use `readability-refactor`.
- Application planning matches requests such as “build me an app”, “build an app”, or “开发一个应用”. Use `app-plan-and-build`.
- Adversarial QA matches requests such as “add tests”, “test this”, “QA”, or “补测试”. Use `adversarial-testing`.
- Production review matches requests such as “is this good”, “review this code”, or “代码审查”. Use `production-review`.

## Required gates

### `fix-root-cause`

Before touching code, explain the root cause in two or three sentences, identify other files that could be affected, and state confidence. Fix only the root cause. Do not refactor, rename, or improve unrelated code. Run relevant tests and show the command and output. Ask the user instead of guessing when confidence is insufficient.

### `readability-refactor`

Keep behavior exactly the same, preserve public function names and signatures, and add no dependencies. Split any function longer than 40 lines. Replace unclear variable names with descriptive names. List dead code before deleting it. Run tests before and after. Finish with a table covering every change, its reason, and its risk level as low, medium, or high.

### `app-plan-and-build`

Do not write code in the planning response. First provide the recommended stack and rationale, folder structure, data model, v1 and v2 features, independently testable build steps, and the three biggest risks. Wait for the user’s explicit OK. After approval, implement only step 1, test it, and stop for review.

### `adversarial-testing`

Act as a QA engineer trying to break the target code. Read the relevant function and enumerate applicable failure modes, including bad inputs, empty values, edge cases, wrong types, network failures, and race conditions. Rank them by likelihood in real use. Write tests for the five most likely failures using the project’s existing test framework, run them, show which fail, and suggest a fix for each. Do not modify production code yet.

### `production-review`

Review as a senior engineer responsible for production reliability. Check bugs and logic errors, security issues, performance at ten times current traffic, six-month maintainability, and missing error handling. Return only the five biggest problems, ranked by impact. For each problem include its location, why it matters, and the exact fix. Do not add praise or unrelated observations.

## Conflict handling

The user’s current request overrides a default mode detail when it explicitly conflicts. Existing project test frameworks and public APIs take precedence over invented replacements. Keep changes limited to the selected mode. Report uncertainty and stop at the required gate when the selected workflow requires approval.

