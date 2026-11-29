# Project Pulse implementation plan

## Goal and grounding

Follow `.github/project-pulse-brief.md`, the custom agent instructions in
`.github/agents/`, `docs/agent-team.md`, and exercise steps
`.github/steps/2-step.md`, `.github/steps/3-step.md`, and
`.github/steps/4-step.md`.

Build a polished, static dashboard showing projects, owners, statuses, recent
activity, priorities or risk levels, and contributor-friendly summaries. Use
plain HTML, CSS, and browser JavaScript only: no framework, backend, external
assets, or packages. Keep JavaScript inside HTML and JSON as the sole project
data source. This document is planning only; do not implement the dashboard now.

## Assumptions and shared contracts

- The brief requires a top-level `projects` array and each record's `name`,
  `owner`, `status`, `recentActivity`, and `priority`. Agree on nonempty string
  values for these fields before implementation.
- Sample projects are illustrative assumptions, not real team information.
  The brief does not specify sample data, status/priority vocabulary, or how
  summaries are represented. Proposed assumptions: an additional `summary`
  string field; statuses such as Active, At risk, and Complete; priorities such
  as High, Medium, and Low. Confirm these choices and the summary-field
  requirement in phase 1 before creating data or rendering it.
- Freeze the data schema, DOM/CSS hooks (`.dashboard`, `.project-card`, badge
  modifiers, and state-message hooks), status/priority mappings, neutral unknown
  treatment, and accessibility behavior together. Labels must convey meaning
  without relying on color.
- Confirm Python availability, port 5500 availability, and a VS Code launch
  type that actually supports the command and `serverReadyAction` in the target
  Codespace. Do not assume that a terminal launch type supports readiness
  actions; surface compatibility blockers before implementation.

## File assignments and agent responsibilities

| File | Exclusive owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard with exact title `Project Pulse`; reference `styles.css`; fetch relative `project-data.json`; keep browser JS inline; render one `project-card` per valid record with all brief fields and the agreed summary; provide accessible loading, empty, error, warning, and no-JavaScript states; render text safely. |
| `app/styles.css` | Designer | Responsive layout, typography, readable spacing, polished cards and status/priority badges, contrast and focus treatment; include literal `.dashboard` and `.project-card` selectors, `border-radius`, and `box-shadow`; style shared state and unknown-value hooks. |
| `app/project-data.json` | Coder | Strict JSON with a top-level `projects` array; required `name`, `owner`, `status`, `recentActivity`, and `priority` fields matching the brief, plus the agreed summary contract; representative sample records. |
| `.vscode/launch.json` | Coder | Strict JSON with no comments; configuration named `Run Project Pulse Dashboard`; `cwd` set to `${workspaceFolder}/app`; command `python3 -m http.server 5500`; `serverReadyAction` opening `http://localhost:%s/index.html` using actual readiness output; confirm launch-type compatibility. |

Designer advises on HTML accessibility and information hierarchy without editing
HTML. Coder does not edit CSS. Planner supplies the plan; Orchestrator coordinates
contracts, scheduling, integration, and validation without implementing code.
Preserve learner edits and restrict implementation changes to the four assigned
files. Maintain exclusive ownership during integration fixes. Agents do not
stage, commit, or push; the learner controls Git operations.

## Phases and dependencies

1. **Read-only review and contract agreement.** Inspect repository instructions,
   current files, and working-tree changes without overwriting learner work.
   Agree on schema, summaries, DOM/CSS hooks, status/priority mappings, state
   behavior, and launch approach. Freeze these contracts before dependent work.
2. **Scoped implementation.** After phase 1, Designer creates CSS while Coder
   creates data and then HTML. Schema/data precedes the renderer. Coder also
   creates launch configuration after phase 1: launch is independent of project
   data but has the same Coder owner, so schedule it explicitly rather than
   assuming concurrent tasks by that agent.
