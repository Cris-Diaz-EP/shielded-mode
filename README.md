# Shielded Mode - High-Fidelity System Prompts and Skills

**English** | [Español](README.es.md) | [中文](README.zh.md)

Technical specification and documentation collection for designing auditable System Prompts and Skills for AI assistants, enforcing strict source grounding, zero external assumptions, literal placeholder preservation ([...]), and mandatory Human-in-the-Loop (HITL) validation.

## Core Specifications
- System Prompt / Skill Template: prompts/technical/shielded-mode.md
- Architecture and Pipeline: ARCHITECTURE.md - Core design principles, fail-closed execution flow, decision matrix, and repository layout.
- Usage Guide: USAGE_GUIDE.md - Step-by-step instructions for chat sessions and Skill definitions.
- Security Policy: SECURITY.md - Threat model, defensive controls, and responsible vulnerability reporting.

## Documentation (in order)
1. Explanatory Guide: docs/EXPLANATORY_GUIDE.md
2. Issues and Improvements: docs/ERRORS_AND_IMPROVEMENTS.md
3. Tests and Measurements: docs/TESTS_AND_MEASUREMENTS.md

## Quick Start
1. Clone the repository: git clone https://github.com/Cris-Diaz-EP/shielded-mode.git
2. Copy the instruction block from prompts/technical/shielded-mode.md.
3. Populate [INSERT TEXT OR DATA HERE] with verified context while keeping all other literal [...] markers intact unless explicitly instructed with verified data.
4. Review the output, source status, and validation log under HITL approval (PENDING HUMAN VALIDATION -> APPROVED / REJECTED) before taking any downstream action.

## Scope, Languages, and Governance Boundaries
- Official trilingual set: README.md (EN), README.es.md (ES), and README.zh.md (ZH); core technical specifications and docs/ are maintained in English as canonical source.
- Provides prompt-level deterministic governance and auditable templates; no executable runtime or automated test binary is included.
- Does not replace technical access controls or mandatory HITL review before modifying files, executing commands, or publishing outputs.

## Author and Contact
Cris Diaz (@Cris-Diaz-EP)
- Direct contact: azimut.protocol@proton.me

Copyright (c) 2026 Cris Diaz. All rights reserved. See LICENSE.