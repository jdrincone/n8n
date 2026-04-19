# Okuo + Nutrinor — Asistente Unificado WhatsApp

Workflow de n8n que expone un **asistente conversacional por WhatsApp** capaz de atender dos dominios distintos desde el mismo número:

1. **Consultas a sensores IoT** de la planta de peletizado de Nutrinor (temperaturas, humedad, corrientes y voltajes del motor trifásico) contra la API de Ubidots.
2. **Generación de reportes de descargue** de buques graneleros de maíz con aplicación del preservante Inhimold, integrando con un backend Lambda + S3 + Google Drive + Gmail.

El ruteo entre ambos especialistas lo hace un **agente orquestador LLM** que clasifica el mensaje entrante.

---

## Arquitectura a alto nivel

```
                 WhatsApp (usuario)
                         │
                         ▼
                ┌─────────────────┐
                │   Wh Input      │  WhatsApp Trigger
                └────────┬────────┘
                         ▼
                ┌─────────────────┐
                │   Normalizar    │  Extrae userText, chatId, userName, ...
                └────────┬────────┘
                         ▼
                ┌─────────────────────┐
                │ Agente Orquestador  │  LLM (GPT-4.1-mini, temp=0)
                │   + Memoria PG      │  Memoria conversacional por chatId
                └────────┬────────────┘
                         ▼
                ┌─────────────────┐
                │  Parse Router   │  Parsea JSON {route, message, query}
                └────────┬────────┘
                         ▼
                ┌─────────────────┐
                │  Switch Router  │  route = direct | sensor | okuo
                └──┬──────┬───────┘
                   │      │      └──────────────┐
         direct    │      │ sensor              │ okuo
                   ▼      ▼                     ▼
         ┌───────────┐  ┌────────────────┐   ┌──────────────┐
         │ WA reply  │  │ Agente Nutrinor│   │ Agente Okuo  │
         │ directo   │  │ + tools Ubidots│   │ (ask/confirm)│
         └───────────┘  └───────┬────────┘   └──────┬───────┘
                                │                   │
                                ▼                   ▼
                        WA reply Sensor       IF confirmed?
                                                    │
                                       ┌────────────┴─────────────┐
                                       │ sí                       │ no
                                       ▼                          ▼
                              Lambda Generar Reporte      WA (pide faltantes
                                       │                   o confirmación)
                                       ▼
                                  IF API OK?
                                       │
                              ┌────────┴─────────┐
                              │ s3://...         │ error
                              ▼                  ▼
                         Parse S3 URL       WA: error
                              ▼
                         S3: Descargar HTML
                              ▼
                         Limpiar HTML  (parsea tablas, calcula métricas,
                              ▼         detecta banderas operativas)
                         Drive: Subir HTML
                              ▼
                         Resumir Reporte (LLM analista)
                              ▼
                         WA: Enviar Resumen
                              ▼
                         Gmail: Enviar Resumen
```

---

## Componentes

### 1. Entrada y normalización

- **Wh Input** (`whatsAppTrigger`): recibe `messages` del webhook de WhatsApp Business.
- **Normalizar** (`set`): expone `userText`, `chatId`, `userName`, `messageId`, `phoneNumberId`.

### 2. Orquestador (router LLM)

- **Agente Orquestador** (`langchain.agent` + GPT-4.1-mini, temp=0).
- **Memoria Orquestador**: Postgres chat memory con `sessionKey = orq::{chatId}`, ventana 8.
- **Parse Router** (`code`): robusto al formato de salida del LLM — admite JSON envuelto en ``` ```, texto previo/posterior, fallback a `direct`.
- **Switch Router**: rutea a una de tres ramas según `route`.

Su salida es siempre:

```json
{
  "route": "direct" | "sensor" | "okuo",
  "message": "<solo si direct>",
  "query":   "<si sensor|okuo: pregunta reformulada>"
}
```

### 3. Rama `direct`

- **WA: Respuesta Orquestador**: envía `message` por WhatsApp. Usada para saludos, redirecciones out-of-scope y preguntas de aclaración.

