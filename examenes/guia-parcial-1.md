# Guía de Estudio Resuelta — Parcial 1
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Estudiante:** Faris De Pasquale  
**Cubre:** Módulos 1 y 2 completos

---

## Módulo 1 — Introducción a BPA

### Preguntas de práctica — teoría

**1. Diferencia entre BPA y BPR (con ejemplos en una tienda en línea)**
* **Automatización de Procesos de Negocio (BPA):** Consiste en usar software, reglas, webhooks o flujos automatizados para ejecutar tareas repetitivas de un proceso existente de forma más rápida, consistente y con menos intervención manual, sin cambiar de raíz el modelo operativo.
  * *Ejemplo en tienda en línea:* Que al aprobarse un pago, el sistema actualice automáticamente el estado del pedido y envíe el correo de confirmación con el número de guía.
* **Reingeniería de Procesos de Negocio (BPR):** Implica repensar y rediseñar desde cero la estructura del proceso o modelo operativo para lograr mejoras drásticas en costo, velocidad o servicio, eliminando o transformando etapas fundamentales.
  * *Ejemplo en tienda en línea:* Pasar de comprar y almacenar inventario propio en bodega a un modelo *dropshipping* donde los proveedores despachan directo al cliente final.

**2. Cuatro beneficios de la automatización de procesos en el comercio electrónico**
1. **Reducción del tiempo de ciclo:** Acelera confirmaciones, actualizaciones de inventario y respuestas a clientes.
2. **Menor tasa de error humano:** Evita fallos al copiar o digitar datos entre chats, hojas de cálculo y sistemas.
3. **Escalabilidad operativa:** Permite atender picos de pedidos o campañas sin aumentar proporcionalmente el trabajo manual.
4. **Mejor experiencia del cliente:** Brinda respuestas más rápidas, seguimiento oportuno y mayor confiabilidad en la compra.

**3. Panorama no-code/IA en automatización en 2026 (y al menos 3 herramientas)**
Es el ecosistema de plataformas visuales y asistentes/modelos de IA que permiten conectar aplicaciones, automatizar flujos de trabajo, clasificar intenciones o generar respuestas sin necesidad de programar sistemas complejos desde cero.
* **Herramientas:** Make, n8n, Zapier y Voiceflow.

**4. Clasificación: BPA (automatización) vs. BPR (reingeniería)**
* **a) Tienda que antes confirmaba pedidos por teléfono y ahora envía un email automático:** **BPA** — Automatiza una notificación/confirmación dentro del mismo flujo de pedidos.
* **b) Banco que elimina sus sucursales físicas y migra 100% a banca digital con chatbot de IA:** **BPR** — Rediseña de forma radical el modelo de atención y operación del banco.
* **c) Almacén que automatiza el envío de alertas cuando el stock baja de 10 unidades:** **BPA** — Automatiza una regla de monitoreo y aviso sobre un inventario ya existente.
* **d) Empresa que rediseña su cadena de suministro para trabajar sin inventario propio (dropshipping puro):** **BPR** — Transforma estructuralmente la cadena de suministro y el manejo de inventario.

**5. Por qué la automatización es estratégica para la competitividad en e-commerce en 2026**
Porque los clientes esperan inmediatez, visibilidad del estado de su pedido y atención continua, mientras que los márgenes y la competencia exigen operar con bajos costos y pocos errores. Quienes automatizan tareas repetitivas y conectan sus canales con datos confiables responden más rápido y dedican su talento humano a decisiones de mayor valor.

---

## Módulo 2 — Mapeo y modelado de procesos

### Notación BPMN — preguntas de práctica

**1. Identificación de elementos BPMN**
* **Círculo delgado en BPMN:** Representa un **evento** (de inicio con trazo fino, intermedio con doble línea o de fin con trazo grueso), que indica algo que sucede durante el proceso (por ejemplo, que llega un pedido o termina el flujo).
* **Rombo con una X:** Representa una **compuerta exclusiva (XOR / *Exclusive Gateway*)**, usada para tomar un camino u otro según una condición excluyente (por ejemplo, si el pago fue aprobado o rechazado).
* **Diferencia entre piscina (*pool*) y carril (*lane*):**
  * **Piscina (*pool*):** Representa a un participante o entidad independiente (por ejemplo, una organización o un sistema externo) y separa procesos que interactúan mediante mensajes.
  * **Carril (*lane*):** Es una subdivisión interna dentro de una misma piscina para organizar roles, áreas o responsables de las actividades dentro de ese proceso.

**2. Flujo del proceso textual (pedido en tienda en línea) para diagrama BPMN AS-IS**
* **Inicio:** Cliente realiza un pedido en la tienda en línea.
* **Actividad manual (Empleado):** Revisar el pedido manualmente.
* **Compuerta exclusiva (`¿Pago aprobado?`):**
  * **Si está aprobado:** Actualizar el inventario en una hoja de cálculo y enviar un correo de confirmación al cliente → **Fin**.
  * **Si está rechazado:** Notificar al cliente por correo para que reintente el pago → **Fin** (o retorno al reintento si aplica).

