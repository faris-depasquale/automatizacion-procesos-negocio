# Guía de Estudio Resuelta — Parcial 2
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Estudiante:** Faris De Pasquale  
**Cubre:** Módulo 3 completo + avance Módulo 4

---

## Módulo 3 — Herramientas BPM, RPA y no-code

### BPM vs. RPA

**1. Define BPM y RPA. ¿En qué se diferencian fundamentalmente?**
* **BPM (*Business Process Management*):** Es una disciplina o metodología integral de gestión orientada a diseñar, modelar, ejecutar, monitorear y optimizar los procesos de negocio de extremo a extremo.
* **RPA (*Robotic Process Automation*):** Es una tecnología de ejecución que utiliza robots de software (*bots*) para imitar las acciones repetitivas de un humano sobre la interfaz de usuario (UI) de aplicaciones existentes.
* **Diferencia fundamental:** Mientras BPM gestiona y gobierna todo el ciclo de vida y la arquitectura del proceso, RPA automatiza tareas puntuales y repetitivas a nivel de interfaz sin necesidad de modificar los sistemas subyacentes.

**2. Tabla comparativa BPM vs. RPA**

| Aspecto | BPM | RPA |
| :--- | :--- | :--- |
| **¿Es una disciplina o una tecnología?** | Disciplina / metodología de gestión (apoyada por suites de software) | Tecnología de automatización de tareas |
| **¿Requiere modificar los sistemas existentes?** | A veces (cuando se rediseña o integra la arquitectura del proceso) | No (trabaja directamente sobre la interfaz gráfica existente) |
| **Herramientas ejemplo** | Bizagi, Camunda, IBM BPM | UiPath, Blue Prism, Automation Anywhere |
| **Ciclo de vida que gestiona** | Ciclo completo del proceso (modelar → implementar → monitorear → optimizar) | Ejecución de tareas puntuales y repetitivas dentro de un flujo |

**3. ¿Son BPM y RPA excluyentes o complementarios? Da un ejemplo donde se usen juntos.**
Son **complementarios**.
* *Ejemplo en e-commerce:* Una plataforma **BPM** orquesta todo el proceso de devoluciones y reembolsos (recepción de solicitud, aprobación de política, actualización de estado y notificación al cliente), mientras que un bot **RPA** entra a un sistema contable antiguo (*legacy*) sin API para registrar el asiento del reembolso y descargar el comprobante.

---

### Plataformas RPA clásicas

**1. Tres principales proveedores de RPA clásico y una característica diferenciadora de cada uno**
* **UiPath:** Líder del mercado con un entorno de diseño visual muy intuitivo (*UiPath Studio*) y versión *Community Edition* gratuita.
* **Blue Prism:** Enfoque empresarial (*enterprise*) con fuerte gobernanza centralizada, seguridad y auditoría robusta.
* **Automation Anywhere:** Plataforma nativa en la nube (*cloud-native*) con capacidades cognitivas integradas (como *IQ Bot*) para procesar documentos no estructurados.

**2. ¿Cuándo es preferible usar RPA clásico en lugar de una herramienta no-code? Caso concreto en e-commerce**
Es preferible cuando se debe interactuar con **sistemas heredados (*legacy*), aplicaciones de escritorio o portales externos que no cuentan con APIs ni webhooks**, o cuando se requiere automatizar clics, lectura de pantalla y extracción de datos directamente en interfaces gráficas.
* *Caso concreto en e-commerce:* Un distribuidor cuyo sistema ERP de facturación e inventario corre en un software local antiguo de Windows sin API; un bot RPA lee los pedidos confirmados de la tienda en línea y los digita automáticamente en el ERP para emitir las facturas.

---

### Plataformas no-code/IA

**1. Diferencia entre Zapier, Make y n8n (facilidad de uso, conectores y plan gratuito)**
* **Zapier:** Es la más fácil de usar (muy intuitiva para perfiles de negocio), ofrece la mayor cantidad de conectores listos (+6,000 aplicaciones SaaS) y su plan gratuito incluye alrededor de 100 tareas/mes para flujos lineales simples.
* **Make:** Tiene facilidad media-alta con un lienzo visual muy potente para ramificaciones complejas, iteradores y manejo de errores, cuenta con más de 1,000 conectores y ofrece alrededor de 1,000 operaciones/mes en su plan gratuito.
* **n8n:** Requiere mayor perfil técnico (nodos, JSON y expresiones), posee más de 400 integraciones nativas (además de peticiones HTTP genéricas) y al ser *open-source* puede autoalojarse (*self-hosted*) con ejecuciones ilimitadas sin costo de licencia.

