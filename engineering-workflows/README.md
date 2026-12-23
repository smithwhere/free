# Engineering Workflows skill

This repository packages a Codex skill for five repeatable software-engineering workflows.

- `fix-root-cause` for minimal production fixes
- `readability-refactor` for behavior-preserving cleanup
- `app-plan-and-build` for plan-first application work
- `adversarial-testing` for failure-focused QA
- `production-review` for impact-ranked senior review

## Install on Codex

Clone this repository, then copy the `engineering-workflows` directory into your Codex skills directory.

PowerShell

```powershell
git clone https://github.com/smithwhere/free.git
New-Item -ItemType Directory -Force "$HOME\\.codex\\skills\\engineering-workflows"
Copy-Item -Recurse -Force .\\free\\engineering-workflows\\* "$HOME\\.codex\\skills\\engineering-workflows\\"
```

macOS or Linux

```bash
git clone https://github.com/smithwhere/free.git
mkdir -p ~/.codex/skills/engineering-workflows
cp -R free/engineering-workflows/. ~/.codex/skills/engineering-workflows/
```

Restart Codex if the skill does not appear immediately. The skill remains implicitly discoverable by default. You can also invoke it explicitly with `$engineering-workflows`.

## Contents

- `engineering-workflows/SKILL.md` contains routing and operating rules.
- `engineering-workflows/references/prompts.md` contains the complete reusable prompt text.
- `engineering-workflows/agents/openai.yaml` contains optional UI metadata.

## License

MIT

