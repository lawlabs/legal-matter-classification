# Classification Workflow

This document describes how raw legal matter descriptions become stable Legal Matter Classification codes.

The project should grow from real cases, not from an abstract top-down list. New classes should be created only when they help classify a recurring legal situation, workflow or analytical category.

## 1. Collect Real Inputs

Add raw examples to `drafts/cases-intake.md`.

Useful input fields:

- matter title;
- client role;
- opposing party role;
- short description;
- legal domain;
- procedural stage;
- work being done by the lawyer;
- key documents;
- known external classifier or court category;
- examples that should not fall into the same class.

Example:

```text
Название: Взыскание задолженности за ЖКУ и капремонт
Клиент: управляющая организация
Другая сторона: собственник квартиры
Суть: долг за содержание, коммунальные услуги, капремонт и пени
Стадия: судебный приказ
Что делает юрист: готовит заявление и расчет задолженности
Документы: выписка ЕГРН, лицевой счет, расчет долга
```

## 2. Propose a Primary Matter Code

Start with the main legal situation:

```text
lm.v1.<domain>.<subdomain>.<matter>.<scenario>
```

Examples:

```text
lm.v1.housing.utilities.debt.collection
lm.v1.housing.caprepair.debt.collection
lm.v1.housing.hoa.charter.drafting
```

The primary code should answer: what kind of legal matter is this?

## 3. Separate Facets From the Primary Code

Do not put every detail into the main code. Some details are better represented as facets, tags or related workflow metadata.

Common facets:

- procedural stage: `pretrial_claim`, `court_order`, `first_instance`, `appeal`, `enforcement`;
- work type: `analysis`, `drafting`, `review`, `filing`, `representation`, `calculation`;
- client role: `claimant`, `defendant`, `creditor`, `debtor`, `owner`, `tenant`, `management_company`;
- jurisdiction or system: `general_jurisdiction`, `arbitration`, `administrative`, `bankruptcy`;
- external mapping: court category, agency code, statistical category.

Use a more specific code only when the distinction is stable and important for workflows, analytics or integrations.

## 4. Check Against Existing Classes

Before adding a new class:

1. Search `data/matter-classes.ru.json` for similar codes and aliases.
2. Check whether the proposed class is only a stage, role or work type of an existing class.
3. Check whether it is too broad to be actionable.
4. Check whether it is too narrow to be reusable.
5. Add examples and non-examples to clarify the boundary.

## 5. Record the Decision

Each intake row should include:

| Field | Meaning |
|---|---|
| `Input description` | Raw case description or normalized summary. |
| `Proposed code` | Candidate classifier code. |
| `Parent code` | Broader class in the hierarchy. |
| `Confidence` | `high`, `medium` or `low`. |
| `Notes` | Boundary issues, alternatives, reasons. |
| `Status` | `new`, `proposed`, `needs-review`, `accepted`, `rejected` or `merged`. |

## 6. Promote Accepted Classes

After review, accepted classes are added to `data/matter-classes.ru.json` with:

- `code`;
- `parent_code`;
- `title`;
- `description`;
- `domain`;
- `facets`;
- `aliases`;
- `examples`;
- `non_examples`;
- `status`;
- `version_introduced`.

Use `draft` for classes that are useful but still unstable. Use `active` when the class is ready for normal use.

## 7. Deprecate Instead of Reusing Codes

Do not silently change the meaning of a published code.

If a class is replaced:

```json
{
  "code": "lm.v1.old.code",
  "status": "deprecated",
  "replaced_by_code": "lm.v1.new.code"
}
```

Existing systems may keep the old code for historical data, while new data should use the replacement.

## 8. Use External Classifiers as Mappings

External systems are valuable references, but they should not define the primary code.

Store external links in mapping files:

```json
{
  "matter_class_code": "lm.v1.housing.utilities.debt.collection",
  "external_system": "mos-gorsud",
  "external_code": "597f835",
  "external_text": "124 - О взыскании платы за жилую площадь и коммунальные платежи, тепло и электроэнергию"
}
```

Always verify licensing and source stability before importing large external datasets.

