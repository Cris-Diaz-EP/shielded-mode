[<- Back to Home](../README.md) | [Next: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

# Explanatory Guide: shielded-mode

Operational guide for applying prompts/technical/shielded-mode.md in AI chat sessions and Skill definitions under deterministic fail-closed governance.

## 1. Operational Workflow
1. Load the instruction block from prompts/technical/shielded-mode.md as the active System Prompt or Skill specification.
2. Populate [INSERT TEXT OR DATA HERE] exclusively with verified user-provided context.
3. Preserve all other literal bracketed markers ([...]) inside the input untouched unless explicitly instructed to replace them with verified data.
4. Inspect ## Processing Summary, ## Processed Result, and ## Validation Log before taking any downstream action.

## 2. Fail-Closed Rules in Practice
- Missing Data: Transformation halts; Source Status is set to INCOMPLETE, Confidence Level to BLOCKED, and "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT" is emitted inside ## Processed Result.
- Contradictions: Transformation halts; Source Status is set to CONTRADICTORY, Confidence Level to BLOCKED, and conflicting statements are listed inside ## Processed Result without inventing a resolution.
- HITL Lifecycle: Every response starts in PENDING HUMAN VALIDATION as a non-executable draft and transitions to APPROVED or REJECTED only after explicit human review.

---
[<- Back to Home](../README.md) | [Next: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)