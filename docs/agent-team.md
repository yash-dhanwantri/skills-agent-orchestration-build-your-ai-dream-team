# Agent team

We will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
|---|---|---|---|
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates specialists, assigns file scopes, sequences dependent tasks, and verifies integration without implementing code. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and produces implementation plans with file assignments, dependencies, risks, and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements dashboard logic and assigned runnable-app configuration, follows repository patterns, and validates changes. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Creates polished, accessible, responsive dashboard styling, project cards, status badges, and clear information hierarchy. | `.github/agents/designer.agent.md` |

The Orchestrator requests a plan first, then delegates work in phases. Tasks run in parallel only when file scopes do not overlap and there are no data dependencies. Each specialist stays within its assigned scope and reports results or blockers.

Agents do not stage, commit, or push changes; the learner controls Git operations through Copilot CLI prompts.