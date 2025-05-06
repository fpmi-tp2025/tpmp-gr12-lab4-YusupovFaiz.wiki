---

## 🗃️ Структура базы данных

### Общее описание  
Для хранения информации в проекте используется локальная база данных SQLite. Архитектура БД спроектирована таким образом, чтобы обеспечить гибкость, читаемость и простоту взаимодействия между таблицами.

### 1. Визуальное представление схемы  
![6](https://github.com/user-attachments/assets/6ba2e66c-bf6d-4a03-8148-a710fc7d12f2)

### 2. SQL-скрипт базы данных  
Полный SQL-файл:
```

-- create_tables.sql
CREATE TABLE IF NOT EXISTS country (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    capital VARCHAR(100),
    language VARCHAR(50),
    population_country INTEGER,
    square_country REAL,
    currency VARCHAR(3),
    head_country VARCHAR(100),
    flag_image BLOB
);

CREATE TABLE IF NOT EXISTS region (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    capital_region VARCHAR(100),
    population_region INTEGER,
    square_region REAL,
    country_id INTEGER,
    FOREIGN KEY (country_id) REFERENCES country(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS user (
    id INTEGER PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(128) NOT NULL
);
```
---