**3. Identificación de 3 errores comunes en un diagrama BPMN (preparación para el examen)**
1. **Uso incorrecto de compuertas:** Usar una compuerta exclusiva (`X`) sin etiquetas claras en las ramas o dividir un flujo paralelo con `X` en lugar de compuerta paralela (`+`).
2. **Flujos desconectados o sin cierre:** Tareas sin flecha de secuencia entrante/saliente, o caminos que terminan sin un evento de fin.
3. **Mezcla de niveles o roles:** Colocar tareas de un actor o sistema distinto en el carril equivocado o usar flujos de secuencia entre piscinas distintas en vez de flujo de mensaje (línea punteada).

---

### Técnicas de análisis de procesos

**1. Propósito de la observación directa (*walkthrough*) y diferencia con una entrevista**
* **Propósito:** Observar en tiempo real cómo se ejecuta el trabajo en el día a día para detectar cuellos de botella, rodeos, esperas o diferencias entre lo que se dice y lo que realmente ocurre.
* **Diferencia con una entrevista:** La entrevista se basa en el relato y la percepción de la persona entrevistada; la observación directa muestra la ejecución real y los tiempos o fallos prácticos en vivo.

**2. Cinco preguntas para entrevistar sobre el proceso de atención de reclamos en una tienda en línea**
1. ¿Por qué canales llegan los reclamos de los clientes y qué información se solicita al inicio?
2. ¿Cómo se valida si el reclamo procede (por ejemplo, producto dañado, error de envío o demora)?
3. ¿Qué pasos y sistemas se usan desde que se recibe el reclamo hasta que se da una solución o reembolso?
4. ¿En qué casos el reclamo se detiene o requiere aprobación de otra área o supervisión?
5. ¿Qué fallos o retrasos ocurren con mayor frecuencia al atender reclamos y cómo se registra el cierre?

**3. Indicadores operativos de un proceso (y 3 ejemplos para gestión de pedidos en e-commerce)**
Los **indicadores operativos** son métricas cuantitativas que miden el desempeño cotidiano de un proceso (rapidez, calidad, volumen o carga de trabajo).
* **Tiempo de ciclo / procesamiento del pedido:** Tiempo promedio desde que entra el pedido hasta que queda confirmado o despachado.
* **Tasa de error en pedidos:** Porcentaje de órdenes con datos incorrectos, problemas de stock o facturación/envío erróneo.
* **Pedidos procesados por hora o por turno:** Volumen de pedidos atendidos en un periodo determinado para medir capacidad y carga.

---

### Identificación de oportunidades de automatización

**1. Matriz de priorización (puntaje del 1 al 5) en gestión de pedidos**
* **a) Enviar email de confirmación de pedido — Puntaje: 5 / 5:** Es una tarea altamente repetitiva, de regla clara (disparada al confirmar el pedido) y de bajo riesgo lógico, ideal para automatizar de inmediato.
* **b) Negociar descuentos con proveedores por teléfono — Puntaje: 2 / 5:** Depende de criterio comercial, tono, contexto y negociación humana variable, por lo que no conviene automatizarlo como flujo estándar.
* **c) Actualizar el estado del pedido en el sistema de inventario — Puntaje: 4 / 5:** Es frecuente, sigue reglas claras y reduce errores de desfase entre stock y ventas al conectarse con el sistema o la hoja de control.

**2. Cuatro criterios principales para elegir un buen candidato de automatización**
1. **Volumen:** Un proceso con alta frecuencia aporta mayor ahorro acumulado que uno que ocurre rara vez.
2. **Repetibilidad:** Las tareas que se repiten de forma similar justifican el esfuerzo de configurar la automatización.
3. **Reglas claras:** Si las decisiones siguen condiciones objetivas y bien definidas, el flujo falla menos y es más fácil de mantener.
4. **Valor (impacto):** Prioriza procesos que reducen errores críticos, liberan horas valiosas o mejoran la experiencia del cliente.

---

## Ejercicio integrador de argumentación (tipo Sección 3)

**Caso:** Cadena de supermercados panameña donde los cajeros digitan manualmente al final del día en Excel el nombre, cantidad y precio de cada producto vendido para actualizar el inventario (2 horas diarias por tienda y errores frecuentes).
* **Opción A:** Conectar las cajas registradoras directamente al sistema de inventario mediante una integración.
* **Opción B:** Rediseñar completamente la cadena de suministro para implementar RFID en todos los productos y actualización de inventario en tiempo real.

**a) ¿Cuál es automatización incremental (BPA) y cuál es reingeniería (BPR)?**
* **Opción A es automatización incremental (BPA):** Mantiene la estructura operativa de caja y registro de ventas, pero reemplaza la digitación manual diaria en Excel por una conexión automatizada hacia el sistema de inventario.
* **Opción B es reingeniería (BPR):** Rediseña de manera integral la cadena de suministro y el control físico/logístico de los productos mediante etiquetas RFID y trazabilidad en tiempo real en toda la operación.

**b) ¿Cuál recomendarías para implementar en los próximos 3 meses? ¿Por qué?**
Recomendaría la **Opción A** en un horizonte de 3 meses porque es más rápida de implementar, requiere menor inversión y menor cambio organizacional que desplegar RFID en toda la cadena de suministro, y ataca de forma directa el problema inmediato (las 2 horas diarias de digitación manual y los errores en Excel). La Opción B puede evaluarse como una fase posterior si el negocio requiere trazabilidad logística más profunda.
