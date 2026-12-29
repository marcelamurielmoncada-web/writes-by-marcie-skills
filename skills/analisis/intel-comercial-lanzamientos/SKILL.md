---
name: "intel-comercial-lanzamientos"
description: "Monitorea y analiza masterclass y lanzamientos en vivo (YouTube o Zoom) con Supabase y SQL: audiencia, chat, leads calientes, informes por clase y un informe general con ventas."
---

# Inteligencia Comercial de Lanzamientos

Sistema probado en un lanzamiento real de 3 masterclass en vivo. Captura en la nube lo que pasa en cada clase en vivo y lo convierte en informes para el cliente y listas de leads para el equipo comercial.

Úsala cuando el usuario quiera preparar, monitorear o analizar las clases en vivo de un lanzamiento de cualquier experto, en YouTube o en Zoom.

## Qué entrega

| Momento | Entregable | Para quién |
|---|---|---|
| Antes del lanzamiento | Sistema listo: experto, eventos y monitoreo activos | Equipo |
| Durante cada clase | Chequeos cada 15 min con notificación solo si algo falla | Usuario |
| Después de cada clase | **Análisis de Masterclass** (HTML + PDF) | Cliente |
| Después de cada clase | **Leads calientes** por prioridad, con minuto del video o nombre (HTML + PDF) | Equipo comercial (uso interno) |
| Al cerrar | **Análisis del lanzamiento** (las clases juntas + ventas) | Cliente |

## Reglas que no se negocian

1. **Solo datos públicos o autorizados.** YouTube: métricas públicas, chat en vivo por la API oficial, comentarios públicos. Zoom: reportes de la cuenta del experto con su autorización. Nunca leer el chat desde la página web ni usar estadísticas privadas del canal sin acceso del dueño.
2. **El usuario hace lo que requiere identidad:** iniciar sesión, aceptar términos, crear claves o apps, pegar secretos en el Vault de Supabase. Claude no escribe contraseñas, claves ni tokens en ningún campo.
3. **Seudónimo por defecto.** El chat se guarda con `author_hash` (sal por proyecto). El nombre público solo se registra si el usuario lo pide para seguimiento comercial; va en `app.yt_chat_authors` (esquema `app`, RLS activado, sin acceso por la API) y se borra al terminar el lanzamiento.
4. **No cruzar identidades de YouTube con registros de WordPress.** Un mensaje en el chat no es un registro ni una compra; un clic no es asistencia.
5. **Nunca inventar parámetros de API ni cifras.** Todo número sale de una consulta. Si un endpoint o permiso no está confirmado, verificarlo en la documentación (para Zoom, cargar `zoom-plugin:rest-api` o `zoom-plugin:setup-zoom-oauth`).
6. **Sin herramientas de pago:** Supabase (plan gratuito) con pg_cron + pg_net hace el monitoreo; no hace falta n8n Cloud ni el computador encendido.

## Arquitectura (ya construida)

Un proyecto Supabase multi-organización con RLS. Los archivos fuente viven en los documentos del proyecto de Claude (no se incluyen en este repositorio; los nombres son de referencia):

| Doc del proyecto | Qué hace |
|---|---|
| `01_schema_supabase.sql` | 34 tablas con RLS: organizaciones, proyectos, productos, ofertas, canales, eventos, registros, asistencia, métricas, transcripciones, insights, informes, memoria, presupuesto de IA, purga de datos |
| `02_seed_<experto>.sql` | **Plantilla de seed** por experto: organización, proyecto con `analysis_profile`, producto, oferta, canal |
| `03_eventos_<lanzamiento>.sql` | **Plantilla de eventos**: una fila por clase con `youtube_video_id` y hora |
| `04_monitor_youtube_supabase.sql` | Monitor cada 2 min (`youtube-metrics-tick`): `videos.list` desde 30 min antes hasta 90 min después; luego cada hora por 7 días. Guarda `youtube_videos` y `youtube_metrics`, y cambia el evento a `live` y luego a `ended` |
| `05_chat_youtube_supabase.sql` | Chat en vivo cada 30 s (`youtube-chat-tick`) con OAuth de dispositivo; `youtube_live_chat_messages` seudonimizado; nombres opcionales en `app.yt_chat_authors` |
| `HERRAMIENTAS.md` | Ayudante para ejecutar SQL en el editor, carga del chat, temas por personas, comentarios, curva SVG y PDF |
| `PLANTILLA_ANALISIS_CLASE.html` | Formato del informe por clase (cliente) |
| `PLANTILLA_LEADS.html` | Formato de la lista de leads (interno) |
| `PLANTILLA_INFORME_GENERAL.html` | Formato del informe general del lanzamiento |

