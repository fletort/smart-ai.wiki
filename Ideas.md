## Configuration & LLM Routing
- **Per-Workflow & Per-Size Model Overrides:** Evolve `llm` configuration in `.smartai/config.yaml` from a single flat `llm` block to a layered `llm.default` + `llm.workflows.<step>` (and `by_size` for `dev_router`) schema, allowing heavy reasoning/planning models for `refinement` and fast/cheap models for `triage`.
