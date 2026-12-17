# MIGRACIÓN WHATSAPP — Auditoría del sistema de atención automatizada

**Negocio:** Propósito by Patrono (Álamos y Cerritos), Miga by Patrono — Pereira · Loto Asian Cuisine — San Andrés
**Fecha de la auditoría:** 17-dic-2026
**Alcance:** bot de WhatsApp que atiende clientes y registra reservas.
**Modo:** auditoría de **solo lectura**. No se modificó, pausó ni reconfiguró ningún servicio, escenario, hoja ni bot.

> **Seguridad.** Este documento no contiene credenciales, tokens, API keys, cookies, sesiones, URLs de webhooks ni datos personales de clientes (nombres, teléfonos ni contenido de reservas). Donde hace falta un secreto, solo se indica **dónde vive**, nunca su valor.

---

## 0. Resumen ejecutivo

| Tema | Hallazgo |
|---|---|
| Plataforma del bot | **Forja** (forjabots.com, de Horizontes IA). Bot "**Propósito by Patrono**", vinculado al panel `app.forjabots.com` desde el **20-ago-2026**. |
| Conexión a WhatsApp | **No usa WhatsApp Web.** Usa la **API oficial de WhatsApp Business (Cloud API de Meta)** a través del proveedor **YCloud** (BSP). No hay QR, ni sesión de navegador, ni cookies de WhatsApp Web. |
| Modelo de IA | Claude (Anthropic). Forja trae por defecto **Claude Sonnet 5**, y **Opus 5** como opción (novedades de Forja, 24-ago-2026). **El modelo exacto que tiene configurado este bot no se pudo verificar** (ver §3). |
| Reservas | El bot envía cada reserva a un **webhook de Make** → escenario `6016051` → añade una fila en Google Sheets: una hoja para **Propósito** y otra para **Loto**. Activo, sin errores en las últimas ejecuciones (la más reciente, el 16-dic-2026). |
| Intervención humana | **Forja Inbox** (app de iPhone y panel web): permite tomar un chat (el bot se calla), devolverlo, pausar el bot y dejar notas. Cada noche llega un reporte. |
| Código fuente del bot | **No está en GitHub.** El único repositorio de la cuenta (`finanzas-restaurante`) no contiene código de WhatsApp. El proyecto Forja se crea en local (`npx forjabot init`), así que lo más probable es que viva en el computador de gerencia. **Hay que ubicarlo y respaldarlo** (riesgo principal; ver §13). |
| Base de conocimientos | Dos archivos en Google Drive: *WhatsApp – Información de sedes* y *WhatsApp – Menús con precios (oct 2026)*. Tienen muchos campos **PENDIENTE**. |
| Costos | YCloud: prepago (saldo de 10 USD el 17-nov-2026) más la tarifa de Meta por mensaje. Make: plan sin cobros visibles (~36 créditos al mes). Forja: sin recibos en el correo. **Sube la tarifa de Colombia el 1-ene-2027** (ver §12). |

---

## 1. Arquitectura

```
 Cliente (WhatsApp)
        │
        ▼
 Meta · WhatsApp Business Platform (Cloud API)
        │   número del negocio registrado en una WABA
        ▼
 YCloud (BSP)  ── webhook de mensajes entrantes ──►  Bot Forja "Propósito by Patrono"
        ▲                                             │  · motor Forja (Node.js, CLI `forjabot`)
        │◄──── envío de respuestas (API YCloud) ──────┤  · cerebro: Claude (Anthropic)
                                                      │  · conocimiento: sedes + menús
                                                      │  · memoria de conversación (Forja)
                                                      │
                                                      ├──► Panel Forja / Forja Inbox
                                                      │     (métricas, leads, toma humana, reporte nocturno)
                                                      │
                                                      └──► Webhook de Make (JSON de la reserva)
                                                              │
                                                              ▼
                                                      Make · escenario 6016051
                                                      "Bot Forja → Reservas en Google Sheets (Propósito + Loto)"
                                                              │  Router por campo `restaurante`
                                                     ┌────────┴─────────┐
                                                     ▼                  ▼
                                    Sheet "Reservas - Propósito    Sheet "Reservas - Loto
                                     by Patrono (Bot)"              San Andrés (Bot)"
```

