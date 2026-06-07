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


## Batch 2026-06-07 (legalic reconciliation)

Кандидаты из практики legalic, которых нет в каноне (см. docs/ecosystem.md §3).

| # | Input description | Proposed code | Parent code | Confidence | Notes | Status |
|---|---|---|---|---|---|---|
| 1 | Разработка/подготовка договора или иного документа (генерик). | `lm.v1.contract.drafting.general` | `lm.v1.contract.drafting` | medium | legalic «Разработка документов». Нужны родитель `lm.v1.contract.drafting` и общий сценарий. | proposed |
| 2 | Первичная консультация / приём обращения до классификации matter. | `lm.v1.intake.consultation.general` | `lm.v1.intake.consultation` | medium | Операционный слой. Канон пока не имеет intake-домена. | proposed |
| 3 | Generic-fallback, когда ни один класс не подходит. | `lm.v1.other` | `null` | medium | Мета-класс. Использовать только как крайний случай; не для постоянной классификации. | needs-review |
| 4 | Оспаривание увольнения работником. | `lm.v1.labor.dismissal.challenge` | `lm.v1.labor.dismissal` | low | Требует ввода домена `labor`. | proposed |
| 5 | Взыскание алиментов. | `lm.v1.family.alimony.recovery` | `lm.v1.family.alimony` | low | Требует ввода домена `family`. | proposed |
| 6 | «Судебное представительство» как тип дела. | — | — | — | REJECTED как matter: это work_type=representation внутри конкретного matter (спор + сценарий `.lawsuit`), не отдельный код. | rejected |
