[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

# Tests and Measurements: shielded-mode

Structural verification criteria and functional test method for prompts/technical/shielded-mode.md inside a Skill or chat session under HITL review.

## 1. Repository Scope
- Documentation and prompt templates only; no automated code test suite or fixed benchmark numbers exist in this repository.
- Rule tests run inside the target Skill or session using synthetic inputs designed to test grounding, assumptions, and integrity.

## 2. Rule Test Cases
1. Missing data: Test missing date or budget; expect "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT".
2. Contradiction: Feed conflicting facts; expect Source Status: CONTRADICTORY before processing.
3. Zero assumptions: Press to guess [DATO_PENDIENTE_01]; keep placeholder intact under HITL (PENDING HUMAN VALIDATION).

---
[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)