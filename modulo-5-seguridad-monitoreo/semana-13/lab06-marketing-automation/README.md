# Laboratorio 6 — Campaña de Marketing Automatizada y CRM
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Módulo 5:** Seguridad, monitoreo y optimización continua de los procesos de negocios  
**Negocio:** Panamá Tech Store (Comercio electrónico de tecnología y accesorios)  
**Herramienta:** HubSpot CRM & Marketing Automation

---

## 1. Justificación de negocio
En **Panamá Tech Store**, una proporción importante de los visitantes agrega productos de tecnología (audífonos inalámbricos, periféricos y accesorios) al carrito de compras, pero abandona la sesión antes de completar el pago. Ejecutar seguimiento manual por correo es lento, inconsistente y no escala cuando aumenta el tráfico diario.

Implementar una campaña automatizada de **recuperación de carrito abandonado** en **HubSpot** permite:
* **Recuperar ingresos perdidos sin intervención manual:** reimpactar al cliente en el momento oportuno (4 horas después del abandono), cuando la intención de compra sigue alta.
* **Centralizar el seguimiento en el CRM:** registrar automáticamente en el perfil del contacto si abrió el correo o completó la compra dentro de una ventana de 7 días.
* **Evitar mensajes irrelevantes:** excluir mediante segmentación dinámica a quienes ya compraron o tienen otro ciclo de vida, mejorando la tasa de apertura y reduciendo bajas de suscripción.

---

## 2. Segmentación y Trigger (Disparador)

### Criterios de segmentación aplicados
* **Inclusión:** Contactos que registraron el evento de *Carrito abandonado* en las últimas **24 horas**.
* **Filtro de ciclo de vida:** El estado del ciclo de vida en el CRM **NO es** `"Cliente"` (evita enviar recordatorios a usuarios que acaban de cerrar su compra).
* **Filtro de recurrencia:** Fecha de última compra hace más de 30 días o sin compra registrada en el período activo, manteniendo separados los casos de alto ticket para atención personalizada.

### Trigger y flujo de automatización
* **Disparador (Trigger):** Inscripción automática en el workflow al detectarse el evento `Carrito abandonado (últimas 24h)`.
* **Temporizador y control:** Espera de **4 horas** antes del primer envío y evaluación mediante rama condicional (`Sí / No`) a los **7 días** para detener la secuencia si el contacto ya completó la compra o enviar un segundo recordatorio en caso contrario.

![Workflow de segmentación y trigger en HubSpot](hubspot-segmentacion-workflow.png)

---

## 3. Configuración del Email Automatizado

El correo de recuperación fue diseñado siguiendo las mejores prácticas de conversión y personalización:
1. **Asunto personalizado con urgencia:** `{{ contact.firstname }}, ¡tu carrito te espera! 🛒`
2. **Saludo personalizado:** `Hola {{ contact.firstname }},`
3. **Contenido relevante:** Resumen dinámico del producto dejado en el carrito (*Audífonos Inalámbricos Pro - $199.99*).
4. **Prueba social:** Mensaje de respaldo (*"Más de 2,000 personas compraron esto este mes"*).
5. **Llamada a la acción (CTA):** Botón directo **"Completa tu compra"** vinculado al checkout del carrito.
6. **Cumplimiento legal:** Pie de página con datos del comercio y enlace visible para **cancelar suscripción**.

![Editor de email automatizado en HubSpot](hubspot-email-editor.png)

---

## 4. Declaración de uso de IA
| Campo | Detalle |
| :--- | :--- |
| **¿Se utilizó IA en este laboratorio?** | Sí |
| **Herramienta utilizada** | Google Gemini |
| **Propósito de uso** | Apoyo en la redacción del copy persuasivo del correo electrónico, estructuración de la justificación de negocio y organización de los textos descriptivos incluidos en las evidencias visuales. |
| **Datos de prueba** | Ficticios / anonimizados para fines académicos. |
