# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project's name, owner, status, recent activity and priority as polished, responsive cards. A VS Code launch configuration named **Run Project Pulse Dashboard** serves the `app/` directory and opens `index.html`, so learners see the dashboard instead of a directory listing.

This plan is based on these repository files:

- `README.md`
- `docs/agent-team.md`
- `.github/project-pulse-brief.md`
- All four agent definitions in `.github/agents/`
- `.github/steps/2-step.md`, `3-step.md` and `4-step.md`
- The Step 2 and Step 3 checks in `.github/workflows/`
- `scripts/validate-exercise.sh`
- `.devcontainer/devcontainer.json`

Facts from the repository that shape this plan:

- **The app files don't exist yet.** `app/` is empty and `.vscode/` only has `tasks.json`. All four deliverables are new files.
- **No build tools or frameworks.** The app is plain HTML, CSS and JSON, with a small inline `<script>` in `app/index.html`. There is no `package.json`, and the plan doesn't add one.
- **The Python VS Code extension is not installed** in the dev container. Only the Copilot and GitHub Actions extensions are listed. The launch configuration should therefore use the built-in `node-terminal` launch type to run `python3 -m http.server 5500`. The `debugpy` type would need the missing extension. `python3` is available in the `universal:2` image.
- **Ownership:** Coder owns three files and Designer owns one. Designer also defines the markup contract below, which Coder must follow in `app/index.html`. Because the contract is fixed up front, both can work at the same time without touching the same files.
- **Git:** no agent stages, commits or pushes. The learner does all git operations through Copilot CLI prompts.

## File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | **Coder** | Page structure with the exact title "Project Pulse". Links `styles.css` and loads `project-data.json` with `fetch`. An inline script renders one `.project-card` per project, showing `status`, `recentActivity` and `priority`. Also shows loading, empty and error states. |
| `app/styles.css` | **Designer** | All visual design: the `.dashboard` layout and responsive grid, `.project-card` styling (including `border-radius` and `box-shadow`), status badges, priority treatment, typography, contrast and focus styles. |
| `app/project-data.json` | **Coder** | Sample data with a top-level `projects` array. Each project has `name`, `owner`, `status`, `recentActivity` and `priority`, plus an optional `summary`. |
| `.vscode/launch.json` | **Coder** | A strict JSON launch configuration (no comments) named **Run Project Pulse Dashboard**. It runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app` and opens `http://localhost:%s/index.html` through `serverReadyAction`. |

**Files no agent may modify:** `.vscode/tasks.json`, `.devcontainer/**`, `.github/**`, `scripts/**`, `README.md` and `docs/agent-team.md`.

`docs/project-pulse-plan.md` (this plan) is saved by the Orchestrator flow in Step 2. `docs/final-handoff.md` belongs to Step 4 and is out of scope here.

## Designer responsibilities

The **Designer** owns `app/styles.css` only.

1. **Layout**
   - `.dashboard` is the page container: centered, with a max width of about 1200px and comfortable padding.
   - `.dashboard-header` contains the "Project Pulse" title, a short subtitle and an optional summary line.
   - `.project-grid` uses CSS grid: `repeat(auto-fill, minmax(280px, 1fr))` with a 1rem to 1.5rem gap. This gives one column on phones and several on wider screens without extra breakpoints. Add a breakpoint at about 600px to tighten padding and font sizes.
2. **Project cards (`.project-card`)**
   - Rounded corners (`border-radius`), a soft `box-shadow`, a light or white card background against a subtle page background, and internal padding.
   - A clear hierarchy inside each card: name first, then the owner, then the status badge and priority, then recent activity and summary.
   - An optional hover or focus-within lift, such as a stronger shadow. Wrap any motion in `@media (prefers-reduced-motion: reduce)` so it can be disabled.
3. **Status badges (`.status-badge`)**
   - Pill shape with modifier classes from the contract: `.status-on-track`, `.status-at-risk`, `.status-blocked`, `.status-complete`, `.status-planning`.
   - A neutral `.status-unknown` fallback.
   - Text contrast must meet WCAG AA (at least 4.5:1). Badges always include the text label, so meaning never depends on color alone.
