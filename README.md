# Legal Matter Classification

Открытый классификатор юридических дел, правовых ситуаций и типов юридической работы.

Цель проекта — дать разработчикам, юридическим командам и legaltech-продуктам общий бесплатный справочник для классификации юридических matter: от консультаций и договорной работы до судебных споров, исполнительного производства, банкротства и операционных юридических процессов.

Проект находится в статусе **draft standard**. Это не официальный государственный классификатор и не замена внутренним справочникам судов или ведомств. Мы проектируем независимый стабильный слой, к которому можно подключать внешние классификаторы через маппинги.

## Why

В юридических системах часто нужно одинаково отвечать на простые вопросы:

- какой это тип дела;
- какие документы нужны;
- какой workflow запустить;
- какие сроки, стадии и роли применимы;
- какой шаблон, skill или исполнитель подходят;
- как сравнивать статистику между разными системами.

Существующие судебные и ведомственные справочники полезны, но обычно описывают только одну перспективу: суд, статистику, конкретный сайт, ведомство или процедуру. Legal Matter Classification описывает юридическую ситуацию шире: как рабочую единицу юридической практики.

## Code Format

Базовый формат кода:

```text
lm.v1.<domain>.<subdomain>.<matter>.<scenario>
```

Примеры:

```text
lm.v1.housing.utilities.debt.collection
lm.v1.housing.caprepair.debt.collection
lm.v1.housing.combined_debt.collection
lm.v1.housing.hoa.charter.drafting
lm.v1.real_estate.cadastral_value.challenge
lm.v1.contract.review.general
```

Код должен быть:

- стабильным;
- машинно-читаемым;
- человекопонятным для разработчика;
- независимым от конкретного суда, сайта или ведомства;
- версионируемым.

## Repository Structure

```text
data/
  matter-classes.ru.json
  external-mappings.example.json
    docs/
      classification-workflow.md
      examples.md
      glossary.md
      principles.md
      versioning.md
    drafts/
      cases-intake.md
    schemas/
      external-mapping.schema.json
      matter-class.schema.json
```

## Current Status

Текущая версия: `0.1.0-draft`.

В каталоге есть классы жилищных, договорных, недвижимых и исполнительных дел. Ветка `lm.v1.bankruptcy` на 06.12.2026 содержит 11 активных классов, включая внесудебное банкротство гражданина через МФЦ и дела КФХ. Досудебная санация юрлица имеет статус `draft`. Уточнения таксономии принимаются через issues и pull requests. [Каталог классов](./data/matter-classes.ru.json).

## External Mappings

Внешние классификаторы не являются основой кода. Они подключаются отдельно:

```json
{
  "matter_class_code": "lm.v1.housing.utilities.debt.collection",
  "external_system": "mos-gorsud",
  "external_code": "597f835",
  "external_text": "124 - О взыскании платы за жилую площадь и коммунальные платежи, тепло и электроэнергию"
}
```

Такой подход позволяет сохранить собственный стабильный код, даже если внешний справочник изменится.

## Contributing

Предложения по новым классам, переименованиям, маппингам и структуре принимаются через issues и pull requests.

Рабочий процесс классификации описан в [docs/classification-workflow.md](docs/classification-workflow.md). Реальные входящие описания дел можно собирать в [drafts/cases-intake.md](drafts/cases-intake.md), а после согласования переносить в `data/matter-classes.ru.json`.

См. [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Данные классификатора публикуются под [CC0 1.0 Universal](LICENSE.md), чтобы их можно было свободно использовать в открытых и коммерческих проектах.
