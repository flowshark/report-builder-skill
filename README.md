<div align="right">
  <a href="#english">English</a> | <a href="#简体中文">简体中文</a>
</div>

<a id="english"></a>
# Report Builder Skill Case Study

This repository contains a practical method for turning domain reporting knowledge into reusable Codex Skills. The case study comes from building a Report-Builder Skill that helped create a large set of customized telecom reports, then generalizing that experience into a reusable Skill-Builder workflow for other industries and data environments.

## Quick Start

1. Read the [English case study](docs/report-builder-skill-practice-share.en.md) or [Chinese case study](docs/report-builder-skill-practice-share.md).
2. Review the reusable [Report-Builder Skill Builder](.agents/skills/report-builder-skill-builder/SKILL.md).
3. Copy [templates/report-builder-skill/](templates/report-builder-skill/) into a new Skill folder.
4. Fill in the target environment's table catalog, metric formulas, filters, metadata rules, reference reports, validation workflow, and delivery format.
5. Build 3-7 pilot reports with domain review before using the Skill for large batches.

## What Is Included

- [English case study](docs/report-builder-skill-practice-share.en.md)
- [Chinese case study](docs/report-builder-skill-practice-share.md)
- [Report-Builder Skill Builder](.agents/skills/report-builder-skill-builder/SKILL.md)
- [Discovery question bank](.agents/skills/report-builder-skill-builder/references/discovery-question-bank.md)
- [GitHub release checklist](docs/github-release-checklist.md)
- [Reusable templates](templates/report-builder-skill/)
- [Contribution guide](CONTRIBUTING.md)
- [Security and disclosure policy](SECURITY.md)

## Workflow

```mermaid
flowchart LR
    A["Collect domain material"] --> B["Study reference reports"]
    B --> C["Create pilot reports"]
    C --> D["Capture user corrections"]
    D --> E["Update the Report-Builder Skill"]
    E --> F["Generate report batches"]
    F --> G["Validate and deliver"]
```

## When This Method Helps

Use this method when a team needs many customized reports, and the reporting task depends on domain-specific rules that cannot be guessed safely:

- telecom or network operations dashboards
- manufacturing quality and production reports
- e-commerce order, channel, and refund analytics
- financial risk and rule-hit reports
- customer support, SLA, or incident analysis reports

The method is not limited to SQL. It can be adapted to any reporting platform with a stable metadata format, reusable filters, chart settings, and validation process.

## What This Is Not

This is not a one-click report generator. The approach deliberately keeps human review in the loop for metric definitions, business thresholds, data quality issues, and production writes. The Skill should ask when formulas are unclear, validate before delivery, and record limitations instead of hiding uncertainty.

## Repository Scope

This public package is intended to contain the reusable method, sanitized templates, and experience write-ups. It should not contain production exports, customer data, packet captures, internal connection details, private schemas, or environment-specific generated reports.

## Adapting It To A New Environment

1. Copy `templates/report-builder-skill/` into a new Skill folder, usually named `report-builder/`.
2. Fill in the table catalog, filter inventory, metadata rules, validation workflow, and delivery template for the target environment.
3. Use `.agents/skills/report-builder-skill-builder/SKILL.md` as the guide for building the domain-specific Report-Builder Skill.
4. Produce several pilot reports with user review before batch generation.
5. Update the Skill with every correction that reveals a reusable rule.

## Publication Safety

Before publishing a fork or derivative repository, review [docs/github-release-checklist.md](docs/github-release-checklist.md). Do not publish production credentials, internal IPs, customer data, proprietary schemas, or generated exports that have not been reviewed for disclosure risk.

## License

Released under the MIT License. See [LICENSE](LICENSE).

---

<div align="right">
  <a href="#english">English</a> | <a href="#简体中文">简体中文</a>
</div>

<a id="简体中文"></a>
# Report Builder Skill 案例分析

本仓库包含一种将领域报表知识转化为可复用 Codex Skills 的实用方法。该案例分析来源于构建一个帮助创建大量定制电信报表的 Report-Builder Skill，随后将该经验总结为适用于其他行业和数据环境的可复用 Skill-Builder 工作流。

## 快速开始

1. 阅读 [英文案例分析](docs/report-builder-skill-practice-share.en.md) 或 [中文案例分析](docs/report-builder-skill-practice-share.md)。
2. 查看可复用的 [Report-Builder Skill 构建器](.agents/skills/report-builder-skill-builder/SKILL.md)。
3. 将 [templates/report-builder-skill/](templates/report-builder-skill/) 复制到一个新的 Skill 文件夹中。
4. 填入目标环境的表目录、指标公式、过滤器、元数据规则、参考报表、验证工作流和交付格式。
5. 在将该 Skill 用于大规模批量生成之前，先构建 3-7 个试点报表并进行领域审查。

## 包含内容

- [英文案例分析](docs/report-builder-skill-practice-share.en.md)
- [中文案例分析](docs/report-builder-skill-practice-share.md)
- [Report-Builder Skill 构建器](.agents/skills/report-builder-skill-builder/SKILL.md)
- [发现问题库](.agents/skills/report-builder-skill-builder/references/discovery-question-bank.md)
- [GitHub 发布检查清单](docs/github-release-checklist.md)
- [可复用模板](templates/report-builder-skill/)
- [贡献指南](CONTRIBUTING.md)
- [安全和披露策略](SECURITY.md)

## 工作流

```mermaid
flowchart LR
    A["收集领域资料"] --> B["研究参考报表"]
    B --> C["创建试点报表"]
    C --> D["捕获用户修正"]
    D --> E["更新 Report-Builder Skill"]
    E --> F["生成报表批次"]
    F --> G["验证并交付"]
```

## 适用场景

当团队需要大量定制报表，且报表任务依赖于无法安全猜测的特定领域规则时，请使用此方法：

- 电信或网络运营仪表板
- 制造质量和生产报表
- 电子商务订单、渠道和退款分析
- 财务风险和规则命中报表
- 客户支持、SLA 或事件分析报表

该方法不局限于 SQL。它可以适配任何具有稳定元数据格式、可复用过滤器、图表设置和验证流程的报表平台。

## 非适用场景

这不是一个一键式报表生成器。该方法刻意在指标定义、业务阈值、数据质量问题和生产写入等环节保留了人工审查机制。当公式不清晰时，Skill 应当提问；在交付前进行验证；并记录局限性，而不是掩盖不确定性。

## 仓库范围

此公开包旨在包含可复用的方法、经过脱敏的模板以及经验总结。它不应包含生产环境导出数据、客户数据、数据包捕获、内部连接详细信息、私有 Schema 或特定环境下生成的报表。

## 适配新环境

1. 将 `templates/report-builder-skill/` 复制到一个新的 Skill 文件夹，通常命名为 `report-builder/`。
2. 为目标环境填入表目录、过滤器清单、元数据规则、验证工作流和交付模板。
3. 使用 `.agents/skills/report-builder-skill-builder/SKILL.md` 作为构建特定领域 Report-Builder Skill 的指南。
4. 在批量生成之前，制作几个试点报表并交由用户审查。
5. 将每一次揭示出可复用规则的修正更新到 Skill 中。

## 发布安全

在发布分支或衍生仓库之前，请查阅 [docs/github-release-checklist.md](docs/github-release-checklist.md)。请勿发布生产凭证、内部 IP、客户数据、专有 Schema 或尚未经过披露风险审查的生成导出数据。

## 许可证

在 MIT 许可证下发布。请参阅 [LICENSE](LICENSE)。
