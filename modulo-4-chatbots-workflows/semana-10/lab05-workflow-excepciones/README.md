# Laboratorio 5 — Workflow con manejo de excepciones

## Captura del flujo completo
![Flujo del Laboratorio 5 en Make](captura-workflow.png)

## Descripción de ramas
* **Rama Principal (Stock > 0):** Reserva el inventario disponible, confirma el pedido y envía la notificación al cliente junto con el registro final.
* **Rama de Excepción (Stock = 0):** Notifica al cliente que el producto está agotado y registra el caso en la lista de espera y log de excepciones para seguimiento.

## Datos entre pasos, trazabilidad y privacidad
* **Datos entre pasos:** ID/nombre del producto, cantidad solicitada, disponibilidad de stock, correo/identificador del cliente y estado del pedido.
* **Trazabilidad:** Cada ejecución deja registro del resultado (éxito o excepción) en la hoja de cálculo/log correspondiente, permitiendo identificar en qué paso o rama ocurrió un fallo.
* **Protección de datos:** Solo se pasan los datos estrictamente necesarios para procesar la orden y notificar el estado, evitando exponer información sensible o innecesaria.

## Declaración de uso de IA
La inteligencia artificial se utilizó únicamente como apoyo para redactar y organizar el texto descriptivo incluido dentro de la captura tomada en Make.com.