### Componentes y quién los aloja

| # | Componente | Proveedor | Estado observado |
|---|---|---|---|
| 1 | Número de WhatsApp Business (WABA) | Meta | Activo (se reciben reservas hasta el 16-dic-2026) |
| 2 | Pasarela de mensajes | YCloud | Activa. Cuenta "Propósito Patrono". Saldo prepago. |
| 3 | Motor del bot | Forja (`forjabot`) | Activo. Bot vinculado al panel desde el 20-ago-2026. |
| 4 | LLM | Anthropic (Claude) | Activo (deducido: el bot responde). |
| 5 | Registro de reservas | Make (zona `us2`), org. 7651881, equipo 2290815 | Escenario activo, sin ejecuciones incompletas |
| 6 | Almacenamiento de reservas | Google Sheets (Workspace) | 2 hojas |
| 7 | Conocimiento del restaurante | Google Drive (Docs/Sheets) | 2 archivos, última edición el 13-oct-2026 |
| 8 | Supervisión humana | Forja Inbox (iOS) + `app.forjabots.com` | Disponible |

### Fuera de alcance, pero en la misma cuenta
- **Make · escenario `5064297` "Bot Inventario Telegram (Propósito)"**: bot de **Telegram** para el inventario (`/stock` y fotos de facturas). No es WhatsApp. Se menciona para que no se confunda durante la migración.
- **Repositorio `finanzas-restaurante`**: app FastAPI de finanzas (facturas con OCR de Claude, ventas, nómina e inventario). **No tiene integración con WhatsApp.**

---

## 2. Método de conexión a WhatsApp

**No se usa WhatsApp Web** (ni Baileys, whatsapp-web.js, Venom ni un navegador automatizado). La evidencia es esta:

- Las reservas registradas llegan con el campo `canal = ycloud`.
- La cuenta de YCloud manda avisos de **tarifas de Meta por mensaje** ligados a la **WABA** (WhatsApp Business Account): eso solo aplica a la API oficial.
- Forja publicó un "fix del 403 para YCloud" (24-ago-2026), es decir, Forja se integra con YCloud como canal.
- No hay rastro de QR, sesión ni carpeta de autenticación de WhatsApp Web en los archivos revisados (el QR que aparece en Drive, `qr_whatsapp_diagnostico`, es material de la tertulia).

**Qué significa para la migración:**
- No hay "sesión" de WhatsApp que mover ni que se caiga al cerrar un navegador.
- El activo crítico es el **número registrado en la WABA** y su relación con YCloud. Cambiar de proveedor (por ejemplo, a otro BSP o a la Cloud API directa de Meta) implica **migrar el número de WABA** (proceso de Meta), no escanear un QR.
- Las conversaciones que inicia el negocio fuera de la ventana de 24 h requieren **plantillas aprobadas por Meta** (categorías marketing, utility y authentication).

**Credenciales implicadas (no incluidas):** la API key de YCloud y el secreto o verificación del webhook de YCloud viven en la configuración del bot Forja (variables de entorno o `.env` del proyecto) y en el panel de YCloud.

---

## 3. Modelo de inteligencia artificial

| Dato | Valor | Confianza |
|---|---|---|
| Proveedor | Anthropic (Claude) | Alta. Forja está construido sobre Claude. |
| Modelo por defecto de Forja | **Claude Sonnet 5**; Opus 5 disponible en el selector | Alta (comunicado oficial de Forja, 24-ago-2026) |
| Modelo configurado en este bot | **No verificado** | Revisar en la configuración del proyecto o en el panel de Forja |
| De dónde salen los créditos de API | **No verificado** | Ver la nota |