**2. Caso de selección: formulario web → agregar contacto al CRM → enviar email de bienvenida automático**
* **Herramienta elegida:** **Zapier** (o **Make**).
* **Justificación:** Es un flujo lineal directo de dos pasos entre aplicaciones SaaS estándar (formulario, CRM y correo), no requiere lógica compleja ni intervención sobre sistemas *legacy*, y Zapier cuenta con conectores nativos listos para configurarlo en pocos minutos y con bajo mantenimiento.

---

### Integración de sistemas (API, webhook, conector)

**1. Diferencia entre una API y un webhook con una analogía cotidiana**
* **API:** Es como **llamar por teléfono a un restaurante** cada cierto tiempo para preguntar si tu pedido ya está listo; tú haces la solicitud (*request*) cuando necesitas información o ejecutar una acción y recibes una respuesta (*response*).
* **Webhook:** Es como **dejar tu número para que el restaurante te envíe un mensaje apenas salga tu pedido**; el sistema origen avisa automáticamente en tiempo real al sistema destino en cuanto ocurre un evento.

**2. Diferencia en Zapier entre un trigger por polling y un trigger instantáneo (webhook)**
* **Trigger por polling:** Zapier consulta periódicamente (por ejemplo, cada 5 o 15 minutos) la aplicación de origen para revisar si hay registros nuevos desde la última comprobación.
* **Trigger instantáneo (webhook):** La aplicación de origen envía una notificación HTTP inmediata a Zapier en el mismo segundo en que ocurre el evento, disparando el flujo sin espera.

**3. Flujo de datos: pedido en tienda → actualizar inventario en Google Sheets → alertar proveedor si stock < 10**
* **Trigger:** Nuevo pedido confirmado en la tienda en línea (webhook de orden creada/pagada).
  * *Datos que salen:* `order_id`, `sku_producto`, `nombre_producto`, `cantidad_comprada`.
* **Paso 1 — Buscar producto en Google Sheets (Inventario):** Busca la fila correspondiente al `sku_producto`.
  * *Datos que fluyen:* `fila_id`, `stock_actual`, `email_proveedor`, `cantidad_reposicion`.
* **Paso 2 — Calcular y actualizar stock en Google Sheets:** Resta `cantidad_comprada` al `stock_actual` para obtener `nuevo_stock` y actualiza la celda de inventario.
  * *Datos que fluyen:* `sku_producto`, `nombre_producto`, `nuevo_stock`, `email_proveedor`.
* **Paso 3 — Condición / Filtro (`nuevo_stock < 10`):** Evalúa si el inventario resultante quedó por debajo de 10 unidades.
* **Paso 4 — Acción (si cumple condición): Enviar email al proveedor:** Envía correo automático solicitando reposición.
  * *Datos que fluyen:* Destinatario (`email_proveedor`), asunto con `nombre_producto` y cuerpo con `nuevo_stock` y cantidad sugerida.

---

## Módulo 4 — Avance: Principios de diseño de workflows

**1. ¿Qué significa que un workflow sea "trazable" y por qué es importante para la auditoría?**
Un workflow es **trazable** cuando registra de forma ordenada y verificable cada ejecución: qué evento lo disparó, qué datos entraron y salieron en cada paso, qué rutas condicionales tomó, qué usuario o sistema intervino y si ocurrió algún error o reintento. Es fundamental para la auditoría porque permite reconstruir incidentes, demostrar cumplimiento normativo, detectar cuellos de botella y rendir cuentas sobre cambios en los datos.

**2. Ejemplo de workflow con trigger, condición, manejo de excepción y acción final**
* **Trigger:** Webhook recibido al enviarse un nuevo pedido desde la tienda web.
* **Validación / Manejo de excepción:** Antes de procesar, verifica si el `sku_producto` existe y si el correo del cliente tiene formato válido; **si falta algún dato o falla la conexión con la base de datos**, captura el error, registra el incidente en una hoja `Log_Errores` y envía una alerta al administrador para revisión manual.
* **Condición (*if-then*):** Si los datos son válidos, evalúa `¿stock_disponible >= cantidad_pedida?`.
  * *Si es verdadero:* Descuenta inventario en Google Sheets.
  * *Si es falso:* Marca el pedido como `Pendiente por reposición`.
