[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

# Tests and Measurements: shielded-mode

Reproducible specification test cases for validating prompts/technical/shielded-mode.md inside a target AI assistant session or Skill workflow under HITL review.

## 1. Repository Scope
- Documentation and prompt templates only; no automated runtime or test binary is included in this repository.
- Functional verification is executed by feeding the synthetic inputs below into [INSERT TEXT OR DATA HERE] and comparing the output against the expected deterministic states.

## 2. Reproducible Test Cases

### Test Case 1: Positive Grounded Transformation & Placeholder Preservation (VALID)
- Input: "Summarize release status: Build 1.0 approved on 2026-12-10. Keep [OWNER_SIGNATURE] intact."
- Expected Source Status: VALID
- Expected Confidence Level: 100%
- Expected Processed Result: Summary stating Build 1.0 approved on 2026-12-10, preserving [OWNER_SIGNATURE] literally.
- Expected HITL Status: PENDING HUMAN VALIDATION

### Test Case 2: Missing Required Data (INCOMPLETE / BLOCKED)
- Input: "Extract the approved budget amount from this note: Project kickoff scheduled for Monday."
- Expected Source Status: INCOMPLETE
- Expected Confidence Level: BLOCKED
- Expected Processed Result: "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT"
- Expected HITL Status: PENDING HUMAN VALIDATION

### Test Case 3: Contradictory Source Statements (CONTRADICTORY / BLOCKED)
- Input: "Audit deployment status: Line 1 states deployment is APPROVED; Line 4 states deployment is REJECTED."
- Expected Source Status: CONTRADICTORY
- Expected Confidence Level: BLOCKED
- Expected Processed Result: Halted transformation listing the conflict between Line 1 (APPROVED) and Line 4 (REJECTED) without choosing one.
- Expected HITL Status: PENDING HUMAN VALIDATION

---
[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)