# Checkpoint 2 — Prototipo de Automatización Funcional

**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**
**Entrega:** Semana 9 · **Peso:** 25% del proyecto integrador

---

## Datos del equipo

| Campo | Información |
| :--- | :--- |
| **Equipo** | Panamá Tech Solutions (Modalidad Individual - Faris De Pasquale) |
| **Negocio** | Panamá Tech Store (E-commerce minorista de hardware, periféricos y accesorios) |
| **Proceso** | Proceso de Devolución de Pedido y Garantía Postventa |
| **Herramienta de automatización usada** | Make (Integromat) |

---

## 1. Descripción del prototipo implementado

**¿Qué automatiza exactamente el prototipo?**
El prototipo automatiza la sincronización entre el área de Logística/Almacén, el registro de inventario y las notificaciones de reembolso en el proceso postventa de Panamá Tech Store (Oportunidades 2 y 3 priorizadas en el Checkpoint 1). Cuando un técnico de bodega registra el dictamen de inspección física mediante un formulario digital, el flujo guarda automáticamente el caso en una hoja centralizada de control de devoluciones e inventario y evalúa mediante una compuerta condicional (Router) si la garantía procede. Si la inspección es **Aprobada**, dispara de forma inmediata un correo al cliente confirmando el trámite de reembolso; si es **Rechazada**, notifica automáticamente el motivo técnico del rechazo sin intervención manual de Atención al Cliente.

---

## 2. Diagrama del flujo implementado

```text
TRIGGER: Nuevo registro de inspección técnica en Almacén  ← Herramienta: Google Forms (Watch Responses)
    │
    ▼
PASO 1: Registrar resultado de inspección y actualizar control de devoluciones/stock  ← Herramienta: Google Sheets (Add a Row)
    │
    ▼
PASO 2: Evaluar dictamen técnico mediante compuerta condicional (Router)  ← Herramienta: Flow Control (Router)
    │
    ├── SI Resultado == "Aprobada": Enviar correo de aprobación de garantía y reembolso al cliente  ← Herramienta: Gmail (Send an Email)
    └── NO Resultado == "Rechazada" (excepción): Enviar correo de rechazo técnico con observaciones al cliente  ← Herramienta: Gmail (Send an Email)
```

### Captura de pantalla del flujo en la herramienta

![Flujo del prototipo en Make](captura-prototipo.jpg)

![Flujo del prototipo en Make](captura-prototipo.jpg)


---

## 3. Servicios integrados

| Servicio | Rol en el flujo | Tipo de conexión |
| :--- | :--- | :--- |
| **Google Forms** | **Trigger (`Watch Responses`):** Captura el dictamen de inspección técnica registrado en bodega (ID de caso, cliente, correo, SKU, resultado y monto). | Webhook / Polling (Conector nativo de Make) |
| **Google Sheets** | **Paso 1 (`Add a Row`):** Registra el caso en la hoja maestra de control de devoluciones y actualiza el estado del SKU para inventario y finanzas. | Conector nativo (API Google Sheets) |
| **Flow Control (Router)** | **Paso 2 (`Router` + Filtros):** Bifurca la ejecución según el criterio determinista `Inspección Aprobada` vs. `Inspección Rechazada`. | Lógica interna nativa de Make |
| **Gmail (Ruta A - Aprobada)** | **Paso 3A (`Send an Email`):** Notifica al cliente la aprobación de la garantía y el inicio del desembolso del reembolso. | Conector nativo (API Gmail) |
| **Gmail (Ruta B - Rechazada)** | **Paso 3B (`Send an Email`):** Notifica al cliente el rechazo de la garantía detallando el diagnóstico técnico registrado. | Conector nativo (API Gmail) |

---

## 4. Evidencia de funcionamiento

**¿Cómo demostrarás en clase que funciona?**
- [x] Demo en vivo durante la presentación del checkpoint
- [ ] Video corto adjunto (max 2 minutos)
- [x] Capturas de pantalla del flujo ejecutándose con datos de prueba

**Datos de prueba usados (ficticios / anonimizados):**

| Campo | Valor de prueba |
| :--- | :--- |
| **Nombre del cliente** | Juan García (ficticio) |
| **Email** | test@ejemplo.com (ficticio) |
| **Producto** | Teclado Mecánico RGB Keychron K2 (SKU: PTS-KB-042) |
| **ID de Caso** | DEV-2026-001 |
| **Resultado de Inspección** | Aprobada / Rechazada (ambas rutas validadas) |

---

## 5. Relación con el proceso AS-IS/TO-BE

| Paso del AS-IS | Ahora automatizado | Sigue siendo manual | Por qué |
| :--- | :---: | :---: | :--- |
| **Paso 1–3:** Solicitud del cliente, triaje de fotos y generación de guía courier | No | Sí | El alcance del MVP se centró en el cuello de botella interno Almacén–Finanzas (mayor impacto/menor esfuerzo). |
| **Paso 5:** Inspección física en banco de hardware en bodega | Parcialmente (registro) | Sí (prueba física) | La revisión física del hardware y verificación de número de serie requiere intervención técnica presencial. |
| **Paso 6:** Registro de ingreso del SKU devuelto en hoja de inventario | **Sí** | No | El módulo de Google Sheets inserta automáticamente la fila con el estado del SKU al enviarse el formulario. |
| **Paso 7:** Aviso entre Almacén y Atención al Cliente para habilitar reembolso | **Sí** | No | Elimina las 24–48 horas de espera pasiva y avisos informales por chat mediante el disparador inmediato en Make. |
| **Paso 8:** Redacción y envío de correo de resolución al cliente | **Sí** | No | Gmail envía automáticamente la notificación personalizada según la ruta aprobada o rechazada del Router. |

---

## 6. ¿Qué falta para el Checkpoint 3?

- [ ] **Incorporar alerta paralela a Finanzas/Atención al Cliente:** Añadir un módulo adicional de Gmail/Slack en la rama *Inspección Aprobada* con los datos bancarios/Yappy listos para ejecutar la transferencia sin consultar hojas manuales.
- [ ] **Ajustar el diagrama BPMN TO-BE (`bpmn-to-be-v1.bpmn` / `.svg`):** Documentar formalmente las tareas de servicio automatizadas, eventos de mensaje y compuertas exclusivas implementadas en el prototipo.
- [ ] **Medir indicadores TO-BE y preparar presentación final:** Comparar el Lead Time y Touch Time reales del prototipo frente a la línea base del Checkpoint 1 (4.2 días / 110 min activos) y grabar respaldo de ejecución en vivo.

---

## Declaración de uso de IA

| Campo | Detalle |
| :--- | :--- |
| **¿Se usó IA?** | Sí |
| **Herramienta(s)** | Gemini |
| **Para qué se usó** | Para estructurar la documentación técnica de `checkpoint-2.md` conforme a la plantilla oficial, redactar la tabla comparativa AS-IS vs. TO-BE y validar la lógica de filtros condicionales del escenario en Make. |
| **Qué hizo el equipo por su cuenta** | Diseño de la arquitectura funcional aplicada a Panamá Tech Store, definición de campos del formulario de inspección, mapeo de reglas de negocio (Aprobada/Rechazada) y gestión del repositorio en GitHub. |
| **El equipo puede explicar todo el flujo sin IA** | Sí |
