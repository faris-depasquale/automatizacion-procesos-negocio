# Checkpoint 3 — Chatbot / Asistente Virtual Básico Funcional
**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Entrega:** Semana 12 · **Peso:** 25% del proyecto integrador

## Datos del equipo
| Campo | Información |
| :--- | :--- |
| **Equipo** | Individual — Faris De Pasquale |
| **Negocio** | Panamá Tech Store (Comercio electrónico de tecnología y accesorios) |
| **Herramienta de chatbot usada** | Voiceflow (integrado vía Webhook/API con Make.com y Google Sheets) |

---

## 1. Descripción del chatbot
El asistente virtual de **Panamá Tech Store** funciona como el *frontend conversacional* de atención al cliente y autogestión de pedidos. Está orientado a compradores en línea y clientes frecuentes en Panamá que necesitan verificar el estado de sus compras, confirmar disponibilidad de productos en inventario antes de pagar o solicitar atención personalizada sin tiempos de espera. El asistente está desplegado como widget web embebido en la tienda en línea y conectado mediante peticiones HTTP/Webhook al flujo automatizado de pedidos e inventario.

---

## 2. Intents implementados (mínimo 3)
| # | Intent | Descripción | Ejemplos de utterances |
| :--- | :--- | :--- | :--- |
| 1 | `consultar_estado_pedido` | Permite al cliente rastrear el estatus actual, producto asociado y entrega estimada de su orden mediante el número de pedido (`@numero_pedido`). | "¿Dónde está mi pedido #1048?", "Quiero rastrear mi envío", "¿Cuál es el estado de mi orden #1052?" |
| 2 | `consultar_disponibilidad_producto` | Consulta en tiempo real si un artículo (`@nombre_producto`) cuenta con unidades en inventario, su precio y opción de reserva. | "¿Tienen disponible el Teclado Mecánico RGB?", "¿Hay stock de audífonos inalámbricos?", "¿Cuánto cuesta y si tienen el mouse gamer?" |
| 3 | `escalar_agente_humano` | Detecta casos complejos, reclamos o solicitudes explícitas de soporte humano, generando un ticket de atención y transfiriendo el contexto a un asesor. | "Quiero hablar con un agente humano", "Necesito ayuda de una persona real", "Tengo un problema con mi garantía, pásame con soporte" |

---

## 3. Guion de pruebas (mínimo 9 casos, 3 por intent)

### Intent 1: `consultar_estado_pedido`
| # | Utterance probada | Respuesta del chatbot | ¿Correcta? |
| :--- | :--- | :--- | :--- |
| 1 | "¿Dónde está mi pedido #1048?" | "Tu pedido #1048 (Audífonos Inalámbricos Pro) está **En Camino**. Entrega estimada: hoy antes de las 5:00 p.m." | Sí |
| 2 | "Quiero rastrear mi envío, el número es 1052" | "El pedido #1052 se encuentra en estado **Preparando en Bodega** y saldrá a reparto en el próximo turno." | Sí |
| 3 | "¿Ya entregaron la orden #9999?" | "No encontré registros para el pedido #9999. Por favor verifica el número de 4 dígitos o escribe 'agente' para ayudarte." | Sí |

### Intent 2: `consultar_disponibilidad_producto`
| # | Utterance probada | Respuesta del chatbot | ¿Correcta? |
| :--- | :--- | :--- | :--- |
| 1 | "¿Tienen disponible el Teclado Mecánico RGB?" | "Sí, tenemos **8 unidades disponibles** en sucursal Panamá por **$65.00**. ¿Deseas reservar uno?" | Sí |
| 2 | "¿Hay stock del Monitor Curvo 27 pulgadas?" | "Actualmente el Monitor Curvo 27\" está **Agotado (0 unidades)**. ¿Deseas que te registre en la lista de espera para notificarte por correo?" | Sí |
| 3 | "Busco el cargador rápido USB-C de 65W, ¿tienen?" | "Contamos con **14 unidades en stock** del Cargador Rápido USB-C 65W a **$24.99** con entrega inmediata." | Sí |

### Intent 3: `escalar_agente_humano`
| # | Utterance probada | Respuesta del chatbot | ¿Correcta? |
| :--- | :--- | :--- | :--- |
| 1 | "Quiero hablar con un agente humano" | "Con gusto te conecto con un asesor de soporte. Tu ticket **#TK-209** fue enviado y te atenderán en breve." | Sí |
| 2 | "Necesito que una persona me atienda por un cambio de producto" | "Entendido. He registrado tu solicitud de cambio bajo el ticket **#TK-210** y notifiqué al equipo de atención al cliente." | Sí |
| 3 | "Pásame con soporte técnico por favor" | "Transfiriendo tu conversación con soporte técnico. Un especialista revisará tu historial y te responderá en menos de 10 minutos." | Sí |

---

## 4. Integración con el flujo de automatización
* [x] **Integración técnica directa** (el chatbot dispara o consulta el flujo de automatización)
* [ ] Integración conceptual (el chatbot y el flujo comparten datos pero no están conectados técnicamente aún)

**Descripción:**  
El chatbot en **Voiceflow** actúa como la capa de entrada conversacional conectada directamente mediante bloques **API / Webhook (`POST`)** al escenario de **Make.com** desarrollado en el Checkpoint 2 y el Laboratorio 5:
1. Cuando el usuario consulta un pedido (`consultar_estado_pedido`), Voiceflow captura la entidad `@numero_pedido` y envía una petición JSON al Webhook de Make, el cual busca la fila correspondiente en **Google Sheets (Base de Pedidos)** y devuelve el estado actualizado al chat.
2. Cuando consulta inventario (`consultar_disponibilidad_producto`), el Webhook consulta la hoja maestra de stock; si el inventario es `0`, activa la rama de excepción para registrar al cliente en la lista de espera y notificar por **Gmail**.
3. Cuando solicita un asesor (`escalar_agente_humano`), el flujo dispara una alerta por **Gmail** al equipo de soporte con el resumen de la conversación y el número de ticket generado.

---

## 5. Captura / evidencia de funcionamiento

### Arquitectura del flujo conversacional e integración API en Voiceflow
![Flujo conversacional en Voiceflow](captura-voiceflow-flujo.png)

### Pruebas funcionales en el simulador de Voiceflow (3 intents validados)
![Pruebas funcionales del chatbot en Voiceflow](captura-voiceflow-pruebas.png)

---

## 6. Qué falta para la entrega final
* [ ] Diagrama BPMN TO-BE finalizado (incorporando el canal conversacional automatizado)
* [ ] Tablero de KPIs (Lab 7 — semana 14: tasa de resolución automática, tiempo promedio de respuesta y pedidos consultados)
* [ ] Checklist de seguridad y cumplimiento (minimización de datos personales en logs del chatbot y validación de tokens Webhook)
* [ ] Pruebas integrales de extremo a extremo con casos borde adicionales y video corto de demostración final

---

## Declaración de uso de IA
| Campo | Detalle |
| :--- | :--- |
| **¿Se usó IA para construir el chatbot?** | Sí |
| **Herramienta(s)** | Voiceflow (motor NLU/conversacional) y Google Gemini (apoyo en redacción y estructuración de evidencias) |
| **Para qué se usó la IA** | Para el reconocimiento de intenciones (NLU) y clasificación de utterances dentro de Voiceflow, así como apoyo en la redacción del guion de pruebas y textos descriptivos de las capturas de interfaz. |
| **El equipo puede explicar el flujo de conversación** | Sí |
| **Los datos de prueba son ficticios/anonimizados** | Sí |
