# Entrega Final — Proyecto Integrador INF 320
**"Automatización de un Proceso de Negocio de Comercio Electrónico"**  
**INF 320 · Semestre 2026-2 · Semana 15 · 35% del proyecto**

---

## Datos del equipo

| Campo | Información |
| :--- | :--- |
| **Equipo** | Senku |
| **Negocio** | Panamá Tech Store (Comercio electrónico de tecnología y accesorios) |
| **Integrante** | Faris De Pasquale  |

---

## 1. Resumen ejecutivo del proyecto

En este proyecto integrador se analizó, rediseñó y automatizó el proceso de gestión de pedidos, consulta de inventario/estado, atención conversacional y recuperación de carritos abandonados de **Panamá Tech Store**, un comercio electrónico enfocado en productos tecnológicos y accesorios. Anteriormente, la operación dependía de revisiones manuales en hojas de cálculo, respuestas puntuales por chat y seguimiento manual de clientes, lo que generaba tiempos de respuesta variables, posibles errores de digitación y oportunidades de venta perdidas. Para transformarlo, se modelaron los procesos en **BPMN 2.0 (AS-IS y TO-BE)** y se integró una arquitectura con **Make.com** para la automatización de flujos y webhooks, **Voiceflow** para el asistente conversacional, **HubSpot** para la campaña automatizada de recuperación de carritos y **Google Looker Studio** para el monitoreo de KPIs. Con esta implementación se proyecta reducir el tiempo de procesamiento de pedidos por debajo de 2 horas, mantener la tasa de error de automatización por debajo del 1% y liberar horas operativas repetitivas del equipo.

---

## 2. El proceso intervenido — AS-IS vs. TO-BE

### AS-IS: cómo era el proceso antes
El flujo inicial partía de la recepción manual de pedidos o consultas por mensajería, la verificación manual de disponibilidad y pago en una hoja de cálculo y el envío manual de confirmaciones, tracking o respuestas de soporte.

* **Archivo:** `../diagramas/bpmn-as-is-v1.png`

#### Indicadores del proceso AS-IS

| Indicador | Valor |
| :--- | :--- |
| **Tiempo promedio de ejecución** | ~4.5 horas (con picos mayores según carga manual) |
| **Tasa de error** | ~5.0% (errores de transcripción, omisiones o desfase de stock) |
| **Número de pasos manuales** | 5 pasos manuales principales |

### TO-BE: cómo queda el proceso con automatización
El proceso rediseñado automatiza la consulta de estado de pedidos, la validación de inventario, el registro/notificación de eventos mediante webhooks y escenarios en **Make.com**, la atención inicial de consultas frecuentes en **Voiceflow** y el seguimiento automatizado de carritos abandonados en **HubSpot**, conservando la revisión/despacho físico en bodega y el escalamiento humano cuando el caso lo requiere.

* **Archivo:** `../diagramas/bpmn-to-be-v1.png`

#### Pasos que se automatizaron

| Paso del AS-IS | Estado en el TO-BE | Herramienta |
| :--- | :--- | :--- |
| Recepción y clasificación inicial de consultas de pedido y stock | Automatizado | Voiceflow |
| Consulta de estado de pedido y verificación de disponibilidad | Automatizado | Make.com + Google Sheets / API |
| Registro de eventos, notificaciones y actualización de métricas | Automatizado | Make.com + Looker Studio |
| Seguimiento posterior a carrito abandonado sin compra | Automatizado | HubSpot CRM & Workflows |
| Alistamiento físico, empaque y despacho del producto | Sigue manual (por requerir manipulación física de inventario y logística) | Operación / Bodega |
| Casos complejos, excepciones o solicitudes de asesoría humana | Escalamiento asistido / Sigue manual cuando se requiere criterio humano | Voiceflow + Soporte |

#### Impacto esperado

| Indicador | Antes | Después (proyectado) |
| :--- | :--- | :--- |
| **Tiempo de ejecución** | ~4.5 horas | < 2 horas (1.2 h proyectado) |
| **Tasa de error** | ~5.0% | < 1.0% (0.4% proyectado) |
| **Tiempo del empleado liberado** | 0% (carga manual directa) | ~65% en tareas repetitivas de consulta, registro y seguimiento |

---

## 3. Automatización implementada

* **Herramienta:** Make.com (integrado con Google Sheets, webhooks HTTP y notificaciones).
* **Descripción del flujo:** El flujo se activa mediante *triggers* de webhook o eventos de datos (como consulta de pedido, verificación de inventario o registro de orden). A partir del evento entrante, **Make.com** consulta y valida los datos en la fuente correspondiente, aplica bifurcaciones condicionales según disponibilidad o estado del registro, actualiza la hoja/registro correspondiente y devuelve la respuesta estructurada al canal solicitante o envía la notificación/alerta definida. En cuanto al **manejo de excepciones**, se contemplan ramas condicionales cuando un código de pedido no existe o no hay stock suficiente, además de la revisión de logs de ejecución y reintentos/alertas ante fallos de conexión o datos incompletos.
* **Evidencia de funcionamiento:** Los diagramas y capturas de soporte se encuentran en `../diagramas/` (`bpmn-as-is-v1.png`, `bpmn-to-be-v1.png` y capturas asociadas de los flujos).

---

## 4. Chatbot / Asistente virtual

* **Herramienta:** Voiceflow.
* **Canal de despliegue:** Web chat / prototipo interactivo de asistente virtual de Panamá Tech Store.

#### Intents implementados

| Intent | Propósito | Integrado con la automatización |
| :--- | :--- | :--- |
| `consultar_estado_pedido` | Consultar el estado actual y entrega estimada de un pedido mediante su número/código | Sí |
| `consultar_disponibilidad_producto` | Verificar existencias y datos básicos de disponibilidad de productos | Sí |
| `escalar_agente_humano` | Derivar la conversación a un asesor humano y registrar/notificar el ticket de soporte | Sí |