### 4. Rama `sensor` — Asistente IoT Nutrinor

- **Agente Nutrinor** (GPT-4.1-mini, temp=0.1) con memoria `nut::{chatId}` (ventana 10) y tres tools:
  - `ubidots_get_values` (HTTP): lecturas crudas de un sensor en un rango `[start_ms, end_ms]` vía Ubidots.
  - `ubidots_last_value` (HTTP): último valor registrado (para "ahora / actual").
  - `compute_stats` (JS): calcula `count, mean, median, min, max, p25, p75, stddev` a partir del array de valores.
- Traduce lenguaje natural ("promedio de temperatura salida enfriador ayer") a device/variable/ventana epoch-ms, y responde en formato WhatsApp con 1 decimal de unidad, emojis moderados y máx. 800 caracteres.
- **WA: Respuesta Sensor** envía el texto final.

### 5. Rama `okuo` — Generador de reportes de descargue

- **Agente Okuo** (GPT-4.1-mini, temp=0.2) con memoria `okuo::{chatId}` (ventana 20).
- Extrae del usuario los 5 parámetros del reporte (`ini_date`, `fin_date`, `client_key`, `vessel_name`, `total_corn`) y sigue un protocolo en 4 estados:
  - `ask_missing` (faltan datos)
  - `ask_confirmation` (resume y pide "sí")
  - `confirmed` (el usuario aprobó)
  - `out_of_scope`
- **Parse Okuo Output** (`code`): parsea el JSON y expone `action`, `payload`, `message`.
- **IF Confirmed**: si el usuario confirmó, arranca la rama de generación; si no, el bot responde el mensaje del agente (preguntas / resumen).
- **WA: Procesando**: avisa al usuario que el reporte se está generando.
- **Lambda: Generar Reporte** (`httpRequest`, `POST <LAMBDA_REPORT_GENERATE_URL>`): envía el `payload` validado; Bearer auth por credential genérica.
- **IF API OK**: verifica que la respuesta incluya `s3_url` tipo `s3://...`.
- **Parse S3 URL**: descompone `bucket`, `fileKey`, `fileName`, `chatId`.
- **S3: Descargar HTML**: baja el reporte generado.
- **Limpiar HTML**: nodo grande en JS que:
  - Quita scripts, styles, svgs, imágenes base64 y comentarios.
  - Parsea las tablas clave (diario por bomba, totales, histórico) y extrae `cliente_canonical`, `vessel_canonical`.
  - Calcula métricas: `promedio_diario_activo_L`, `dia_pico`, `dia_min_activo`, `bomba_top`, `concentracion_bomba_top_pct`, `pct_cumplimiento_maiz`, `historia_stats`, `percentil_dosis_actual`, `ranking_dosis_actual`.
  - Emite **banderas operativas**: `cumplimiento`, `dosis_vs_historia`, `concentracion_bomba`, `dias_sin_aplicacion`, `dosis_logica_vs_fisica`.
- **Drive: Subir HTML**: archiva el informe en la carpeta compartida `<DRIVE_FOLDER_ID>`.
- **Resumir Reporte** (`chainLlm` + GPT-4.1-mini, temp=0.2): convierte el JSON procesado en un resumen ejecutivo para WhatsApp de 600-900 chars, con negritas, bullets y emojis controlados.
- **WA: Enviar Resumen**: manda el resumen al usuario.
- **Gmail: Enviar Resumen**: envía el mismo resumen en HTML estilizado al buzón de reportes.
- **WA: Error Lambda**: rama de fallback si la generación del reporte falla.

---

## Memoria conversacional

Todas las memorias usan Postgres (`memoryPostgresChat`) contra la tabla `chat_histories_unified`, particionada por prefijo de `sessionKey`:

| Agente        | sessionKey              | Ventana |
|---------------|-------------------------|---------|
| Orquestador   | `orq::{chatId}`         | 8       |
| Nutrinor      | `nut::{chatId}`         | 10      |
| Okuo          | `okuo::{chatId}`        | 20      |

