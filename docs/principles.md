# Principles

## 1. Classify legal matters, not only court cases

A matter is a unit of legal work or a legal situation. It may include consultation, drafting, pretrial work, litigation, enforcement, settlement, monitoring or several of these stages.

A court case is only one possible procedural form of a matter.

## 2. Keep internal codes stable

A code should not change meaning after publication. If a class becomes inaccurate, too broad or too narrow, deprecate it and add a replacement instead of silently changing its meaning.

## 3. Do not base codes on statutes alone

Laws and article numbers change. The classifier should describe durable legal situations and work types, while statutes can be stored as references or mappings.

## 4. External classifiers are mappings

Court, agency, statistical and platform classifiers are valuable sources. They should be connected through mapping tables, not used as the primary code system.

## 5. Prefer readable machine codes

Codes should be useful in source code, databases, logs, prompts and analytics:

```text
lm.v1.housing.utilities.debt.collection
```

This is easier to understand and maintain than an opaque numeric identifier.

## 6. Support multiple legal systems over time

The first classes are Russian-language and Russia-oriented, but the structure should allow future English labels, jurisdiction metadata and mappings to international or foreign systems.
