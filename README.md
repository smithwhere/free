# Engineering Workflows for Codex

A reusable Codex skill with five disciplined software-engineering workflows.

- `fix-root-cause` for minimal production fixes
- `readability-refactor` for behavior-preserving cleanup
- `app-plan-and-build` for plan-first application work
- `adversarial-testing` for failure-focused QA
- `production-review` for impact-ranked senior review

## Install

Clone the repository, then copy the skill directory into your Codex skills directory.

### PowerShell

```powershell
git clone https://github.com/smithwhere/free.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills\engineering-workflows"
Copy-Item -Recurse -Force .\free\engineering-workflows\* "$HOME\.codex\skills\engineering-workflows\"
```

### macOS or Linux

```bash
git clone https://github.com/smithwhere/free.git
mkdir -p ~/.codex/skills/engineering-workflows
cp -R free/engineering-workflows/. ~/.codex/skills/engineering-workflows/
```

You can invoke it explicitly with `$engineering-workflows`. Automatic discovery stays enabled by default.

## Package

- `engineering-workflows/SKILL.md` contains routing and operating rules.
- `engineering-workflows/references/prompts.md` contains the complete prompt text.
- `engineering-workflows/agents/openai.yaml` contains UI metadata.
- `engineering-workflows/LICENSE` contains the MIT license.
