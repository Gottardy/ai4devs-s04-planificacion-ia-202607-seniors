## Épica: Autenticación y gestión de cuenta

### Story 1: Registro de usuario y pantalla de bienvenida
**Como** profesional del conocimiento,
**quiero** crear una cuenta en FlowSync con mi email y contraseña,
**para** tener mi propio espacio privado y seguro donde gestionar mis tareas.

Criterios de aceptación:
- **Dado** que un visitante no registrado está en la página de registro, **cuando** ingresa un email no registrado previamente y una contraseña de al menos 8 caracteres y envía el formulario, **entonces** el sistema crea la cuenta y redirige al usuario a la pantalla de bienvenida de onboarding.
- **Dado** que un visitante ingresa una contraseña de menos de 8 caracteres, **cuando** intenta registrarse, **entonces** el sistema bloquea el registro y muestra un mensaje de error claro indicando la restricción de longitud.
- **Dado** que un visitante intenta registrarse con un email que ya existe en el sistema, **cuando** envía el formulario, **entonces** el sistema indica que el email ya está registrado y ofrece un enlace para ir al inicio de sesión.
- **Dado** que un usuario completa su registro exitosamente, **cuando** llega a la pantalla de bienvenida, **entonces** ve una explicación de una frase sobre lo que hace FlowSync y una llamada a la acción para crear su primera tarea.

---

### Story 2: Inicio y cierre de sesión
**Como** profesional del conocimiento registrado,
**quiero** iniciar y cerrar sesión en mi cuenta de FlowSync,
**para** acceder a mis tareas cuando lo necesite y proteger mis datos al terminar.

Criterios de aceptación:
- **Dado** que un usuario registrado no autenticado ingresa sus credenciales válidas (email y contraseña), **cuando** hace clic en iniciar sesión, **entonces** el sistema valida las credenciales y le otorga acceso a su listado de tareas.
- **Dado** que un usuario ingresa credenciales inválidas (email inexistente o contraseña incorrecta), **cuando** intenta iniciar sesión, **entonces** el sistema muestra un mensaje de error comprensible y no permite el acceso.
- **Dado** que un usuario ha iniciado sesión correctamente, **cuando** navega por la aplicación o recarga la página, **entonces** la sesión se mantiene activa mediante su token de acceso sin solicitar credenciales nuevamente.
- **Dado** que un usuario autenticado selecciona la opción de cerrar sesión, **cuando** confirma la acción, **entonces** el sistema invalida su sesión actual y lo redirige a la pantalla de inicio de sesión.

---

## Épica: Gestión de tareas (CRUD)

### Story 3: Creación de tareas
**Como** profesional del conocimiento,
**quiero** crear una tarea especificando un título y opcionalmente una descripción y fecha límite,
**para** registrar mis pendientes rápidamente antes de que se me olviden.

Criterios de aceptación:
- **Dado** que un usuario autenticado abre el formulario de nueva tarea, **cuando** ingresa un título válido y envía el formulario, **entonces** la tarea se guarda en el sistema con el estado `pending`.
- **Dado** que un usuario crea una tarea indicando título, descripción y fecha límite, **cuando** guarda la tarea, **entonces** todos estos campos quedan registrados correctamente asociados a su cuenta.
- **Dado** que un usuario intenta crear una tarea dejando el campo título vacío, **cuando** intenta guardar, **entonces** el sistema muestra un mensaje de validación obligatoria y no crea la tarea.
- **Dado** que un usuario crea una tarea sin fecha límite ni descripción, **cuando** se guarda la tarea, **entonces** la tarea se registra en estado `pending` con descripción nula y sin fecha asociada.

---

### Story 4: Visualización y edición de tareas
**Como** profesional del conocimiento,
**quiero** consultar y modificar los detalles de mis tareas existentes,
**para** mantener mi lista de pendientes siempre actualizada.

Criterios de aceptación:
- **Dado** que un usuario autenticado accede a la aplicación, **cuando** carga la pantalla principal, **entonces** ve únicamente el listado de sus tareas guardadas y no las de otros usuarios.
- **Dado** que un usuario selecciona una tarea existente, **cuando** modifica el título, la descripción o la fecha límite y guarda los cambios, **entonces** la tarea se actualiza reflejando la nueva información.
- **Dado** que un usuario intenta guardar la edición de una tarea borrando su título por completo, **cuando** confirma la edición, **entonces** el sistema impide el guardado y exige ingresar un título válido.

---

### Story 5: Cambio de estado y eliminación de tareas
**Como** profesional del conocimiento,
**quiero** marcar tareas como completadas, archivarlas o eliminarlas,
**para** mantener mi espacio de trabajo libre de pendientes ya resueltos o descartados.

