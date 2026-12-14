# Agentic Readiness

The release workflow of [Nistapp/codebase-agentic-readiness-framework](https://github.com/Nistapp/codebase-agentic-readiness-framework) generates this repository. Do not edit it by hand: each release replaces it whole. Send a change to the source repository.

Audit how ready a codebase is for AI coding agents, then close the findings step by step, with the agentic-readiness-audit and agentic-readiness-implement skills. This tree is release v0.5.2.

[![skills.sh](https://skills.sh/b/Nistapp/agentic-readiness-skills)](https://skills.sh/Nistapp/agentic-readiness-skills)

## The skills

- `agentic-readiness-audit`: Audit a repository for agentic readiness against the framework's Phase-1 requirements.
- `agentic-readiness-implement`: Close the confirmed findings of a final agentic-readiness audit report in the audited repository, one theme at a time, on a branch per theme that becomes a pull request into the repository's integration branch.

Each skill runs alone, from its own folder under `skills/`. Install both from the same release.

## Prerequisites

- Python 3.11 or newer, as `python3`.
- git.

## Install

Run the command for your harness. Each one installs both skills.

| Harness | Command | Status |
| --- | --- | --- |
| Claude Code 2.1.292 or newer, one step | `claude plugin install agentic-readiness --marketplace Nistapp/agentic-readiness-skills` | checked |
| Claude Code, two steps | `claude plugin marketplace add Nistapp/agentic-readiness-skills`, then `claude plugin install agentic-readiness@nistapp` | checked |
| GitHub CLI 2.90.0 or newer (`gh skill`, public preview) | `gh skill install Nistapp/agentic-readiness-skills --all --pin v0.5.2 --agent claude-code --scope user` | not yet run |
| `npx skills` (Node 22.20 or newer) | `npx skills add Nistapp/agentic-readiness-skills@v0.5.2 --skill '*' -g -a claude-code -y` | not yet run |
| GitHub Copilot CLI | `copilot plugin install Nistapp/agentic-readiness-skills` | checked |
| Gemini CLI, as an extension | `gemini extensions install https://github.com/Nistapp/agentic-readiness-skills --ref v0.5.2` | checked |
| Gemini CLI, as skills | `gemini skills install https://github.com/Nistapp/agentic-readiness-skills.git --path skills` | checked |
| Codex, as a plugin | `codex plugin marketplace add Nistapp/agentic-readiness-skills --ref v0.5.2`, then `codex plugin add agentic-readiness@nistapp` | not yet run |
| Codex, as skills | `gh skill install Nistapp/agentic-readiness-skills --all --pin v0.5.2 --agent codex --scope user` or `npx skills add Nistapp/agentic-readiness-skills@v0.5.2 --skill '*' -g -a codex -y` | not yet run |
| Cursor | `gh skill install Nistapp/agentic-readiness-skills --all --pin v0.5.2 --agent cursor --scope user` or `npx skills add Nistapp/agentic-readiness-skills@v0.5.2 --skill '*' -g -a cursor -y` | not yet run |
| opencode | `gh skill install Nistapp/agentic-readiness-skills --all --pin v0.5.2 --agent opencode --scope user` or `npx skills add Nistapp/agentic-readiness-skills@v0.5.2 --skill '*' -g -a opencode -y` | not yet run |

"Checked" means the command is in the harness's own docs. "Not yet run" means each flag is documented, but nobody has run this combination yet.

- Claude Code installs the plugin `agentic-readiness` at user scope by default. To pin this release, add the marketplace as `Nistapp/agentic-readiness-skills#v0.5.2`. Its skills are `/agentic-readiness:<skill name>`.
- `gh skill` and `npx skills` serve other agents too: replace `claude-code` with `codex`, `cursor`, `gemini-cli`, `opencode` or `github-copilot`.
- `gemini extensions install` pins this release with `--ref`. `gemini skills install` cannot pin a tag: it installs from the default branch.
- Codex reads this tree's plugin manifests, but nobody has confirmed that its plugin install works end to end. Until then, the skills row is the safe path for Codex.
- Cursor and opencode have no confirmed one-line install of their own. Install through `gh skill` or `npx skills`.

## Licence

The skills are licensed AGPL-3.0-or-later (see `LICENSE`). Install them at user scope or as a plugin. Do not commit them into a proprietary repository.
