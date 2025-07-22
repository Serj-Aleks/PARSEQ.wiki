**Author:** [PARSEQ Project]  
**Format version:** 1.0  
**Date:** 2025-07-21

**ASON** (*Associative Syntax Object Notation*) — это минималистичный формат декларативных структур.  
Он служит базовым уровнем сериализации и хранения данных для систем, использующих конструктивную атрибутивно-препозициональную грамматику (**CAP-грамматику**).

---

- Все данные — это **ассоциативные записи** (*Records*).
- Поля объявляются **явно** через `schema`.
- Все ключи — строки.
- Все идентификаторы и типы — строки, без специальных кавычек или префиксов.
- Расширение — через `*`-поля или вложенные объекты.

---

**ASON = JSON**, но со строгим соглашением:

```json
{
  "type": "concept",
  "schema": {
    "name": "string",
    "category": "string",
    "link": "object",
    "*": "any"
  },
  "name": "Energy",
  "category": "physical",
  "link": {
    "type": "relation",
    "schema": {
      "from": "string",
      "to": "string",
      "prep": "string"
    },
    "from": "Energy",
    "to": "Mass",
    "prep": "as"
  }
}