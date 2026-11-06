# Modelos Supervisados y Métricas de Rendimiento

Esta sección documenta la implementación, entrenamiento y validación de los clasificadores supervisados diseñados para el motor de Autenticación Basada en Riesgo (RBA). El objetivo es inferir la probabilidad continua de riesgo de cada acceso para anticipar intentos de *Account Takeover* (ATO) mitigando el impacto del desbalanceo de clases.

---

## 1. Estrategia de Validación y Tratamiento del Desbalanceo

El conjunto de datos procesado (50.000 registros) se divide mediante una partición estratificada:

* **División 80/20:** 40.000 accesos para el conjunto de entrenamiento (`X_train`, `y_train`) y 10.000 accesos reservados exclusivamente para el conjunto de prueba o examen (`X_test`, `y_test`).
* **Estratificación (`stratify=y`):** Asegura que la proporción original de eventos maliciosos (~9,04%) se preserve de forma idéntica en ambos subconjuntos (904 ataques en el conjunto de test).
* **Balanceo de clases (`class_weight='balanced'`):** Como los accesos legítimos superan en proporción 10:1 a los fraudulentos, se penaliza con mayor severidad el error sobre la clase minoritaria en la función de pérdida de los modelos. Esto evita clasificadores triviales y maximiza la tasa de captura de intrusiones (*Recall*).

---

## 2. Modelos Evaluados

Se comparan tres familias de algoritmos para evaluar el compromiso entre complejidad computacional, explicabilidad y capacidad de generalización:

1. **Regresión Logística (Línea base):** Modelo lineal generalizado que estima el riesgo mediante una combinación lineal ponderada de las características.
2. **Random Forest (200 estimadores):** Ensamble por agregación en paralelo (*Bagging*) de árboles de decisión independientes con selección aleatoria de atributos.
3. **HistGradientBoosting:** Ensamble secuencial basado en histogramas (*Boosting*), optimizado para variables tabulares continuas y desbalanceadas.

---

## 3. Resultados Experimentales en Conjunto de Test (10.000 filas)

Métricas obtenidas sobre el 20% de evaluación independiente (904 ataques reales):

| Algoritmo | Alertas Emitidas | Ataques Cazados (TP) | Falsos Negativos (FN) | % Ataques Dejados Fuera | Falsos Positivos (FP) | Recall (%) | Precisión (%) | F1-Score | ROC-AUC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Regresión Logística** | 4.333 | 717 | 187 | 20.69% | 3.616 | 79.31% | 16.55% | 0.2738 | 0.7192 |
| **Random Forest (200 árboles)** | 797 | 452 | 452 | 50.00% | 345 | 50.00% | **56.71%** | 0.5315 | **0.9109** |
| **HistGradientBoosting** | 2.208 | **793** | **111** | **12.28%** | 1.415 | **87.72%** | 35.91% | 0.5096 | 0.9088 |

### Interpretación de Métricas
* **Capacidad discriminante (ROC-AUC > 0.90):** Tanto Random Forest como HistGradientBoosting demuestran una elevada separación probabilística entre tráfico legítimo y malicioso.
* **Eficacia en detección:** HistGradientBoosting captura el **87.72%** de los accesos fraudulentos, limitando los ataques no detectados a un 12.28%.
* **Gestión de Falsos Positivos:** El volumen de alertas intermedias generado por `class_weight='balanced'` resulta apropiado para el diseño de políticas adaptativas (Step-Up MFA), donde una probabilidad intermedia de riesgo desencadena un desafío de verificación en lugar de bloquear al usuario.

---

## 4. Ponderación e Importancia de Variables

### 4.1. Importancia Relativa en Ensamble de Árboles (Random Forest)
Mide la contribución porcentual media de cada característica en la reducción de impureza (*Gini*) a través de los árboles:

| Variable | Importancia (%) |
| :--- | :--- |
| `ASN_freq` | 25.98% |
| `Country_freq` | 23.22% |
| `Browser Name and Version_freq` | 14.62% |
| `login_hour` | 10.84% |
| `user_delta_rtt` | 10.00% |
| `OS Name and Version_freq` | 8.50% |
| `Device Type_freq` | 2.96% |
| `Login_Success_num` | 1.47% |
| `prev_failed_login` | 1.03% |
| `is_new_device_user` | 0.51% |
| `RTT_clean` | 0.47% |
| `is_new_asn_user` | 0.34% |
| `is_new_country_user` | 0.06% |

La rareza de origen de red (`ASN_freq`) y geográfica (`Country_freq`) concentra casi el 50% de la capacidad predictiva, secundada por la anomalía de latencia de red (`user_delta_rtt`) en el comportamiento del usuario.

### 4.2. Coeficientes Lineales (Regresión Logística)
Dirección del efecto sobre la probabilidad acumulada de ataque ($+$ incrementa el riesgo, $-$ efecto protector de normalidad):

| Variable | Coeficiente |
| :--- | :--- |
| `Device Type_freq` | +0.4567 |
| `ASN_freq` | +0.1867 |
| `is_new_device_user` | -0.0056 |
| `is_new_country_user` | -0.0098 |
| `prev_failed_login` | -0.0221 |
| `OS Name and Version_freq` | -0.0411 |
| `user_delta_rtt` | -0.0964 |
| `RTT_clean` | -0.1043 |
| `is_new_asn_user` | -0.1070 |
| `Login_Success_num` | -0.1808 |
| `login_hour` | -0.2152 |
| `Browser Name and Version_freq` | -0.2517 |
| `Country_freq` | -0.6814 |

Los coeficientes marcan claramente cómo conexiones provenientes de países habituales (`Country_freq` negativo con magnitud -0.6814) actúan reduciendo drásticamente el riesgo asignado.