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