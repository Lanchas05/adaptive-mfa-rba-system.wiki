# Sprint 1: PoC de Detección No Supervisada Global

* **Fechas del Sprint:** 19 de octubre de 2026 – 30 de octubre de 2026 (12 días)
* **Milestone asociado:** `SPRINT 1`
* **Estado:** Completado (`Done`)

---

## 1. Objetivos y Planificación del Sprint
El objetivo principal de este primer sprint fue configurar el entorno experimental sobre una muestra representativa de 50.000 accesos del *RBA Dataset* y verificar si los algoritmos clásicos de detección de anomalías no supervisados podían aislar intentos de *Account Takeover* (ATO) e IPs maliciosas sin depender de etiquetas previas ni historial individualizado.

---

## 2. Tareas Ejecutadas (Backlog del Sprint)

| ID | Tarea / Issue | Etiquetas | Prioridad | Peso | Fecha Inicio | Fecha Fin |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **#1** | Configuración del entorno de experimentación y carga del RBA Dataset | `setup`, `DQ` | Alta | 3 | 19/10/2026 | 21/10/2026 |
| **#2** | Implementación del baseline no supervisado sin contexto histórico | `SIA` | Maxima | 5 | 21/10/2026 | 23/10/2026 |
| **#3** | Reunión de seguimiento con tutor (Semana 1) | `agile` | Media | 1 | 23/10/2026 | 23/10/2026 |
| **#4** | Auditoría de KPIs y tasa de falsos negativos en baseline | `KPI`, `DQ`, `risk` | Alta | 3 | 26/10/2026 | 29/10/2026 |
| **#5** | Reunión de seguimiento con tutor (Semana 2) | `agile` | Media | 1 | 30/10/2026 | 30/10/2026 |
| **#6** | Documentación técnica del descarte de la PoC | `documentation` | Media | 2 | 30/10/2026 | 30/10/2026 |

---

## 3. Análisis Técnico y Conclusiones del Sprint
* Se evaluaron **Isolation Forest** (contaminación 5% y 10%), **Local Outlier Factor** (50 y 100 vecinos), **One-Class SVM** (`nu=5%`) y **DBSCAN**.
* El mejor modelo (*LOF con 100 vecinos*) únicamente logró capturar **525 ataques de los 4.520 reales** presentes en la muestra (un **Recall del 11.61%**), generando 4.474 falsos positivos.
* **Causa raíz identificada:** Un ataque ATO suele originarse desde países, navegadores y sistemas operativos comunes a nivel global. Al no evaluar si ese país o red es anómalo *para ese usuario específico*, el modelo clasifica el ataque como tráfico normal (*inlier*).