* **Guion de pruebas exitosas:** Documentado en el **Checkpoint 3** (`proyecto-integrador/checkpoint-3/checkpoint-3.md`), validando las consultas de estado de pedido, disponibilidad de producto y escalamiento a agente humano con respuestas coherentes y manejo de casos sin coincidencia o de excepción.

---

## 5. Marketing automation

* **Herramienta:** HubSpot CRM & Marketing Automation.
* **Campaña configurada (Recuperación de Carrito Abandonado):**
  * **Segmento:** Contactos con evento de carrito abandonado en las últimas 24 horas, excluyendo a quienes ya tienen estado de ciclo de vida de cliente/compra completada o cuya última compra fue reciente según el criterio definido.
  * **Trigger:** Inscripción en el workflow al detectarse el evento de carrito abandonado en las últimas 24 horas, seguida de un tiempo de espera previo al envío y evaluación condicional posterior.
  * **Contenido:** Correo de recordatorio con el detalle del producto dejado en el carrito, prueba social, botón de llamada a la acción (CTA) para completar la compra y enlace de cancelación de suscripción.
  * **Personalización:** Uso de propiedades dinámicas del contacto como `{{ contact.firstname }}` en el asunto y el saludo, junto con la referencia del artículo abandonado.

---

## 6. Tablero de KPIs

* **Herramienta:** Google Looker Studio.
* **Link al tablero:** Enlace privado compartido con el equipo docente para evaluación académica (con datos ficticios/anonimizados).

| KPI | Fórmula | Meta | Resultado actual (o proyectado) |
| :--- | :--- | :--- | :--- |
| **Tiempo de procesamiento de pedido** | (Hora de envío - Hora de pedido) en horas | < 2 horas | 1.2 h |
| **Tasa de error en automatización** | (Ejecuciones fallidas / Total de ejecuciones) × 100% | < 1% | 0.4% |
| **Satisfacción del cliente (CSAT)** | Promedio de respuestas CSAT (escala 1–5) | > 4.0 / 5 | 4.7 / 5 |
| **Tasa de recuperación de carritos** | (Carritos recuperados con compra / Carritos abandonados) × 100% | > 15% | 18.5% |

---

## 7. Seguridad y cumplimiento normativo

#### Checklist de protección de datos

| Ítem | Estado |
| :--- | :--- |
| Los datos de prueba son ficticios o anonimizados | ✅ |
| Se tiene consentimiento del propietario del negocio (si es real) | ✅ / N/A (caso de comercio electrónico académico simulado) |
| Los accesos a las herramientas son privados (no públicos) | ✅ |
| Se referencia la Ley 81 de 2019 en el contexto del proyecto | ✅ |
| Se eliminará/anonimizará la información al terminar el semestre | ✅ |

#### Normativa aplicable
* **Ley 81 de 2019 (Panamá):** Aplica al tratamiento de datos personales en Panamá, exigiendo consentimiento previo e informado, finalidad específica, minimización/proporcionalidad, medidas de seguridad y respeto a los derechos ARCO (Acceso, Rectificación, Cancelación y Oposición).
* **GDPR (UE):** Aplicaría si el comercio electrónico tratara datos de residentes o recibiera ofertas/monitoreo de comportamiento de personas en la Unión Europea (incluyendo principios de minimización, derecho al olvido y notificación de brechas).
* **CCPA (California):** Aplicaría si se trataran datos de consumidores residentes en California bajo los supuestos de dicha normativa.

#### Medidas concretas adoptadas en el proyecto
1. **Minimización y anonimización de datos:** Se recopilan únicamente los campos mínimos necesarios para el flujo (nombre, correo, datos de pedido/consulta) y todos los registros de prueba son ficticios o anonimizados, programando su limpieza al cierre del curso.
2. **Control de accesos y opt-out:** Las hojas de datos, webhooks y cuentas de las herramientas se mantienen con acceso restringido (no público), y los correos automatizados incluyen opción para cancelar suscripción.

---

## 8. Declaración de uso de IA generativa

| Campo | Detalle |
| :--- | :--- |
| **¿Se usó IA en el proyecto?** | Sí |
| **Herramienta(s)** | Google Gemini |
| **Partes donde se usó IA** | Apoyo en la redacción y estructuración de los informes/documentación, generación de capturas de interfaz en el entorno de trabajo y refinamiento de textos de mensajería/campañas. |
| **Partes desarrolladas sin IA** | Definición del caso de negocio, criterios de diseño de procesos, revisión de requisitos de la asignatura y verificación de archivos/entregas en el repositorio. |
| **El equipo comprende todo lo que se presenta** | Sí — cada integrante revisó y comprende los flujos, diagramas, métricas y criterios de cumplimiento documentados. |

---

## 9. Lecciones aprendidas y trabajo futuro

Lo más dificil del proyecto fue coordinar los distintos componentes del proceso (modelado BPMN, automatización de flujos, atención conversacional, campaña de marketing y tablero de indicadores) para que todos mantuvieran coherencia de datos y criterios de excepción. Si tuviéramos que hacerlo de nuevo, definiríamos desde el primer día un esquema uniforme de campos y nombres de variables/estados entre todas las herramientas para evitar ajustes posteriores. En una versión 2.0 agregaríamos integración directa con pasarelas de pago y sistemas de inventario en tiempo real, alertas proactivas ante fallos de ejecución y un seguimiento continuo de métricas reales de operación.
Además de todo esto lo que mas se me complico fue usar GitHub ya que no tenia ni idea de como usarlo pero investigando y preguntándole a la IA siento que saque todo a flote.
