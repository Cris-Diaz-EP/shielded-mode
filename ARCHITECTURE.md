# High-Fidelity Prompt Architecture

**English** | [Espanol](README.es.md) | [中文](README.zh.md)

This document defines the deterministic design principles, fail-closed execution pipeline, controlled vocabulary, and structural layout used to build auditable System Prompts and Skills in shielded-mode.

## 1. Core Design Principles
1. Clear Role Assignment: Explicit definition of assistant identity, operational scope, and hard boundaries.
2. Fail-Closed Grounding: Strict reliance on explicitly provided input/context; zero external assumptions, inferred dates, or fabricated metrics.
3. Integrity & Contradiction Detection: Mandatory flagging of conflicting source statements prior to transformation.
4. Placeholder Preservation: Literal preservation of bracketed markers ([...]) unless explicitly populated with verified input data.
5. Strict Output Format: Deterministic response layout separating ## Processing Summary, ## Processed Result, and ## Validation Log.
6. Human-in-the-Loop (HITL) Gate: Every output is emitted with PENDING HUMAN VALIDATION and requires explicit human approval before execution, file modification, or Git push.

## 2. Execution Flow (Fail-Closed Pipeline)
1. [User Input + Context] -> [Grounding & Completeness Check]: If data is missing, stop and reply "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT".
2. [Contradiction & Integrity Audit]: If conflicting facts exist, flag Source Status: CONTRADICTORY before processing.
3. [Constrained Transformation]: Preserve verified facts and literal placeholders ([...]).
4. [Structured Output + Validation Log]: Emit result under HITL Status: PENDING HUMAN VALIDATION.

## 3. Standard Prompt Anatomy & Controlled Vocabulary
Templates under prompts/ follow a four-block structure (see prompts/technical/shielded-mode.md):
- [ROLE AND MISSION]
- [STRICT OPERATING RULES]
- [STANDARD OUTPUT FORMAT]
- [INPUT VARIABLES]

### Controlled Output States
- Source Status: VALID | CONTRADICTORY | INCOMPLETE
- Confidence Level: 100% | PARTIAL | BLOCKED
- HITL Status: PENDING HUMAN VALIDATION
- Fail-Closed Refusal String: "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT"

## 4. Repository Layout
- ARCHITECTURE.md: Design principles, fail-closed pipeline, and controlled vocabulary
- README.md: Repository overview, scope, and navigation (English)
- README.es.md: Repository overview, scope, and navigation (Espanol)
- README.zh.md: Repository overview, scope, and navigation (中文)
- USAGE_GUIDE.md: Step-by-step usage instructions for chats and Skills
- SECURITY.md: Threat model, defensive controls, and vulnerability reporting
- LICENSE: Intellectual property terms (All rights reserved)
- docs/EXPLANATORY_GUIDE.md: Operational guide and HITL workflow
- docs/ERRORS_AND_IMPROVEMENTS.md: Sanitization and improvement log
- docs/TESTS_AND_MEASUREMENTS.md: Functional test cases for grounding and integrity
- prompts/technical/shielded-mode.md: Base System Prompt / Skill specification