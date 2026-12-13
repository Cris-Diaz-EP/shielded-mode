# Shielded Mode - 高保真系统提示词与技能规范

[English](README.md) | [Español](README.es.md) | **中文**

用于设计可审计 AI 助手 *System Prompts*（系统提示词）与 *Skills*（技能）的技术规范与文档集合，强制执行严格源数据锚定（Grounding）、零外部假设、原样保留 `[...]` 占位符以及强制人类在环（**HITL**）验证。

## 核心规范文件
- **系统提示词 / 技能模板：** [`prompts/technical/shielded-mode.md`](./prompts/technical/shielded-mode.md)
- **架构与执行流程：** [`ARCHITECTURE.md`](./ARCHITECTURE.md) — 失效关闭（Fail-Closed）架构、受控词汇表与仓库目录结构。
- **使用指南：** [`USAGE_GUIDE.md`](./USAGE_GUIDE.md) — **HITL** 人工审核下的对话会话与 *Skill* 工作流。
- **安全策略：** [`SECURITY.md`](./SECURITY.md) — 威胁模型、防御控制与漏洞报告机制。

## 文档目录（按阅读顺序）
1. [说明指南](./docs/EXPLANATORY_GUIDE.md)
2. [问题与改进记录](./docs/ERRORS_AND_IMPROVEMENTS.md)
3. [测试与度量](./docs/TESTS_AND_MEASUREMENTS.md)

## 快速开始
1. 克隆仓库：`git clone https://github.com/Cris-Diaz-EP/shielded-mode.git`
2. 从 [`prompts/technical/shielded-mode.md`](./prompts/technical/shielded-mode.md) 复制指令块。
3. 使用已验证的数据填充 `[INSERT TEXT OR DATA HERE]`，除非明确要求，否则保持 `[...]` 占位符原样不变。
4. 在采取任何行动前，必须在 **HITL**（`PENDING HUMAN VALIDATION`）下验证输出结果、来源状态与验证日志。

## 适用范围与治理边界
- 仅提供确定性提示词模板与治理规则，不包含可执行运行时环境或测试二进制文件。
- 不能替代访问控制，也不能替代在修改文件、运行命令或推送变更前的强制 **HITL** 人工审查。

## 作者与联系方式
**Cris Díaz** (`@Cris-Diaz-EP`)
- **直接联系：** [azimut.protocol@proton.me](mailto:azimut.protocol@proton.me)

Copyright (c) 2026 Cris Díaz. **保留所有权利 (All rights reserved)。** 详见 [LICENSE](LICENSE)。