4. **Priority treatment (`.priority`)**
   - Modifiers `.priority-high`, `.priority-medium`, `.priority-low` and a neutral `.priority-unknown`.
   - For example, a colored left border on the card or a labeled chip. It must be readable without color.
5. **States**
   - Style `.dashboard-message` for loading, empty and error messages. `.dashboard-message.is-error` must be clearly visible but not alarming.
6. **Typography and accessibility**
   - Use a system font stack and a base size of at least 16px.
   - Long names and activity text must wrap with `overflow-wrap: anywhere` rather than overflow the card.
   - Provide visible `:focus-visible` outlines.
7. **No dependencies:** no external fonts, frameworks or images.
8. **Report back** with design decisions, the contrast pairs used, and the tradeoffs made.

## Coder responsibilities

The **Coder** owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.

### `app/index.html`

- Use `<!DOCTYPE html>` with `lang="en"`, meta charset and viewport tags, `<title>Project Pulse</title>` and `<link rel="stylesheet" href="styles.css">`.
- Body structure:
  - `<main class="dashboard">`
  - A header containing `<h1>Project Pulse</h1>`
  - A status region, `<p class="dashboard-message" role="status" aria-live="polite">`
  - A grid, `<section class="project-grid" aria-label="Projects">`
- The inline script calls `fetch("project-data.json")`, checks `response.ok`, parses the JSON and checks that `data.projects` is an array. It then renders one `<article class="project-card">` per project, following the contract.
- Set all data values with `textContent` or `createElement`, never `innerHTML`, so data cannot inject markup.
- Turn status and priority values into class names using the rules in the shared contract, with `unknown` as the fallback.
- Show clear loading, empty and error messages in `.dashboard-message`. The error message should suggest using **Run Project Pulse Dashboard** if the page was opened with `file://`.
- The field names `status`, `recentActivity` and `priority` must appear literally in the script, because the Step 3 workflow looks for them in `app/index.html`.

### `app/project-data.json`

- Strict JSON with a top-level `{ "projects": [ ... ] }`.
- Include 4–6 realistic projects that together cover every status value and every priority value in the contract.
- At least one project should have a long name, to exercise text wrapping.

### `.vscode/launch.json`

Strict JSON with no comments or trailing commas, shaped like this:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html"
      }
    }
  ]
}
```

### Validation and reporting

- Run the validation checks below before reporting completion.
- Report what changed, what was validated and any remaining risk.

## Shared contract between Coder and Designer

Both agents work only from this contract, so they can run at the same time.

### Data schema (`app/project-data.json`)

```json
{
  "projects": [
    {
      "name": "string (required)",
      "owner": "string (required)",
      "status": "On track | At risk | Blocked | Complete | Planning",
      "recentActivity": "string (required, short sentence)",
      "priority": "High | Medium | Low",
      "summary": "string (optional, contributor-friendly one-liner)"
    }
  ]
}
```

- **Required on every project:** `name`, `owner`, `status`, `recentActivity`, `priority`.
- **Optional:** `summary`.
- **Turning values into class names:** lowercase the value, trim it, and replace spaces with hyphens. For example, "On track" becomes `status-on-track` and "High" becomes `priority-high`.
- **Fallbacks:** any value not in the allowed list maps to `status-unknown` or `priority-unknown`. The original text is still displayed.

### Markup and class-name contract (`app/index.html`, consumed by `app/styles.css`)

```html
<main class="dashboard">
  <header class="dashboard-header">
    <h1 class="dashboard-title">Project Pulse</h1>
    <p class="dashboard-subtitle">…</p>
  </header>
  <p class="dashboard-message" role="status" aria-live="polite"></p>
  <!-- error state adds .is-error to .dashboard-message -->
  <section class="project-grid" aria-label="Projects">
    <article class="project-card priority-{high|medium|low|unknown}">
      <h2 class="project-name">…</h2>
      <p class="project-owner"><span class="field-label">Owner</span> …</p>
      <div class="project-meta">
        <span class="status-badge status-{on-track|at-risk|blocked|complete|planning|unknown}">…</span>
        <span class="priority priority-{high|medium|low|unknown}">
          <span class="field-label">Priority</span> …
        </span>
      </div>
      <p class="project-activity"><span class="field-label">Recent activity</span> …</p>
      <p class="project-summary">…</p> <!-- only if summary present -->
    </article>
  </section>
