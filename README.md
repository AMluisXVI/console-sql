<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Console &amp; SQL — Linux + PostgreSQL"/>

[![Console](https://img.shields.io/badge/Console-Linux%20%7C%20SSH-2E5FA3?style=flat-square&labelColor=000000)](./) [![SQL](https://img.shields.io/badge/SQL-PostgreSQL-4169E1?style=flat-square&labelColor=000000)](./) [![Status](https://img.shields.io/badge/Status-Complete-3fb950?style=flat-square&labelColor=000000)](./) [![Exercises](https://img.shields.io/badge/Exercises-6-58a6ff?style=flat-square&labelColor=000000)](./)

</div>

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

<a id="-at-a-glance--en-resumen"></a>
<img src=".github/readme/s01.svg" width="100%" alt="At a glance · En resumen"/>

| Field · Campo | Detail · Detalle |
|---|---|
| **Type · Tipo** | Console log triage and SQL · Análisis de logs en consola y SQL |
| **Context · Contexto** | TripleTen QA Engineering bootcamp, Sprint 7 |
| **Tools · Herramientas** | Linux CLI (grep, mkdir, redirects), PostgreSQL |
| **Scope · Alcance** | 2 console exercises, 4 SQL queries on the Chicago Taxi DB · 2 ejercicios de consola, 4 consultas SQL sobre Chicago Taxi DB |
| **Result · Resultado** | Every query and command documented with its result · Cada consulta y comando documentado con su resultado |
| **Skills · Habilidades** | grep and log filtering, GROUP BY / HAVING, CASE WHEN, JOINs · grep y filtrado de logs, GROUP BY / HAVING, CASE WHEN, JOINs |

<a id="-english"></a>
<img src=".github/readme/s02.svg" width="100%" alt="English"/>


### The Problem

**A server goes down at 2 AM. Logs show HTTP 500 errors. The developer is asleep. What do you do?**

Most manual testers can't answer that. They test the UI, they file bugs in Jira, but when the issue is in a log file — "find all requests from IP range 233.201.* in December 2019" — they don't have the tools.

This project isn't about finding bugs in an application. It's about having the **backend investigation skills** that separate a button-clicker from a QA engineer who can triage a production incident.

### Why This Matters

A QA engineer who can SSH into a server, grep through logs, separate 400 from 500 errors, and write a SQL query to find anomalies — that person is not waiting for a developer to investigate. **They investigate themselves.**

The skills in this project are the difference between:
- "There's an error" → "There are 2 client errors (400) and 2 server errors (500) in the Dec 30 log, separated into files by type."
- "I think something is wrong with pricing" → "Flash Cab had 19,558 trips on Nov 15–16. Here's the query. Here's the result."

### The Approach — Scope & Cuts

**6 exercises across 2 areas:**

#### Part 1 — Console & Log Investigation (2 exercises)

| # | Exercise | Command / Technique |
|---|---|---|
| 1 | Find requests from IP range `233.201.*` | `grep -r "233\.201" logs/2019/12/` |
| 2 | Incident log triage (2019-12-30) | `mkdir bug1/events/` · `grep " 400 " > 400.txt` · `grep " 500 " > 500.txt` |

#### Part 2 — SQL Queries (4 exercises)

| # | Exercise | Technique |
|---|---|---|
| 1 | Count total distinct vehicles | `SELECT COUNT(DISTINCT vehicle_id) FROM cabs;` |
| 2 | Companies with fewer than 100 cars | `GROUP BY` + `HAVING` + `ORDER BY` |
| 3 | Weather conditions for 2017-11-05 | `CASE WHEN` + `LIKE` + `BETWEEN` |
| 4 | Trips per company (2017-11-15 to 16) | `INNER JOIN` + aggregation |

**Database:** Chicago Taxi DB — 4 tables (neighborhoods, cabs, trips, weather_records), real-world schema.

**What was cut:**
- No UI testing — this is backend-only investigation skills
- No automation framework — the tools are the CLI and SQL itself
- No complex multi-join queries — the focus is on clear, readable SQL patterns

> 2 console exercises, 4 SQL queries. Small scope, but each exercise demonstrates a real skill that maps to a real incident scenario.

### Tools — Chosen by Need

| Tool | Why, Not Just What |
|---|---|
| **Linux Terminal** | The universal interface for server investigation. SSH, grep, redirects — no GUI needed. |
| **PostgreSQL** | Industry-standard relational database. The skills transfer to MySQL, SQL Server, etc. |
| **Chicago Taxi DB** | A real-world dataset with a genuine schema. Not a toy example — actual trip data. |

No IDE, no test runner, no fancy tooling. Just the terminal and the database. When you're investigating a production incident, that's all you have.

### How It Was Broken Down

2 independent sessions:

**Session 1 — Console & Logs** (2 exercises, ~30 min):
- Exercise 1: Find requests from a specific IP range using recursive grep
- Exercise 2: Create incident directory, extract logs for a specific date, separate HTTP error types

**Session 2 — SQL Queries** (4 exercises, ~1 hour):
- Query 1: Simple aggregation (`COUNT(DISTINCT)`)
- Query 2: Grouped aggregation with filter (`GROUP BY` + `HAVING`)
- Query 3: Conditional logic (`CASE WHEN`)
- Query 4: Multi-table join (`INNER JOIN` + aggregation)

Each query builds on the previous one in complexity, but each is independent and completable in isolation.

### The Results

| Area | Exercises | Key Result |
|---|---|---|
| Console & Logs | 2 | 3 IP matches found across December logs. 2 client errors + 2 server errors separated by type. |
| SQL — Vehicles | 1 | 5,500 unique vehicles in the database |
| SQL — Companies <100 | 1 | 21 taxi companies with fewer than 100 cars |
| SQL — Weather | 1 | 21 hourly records classified as Bad (7) or Good (14) |
| SQL — Trips by Company | 1 | Flash Cab: 19,558 trips in the weekend. Full ranking by trips amount. |

All exercises documented in `test-cases/` workbook and `exercises/` PDFs with full commands, queries, and result tables.

<a id="-español"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Español"/>


### El Problema

**Un servidor se cae a las 2 AM. Los logs muestran errores HTTP 500. El desarrollador está dormido. ¿Qué haces?**

La mayoría de los testers manuales no pueden responder eso. Prueban la UI, reportan bugs en Jira, pero cuando el problema está en un archivo de log — "encontrá todas las solicitudes del rango IP 233.201.* en diciembre 2019" — no tienen las herramientas.

Este proyecto no es sobre encontrar bugs en una aplicación. Es sobre tener las **habilidades de investigación backend** que separan a un cliqueador de botones de un ingeniero de QA que puede triagear un incidente de producción.

### Por Qué Importa

Un ingeniero de QA que puede hacer SSH a un servidor, usar grep en logs, separar errores 400 de 500, y escribir una consulta SQL para encontrar anomalías — esa persona no espera a que un desarrollador investigue. **Investiga él mismo.**

Las habilidades de este proyecto son la diferencia entre:
- "Hay un error" → "Hay 2 errores de cliente (400) y 2 errores de servidor (500) en el log del 30 de diciembre, separados en archivos por tipo."
- "Creo que algo está mal con los precios" → "Flash Cab tuvo 19,558 viajes el 15–16 de noviembre. Acá está la consulta. Acá está el resultado."

### El Enfoque — Alcance y Recortes

**6 ejercicios en 2 áreas:**

#### Parte 1 — Consola e Investigación de Logs (2 ejercicios)

| # | Ejercicio | Comando / Técnica |
|---|---|---|
| 1 | Encontrar solicitudes del rango IP `233.201.*` | `grep -r "233\.201" logs/2019/12/` |
| 2 | Triage de incidente en log (2019-12-30) | `mkdir bug1/events/` · `grep " 400 " > 400.txt` · `grep " 500 " > 500.txt` |

#### Parte 2 — Consultas SQL (4 ejercicios)

| # | Ejercicio | Técnica |
|---|---|---|
| 1 | Contar vehículos distintos totales | `SELECT COUNT(DISTINCT vehicle_id) FROM cabs;` |
| 2 | Empresas con menos de 100 autos | `GROUP BY` + `HAVING` + `ORDER BY` |
| 3 | Condiciones climáticas del 2017-11-05 | `CASE WHEN` + `LIKE` + `BETWEEN` |
| 4 | Viajes por empresa (2017-11-15 a 16) | `INNER JOIN` + agregación |

**Base de datos:** Chicago Taxi DB — 4 tablas (neighborhoods, cabs, trips, weather_records), esquema del mundo real.

**Lo que se recortó:**
- Sin pruebas de UI — esto son habilidades de investigación backend
- Sin framework de automatización — las herramientas son la CLI y SQL
- Sin consultas multi-join complejas — el foco está en patrones SQL claros y legibles

> 2 ejercicios de consola, 4 consultas SQL. Alcance chico, pero cada ejercicio demuestra una habilidad real que se aplica a un escenario de incidente real.

### Stack — Elegido por Necesidad

| Herramienta | Por Qué, No Solo Qué |
|---|---|
| **Terminal Linux** | La interfaz universal para investigación de servidores. SSH, grep, redirecciones — sin GUI. |
| **PostgreSQL** | Base de datos relacional estándar de la industria. Las habilidades transferibles a MySQL, SQL Server, etc. |
| **Chicago Taxi DB** | Un dataset del mundo real con un esquema genuino. No es un ejemplo de juguete — datos reales de viajes. |

Sin IDE, sin test runner, sin herramientas fancy. Solo la terminal y la base de datos. Cuando investigas un incidente en producción, eso es todo lo que tienes.

### Cómo se Fragmentó

2 sesiones independientes:

**Sesión 1 — Consola y Logs** (2 ejercicios, ~30 min):
- Ejercicio 1: Encontrar solicitudes de un rango IP específico con grep recursivo
- Ejercicio 2: Crear directorio de incidente, extraer logs de una fecha, separar errores HTTP por tipo

**Sesión 2 — Consultas SQL** (4 ejercicios, ~1 hora):
- Consulta 1: Agregación simple (`COUNT(DISTINCT)`)
- Consulta 2: Agregación agrupada con filtro (`GROUP BY` + `HAVING`)
- Consulta 3: Lógica condicional (`CASE WHEN`)
- Consulta 4: Join multi-tabla (`INNER JOIN` + agregación)

Cada consulta aumenta en complejidad, pero cada una es independiente y completable de forma aislada.

### Los Resultados

| Área | Ejercicios | Resultado Clave |
|---|---|---|
| Consola y Logs | 2 | 3 IPs encontradas en logs de diciembre. 2 errores de cliente + 2 de servidor separados por tipo. |
| SQL — Vehículos | 1 | 5,500 vehículos únicos en la base de datos |
| SQL — Empresas <100 | 1 | 21 empresas de taxi con menos de 100 autos |
| SQL — Clima | 1 | 21 registros horarios clasificados como Malo (7) o Bueno (14) |
| SQL — Viajes por Empresa | 1 | Flash Cab: 19,558 viajes en el fin de semana. Ranking completo. |

Todos los ejercicios documentados en el workbook `test-cases/` y en los PDFs de `exercises/` con comandos completos, consultas y tablas de resultados.

<a id="-deliverables--entregables"></a>
<img src=".github/readme/s04.svg" width="100%" alt="Deliverables · Entregables"/>


| File · Archivo | What it contains · Qué contiene |
|---|---|
| [`test-cases/Luis_Manco_Sprint7_Console_SQL_v1.xlsx`](test-cases/Luis_Manco_Sprint7_Console_SQL_v1.xlsx) | Commands, queries and results · Comandos, consultas y resultados |
| [`exercises/Sprint7_console_SQL_doc.pdf`](exercises/Sprint7_console_SQL_doc.pdf) | Full write-up of the console and SQL tasks · Documento completo de las tareas de consola y SQL |
| [`exercises/Sprint7_SQL_companies_under100.pdf`](exercises/Sprint7_SQL_companies_under100.pdf) | Companies with fewer than 100 cars · Empresas con menos de 100 autos |
| [`exercises/Sprint7_SQL_weather_exercise3.pdf`](exercises/Sprint7_SQL_weather_exercise3.pdf) | Weather classification query · Consulta de clasificación del clima |

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
