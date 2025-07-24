# PARSEQ v0.1.1 Spec

---

## 📌 Введение

**PARSEQ** — это персональная распределённая среда знания и исполнения.  
Минимальное ядро + расширяемость скриптовым уровнем и графовой моделью.  
Все данные — в едином формате **ASON**.

---

## ⚙️ Архитектура

- **parseq-core** — ядро на Go.
- **Ryelang** — встроенный REPL и сценарии.
- **TiddlyWiki** — основной визуальный интерфейс.
- **tw5plugs** — лёгкий плагин для графа без внешних зависимостей.
- Все данные хранятся и обрабатываются как ASON.

---

## 🗂️ Формат ASON

```
{
  id: NodeA
  label: "Example Node"
  pos: [ [x: 100] [y: 50] ]
  links: [NodeB, NodeC]
  version: sha256:abc123
  prev: sha256:xyz987
}
```

* id — уникальный ключ.
* label — тег или короткое имя.
* pos — для визуализации (tw5plugs).
* links — связи.
* version и prev — immutable-лог изменений (Unison-подход).

🧩 CAP-грамматика

CAP = конструктивная атрибутивно-препозициональная структура.

Используется для валидации и генерации ASON-узлов.

Пример:

{"cap": "concept: parseq core minimal / modulate by ryelang / expose fact"}

🧠 Reasoning Layer

* Машина Кузьмина, продукционно-предикативная модель Ларина.
* Правила и inference.

🔑 Naked Objects

* Нет скрытых UI-слоёв.
* Интерфейс TiddlyWiki проецирует ASON напрямую.
* Концепция STRVCT: голые узлы и связи.

🌍 Репликация и распределённость

* Пользователь — полновластный владелец snapshot.
* Репликация: передача snapshot или патчей ASON.
* Без зависимости от централизованных серверов.

🔎 Интеграция с TiddlyHost

* Работает как .html-файл TiddlyWiki.
* Полнотекстовый поиск по всем тиддлерам.
* Хранение графа локально.

🧭 Design Philosophy

Haiku OS: минимализм, message-passing.

* **Phantom OS**: capability-based доступ.
* **Browser OS**: всё исполняется внутри браузера.
* **Urbit**: event sourcing и личная нода.
* **Naked Objects**: интерфейс — это проекция модели.

🔗 P2P и Zero-trust

* Репликация может работать по P2P-принципу (libp2p, syncthing).
* Возможность CRDT или патчей без сервера.
* Каждая нода PARSEQ = self-hosted «планета».
* Адресация inspired by Urbit stars/planets, но без собственного runtime.

🤖 Интеграция с AI (ChatGPT)

* PARSEQ не встраивает ИИ.
* ChatGPT — внешний интерпретатор, reasoning-помощник.
* Интеракция: экспорт ASON/ CAP → анализ ИИ → возврат патчей или текста.
* Полный контроль остаётся у пользователя.

🚀 Roadmap

1️⃣ tw5plugs + ASON-конвертер
2️⃣ parseq-core на Go + Ryelang REPL
3️⃣ CAP-парсер
4️⃣ Reasoning engine
5️⃣ Репликация snapshot

⚖️ Лицензия

MIT License © 2025 PARSEQ Project

📌 Контакты

* PARSEQ — проект для одного владельца.
* Все ключевые решения остаются за пользователем.