Secretos en Supabase Vault (los pega el usuario): `youtube_api_key`, `youtube_oauth_client_secret`, `youtube_oauth_refresh_token` (lo guarda el sistema al autorizar).

Para un experto nuevo se reutiliza el mismo proyecto Supabase: un experto = una organización + un proyecto. No se crea otra base.

## Fase A · Preparación (de 7 días a 1 día antes)

Crea una lista de tareas y avanza en este orden:

1. **Datos del experto.** Busca en el proyecto (project_search) la oferta, el avatar, el VSL y el brief. Redacta `02_seed_<experto>.sql` copiando la plantilla: `organizations.slug`, `projects.slug`, `analysis_profile` con las dimensiones y el glosario del nicho, `known_objections`, producto, oferta y canal de YouTube (`channel_id` UC…). Marca como PENDIENTE lo que no esté confirmado.
2. **Eventos.** Abre la pestaña «En directo» del canal en el navegador integrado y toma los `video_id` de las clases programadas. Redacta `03_eventos_<lanzamiento>.sql`: `public_key` único por clase, `scheduled_start` con zona horaria y fin previsto de 2 h.
3. **Prueba local.** Ejecuta los archivos con PGlite (paquete `@electric-sql/pglite` y stubs de Supabase) antes de desplegar. Deben pasar las pruebas de esquema, monitor y chat.
4. **Despliegue.** En el navegador integrado, abre el editor SQL de Supabase y usa el ayudante `window.__runSql` (ver Herramientas). Para archivos largos: base64, SHA-256 verificado y luego ejecutar. Comprueba con una consulta que los eventos existen.
5. **Acceso al chat (usuario).** Si el permiso de Google tiene más de 6 días, hay que volver a autorizar: en modo de prueba de Google Cloud el token de renovación caduca a los 7 días. Ejecuta `select app.oauth_device_start();`, muestra al usuario el código y la URL (`app.oauth_status()`) y espera a que autorice con una cuenta añadida como usuario de prueba. Cualquier cuenta sirve para leer un chat público.
6. **Pregunta al usuario** (AskUserQuestion): ¿registrar el nombre público de quienes escriben (para el equipo comercial) o solo seudónimos? Recomienda nombres para la clase de cierre.
7. **Verificación del día anterior.** Ejecuta: crons activos, `oauth_status`, eventos `scheduled` con la hora correcta y `error_log` vacío.

## Fase B · Día del directo

Programar con `send_later` (en esta misma sesión):
- **H−10 min:** el video está `upcoming`, el chat responde y no hay errores. Si se registran nombres, confirmar que `app.yt_chat_authors` se llena con el primer mensaje.
- **H+5 min:** respaldo. Si `youtube_metrics` no tiene filas en los últimos 10 min, leer el contador público del video y registrarlo con `source='manual_public_page'`.
- **Cada 15 min durante la clase:** conectados, pico, mensajes/personas, antigüedad de `last_ok_at` y errores de la última hora. Solo `PushNotification` si se pierde el acceso al computador, si hay errores o si el chat lleva más de 3 min sin leerse. Si todo va bien, una línea breve.
- **Al terminar** (`yt_chat_state.ended = true` o `actual_end_time`): avisar y armar la lista de leads enseguida.

Recordatorio al usuario: la captura corre en la nube. Si el computador se bloquea, solo se pierde la revisión en vivo, no los datos.

Consulta rápida de estado:
```sql
select '@@'||jsonb_build_object(
 'c',(select concurrent_viewers from youtube_metrics where video_id='<VID>' order by captured_at desc limit 1),
 'peak',(select max(concurrent_viewers) from youtube_metrics where video_id='<VID>'),
 'chat',(select count(*)||'/'||count(distinct author_hash) from youtube_live_chat_messages m join events e on e.id=m.event_id where e.youtube_video_id='<VID>' and not author_is_owner),
 'chat_age_s',(select extract(epoch from now()-last_ok_at)::int from app.yt_chat_state s join events e on e.id=s.event_id where e.youtube_video_id='<VID>'),
 'err',(select count(*) from error_log where created_at>now()-interval '1 hour'))::text as r
```