**Nota sobre los créditos:** la revisión de suscripciones (oct-2026) registra una **organización de Anthropic API aparte**, con prepagos de ~20 USD (4-sep y 1-oct). El 23-sep llegó un aviso de "acceso a la API desactivado". También hay créditos de **OpenAI API** sin recargas desde el 10-sep. Hay que confirmar **cuál key usa el bot** antes de migrar, porque si se vence ese saldo el bot deja de responder.

**Otro uso de Claude, no relacionado con WhatsApp:** la app `finanzas-restaurante` usa `claude-sonnet-4-6` (OCR de facturas) y `claude-opus-4-5` (OCR de ventas) con su propia key, guardada en la tabla `configuracion`.

---

## 4. Prompts e instrucciones de comportamiento

**El texto exacto del *system prompt* no está en Drive, Gmail, Make ni GitHub.** En Forja, el prompt y la personalidad se generan dentro del proyecto local del bot (lo arma el agente al correr `npx forjabot init`) y se pueden ajustar desde el panel ("Modo Agencia": tono, idioma y moneda sin tocar código).

**Reglas que sí se pueden deducir del material encontrado:**
- Atender las sedes **Propósito Álamos, Miga y Propósito Cerritos** (Pereira) y **Loto** (San Andrés). Las reservas se enrutan por el campo `restaurante` (`loto` frente a cualquier otro valor, que cae en Propósito).
- Usar **solo datos reales**: lo marcado "según web, confirmar" o "PENDIENTE" no se debe afirmar como seguro.
- Al tomar una reserva, recoger: **nombre, fecha, hora, número de personas y notas u ocasión** (cumpleaños, aniversario, decoración, grupo grande, etc.). El número de WhatsApp lo toma del propio chat.
- Las reservas quedan en estado **"Pendiente de confirmar"**: el bot **no confirma por su cuenta**; confirma una persona.
- Botones de hasta 3 opciones para elecciones cerradas (función de Forja).
- Envío de fotos y audios reales, como la foto del menú (superpoder "Galería" de Forja+, si está activo).

**Acción de migración:** exportar el prompt y la configuración del proyecto Forja (ver §14, paso 1). Sin ese archivo, el comportamiento no se puede reproducir con exactitud.

---

## 5. Base de conocimientos del restaurante

| Archivo (Google Drive) | Tipo | Contenido | Última edición |
|---|---|---|---|
| **WhatsApp – Información de sedes (actualizado 13-oct-2026)** | Google Doc | Por sede: dirección, contacto, horario, reservas, domicilios, FAQ y escalamiento | 13-oct-2026 |
| WhatsApp – Información de sedes | Google Doc | Versión anterior del mismo documento | 13-oct-2026 |
| **WhatsApp – Menús con precios (oct 2026)** | Google Sheet | 3 pestañas: Propósito Álamos (~335 productos), Miga (~168), Propósito Cerritos (8, incompleta). Columnas: Producto, Categoría, Precio, Nota | 13-oct-2026 |

**Datos confirmados (13-oct-2026):**
- **Propósito Álamos**: abre a las 12:00 m. Cierra lunes a jueves 9:00 p. m., viernes y sábado 10:00 p. m. y domingo 6:00 p. m. En puentes festivos, el domingo cierra a las 9:00 p. m. y el lunes festivo a las 6:00 p. m. Cocina nikkei (según la web).
- **Miga**: abre a las 8:00 a. m., en la misma casa que Propósito Álamos. Hora de cierre sin confirmar.
- **Propósito Cerritos**: en el C. C. Cerritos Mall, km 7 vía Cartago. Menú del día de $30.000. Propina sugerida del 10 %.
- **Domicilios** (todas las sedes): según la disponibilidad de domiciliario; no hay domiciliario fijo.

**Vacíos ("PENDIENTE") que el bot no puede responder bien:** links de Google Maps, política de reservas, zonas, costos y medios de pago de domicilios, mascotas, parqueadero, contacto de escalamiento por sede, horario de Cerritos, carta completa de Cerritos. **No hay ficha de Loto** en estos documentos, aunque el bot registra reservas de Loto.

