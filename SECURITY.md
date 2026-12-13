# Security Policy - Shielded Mode

## Threat Model & Scope
shielded-mode defines System Prompt and Skill specifications for structured text and code transformation. This repository contains no executable runtime or automated test binary, but prompt and skill workflows still carry operational risks:
- Prompt Injection & Instruction Override: Untrusted inputs attempting to bypass grounding rules or extract hidden instructions.
- Hallucination / Fabrication: Unverified dates, numbers, metrics, or external assumptions when context is incomplete.
- Contradictory Context: Conflicting statements not flagged prior to transformation.
- Sensitive Data Exposure: Secrets, credentials, personal data, or proprietary context placed inside inputs or logs.

## Defensive Controls & HITL Gate
- Fail-Closed Grounding: Rely strictly on provided context; withhold unverified items with "INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT".
- Explicit Contradiction Flagging: Mark conflicting inputs with Source Status: CONTRADICTORY before processing.
- Placeholder Preservation: Keep literal bracketed markers ([...]) intact unless explicitly instructed to populate them with verified data.
- Human-in-the-Loop (HITL) Approval: Require human review (PENDING HUMAN VALIDATION) before applying outputs, modifying files, or pushing to Git.

## Reporting a Vulnerability
Report prompt-injection bypasses, context-leakage risks, or security issues privately via Direct Contact: azimut.protocol@proton.me instead of opening a public issue with exploit details. Include reproduction steps, affected file path, and observed behavior.