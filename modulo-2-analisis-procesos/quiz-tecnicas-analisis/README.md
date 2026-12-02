# Quiz — Técnicas de Análisis de Procesos
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Estudiante:** Faris De Pasquale  
**Negocio analizado:** Panamá Tech Store (Comercio electrónico de tecnología y accesorios)  
**Proceso evaluado:** Gestión manual de pedidos (Estado AS-IS)

---

## 1. Técnicas de análisis de procesos aplicadas
Para levantar el estado actual (AS-IS) del proceso de pedidos en **Panamá Tech Store** se combinan tres técnicas complementarias:
* **Entrevista estructurada:** Permite conocer el flujo real desde la perspectiva de quienes operan Ventas y Bodega, identificando excepciones y fricciones diarias.
* **Observación directa:** Verifica cómo se ejecuta realmente la revisión de inventario y la atención por mensajería, detectando tiempos muertos que no siempre se reportan en entrevistas.
* **Análisis de datos operativos:** Revisa historial de chats, hojas de cálculo de pedidos y reclamos para cuantificar tiempos promedio (~4.5 horas) y tasa de errores (~5%).

---

## 2. Guía de preguntas para la entrevista de análisis de proceso

### Sobre el proceso

**1. ¿Puedes describir el proceso paso a paso desde que inicia hasta que termina?**
1. El cliente envía su solicitud o pedido por mensaje directo (WhatsApp o chat).
2. El encargado de Ventas lee el mensaje y anota manualmente los datos del cliente y los productos solicitados.
3. Ventas abre la hoja de Excel de inventario para verificar si hay stock disponible.
4. Si hay disponibilidad, Ventas solicita el pago (Yappy o transferencia) y verifica manualmente el comprobante recibido.
5. Una vez confirmado el pago, Ventas notifica a Bodega para que prepare, empaque y despache el pedido.
6. Finalmente, Ventas envía de forma manual la confirmación y el número de seguimiento (tracking) al cliente y cierra el registro. Si no hay stock o falla el pago, avisa la demora o cancela manualmente.

**2. ¿Quiénes intervienen en el proceso? (roles, sistemas, departamentos)**
* **Cliente:** Inicia la solicitud, realiza el pago y consulta el estado del envío.
* **Ventas / Atención al Cliente:** Recibe mensajes, valida existencias, confirma pagos y responde dudas.
* **Bodega / Inventario:** Prepara, empaca y despacha los productos, además de reportar ajustes de stock.
* **Sistemas / Herramientas actuales:** WhatsApp, hojas de cálculo en Excel, correo electrónico y banca móvil (Yappy/transferencias).

**3. ¿Con qué frecuencia ocurre este proceso? (diario, semanal, por pedido)**
Ocurre **de forma diaria y por cada pedido recibido**, con picos de alta demanda en quincenas, fines de semana y campañas promocionales.

**4. ¿Cuánto tiempo toma desde el inicio hasta el fin en promedio?**
En promedio toma alrededor de **4.5 horas** desde que el cliente escribe hasta que se confirma y despacha el pedido, pudiendo extenderse aún más si el mensaje llega fuera del horario laboral.

---

### Sobre los problemas

**5. ¿Cuáles son los pasos que más tiempo consumen? ¿Por qué?**
La **verificación manual de stock en Excel** y la **conciliación de pagos y respuestas por WhatsApp**, porque obligan al asesor a cambiar constantemente de pantalla, buscar manualmente cada SKU y atender múltiples conversaciones simultáneas.

**6. ¿En qué pasos se cometen errores con más frecuencia?**
En la **transcripción manual de datos del pedido** (direcciones, modelos o cantidades) y en la **actualización tardía del inventario en Excel**, lo que genera una tasa de error cercana al **5%** (pedidos duplicados, ventas sin stock real o envíos con datos incompletos).

**7. ¿Hay pasos que se hacen manualmente que podrían automatizarse?**
Sí: la captura estructurada de pedidos, la validación y descuento automático de inventario, las respuestas a consultas frecuentes (estado de pedido y disponibilidad mediante chatbot), el envío automático de confirmaciones/tracking y el seguimiento de carritos abandonados.

**8. ¿Alguna vez el proceso "se atasca"? ¿En qué punto?**
Sí. El principal cuello de botella ocurre en la **validación de disponibilidad y confirmación de pago** durante horas pico o fuera de horario, así como en la **coordinación entre Ventas y Bodega** cuando la hoja de inventario no refleja las salidas recientes.

---

### Sobre los datos

**9. ¿Qué información se genera en cada paso? (formularios, emails, hojas de cálculo)**
* **Recepción del pedido:** Mensajes de chat con nombre del cliente, teléfono, dirección y productos.
* **Validación de stock y pago:** Registros en la hoja de cálculo de inventario/pedidos y capturas o comprobantes de pago.
* **Despacho y cierre:** Orden interna de empaque para Bodega, estado actualizado del pedido y mensaje de confirmación/tracking enviado al cliente.

**10. ¿Cómo se comunican los diferentes actores del proceso? (email, WhatsApp, sistema)**
La comunicación entre **Cliente y Ventas** se realiza principalmente por **WhatsApp**, mientras que la coordinación entre **Ventas y Bodega** depende de mensajes internos por WhatsApp, actualizaciones manuales en Excel y, ocasionalmente, correo electrónico.