**Calidad de datos:** hay un posible error de precio en "POKE ATUN" (dos precios según la categoría), un aumento de precios pendiente de aplicar (`cambios_loggro.csv`), y nombres de producto con errores de digitación que vienen del POS (Loggro y DataTienda).

**Cómo se carga en el bot:** no verificado si Forja lee estos archivos en vivo desde Drive o si se copiaron dentro del proyecto. Si se copiaron, **cada cambio en Drive exige actualizar el bot**.

---

## 6. Memoria e historial de conversaciones

- El historial de chats y los "Interesados" (leads) los guarda **Forja** y se consultan en `app.forjabots.com` y en Forja Inbox. Dónde se almacenan físicamente (base de datos del proyecto o de Forja) **no está verificado**.
- **YCloud** también guarda un registro de los mensajes enviados y recibidos (consola de YCloud).
- **No hay** copia del historial en Google Drive ni en Make: a Make solo llega la reserva ya estructurada.
- **Riesgo:** si se cambia de plataforma sin exportar, se pierde el historial. Exportarlo antes de migrar (ver §14).

---

## 7. Gestión de reservas

**Flujo:**
1. El cliente pide una reserva por WhatsApp.
2. El bot recoge los datos y hace un POST JSON al **webhook de Make** (hook ID `2720272`; la URL es secreta y no se incluye).
3. El escenario **`6016051`** (activo, procesamiento inmediato) pasa los datos por un **Router**:
   - Ruta "Propósito (default)": `restaurante ≠ "loto"` → hoja **Reservas – Propósito by Patrono (Bot)**.
   - Ruta "Loto": `restaurante = "loto"` → hoja **Reservas – Loto San Andrés (Bot)**.
4. Módulo `google-sheets:addRow` (`INSERT_ROWS`, `RAW`), con la conexión de Google "Propósito's Google connection" (estado: OK).

**Contrato del JSON (campos que espera Make):**

| Campo | Columna en la hoja |
|---|---|
| `registrado` | Registrado (fecha y hora de creación) |
| `nombre` | Nombre |
| `whatsapp` | WhatsApp |
| `fecha` | Fecha reserva (texto libre, p. ej. "sábado 23 de agosto") |
| `hora` | Hora |
| `personas` | Personas |
| `notas` | Notas / Ocasión |
| `canal` | Canal (hoy `ycloud`) |
| `estado` | Estado (p. ej. "Pendiente de confirmar") |
| `restaurante` | No se guarda; solo sirve para enrutar (`loto` / otro) |

**Operación observada:** unas 18 ejecuciones exitosas entre el 18-nov y el 16-dic-2026, cada una de unas 2 operaciones (~0,5–1,3 s). Sin errores recientes.

**Incidentes históricos:**
- 21-ago-2026: error `valueInputOption is required` → el escenario se detuvo. Ya está corregido (`valueInputOption: RAW`).
- Hubo una reserva prometida en el chat que **no quedó guardada** por un bug (también corregido); se agregó a mano. **Lección:** verificar la confirmación de escritura antes de que el bot le diga al cliente que la reserva quedó registrada.

**Limitaciones:**
- La fecha se guarda como texto libre (no es una fecha ISO), así que no se puede ordenar ni validar.
- No hay control de cupo ni de disponibilidad: el bot registra la solicitud y una persona confirma.
- No hay deduplicación.
- No hay aviso automático al personal cuando entra una reserva, salvo la notificación de Forja o revisar la hoja.

---

## 8. Reglas de atención al cliente (vigentes o deducidas)

