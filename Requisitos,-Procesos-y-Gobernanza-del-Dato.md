# Especificación de Requisitos, Procesos y Gobernanza del Dato

Esta sección define la integración del motor de Autenticación Basada en Riesgo (RBA) dentro de la arquitectura del Sistema de Información, estableciendo sus requisitos, el flujo de negocio y el control de calidad y privacidad del dato.

---

## 1. Requisitos del Sistema

### 1.1. Requisitos Funcionales (RF)
* **RF-01 (Ingesta de telemetría de conexión):** El sistema debe recibir en cada intento de inicio de sesión los metadatos de red (`IP/ASN`, `Country`, `RTT`), huella de cliente (`Browser`, `OS`, `Device Type`), marca temporal (`Login Timestamp`) y resultado primario de la credencial (`Login Successful`).
* **RF-02 (Cálculo de contexto histórico por usuario):** El sistema debe contrastar los metadatos entrantes con el perfil histórico del `User ID` para calcular desviaciones de latencia (`user_delta_rtt`), tiempo entre conexiones (`time_since_last_login`) y frecuencias combinadas (`asn_x_country_freq`, `hour_x_country_freq`).
* **RF-03 (Inferencia probabilística de riesgo):** El clasificador supervisado debe emitir una puntuación continua de riesgo $P \in [0.0, 1.0]$ mediante `.predict_proba()` para cada transacción.
* **RF-04 (Asignación de política adaptativa Step-Up MFA):** El motor de reglas debe traducir la probabilidad $P$ en una de las tres acciones operativas: Acceso Directo (Riesgo Bajo), Desafío MFA (Riesgo Medio) o Bloqueo Preventivo (Riesgo Crítico).

### 1.2. Requisitos No Funcionales (RNF)
* **RNF-01 (Baja latencia en inferencia):** El tiempo de evaluación del vector de características y predicción del modelo debe ser inferior a **50 ms** por transacción para no degradar la experiencia de inicio de sesión. (Cumplido mediante el uso de árboles compilados en *HistGradientBoosting* frente a algoritmos perezosos como KNN).
* **RNF-02 (Alta sensibilidad ante fraude - Recall):** El sistema debe garantizar una tasa de detección (*Recall*) superior al **80%** sobre intentos de *Account Takeover* en datos no vistos.
* **RNF-03 (Prevención de Data Leakage):** Ninguna transformación estadística ni escalado debe incorporar información de eventos futuros ni del conjunto de evaluación.
* **RNF-04 (Privacidad desde el diseño - GDPR):** El modelo no debe almacenar ni entrenar sobre direcciones IP crudas ni identificadores personales directos, operando exclusivamente sobre frecuencias relativas y desviaciones numéricas.

---

## 2. Procesos de Negocio y Flujo de Autenticación

### 2.1. Proceso Actual (As-Is) vs. Proceso Futuro (To-Be)
* **Proceso As-Is (Autenticación Estática):** El usuario introduce usuario/contraseña. Si se aplica MFA estático al 100% de los accesos, se penaliza severamente la usabilidad; si no se aplica MFA, cualquier robo de credenciales deriva inmediatamente en un *Account Takeover* exitoso.
* **Proceso To-Be (Autenticación Adaptativa RBA):** El motor evalúa silenciosamente el contexto de la petición en segundo plano. Más del 80% de los usuarios legítimos acceden sin fricción adicional, solicitando un segundo factor (OTP/Push) exclusivamente cuando el modelo detecta una anomalía probabilística intermedia, y bloqueando en seco las intrusiones de alta certeza.

### 2.2. Métricas de Negocio y KPIs Operativos
* **KPI 1 — Tasa de Captura de Fraude (Recall / TPR):** Porcentaje de ataques reales interceptados por las capas de desafío MFA o bloqueo (Objetivo: $>80\%$).
* **KPI 2 — Nivel de Fricción en el Acceso (FPR en usuarios legítimos):** Porcentaje de inicios de sesión legítimos que reciben un desafío MFA innecesario.
* **KPI 3 — Capacidad de Discriminación Global (ROC-AUC):** Separabilidad probabilística entre tráfico legítimo y malicioso (Objetivo: $>0.90$, actual: `0.9205`).

---

## 3. Riesgos, Mitigación y Calidad del Dato (DQ)

### 3.1. Matriz de Riesgos Técnicos y Mitigación
| Riesgo Identificado | Impacto | Estrategia de Mitigación Implementada |
| :--- | :--- | :--- |
| **Fuga de datos (*Data Leakage*) temporal** | Crítico (Métricas infladas artificialmente) | Ordenación cronológica estricta por `User ID` y uso de ventanas `.shift(1).expanding()` que excluyen el evento actual. |
| **Envenenamiento del perfil (*Profile Poisoning*)** | Alto (El atacante normaliza su presencia) | Exclusión deliberada de métricas como "tasa histórica de éxito acumulada", priorizando anomalías físicas de red y dispositivo. |
| **Sesgo hacia la clase mayoritaria (Desbalanceo 10:1)** | Alto (Ceguera ante ataques minoritarios) | Particionado estratificado (`stratify=y`) y penalización ponderada en la función de pérdida (`class_weight='balanced'`). |
| **Sobreajuste (*Overfitting*) por variables ruidosas** | Medio (Aumento de falsos positivos en producción) | Regularización L2 (`l2_regularization=1.5`), límite de hojas (`max_leaf_nodes=15`) y poda mediante *Permutation Importance*. |

### 3.2. Gobernanza y Calidad del Dato (Data Quality - DQ)
* **Tratamiento de valores ausentes:** Imputación robusta del *Round-Trip Time* (`RTT_clean`) mediante la mediana global para evitar distorsiones por valores atípicos de red, y acotamiento (*clipping*) de `time_since_last_login` a un máximo de 7 días (604.800 segundos) para estabilizar la varianza del escalador Z-Score (`StandardScaler`).