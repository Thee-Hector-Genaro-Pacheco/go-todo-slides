---
title: Go Todo API — REST + SQL + GraphQL Roadmap
info: |
  Teaching-ready backend: SQL-first design,
  REST idempotency (POST vs PUT), and GraphQL integration next.
theme: seriph
layout: cover
fonts:
  sans: Inter
  mono: JetBrains Mono
highlighter: shiki
---

# ☢️ Go Todo API
### Teaching REST, SQL, and GraphQL Fundamentals

👤 **Built by Hector Pacheco**  
🧑‍🏫 *Introductory Instructor* • 💻 *Go Builder* • 🎓 *CS Student @ CSUF*  
🔧🎛️⚡ *Instrumentation, Electrical & Controls Technician @ Valar Atomics*

<!-- ---

layout: center -->
---

# 🎯 Project Goal

**Build & teach** a small but professional backend that shows:
- SQL-first design (DDL vs DML)
- REST fundamentals with **POST vs PUT (idempotency)**
- The path to **GraphQL** on the same database
- A clean workflow for interviews & learners

<!-- ---

layout: two-cols -->
---

## 🧱 Tech Stack (Today)

- **Language:** Go 1.25  
- **DB:** SQLite (file-based, zero config)  
- **Router:** gorilla/mux  
- **Testing:** curl / Postman  
- **Slides:** Slidev

::right::

## 🧭 Coming Next

- **GraphQL** via gqlgen  
- **Apollo Sandbox / Playground**  
- Optional: React client, Docker, CI
---
layout: default
---

# 🧩 SQL — Table Structure

**DDL (Data Definition Language)** — *Defines the schema of your database*

```sql
CREATE TABLE IF NOT EXISTS todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER IF NOT EXISTS update_todos_updated_at
AFTER UPDATE ON todos
FOR EACH ROW
BEGIN
  UPDATE todos SET updated_at = CURRENT_TIMESTAMP WHERE id = OLD.id;
END;

```
---
layout: default
---

# 🧩 SQL — Data Manipulation

**DML(Data Manipulation Language)** — *Seed (seed.sql)*

```sql
INSERT INTO todos (title, completed) VALUES
  ('Learn GraphQL in Go', 0),
  ('Compare POST vs PUT', 0),
  ('Push SQL repo', 1);

```

---