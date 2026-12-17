# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents that build Mona's Project Pulse dashboard. All agent definitions live in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the request into phases, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns ordered steps, file assignments, dependencies, edge cases, and validation expectations. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements logic and fixes bugs within the assigned files, including runnable-app support such as `.vscode/launch.json` (`cwd` of `${workspaceFolder}/app`, opening `index.html`). Validates before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, information hierarchy, and styling: project cards, status badges, priority treatment, responsive layout, and CSS hooks like `.dashboard` and `.project-card`. | `.github/agents/designer.agent.md` |

## How the team works together

1. I give the Orchestrator the Project Pulse request from Copilot CLI.
1. The Orchestrator asks the Planner for a plan with ordered steps, file assignments, and dependencies.
1. The Orchestrator turns the plan into phases and gives the Coder and Designer explicit file scopes. They run in parallel only when their files don't overlap; otherwise sequentially.
1. The Coder builds the dashboard logic and run support. The Designer makes it a polished, accessible, responsive dashboard.
1. The Orchestrator checks that the pieces fit together, reports progress after each phase, and surfaces any blockers.

All agents are told not to stage, commit, or push; I control git through Copilot CLI prompts.
