En esta fase transformamos los registros brutos de red, dispositivo e identidad en un vector numérico capaz de capturar tanto anomalías perimetrales globales como desviaciones respecto al perfil histórico de cada cuenta, garantizando la ausencia total de fuga de datos (*data leakage*).

---

## 1. Codificación por Frecuencia sin Fuga (*Leak-Free Frequency Encoding*)

En lugar de generar cientos de columnas dispersas mediante *One-Hot Encoding*, calculamos la prevalencia relativa de las variables categóricas simples y sus interacciones cruzadas:

$$\text{Freq}(c) = \frac{\text{Conteo}_{\text{Train}}(c)}{N_{\text{Train}}}$$

- **Aislamiento temporal:** Los mapas de frecuencia se calculan **exclusivamente sobre el conjunto de entrenamiento (`Train`)** y se proyectan sobre `Validation` y `Test` (asignando `0.0` a categorías inéditas), evitando que el modelo conozca la distribución futura del tráfico.
- **Variables codificadas:** `Country_freq`, `ASN_freq`, `ua_freq` (cadena completa *User-Agent*), `Browser Name and Version_freq`, `OS Name and Version_freq`, `Device Type_freq` y los cruces contextuales `asn_x_country_freq`, `hour_x_country_freq`, `hour_x_asn_freq` y `os_x_browser_freq`.

---

## 2. Métricas Contextuales e Históricas por Usuario (Control de *Cold Start*)

El análisis exploratorio evidenció que el **69,50%** de los usuarios aparecen una única vez (arranque en frío o *cold start*) y que un identificador centinela (`-4324475583306591935`) concentra el **35,6%** de los eventos al agrupar intentos sobre cuentas inexistentes. Asimismo, se descartó la latencia (`Round-Trip Time [ms]`) al presentar un **95,57% de valores nulos**.

Para modelar el comportamiento individual sin sesgos de antigüedad ni contaminación por cuentas inexistentes, se ordena el dataset cronológicamente (`Login Timestamp`) y se calculan sobre el estricto pasado ($t-1$):

- **Control de arranque en frío y cuenta centinela:**
  - `is_sentinel_user`: Identifica con `1` los intentos dirigidos al *bucket* agrupador de cuentas no reconocidas.
  - `user_has_history`: Marca con `1` si el usuario real dispone de al menos un acceso previo registrado.
- **Ratios continuos de afinidad histórica por usuario:** Miden la proporción de accesos previos de esa cuenta desde el mismo país (`user_country_ratio_prev`), proveedor de red (`user_asn_ratio_prev`) y *User-Agent* (`user_ua_ratio_prev`), asignando `-1.0` en casos de *cold start*.
- **Desviación horaria (`user_delta_hour`):** Diferencia absoluta entre la hora actual (`login_hour`) y la media histórica acumulada del usuario (`.shift(1).expanding().mean()`).
- **Detección de *Password Spraying* (`ip_unique_users_prev`):** Conteo acumulado de identificadores de usuario (`User ID`) distintos que han operado desde la misma dirección IP antes del evento actual.

---

## 3. Vector Final de Características (19 Variables)

El motor supervisado se alimenta de una matriz consolidada de **19 características** (14 señales base de red/contexto + 5 señales de afinidad histórica y control de cuenta):

1. `login_hour` (Hora del intento de acceso)
2. `Login_Success_num` (Resultado de autenticación del evento)
3. `Country_freq` (Frecuencia en `Train` del país de origen)
4. `ASN_freq` (Frecuencia en `Train` del proveedor de red / sistema autónomo)
5. `Browser Name and Version_freq` (Frecuencia en `Train` del navegador y versión)
6. `OS Name and Version_freq` (Frecuencia en `Train` del sistema operativo y versión)
7. `Device Type_freq` (Frecuencia en `Train` del tipo de dispositivo)
8. `ua_freq` (Frecuencia en `Train` de la cadena completa *User-Agent*)
9. `ip_unique_users_prev` (Usuarios distintos previos vistos en la misma IP)
10. `user_delta_hour` (Desviación horaria respecto al hábito previo del usuario)
11. `asn_x_country_freq` (Frecuencia cruzada de proveedor ASN y país)
12. `hour_x_country_freq` (Frecuencia cruzada de franja horaria y país)
13. `hour_x_asn_freq` (Frecuencia cruzada de franja horaria y proveedor ASN)
14. `os_x_browser_freq` (Frecuencia cruzada de sistema operativo y navegador)
15. `user_has_history` (Indicador de existencia de historial previo válido)
16. `is_sentinel_user` (Indicador de identificador agrupador de cuentas inexistentes)
17. `user_country_ratio_prev` (Proporción histórica de accesos del usuario desde ese país)
18. `user_asn_ratio_prev` (Proporción histórica de accesos del usuario desde ese ASN)
19. `user_ua_ratio_prev` (Proporción histórica de accesos del usuario con ese *User-Agent*)

---

## 4. Particionado Cronológico y Normalización sin Fuga de Datos

Para simular fielmente el despliegue en producción ante campañas futuras (*concept drift*), el dataset de **600.000 registros** se divide respetando el orden temporal estricto:

- **60% Entrenamiento (`Train` — 360.000 filas):** Tramo temporal inicial utilizado para ajustar frecuencias, escaladores y parámetros de los clasificadores.
- **20% Validación (`Validation` — 120.000 filas):** Tramo intermedio empleado para comparar modelos y seleccionar el algoritmo líder sin contaminar el examen final.
- **20% Prueba Final (`Test` — 120.000 filas):** Tramo temporal más reciente, reservado exclusivamente para medir el rendimiento operativo final.

Sobre esta partición se aplica `StandardScaler` ajustando la media y la desviación típica únicamente sobre entrenamiento (`fit_transform(X_train)`) y proyectando dicha transformación sobre validación y test (`transform(X_val)`, `transform(X_test)`).