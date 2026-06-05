# Cases Intake

This file is the working inbox for real legal matter descriptions before they become stable classifier entries.

Status values:

- `new` - raw input, not classified yet.
- `proposed` - a code was proposed, but not reviewed.
- `needs-review` - the case exposes an unclear boundary or naming issue.
- `accepted` - ready to be transferred to `data/matter-classes.ru.json`.
- `rejected` - should not become a separate class.
- `merged` - covered by another class.

Confidence values:

- `high` - clear fit to an existing or proposed class.
- `medium` - likely fit, but boundaries or naming need review.
- `low` - uncertain; needs more examples or legal/domain review.

## Intake Template

Copy this block for each new batch.

```md
## Batch YYYY-MM-DD

| # | Input description | Proposed code | Parent code | Confidence | Notes | Status |
|---|---|---|---|---|---|---|
| 1 |  |  |  |  |  | new |
```

## Batch 2026-06-05

| # | Input description | Proposed code | Parent code | Confidence | Notes | Status |
|---|---|---|---|---|---|---|
| 1 | Взыскание задолженности за жилищно-коммунальные услуги. | `lm.v1.housing.utilities.debt.collection` | `lm.v1.housing.utilities.debt` | high | Initial seed class. | accepted |
| 2 | Взыскание задолженности по взносам на капитальный ремонт. | `lm.v1.housing.caprepair.debt.collection` | `lm.v1.housing.caprepair.debt` | high | Initial seed class. | accepted |
| 3 | Взыскание задолженности за ЖКУ и капремонт в одном деле. | `lm.v1.housing.combined_debt.collection` | `lm.v1.housing.combined_debt` | medium | Keep as combined class while systems need one primary code. Could later be modeled as primary code plus facets/tags. | accepted |
| 4 | Подготовка проекта нового устава ТСЖ или ТСН. | `lm.v1.housing.hoa.charter.drafting` | `lm.v1.housing.hoa.charter` | high | Initial seed class. | accepted |

