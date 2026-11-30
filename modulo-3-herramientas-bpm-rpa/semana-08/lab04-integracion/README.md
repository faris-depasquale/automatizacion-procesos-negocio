# Laboratorio 4: Integración Funcional de Servicios (E-Commerce)

**Herramienta utilizada**: Make (Integromat)

## 1. Arquitectura del Flujo de Integración

* **Disparador (Trigger - Webhook / Instant)**:
  * **Servicio**: Google Forms (`Watch Responses`)
  * **Evento**: Nuevo envío de formulario de pedido recibido
* **Paso 1 (Acción - Almacenamiento)**:
  * **Servicio**: Google Sheets (`Add a Row`)
  * **Datos procesados**: Timestamp, Nombre de cliente, Correo electrónico, Producto solicitado, Cantidad y Estado inicial (`Pendiente`).
* **Paso 2 (Acción - Notificación y Alerta Operativa)**:
  * **Servicio**: Gmail (`Send an Email`)
  * **Destino**: Correo de confirmación al cliente / alerta operativa de despacho
  * **Asunto**: Confirmación de recepción de pedido

## 2. Evidencia de Ejecución

![Captura de pantalla de la integración](captura-integracion.png)

## 3. Justificación Técnica: API vs. Webhook

En este escenario se implementa un modelo basado en eventos (**Webhook / Instant Trigger**) en lugar de consultas periódicas (**Polling / API tradicional**):
* **Eficiencia de recursos**: El webhook elimina peticiones HTTP vacías e innecesarias cada 5 o 15 minutos, ejecutando la automatización en el instante en que el cliente envía su orden.
* **Latencia reducida**: Garantiza respuesta inmediata hacia el cliente y despacho ágil hacia el equipo de inventario sin retrasos acumulados.

## 4. Aplicación al Proyecto Integrador

Este flujo resuelve el cuello de botella identificado en el proceso comercial del proyecto integrador (atención y registro manual de solicitudes):
* **Eliminación del reproceso manual**: Se suprime la digitación manual de pedidos en hojas de control, reduciendo el riesgo de error humano a cero.
* **Trazabilidad en tiempo real**: Conecta la capa de captura comercial con el registro operativo y la alerta al personal de despacho sin intervención humana directa.

---
## Registro de Consulta y Soporte Técnico (IA)
* **Prompt utilizado**: 
  > "Necesito asesoría técnica para redactar la estructura en Markdown de un informe de laboratorio sobre automatización de procesos (INF320). Requiero organizar un caso práctico de integración usando Make (Google Forms -> Google Sheets -> Gmail), incluyendo una sección comparativa técnica entre Webhooks (instant trigger) y APIs (polling), y su aplicación para eliminar cuellos de botella en un e-commerce."
* **Alcance del apoyo**: Soporte en redacción técnica, estructuración de esquemas de integración y validación conceptual de arquitecturas basadas en eventos (webhooks).
