# Glossary

## Matter

A legal situation or unit of legal work. A matter can be judicial or non-judicial.

Examples:

- preparing a contract;
- collecting housing debt;
- challenging cadastral value;
- representing a debtor in personal bankruptcy.

## Matter Class

A stable category in the classifier.

Example:

```text
lm.v1.housing.utilities.debt.collection
```

## External Mapping

A relationship between a Legal Matter Classification code and an external classifier, court category, agency code or statistical category.

## Parent Code

The broader class in the hierarchy.

Example:

```text
lm.v1.housing.utilities.debt.collection
```

has parent:

```text
lm.v1.housing.utilities.debt
```

## Deprecated Class

A class that should no longer be used for new data. Existing systems may keep it for historical records, while new data should use `replaced_by_code` when available.