* **Acción final:** Envía un correo de confirmación (o notificación de espera) al cliente y registra la métrica de tiempo de ejecución.

**3. Los 4 principios de diseño de procesos automatizados**
1. **Modularidad / Simplicidad:** Dividir flujos complejos en pasos o subprocesos claros y reutilizables, fáciles de entender y mantener.
2. **Idempotencia y control de duplicados:** Garantizar que si un evento se reintenta o llega dos veces, no duplique cobros, pedidos ni registros.
3. **Manejo explícito de excepciones y resiliencia:** Prever fallos de red, datos incompletos o reglas de negocio no cumplidas mediante rutas alternativas, reintentos y alertas.
4. **Trazabilidad y observabilidad:** Mantener registros (*logs*) claros de entradas, salidas, tiempos y estados para monitorear y auditar el proceso en producción.

---

## Caso práctico integrador (tipo Sección 3 del examen)

**Contexto:** Pyme panameña de ropa en línea donde los pedidos llegan por WhatsApp, un empleado revisa el inventario en una hoja de cálculo, confirma o se disculpa según stock y registra la venta en otra hoja.

**a) Plataforma no-code elegida y justificación**
* **Plataforma:** **Make** (integrado con WhatsApp Business API / chatbot y Google Sheets).
* **Justificación:** Permite manejar bifurcaciones condicionales (`if/else`), búsquedas y actualizaciones en múltiples hojas de Google Sheets, formateo de mensajes y rutas de manejo de errores dentro de un flujo visual claro y con un plan gratuito amplio para una pyme.

**b) Trigger del flujo**
* **Trigger:** **Webhook instantáneo** disparado cuando llega una solicitud de pedido estructurada desde WhatsApp (por ejemplo, vía bot/formulario de WhatsApp Business con producto, talla, cantidad y datos del cliente).

**c) Pasos del flujo (incluyendo la rama de excepción "sin stock")**
1. **Recepción y parseo de datos:** El webhook recibe los datos del pedido del cliente.
2. **Consulta de inventario (Google Sheets — Hoja `Inventario`):** Busca la fila que coincida con el código/modelo y talla solicitados para leer el `stock_actual`.
3. **Compuerta condicional (`Router / If-Else`):** Evalúa si `stock_actual >= cantidad_solicitada`.
   * **Rama 1 — Hay stock (`Sí`):**
     1. Actualiza la hoja `Inventario` restando la cantidad pedida (`stock_actual - cantidad_solicitada`).
     2. Agrega una nueva fila en la hoja `Ventas` con fecha, cliente, teléfono, producto, talla, cantidad y estado `Confirmado`.
     3. Envía un mensaje automático por WhatsApp al cliente confirmando el pedido, el monto y los datos de pago/entrega.
   * **Rama 2 — Excepción "Sin stock" (`No`):**
     1. Registra la consulta en una pestaña `Demanda_Sin_Stock` (para saber qué tallas/prendas reponer).
     2. Envía un mensaje automático por WhatsApp disculpándose por la falta de disponibilidad inmediata, indicando si hay tallas alternativas o tiempo estimado de reposición.
   * **Manejo de error técnico (*Error Handler*):** Si Google Sheets o WhatsApp fallan al responder, registra el fallo en `Log_Errores` y notifica al encargado para atención manual.

**d) Servicios integrados (conectados)**
* **WhatsApp Business API** (recepción de pedidos y envío de respuestas automáticas).
* **Make** (orquestador lógico, webhooks, filtros y manejo de excepciones).
* **Google Sheets** (base de datos de `Inventario`, registro de `Ventas` y log de `Demanda_Sin_Stock`).

**e) Datos que fluyen entre los pasos**
* **Del Trigger al Paso 2:** `nombre_cliente`, `telefono_whatsapp`, `codigo_prenda`, `talla`, `cantidad_solicitada`.
* **Del Paso 2 a la Condición:** `fila_inventario`, `stock_actual`, `precio_unitario`.
* **De la Condición a la Rama "Sí":** `nuevo_stock`, `total_pedido` (`cantidad_solicitada * precio_unitario`), `datos_cliente`, `estado = "Confirmado"`.
* **De la Condición a la Rama "No":** `telefono_whatsapp`, `nombre_cliente`, `codigo_prenda`, `talla`, `stock_actual` (para informar disponibilidad real o registrar demanda perdida).
