# Versioning

The classifier uses semantic versions with a draft suffix while the structure is still evolving.

Example:

```text
0.1.0-draft
```

## Class Code Version

Codes include a namespace version:

```text
lm.v1.housing.utilities.debt.collection
```

The `v1` segment identifies the major code namespace. It should not change for ordinary additions and refinements.

## Compatible Changes

These changes are normally compatible:

- adding a new class;
- adding aliases;
- adding examples and non-examples;
- adding external mappings;
- improving descriptions without changing the class meaning.

## Breaking Changes

These changes require special care:

- changing the meaning of an existing code;
- removing a class;
- moving a class in a way that changes its interpretation;
- splitting a class into several more precise classes;
- merging several classes into one.

Prefer deprecation:

```json
{
  "code": "lm.v1.old.code",
  "status": "deprecated",
  "replaced_by_code": "lm.v1.new.code"
}
```
