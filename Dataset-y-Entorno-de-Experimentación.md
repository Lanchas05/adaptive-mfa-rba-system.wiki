Esta sección documenta el origen, características estructurales y preprocesamiento base del conjunto de datos empleado, así como la configuración del entorno de ejecución computacional sobre el que se desarrollan los experimentos del proyecto.

---

## 1. Origen de los Datos: RBA Dataset

El proyecto utiliza el **RBA Dataset** (*Risk-Based Authentication Dataset*), una recopilación pública y estandarizada orientada a la investigación en autenticación adaptativa y detección de intentos de suplantación de identidad (*Account Takeover - ATO*).

* **Volumen global del dataset:** Más de 33 millones de registros reales de intentos de inicio de sesión recopilados a lo largo de un período continuo de tiempo.
* **Muestra de experimentación:** Para garantizar la agilidad computacional en la fase de prototipado, ingeniería de características en memoria y validación cruzada, se extrae una muestra consecutiva y representativa de **50.000 filas** (`nrows=50000`).
* **Presencia de eventos maliciosos:** Dentro de la muestra de 50.000 intentos, se identifican **4.521 eventos anómalos o maliciosos reales** (~9,04%), lo que refleja un escenario de **clases desbalanceadas** característico del tráfico web de autenticación.

---

## 2. Descripción de Variables Nativas

El dataset contiene información de telemetría de red, huella digital del cliente (*device fingerprinting*) y estado de la autenticación. Las variables fundamentales analizadas son:

| Variable | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `User ID` | Numérico / Identificador | Clave única que asocia el intento de acceso a una cuenta de usuario específica. Permite el particionado temporal para inferir comportamiento individual. |
| `Login Timestamp` | Cadena (ISO Datetime) | Marca temporal del evento (`YYYY-MM-DD HH:MM:SS`). Permite calcular el orden cronológico estricto y la hora de acceso. |
| `Round-Trip Time [ms]` | Numérico (Continuo) | Tiempo de ida y vuelta de los paquetes de red (latencia RTT). Refleja variaciones de proximidad física o desvíos mediante proxies y redes anónimas (VPN/Tor). |
| `Country` | Categórico (Texto) | Código geográfico del país de origen deducido a partir de la dirección IP pública. |
| `ASN` | Categórico / Numérico | *Autonomous System Number*. Identificador del proveedor de servicios de Internet (ISP) o centro de datos desde el cual se origina el tráfico. |
| `Browser Name and Version` | Categórico (Texto) | Nombre y versión del navegador web reportado en las cabeceras HTTP (`User-Agent`). |
| `OS Name and Version` | Categórico (Texto) | Sistema operativo y versión de la máquina del cliente. |
| `Device Type` | Categórico (Texto) | Tipología del dispositivo empleado (ej. *Desktop*, *Mobile*, *Tablet*). |
| `Login Successful` | Booleano (`True` / `False`) | Resultado de la validación de la credencial en el servidor (si el usuario introdujo correctamente la contraseña). |
| `Is Attack IP` | Booleano (`True` / `False`) | Etiqueta de seguridad que indica si la IP origen figuraba en listas negras de reputación de amenazas durante el intento. |
| `Is Account Takeover` | Booleano (`True` / `False`) | Etiqueta objetivo (*ground truth*). Confirma si el intento fue una intrusión maliciosa verificada con fines de control de cuenta. |

---

## 3. Limpieza y Tratamiento Inicial de Datos

Previo a la fase de modelado e ingeniería de características, los datos se someten a un tratamiento inicial para asegurar la integridad de los tipos:

1. **Parseo temporal robusto:** Conversión de la columna `Login Timestamp` al tipo `Datetime` mediante `pd.to_datetime(..., errors='coerce')`. Los registros con marcas temporales defectuosas o no parseables se sustituyen por valores nulos (`NaT`) para evitar detenciones en tiempo de ejecución.
2. **Ordenación cronológica por usuario:** Reordenación del DataFrame mediante `.sort_values(by=['User ID', 'Login Timestamp'])` y reindexado continuo (`.reset_index(drop=True)`). Este paso es indispensable para asegurar que las variables acumulativas reflejen únicamente el pasado y no incurran en fugas de información hacia el futuro (*data leakage*).
3. **Imputación de valores ausentes:**
   * La variable `login_hour` se obtiene extrayendo la hora del timestamp (`.dt.hour`), imputando los registros faltantes con las 12:00 horas (`.fillna(12)`) como valor neutro.
   * La latencia `RTT_clean` imputa los valores ausentes utilizando la mediana global de la muestra (`.median()`), evitando la distorsión de outliers extremos.
4. **Binarización de estado:** Conversión de la columna `Login Successful` a formato entero binario `Login_Success_num` (`1` = Éxito, `0` = Fallo).

---

## 4. Entorno de Ejecución Computacional

Para facilitar la reproducibilidad de los experimentos y el versionado colaborativo, las pruebas se llevan a cabo en el siguiente entorno de trabajo:

* **Plataforma de cómputo:** Kaggle Notebooks / Jupyter Lab.
* **Entorno de ejecución:** Linux x86_64 con aceleración multihilo por CPU.
* **Lenguaje:** Python 3.10+
* **Ecosistema de librerías:**
  * `pandas` y `numpy` para carga tabular, ordenación y vectorización de métricas temporales.
  * `scikit-learn` para preprocesamiento (`StandardScaler`), división estratificada de conjuntos (`train_test_split`) e implementación de modelos supervisados y métricas (`RandomForestClassifier`, `HistGradientBoostingClassifier`, `LogisticRegression`).