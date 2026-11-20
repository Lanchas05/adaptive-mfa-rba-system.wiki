# Sprint 3: Modelado Supervisado, Selección de Variables y Curva ROC

- **Fechas del Sprint:** 9 de noviembre de 2026 – 20 de noviembre de 2026 (2 semanas)
- **Milestone asociado:** `SPRINT 3`
- **Estado:** Completado (`Done`)

---

## 1. Objetivos y Planificación del Sprint

Tras validar con el tutor el salto al aprendizaje supervisado al cierre del Sprint 2, este ciclo se enfocó en entrenar, auditar y optimizar un motor probabilístico de detección de *Account Takeover* (ATO) libre de sesgos estadísticos. El objetivo principal consistió en superar las limitaciones de las reglas estáticas y los modelos lineales mediante ensambles de *Gradient Boosting*, blindar el *pipeline* frente a fugas de datos (*data leakage*) con un particionado cronológico estricto (`60/20/20`), depurar el vector de características mediante *Permutation Importance* y estudio de ablación, y calibrar los umbrales operativos (`[0.35, 0.70]`) para gobernar una política adaptativa **Step-Up MFA** en tres niveles.

---

## 2. Tareas Ejecutadas (Backlog del Sprint)

| ID | Tarea / Issue | Etiquetas | Prioridad | Peso | Fecha Inicio | Fecha Fin |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **#12** | Historia de Usuario - Clasificación probabilística de riesgo de acceso | `HU`, `SIA` | Alta | 2 | 09/11/2026 | 10/11/2026 |
| **#13** | Particionado estratificado y entrenamiento con balanceo de clases | `enhancement`, `KPI` | Máxima | 5 | 09/11/2026 | 10/11/2026 |
| **#14** | Auditoría de métricas de test y ponderación de variables | `DQ`, `KPI` | Alta | 3 | 10/11/2026 | 11/11/2026 |
| **#15** | Comunicación de resultados y feedback técnico con tutor | `agile` | Media | 1 | 12/11/2026 | 12/11/2026 |
| **#16** | Análisis de Curva ROC y Calibración de Thresholds de Probabilidad | `KPI`, `risk` | Alta | 3 | 10/11/2026 | 16/11/2026 |
| **#17** | Optimización de hiperparámetros y función de coste para rascar eficiencia | `enhancement`, `KPI` | Máxima | 5 | 12/11/2026 | 16/11/2026 |
| **#18** | Experimentación con escalado de muestra y nuevas señales de comportamiento | `DQ`, `enhancement` | Alta | 3 | 12/11/2026 | 19/11/2026 |
| **#19** | Reunión de seguimiento y formalización de tutoría TFG (Semana 5) | `agile` | Máxima | 1 | 20/11/2026 | 20/11/2026 |
| **#20** | Actualización de Wiki y documentación técnica de resultados | `documentation`, `KPI` | Media | 2 | 20/11/2026 | 20/11/2026 |

---

## 3. Análisis Técnico y Avances del Sprint

- **Auditoría metodológica y eliminación de *Data Leakage* (#13, #18):** El diagnóstico sobre el dataset reveló tres sesgos críticos: un **95,57% de valores nulos** en `Round-Trip Time [ms]`, un **69,50% de usuarios en arranque en frío (*cold start*)** con un único acceso, y un `User ID` centinela (`-4324475583306591935`) que concentraba el **35,6% del tráfico** agrupando intentos sobre cuentas inexistentes. Para garantizar validez real en producción, se sustituyó el *split* aleatorio por una división cronológica estricta **60% Train / 20% Validación / 20% Test** sobre **600.000 registros**, calculando los mapas de frecuencia (`value_counts`) exclusivamente sobre `Train`.
- **Ingeniería de características y poda final (#14, #18):** Mediante *Permutation Importance* y estudio de ablación en validación, se descartaron las variables de latencia (`RTT`) y los contadores de ventana horaria (`1h`) por introducir desplazamiento temporal (*concept drift*), consolidando un **vector óptimo de 19 variables** (`14` señales base de red/contexto + `5` variables de afinidad histórica por usuario y control de cuenta centinela).
- **Benchmark multi-algoritmo y calibración de costes (#16, #17):** Sustituir el balanceo automático extremo (`10x`) por una penalización controlada (`4x`) con regularización L2 permitió descompresionar las probabilidades de salida (`.predict_proba()`). En el *benchmark* final sobre Test cronológico (`120.000` filas), los ensambles basados en árboles multiplicaron por **2,5x el PR-AUC** del *Baseline Heurístico* (`0.2007`), destacando **XGBoost** (`ROC-AUC = 0.8987`, `PR-AUC = 0.5141`, `Recall = 79,71%`, latencia de `5,3 s`) e **HistGradientBoosting** (`ROC-AUC = 0.8998`, `PR-AUC = 0.5207`, `Recall = 79,82%`). Quedan descartados Regresión Logística y KNN (`Recall = 22,40%` y `166,0 s` de inferencia).
- **Validación operativa Step-Up MFA y acuerdos en Sprint Review (#12, #19):** Al proyectar la política adaptativa en tres bandas (`P < 0.35` Acceso Directo, `0.35 ≤ P < 0.70` Desafío MFA, `P ≥ 0.70` Bloqueo Preventivo) con **XGBoost**, el sistema neutraliza el **86,40% de los ataques** manteniendo el acceso sin fricción para el **82,49% de los usuarios legítimos**. En la reunión con el tutor se acuerda priorizar el **Recall** y el **tiempo de inferencia en Test** para la fase de integración backend, descartar dependencias externas de MFA (como APIs de Google) en favor de estándares agnósticos (TOTP), documentar el flujo **GitFlow** hacia el MVP en `main` y estructurar la gestión bajo un enfoque iterativo tipo **Scrumban / Kanban personal**.