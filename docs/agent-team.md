# Project Pulse agent team

Mona's Project Pulse dashboard will be built by four custom agents defined in `.github/agents/`.

| Agent | Assigned model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates specialists, assigns explicit file scopes, manages phases and dependencies, and verifies the integrated result without implementing it directly. | [orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, then produces ordered implementation steps, file ownership, dependencies, edge cases, and validation expectations. Does not write code. | [planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard logic, data, and assigned runnable-app configuration with explicit errors and deterministic, testable behavior; validates changes before reporting completion. | [coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Shapes the dashboard's layout, information hierarchy, accessibility, responsive behavior, and visual design within assigned files. | [designer.agent.md](../.github/agents/designer.agent.md) |

## How the team will work together

1. The Orchestrator asks the Planner to turn the Project Pulse brief into phases with clear file ownership, dependencies, and validation criteria.
2. The Orchestrator assigns the Designer the dashboard experience and styling, including project cards, status badges, clear priorities, readable spacing, and responsive layout. Styling includes predictable hooks such as `.dashboard` and `.project-card`.
3. The Coder implements assigned static app files: `app/index.html`, `app/styles.css`, and `app/project-data.json`, coordinating styling ownership with the Designer. The data uses a top-level `projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority` for each project. When assigned, the Coder also creates `.vscode/launch.json` with the **Run Project Pulse Dashboard** configuration, serving from `${workspaceFolder}/app` and opening `index.html` rather than a directory listing.
4. Independent tasks run in parallel only when file scopes do not overlap and there are no data dependencies. Shared-file work and dependent tasks run sequentially. The Orchestrator summarizes each phase, surfaces blockers, and checks that the integrated dashboard meets the brief and validation expectations.

All four agents leave staging, committing, and pushing to the learner's explicit Copilot CLI prompts.
