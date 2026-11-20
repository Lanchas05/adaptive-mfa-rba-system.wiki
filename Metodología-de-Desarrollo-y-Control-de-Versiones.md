## 1. Marco de Trabajo Ágil (Scrum Adaptado)

El proyecto adopta una adaptación de la metodología **Scrum** orientada a proyectos de investigación y desarrollo en ciencia de datos e ingeniería de ciberseguridad:

* **Roles definidos:**
  * **Product Owner / Stakeholder Técnico:** Tutor del TFG, encargado de validar los incrementos, auditar las métricas de negocio y orientar las líneas de refinamiento.
  * **Scrum Master & Developer:** Carlos Lanchas Vera, responsable de la planificación del *Product Backlog*, implementación de los pipelines de datos, entrenamiento de modelos y mantenimiento documental.
* **Gestión visual del trabajo:** Se emplea **GitHub Projects** con estimación de esfuerzo mediante *Story Points* (`Weight`), niveles de prioridad (`Baja`, `Media`, `Alta`, `Maxima`), etiquetado taxonómico (`SIA`, `DQ`, `KPI`, `HU`, `risk`, `setup`, `agile`, `documentation`) y trazabilidad de bloqueos (`Blocked by` / `Parent`).

### Sprints Semanales
El proyecto se organiza en ciclos cortos de una semana o dos (sprints) dependiendo de la acción a realizar. Cada sprint tiene objetivos claros y específicos, como la implementación de funcionalidades clave o la mejora de características existentes.
Al inicio de cada sprint, el equipo revisa los objetivos de la semana y establece tareas a cumplir en función de las prioridades del proyecto.

---

## 2. Flujo de Ramas (Git Flow)

El repositorio estructura su ciclo de vida mediante dos ramas principales:
* **`main`**: Rama estable de producción. Únicamente recibe código auditado, documentado y consolidado al cierre de cada hito.
* **`development`**: Rama principal de integración continua donde se incorporan los scripts experimentales, nuevas características y ajustes de hiperparámetros vinculados mediante referencias directas a las *Issues* (`#ID`).

---

## 3. Historial de Control de Versiones

Siguiendo un esquema de versionado semántico (`vX.Y.Z`), se documentan las acciones, detalles e impactos de cada iteración del repositorio:

### Versión 0.0.x - Inicialización del proyecto

**v0.0.0 — Creación del repositorio (19 Oct 2026)**
* **Acción:** Inicialización del repositorio público `adaptive-mfa-rba-system` y estructura base.
* **Detalles:** Configuración de ramas `main` y `development`, definición de Milestones e Issues iniciales en GitHub Projects.
* **Impacto:** Primer commit estructural sin lógica de modelado.

**v0.0.1 — Configuración de `.gitignore` y entorno (19 Oct 2026)**
* **Acción:** Creación del archivo `.gitignore` y aislamiento del dataset.
* **Detalles:** Exclusión del archivo pesado `rba-dataset.csv`, cachés de Python y artefactos temporales del sistema operativo.
* **Impacto:** Cumplimiento de políticas de almacenamiento y privacidad sin cambios funcionales.

**v0.0.2 — Documentación base y Wiki inicial (20 Oct 2026)**
* **Acción:** Redacción de `README.md` y página `Home` de la Wiki.
* **Detalles:** Definición del alcance del sistema RBA, arquitectura conceptual y descripción de la muestra de 50.000 registros.
* **Impacto:** Solo documental.

---

### Versión 0.1.x - Sprint 1: PoC No Supervisada Global

**v0.1.0 — Script Baseline No Supervisado (23 Oct 2026)**
* **Acción:** Subida de `experiments/01_baseline_unsupervised_poc.py` (Issues `#1`, `#2`, `#4`).
* **Detalles:** Implementación de *Frequency Encoding* global, `StandardScaler` y evaluación de *Isolation Forest, LOF, One-Class SVM* y *DBSCAN*.
* **Impacto:** Primer pipeline ejecutable; identificación empírica de alta tasa de falsos negativos (>88%).

---

### Versión 0.2.x - Sprint 2: Ingeniería Contextual e Histórico por Usuario

**v0.2.0 — Pipeline de características históricas sin Data Leakage (04 Nov 2026)**
* **Acción:** Subida de `experiments/02_unsupervised_with_user_history.py` (Issues `#8`, `#9`).
* **Detalles:** Ordenación cronológica por `User ID`, cálculo de `user_delta_rtt` mediante ventana expansiva desplazada y banderas de nuevas entidades (`is_new_country_user`, `is_new_asn_user`, `is_new_device_user`).
* **Impacto:** Mejora en la calidad del dato (DQ); confirmación de los límites de los algoritmos no supervisados.

**v0.2.1 — Documentación de Ingeniería de Características (06 Nov 2026)**
* **Acción:** Creación de las páginas `Dataset y Entorno` e `Ingeniería de Características` en la Wiki (Issue `#11`).
* **Detalles:** Formalización matemática de las transformaciones y mecanismos de prevención de fuga de datos.
* **Impacto:** Solo documental.

