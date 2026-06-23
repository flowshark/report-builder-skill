# Report Builder Skill Case Study

This repository contains a practical method for turning domain reporting knowledge into reusable Codex Skills. The case study comes from building a Report-Builder Skill that helped create a large set of customized telecom reports, then generalizing that experience into a reusable Skill-Builder workflow for other industries and data environments.

The core idea is simple: before asking AI to generate many reports, teach it the reporting platform, table meanings, metric formulas, filters, examples, validation workflow, and delivery contract. After a few pilot reports are reviewed and corrected, the same method can scale to batches of custom reports with charts, filters, and drill-down relationships.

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
