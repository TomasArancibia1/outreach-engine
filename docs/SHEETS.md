# Google Sheets reference

The flows use **two spreadsheets**. Header names (row 1) are matched by exact, case-sensitive text, so do not rename them. Keep the Spanish names: the code looks them up literally. Importable header rows live in [`../templates/`](../templates/) (one CSV per tab). Workflow `01-create-queue` builds the whole queue spreadsheet for you.

| Spreadsheet | Config key | Tabs | Flows access |
|---|---|---|---|
| Master (yours) | `SHEET_ID` | `EMPRESAS_LISTAS`, `CONTACTO`, `BAJAS` | **read-only**, never written |
| Queue | `COLA_ID` | `COLA`, `BAJAS_V2`, `ESTADO`, `RESPUESTAS`, `HISTORIAL`, `PENDIENTES_RANKING` | read and written |

`COLA_ID` must differ from `SHEET_ID` (flow 02 refuses to run otherwise). Tab names come from the config node (`HOJA_*`, `COLA_HOJA*`); change them there if you rename a tab.

**Fail-closed rule.** If `BAJAS`, `HISTORIAL` or `PENDIENTES_RANKING` cannot be read or has no data row, flow 02 stops with an error. If `HISTORIAL`, `BAJAS` or `ESTADO` is unreadable, flow 03 sends nothing. This is deliberate. Never leave them empty.

Column notes: "by name" = found via the header row, so column order is free. "by position" = the flow writes or reads a fixed column, so keep the order.

---

## Master spreadsheet (`SHEET_ID`)

### EMPRESAS_LISTAS
- **Purpose:** your own list of target companies. **No node reads this tab** (`HOJA_EMPRESAS` in the config is unused by flows 02 to 04). Prospecting is fed by `PENDIENTES_RANKING` (below); keep this tab as your source list and copy rows from it into the ranking, or leave it out.
- **Written by:** you.
- **Columns (suggested, free-form):** `empresa`, `dominio`, `web`, `rubro`, `comuna`, `correo_conocido`, `estado`. Example: `ACME Importadora, example.com, https://example.com, importadora, Santiago, , nuevo`.

### CONTACTO
- **Purpose:** people/addresses you have already contacted by any means. Used to avoid writing twice to the same company.
- **Written by:** you. Flows only read it (range `A1:L`, 12 columns max).
- **Read by name:** `correo` (required, address; its domain, except free providers such as gmail.com, is excluded from prospecting and from sending), `estado` (required header; a value containing `rebot`, e.g. `rebotado`, marks that address as bounced).
- **Other columns:** free (suggested `empresa`, `dominio`, `persona`, `cargo`, `fecha`, `notas`).

| correo | estado |
|---|---|
| jane.doe@example.com | contactado |