---

### Versión 0.3.x - Sprint 3: Clasificación Supervisada y Curva ROC

**v0.3.0 — Modelos supervisados con balanceo de clases (10 Nov 2026)**
* **Acción:** Implementación de particionado estratificado 80/20 y entrenamiento de *Regresión Logística, Random Forest* e *HistGradientBoosting* con `class_weight='balanced'` (Issues `#12`, `#13`, `#14`).
* **Detalles:** Evaluación sobre 10.000 registros de test ocultos, alcanzando un Recall del 87.72% y ROC-AUC > 0.90.
* **Impacto:** Salto cualitativo en detección de fraude y generación de probabilidades continuas (`.predict_proba()`).

**v0.3.1 — Selección por Permutación, Cruces de Variables y Curva ROC (11 Nov 2026)**
* **Acción:** Depuración de variables ruidosas, adición de cruces (`asn_x_country_freq`, `hour_x_country_freq`, `os_x_browser_freq`), evaluación de KNN y plot de curvas ROC con barrido de umbrales (Issue `#17`).
* **Detalles:** Elevación del ROC-AUC a `0.9205` en *HistGradientBoosting* y análisis de reducción de falsos positivos en la franja de probabilidad `0.65 - 0.70`.
* **Impacto:** Optimización del clasificador final previo a la matriz de políticas Step-Up MFA.

### v0.3.2 — Escalado a 200k registros, LightGBM/XGBoost y calibración 4× (13 Nov 2026)
- **Acción:** Ampliación de la ventana muestral a 200.000 accesos, incorporación de LightGBM y XGBoost, y sustitución del balanceo extremo por penalización controlada (`4×`) con regularización L2 (Issues #17, #18).
- **Detalles:** Inclusión de `ua_freq` e `ip_unique_users_prev` (*Password Spraying*), evaluación conjunta de `ROC-AUC` (~0.92) y `PR-AUC` (~0.57), y descomprensión probabilística para validar los cortes `[0.35, 0.70]`.
- **Impacto:** Estabilización de las desviaciones en *Permutation Importance* y confirmación del límite de separabilidad en telemetría de red.

### v0.3.3 — Poda intermedia de variables de latencia y dispositivo (16 Nov 2026)
- **Acción:** Eliminación de 5 variables con aportación marginal o ruidosa (`RTT_clean`, `user_delta_rtt`, `rtt_ratio_user`, `time_since_last_login` e `is_new_device_user`) tras el análisis de *Permutation Importance* (Issue #14)[cite: 14].
- **Detalles:** Depuración del conjunto base de telemetría de red y contexto (14 señales intermedias) antes de integrar el historial de afinidad por usuario, alcanzando `ROC-AUC = 0.9212` y `PR-AUC = 0.5780` en la evaluación estratificada previa[cite: 14].
- **Impacto:** Supresión de ruido derivado del 95,57% de nulos en `RTT`, preparando una base limpia para incorporar las variables de comportamiento histórico por cuenta[cite: 14].

### v0.3.4 — Auditoría temporal 60/20/20, eliminación de fuga de datos y vector final de 19 variables (19 Nov 2026)
- **Acción:** Rediseño integral del *pipeline* hacia validación cronológica estricta (60% Train / 20% Val / 20% Test) sobre 600.000 registros, codificado de frecuencias sin fuga (*leak-free*) y consolidación del **vector definitivo de 19 variables** (Issues #16, #18)[cite: 11, 12, 14].
- **Detalles:** Incorporación de las 5 señales de afinidad histórica y control de anomalías de cuenta (`user_has_history`, `is_sentinel_user`, `user_country_ratio_prev`, `user_asn_ratio_prev`, `user_ua_ratio_prev`) sobre la base depurada, junto con la comparativa del *Baseline Heurístico (Reglas IAM)* frente a 6 modelos supervisados y simulación operativa **Step-Up MFA**[cite: 11, 12, 14].
- **Impacto:** Eliminación total de *data leakage*; validación realista en producción (`ROC-AUC = 0.8987` – `0.8998`, `PR-AUC = 0.5141` – `0.5207` en Test futuro), neutralizando el **86,40%** de los ataques y manteniendo sin fricción al **82,49%** de los usuarios legítimos[cite: 11, 12, 14].

### v0.3.5 — Cierre documental del Sprint 3 y planificación de arquitectura MVP (20 Nov 2026)
- **Acción:** Actualización integral de la Wiki (`SPRINT 3`, `Modelos Supervisados y Métricas de Rendimiento` e `Historial de Versiones`) tras la reunión de seguimiento con el tutor (Issues #19, #20).
- **Detalles:** Formalización de los criterios de paso a producción (priorización de *Recall* y latencia de inferencia en Test, autenticación MFA agnóstica basada en estándar TOTP, gestión ágil tipo Scrumban/Kanban personal y flujo **GitFlow** hacia el MVP `v1.0.0` en `main`).
- **Impacto:** Solo documental; cierra la fase de experimentación y deja definida la arquitectura para el desarrollo del backend.