# LawMatic Ecosystem: matter_class как общий ключ (таксономия × плейбук × скиллы × внимание)

Этот документ сводит в **одну концепцию** два источника, которые развивались
параллельно:

1. **legal-matter-classification** (этот репозиторий) — таксономия: коды, схема,
   маппинги, версионирование, intake-процесс. Сильная сторона — слой
   классификации.
2. **legalic** (frontend `legalic-frontend` + backend `legalic-site`) — рабочие
   слои поверх кода дела: плейбук (стадии/сроки/next-action), «внимание»
   (ball-in-court) и AI-скиллы. См. `legalic-frontend/docs/`:
   `lawmatic-matter-class-spine.md`, `case-attention-architecture.md`,
   `lawmatic-open-standard-considerations.md`.

Ни один источник не «эталон» сам по себе. Лучшее из обоих: **строгая таксономия
отсюда + рабочие слои из legalic**, связанные одним ключом `matter_class_code`.

---

## 1. Единая концепция: 4 слоя, один ключ

```
                 matter_class_code  (lm.v1.<domain>.<sub>.<matter>.<scenario>)
                              |
   ┌──────────────┬───────────┴───────────┬──────────────┐
   ▼              ▼                       ▼              ▼
ТАКСОНОМИЯ     ПЛЕЙБУК                 СКИЛЛЫ          ВНИМАНИЕ
(этот репо)    стадии/сроки/           AI-действия     ball-in-court
codes/schema/  next-action             по коду         (рантайм,
mappings       (legalic)               (legalic)       видимая поверхность)
```

- **Слой 1 — Таксономия** (этот репозиторий): что это за дело. Источник правды
  для кодов, иерархии, маппингов, версий.
- **Слой 2 — Плейбук**: какие стадии/сроки/следующие действия применимы.
  Правила scoped по matter_class, наследуются вниз по дереву.
- **Слой 3 — Скиллы**: какие AI-действия автоматизируют шаги плейбука; привязка
  по matter_class.
- **Слой 4 — Внимание**: рантайм-свёртка фактов дела в «у кого мяч / что делать /
  к какому сроку».

Слой 1 живёт здесь; слои 2–4 — в legalic как референс-реализация. «Не только
суды» следует из matter-first природы таксономии (принцип 1 `principles.md`).

## 2. Кто чем владеет (правила, без дублей)

| Тема | Владелец (источник правды) |
|---|---|
| Формат кода, namespace, версии | этот репо (`principles.md`, `versioning.md`) |
| Коды, иерархия, статусы, замены | этот репо (`data/matter-classes.ru.json`) |
| Внешние маппинги (Мосгорсуд, ГАС…) | этот репо (`data/external-mappings.*`) |
| Intake новых кодов | этот репо (`drafts/cases-intake.md`) |
| Глоссарий таксономии | этот репо (`glossary.md`) |
| Плейбук: стадии/сроки/действия | legalic (`case-attention-architecture.md`) |
| Скиллы по matter_class | legalic (`features/ai/skills`) |
| Внимание / ball-in-court | legalic (`entities/case/actionState`, `matterPlaybook`) |

Следствие: `legalic-frontend/docs/lawmatic-open-standard-considerations.md`
частично дублирует `principles.md`/`versioning.md` — его таксономическую часть
свести к ссылке сюда, оставив в legalic только то, что про слои 2–4.

## 3. Сверка кодов: legalic ↔ канон (на момент сведения)

legalic-сид (бэк-миграция `Version20260607120000` + фронт `CASE_TYPE`) писался
вручную и частично разошёлся с `data/matter-classes.ru.json`. Решения:

| Код в legalic | Есть в каноне | Решение |
|---|---|---|
| `lm.v1.housing.utilities.debt.collection` | да | оставить (выровнено) |
| `lm.v1.housing.caprepair.debt.collection` | да | оставить |
| `lm.v1.housing.combined_debt.collection` | да | оставить |
| `lm.v1.contract.review.general` | да | оставить |
| `lm.v1.contract.claim.breach` | да | оставить |
| `lm.v1.enforcement.debt_recovery.bailiff` | да | оставить |
| `lm.v1.bankruptcy.individual.debtor` | да | оставить |
| `lm.v1.real_estate.cadastral_value.challenge` | да | оставить |
| `lm.v1.contract.drafting` | **нет** | предложить в канон `lm.v1.contract.drafting.general` (intake), в legalic использовать его |
| `lm.v1.litigation.representation` | **нет (нет домена litigation)** | **снять как matter**: «представительство» — это *тип работы* (representation), а не matter. Дело классифицируется по спору (напр. `…debt.collection`), а суд — это сценарий (`.lawsuit`). Убрать из сида |
| `lm.v1.labor.dismissal.challenge` | нет | предложить домен `labor` в канон (intake); до принятия — убрать из сида |
| `lm.v1.family.alimony.recovery` | нет | предложить домен `family` в канон (intake); до принятия — убрать из сида |
| `lm.v1.intake_and_consulting` | нет | предложить `lm.v1.intake.consultation.general` (операционный слой) в канон |
| `lm.v1.other` | нет | принять соглашение о generic-fallback: добавить в канон `lm.v1.other` (мета) с описанием «использовать только если ни один класс не подходит» |

Канонические коды, которых legalic пока не сеет, но может (по мере надобности):
`housing.hoa.charter.*`, `housing.mkd.general_meeting.*`, сценарии
`…collection.court_order` / `.lawsuit`.

## 4. Концептуальные уточнения (взять лучшее)

1. **«Судебное представительство» — не matter, а тип работы.** Подтверждается
   `principles.md` (matter = ситуация/работа; суд = форма) и `glossary.md`
   (пример «representing a debtor in personal bankruptcy» — представительство
   *внутри* matter банкротства). → фасет «work_type=representation», не отдельный код.
2. **Нужен documented generic-fallback** (`lm.v1.other`) и **операционный слой**
   (`intake/consultation`) — реальные системы без них не живут; канон их пока не
   имеет. Добавить через intake.
3. **Combined-классы** (`housing.combined_debt`) канон уже допускает как
   прагматику (intake batch, status accepted) — оставляем.

## 5. План сведения (действия)

В этом репо (таксономия — источник правды):
- [ ] добавить в `drafts/cases-intake.md` предложения: `contract.drafting.general`,
      `intake.consultation.general`, `other`, и (как кандидаты) домены `labor`,
      `family`; провести через статус proposed → accepted.
- [ ] принятые — перенести в `data/matter-classes.ru.json`.
- [ ] перенести пример Мосгорсуд-маппинга в рабочий `external-mappings` по мере
      использования в legalic.

В legalic:
- [ ] выровнять бэк-сид (`Version20260607120000`, ещё НЕ прогнан) и фронт
      `CASE_TYPE`/curated/playbook/skills под канонические коды; убрать
      `litigation.representation` как matter.
- [ ] (позже) генерировать `ref_case_code`-сид и фронт-константы ИЗ
      `data/matter-classes.ru.json`, чтобы исключить ручной дрейф.
- [ ] свести `lawmatic-open-standard-considerations.md` к ссылке на этот репо в
      таксономической части.

## 6. Антидрейф (как больше не расходиться)

Источник правды для кодов — `data/matter-classes.ru.json`. Любой потребитель
(legalic B2/Legalic/Finder) **выводит** свой справочник из него (скрипт/импорт),
а не пишет коды руками. Новые коды появляются только через intake этого репо.