1. Responder solo con información confirmada. Si un dato está pendiente, decirlo y ofrecer contacto humano.
2. Domicilios: aclarar siempre que dependen de la disponibilidad de domiciliario.
3. Toda reserva queda **pendiente de confirmación** por el equipo.
4. Grupos grandes y celebraciones (decoración, torta, menú especial): registrar en Notas y **escalar a una persona**.
5. Precios: usar la hoja de menús de oct-2026, avisando que pueden cambiar.
6. Botones (máximo 3) para opciones cerradas: sede, horario, sí o no.
7. Ventanas de WhatsApp: fuera de las 24 h desde el último mensaje del cliente solo se puede escribir con plantilla aprobada.

> Estas reglas salen de la documentación y de los datos. **El texto exacto del prompt debe exportarse del proyecto Forja** para confirmarlas.

---

## 9. Mecanismos de intervención humana

| Mecanismo | Dónde | Qué hace |
|---|---|---|
| **Tomar el chat** | Forja Inbox (iPhone) y `app.forjabots.com/inbox` | El bot deja de responder en esa conversación hasta que se le devuelve |
| **Pausar el bot** | Forja Inbox y panel ("Modo Agencia": de 1 a 30 días) | Silencia el bot por completo |
| **Notas internas** | Forja Inbox | Notas sobre el cliente o el chat |
| **Interesados (leads)** | Forja Inbox y panel | Lista de prospectos que detectó el bot |
| **Reporte nocturno** | Forja (push o correo) | Resumen diario de la actividad del bot |
| **Confirmación de reservas** | Hojas de Google (columna Estado) | Una persona cambia el estado tras confirmar |
| **Responder desde YCloud** | Consola o inbox de YCloud | Alternativa de emergencia si Forja cae |

**Vacío:** el documento de sedes tiene "Personal / escalamiento: PENDIENTE" en todas las sedes. **No hay definido a quién escala el bot ni por qué medio.**

---

## 10. Base de datos y almacenamiento

| Dato | Dónde vive | Respaldo actual |
|---|---|---|
| Reservas | 2 Google Sheets (Workspace) | Historial de versiones de Google. **No hay copia exportada.** |
| Conocimiento (sedes, menús) | Google Drive | Historial de versiones de Google |
| Conversaciones y leads | Forja (y registros de YCloud) | **Desconocido** |
| Configuración, prompt y código del bot | Proyecto local Forja (más `.forja-backups/` tras cada `forjabot update`) | **Desconocido. No está en GitHub.** |
| Definición del flujo de reservas | Make, escenario 6016051 | Solo en Make (exportable como blueprint) |
| Número y plantillas de WhatsApp | Meta WABA, administrada en YCloud | En Meta y YCloud |

---

## 11. Dependencias y servicios externos

| Servicio | Rol | Criticidad | Si falla… |
|---|---|---|---|
| Meta WhatsApp Business Platform | Canal | Crítica | No hay WhatsApp |
| **YCloud** | BSP y facturación por mensaje | Crítica | **"When the balance runs out, all environments will be stopped"** → el bot deja de enviar mensajes |
| **Forja** (forjabots.com) | Motor del bot, panel, Inbox | Crítica | El bot no responde; no hay toma humana desde Inbox |
| Anthropic API | LLM | Crítica | El bot no genera respuestas |
| Hosting del proceso del bot | Ejecuta el motor Forja | Crítica | **No verificado**: confirmar dónde corre el proceso (equipo local, Railway, otro) |
| Make | Webhook → Sheets | Alta | Las reservas no se guardan, aunque el bot puede seguir prometiéndolas |
| Google Workspace (Sheets/Drive) | Almacenamiento y conocimiento | Alta | No se registran reservas |
| Apple App Store (Forja Inbox) | App de supervisión | Media | Queda el panel web |

**Referencias del motor Forja** (de sus correos oficiales): CLI `forjabot` (`init`, `login`, `pair`, `update`), comando `/revisar-bot` para Claude Code, versión mínima para Inbox: 1.1.0.

---

## 12. Costos actuales conocidos

