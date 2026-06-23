# Validation Workflow Template

Define read-only validation before any report is delivered.

## Validation Policy

- Default mode:
- Direct write allowed:
- Required approval:
- Required evidence:

## Query Validation

Command or tool:

```bash
<validation command>
```

Check:

- Query compiles.
- Empty filters behave safely.
- Filled filters return expected columns.
- Time range is applied.
- Numeric fields have plausible units.
- Lookup labels are correct.

## Metadata Validation

Check:

- Required metadata fields are present.
- Chart settings match returned columns.
- Hidden columns exist when drill-down uses them.
- Drill-down child report receives expected parameters.
- Date scope is preserved in child reports.

## Manual Preview

Use manual UI preview when:

- chart rendering cannot be validated from query output;
- drill-down behavior depends on frontend code;
- formatting, color, or layout is business-critical.
