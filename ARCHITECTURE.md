# High-Fidelity Prompt Architecture

**English** | [Español](README.es.md) | [中文](README.zh.md)

This document defines the deterministic design principles, fail-closed execution pipeline, decision matrix, and structural layout used to build auditable System Prompts and Skills in shielded-mode.

## 1. Core Design Principles
1. Clear Role Assignment: Explicit definition of assistant identity, operational scope, and hard boundaries.
2. Fail-Closed Grounding: Strict reliance on explicitly provided input/context; zero external assumptions, inferred dates, or fabricated metrics.
3. Integrity & Contradiction Detection: Mandatory audit of conflicting source statements prior to transformation; contradictions halt transformation.
4. Placeholder Preservation: Treat [INSERT TEXT OR DATA HERE] as the sole input slot; preserve all other literal bracketed markers ([...]) unaltered unless explicitly instructed with verified data.
5. Strict Output Format: Deterministic layout separating ## Processing Summary, ## Processed Result, and ## Validation Log in all execution outcomes.
6. Human-in-the-Loop (HITL) Gate: Every output is emitted as a non-executable draft with HITL Status: PENDING HUMAN VALIDATION and requires explicit human transition to APPROVED before downstream action.

## 2. Execution Flow (Fail-Closed Pipeline)
1. [User Input + Context] -> [Grounding & Completeness Check]: If required data is missing, halt transformation, keep the standard output format, set Source Status: INCOMPLETE and Confidence Level: BLOCKED, and output "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT" inside ## Processed Result.
2. [Contradiction & Integrity Audit]: If conflicting facts exist, halt transformation, set Source Status: CONTRADICTORY and Confidence Level: BLOCKED, and list the conflicting statements inside ## Processed Result without inventing a resolution.
3. [Constrained Transformation]: When input is complete and consistent, transform while preserving verified facts and literal placeholders ([...]).
4. [Structured Output + HITL Gate]: Emit the structured response under HITL Status: PENDING HUMAN VALIDATION isolated from execution.

## 3. Deterministic State & Confidence Matrix

| Input Condition | Source Status | Confidence Level | Permitted Output in ## Processed Result |
|---|---|---|---|
| Complete, verifiable, and internally consistent | VALID | 100% | Requested transformation with literal [...] preserved |
| Conflicting statements detected in input/context | CONTRADICTORY | BLOCKED | Halted transformation; explicit list of conflicting facts |
| Required data missing or unverifiable | INCOMPLETE | BLOCKED | Halted transformation; exact string "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT" |

## 4. Standard Prompt Anatomy & HITL Lifecycle
Templates under prompts/ follow a four-block structure (see prompts/technical/shielded-mode.md):
- [ROLE AND MISSION]
- [STRICT OPERATING RULES]
- [STANDARD OUTPUT FORMAT]
- [INPUT VARIABLES]

### HITL Transition & Scope Boundary
- Initial State: PENDING HUMAN VALIDATION (provisional draft, isolated from execution).
- Human Decision States: APPROVED (authorized by human reviewer for downstream use) or REJECTED (discarded or returned for revision).
- Governance Scope: This repository enforces deterministic prompt-level governance; runtime enforcement depends on the host environment.

## 5. Repository Layout
- ARCHITECTURE.md: Design principles, fail-closed pipeline, decision matrix, and repository layout
- README.md: Repository overview, scope, and navigation (English)
- README.es.md: Repository overview, scope, and navigation (Español)
- README.zh.md: Repository overview, scope, and navigation (中文)
- USAGE_GUIDE.md: Step-by-step usage instructions for chats and Skills
- SECURITY.md: Threat model, defensive controls, and vulnerability reporting
- LICENSE: Intellectual property terms (All rights reserved)
- docs/EXPLANATORY_GUIDE.md: Operational guide and HITL workflow
- docs/ERRORS_AND_IMPROVEMENTS.md: Sanitization and improvement log
- docs/TESTS_AND_MEASUREMENTS.md: Reproducible functional test cases
- prompts/technical/shielded-mode.md: Base System Prompt / Skill specification