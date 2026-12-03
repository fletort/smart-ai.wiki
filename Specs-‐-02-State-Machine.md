# Smart-AI Issue State Machine

**Smart-AI** enforces Single Responsibility Principles (SRP) across its lifecycle while optimizing LLM context reuse. Each GitHub label triggers a dedicated, minimal Python script with a focused prompt.

## Visual Workflow

```mermaid
stateDiagram-v2
    [*] --> needs_refinement: Raw Issue
    [*] --> needs_triage: Manual Tech Spec
    [*] --> ready_for_dev: Pre-sized Small Issue

    state "status:needs-refinement" as needs_refinement
    state "status:needs-human-review" as human_review
    state "status:needs-triage" as needs_triage
    state "status:needs-splitting" as needs_splitting
    state "status:ready-for-dev" as ready_for_dev
    state "status:in-review" as in_review

    needs_refinement --> human_review: auto_approve = false
    needs_refinement --> needs_triage: auto_approve = true (with size:*)
    human_review --> needs_triage: Human approves spec

    needs_triage --> ready_for_dev: size <= max_dev_size
    needs_triage --> needs_splitting: size > max_dev_size

    needs_splitting --> ready_for_dev: Spawns atomic sub-issues (<= max_dev_size)
    ready_for_dev --> in_review: PR Opened (dev_router.py)
    in_review --> [*]: Approved & Merged
```

## Lifecycle States & Transitions

### 1. `status:needs-refinement` *(Optional — Specification Drafting)*
* **Trigger:** Raw functional issue lacking a technical specification.
* **Action (`refinement.py`):** Inspects the codebase, appends the structured `## Technical Specification` to the issue, and opportunistically outputs a `size:*` label while the codebase context is already loaded (zero extra context cost). Does **not** split tasks.
* **Next State:** 
  * Transitions to `status:needs-triage` if `refinement.auto_approve: true`.
  * Transitions to `status:needs-human-review` if `refinement.auto_approve: false` (requires a human to manually swap the label to `status:needs-triage` after inspection).

### 2. `status:needs-triage` *(Universal Sizing & Routing Gate)*
* **Trigger:** Issues exiting refinement OR manually written technical issues lacking sizing/routing.
* **Action (`triage.py`):**
  1. **Fallback Sizing:** Checks if a `size:*` label is already present (from refinement or manual input). Only invokes a lightweight LLM to assign `size:XS`–`XXL` if the label is missing.
  2. **Threshold Check (Deterministic Python):** Compares `size:*` against `max_dev_size` in `.ai/config.yaml` (0 tokens).
* **Next State:**
  * If `size <= max_dev_size` ➔ Transitions to `status:ready-for-dev`.
  * If `size > max_dev_size` ➔ Transitions to `status:needs-splitting`.

### 3. `status:needs-splitting` *(Task Breakdown)*
* **Trigger:** Specified issues exceeding `max_dev_size`.
* **Action (`splitter.py`):** Breaks down the parent technical specification into atomic sub-issues (`size:XS` to `size:M`), marks the parent issue as `type:epic`, and labels sub-issues with `status:ready-for-dev`.

### 4. `status:ready-for-dev` *(Code Execution)*
* **Trigger:** Atomic, sized, and technically specified issues.
* **Action (`dev_router.py`):** Enforces `size <= max_dev_size` as a final guardrail (rerouting to `status:needs-splitting` if violated), routes the task to the configured LLM (OpenRouter or Claude Code Action), creates a feature branch, and opens a Pull Request.

### 5. `status:in-review` *(Automated Quality Gate)*
* **Trigger:** Pull Request creation or update.
* **Action (`review_router.py`):** Validates the `git diff` against the issue's acceptance criteria and posts review feedback before human merge.
