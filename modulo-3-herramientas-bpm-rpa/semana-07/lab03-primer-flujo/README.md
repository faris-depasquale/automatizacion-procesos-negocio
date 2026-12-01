## Flujo: Registro de Pedidos Entrantes y Notificación

**Herramienta**: Make

**Disparador (Trigger)**:
- Aplicación: Gmail
- Evento: "Nuevo email recibido" con asunto que contiene "Nuevo pedido"

**Pasos del flujo**:
<<<<<<< HEAD
1. ACCIÓN: Google Sheets  Agregar fila
   - Columna "Fecha": {{ timestamp }}
   - Columna "Asunto": {{ email.subject }}

2. ACCIÓN: Gmail  Enviar email
=======
1. ACCIÓN: Google Sheets → Agregar fila
   - Columna "Fecha": {{ timestamp }}
   - Columna "Asunto": {{ email.subject }}

2. ACCIÓN: Gmail → Enviar email
>>>>>>> 67d29dd5d4ba8d21ed27b17e14687b0c8ef5bd3b
   - Para: angel.avila@up.ac.pa
   - Asunto: "Procesado: {{ email.subject }}"

**Captura de pantalla del flujo en la herramienta**:

![Captura de pantalla del flujo](captura-flujo.png)

**Declaración de uso de IA**: Se utilizó asistencia de IA únicamente para estructurar y verificar el formato Markdown de acuerdo a la plantilla solicitada.
