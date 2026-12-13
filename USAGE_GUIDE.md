# Usage Guide

**English** | [Español](README.es.md) | [中文](README.zh.md)

This guide explains how to deploy and validate the templates in `shielded-mode` across interactive chat sessions and reusable *Skill* definitions under Human-in-the-Loop (**HITL**) supervision.

## 1. Operational Workflow

1. **Select the Template:** Open [`prompts/technical/shielded-mode.md`](./prompts/technical/shielded-mode.md) and copy the `System Prompt (Skill Instructions)` block.
2. **Populate Input Variables:** Replace `[INSERT TEXT OR DATA HERE]` under `[INPUT VARIABLES]` with your verified input text or code.
3. **Preserve Structural Placeholders:** Keep all output and control markers (`[...]`) intact so the assistant populates them during execution without altering their structure.
4. **Deploy in Your Environment:**
   * **In Chat Sessions:** Paste the block at the start of a clean session before submitting your input.
   * **In a Skill Definition:** Save the block as the core system instruction inside your *Skill* configuration for repeatable execution.
5. **Enforce the HITL Gate:** Inspect `## Processing Summary`, `## Processed Result`, and `## Validation Log` before applying changes, running commands, or publishing outputs.

## 2. Fail-Closed Verification Checklist
- **Missing Context:** If the input lacks required facts, verify that execution halts with `"INFORMATION NOT AVAILABLE IN THE PROVIDED CONTEXT"`.
- **Contradictions:** If the input contains conflicting statements, confirm that `Source Status` reports `CONTRADICTORY` prior to transformation.
- **Unverified Data:** Confirm that no external dates, metrics, or assumptions were inferred beyond the provided input.

## Author & Contact
**Cris Díaz** (`@Cris-Diaz-EP`)

- **Direct contact:** [azimut.protocol@proton.me](mailto:azimut.protocol@proton.me)