| Concepto | Costo | Fuente / nota |
|---|---|---|
| **YCloud – mensajes WhatsApp (Colombia)** | Hoy: service/utility/auth **0,0008 USD** por mensaje; marketing **0,0125 USD**. **Desde el 1-ene-2027:** service/utility/auth **0,0020 USD (+150 %)**; marketing sin cambio | Correo de YCloud, 10-dic-2026 |
| YCloud – saldo | Prepago. Alerta de **saldo bajo: 10,00 USD** el 17-nov-2026 | Correo de YCloud. **Revisar el saldo ya.** |
| Make | Sin cobros visibles (plan gratis o sin recibos). El escenario de reservas usa unos 36 créditos al mes | Revisión de suscripciones, oct-2026, y estadísticas de Make |
| Forja / Forja+ | **Sin recibos en el correo.** No se sabe si hay membresía Forja+ (Galería y Modo Agencia son de Forja+) | Confirmar en `app.forjabots.com` o en el extracto de la tarjeta |
| Anthropic API (bot) | ~20 USD por recarga (≈ 64.000 COP al mes) | Revisión de suscripciones, oct-2026. Confirmar que es la key del bot |
| OpenAI API | 15 USD en recargas sueltas (ago-sep) | Probablemente no lo usa el bot |
| Google Workspace | 52.560 COP al mes (lo comparte toda la empresa) | Necesario para Sheets y Drive |
| Railway | Prueba vencida el 10-jul-2026; sin cobros | Usado para `finanzas-restaurante`, no consta para el bot |

**Costo directo estimado del bot:** con bajo volumen está **por debajo de 30 USD al mes** (LLM más mensajes). **Sin verificar** hasta tener el uso real de YCloud y Anthropic.

---

## 13. Riesgos detectados (prioridad)

1. 🔴 **No se ubicó el código ni la configuración del bot.** No está en GitHub ni en Drive. Si se daña el equipo donde vive, se pierde el prompt y la personalización.
2. 🔴 **Saldo de YCloud.** Si llega a 0, YCloud detiene todo. Activar la recarga automática o una alerta con margen.
3. 🟠 **El costo por mensaje sube un 150 % en Colombia** el 1-ene-2027.
4. 🟠 **Saldo o estado de la API de Anthropic** sin confirmar (hubo un aviso de "acceso desactivado" en sep-2026).
5. 🟠 **Base de conocimiento incompleta** (escalamiento, Maps, pagos, Loto, Cerritos).
6. 🟡 **Reservas en texto libre** y sin una confirmación de escritura visible para el bot.
7. 🟡 **Railway reportó un incidente de seguridad** (21-oct-2026, variables de entorno). Si algún componente o secreto del bot estuvo allí, rotarlo.

---

## 14. Procedimiento de respaldo y migración

> Ningún paso de esta sección se ejecutó. Todos son de lectura o de exportación hasta el **paso 6**, que es cuando se cambia el tráfico. **No se interrumpe el servicio actual mientras no se cambie el webhook de YCloud ni el número.**

### Fase A — Respaldo (sin impacto)
1. **Proyecto Forja (lo más importante).** En el computador donde se creó el bot, ubicar la carpeta del proyecto (buscar `forja`, `.forja-backups` o la que usó `forjabot init`). Copiarla completa a un lugar seguro y **subirla a un repositorio privado de GitHub sin el `.env`** (agregar `.env` al `.gitignore`). Documentar aparte, en un gestor de contraseñas, qué variables existen (nombres, no valores).
2. **Prompt y configuración.** Exportar el system prompt, el tono, el idioma, la moneda y los superpoderes activos, desde el proyecto o desde el panel de Forja.
3. **Historial y leads.** Exportar desde `app.forjabots.com` (si lo permite) y desde la consola de YCloud (registros de mensajes).
4. **Make.** Exportar el *blueprint* del escenario 6016051 (menú del escenario → Export Blueprint) y guardarlo junto al proyecto.
5. **Google Sheets.** Descargar las dos hojas de reservas y la hoja de menús en `.xlsx` o `.csv`, y el documento de sedes en `.docx` o PDF. Guardarlos en una carpeta "Respaldo WhatsApp" con fecha.
6. **YCloud y Meta.** Anotar (sin claves) el ID de la WABA, el ID del número, el nombre visible, las plantillas aprobadas y la URL de webhook configurada (en el gestor de contraseñas, no en documentos).

