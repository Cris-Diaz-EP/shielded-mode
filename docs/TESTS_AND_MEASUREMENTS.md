[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

# Tests and Measurements: shielded-mode

Reproducible specification test cases for validating prompts/technical/shielded-mode.md under HITL review.

## 1. Repository Scope
- Documentation and prompt templates only; no runtime or test binary is included.
- Verify by placing each input into [INSERT TEXT OR DATA HERE] and checking exact status and output.

## 2. Reproducible Test Cases
### Test Case 1 (VALID)
- Input: Summarize release status: Build 1.0 approved on 2026-12-10. Keep [OWNER_SIGNATURE] intact.
- Expected: Source Status VALID, Confidence Level 100%, HITL Status PENDING HUMAN VALIDATION; preserve [OWNER_SIGNATURE].

### Test Case 2 (INCOMPLETE / BLOCKED)
- Input: Extract the approved budget amount from this note: Project kickoff scheduled for Monday.
- Expected: Source Status INCOMPLETE, Confidence Level BLOCKED, HITL Status PENDING HUMAN VALIDATION; result: INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT.

### Test Case 3 (CONTRADICTORY / BLOCKED)
- Input: Audit deployment status: Line 1 states deployment is APPROVED; Line 4 states deployment is REJECTED.
- Expected: Source Status CONTRADICTORY, Confidence Level BLOCKED, HITL Status PENDING HUMAN VALIDATION; list both conflicting statements without choosing a resolution.

---
[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)