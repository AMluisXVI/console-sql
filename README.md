# 🖥️ Console & SQL — Linux + PostgreSQL

**TripleTen QA Engineering Bootcamp**
👤 Luis Manco

[![Console](https://img.shields.io/badge/Console-Linux%20%7C%20SSH-2E5FA3?style=flat-square)](./)
[![SQL](https://img.shields.io/badge/SQL-PostgreSQL-4169E1?style=flat-square)](./)
[![Status](https://img.shields.io/badge/Status-Complete-green?style=flat-square)](./)
[![Exercises](https://img.shields.io/badge/Exercises-6-blue?style=flat-square)](./)

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

---

## 🇺🇸 English

### Project Description

This project covers three core backend QA skills: navigating a Linux server via SSH, filtering and triaging server logs using the command line, and querying a relational database with SQL. All tasks are applied to real-world scenarios: a production log incident investigation and a Chicago taxi trip database.

### Skills Demonstrated

| Area | Tools / Concepts |
|---|---|
| Linux CLI | `cd`, `ls`, `mkdir`, `cat`, `grep -r`, output redirection `>` |
| SSH | Remote server connection, terminal session management |
| Log analysis | Recursive log search, date filtering, HTTP status code triage |
| SQL | `SELECT`, `COUNT DISTINCT`, `GROUP BY`, `HAVING`, `ORDER BY`, `CASE WHEN`, `INNER JOIN`, `BETWEEN` |
| Database | Relational schema understanding, multi-table queries, aggregate functions |

### Database Schema — Chicago Taxi DB

```
neighborhoods          cabs                    trips                        weather_records
─────────────────      ────────────────────    ─────────────────────────    ─────────────────────
neighborhood_id (PK)   cab_id (PK)             trip_id (PK)                 record_id (PK)
name                   vehicle_id              cab_id (FK → cabs)           ts
                       company_name            start_ts                     temperature
                                               end_ts                       description
                                               duration_seconds
                                               miles
                                               pickup_location_id (FK → neighborhoods)
                                               dropoff_location_id (FK → neighborhoods)
```

### Exercises

#### Part 1 — Console & Log Investigation

| # | Exercise | Concept |
|---|---|---|
| 1 | Find requests from IP range 233.201.* | Recursive grep, regex escaping |
| 2 | Incident log triage (2019-12-30) | Output redirection, HTTP status code separation |

#### Part 2 — SQL Queries

| # | Exercise | Concept |
|---|---|---|
| 1 | Count total distinct vehicles | `COUNT(DISTINCT)` |
| 2 | Companies with fewer than 100 cars | `GROUP BY`, `HAVING`, `ORDER BY` |
| 3 | Weather conditions for 2017-11-05 | `CASE WHEN`, `LIKE`, `BETWEEN` |
| 4 | Trips per company (2017-11-15 to 16) | `INNER JOIN`, aggregation |

### Project Files

| File | Description |
|---|---|
| `test-cases/Luis_Manco_Sprint7_Console_SQL_v1.xlsx` | Consolidated workbook — theory, commands, queries and result tables (EN + ES sheets) |
| `exercises/Sprint7_console_SQL_doc.pdf` | Console and SQL exercise document with commands and outputs |
| `exercises/Sprint7_SQL_companies_under100.pdf` | SQL query results — companies with fewer than 100 vehicles |
| `exercises/Sprint7_SQL_weather_exercise3.pdf` | SQL query results — weather condition classification |

### Tools Used

| Tool | Purpose |
|---|---|
| Linux Terminal | SSH, navigation, log search, redirection |
| PostgreSQL | Relational database queries |
| Chicago Taxi DB | Database under analysis |

---

## 🇪🇸 Español

### Descripción del Proyecto

Este proyecto cubre tres habilidades fundamentales de QA backend: navegación en servidores Linux vía SSH, filtrado y clasificación de registros de servidor usando la línea de comandos, y consultas a bases de datos relacionales con SQL. Todas las tareas se aplican a escenarios reales: una investigación de incidencias en registros de producción y una base de datos de viajes en taxi de Chicago.

### Habilidades Demostradas

| Área | Herramientas / Conceptos |
|---|---|
| CLI de Linux | `cd`, `ls`, `mkdir`, `cat`, `grep -r`, redirección de salida `>` |
| SSH | Conexión a servidores remotos, gestión de sesiones |
| Análisis de logs | Búsqueda recursiva, filtrado por fecha, clasificación de códigos HTTP |
| SQL | `SELECT`, `COUNT DISTINCT`, `GROUP BY`, `HAVING`, `ORDER BY`, `CASE WHEN`, `INNER JOIN`, `BETWEEN` |
| Base de datos | Comprensión de esquemas relacionales, consultas multitabla, funciones de agregación |

### Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `test-cases/Luis_Manco_Sprint7_Console_SQL_v1.xlsx` | Libro consolidado — teoría, comandos, consultas y tablas de resultados (hojas EN + ES) |
| `exercises/Sprint7_console_SQL_doc.pdf` | Documento de ejercicios de consola y SQL con comandos y resultados |
| `exercises/Sprint7_SQL_companies_under100.pdf` | Resultados de consulta SQL — empresas con menos de 100 vehículos |
| `exercises/Sprint7_SQL_weather_exercise3.pdf` | Resultados de consulta SQL — clasificación de condiciones climáticas |

---

> 📚 Project developed as part of the **TripleTen QA Engineering Bootcamp**