Criterios de aceptación:
- **Dado** que un usuario tiene una tarea en estado `pending`, **cuando** la marca como realizada, **entonces** su estado cambia a `completed`.
- **Dado** que un usuario selecciona una tarea en estado `pending` o `completed`, **cuando** elige archivarla, **entonces** su estado se actualiza a `archived`.
- **Dado** que un usuario decide eliminar una tarea, **cuando** confirma la acción de borrado, **entonces** la tarea es removida permanentemente del listado del usuario.
- **Dado** que una tarea recién creada nace en estado `pending`, **cuando** el usuario la transiciona a `completed` o `archived`, **entonces** el sistema solo permite transiciones entre los estados válidos del glosario (`pending`, `completed`, `archived`).

---

## Épica: Organización y filtrado

### Story 6: Filtrado por estado y visualización de estado vacío
**Como** profesional del conocimiento,
**quiero** filtrar mi lista de tareas por su estado o ver una pantalla explicativa cuando no tenga tareas,
**para** enfocarme en lo que tengo pendiente y entender qué hacer si mi lista está vacía.

Criterios de aceptación:
- **Dado** que un usuario selecciona el filtro de estado `pending`, **cuando** se aplica el filtro, **entonces** la vista muestra exclusivamente las tareas con estado `pending`.
- **Dado** que un usuario selecciona los filtros `completed` o `archived`, **cuando** interactúa con el selector de filtro, **entonces** la vista se actualiza mostrando únicamente las tareas que coincidan con dicho estado.
- **Dado** que un usuario no tiene ninguna tarea registrada (cuenta nueva) o ha archivado/borrado todas sus tareas, **cuando** visualiza la pantalla principal, **entonces** ve un estado vacío (empty state) con un mensaje que le invita a crear su primera tarea.

---

### Story 7: Ordenación por relevancia diaria
**Como** profesional del conocimiento,
**quiero** que mi listado de tareas se ordene priorizando las más relevantes para "hoy",
**para** saber de un vistazo qué debo atender primero sin perder tiempo organizando.

Criterios de aceptación:
- **Dado** que un usuario ingresa al listado principal de tareas, **cuando** se cargan sus tareas pendientes, **entonces** la lista se presenta por defecto ordenada mostrando en primer lugar las tareas relevantes para el día de hoy. *(Asumido: Criterio exacto de ordenación sujeto a refinamiento técnico).*
- **Dado** que un usuario tiene tareas con fecha límite para hoy y tareas con fechas posteriores o sin fecha, **cuando** observa la lista predeterminada, **entonces** las tareas con fecha límite de "hoy" aparecen posicionadas antes que las tareas futuras o sin fecha límite.

---

## Épica: Exportación

### Story 8: Exportación de tareas a CSV
**Como** profesional del conocimiento,
**quiero** exportar mis tareas a un archivo CSV,
**para** respaldar mi información o analizar mis pendientes en otras herramientas externas.

Criterios de aceptación:
- **Dado** que un usuario autenticado solicita exportar sus datos, **cuando** hace clic en el botón de exportar, **entonces** el sistema genera y descarga automáticamente un archivo en formato `.csv`.
- **Dado** que el archivo CSV es generado, **cuando** se inspecciona su contenido, **entonces** incluye como mínimo las columnas de título, descripción, estado (`pending`, `completed`, `archived`) y fecha límite para cada tarea del usuario.
- **Dado** que un usuario no tiene tareas registradas, **cuando** ejecuta la exportación a CSV, **entonces** el sistema descarga un archivo CSV válido que contiene únicamente la fila de encabezados con las columnas requeridas.

---

## Épica: Sincronización con Google Calendar

### Story 9: Conexión y desconexión de cuenta de Google
**Como** profesional del conocimiento,
**quiero** autorizar la conexión con mi cuenta de Google mediante OAuth,
**para** vincular FlowSync con mi Google Calendar o remover el acceso cuando lo desee.

Criterios de aceptación:
- **Dado** que un usuario no ha vinculado su cuenta de Google, **cuando** inicia el flujo de integración y aprueba la autorización OAuth 2.0 con Google, **entonces** FlowSync guarda de forma segura las credenciales de acceso y marca la cuenta como conectada.
- **Dado** que un usuario tiene su cuenta de Google conectada, **cuando** decide desconectarla, **entonces** FlowSync remueve la vinculación de OAuth y detiene futuras sincronizaciones.
- **Dado** que un usuario desconecta su cuenta de Google, **cuando** se completa la desconexión, **entonces** sus tareas creadas en FlowSync permanecen intactas en la aplicación sin ser eliminadas.

---

