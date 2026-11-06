# Sistema de Autenticación Basada en Riesgo (RBA) con Machine Learning

Bienvenido a la documentación principal del proyecto. Este repositorio recoge el diseño, experimentación, entrenamiento e implementación de un sistema de **Autenticación Basada en Riesgo (Risk-Based Authentication - RBA)** orientado a la mitigación de ataques de robo y suplantación de cuentas (*Account Takeover - ATO*) en el marco de una arquitectura Zero Trust.

---

##  Contexto de negocio

Los esquemas de autenticación tradicionales basados únicamente en credenciales estáticas (usuario y contraseña) resultan insuficientes ante amenazas recurrentes como filtraciones masivas de datos, ataques de relleno de credenciales (*credential stuffing*) y campañas de ingeniería social. 

Para solventar esta debilidad, la industria ha adoptado de forma generalizada la autenticación multifactor (MFA). Sin embargo, exigir un segundo factor de autenticación de forma indiscriminada en cada inicio de sesión introduce fricción constante, degrada la experiencia de usuario y propicia la fatiga por alertas (*MFA fatigue*). 

La **Autenticación Basada en Riesgo (RBA)** surge para conciliar seguridad y usabilidad: evalúa en tiempo de acceso el contexto de cada intento de conexión (geolocalización, red, dispositivo, comportamiento histórico) para calcular una puntuación de riesgo dinámica. De este modo, solo se incrementa la fricción o se bloquea la sesión cuando existen indicios reales de anomalía o intrusión.

---

##  Alcance del proyecto

El alcance técnico y metodológico del proyecto abarca las siguientes fases:

* **Evaluación empírica de paradigmas:** Comparativa entre aproximaciones no supervisadas de detección de anomalías globales (Isolation Forest, Local Outlier Factor, DBSCAN, One-Class SVM) y modelos supervisados de clasificación.
* **Ingeniería de características contextuales:** Transformación y cálculo temporal en memoria de variables de comportamiento relativas al historial del usuario (desviación de latencia RTT, huella digital de dispositivo inédita, nuevos proveedores de red ASN y países de origen).
* **Entrenamiento y optimización supervisada:** Construcción y validación de modelos clasificadores tabulares (Regresión Logística, Random Forest e HistGradientBoosting) sobre muestras representativas del **RBA Dataset**.
* **Explicabilidad de modelos:** Aplicación de técnicas de atribución local y global (SHAP) para auditar los factores determinantes en cada puntuación de riesgo asignada.
* **Definición de políticas adaptativas (Step-Up MFA):** Segmentación de umbrales de riesgo para graduar la respuesta del sistema (acceso directo, solicitud de segundo factor o bloqueo preventivo).
* **Entorno de pruebas y demostración (Testbench):** Implementación de un banco de pruebas para evaluar el flujo de decisión del modelo sobre escenarios de acceso simulados.

**Fuera de alcance:** El despliegue de infraestructura de identidad en nube pública empresarial a escala masiva y el desarrollo de aplicaciones móviles nativas para la generación de tokens TOTP.

---

##  Promesas de valor

* **Reducción de intrusiones inadvertidas:** Detección precisa de accesos fraudulentos (superando el 85% de Recall en modelos de gradiente) frente al fallo masivo de detecciones no supervisadas puras.
* **Minimización de fricción para usuarios legítimos:** Reducción sustancial de desafíos MFA innecesarios en accesos rutinarios que cumplan con los patrones históricos consolidados del usuario.
* **Trazabilidad y explicabilidad en auditoría:** Generación de justificaciones interpretables sobre el origen del riesgo detectado, facilitando el análisis a los equipos de respuesta ante incidentes.
* **Alineación con directrices internacionales:** Adopción de principios de autenticación adaptativa recomendados por estándares como NIST SP 800-63B y arquitecturas de verificación continua Zero Trust.

---

##  Stakeholders

| Rol / Actor | Interés / Impacto en el proyecto |
| :--- | :--- |
| **Usuarios finales / Empleados** | Experiencia de inicio de sesión ágil, transparente y sin fricciones superfluas, manteniendo protegida la integridad de su cuenta. |
| **Equipo de Seguridad (SOC / IAM)** | Reducción de falsas alarmas operativas, visibilidad del vector de ataque y automatización de la respuesta ante accesos comprometidos. |
| **Administradores de TI** | Integración modular de políticas de acceso condicional configurables según el perfil de criticidad de los activos. |
| **Tutor y Tribunal Académico (UCLM)** | Rigor científico en la experimentación empírica, trazabilidad metodológica del ciclo de vida del software y justificación técnica de las decisiones de diseño. |

---

##  Objetivo de negocio

El objetivo central del sistema es **diseñar y validar un motor de puntuación de riesgo de autenticación capaz de discriminar con alta precisión entre accesos legítimos y tentativas maliciosas de robo de cuenta**, optimizando el equilibrio entre seguridad perimetral y experiencia de usuario.