# Issue Specification Contract

This document defines the required Markdown structure of a GitHub Issue within **Smart-AI** so that both human contributors and AI agents share a strict, predictable data contract.

## 1. Input: Raw Functional Issue (`status:needs-refinement`)
A raw issue created by a human or an upstream planner only requires:
* **Title:** Clear, action-oriented summary (e.g., `Add OpenRouter client wrapper`).
* **Goal:** 2–3 sentences describing *what* needs to be achieved and *why*.

## 2. Output: Technical Specification (`status:needs-triage` / `status:ready-for-dev`)
When `refinement.py` (or a human) enriches an issue, it appends a standardized `## Technical Specification` section to the issue body while preserving the original functional goal.

### Required Sections:
1. **Target Files:** Explicit list of files to create or modify (e.g., `src/smart_ai/llm/openrouter.py`, `tests/test_openrouter.py`).
2. **Implementation Plan:** Step-by-step deterministic logic to implement (functions, signatures, data flow).
3. **Edge Cases & Constraints:** Error handling, idempotency rules, and compliance with `AGENTS.md`.
4. **Acceptance Criteria:** Checkable list (`- [ ]`) used by `review_router.py` to validate the Pull Request.

## 3. Opportunistic Sizing Output (Refinement Bonus)
To avoid redundant LLM context loading, `refinement.py` appends a machine-readable footer at the end of its generation (`ESTIMATED_SIZE: XS|S|M|L|XL|XXL`), which the Python wrapper parses to apply the initial `size:*` label before transitioning to `status:needs-triage`.
