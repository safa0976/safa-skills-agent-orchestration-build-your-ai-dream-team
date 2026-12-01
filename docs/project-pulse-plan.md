# Project Pulse implementation plan

## Goal and scope

Build a lightweight static dashboard that shows contributors active projects,
owners, current status, recent activity, priority or risk, and a short summary.
Use polished project cards, readable spacing, and status badges.

Requirements come from `.github/project-pulse-brief.md`, with agent coordination
defined in `docs/agent-team.md`. This document plans implementation only; it does
not implement the dashboard.

## Responsibilities and file assignments

| Agent | Assigned files | Responsibilities |
| --- | --- | --- |
| Planner | `docs/project-pulse-plan.md` | Define phases, dependencies, ownership, integration contracts, and validation expectations. |
| Designer | `app/styles.css` | Own responsive layout, visual hierarchy, typography, spacing, status and priority badges, accessibility, and stylesheet implementation. Specify markup hooks before coding and review the integrated UI. |
| Coder | `app/index.html` | Implement semantic markup, accessible state messages, data fetching, and project-card rendering using the agreed CSS hooks. Keep rendering JavaScript inline so no additional app file is required. |
| Coder | `app/project-data.json` | Supply representative fictional project data that follows the agreed data contract. |
| Coder | `.vscode/launch.json` | Add the **Run Project Pulse Dashboard** configuration, serving from `${workspaceFolder}/app` and opening `index.html`, not a directory listing. |
| Orchestrator | No implementation files | Freeze contracts, dispatch scoped tasks, resolve blockers, and verify integration. |

This explicitly assigns stylesheet editing to Designer; Coder must not edit that
file concurrently. Designer reports required HTML changes to Coder rather than
editing `app/index.html`. Staging, committing, and pushing remain with the learner.
Do not modify unrelated repository files or the existing `.vscode/tasks.json`.

## Contracts and proposed assumptions

The brief establishes the required fields but not their value vocabulary.
Before implementation, Designer and Coder confirm these proposed defaults:

- Data is a strict JSON object with a top-level `projects` array.
- Every project has nonempty string fields `name`, `owner`, `status`,
  `recentActivity`, and `priority`.
- Proposed statuses: `On track`, `At risk`, `Blocked`, and `Completed`.
  Proposed priorities: `High`, `Medium`, and `Low`.
- Add a `summary` string to every sample project to satisfy the brief's short
  contributor-friendly summary. The extra field is a proposed contract extension,
  not an existing required JSON key.
- Use four to six fictional projects covering all agreed status and priority
  values. `recentActivity` is human-readable text, avoiding date parsing.
- Convey active projects through explicit status labels; a separate count or
  filter is outside the initial scope.

Designer defines the following markup/style hooks before either agent edits
implementation files:

| Hook | Meaning |
| --- | --- |
| `.dashboard` | Main page container. |
| `.dashboard-header` | Title and introductory summary. |
| `.project-grid` | Responsive collection of project cards. |
| `.project-card` | Semantic article with a project heading. |
| `.project-card__owner`, `.project-card__summary`, `.project-card__activity` | Labelled project details. |
| `.badge` | Shared text-bearing badge styling. |
| `.badge--status-*`, `.badge--priority-*` | Explicit mappings for agreed values, plus an `unknown` appearance. |
| `.dashboard-message` | Loading, empty, and error messages. |

Coder uses explicit value-to-class mappings rather than injecting data into
markup or class names. Unknown status/priority strings remain visible as text,
receive neutral styling, and produce a diagnostic warning. Required-field
validation failures must not silently become plausible project data.

## Phases and dependencies

| Phase / task | Owner | Deliverable | Prerequisite |
| --- | --- | --- | --- |
| 1A: Agree presentation | Designer | Layout, hierarchy, CSS hooks, badge treatments, accessibility decisions. | Brief and this plan. |
| 1B: Agree data shape | Coder | Field types, sample value vocabulary, summary handling, failure behavior. | Brief and this plan. |
| 1C: Freeze integration contracts | Orchestrator | Reconciled data and markup/style contracts. | 1A and 1B. |
| 2A: Implement styling | Designer | `app/styles.css`. | 1C. |
| 2B: Implement sample data | Coder | `app/project-data.json`. | 1C. |
| 2C: Implement page and rendering | Coder | `app/index.html`. | 1C. |
| 2D: Configure local launch | Coder | `.vscode/launch.json`. | Confirmed app path and runtime command. |
| 3: Integrate and review | Coder and Designer, coordinated by Orchestrator | Working dashboard and scoped corrections. | 2A, 2B, 2C, and 2D. |
| 4: Validate and hand off | Orchestrator | Recorded check results and any explicit blockers. | Phase 3. |

