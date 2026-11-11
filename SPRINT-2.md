# Sprint 2: No Supervisado con Registro Histórico de Usuario

* **Fechas del Sprint:** 2 de noviembre de 2026 – 6 de noviembre de 2026 (5 días)
* **Milestone asociado:** `SPRINT 2`
* **Estado:** Completado (`Done`)

---

## 1. Objetivos y Planificación del Sprint
Tras evidenciar la ceguera contextual en el Sprint 1, este ciclo se centró en diseñar un módulo de ingeniería de características capaz de reconstruir el perfil histórico de cada cuenta (`User ID`) respetando estrictamente el orden cronológico para evitar fuga de información del futuro (*data leakage*), reevaluando posteriormente los algoritmos no supervisados.

---

## 2. Tareas Ejecutadas (Backlog del Sprint)

| ID | Tarea / Issue | Etiquetas | Prioridad | Peso | Fecha Inicio | Fecha Fin |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **#7** | HU: Evaluación de anomalías contextuales por cuenta | `HU`, `SIA` | Alta | 3 | 02/11/2026 | 03/11/2026 |
| **#8** | Ingeniería de características históricas y prevención de fuga de datos | `enhancement`, `DQ`, `risk` | Maxima | 5 | 02/11/2026 | 04/11/2026 |
| **#9** | Re-evaluación de algoritmos no supervisados con vector contextual | `KPI`, `SIA` | Alta | 5 | 04/11/2026 | 05/11/2026 |
| **#10** | Reunión de seguimiento con tutor (Semana 3) | `agile` | Media | 1 | 06/11/2026 | 06/11/2026 |
| **#11** | Documentación de la ingeniería de características | `documentation`, `DQ` | Media | 2 | 06/11/2026 | 06/11/2026 |

---

## 3. Análisis Técnico y Conclusiones del Sprint
* Se implementó la desviación de latencia por usuario (`user_delta_rtt`) mediante ventanas expansivas desplazadas (`shift(1).expanding().mean()`) y banderas dinámicas de primera aparición para país, ASN y huella de dispositivo (`Browser + OS + Device`).
* Al reejecutar *Isolation Forest* y *LOF* sobre el vector enriquecido de 13 variables, se comprobó que las anomalías estadísticas seguían dominadas por usuarios legítimos itinerantes (viajeros o cambios de red móvil), dejando fuera cerca del 90% de los ataques reales.
* **Acuerdo en Sprint Review (#10):** Se validó con el tutor el paso definitivo a clasificadores supervisados utilizando la etiqueta combinada `Is Attack IP | Is Account Takeover` junto con estrategias de compensación de clases (`class_weight='balanced'`).