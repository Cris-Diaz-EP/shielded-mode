[<- Back to Home](./README.md) | [Architecture](./ARCHITECTURE.md) | [Security](./SECURITY.md)

# Usage Guide: shielded-mode

Step-by-step instructions for applying prompts/technical/shielded-mode.md in AI chat sessions and Skill definitions under fail-closed HITL governance.

## 1. Using in a Chat Session
1. Paste the instruction block from prompts/technical/shielded-mode.md as the system or framing instruction.
2. Replace [INSERT TEXT OR DATA HERE] with verified source text or data.
3. Keep all other literal bracketed markers ([...]) intact unless explicitly instructed to populate them with verified input data.
4. Inspect ## Processing Summary, ## Processed Result, and ## Validation Log before acting on the draft.

## 2. Using as a Skill Specification
1. Load prompts/technical/shielded-mode.md as the normative Skill specification.
2. Enforce fail-closed behavior:
   - Missing data: set Source Status: INCOMPLETE and Confidence Level: BLOCKED; emit "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT" inside ## Processed Result.
   - Contradictions: halt transformation, set Source Status: CONTRADICTORY and Confidence Level: BLOCKED, and list conflicting facts inside ## Processed Result without inventing a resolution.
3. Keep outputs isolated as drafts in PENDING HUMAN VALIDATION until explicit human transition to APPROVED or REJECTED.

---
[<- Back to Home](./README.md) | [Architecture](./ARCHITECTURE.md) | [Security](./SECURITY.md)