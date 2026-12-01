# Laboratorio 7 — Tablero de KPIs, Seguridad y Gobernanza
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Módulo 5:** Seguridad, monitoreo y optimización continua de los procesos de negocios  
**Negocio:** Panamá Tech Store (Comercio electrónico de tecnología y accesorios)  
**Herramienta de visualización:** Google Looker Studio (conectado a Google Sheets y logs de Make.com)

---

## 1. Marco de KPIs del Proyecto Integrador

Para monitorear de forma continua el desempeño extremo a extremo del flujo de pedidos, inventario, atención conversacional (Voiceflow) y marketing automatizado (HubSpot), se definieron **5 indicadores clave de desempeño (KPIs)** alineados con principios de mejora continua (**Kaizen** y **Six Sigma — DMAIC**):

| KPI | Fórmula | Fuente de datos | Meta | Resultado Actual | Frecuencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tiempo de procesamiento de pedido** | $(\text{Hora de envío} - \text{Hora de pedido})$ en horas | Google Sheets (Base de Pedidos) + Make.com | $< 2\text{ horas}$ | $1.2\text{ h}$ | Por pedido |
| **Tasa de error en automatización** | $(\text{Ejecuciones fallidas} / \text{Total de ejecuciones}) \times 100$ | Historial de ejecuciones / Logs de Make.com | $< 1\%$ | $0.4\%$ | Semanal |
| **Satisfacción del cliente (CSAT)** | $\text{Promedio de calificaciones post-compra (escala 1–5)}$ | Encuesta automatizada post-entrega | $> 4.0 / 5$ | $4.7 / 5$ | Mensual |
| **Tasa de recuperación de carritos** | $(\text{Carritos recuperados con compra} / \text{Carritos abandonados}) \times 100$ | HubSpot Workflows & CRM | $> 15\%$ | $18.5\%$ | Semanal |
| **Tasa de resolución del chatbot** | $(\text{Consultas resueltas sin escalado humano} / \text{Total sesiones}) \times 100$ | Logs de intents en Voiceflow | $> 80\%$ | $84.0\%$ | Semanal |

---

## 2. Visualización del Tablero de KPIs (Looker Studio)

El tablero centraliza las métricas operativas de **Make.com**, la eficiencia de atención por intent en **Voiceflow** y la recuperación comercial en **HubSpot**:

![Tablero de KPIs y Monitoreo en Looker Studio](tablero-kpis-looker.png)

* **Tipo de acceso:** Enlace privado compartido únicamente con el equipo docente para evaluación académica (datos de prueba anonimizados).

---

## 3. Checklist de Seguridad, Gobernanza y Cumplimiento Normativo

### Datos Personales
* [x] **¿El proyecto recopila datos personales (nombre, email, teléfono, dirección)?**  
  Sí. Para procesar pedidos, notificar envíos, gestionar listas de espera y enviar recordatorios de carrito se recopilan únicamente nombre, correo electrónico, teléfono de contacto y dirección de entrega en Panamá (**principio de minimización de datos**).
* [x] **¿Se cuenta con el consentimiento explícito de los usuarios?**  
  Sí. El formulario de pedidos y el flujo de registro incluyen aceptación expresa de términos y política de tratamiento de datos, y los correos de HubSpot incorporan enlace de baja (*unsubscribe*) en un clic.
* [x] **¿Los datos están anonimizados en el entorno de pruebas/demo?**  
  Sí. Todos los registros utilizados en Google Sheets, Make.com, Voiceflow y HubSpot corresponden a nombres, correos y números de pedido ficticios (`#1048`, `#1052`, `#TK-209`).

### Almacenamiento y Control de Acceso
* [x] **¿Dónde se almacenan los datos?**  
  En hojas de cálculo estructuradas de **Google Sheets**, registros internos de ejecución de **Make.com** y contactos de **HubSpot CRM**.
* [x] **¿Esa plataforma tiene acceso protegido (no es pública)?**  
  Sí. Las hojas de Google Sheets tienen permisos restringidos únicamente al propietario y cuentas de servicio vinculadas mediante OAuth 2.0; los webhooks utilizan URLs únicas protegidas y credenciales cifradas.
* [x] **¿Se eliminan los datos de prueba al finalizar el proyecto?**  
  Sí. Se contempla la depuración de logs y registros de prueba al cierre del semestre (aplicando el **derecho de supresión / cancelación**).

### Normativa Aplicable
* [x] **¿El proyecto cumple con la Ley 81 de 2019 de Panamá?**  
  Sí. Se aplican los principios rectores de la Ley 81 de 2019 sobre Protección de Datos Personales de la República de Panamá: licitud, consentimiento previo e informado, finalidad específica, proporcionalidad (minimización), veracidad, seguridad de custodia y garantía de derechos ARCO (Acceso, Rectificación, Cancelación y Oposición).
* [x] **Si hay usuarios en la UE/California: ¿se consideró GDPR/CCPA?**  
  Sí. Aunque **Panamá Tech Store** opera localmente en Panamá, la arquitectura contempla cumplimiento con **GDPR** (derecho al olvido, portabilidad y notificación de brechas en 72 horas) y **CCPA** (transparencia sobre recopilación y opción de exclusión/opt-out) en caso de recibir visitantes internacionales.
* [x] **¿Existe una política de privacidad (aunque sea básica) para el negocio simulado?**  
  Sí. El flujo de compra y el pie de página de comunicaciones incluyen aviso de privacidad informando qué datos se recolectan, su finalidad exclusiva de gestión logística y soporte, y el canal para ejercer derechos ARCO.

---

## 4. Aplicación de Tendencias Emergentes en BPA
* **IA Generativa en BPA:** Integrada en el asistente conversacional (**Voiceflow**) para clasificación semántica de intenciones (*NLU*) y generación de respuestas contextuales, así como en la redacción dinámica de comunicaciones comerciales.
* **Minería de Procesos Asistida por IA (*Process Mining*):** Los registros de eventos (*event logs*) generados por cada ejecución de Make.com (timestamps de creación, validación de stock, excepción o envío) permiten auditar cuellos de botella y detectar desviaciones en el tiempo de ciclo (< 2 horas).

---

## 5. Declaración de uso de IA
| Campo | Detalle |
| :--- | :--- |
| **¿Se utilizó IA en este laboratorio?** | Sí |
| **Herramienta utilizada** | Google Gemini |
| **Propósito de uso** | Apoyo en la estructuración de las fórmulas de KPIs, redacción de la matriz de cumplimiento normativo (Ley 81 de 2019, GDPR/CCPA) y generación de la evidencia visual del tablero de monitoreo. |
| **Datos de prueba** | Ficticios / anonimizados para fines académicos. |
