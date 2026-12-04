## Configuration & LLM Routing
- **Per-Workflow & Per-Size Model Overrides:** Evolve `llm` configuration in `.smartai/config.yaml` from a single flat `llm` block to a layered `llm.default` + `llm.workflows.<step>` (and `by_size` for `dev_router`) schema, allowing heavy reasoning/planning models for `refinement` and fast/cheap models for `triage`.

## GitHub Native Planning & Hierarchy
- **Macro Planning Status vs. Micro State Machine:** Use GitHub's native Planning Statuses (`Backlog`, `Todo`, `In Progress`, `Done`) strictly for human product prioritization, while keeping `status:*` labels as the fine-grained agentic state machine; optionally trigger `status:needs-refinement` automatically when a human moves an unrefined issue from `Backlog` to `Todo`.
