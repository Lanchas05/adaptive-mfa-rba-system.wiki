# Modelos Supervisados y Métricas de Rendimiento

Esta sección documenta la implementación, validación cronológica y evaluación comparativa de los clasificadores supervisados diseñados para el motor de **Autenticación Basada en Riesgo (RBA)**. El objetivo es inferir la probabilidad continua de riesgo de cada acceso para anticipar intentos de *Account Takeover* (ATO) mediante una política adaptativa **Step-Up MFA**.

---

## 1. Estrategia de Validación Cronológica y Tratamiento del Desbalanceo

Para evitar fuga de datos (*data leakage*) y evaluar la capacidad real de generalización ante campañas futuras (*concept drift*), el conjunto de **600.000 registros** ordenados temporalmente se divide de forma estricta:

- **División Cronológica 60/20/20:** 360.000 accesos iniciales para entrenamiento (`Train`), 120.000 intermedios para validación y selección de modelo (`Validation`), y **120.000 accesos finales** reservados exclusivamente para la evaluación definitiva (`Test`).
- **Codificado de Frecuencias Aislado (*Leak-Free*):** Los diccionarios de prevalencia (`Country_freq`, `ASN_freq`, `ua_freq` e interacciones) se calculan únicamente sobre `Train` y se proyectan sobre `Validation` y `Test`.
- **Calibración de Costes (`4×`):** En lugar del balanceo automático extremo (`class_weight='balanced'`), se aplica una penalización controlada de **4×** sobre la clase minoritaria junto con regularización L2. Esto evita la saturación de falsos positivos y mantiene probabilidades bien calibradas para los umbrales MFA.

---

## 2. Enfoques y Algoritmos Evaluados

Se contrasta un motor tradicional sin aprendizaje automático frente a seis familias de algoritmos supervisados sobre el **vector depurado de 19 variables** (14 señales de red/contexto + 5 variables de afinidad histórica por usuario y control de cuenta centinela):

1. **Baseline Heurístico (Reglas IAM):** Motor determinista basado en reglas estáticas expertas (detección de *Password Spraying*, anomalías de ASN/país y *User-Agent* infrecuente).
2. **Regresión Logística (Baseline lineal):** Modelo lineal generalizado ponderado.
3. **K-Nearest Neighbors (`k=15`):** Clasificador basado en distancias ponderadas en el espacio de características escaladas.
4. **Random Forest (Optimizado):** Ensamble paralelo (*Bagging*) de 250 árboles con profundidad regularizada.
5. **HistGradientBoosting:** Ensamble secuencial basado en histogramas con regularización L2.
6. **LightGBM:** Implementación de *Gradient Boosting* basada en crecimiento por hojas (*leaf-wise*).
7. **XGBoost:** Implementación de *Gradient Boosting* regularizado con control de peso mínimo por hoja.

---

## 3. Resultados Experimentales en Conjunto de Test Cronológico (120.000 filas)

Métricas obtenidas sobre el 20% final del dataset, priorizando el **Recall** (tasa de captura de intrusiones), el **PR-AUC** (pureza en clase minoritaria) y el **tiempo de inferencia** en evaluación:

<img width="1073" height="142" alt="image" src="https://github.com/user-attachments/assets/66ca5370-d10b-4d56-9046-e66496587e72" />

### Interpretación de Resultados
- **Superación de reglas estáticas:** El Baseline Heurístico obtiene un `ROC-AUC = 0.7406` y un `PR-AUC = 0.2007` (generando 34.500 falsos positivos), demostrando la necesidad de modelos de aprendizaje automático para capturar patrones complejos.
- **Descarte de modelos no viables:** La Regresión Logística (`PR-AUC = 0.2652`) resulta insuficiente por su naturaleza lineal, mientras que **KNN** queda descartado para producción tanto por baja detección (`Recall = 22,40%`) como por su elevado coste computacional en inferencia (**166,0 s** frente a los **5,3 s** de **XGBoost**).
- **Liderazgo de Gradient Boosting:** **HistGradientBoosting** (`ROC-AUC = 0.8998`, `PR-AUC = 0.5207`, `Recall = 79,82%`) y **XGBoost** (`ROC-AUC = 0.8987`, `PR-AUC = 0.5141`, `Recall = 79,71%`) alcanzan el mejor equilibrio entre capacidad de detección, pureza de alertas y baja latencia.

---

## 4. Importancia de Variables (*Permutation Importance*)

Para auditar la contribución real de cada característica sin el sesgo de cardinalidad del índice de Gini, se calcula la caída media en `ROC-AUC` al permutar cada columna sobre el conjunto de Test:

<img width="491" height="357" alt="Captura de pantalla 2026-11-20 171759" src="https://github.com/user-attachments/assets/122e5a71-4f9d-47a2-ba26-7c77fedabda6" />

- La rareza geográfica (`Country_freq`), el proveedor de red (`ASN_freq`) y su interacción (`asn_x_country_freq`) concentran el mayor peso predictivo del modelo.
- Las variables de afinidad histórica por usuario (`user_ua_ratio_prev`, `user_asn_ratio_prev`) y el aislamiento de la cuenta centinela (`is_sentinel_user`) aportan discriminación específica en cuentas recurrentes, complementando la telemetría global en un escenario marcado por un **69,50%** de usuarios en arranque en frío (*cold start*).

---

## 5. Simulación Operativa: Política Adaptativa Step-Up MFA

Proyectando las probabilidades calibradas del modelo líder (**XGBoost**) sobre los 120.000 accesos de Test mediante tres bandas de decisión (`P < 0.35`, `0.35 ≤ P < 0.70` y `P ≥ 0.70`):

<img width="760" height="120" alt="Captura de pantalla 2026-11-20 171601" src="https://github.com/user-attachments/assets/d1b7738a-81bc-46f2-bc39-1de5de2189e3" />

- **Usabilidad preservada:** El **82,49%** de los usuarios legítimos accede directamente sin ninguna fricción adicional (`P < 0.35`).
- **Contención efectiva:** El sistema neutraliza el **86,40%** del total de ataques (`35,46%` interceptados mediante desafío de segundo factor TOTP/OTP y `50,94%` bloqueados preventivamente).