</main>
```

- `.dashboard` and `.project-card` are required CSS hooks. Both exact selectors must appear in `app/styles.css`.
- Coder must not add inline styles. Designer must not rely on any class missing from this contract. If either agent needs a new hook, it goes back through the Orchestrator.

## Ordered implementation steps / phases

| Phase | Step | Owner | Files | Output |
| --- | --- | --- | --- | --- |
| 0 | Confirm the plan and contract | Orchestrator | none | Contract accepted, and each specialist is given its file scope |
| 1A | Build the data file | Coder | `app/project-data.json` | Valid JSON that follows the schema |
| 1B | Build the launch configuration | Coder | `.vscode/launch.json` | Strict JSON launch configuration |
| 1C | Build the page and rendering script | Coder | `app/index.html` | Cards rendered from data, plus loading, empty and error states |
| 1D | Build the stylesheet | Designer | `app/styles.css` | Polished, responsive styling for every contract class |
| 2 | Integration review | Orchestrator, then Designer for a design review | read-only | Confirm every class used in the HTML is styled and every status and priority looks right. Any fixes go back to the file's owner. |
| 3 | Validation | Coder (commands), Orchestrator (sign-off) | read-only, plus fixes by the owner | All checks in the validation section pass |
| 4 | Report | Orchestrator | none | A summary for the learner. The learner then stages, commits and pushes. |

Coder steps 1A–1C are one Coder task. 1A comes first so 1C can be tested against real data.

## Dependencies between steps

- **Phase 0 comes before everything.** The shared contract must be fixed before 1C and 1D start.
- **1C depends on 1A** for end-to-end testing. The code can be written from the schema alone.
- **1B is independent** of the other files. It only assumes `app/index.html` will exist at runtime.
- **1D depends only on the contract**, not on Coder's output.
- **Phase 2 depends on 1A–1D** all being finished.
- **Phase 3 depends on Phase 2**, including any fixes it produces.
- **Phase 4 depends on Phase 3** passing.

## Parallel work decisions

**Runs in parallel: Coder (1A–1C) and Designer (1D).**

- Their file scopes don't overlap. Coder has `app/index.html`, `app/project-data.json` and `.vscode/launch.json`; Designer has `app/styles.css`.
- The only link between them is the class-name and data contract, which is fixed in Phase 0. That removes the data dependency.

**Runs sequentially within the Coder's task: 1A, then 1C, with 1B at any point.**

- These are the same agent's files. 1C is tested against 1A's data.

**Runs sequentially: Phase 2 integration.**

- It needs both outputs together. Fixes are made by the file's owner, one file at a time, so two agents never edit the same file.

**Runs sequentially: Phase 3 validation.**

- It needs the final, integrated files.

**Not allowed:**

- Designer editing `app/index.html`, or Coder editing `app/styles.css`. Markup changes Designer wants go to Coder through the Orchestrator.

## Edge cases

1. **Page opened with `file://`.** Most browsers block `fetch` for local files. Show the `.is-error` message, which tells the user to use **Run Project Pulse Dashboard** (served over http). There is no inline data fallback, so `project-data.json` stays the single source of truth.
2. **Fetch failures.** These include a non-OK HTTP response (such as a 404), invalid JSON, or a missing or non-array `projects`. Show a specific error message, log the details with `console.error`, and render no cards.
3. **Empty `projects` array.** Show a friendly "No projects to show yet" message rather than a blank grid.
4. **Unknown status or priority value.** Use the `*-unknown` classes for neutral styling and still display the raw text.
5. **Missing or empty required field.** Show "Not specified" (Coder) and use the neutral `*-unknown` class for status or priority. One bad record must not stop the other cards from rendering.
6. **Missing `summary`.** Leave out the `.project-summary` element entirely.
7. **Long names, owners or activity text.** These must wrap without breaking the layout. Optionally clamp activity text to a few lines (Designer).
8. **Non-string values,** such as a number for `priority`. Convert to a string before normalizing.
9. **HTML in data values.** Render as text with `textContent`, never `innerHTML`.
10. **Port 5500 already in use.** `http.server` fails with "Address already in use." Stop any earlier server before launching again. The port stays fixed on purpose, for predictable behavior.
11. **Directory listing instead of the dashboard.** This happens if `cwd` isn't `${workspaceFolder}/app` or the URL leaves out `index.html`. Both values are fixed in the contract.
12. **Port forwarding in Codespaces.** `openExternally` on `localhost:5500` relies on Codespaces port forwarding. If the browser doesn't open, the user opens port 5500 from the Ports panel and goes to `/index.html`.
13. **Narrow and wide viewports.** Use one column below about 600px, with no horizontal scrolling at 320px wide.
14. **Many projects (20 or more).** The grid wraps naturally, with no fixed heights that would clip content.

