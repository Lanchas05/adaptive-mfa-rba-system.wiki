En esta fase transformamos los datos en crudo de red y dispositivo en variables contextuales que los modelos de Machine Learning puedan interpretar. El objetivo es evaluar el riesgo tanto a nivel global como respecto al historial individual de cada usuario, evitando cualquier fuga de información (*data leakage*).

---

##  Codificación Global por Frecuencia (Frequency Encoding)

En lugar de crear cientos de columnas con *One-Hot Encoding*, calculamos la frecuencia de aparición de las variables categóricas (`Country`, `ASN`, `Browser Name and Version`, `OS Name and Version`, `Device Type`):

$$\text{Freq}(c) = \frac{\text{Conteo}(c)}{N}$$

Esto genera un valor numérico entre 0 y 1. Los países, navegadores o proveedores de red (ASNs) raros obtienen frecuencias cercanas a 0, lo que indica una anomalía perimetral directa.

---

##  Métricas Contextuales e Históricas por Usuario

Para evaluar el riesgo relativo a cada cuenta, ordenamos primero los datos de forma cronológica por usuario (`User ID` + `Login Timestamp`). Usamos siempre `.shift(1)` para que el intento actual no altere su propio historial previo:

* **Desviación de latencia (`user_delta_rtt`):** Calcula la diferencia absoluta en milisegundos entre el RTT actual y la media histórica acumulada del usuario (`.expanding().mean()`). Detecta conexiones anómalas por proxies, VPNs o distancias geográficas inusuales.
* **Banderas de nuevas entidades (`set()` en memoria):** 
  * `is_new_country_user`: Marca con `1` si el país es inédito para ese usuario.
  * `is_new_asn_user`: Marca con `1` si el proveedor de red (ASN) no se había visto antes en esa cuenta.
  * `is_new_device_user`: Combina navegador, sistema operativo y tipo de dispositivo (`device_fingerprint`) y alerta si la huella digital es nueva para el usuario.
* **Fallo previo de login (`prev_failed_login`):** Marca con `1` si el intento inmediatamente anterior de ese usuario fue un fallo de contraseña, ayudando a identificar ataques de fuerza bruta.

---

##  Vector Final de Características (13 Variables)

El modelo se alimenta de una matriz final con 13 columnas numéricas:

1. `login_hour` (Hora del acceso)
2. `RTT_clean` (Latencia de red limpia)
3. `Login_Success_num` (Éxito o fallo del intento actual)
4. `Country_freq` (Frecuencia global del país)
5. `ASN_freq` (Frecuencia global del ASN/proveedor)
6. `Browser Name and Version_freq` (Frecuencia global del navegador)
7. `OS Name and Version_freq` (Frecuencia global del SO)
8. `Device Type_freq` (Frecuencia global del tipo de dispositivo)
9. `user_delta_rtt` (Desviación de latencia del usuario)
10. `is_new_country_user` (País nuevo para el usuario)
11. `is_new_asn_user` (ASN nuevo para el usuario)
12. `is_new_device_user` (Dispositivo nuevo para el usuario)
13. `prev_failed_login` (Fallo previo de contraseña)

---

##  Normalización sin Fuga de Datos (*Data Leakage*)

Dividimos los datos en un **80% de entrenamiento** y un **20% de prueba** (`stratify=y`). 

Para escalar las variables de magnitud dispar (como latencias y frecuencias), aplicamos `StandardScaler`:
* Se calculan la media y varianza únicamente con los datos de entrenamiento (`fit_transform(X_train)`).
* Esos mismos valores se aplican después al conjunto de test (`transform(X_test)`).

Así garantizamos que el modelo no tenga ninguna información previa del examen.