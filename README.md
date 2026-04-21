# goit-rdb-hw-02

Домашнє завдання до Теми 2: нормалізація таблиці (1НФ → 2НФ → 3НФ), ER-діаграма та створення таблиць у MySQL Workbench.

## Файли

- [`normalization.md`](./normalization.md) — процес нормалізації з таблицями 1НФ, 2НФ, 3НФ.
- [`create_tables.sql`](./create_tables.sql) — SQL-скрипт створення схеми `hw02` і таблиць.
- [`hw02_model.mwb`](./hw02_model.mwb) — модель MySQL Workbench.
- `p1_1nf.png` — 1НФ.
- `p2_2nf.png` — 2НФ.
- `p3_3nf.png` — 3НФ.
- `p4_er_diagram.png` — ER-діаграма.
- `p5_schema_workbench.png` — розгорнута схема у Workbench.

## Структура БД

Чотири таблиці у схемі `hw02`:

- `customers` — клієнти.
- `orders` — замовлення (FK → `customers`).
- `products` — товари.
- `order_items` — позиції замовлення, складений PK `(order_id, product_id)`, FK → `orders` і `products`.