## Fase C · Después de cada clase

### 1. Datos
Carga el chat al navegador (Herramientas §2) junto con el de las clases anteriores. Toma la curva (`string_agg` de `concurrent_viewers`), el inicio y el fin reales (`youtube_videos`) y las visualizaciones y me gusta más recientes. Calcula con código, nunca a mano:
- Personas distintas, mensajes, personas que preguntaron y personas que repiten la misma pregunta 5 veces o más.
- Temas por **personas distintas** (Herramientas §3, con temas adaptados al nicho), quejas técnicas por minuto, caídas de audiencia en 4 minutos y el promedio de conectados en la misma ventana horaria para todas las clases.
- Cruce por `author_hash`: quién volvió, quién estuvo en todas y qué leads de listas anteriores regresaron.
- Mensajes de la cuenta del canal: hora de la oferta, enlaces, bonos y aperturas.
- Lee los mensajes con contenido (con más de 20 caracteres o con «?») para encontrar frases literales, señales de compra y fallas de servicio.

### 2. Análisis de Masterclass (cliente)
Plantilla `PLANTILLA_ANALISIS_CLASE.html` (mismo estilo oscuro del informe VoC: logo de la marca, Syne + Inter, acento violeta). Carga antes la skill `artifact-design`. Título de la página: «Análisis de Masterclass N · <Experto>»; título visible: «Análisis de Masterclass»; insignia: mes y año (no "VoC Intelligence · Beta").

Secciones: KPIs (4) · 1 Alcance (muestra, método, privacidad; sin mencionar subtítulos, transcripciones ni API) · 2 Comparación con clases anteriores · 3 Curva de audiencia (SVG a escala, bandas de fallas, marcadores de oferta) con la tabla «Qué pasaba en el chat» · 4 Voice of Customer (frases literales sin autor ni nombres propios) · 5 Frecuencia + Intensidad · 6 Segmentos o audiencia que vuelve · 7 Objeciones (enfoque, no respuesta legal) · 8 Señales de compra · 9 Mensajes para fijar en el chat · 10 Ajustes para la próxima clase · 11 Metas · ★ 5 decisiones con responsable.

Reglas de redacción: cada afirmación lleva su número; distinguir participación de asistencia; tono para el cliente (sin culpar a personas); en temas regulados no dar respuestas legales.

### 3. Leads calientes (interno)
Plantilla `PLANTILLA_LEADS.html`, con la insignia «Uso interno · equipo comercial». Revisa mensaje por mensaje (las regex solo sugieren candidatos; descarta falsos positivos como «asesoría contable» usado como tipo de negocio). Prioridades:
1. Pidieron empezar, cita, asesoría o contacto.
2. Preguntaron precio o servicio, o se unieron a la oferta VIP.
3. Empresa activa con capacidad (facturación, capital, LLC, años).
4. Interés con perfil por definir.

Agrega una sección para **problemas de servicio** (WhatsApp sin respuesta, enlaces que no llegaron, códigos) y otra para **leads de clases anteriores que volvieron**.

Sin nombres: columna Ref. (6 caracteres del hash) y el minuto del video (`offset_seconds` desde `actual_start_time`), con instrucciones para encontrarlos en la repetición («Mostrar repetición del chat»). Con nombres: columna «Nombre en YouTube» con enlace al canal y etiquetas «Clase 1 / Clase 2».

En los mensajes citados, oculta correos y teléfonos como `[correo]` y `[teléfono]` y quita los nombres propios. Incluye también los comentarios públicos debajo de los videos (Herramientas §4).

### 4. Entrega
Publica cada informe como artifact nuevo, genera el PDF A4 (Herramientas §6) y revisa la hoja de contacto. Envíalo con `SendUserFile` junto con 3 hallazgos y lo urgente para el equipo. Si el usuario lo pide para más tarde, prográmalo con `send_later` e indica que el computador debe estar conectado.