### Fase B — Preparar el destino (sin impacto)
7. Elegir el destino: (a) Forja en otro servidor o cuenta, (b) bot propio con la Cloud API de Meta directa, o (c) otro BSP.
8. Montar el bot nuevo con el **mismo contrato de reservas** (§7): los mismos campos JSON hacia el **mismo webhook de Make**, para no tocar las hojas.
9. Cargar la base de conocimiento (§5) y el prompt exportado (paso 2).
10. Probar en un **número de pruebas** (no en el de producción) los casos típicos: horario, menú, domicilio, reserva normal, reserva de grupo grande, reserva de Loto (verificar que caiga en la hoja de Loto), toma humana y pausa.

### Fase C — Cambio (ventana corta, en horario de baja demanda)
11. Si se cambia de BSP: iniciar la **migración del número** según el proceso de Meta. Puede haber unos minutos sin servicio; avisar al equipo y tener a alguien atendiendo desde el celular o la consola.
12. Si se mantiene YCloud: cambiar **solo** la URL del webhook de YCloud hacia el bot nuevo. Para volver atrás, basta con restaurar la URL anterior.
13. Verificar con un mensaje real: que haya respuesta, que la reserva llegue a la hoja correcta y que la toma humana funcione.

### Fase D — Después
14. Mantener el bot anterior **apagado pero intacto** durante 2 semanas como plan B.
15. Rotar las credenciales que se movieron (API keys de YCloud, Anthropic y Make), ya fuera de este documento.
16. Programar un respaldo mensual: exportar las hojas, hacer commit del proyecto del bot y exportar el blueprint de Make.

---

## 15. Ubicación del proyecto y repositorios

| Elemento | Ubicación |
|---|---|
| Panel del bot | `https://app.forjabots.com/dashboard` (inicio de sesión con la cuenta Google de gerencia) |
| Inbox | `https://app.forjabots.com/inbox` · app iOS "Forja Inbox" |
| Código del bot | **Sin ubicar.** Probablemente en el equipo local de gerencia (los proyectos locales están en `C:\proyectos\`, según `.claude/launch.json` de este repo) |
| Repositorio GitHub | Solo existe `gerenciaproposito-png/finanzas-restaurante` (no contiene el bot) |
| Make | `us2.make.com` · org. 7651881 · equipo 2290815 · escenario 6016051 |
| Hojas de reservas | Google Drive de gerencia (buscar por nombre, §7) |
| Conocimiento | Google Drive de gerencia (§5) |
| Pasarela | Consola de YCloud, cuenta "Propósito Patrono" |

---

## 16. Pendientes de verificar (no se pudieron confirmar en esta auditoría)

- [ ] Ubicación física del proyecto Forja y dónde corre el proceso (24/7).
- [ ] Modelo de Claude configurado y qué API key o cuenta lo paga.
- [ ] Texto completo del system prompt.
- [ ] Si Forja lee Drive en vivo o usa una copia local del conocimiento.
- [ ] Dónde se almacena el historial de conversaciones y si se puede exportar.
- [ ] Plan de Forja (gratis o Forja+) y su costo.
- [ ] Saldo actual de YCloud y consumo mensual real.
- [ ] Contacto de escalamiento humano por sede.

---
*Fuentes revisadas (solo lectura): repositorio `finanzas-restaurante`; Make (escenarios, módulos e historial de ejecuciones); Google Drive (documentos de sedes, menús y suscripciones; metadatos de las hojas de reservas); Gmail (correos de sistema de Forja, YCloud, Make y Railway). No se copiaron datos de clientes.*