## Validation expectations

### File and JSON checks (Coder runs, Orchestrator confirms)

- Both of these commands exit 0:
  - `python3 -m json.tool app/project-data.json >/dev/null`
  - `python3 -m json.tool .vscode/launch.json >/dev/null`
- `.vscode/launch.json` has no comments or trailing commas. Passing `json.tool` proves this.
- The `projects` check: a small `python3 -c` script confirms the data is a dict, `projects` is a non-empty list, and every item has `name`, `owner`, `status`, `recentActivity` and `priority` as non-empty strings.

### Launch configuration fields

- `name` is exactly `Run Project Pulse Dashboard`.
- `cwd` is `${workspaceFolder}/app`.
- `command` is `python3 -m http.server 5500`.
- `serverReadyAction.uriFormat` is `http://localhost:%s/index.html`.
- The `pattern` captures the port.

### Phrases the Step 3 workflow checks for

- **In `app/index.html`:** `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- **In `app/styles.css`:** `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- **In `app/project-data.json`:** `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- **In `.vscode/launch.json`:** `Run Project Pulse Dashboard`, `index.html`.

### Runtime render check

- Run `cd app && python3 -m http.server 5500`. Then `curl -s http://localhost:5500/index.html` should return the page, and `curl -s http://localhost:5500/project-data.json` should return valid JSON.
- In a browser, the page shows one `.project-card` for each project in the data, and no directory listing.
- Stop the server afterwards.
- Manual launch check (learner): Run and Debug → **Run Project Pulse Dashboard** opens `/index.html` with the cards visible.

### Contract check

- Every class used in `app/index.html` has a rule in `app/styles.css`.
- Every status and priority value in the data, plus the unknown fallbacks, has a style.

### Edge-case spot checks

These can be done temporarily in DevTools or with a local copy. The committed data file must not be changed for this.

- An empty array shows the empty message.
- A bad status value shows the neutral badge.
- Opening `index.html` with `file://` shows the error message.

### Responsive and accessibility checks

- No horizontal scrolling at 320px.
- Multiple columns at 1024px or wider.
- Badge and text contrast at least 4.5:1.
- Status and priority are readable without color.
- `:focus-visible` outlines show.
- There is exactly one `<h1>`, and project names use `<h2>`.
- The `lang` attribute is set and the status region uses `aria-live`.

### Scope and git checks

- `git status` shows only the four deliverable files changed or added (plus `docs/project-pulse-plan.md` from Step 2).
- No agent staged, committed or pushed anything.

## Open questions

1. **Launch type.** This plan uses `node-terminal` because the dev container has no Python extension. If the learner's environment has the Python extension, `debugpy` with `"module": "http.server"` would also work. Should we stay with `node-terminal` for predictability? (Recommended.)
2. **`summary` field.** The brief asks for a "short contributor-friendly summary", but the required field list doesn't include it. The plan treats `summary` as optional but strongly recommended in the sample data. Should it be required?
3. **Status and priority vocabulary.** "On track / At risk / Blocked / Complete / Planning" and "High / Medium / Low" are proposed defaults, not taken from the brief. Does Mona's team use different labels, or a separate "risk" field?
4. **Header summary counts.** Should the header show totals such as "5 projects · 1 blocked"? It is optional, and if added it needs new contract classes (for example `.dashboard-stats`) agreed before Phase 1.
5. **`recentActivity` format.** Should it stay free text, or become a date plus description so it can be sorted and shown as relative time ("2 days ago")? The plan keeps free text to avoid problems with dates and time zones.
6. **Opening the browser in Codespaces.** `openExternally` usually works through port forwarding, but this hasn't been confirmed for this learner's Codespace. If it fails, the fallback is the Ports panel.
