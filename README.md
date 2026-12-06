# Outreach Engine (n8n)

Cold-outreach pipeline for n8n that **researches each company's website, writes a short personalised email, sends it with a warm-up ramp, and triages the replies**, with free LLMs chained as fallbacks (Groq → Gemini → OpenRouter → local Ollama → plain templates). No paid API required. Sibling project of [Plan B](https://github.com/TomasArancibia1/planb-ia), which applies the same "never depend on one provider" idea to a coding agent.

> **Use it responsibly.** Cold email is regulated (CAN-SPAM, GDPR/ePrivacy, Chile's Ley 19.496 art. 28 B and others). The flows include an unsubscribe list, a sender-identity check, bounce brakes and a daily cap, but *you* are responsible for lawful use. Nothing here sends anything until you connect your own accounts.

## What is inside (`workflows/`)

| File | n8n workflow name | Role |
|---|---|---|
| `00-config.json` | Outreach Engine · 00 Config | The **only** place you edit: the Code node **«Config del negocio»** (business, sender, schedule, caps, AI chain, templates) |
| `01-create-queue.json` | Outreach Engine · 01 Create queue (run once) | Creates the queue spreadsheet with all its tabs and headers |
| `02-main.json` | Outreach Engine · 02 Main | Picks companies, profiles their site (robots.txt respected), drafts emails, quality-checks them |
| `03-send.json` | Outreach Engine · 03 Send | Sends on a schedule; respects ramp, hours, holidays, unsubscribes, bounce brake |
| `04-replies.json` | Outreach Engine · 04 Replies | Classifies replies (interested / not now / unsubscribe / out of office), drafts meeting slots |

Also see [`docs/SHEETS.md`](docs/SHEETS.md) (every tab and column) and [`templates/`](templates/) (one CSV with the header row per tab).

## Set up

1. Import the five workflows into n8n.
2. In `02-main`, `03-send` and `04-replies`, open the **«Config del negocio»** Execute Workflow node and point it to your imported `00-config` workflow (the placeholder `YOUR_CONFIG_WORKFLOW_ID` must be replaced). The node *Avisar freno por Telegram* in `03-send` is disabled by default: it calls an optional notifier workflow you would build yourself.
   Create credentials: Gmail OAuth2, Google Sheets OAuth2, Google Calendar OAuth2 (optional), Groq (and optionally Gemini, OpenRouter). Pick them in each node that shows `REPLACE_ME`.
3. Prepare the two spreadsheets (full column reference in [`docs/SHEETS.md`](docs/SHEETS.md)):
   - **Master sheet** (`SHEET_ID`, read-only for the flows): create tabs `EMPRESAS_LISTAS`, `CONTACTO`, `BAJAS` by importing `templates/EMPRESAS_LISTAS.csv`, `CONTACTO.csv` and `BAJAS.csv`.
   - **Queue sheet** (`COLA_ID`): run `01-create-queue` once. It creates `COLA`, `BAJAS_V2`, `ESTADO`, `RESPUESTAS`, `HISTORIAL` and `PENDIENTES_RANKING` with the right headers (the same headers are in `templates/` if you prefer to build it by hand).
   - Fill `PENDIENTES_RANKING` with the companies to prospect (this tab, not `EMPRESAS_LISTAS`, feeds the flow). `HISTORIAL` and `BAJAS` must each have at least one data row (flows fail closed otherwise); replace the placeholder rows.
4. Edit `00-config.json` → node **«Config del negocio»**: set `SHEET_ID`, `COLA_ID`, sender data, `DEMO_URL`, `DEMO_MINIATURA`, `SITIO_URL` (used in email 1), the offer and the templates. Messages are in Spanish; translate the template bank to adapt it.
5. Review the defaults before starting:
   - `MODO: 'aprobacion'`: only queue rows you mark `aprobado = SI` are sent. Move to `'autopiloto'` only once you trust the output.
   - Warm-up ramp (`RAMPA`): 20 emails/day, +10 every Monday up to 60, starting at the first date in the list. **Nothing is sent before that first date, so change the dates** to the Monday you want to start.

## Safety defaults

Credentials are never stored in the JSON. Templates avoid invented claims (a banned-phrases list blocks fake case studies). Bounce thresholds, a daily cap and an unsubscribe check run before every send.

**Security notes.**
- Website text and email replies are **untrusted input** that is fed to LLMs, so prompt injection is possible. Mitigations: the banned-phrases list, a deterministic final quality control on every email, and templates-only drafting by default (`USAR_IA_REDACCION: false`). Keeping `MODO: 'aprobacion'` (a human approves each row) is strongly recommended. Reply drafts are never sent automatically.
- The site profiler has an SSRF guard: only http/https on ports 80/443, and private, loopback, link-local, CGNAT and metadata addresses are rejected (also after DNS resolution).
  **Known limit:** the check resolves DNS before connecting, but n8n cannot pin the resolved IP, so DNS rebinding is not fully closed. Run n8n in a network that cannot reach private ranges or the cloud metadata endpoint (egress firewall rules).
- **LLM classification of replies is off by default** (`USAR_IA: false` in `00-config`). When enabled, the text of incoming replies is sent to your configured LLM providers (e.g. Groq); unclassified replies otherwise go to manual review.
- **Duplicate-send lock is best-effort**: Google Sheets has no atomic compare-and-set, so the lock in `03-send` lowers but cannot exclude a double send. Keep n8n production concurrency at 1 (`N8N_CONCURRENCY_PRODUCTION_LIMIT=1`) and run a single schedule for the send workflow.
- A **persistent brake** exists: when bounces trip a threshold, a reason is written to `ESTADO!B2` and nothing is sent until you delete that cell (see `docs/SHEETS.md`).

MIT licensed. Status: used in production by its author; shared as-is, issues welcome.

---

## Known limitations

- **Approval, brake and unsubscribes are re-checked right before each send** (`aprobado`, the `FRENO` cell and `BAJAS_V2` are re-read after the lock). A row set to `NO` or unsubscribed after the batch was selected is skipped and the run goes on with the next row; a persistent brake stops the batch. The check is still a read, not an atomic transaction, and the master `BAJAS` sheet (another spreadsheet) is only read when the batch is selected.
- **No exactly-once sending.** Google Sheets has no atomic compare-and-set and Gmail accepts a message before the queue row is updated, so a crash or two parallel runs can still send a duplicate. Run n8n with concurrency 1 (`N8N_CONCURRENCY_PRODUCTION_LIMIT=1`) and a single schedule, and reconcile uncertain sends by hand.
- **DNS rebinding is not fully closed** in the website profiler (n8n cannot pin the resolved IP). Block private ranges and cloud metadata addresses in the network where n8n runs.
- **AI reply classification is off by default** (`USAR_IA=false`). If you turn it on, the text of a received reply is sent to the configured model provider and its answer can mark a domain as opted out or pause follow-ups; keep a human review on those states.
- Not tested against real Gmail, Sheets or n8n Cloud in the development environment; test with a throwaway mailbox first.

# Outreach Engine (ES)

Prospección en frío para n8n: perfila el sitio de cada empresa, redacta un correo corto, lo envía con rampa de calentamiento y clasifica las respuestas, con IAs gratis en cadena. Solo editas `00-config.json`, en el nodo **«Config del negocio»**. Respeta la ley de tu país (en Chile, art. 28 B de la Ley 19.496): incluye lista de bajas, identidad del remitente y freno por rebotes.

## Flujos (`workflows/`)

`00-config` (Outreach Engine · 00 Config), `01-create-queue` (Outreach Engine · 01 Create queue), `02-main` (Outreach Engine · 02 Main: elige empresas, perfila el sitio y redacta), `03-send` (Outreach Engine · 03 Send: envía) y `04-replies` (Outreach Engine · 04 Replies: clasifica respuestas).

## Puesta en marcha

1. Importa los cinco flujos en n8n.
2. En `02-main`, `03-send` y `04-replies`, abre el nodo **«Config del negocio»** (Execute Workflow) y apúntalo a tu flujo `00-config` importado (reemplaza `YOUR_CONFIG_WORKFLOW_ID`). El nodo *Avisar freno por Telegram* de `03-send` viene desactivado: llama a un flujo de aviso opcional que debes armar tú.
   Crea las credenciales (Gmail, Google Sheets, Google Calendar opcional, Groq y opcionalmente Gemini u OpenRouter) y elígelas en los nodos que dicen `REPLACE_ME`.
3. Prepara las dos planillas (detalle de cada columna en [`docs/SHEETS.md`](docs/SHEETS.md), en inglés):
   - **Planilla maestra** (`SHEET_ID`, los flujos solo la leen): crea las pestañas `EMPRESAS_LISTAS`, `CONTACTO` y `BAJAS` importando los CSV de `templates/`.
   - **Planilla de cola** (`COLA_ID`): ejecuta `01-create-queue` una vez. Crea `COLA`, `BAJAS_V2`, `ESTADO`, `RESPUESTAS`, `HISTORIAL` y `PENDIENTES_RANKING` con sus encabezados.
   - Llena `PENDIENTES_RANKING` con las empresas a prospectar (esa pestaña alimenta el flujo, no `EMPRESAS_LISTAS`). `HISTORIAL` y `BAJAS` deben tener al menos una fila de datos; reemplaza las filas de ejemplo.
4. Edita **«Config del negocio»**: `SHEET_ID`, `COLA_ID`, datos del remitente, `DEMO_URL`, `DEMO_MINIATURA`, `SITIO_URL` (los usa el correo 1), la oferta y las plantillas.
5. Revisa los valores por defecto antes de partir:
   - `MODO: 'aprobacion'`: solo se envían las filas de la cola que marques con `aprobado = SI`. Pasa a `'autopiloto'` solo cuando confíes en el resultado.
   - Rampa (`RAMPA`): 20 correos al día, +10 cada lunes hasta 60, desde la primera fecha de la lista. **Antes de esa fecha no se envía nada: cambia las fechas** al lunes en que quieras partir.

## Seguridad

- El texto de los sitios web y las respuestas por correo son **entrada no confiable** que se pasa a modelos de lenguaje (riesgo de inyección de instrucciones). Se mitiga con la lista de frases prohibidas y un control de calidad final determinístico, y por defecto el borrador usa solo plantillas. Te recomendamos mantener el modo `aprobacion`, donde tú apruebas cada fila. Los borradores de respuesta nunca se envían solos.
- El perfilador de sitios tiene protección SSRF: solo http/https en los puertos 80/443, y rechaza direcciones privadas, de loopback, link-local, CGNAT y de metadatos (también tras resolver el DNS).
  **Límite conocido:** se resuelve el DNS antes de conectar, pero n8n no permite fijar la IP resuelta, así que el DNS rebinding no queda cerrado del todo. Ejecuta n8n en una red sin acceso a rangos privados ni al endpoint de metadatos (reglas de salida del firewall).
- **La clasificación de respuestas con IA viene apagada** (`USAR_IA: false` en `00-config`). Si la activas, el texto de las respuestas recibidas se envía a tus proveedores de IA (p. ej. Groq); sin ella, lo no clasificado va a revisión manual.
- **El candado anti-duplicados es de mejor esfuerzo**: Google Sheets no tiene comparar-y-escribir atómico, así que el candado de `03-send` reduce pero no excluye un doble envío. Mantén la concurrencia de producción de n8n en 1 (`N8N_CONCURRENCY_PRODUCTION_LIMIT=1`) y una sola programación para el flujo de envío.
- Existe un **freno persistente**: si los rebotes superan un umbral, se escribe el motivo en `ESTADO!B2` y no se envía nada hasta que borres esa celda (ver `docs/SHEETS.md`).

Licencia MIT.