3. **Integration.** Depends on all four outputs. Orchestrator reviews references,
   schema/rendering alignment, hooks, accessibility, and real launch behavior.
   Route fixes to the existing exclusive owners; agree on contract changes
   before dependent edits.
4. **Acceptance and handoff.** Depends on integration fixes and rerun checks.
   Report participating agents, ownership, checks actually performed, outcomes,
   and remaining limitations. Do not claim unperformed checks passed.

## Explicit parallel work decisions

- CSS and Coder-owned files can run in parallel after the shared contract is
  frozen: their file scopes are disjoint and agreed hooks eliminate unresolved
  dependencies.
- Schema agreement and data creation precede renderer implementation.
- Launch work is independent after phase 1, but remains scheduled within the
  single Coder's workload; no assumption of simultaneous tasks by that agent.
- Integration runs sequentially after all four outputs are available.
- Fixes may run in parallel only for disjoint scopes with no contract change.
  Agree on any contract change first, then sequence affected dependent work.

## Edge cases and operational risks

- Show a loading announcement and a useful no-JavaScript message. An empty
  `projects` array is a distinct empty state, not a fetch failure.
- Handle unavailable JSON, malformed JSON, and nonarray `projects` with explicit
  errors. Validate required fields; skip invalid records with a visible warning.
  If a nonempty input has no usable records, show an error rather than silently
  treating it as an empty dataset.
- Display unknown statuses/priorities as text with neutral styling. Handle long
  strings, Unicode, markup-like text, and duplicate project names without
  truncating essential content or using names as unique identifiers.
- Use text-safe DOM rendering, not HTML interpolation of JSON values. Never use
  hardcoded fallback projects to mask data or network failures.
- Account for port conflicts, missing Python, incompatible VS Code launch types,
  Codespace browser/forwarded-port opening, and matching actual readiness output
  (including buffering). Ensure stop/restart cleans up the server process; surface
  blockers instead of silently changing the required launch command or port.

## Acceptance validation expectations

These are future implementation checks, not claims that the app exists or has
been validated now.

- Strictly parse both JSON files (`app/project-data.json` and
  `.vscode/launch.json`); validate the top-level array and required-field schema,
  including the agreed summary contract.
- Verify the exact `Project Pulse` title, stylesheet reference, relative JSON
  fetch, inline JavaScript, and absence of framework/backend/external
  assets/packages. Confirm required CSS hooks, `border-radius`, and `box-shadow`.
- Confirm one visible card per valid JSON record, with name, owner, status,
  recentActivity, priority, and agreed summary. Change data and reload to prove
  JSON is the source of truth, then restore test edits.
- Select the exact VS Code `Run Project Pulse Dashboard` configuration and
  verify it serves from `app/`, recognizes readiness, and opens `/index.html`
  rather than a directory listing. Check HTML/CSS/JSON HTTP success and no
  browser-console errors, including Codespace browser opening.
- Stop and restart the launch configuration; verify port release and no orphan
  server process. Check Python/port/launch compatibility failures are explicit.
- Test widths 320, 768, and 1280 pixels and 200% zoom with no clipping or
  horizontal overflow. Review headings, labels, keyboard navigation, visible
  focus, state announcements, and WCAG AA contrast.
- Exercise empty, invalid, unavailable, malformed/nonarray, missing-field,
  all-invalid, long/Unicode/markup-like, duplicate-name, and unknown-value
  fixtures. Confirm warnings/errors, safe text, and neutral styling. Restore
  original data and retain no scratch files.
- Review the working tree to preserve user edits and ensure only assigned
  implementation files changed. Workflow phrase checks and
  `scripts/validate-exercise.sh` exercise-template checks are not substitutes
  for functional dashboard validation.

## Current persistence scope

Only `docs/project-pulse-plan.md` is created in this task. Read it back, verify
all four exact implementation paths, Designer/Coder responsibilities,
dependencies, parallel decisions, and validation coverage, and run a scoped
`git diff --check`. No dashboard, launch configuration, or other file is
implemented or modified now.
