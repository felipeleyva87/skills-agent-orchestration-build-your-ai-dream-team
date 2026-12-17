# Project Pulse final handoff

Project Pulse is a static dashboard for Mona's team. It shows each project's name, owner, status, recent activity, priority and an optional summary as responsive cards. The team built it from the plan in `docs/project-pulse-plan.md`, and it renders 5 sample projects when served over http.

## Agent team and contributions

| Agent | Model | What it did in this project |
| --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Split the work into phases and delegated each one with an explicit file scope. Ran Coder and Designer in parallel on files that did not overlap, coordinated through the shared class-name and data contract in the plan. Ran the integration review and this final validation and handoff. |
| Planner | Claude Opus 5.5 (copilot) | Researched the repo and wrote `docs/project-pulse-plan.md`: file assignments, the shared Coder/Designer contract, phases, dependencies, edge cases, validation expectations and open questions. |
| Designer | Gemini 3.7 Flash (copilot) | Built `app/styles.css`: design tokens, a responsive grid, card styling, status badges with WCAG AA contrast and shape cues that don't rely on color, priority chips and card accent stripes, loading/empty/error message styles, focus outlines, and support for reduced motion and forced colors. |
| Coder | GPT-5.5 (copilot) | Built `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, then ran the validation checks before reporting. |

Agent definitions are in `.github/agents/`. The team roster is in `docs/agent-team.md`.

## Deliverables

| File | Description |
| --- | --- |
| `app/index.html` | The page, titled "Project Pulse". It links `styles.css`. An inline script fetches `project-data.json` and renders one `.project-card` per project using `textContent`/`createElement` only, so data can't inject markup. It has loading, empty and error states (with a hint for pages opened via `file://`) and maps unknown status or priority values to `*-unknown` classes. |
| `app/styles.css` | All visual design: `.dashboard` layout, an auto-fill grid with a single column at 600px or narrower, `.project-card` with `border-radius` and `box-shadow`, status and priority styles, and accessibility styles. No external fonts, frameworks or images. |
| `app/project-data.json` | Sample data with a top-level `projects` array of 5 projects. Together they cover all 5 statuses (On track, At risk, Blocked, Complete, Planning) and all 3 priorities (High, Medium, Low). One project has a long name, to test wrapping, and one has no `summary`. |
| `.vscode/launch.json` | Strict JSON launch configuration **Run Project Pulse Dashboard** (`node-terminal`). It runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app` and opens `http://localhost:%s/index.html` through `serverReadyAction`. |

## How to run

1. Open **Run and Debug** in VS Code, select **Run Project Pulse Dashboard** and start it.
2. If no browser tab opens, go to the **Ports** panel, open port 5500 and add `/index.html` to the URL.
3. To run it from a terminal instead: `cd app && python3 -m http.server 5500`, then open `http://localhost:5500/index.html`.

## Dashboard validation

All checks were run in the Codespace. None of them changed any app files.

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | PASS |
| `python3 -m json.tool .vscode/launch.json` | PASS (strict JSON) |
| `projects` is a non-empty list, and each project has non-empty string `name`, `owner`, `status`, `recentActivity`, `priority` | PASS (5 projects) |
| Launch fields: name `Run Project Pulse Dashboard`, command `python3 -m http.server 5500`, cwd `${workspaceFolder}/app`, uriFormat `http://localhost:%s/index.html` | PASS |
| `app/index.html` contains `<title>Project Pulse</title>`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` | PASS |
| `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and a responsive `@media (max-width: 600px)` rule | PASS |
| Every class used in `app/index.html` (26 classes, including all status, priority and `is-error` modifiers) has a selector in `app/styles.css` | PASS (none missing) |
| Served from `app/` on port 5500: `/index.html`, `/styles.css`, `/project-data.json` | PASS (HTTP 200 each). Served JSON is valid. |
| `/` on port 5500 | HTTP 200. It returns the Project Pulse page, not a directory listing. |
| Server stopped afterwards | PASS (port 5500 free, curl gets no connection) |
| Node 22 render check of the inline script against the served data (minimal DOM stub) | PASS: 5 `project-card` elements with the expected status and priority classes. Message: "Showing 5 projects." `project-summary` is left out when there is no summary. |
| `scripts/validate-exercise.sh` | 110 PASS, 2 FAIL. Both failures existed before this work and are outside its scope (see below). |

## Final handoff notes

### Current state

- The dashboard is complete and passes every dashboard check above.
- Git history so far: `6a6f079` (`docs/agent-team.md`), `b415b52` (plan, `docs/project-pulse-plan.md`), `96ca6f9` (dashboard: the `app/` files and `.vscode/launch.json`).
- This file, `docs/final-handoff.md`, is not committed yet. The learner stages, commits and pushes it through Copilot CLI.

### Known limitations and risks

- **No automated visual check in a browser.** Layout, contrast, responsiveness at 320px and 1024px, and the `file://` error message still need a manual look in a browser.
- **`openExternally` in Codespaces** depends on port forwarding. If no tab opens, use the Ports panel fallback.
- **Port 5500 already in use.** If another server is already running, `http.server` fails with "Address already in use." Stop the old server and launch again.
- **`scripts/validate-exercise.sh` failures (out of scope):** "Learner answer files are tracked in the template" (expected, because this repo now contains the learner's answers) and "README explains Project Pulse story" (`README.md` is read-only for this exercise).

### Suggested next steps (open questions from the plan)

1. Keep the `node-terminal` launch type, or switch to `debugpy` if the Python extension is available.
2. Decide whether `summary` should become a required field.
3. Confirm the status and priority labels with Mona's team, and whether a separate risk field is needed.
4. Consider header totals (for example "5 projects · 1 blocked"). These would need new contract classes.
5. Decide whether `recentActivity` stays free text or becomes date plus description.
6. Confirm that `openExternally` works in the learner's Codespace.