## Fase D · Informe general del lanzamiento

Plantilla `PLANTILLA_INFORME_GENERAL.html`. Secciones: KPIs de la semana · alcance · la semana en cifras (tabla por clase y curvas superpuestas) · evolución de la conversación (qué preguntaba la gente en cada clase) · quién es la audiencia · audiencia fiel (personas en 2 clases o más, en todas, leads por clase) · lo que funcionó · lo que costó ventas · recomendaciones para el próximo lanzamiento · 5 decisiones.

**Ventas:** pide al usuario las ventas por oferta, los precios y la fecha de corte, y guárdalas en un doc del proyecto (`<LANZAMIENTO>_VENTAS.md`). Relaciones aproximadas: ventas / personas del chat, ventas / núcleo fiel, ventas / pico de la clase de cierre. Si comparten la lista de compradores, marca cuántos estaban en las listas de leads.

## Opción Zoom (webinars o reuniones)

Zoom da datos más ricos que YouTube después del evento: quién asistió, con su correo de registro y los minutos que estuvo conectado. El chat y la transcripción salen de la grabación en la nube.

**Antes de construir:** carga `zoom-plugin:setup-zoom-oauth` y `zoom-plugin:rest-api` y confirma los endpoints, los permisos (scopes) y el plan requerido. No escribas el SQL con parámetros sin confirmar.

**Lo que hace el usuario o el experto:**
- El administrador de la cuenta Zoom del experto crea una app **Server-to-Server OAuth** en el Marketplace con los permisos de reportes, webinars o reuniones y grabaciones.
- Copia el Account ID, el Client ID y el Client Secret en el Vault de Supabase (`zoom_account_id`, `zoom_client_id`, `zoom_client_secret`).
- Activa la grabación en la nube con el chat guardado y, si está disponible, la transcripción de audio.
- Pasa los IDs de webinar o reunión de cada clase.

**Datos que se buscan** (confirmar en la documentación):
- Token: POST al endpoint de OAuth de Zoom con `grant_type=account_credentials` y autenticación básica; dura 1 hora.
- Registrados (nombre, correo, respuestas del formulario).
- Reporte de participantes: nombre, correo, hora de entrada y salida, duración. Da la **asistencia real** y la curva de permanencia por persona.
- Preguntas y respuestas, y encuestas (webinars).
- Archivos de la grabación: chat (TXT) y transcripción (VTT).
- En vivo (opcional y avanzado): webhooks de participantes que entran y salen, mediante una Edge Function de Supabase con verificación de firma (`zoom-plugin:webhooks`).

**Modelo en Supabase:** crear `06_zoom_supabase.sql` siguiendo el patrón de los archivos 04 y 05:
- `events` con `zoom_id` y tipo (webinar o reunión).
- `app.zoom_requests` y una función `zoom_collect` con pg_net. Como corre después del evento, basta un cron cada 10 min durante 24 h tras el fin.
- `zoom_participants` (event_id, hash, entrada, salida, duración). El correo y el nombre van en `contact_pii`.
- `zoom_qa`, `zoom_poll_answers` y `zoom_chat_messages` (parseados del TXT de la grabación).
- La asistencia se registra con `attendance.method = 'platform_import'` y `evidence_level` alto.
- Pruébalo con PGlite antes de desplegar.

**Análisis extra con Zoom:**
- Minutos promedio conectado.
- Quién **seguía conectado cuando se presentó la oferta**: es el segmento más caliente.
- Leads con correo para seguimiento directo, porque se registraron con ese correo para el evento.
- Cruce registrados → asistieron → compraron.

El correo es un dato personal: va en `contact_pii`, solo para el equipo del experto, y se purga al cerrar.

## Lecciones de un lanzamiento real

Úsalas como punto de comparación, no como regla fija.

- El audio falló en todas las clases, sobre todo después de los videos de testimonios: revisar audio y volumen después de cada video.
- Ninguna clase tuvo moderador.
- Hubo leads calientes que reclamaron en vivo que no les respondían por WhatsApp.
- Funcionó abrir respondiendo preguntas y poner en el título la objeción principal.
- La sesión VIP vendió más que la oferta abierta.
- Registrar nombres desde la Clase 1, si el cliente lo autoriza.