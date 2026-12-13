# Shielded Mode - 高保真系统提示词与技能规范

[English](README.md) | [Espanol](README.es.md) | **中文**

用于设计可审计 AI 系统提示词与技能的技术规范与文档集合，强制执行严格源数据锚定、零外部假设、原样保留 [...] 占位符以及强制人类在环 (HITL) 验证。

## 核心规范文件
- System Prompt / Skill Template: prompts/technical/shielded-mode.md
- Architecture & Pipeline: ARCHITECTURE.md - Fail-closed architecture, decision matrix, vocabulary, and layout.
- Usage Guide: USAGE_GUIDE.md - Chat and Skill workflow under HITL review.
- Security Policy: SECURITY.md - Threat model, defensive controls, and reporting.

## 文档目录（按阅读顺序）
1. Explanatory Guide: docs/EXPLANATORY_GUIDE.md
2. Issues and Improvements: docs/ERRORS_AND_IMPROVEMENTS.md
3. Tests and Measurements: docs/TESTS_AND_MEASUREMENTS.md

## 快速开始
1. Clone: git clone https://github.com/Cris-Diaz-EP/shielded-mode.git
2. Copy instructions from prompts/technical/shielded-mode.md.
3. Fill [INSERT TEXT OR DATA HERE] with verified data; keep all other literal [...] markers intact unless instructed.
4. Validate output, source status, and log under HITL (PENDING HUMAN VALIDATION -> APPROVED / REJECTED).

## 适用范围与治理边界
- 官方三语集合：README.md (EN)、README.es.md (ES)和 README.zh.md (ZH)；核心规范与 docs/ 以英文为规范参考源。
- Provides deterministic prompt templates and governance rules; no runtime or test binary.
- Does not replace access controls or mandatory HITL review before changes, execution, or push.

## 作者与联系方式
Cris Diaz (Cris-Diaz-EP)
- Direct contact: azimut.protocol@proton.me

Copyright (c) 2026 Cris Diaz. 保留所有权利 (All rights reserved). See LICENSE.