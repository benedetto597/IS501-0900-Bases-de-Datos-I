# IS-501 Databases I

![MySQL](https://img.shields.io/badge/MySQL-5.7%20%7C%20MariaDB%2010.3-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Complete coursework archive for **Databases I (IS-501)**, covering conceptual and relational data modeling, SQL schema/query design, programmable database objects (views, stored procedures, cursors, triggers), and Python-to-MySQL integration. Includes 38 SQL scripts, Jupyter review notebooks, ER diagrams, and the dual-database schema for the final drawing-repository project.

> University coursework — UNAH IS-501 Databases I (III PAC 2020, Section 0900). Preserved as a historical learning archive.

## Overview

This repository organizes lecture notes, reading guides, practice exercises, runnable SQL/Python examples, and project artifacts from the 5-credit **IS-501 Databases I** course at the National Autonomous University of Honduras (UNAH), taught by Eng. José Manuel Inestroza.

The course was split into two equal-weight units (50% each):

- **Unit I — Foundations, Modeling, and Core SQL**: Conceptual and Entity-Relationship (ER) modeling, relational algebra, normalization, DDL/DML syntax, data types (`ENUM`, `JSON`, numeric/temporal types), aggregations, subqueries, and joins.
- **Unit II — Procedural SQL and Application Integration**: Regular expressions (`RLIKE`) and JSON extraction (`JSON_EXTRACT`/`JSON_UNQUOTE`), `CASE` expressions, virtual tables (views), recursive stored procedures, cursors, `AFTER INSERT` triggers, synthetic bulk data generation, and object-oriented Python database access with `mysql-connector-python`.

## Features

### Repository contents by folder

| Folder | Topic & contents |
|---|---|
| [`Clases/`](Clases/) | Dated lecture notes (`.odt`, `.pdf`, `.docx`), concept summaries, and in-class code snapshots from September to December 2020 across Unit I and Unit II. |
| [`Ejemplos/`](Ejemplos/) | Numbered hands-on labs (`003`–`007` in Unit I; `009`–`016` in Unit II) plus textbook sample schemas (*Learning SQL* and *SQL: The Complete Reference*). |
| [`Ejercicios/`](Ejercicios/) | Graded ER modeling and SQL exercises with diagram exports and full DDL/DML scripts: `ClosetDB` (wardrobe inventory) and `DispenserDB` (vending machine sales and receipts). |
| [`Guías Lecturas/`](Gu%C3%ADas%20Lecturas/) | Six Unit I reading guides (database fundamentals, SQL basics, relational algebra) and three Unit II reading guides (SQL & host languages, views, MySQL triggers). |
| [`Proyecto/`](Proyecto/) | Final project artifacts: dual MySQL schema DDL (`project_db.sql`), starter Python Tkinter/Turtle GUI and `py7zr` compression snippets, functional requirements (`Faltantes.txt`), analysis notes, and demo recordings. |
| [`Repaso/`](Repaso/) | Unit II exam review materials, including regular-expression notes, PDF summaries, and the interactive Jupyter notebook `Repaso_Unidad_II_Noviembre.ipynb`. |
| [`Documentos/`](Documentos/) | Reference manuals and textbooks used throughout the term (Elmasri & Navathe, Silberschatz, Beaulieu, MySQL 5.7 Reference Manual, GNU Bash Reference Manual). |

### Highlighted SQL & Python labs

- **Unit I (`003`–`007`, `Ejercicio #1`)**: Multi-table task-list modeling (`EmpresaBD` with draw.io ER diagram), referential integrity (`GameCatalogue`), MySQL data types including `JSON` (`SQLTesting`), and grouped/joined inventory queries (`InformationTechnologies`).
- **Unit II (`009`–`016`)**: Recursive `sp_factorial` stored procedure (`009`), `CASE` and JSON field extraction (`010`), `RLIKE` regex classification on JSON student records (`011`), OOP MySQL client wrapper in Python (`012`), analytical SQL views queried from Python (`013`), 1,051,200-row synthetic sensor data generator (`014`), cursor-based temperature summarization (`015`), and `AFTER INSERT` trigger processing (`016`).

## Architecture

The main course project (`Proyecto/Base de datos/30-11-2020/project_db.sql`) models a multi-user vector drawing application backed by two mirrored MySQL databases: `ImageDatabase` (primary operational store) and `BackupImageDatabase` (backup store intended for compressed drawing backups alongside the primary JSON store).

```mermaid
erDiagram
    Binnacle ||--o{ Manager : "logs actions for"
    Binnacle ||--o{ Operator : "logs actions for"
    Operator ||--o{ Graphics : "creates"

    Binnacle {
        int id PK "Auto-increment audit log ID"
        json jso_acciones "User action audit trail"
    }

    Manager {
        int id PK "Auto-increment admin ID"
        varchar var_userName "Admin username (30 chars)"
        varchar var_password "Admin password (30 chars)"
        int id_binnacle FK "References Binnacle.id"
    }

    Operator {
        int id PK "Auto-increment operator ID"
        int id_user "Linked user identifier"
        date date_dateAdmission "Admission date"
        int id_binnacle FK "References Binnacle.id"
    }

    Graphics {
        int id PK "Auto-increment drawing ID"
        json jso_graph "Drawing serialized as JSON"
        int id_operator FK "References Operator.id"
    }

    DrawingSettings {
        varchar var_penColor "Pen color (50 chars)"
        varchar var_fillColor "Fill color (50 chars)"
    }
```

| Entity | Role in `ImageDatabase` / `BackupImageDatabase` |
|---|---|
| `Binnacle` | Stores JSON audit entries (`jso_acciones`) for authentication, drawing CRUD, settings updates, and user management. |
| `Manager` | Administrator accounts with foreign key `MAN_BIN_FK` to `Binnacle(id)` (`ON UPDATE CASCADE`, `ON DELETE RESTRICT`). |
| `Operator` | Standard drawing users with admission date and foreign key `OPE_BIN_FK` to `Binnacle(id)` (`ON UPDATE CASCADE`, `ON DELETE RESTRICT`). |
| `Graphics` | Drawings stored as JSON documents (`jso_graph`), owned by an operator via `GRA_OPE_FK` to `Operator(id)`. |
| `DrawingSettings` | Standalone configuration table holding global pen and fill colors (`var_penColor`, `var_fillColor`) managed by administrators. |

> Note: In the committed DDL snapshot (`project_db.sql`), `BackupImageDatabase` mirrors the exact five tables and JSON column definition of `ImageDatabase`, while the SQL header comment and `Proyecto/Faltantes.txt` document the target design of storing compressed backup files via Python (`py7zr`) alongside the Tkinter/Turtle desktop client (`Proyecto/Código dado/`).

## Tech stack

| Layer | Technology |
|---|---|
| Relational DBMS | MySQL 5.7 / MariaDB 10.3+ (InnoDB, UTF-8) |
| Data modeling & diagrams | MySQL Workbench, draw.io (`.drawio`) |
| Application & scripting | Python 3, `mysql-connector-python`, `tkinter`, `turtle`, `py7zr` |
| Interactive notebooks | Jupyter Notebook / JupyterLab (`.ipynb`) |
| Environment & docs | Linux (Debian / Ubuntu) / Termux, GNU Bash, Markdown, PDF, LibreOffice (`.odt`) |

## Getting started

This repository is an academic archive of standalone SQL scripts, notebooks, and coursework snippets rather than a single deployable application. Some classroom SQL drafts retain minor original typos (for example, `IF NOT EXIST` in `004/ejercicio.sql` or a trailing `:` on `CREATE DATABASE` in `003/EjercicioDDS.sql`), and `Proyecto/` contains the schema DDL and starter GUI scripts rather than a packaged final executable.

### Prerequisites

- MySQL 5.7+ or MariaDB 10.3+ client/server
- Python 3.7+ with `mysql-connector-python` (for labs `012` and `013`) and `py7zr` (for `Proyecto/Código dado/compress-test.py`)
- Jupyter Notebook or JupyterLab (optional; GitHub also renders `.ipynb` files directly)

### Clone and run SQL scripts

```bash
git clone https://github.com/benedetto597/IS501-0900-Bases-de-Datos-I.git
cd IS501-0900-Bases-de-Datos-I

# Load the final project database schema (ImageDatabase and BackupImageDatabase)
mysql -u <your-user> -p < "Proyecto/Base de datos/30-11-2020/project_db.sql"

# Run a self-contained Unit II lab (tables, stored procedure, trigger, and demo query)
mysql -u <your-user> -p < "Ejemplos/II Unidad/016/0_tables.sql"
mysql -u <your-user> -p < "Ejemplos/II Unidad/016/1_storedProcedure.sql"
mysql -u <your-user> -p < "Ejemplos/II Unidad/016/2_trigger.sql"
mysql -u <your-user> -p < "Ejemplos/II Unidad/016/3_run.sql"
```

> **Windows PowerShell note:** PowerShell does not support `<` input redirection for external commands. Pipe the file instead:
> `Get-Content "Proyecto/Base de datos/30-11-2020/project_db.sql" | mysql -u <your-user> -p`

### Run Python + MySQL examples (`012` & `013`)

```bash
pip install mysql-connector-python

# Load the sample Example.Measure table and views first
mysql -u <your-user> -p < "Ejemplos/II Unidad/012/Data.sql"
mysql -u <your-user> -p < "Ejemplos/II Unidad/013/DMS.sql"

# Update host/port/user/credentials in Ejemplos/II Unidad/012/main.py, then run:
python "Ejemplos/II Unidad/012/main.py"
```

### Regenerate the bulk dataset (`014`)

The 51 MB synthetic SQL file `Ejemplos/II Unidad/014/data.sql` (1,051,200 one-minute temperature readings across two years) is intentionally gitignored. Follow the one-line Python regeneration command in [`Ejemplos/II Unidad/014/README.md`](Ejemplos/II%20Unidad/014/README.md).

### Browse Jupyter notebooks

```bash
pip install notebook
jupyter notebook "Repaso/Repaso_Unidad_II_Noviembre.ipynb"
```

## Project structure

```text
.
├── Clases/
│   ├── I Unidad/               # Concept summaries and dated Sept–Oct 2020 lecture notes
│   └── II Unidad/              # Oct–Dec 2020 SQL, Python, and notebook lecture snapshots
├── Documentos/
│   └── Libros/                 # Reference manuals and database textbooks (PDF)
├── Ejemplos/
│   ├── I Unidad/               # Labs 003–007, Ejercicio #1, and textbook sample DB scripts
│   └── II Unidad/              # Labs 009–016 (SPs, CASE, regex, Python OOP, views, cursors, triggers)
├── Ejercicios/
│   ├── Ejercicio N1/           # ClosetDB ER diagram and DDL/DML solution
│   └── Ejercicio N2/           # DispenserDB ER diagram and DDL/DML solution
├── Guías Lecturas/
│   ├── Unidad I/               # 6 reading guides on fundamentals, SQL, and relational algebra
│   └── Unidad II/              # 3 reading guides on host languages, views, and triggers
├── Proyecto/
│   ├── Base de datos/          # Final project MySQL schema (ImageDatabase & BackupImageDatabase)
│   ├── Código dado/            # Starter Python Tkinter/Turtle drawing & py7zr compression scripts
│   ├── Documentación de Análisis/  # Project design notes
│   ├── Video/                  # Final project demonstration recordings (MP4)
│   └── Faltantes.txt           # Functional requirements checklist
├── Repaso/                     # Unit II study notes, regex guide, and review Jupyter notebook
└── LICENSE                     # MIT license
```

## License

[MIT](LICENSE) © 2020 Edgar Benedetto
