# Análisis de Crítica: Patrón "AI as Poke-Holes"

**Story Analizada:** [Story 10: Sincronización de creación y actualización de tareas a Google Calendar](file:///home/gabriel/project/master-lider/ai4devs-s04-planificacion-ia-202607-seniors/entregables/sesion-04/output.md#L122-L131)

---

## 🎯 Hallazgos y Edge Cases Identificados

### 1. Ausencia de especificación entre eventos de día completo vs. bloques de hora (Time Slots)
- **Brecha / Supuesto:** Una tarea en FlowSync cuenta con una "fecha límite" opcional, pero el PRD no aclara si la fecha incluye hora concreta. La historia asume que se genera un evento en Google Calendar, pero omite definir si se creará como un evento de día completo (`all-day event`) o si asignará un bloque horario por defecto (ej. 30 minutos a las 09:00 AM).
- **Riesgo:** Generar eventos con horas arbitrarias puede saturar la agenda del usuario o crear eventos a horas inconvenientes.

### 2. Desalineación de Zonas Horarias (Timezone Offset)
- **Brecha / Supuesto:** No se contempla la discrepancia entre la zona horaria local del dispositivo del usuario y la zona horaria configurada en su Google Calendar.
- **Riesgo:** Si una tarea vence a las 23:00 en hora local (ej. GMT-5) y la API de Google interpreta la solicitud en UTC, el evento se agendará en el calendario el día siguiente, rompiendo el *job-to-be-done* del usuario.

### 3. Expiración de Tokens OAuth y Revocación de Permisos
- **Brecha / Supuesto:** La historia asume que "estar conectado" garantiza que la llamada a la API de Google responderá exitosamente. Se omite el escenario donde el `access_token` de OAuth 2.0 ha caducado o el usuario revocó el acceso a la app desde la configuración de su cuenta de Google.
- **Riesgo:** Requerimiento implícito de manejo de `refresh_token` o detección de error `401 Unauthorized` para solicitar re-autenticación sin romper el flujo de guardado de la tarea.

### 4. Idempotencia y Almacenamiento del ID de Evento Externo
- **Brecha / Supuesto:** No se especifica cómo se vincula una tarea de FlowSync con su evento correspondiente en Google Calendar ni qué ocurre ante fallos de red intermitentes durante la edición.
- **Riesgo:** Sin almacenar de forma persistente un `google_event_id` en la tarea y controlar la idempotencia, reintentar una actualización tras un timeout de red podría duplicar eventos en el calendario del usuario.

### 5. Permisos sobre el Calendario Destino (Primary Calendar vs. Calendario Dedicado)
- **Brecha / Supuesto:** Se asume de manera implícita que FlowSync siempre escribirá en el calendario primario (`primary`) del usuario y que cuenta con permisos de escritura ilimitados.
- **Riesgo:** En entornos corporativos o cuentas de Google Workspace con políticas restringidas, el calendario primario puede bloquear integraciones de escritura de terceros, lo que provocaría fallos de sincronización no contemplados en la interfaz de usuario.