### Story 10: Sincronización de creación y actualización de tareas a Google Calendar
**Como** profesional del conocimiento con Google Calendar conectado,
**quiero** que mis tareas con fecha límite se creen y actualicen automáticamente como eventos en mi calendario,
**para** gestionar mi tiempo sin duplicar trabajo manualmente.

Criterios de aceptación:
- **Dado** que un usuario con Google Calendar conectado crea una nueva tarea con fecha límite en FlowSync, **cuando** la tarea se guarda con éxito, **entonces** se genera un evento correspondiente en su Google Calendar.
- **Dado** que un usuario modifica la fecha límite de una tarea existente en FlowSync, **cuando** se guardan los cambios, **entonces** el evento asociado en Google Calendar se actualiza reflejando la nueva fecha.
- **Dado** que un usuario crea una tarea sin fecha límite en FlowSync, **cuando** se guarda la tarea, **entonces** no se crea ningún evento en Google Calendar.

---

### Story 11: Sincronización de tareas completadas o eliminadas a Google Calendar
**Como** profesional del conocimiento con Google Calendar conectado,
**quiero** que el evento en mi calendario se elimine o actualice cuando complete o borre la tarea en FlowSync,
**para** que mi calendario refleje fielmente la disponibilidad de mi tiempo.

Criterios de aceptación:
- **Dado** que una tarea sincronizada con Google Calendar es marcada como `completed` en FlowSync, **cuando** se procesa el cambio, **entonces** el evento correspondiente en Google Calendar se elimina o se marca según el comportamiento definido para tareas completadas.
- **Dado** que una tarea sincronizada con Google Calendar es eliminada permanentemente en FlowSync, **cuando** se confirma el borrado, **entonces** el evento correspondiente en Google Calendar es eliminado.

---

### Story 12: Resiliencia y manejo de errores de sincronización con Google Calendar
**Como** profesional del conocimiento,
**quiero** que mis tareas se guarden en FlowSync aunque la API de Google no esté disponible,
**para** no perder mi información debido a fallos temporales de red o de la integración.

Criterios de aceptación:
- **Dado** que la API de Google falla o no está disponible al crear/modificar una tarea con fecha límite, **cuando** el usuario guarda la tarea en FlowSync, **entonces** la tarea se guarda correctamente en FlowSync y el fallo de sincronización se registra (log) de forma silenciosa para el usuario.
- **Dado** que una operación de sincronización falló por indisponibilidad de la API de Google, **cuando** el servicio o la conexión se restablece, **entonces** el sistema reintenta automáticamente la sincronización pendiente más tarde.
- **Dado** que ocurre un error de validación o autenticación en la sincronización con Google, **cuando** falla la operación, **entonces** la aplicación registra el evento en logs de observabilidad sin exponer errores técnicos al usuario.

---

## Supuestos y ambigüedades

1. **Criterio exacto de ordenación por "relevancia para hoy" (Sección 3.3 del PRD):**
   - *Ambigüedad:* El PRD indica explícitamente que *"el criterio exacto de ordenación queda a decisión del equipo durante el refinamiento"*.
   - *Resolución en el backlog:* Se redactó la Story 7 acotada al comportamiento básico visible (mostrar primero las tareas con fecha límite de hoy), sin asumir fórmulas de puntuación o prioridades complejas que no están definidas.

2. **Dirección de Sincronización Inversa (Google Calendar → FlowSync) (Sección 3.5 del PRD):**
   - *Ambigüedad:* La nota de producto del PRD menciona que la sincronización es primariamente FlowSync → Google Calendar, y que la sincronización inversa requiere un spike técnico previo.
   - *Resolución en el backlog:* No se generó ninguna story para la sincronización inversa (editar eventos en Google para modificar tareas en FlowSync) en este MVP, dejándola explícitamente fuera de alcance hasta contar con los resultados de dicho spike técnico.

3. **Comportamiento exacto del evento en Google Calendar al completar tarea (Sección 3.5 del PRD):**
   - *Ambigüedad:* El PRD indica que si el usuario completa una tarea, el evento en Google Calendar *"se elimina o se marca según corresponda"*, sin definir cuál de los dos comportamientos es el definitivo.
   - *Resolución en el backlog:* En la Story 11 se especificó en el criterio de aceptación que la acción admite cualquiera de los dos comportamientos a definir en el refinamiento, sin inventar una regla rígida no especificada.

4. **Recuperación de contraseña y verificación por email (Sección 3.1 del PRD):**
   - *Exclusión explícita:* El PRD menciona que *"No se requiere 'recordar contraseña' ni verificación de email por enlace en el MVP"*.
   - *Resolución en el backlog:* Se excluyeron intencionalmente del backlog historias de recuperación de clave o activación por email para respetar estrictamente según lo marcado en las cuales se tratarán post-MVP.
