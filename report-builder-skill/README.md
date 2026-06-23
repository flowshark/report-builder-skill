# Report-Builder Skill Template

Use this folder as the starting point for a domain-specific Report-Builder Skill.

## How To Use

1. Copy this directory to a new Skill folder, usually named `report-builder/`.
2. Fill `references/table-catalog.md` with approved source tables, field meanings, lookup tables, and metric formulas.
3. Fill `references/report-metadata-spec.md` with the exact report definition, filter, chart, and drill-down rules for the target platform.
4. Fill `references/filter-inventory.md` before proposing any new filter.
5. Add several small, sanitized examples to `references/reference-reports.md`.
6. Define read-only checks in `references/validation-workflow.md`.
7. Use `references/delivery-template.md` as the final response format for generated reports.

Keep `SKILL.md.template` concise. Put long schemas, examples, and command details in `references/` so the Skill remains easy to read and maintain.
