# Databases — UAH (`bases-datos`)

**Relational modeling, PostgreSQL ETL, PL/pgSQL triggers & RBAC** (*Bases de Datos · Universidad de Alcalá, GII · 2025–26*) — end-to-end engineering on a real **Formula 1 historical dataset (638,980 verified records)** across 9 normalized tables, automated JSONB audit triggers, 4-role least-privilege security, and a transactional Python (`psycopg2`) client.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%2B-316192?style=flat-square&logo=postgresql&logoColor=white)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-Triggers_%26_RBAC-E11D48?style=flat-square)
![Python](https://img.shields.io/badge/Python-psycopg2-3776AB?style=flat-square&logo=python&logoColor=white)
![Dataset](https://img.shields.io/badge/F1_Dataset-638%2C980_rows-121417?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

---

## F1 database architecture, dataset & RBAC matrix

![Formula 1 PostgreSQL Database Architecture, ETL, Triggers and RBAC](docs/assets/f1-db-architecture.png)

---

## Relational schema (`pl1final` — PECL1)

Modeled from Extended ER (`Temporada`, `Circuito`, `Escudería`, `Piloto`, `GranPremio`, plus associative N:M entities `Corre`, `Clasificación`, `Vuelta`, `Boxes`) and mapped cleanly into PostgreSQL with composite keys, `ON DELETE RESTRICT`, and `ON UPDATE CASCADE`:

```mermaid
erDiagram
    SEASONS ||--o{ RACES : "hosts (year)"
    CIRCUITS ||--o{ RACES : "located at (circuitRef)"
    RACES ||--o{ RESULTS : records
    DRIVERS ||--o{ RESULTS : scores
    CONSTRUCTORS ||--o{ RESULTS : fields
    RACES ||--o{ QUALIFYING : schedules
    DRIVERS ||--o{ QUALIFYING : qualifies
    RACES ||--o{ LAP_TIMES : logs
    DRIVERS ||--o{ LAP_TIMES : drives
    RACES ||--o{ PIT_STOPS : records
    DRIVERS ||--o{ PIT_STOPS : stops
```

### Two-phase ETL pipeline (`PL1temp` → `pl1final`)

1. **Staging (`PL1temp`):** all 10 raw CSVs load into `TEXT` columns via `\copy ... WITH (FORMAT csv, HEADER, DELIMITER ',', NULL '\N', ENCODING 'UTF-8')` so dirty strings never abort ingestion.
2. **Typed destination (`pl1final`):** creates parent dimension tables (`seasons`, `circuits`, `constructors`, `drivers`, `status`) before dependent fact tables (`races`, `results`, `qualifying`, `lap_times`, `pit_stops`) with explicit `PRIMARY KEY` and `FOREIGN KEY` constraints.
3. **Cleaning & deduplication (`INSERT INTO ... SELECT`):** handles dual null representations (`NULLIF(lat, '')::FLOAT` / `'\N'`), combines date + time with `TO_TIMESTAMP(...)`, translates staging surrogate IDs via `LEFT JOIN` (circuits/status) or strict `JOIN` (races/drivers), and deduplicates legacy CSV rows (e.g. driver `ertl`) using `SELECT DISTINCT ON (tr.name, tr.year, td.driverRef) ORDER BY ... ASC`.
4. **Transactional safety:** wrapped in `BEGIN; ... ROLLBACK;` during testing so failed runs leave the database untouched.

---

## Verified analytical queries (`PECL2` — no `LIMIT`, no window functions)

| # | Query Objective | SQL Technique | Verified Sample Output |
|---|---|---|---|
| **Q1** | Grand Prix count per circuit | `JOIN` + `COUNT` + `GROUP BY` | Monza **`73`** · Monaco **`69`** · Silverstone **`58`** |
| **Q2** | Career totals for Ayrton Senna | `JOIN` + `COUNT` + `SUM` | **`162` GPs** · **`614` points** |
| **Q3** | Young drivers born after `1999-12-31` | `LEFT JOIN` (keeps 0-race drivers) | Yuki Tsunoda **`63`** · Oscar Piastri **`20`** |
| **Q6** | Season champions (2010–2015) | `VistaPuntosPorTemporada` + `MAX` subquery in `JOIN` (no `RANK()`) | 2010 S. Vettel **`256`** · 2011 S. Vettel **`392`** |
| **Q9** | All-time fastest recorded lap | Scalar `MIN("time")` subquery in `WHERE` (no `LIMIT`) | George Russell **`00:55.404`** |

---

## Automation (PL/pgSQL triggers) & security (RBAC)

### 1. JSONB audit trigger (`auditoria_eventos`)
- Captures every `INSERT`, `UPDATE`, and `DELETE` on critical tables (`pl1final.drivers`) via `pl1final.func_trigger_auditoria()` inspecting `TG_OP`.
- Stores `tabla_afectada`, `tipo_evento ('I'|'U'|'D')`, `usuario_db`, `fecha_hora_evento`, `datos_antiguos JSONB`, and `datos_nuevos JSONB`.

### 2. Denormalized points counter (`puntuacion_total_pilotos`)
- `AFTER INSERT` trigger on `results` executes an atomic upsert (`INSERT ... ON CONFLICT DO UPDATE`), keeping cumulative driver standings pre-aggregated for fast reads.

### 3. Role-based access control & Python client (`psycopg2`)
- **`rol_admin_f1`:** full `ALL PRIVILEGES` on `pl1final`.
- **`rol_gestor_f1`:** operational CRUD (`SELECT, INSERT, UPDATE, DELETE`) + sequence usage, no DDL.
- **`rol_analista_f1`:** global read-only (`SELECT`) access.
- **`rol_invitado_f1`:** restricted `SELECT` (`results`, `drivers`, `races`, `VistaPuntosPorTemporada`) with explicit **`REVOKE SELECT` on `lap_times` and `pit_stops`**.
- **Client (`Interfaz.py`):** connects with `conn.autocommit = False`, renders role-aware menus, catches `psycopg2.Error` on denied queries (e.g. Q9 under `rol_invitado_f1`) and executes `conn.rollback()` to reset aborted transactions cleanly.

### Engineering issues solved (documented in PECL2 report)
- **View grant ordering:** integrated `CREATE OR REPLACE VIEW VistaPuntosPorTemporada` before `GRANT SELECT` in `Triggers.sql` to prevent dependency failures for `rol_invitado_f1`.
- **UTF-8 vs WIN1252:** standardized SQL scripts, `psql`, and Python connections on UTF-8 to avoid `UnicodeDecodeError` with accented Spanish/driver names on Windows.

---

## Project structure

```text
bases-datos/
├── docs/assets/
│   └── f1-db-architecture.png            # Dataset, ETL, triggers & RBAC visual
├── pl1-f1-database/
│   ├── PL1_base_de_datos_25_26.pdf       # Practice guide
│   └── PECL1_Nogal_Buchanan-2-9.pdf      # Submitted PECL1 report (ER + ETL SQL)
└── pl2-f1-queries/
    ├── Pl2_base_de_datos_25_26.pdf       # Practice guide
    └── PECL2_DelNogal_Buchanan-2-9.pdf   # Submitted PECL2 report (Queries, Triggers, RBAC, Python)
```

---

<sub>Bases de Datos · Grado en Ingeniería Informática · Universidad de Alcalá (2025–26) · [MIT License](LICENSE)</sub>