### Parallel work decisions

1. Designer's initial presentation decisions and Coder's initial data-contract
   decisions may proceed in parallel; both must reconcile before contract freeze.
2. After contract freeze, Designer implements `app/styles.css` in parallel with
   Coder's data, HTML, and launch work. These are disjoint editing scopes.
3. Authoring HTML does not depend on finished sample data because the data shape
   is frozen. Runtime validation does depend on both files being present.
4. Launch configuration authoring is independent of page content. Its end-to-end
   verification waits for the app files. One Coder can complete assigned files
   sequentially; no extra agents are necessary to realize the parallel split.
5. Integration and final validation wait for all build tasks. Contract changes
   are coordinated first, then applied in the owning files sequentially. Never
   have two agents edit the same file at once.

## Implementation expectations

**Designer:** Use a responsive grid, readable typography, generous spacing,
`border-radius`, and `box-shadow` on cards. Show name first, then status/priority,
owner, summary, and activity. Provide text labels as well as color, adequate
contrast, visible keyboard focus where applicable, and wrapping for long text.
Respect reduced-motion preferences if motion is introduced.

**Coder:** Give the page `lang="en"`, charset and viewport metadata, and the exact
title and heading **Project Pulse**. Reference `styles.css` and fetch
`project-data.json` using relative URLs. Render one `.project-card` per project
and show `name`, `owner`, `status`, `recentActivity`, `priority`, and summary.
Build data-driven content using DOM APIs and `textContent`, not HTML interpolation.

Check HTTP response status and validate the JSON structure and required fields.
Show explicit loading, empty-array, and failure states. Announce loading/empty
states accessibly and use an alert for failures; log diagnostic details without
replacing a failed load with success-shaped sample data. Invalid project records
must be surfaced explicitly rather than silently omitted. A fetch failure should
explain how to start the dashboard through the launch configuration.

**Launch configuration:** Use strict JSON without comments. Configure the exact
name **Run Project Pulse Dashboard**, command `python3 -m http.server 5500`,
and working directory `${workspaceFolder}/app`. The Planner proposes VS Code's
built-in `node-terminal` launch type with `request: "launch"` and a
`serverReadyAction` that matches the server's reported port and opens
`http://localhost:%s/index.html`. Verify that readiness detection actually works
in the target Codespace before accepting the configuration.

The assumed runtime is the repository's Linux Codespace with `python3` available.
If Windows-host execution is also required, confirm interpreter availability
before choosing a portable alternative. Do not silently change the expected
Codespace launch command. An occupied port must fail visibly rather than opening
an unrelated service.

## Validation expectations and acceptance criteria

**Static checks**

- Confirm all four assigned implementation files exist and only scoped files
  changed.
- Run `python3 -m json.tool app/project-data.json` and
  `python3 -m json.tool .vscode/launch.json` in the Codespace.
- Validate the top-level `projects` array and every record's required fields,
  types, and agreed values; confirm representative status/priority coverage.
- Check HTML includes `Project Pulse`, `styles.css`, `project-data.json`,
  `project-card`, `status`, `recentActivity`, and `priority`.
- Check CSS includes `.dashboard`, `.project-card`, `border-radius`,
  `box-shadow`, and responsive layout rules.
- Check the named launch entry, app working directory, and explicit `index.html`
  browser target. Follow the repository's Step 3 workflow checks; do not treat
  source-string checks alone as proof that the page renders correctly.

**Runtime and visual checks**

- Launch **Run Project Pulse Dashboard** from VS Code. Confirm the server starts
  successfully and automatically opens the dashboard, not a directory listing.
- Confirm successful HTML, CSS, and JSON requests, with no unexpected console
  errors. Card count must match the JSON project count, and all required details
  and summaries must be visible.
- Review around 375px, 768px, and 1280px widths. Cards must reflow without
  horizontal scrolling, clipping, or unreadable long names/activity text.
- Review heading structure, accessible messages, text-bearing status/priority
  badges, keyboard behavior, and visible focus for any interactive controls.
  Verify WCAG AA text contrast (4.5:1 for normal text).
- Exercise empty data, failed HTTP requests, malformed JSON, missing required
  fields, and unknown status/priority strings. Verify explicit messages or
  diagnostics according to the agreed contract.
- Include HTML-like text in a temporary data fixture and confirm it is displayed
  literally, not interpreted as markup.
- Restore temporary fixtures and stop the test server after checks. Report
  commands run, observed outcomes, and any unverified environment-specific check.

Acceptance requires passing structural checks and actual browser validation,
including the VS Code launch behavior. Do not claim completion based only on
file existence or passing JSON parsing.
