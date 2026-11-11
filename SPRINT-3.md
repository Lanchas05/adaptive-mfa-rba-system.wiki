# Sprint 3: Modelado Supervisado, Selección de Variables y Curva ROC

* **Fechas del Sprint:** 9 de noviembre de 2026 – 13 de noviembre de 2026 (5 días)
* **Milestone asociado:** `SPRINT 3`
* **Estado:** En curso (`In Progress`)

---

## 1. Objetivos y Planificación del Sprint
Implementar el motor predictivo supervisado garantizando el aislamiento estadístico entre entrenamiento (80%) y test (20%), auditar la importancia real de cada característica mediante pruebas de permutación, explorar variables cruzadas y analizar la curva ROC para reducir falsos positivos antes de fijar la matriz de autenticación adaptativa (Step-Up MFA).

---

## 2. Tareas Ejecutadas y en Curso (Backlog del Sprint)

| ID | Tarea / Issue | Etiquetas | Prioridad | Peso | Fecha Inicio | Fecha Fin | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **#12** | HU: Puntuación probabilística continua de riesgo | `HU`, `SIA` | Alta | 2 | 09/11/2026 | 09/11/2026 | `Done` |
| **#13** | Particionado estratificado y entrenamiento con balanceo de clases | `SIA`, `DQ`, `risk` | Maxima | 5 | 09/11/2026 | 10/11/2026 | `Done` |
| **#14** | Auditoría de métricas de test y ponderación de variables | `KPI`, `DQ` | Alta | 3 | 10/11/2026 | 11/11/2026 | `Done` |
| **#15** | Puesta en marcha del repositorio público, licencias y Wiki | `setup`, `documentation`, `compliance` | Alta | 3 | 11/11/2026 | 12/11/2026 | `Done` |
| **#16** | Comunicación de resultados y feedback técnico con tutor (Semana 4) | `agile` | Media | 1 | 12/11/2026 | 12/11/2026 | `Done` |
| **#17** | Análisis de Curva ROC, nuevas variables y calibración de Thresholds | `KPI`, `risk`, `enhancement` | Alta | 3 | 12/11/2026 | 13/11/2026 | `In Progress` |

---

## 3. Análisis Técnico y Avances del Sprint
* **Poda y creación de características:** Mediante *Permutation Importance* sobre ROC-AUC en el conjunto de test, se eliminaron 5 variables con aportación nula o negativa (`prev_failed_login`, `is_new_asn_user`, etc.) y se introdujeron variables cruzadas de alta señal: `asn_x_country_freq` (2ª más importante global con +0.0865 de impacto), `hour_x_country_freq` (4ª posición) y `os_x_browser_freq` (5ª posición).
* **Comparativa de modelos:** Se evaluaron Regresión Logística, KNN ($k=15$), Random Forest regularizado e HistGradientBoosting (estándar y regularizado). KNN quedó descartado por dejar fuera el 64.71% de los ataques. **HistGradientBoosting** lideró con un **ROC-AUC de 0.9205** y un **Recall del 88.38%** (799 de 904 ataques detectados).
* **Optimización del Threshold en la Curva ROC:** El barrido sobre las probabilidades de salida demostró que desplazar el umbral de alerta desde `0.50` hacia el rango `0.65 - 0.70` elimina más de 200 falsos positivos manteniendo un Recall superior al 80.4%.