Esto permite que cada especialista conserve su propia historia sin interferir con el router.

---

## Credenciales y secretos requeridos

El JSON que se publica en este repo **no contiene credenciales reales**. Antes de importarlo a n8n hay que crear las siguientes credenciales y reemplazar los placeholders:

| Placeholder en el JSON                   | Credencial n8n              | Uso                                   |
|------------------------------------------|-----------------------------|---------------------------------------|
| `<WHATSAPP_TRIGGER_CREDENTIAL>`          | `whatsAppTriggerApi`        | Webhook entrante                      |
| `<WHATSAPP_API_CREDENTIAL>`              | `whatsAppApi`               | Envío de mensajes salientes           |
| `<OPENAI_CREDENTIAL>`                    | `openAiApi`                 | LLMs (4 nodos)                        |
| `<POSTGRES_CREDENTIAL>`                  | `postgres`                  | Memoria conversacional                |
| `<UBIDOTS_X_AUTH_TOKEN>` / `<UBIDOTS_BASE_URL>` | hardcoded en tool     | API de sensores                       |
| `<LAMBDA_REPORT_GENERATE_URL>`           | en la URL del HTTP node     | Endpoint del generador de reportes    |
| `<REPORT_API_BEARER_CREDENTIAL>`         | `httpHeaderAuth`            | Bearer para el Lambda                 |
| `<AWS_CREDENTIAL>`                       | `aws`                       | Descarga del HTML desde S3            |
| `<GOOGLE_DRIVE_CREDENTIAL>` + `<DRIVE_FOLDER_ID>` | `googleDriveOAuth2Api` | Archivado de informes                 |
| `<GMAIL_CREDENTIAL>` + `<REPORT_RECIPIENT_EMAIL>` | `gmailOAuth2`       | Envío del resumen por correo          |
| `<DEVICE_COOLER_IN/OUT/AMBIENT/MOTOR_3PH>` | — (placeholders en prompt) | Labels de dispositivos Ubidots        |
| `<WEBHOOK_ID>`, `<WORKFLOW_ID>`, etc.     | se regeneran al importar    | Identificadores internos de n8n       |

---

## Flujo de datos en una petición típica

### A) Consulta de sensor ("promedio de temperatura salida enfriador ayer")

1. Orquestador clasifica → `route=sensor`.
2. Agente Nutrinor selecciona `device_label=<DEVICE_COOLER_OUT>`, `variable_label=t1`.
3. Calcula `start_ms` y `end_ms` en epoch UTC (Bogotá = UTC-5).
4. Llama `ubidots_get_values`, luego `compute_stats` con el array de `value`.
5. Formatea respuesta (unidad, muestras, pico/mínimo) y la envía por WhatsApp.

### B) Reporte de descargue

1. Orquestador clasifica → `route=okuo`.
2. Agente Okuo recolecta los 5 datos, valida cliente contra lista cerrada, normaliza fechas/toneladas.
3. Responde `ask_confirmation` con resumen.
4. Usuario responde "sí" → `confirmed`.
5. Se invoca Lambda con el `payload`.
6. Se descarga el HTML generado desde S3, se limpia, se parsea y se calculan KPIs + banderas.
7. Se sube a Drive, se resume con LLM, se envía por WhatsApp y por Gmail.

---

## Notas de diseño

- **Tolerancia a fallos de formato LLM**: ambos parsers (`Parse Router` y `Parse Okuo Output`) limpian triple backtick, hacen match de `{ ... }` y tienen fallback a un mensaje seguro.
- **Zona horaria**: todo el contexto temporal está fijado a `America/Bogota` (UTC-5).
- **Separación de memorias**: los tres agentes comparten tabla pero no contexto, lo que evita que el router "recuerde" las idas y vueltas del generador de reportes.
- **Idempotencia de confirmación**: el agente Okuo sólo ejecuta tras un `ask_confirmation` previo; cambios de datos vuelven a `ask_confirmation` con el resumen actualizado.
