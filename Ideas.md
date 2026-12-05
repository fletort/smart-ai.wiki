## Configuration & LLM Routing
- **Per-Workflow & Per-Size Model Overrides:** Evolve `llm` configuration in `.smartai/config.yaml` from a single flat `llm` block to a layered `llm.default` + `llm.workflows.<step>` (and `by_size` for `dev_router`) schema, allowing heavy reasoning/planning models for `refinement` and fast/cheap models for `triage`.

## GitHub Native Planning & Hierarchy
- **Macro Planning Status vs. Micro State Machine:** Use GitHub's native Planning Statuses (`Backlog`, `Todo`, `In Progress`, `Done`) strictly for human product prioritization, while keeping `status:*` labels as the fine-grained agentic state machine; optionally trigger `status:needs-refinement` automatically when a human moves an unrefined issue from `Backlog` to `Todo`.

## Execution & Autonomous Dev Agent (`dev_router.py`)
- **Headless Autonomy & Escalation Guardrail:** Because `dev_router.py` runs unattended in CI without an interactive Plan-mode dialogue, instruct the coding agent to resolve minor implementation ambiguities autonomously (choosing the simplest option aligned with `AGENTS.md` and documenting assumptions in the PR body), while escalating critical blockers by commenting on the issue and reverting its label to `status:needs-human-review`.

## Git Hygiene & Pre-Merge Commit Polishing (Skill / Workflow)
- **Pre-Merge Commit Cleanup Skill:** Create a reusable agent skill (for local assistants like Cline and future pre-merge automation) triggered right before merging a PR (`status:ready-to-merge` or Epic closure). It inspects `base..HEAD`, attaches review-fix commits to their original parent commits via `git commit --fixup`, consolidates related `chore:` commits (e.g., `AGENTS.md` updates) into a single commit with an expanded description, and runs non-interactive `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash` followed by `git push --force-with-lease` prior to a clean **Rebase and merge**.



## FinOps, GreenOps & Observability

### Context & Phased Approach
To avoid over-engineering during the initial framing of the agentic framework, cost and environmental tracking will follow a **two-step maturity path**:
1. **Bootstrap Phase (Manual / Local CLI):** Run a local CLI command (`gh`) on demand before merging a branch to check cumulative CI duration, paired with manual checks on LLM provider billing dashboards. Zero CI configuration or repository overhead required.

`gh run list --branch "branch-name" --limit 100 --json databaseId,startedAt,updatedAt \
  --jq '[.[] | ((.updatedAt | fromdateiso8601) - (.startedAt | fromdateiso8601))] | add / 60 | "Total : \(. | round) minutes"'`

Associated PR message:
```md
### 🌱 PR Resource & Impact Summary

#### 🔋 CI / GitHub Actions
* **Total Run Time:** `5 min`
* **Estimated Footprint:** `~0.75 gCO₂e` *(based on ~0.15 gCO₂e/min)*

#### 🤖 LLM Usage (Implementation & Framing)
* **Model(s):** `claude-3-7-sonnet` *(or your active model)*
* **Tokens:** `125k` *(In: 100k / Out: 25k)*
* **Direct Cost:** `$0.68` *(tracked via Cline)*
* **Design / Brainstorming:** `External AI framing session (unmetered)`

```

2. **Native Phase (Built-in Framework Capability):** Integrate an event-driven observability layer directly into the framework lifecycle to track financial and environmental metrics per agent, task, and workflow run.

### Feature Backlog & Ideas

#### 1. Native LLM Cost & Token Accounting (FinOps)
* **Automatic Token Metering:** Capture input, output, and cached tokens per LLM call via execution hooks/callbacks.
* **Dynamic Cost Calculation:** Maintain a configurable pricing registry (cost per 1M tokens by model and provider) to compute real-time run costs.
* **Budget Guardrails:** Define soft alerts and hard stop thresholds (e.g., max cost per workflow run, per session, or per PR/branch).

#### 2. Compute & Environmental Impact Tracking (GreenOps)
* **CI/CD & Runner Footprint:** Aggregate execution duration, CPU energy consumption (e.g., Eco-CI integration), and estimated CO₂e emissions per Pull Request or pipeline run.
* **LLM Inference Carbon Estimation:** Estimate energy and carbon impact per model call based on token volume, model size/class, and hosting region carbon intensity.
* **Branch / Feature Lifecycle Ledger:** Attach cumulative compute and LLM metrics to a specific feature branch or PR lifecycle up to merge.

#### 3. Unified Execution Ledger & Reporting
* **Structured Audit Log:** Export standardized telemetry traces (OpenTelemetry-compatible) linking agent decisions, tool calls, latency, dollar cost, and carbon footprint.
* **Automated Merge / Run Summaries:** Generate human-readable Markdown summaries (for PR comments or run reports) breaking down resource consumption by agent role and step.