### BAJAS
- **Purpose:** master unsubscribe / do-not-contact list. Checked before queueing and again right before every send.
- **Written by:** you (the workflows write to `BAJAS_V2` instead).
- **Read by position:** range `A1:D`, only **column B** is used. Column B may hold an address (`jane@example.com`; it also blocks that person's company domain unless it is a free provider), a whole domain (`example.com` or `@example.com`), or several of these separated by spaces, commas or semicolons. Needs at least one data row.
- **Columns (matching `BAJAS_V2`):** A `cuando` (date), B `correo`, C `origen`, D `dominio`. Example: `2026-01-05 10:00, unsubscribed@example.com, manual, example.com`.

---

## Queue spreadsheet (`COLA_ID`)

### PENDIENTES_RANKING
- **Purpose:** the ordered list of companies flow 02 will research. This is the real prospect feed.
- **Written by:** you (rows), and flow 02 (only the `estado_v2` cell). Range read `A1:Z`.
- **Read by name.** All ten headers must exist:

| Column | Required value? | Meaning / example |
|---|---|---|
| `rank` | yes | Number, ascending = processed first. `1` |
| `empresa` | yes | Company name. `ACME Importadora` |
| `empresa_corta` | optional | Short name used in email text. `ACME` |
| `dominio` | yes, unless `web` is given | `example.com` (no `www`). If empty it is derived from `web` |
| `web` | yes, unless `dominio` is given | `https://example.com` |
| `rubro` | optional | Sector, lowercase; matched against the `RUBROS` patterns in the config (e.g. `importadora`) |
| `comuna` | optional | City/district used in templates. `Santiago` |
| `correo_conocido` | optional | Address you already know; if it is in `CONTACTO` or `HISTORIAL` the company is skipped |
| `clave` | optional | Unique key; defaults to `rk\|<domain>` |
| `estado_v2` | leave empty | The flow writes `YYYY-MM-DD · ok` / `rechazado` / `omitido` / `reintentar`. A non-empty value (except one starting with `reintentar`) means "already processed". Clear it to retry a company |

### HISTORIAL
- **Purpose:** complete exclusion history (everything ever contacted, bounced, replied, unsubscribed). Fail-closed: must have at least one data row. The workflows do not write it; you (or your own process) maintain it. Range read `A1:I` (9 columns max).
- **Read by name:** `dominio` (required; whole domain excluded from prospecting and sending, free providers ignored), `correo` (required header; address excluded), `motivo_exclusion` (required header; if it contains `baja`, `no_interes`, `rebote`, `respond`, `conversacion` or `despues` the domain also blocks any re-contact override), `respuesta` (optional; any text there counts as a strong exclusion).
- **Other columns:** free (suggested `fecha`, `empresa`, `origen`, `estado`, `notas`).
- The template ships one placeholder row (`example.invalid`); delete it once you have real data.

### COLA
- **Purpose:** the approval queue: one row per company with the three drafted emails, the control result and the sending state.
- **Written by:** flow 02 appends rows (29 columns, positions A to AC). Flows 03 and 04 update `enviado_*`, `estado_envio` and `msgid_1`. **You** only edit `aprobado` (and optionally `notas`). Do not sort, insert or delete rows while flows run: they address rows by number and flow 03 aborts if a row no longer matches.
- All columns are written by position in the order below; all are looked up by name afterwards.

| Column | Who writes | Meaning / example |
|---|---|---|
| `fecha` | flow 02 | Run date. `2026-01-12` |
| `empresa` | flow 02 | Company |
| `dominio` | flow 02 | `example.com` |
| `persona` | flow 02 | Recipient name found on the site (empty for none) |
| `cargo` | flow 02 | Their role |
| `correo` | flow 02 | Recipient address (required by flow 03) |
| `estado_correo` | flow 02 | Address status; only `publicada`, `verified` or `evento` (config `ESTADOS_ENVIABLES`) can be sent |
| `señal` | flow 02 | Hook used (note the `ñ`). e.g. `SIN_TIENDA_ONLINE · conf alta` |
| `evidencia_url` | flow 02 | Page proving the signal |
| `asunto_1`, `cuerpo_1`, `asunto_2`, `cuerpo_2`, `asunto_3`, `cuerpo_3` | flow 02 | Subject and body of emails 1 to 3, in this interleaved order (bodies include the footer) |
| `control` | flow 02 | `ok` (sendable), `rechazado: <reasons>`, `reintentar: <reason>`, `omitido: <reason>`. Only values starting with `ok` are ever sent |
| `aprobado` | **you** | `SI` / `SÍ` to approve, `NO` to block, empty = pending. In `MODO: 'aprobacion'` only `SI` rows are sent; in `'autopiloto'` empty is accepted but `NO` still blocks |
| `clave` | flow 02 | Key from the ranking |
| `estado_envio` | flows 03, 04 | Empty = not started; `enviado_1`, `enviado_2`, `terminada`; stops: `baja…`, `respondio…`, `rebote…`, `revisar…`, `descartado_generica…`; `pausa_hasta:YYYY-MM-DD` (out-of-office pause) |
| `enviado_1`, `enviado_2`, `enviado_3` | flow 03 | Send timestamp `YYYY-MM-DD HH:mm`. Step 2 goes out after `DIAS_HABILES_PASO_2` business days, step 3 after `DIAS_HABILES_PASO_3` more |
| `msgid_1` | flow 03 | Thread references of every email sent (`1:<id>/<threadId>/<Message-ID> \| 2:…`), used to detect replies. Do not edit |
| `notas` | you (optional) | Free text. `recontacto:ok` allows a company that is in the history, if it has no strong exclusion |
| `personas_detectadas`, `senales_todas`, `correos_publicados`, `guesses`, `redaccion` | flow 02 | Diagnostics. `correos_publicados` (`addr:status \| …`) is re-checked at send time: the recipient must be in it |

### BAJAS_V2
- **Purpose:** unsubscribes the workflows detect (an email asking to stop, or a reply classified as unsubscribe). Merged with `BAJAS` in every check.
- **Written by:** flows 03 and 04 (append by position). You may add rows too.
- **Columns, by position:** A `cuando` (timestamp), B `correo` (address; read by position), C `origen` (text), D `dominio`. Range `A1:D`.

### RESPUESTAS
- **Purpose:** log of every incoming reply or bounce already processed (prevents duplicates; feeds the send flow).
- **Written by:** flow 04 (append). Range `A1:J`.
- **Columns, in write order (by position):** `cuando`, `msg_id`, `thread_id`, `fecha`, `de`, `dominio`, `clase`, `fuente`, `resumen`, `accion`. Read by name: `msg_id` (Gmail message id; skips already seen) and `clase` (`fuera_oficina` replies do not stop a sequence). Other values of `clase`: `baja`, `rebote`, `interesado`, `pide_info`, `no_ahora`, `otra_persona`, `revisar`. Keep `msg_id` in column B and `clase` in column G.

### ESTADO
- **Purpose:** the persistent brake and a send lock.
- **Layout:** row 1 `clave | valor`, row 2 `FRENO | <empty>`. Flow 03 reads `A1:C20` and needs a row whose column A is `FRENO` (case-insensitive); if it is missing it refuses to send (fail-closed).
- **`ESTADO!B2` (persistent brake):** any text in B2 blocks all sending. Flow 03 writes a reason and date there when a brake trips (bounce thresholds, see `FRENO_*` in the config; you can also type anything there to stop sending manually) and emails `AVISO_A` once a day. **To resume sending: review the bounces in Gmail (`mailer-daemon`) and the `COLA` rows, then delete the content of B2** (leave `FRENO` in A2). Every brake (daily, weekly or rate-based) is written to B2, so none of them lifts by itself.
- **`H1:H2`:** internal lock against duplicate sends written by flow 03 (`candado Envío…`). Do not edit.
