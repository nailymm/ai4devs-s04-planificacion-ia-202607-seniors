# Entregable · Parte 2 — Output crudo de la IA

> Output generado al lanzar el prompt de `prompt.md` contra `docs/PRD.md`. Sin retocar.

---

### FASE 1: MVP Story Map (Esqueleto)

* **Épica 1: Autenticación y cuenta**
  * US 1.1: Crear cuenta e onboarding mínimo
  * US 1.2: Iniciar y cerrar sesión
* **Épica 2: Gestión de tareas (CRUD)**
  * US 2.1: Crear una tarea
  * US 2.2: Ver el listado de mis tareas
  * US 2.3: Editar y borrar una tarea
  * US 2.4: Cambiar el estado de una tarea
* **Épica 3: Organización y filtrado**
  * US 3.1: Filtrar tareas por estado y estado vacío
* **Épica 4: Exportación**
  * US 4.1: Exportar tareas a CSV
* **Épica 5: Sincronización con Google Calendar**
  * US 5.1: Conectar cuenta de Google (OAuth)
  * US 5.2: Sincronizar tareas con fecha hacia Google Calendar
  * US 5.3: Desconectar Google y manejar fallos de sincronización

---

### FASE 2: User Stories al Detalle

#### [US 1.1: Crear cuenta e onboarding mínimo]

**1. USER STORY**
Como visitante, quiero crear una cuenta con email y contraseña y ver un onboarding mínimo, para empezar a usar FlowSync con mis datos privados.

**2. INVEST CHECK**
Small: un solo flujo registro → bienvenida. Testable: validaciones de email/contraseña, cuenta creada y pantalla de onboarding son observables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - **Dado** que soy un visitante sin cuenta
  - **Cuando** me registro con un email válido y una contraseña de al menos 8 caracteres
  - **Entonces** se crea mi cuenta y llego a una pantalla de bienvenida que explica en una frase qué hace FlowSync y me invita a crear mi primera tarea
- **Escenario 2: Email ya registrado**
  - **Dado** que el email ya está registrado
  - **Cuando** intento crear una cuenta con ese email
  - **Entonces** el sistema indica que el email está en uso y me ofrece ir al inicio de sesión
- **Escenario 3: Contraseña demasiado corta**
  - **Dado** que soy un visitante
  - **Cuando** intento registrarme con una contraseña de menos de 8 caracteres
  - **Entonces** veo un error comprensible y no se crea la cuenta
- **Escenario 4: Email con formato inválido** `(asumido)`
  - **Dado** que soy un visitante
  - **Cuando** intento registrarme con un email mal formado
  - **Entonces** veo un error comprensible y no se crea la cuenta

**4. NON-GOALS (Out of Scope)**
- No incluye verificación de email por enlace
- No incluye “recordar contraseña”
- No incluye registro con Google OAuth (la conexión de Google es post-auth, en otra épica)

**5. DEFINITION OF DONE (DoD)**
- Validaciones de email/contraseña cubiertas con tests
- Errores mostrados de forma comprensible (NFR del PRD)
- Sesión post-registro coherente con tokens de acceso
- Placeholder OpenSpec listo para Sprint Planning

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.1: access tokens; sin verificación de email ni reset password en MVP
- Stack: AdonisJS auth (`@adonisjs/auth`), VineJS para validación

---

#### [US 1.2: Iniciar y cerrar sesión]

**1. USER STORY**
Como usuario registrado, quiero iniciar y cerrar sesión con email y contraseña, para acceder a mis tareas de forma segura y salir cuando termine.

**2. INVEST CHECK**
Small: dos acciones de sesión en un mismo flujo de cuenta. Testable: acceso con credenciales válidas/inválidas y cierre de sesión son verificables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — login**
  - **Dado** que tengo una cuenta registrada
  - **Cuando** inicio sesión con email y contraseña correctos
  - **Entonces** accedo a la aplicación autenticado
- **Escenario 2: Credenciales incorrectas** `(asumido: mensaje genérico por seguridad)`
  - **Dado** que tengo una cuenta registrada
  - **Cuando** intento iniciar sesión con contraseña incorrecta
  - **Entonces** veo un error comprensible y no accedo
- **Escenario 3: Caso feliz — logout**
  - **Dado** que estoy autenticado
  - **Cuando** cierro sesión
  - **Entonces** dejo de estar autenticado y no puedo acceder a mis tareas sin volver a iniciar sesión
- **Escenario 4: Acceso a rutas protegidas sin sesión** `(asumido)`
  - **Dado** que no estoy autenticado
  - **Cuando** intento acceder al listado de tareas
  - **Entonces** se me redirige o se me pide iniciar sesión

**4. NON-GOALS (Out of Scope)**
- No incluye “recordar contraseña”
- No incluye sesiones “remember me” persistentes más allá de lo descrito en el PRD
- No incluye SSO corporativo

**5. DEFINITION OF DONE (DoD)**
- Flujos login/logout con tests
- Tokens de acceso invalidados o no reutilizables tras logout `(asumido: detalle de invalidación)`
- Mensajes de error no técnicos

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.1: sesión mediante tokens de acceso
- Privacidad: datos de un usuario nunca visibles para otro

---

#### [US 2.1: Crear una tarea]

**1. USER STORY**
Como usuario autenticado, quiero crear una tarea con al menos un título, para registrar un pendiente en FlowSync.

**2. INVEST CHECK**
Small: un único create. Testable: persistencia de título/campos opcionales y estado inicial `pending` son comprobables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - **Dado** que estoy autenticado
  - **Cuando** creo una tarea con un título
  - **Entonces** la tarea se guarda con estado `pending` y aparece en mi listado
- **Escenario 2: Con descripción y fecha límite opcionales**
  - **Dado** que estoy autenticado
  - **Cuando** creo una tarea con título, descripción y fecha límite
  - **Entonces** la tarea se guarda con esos campos
- **Escenario 3: Título vacío**
  - **Dado** que estoy autenticado
  - **Cuando** intento crear una tarea sin título
  - **Entonces** veo un error comprensible y no se crea la tarea
- **Escenario 4: Solo mis tareas** `(asumido: aislamiento multi-tenant)`
  - **Dado** que estoy autenticado
  - **Cuando** creo una tarea
  - **Entonces** esa tarea solo es visible para mi usuario

**4. NON-GOALS (Out of Scope)**
- No incluye subtareas, etiquetas ni proyectos
- No incluye asignación a otros usuarios
- No incluye sincronización con Google en esta historia (cubierta en Épica 5)

**5. DEFINITION OF DONE (DoD)**
- Validación de título obligatorio con tests
- Estado inicial `pending` verificado
- UI usable en desktop y móvil (responsive NFR)

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- Modelo mínimo: título, descripción opcional, estado, fecha límite opcional (PRD §3.2 / glosario)

---

#### [US 2.2: Ver el listado de mis tareas]

**1. USER STORY**
Como usuario autenticado, quiero ver el listado de mis tareas ordenado de forma útil para “hoy”, para saber qué tengo que hacer sin buscar en otra herramienta.

**2. INVEST CHECK**
Small: lectura/listado. Testable: visibilidad solo de mis tareas, orden por defecto y rendimiento < 1s hasta 200 tareas son medibles.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - **Dado** que estoy autenticado y tengo tareas
  - **Cuando** abro el listado
  - **Entonces** veo mis tareas
- **Escenario 2: Orden orientado a “hoy”** `(asumido: criterio exacto pendiente de refinamiento — PRD lo deja abierto)`
  - **Dado** que tengo tareas con distintas fechas límite
  - **Cuando** abro el listado
  - **Entonces** las más relevantes para “hoy” aparecen primero según el criterio acordado en refinamiento
- **Escenario 3: Rendimiento**
  - **Dado** que tengo hasta 200 tareas
  - **Cuando** cargo el listado
  - **Entonces** carga en menos de 1 segundo
- **Escenario 4: No veo tareas de otros**
  - **Dado** que existen tareas de otro usuario
  - **Cuando** abro mi listado
  - **Entonces** no veo esas tareas

**4. NON-GOALS (Out of Scope)**
- No define aún el algoritmo exacto de ordenación (queda a refinamiento)
- No incluye búsqueda full-text `(asumido: no está en PRD)`
- No incluye vistas de calendario dentro de FlowSync

**5. DEFINITION OF DONE (DoD)**
- Test de aislamiento por usuario
- Smoke/perf básico del listado con volumen cercano a 200
- Responsive verificado

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- NFR rendimiento: < 1s con hasta 200 tareas
- Orden por defecto: decisión de equipo en refinamiento (PRD §3.3)

---

#### [US 2.3: Editar y borrar una tarea]

**1. USER STORY**
Como usuario autenticado, quiero editar cualquier campo de una tarea o borrarla, para mantener mis pendientes actualizados.

**2. INVEST CHECK**
Small: update/delete sobre una entidad. Testable: cambios persistidos y borrado efectivo son verificables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — editar**
  - **Dado** que tengo una tarea existente
  - **Cuando** edito título, descripción, estado o fecha límite
  - **Entonces** los cambios se persisten y se reflejan en el listado
- **Escenario 2: Caso feliz — borrar**
  - **Dado** que tengo una tarea existente
  - **Cuando** la borro
  - **Entonces** deja de aparecer en mi listado
- **Escenario 3: Editar con título vacío** `(asumido)`
  - **Dado** que estoy editando una tarea
  - **Cuando** dejo el título vacío y guardo
  - **Entonces** veo un error comprensible y no se pierden los datos previos
- **Escenario 4: Borrar tarea inexistente o ajena** `(asumido)`
  - **Dado** que la tarea no existe o no es mía
  - **Cuando** intento borrarla
  - **Entonces** la operación falla de forma segura sin filtrar datos ajenos

**4. NON-GOALS (Out of Scope)**
- No incluye papelera / soft-delete recuperable `(asumido: PRD solo dice borrar)`
- No incluye edición colaborativa
- No incluye efectos en Google Calendar aquí (Épica 5)

**5. DEFINITION OF DONE (DoD)**
- Tests de update/delete y autorización
- Validación de título en edición
- Mensajes de error claros

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.2: editar cualquier campo; borrar una tarea

---

#### [US 2.4: Cambiar el estado de una tarea]

**1. USER STORY**
Como usuario autenticado, quiero cambiar el estado de una tarea entre `pending`, `completed` y `archived`, para reflejar el progreso de mi trabajo.

**2. INVEST CHECK**
Small: transición de estado. Testable: estados válidos y estado inicial al crear ya cubierto; cambios de estado son aserciones simples.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — completar**
  - **Dado** que tengo una tarea en `pending`
  - **Cuando** la marco como `completed`
  - **Entonces** su estado pasa a `completed`
- **Escenario 2: Archivar**
  - **Dado** que tengo una tarea
  - **Cuando** la paso a `archived`
  - **Entonces** su estado es `archived`
- **Escenario 3: Estado inválido** `(asumido)`
  - **Dado** que estoy autenticado
  - **Cuando** intento asignar un estado que no sea `pending`, `completed` o `archived`
  - **Entonces** la operación se rechaza con error comprensible
- **Escenario 4: Reabrir completada** `(asumido: permitido salvo que refinamiento diga lo contrario)`
  - **Dado** que tengo una tarea `completed`
  - **Cuando** la vuelvo a `pending`
  - **Entonces** el estado queda en `pending`

**4. NON-GOALS (Out of Scope)**
- No incluye flujos de aprobación
- No incluye estados custom del usuario
- No incluye reglas de archivo automático por antigüedad

**5. DEFINITION OF DONE (DoD)**
- Tests de transiciones de estado
- UI de cambio de estado usable en responsive
- Consistencia con filtros de la Épica 3

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- Estados del glosario/PRD: `pending` | `completed` | `archived`

---

#### [US 3.1: Filtrar tareas por estado y estado vacío]

**1. USER STORY**
Como usuario autenticado, quiero filtrar mis tareas por estado y ver un empty state cuando no hay ninguna, para encontrar rápido lo relevante o empezar si aún no tengo tareas.

**2. INVEST CHECK**
Small: filtro + empty state. Testable: cada filtro y el empty state son escenarios UI/API claros.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — filtrar pendientes**
  - **Dado** que tengo tareas en distintos estados
  - **Cuando** filtro por `pending`
  - **Entonces** solo veo tareas `pending`
- **Escenario 2: Filtrar completadas o archivadas**
  - **Dado** que tengo tareas en distintos estados
  - **Cuando** filtro por `completed` o `archived`
  - **Entonces** solo veo las del estado elegido
- **Escenario 3: Empty state**
  - **Dado** que no tengo ninguna tarea (cuenta nueva o ninguna visible según el contexto de vacío del PRD)
  - **Cuando** abro el listado
  - **Entonces** veo un estado vacío con invitación a crear la primera tarea
- **Escenario 4: Filtro sin resultados** `(asumido)`
  - **Dado** que no tengo tareas en `archived`
  - **Cuando** filtro por `archived`
  - **Entonces** veo un mensaje de sin resultados (distinto o alineado al empty state, según UX)

**4. NON-GOALS (Out of Scope)**
- No incluye filtros por etiqueta/proyecto
- No incluye filtros por rango de fechas `(asumido: no está en PRD)`
- No fija el criterio exacto de ordenación “hoy”

**5. DEFINITION OF DONE (DoD)**
- Tests de filtro por cada estado
- Empty state visible y accionable
- Coherencia con listado de US 2.2

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.3: filtro por estado; empty state cuando no hay tareas (cuenta nueva o todas archivadas)

---

#### [US 4.1: Exportar tareas a CSV]

**1. USER STORY**
Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para llevarme mis datos fuera de FlowSync.

**2. INVEST CHECK**
Small: un export. Testable: archivo descargable con columnas mínimas verificables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - **Dado** que estoy autenticado y tengo tareas
  - **Cuando** exporto a CSV
  - **Entonces** descargo un archivo que incluye al menos título, descripción, estado y fecha límite de cada tarea
- **Escenario 2: Sin tareas** `(asumido)`
  - **Dado** que no tengo tareas
  - **Cuando** exporto a CSV
  - **Entonces** obtengo un CSV válido con cabeceras y sin filas de datos (o un mensaje claro; detalle UX `(asumido)`)
- **Escenario 3: Solo mis datos**
  - **Dado** que existen tareas de otros usuarios
  - **Cuando** exporto
  - **Entonces** el CSV solo contiene mis tareas
- **Escenario 4: Campos opcionales vacíos** `(asumido)`
  - **Dado** que tengo tareas sin descripción o sin fecha límite
  - **Cuando** exporto
  - **Entonces** esas columnas van vacías pero el archivo sigue siendo válido

**4. NON-GOALS (Out of Scope)**
- No incluye export a JSON/iCal
- No incluye importación
- No incluye exportación de tokens de Google

**5. DEFINITION OF DONE (DoD)**
- Test de contenido mínimo del CSV
- Autorización: solo datos del usuario
- Comportamiento documentado para campos vacíos

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.4: CSV con título, descripción, estado y fecha límite como mínimo

---

#### [US 5.1: Conectar cuenta de Google (OAuth)]

**1. USER STORY**
Como usuario autenticado, quiero conectar mi cuenta de Google a FlowSync mediante OAuth, para autorizar la sincronización de mis tareas con Google Calendar.

**2. INVEST CHECK**
Small: conexión OAuth y persistencia segura del vínculo. Testable: estados conectado/no conectado y fallo de autorización son observables.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz**
  - **Dado** que estoy autenticado y no tengo Google conectado
  - **Cuando** completo el flujo OAuth con Google con éxito
  - **Entonces** mi cuenta queda conectada y FlowSync puede sincronizar con mi Calendar
- **Escenario 2: Usuario cancela OAuth** `(asumido)`
  - **Dado** que inicio el flujo OAuth
  - **Cuando** cancelo o deniego permisos en Google
  - **Entonces** sigo sin conexión y mis tareas en FlowSync no se ven afectadas
- **Escenario 3: Tokens almacenados de forma segura**
  - **Dado** que conecté Google
  - **Cuando** se persisten las credenciales
  - **Entonces** los tokens se almacenan de forma segura y no son accesibles por otros usuarios
- **Escenario 4: Reintento de conexión ya conectado** `(asumido)`
  - **Dado** que ya tengo Google conectado
  - **Cuando** intento conectar de nuevo
  - **Entonces** el sistema indica que ya estoy conectado o renueva la autorización sin duplicar vínculos corruptos

**4. NON-GOALS (Out of Scope)**
- No incluye Outlook/iCal
- No incluye sync de eventos en esta historia (US 5.2)
- No incluye sync inversa Google → FlowSync como compromiso de MVP

**5. DEFINITION OF DONE (DoD)**
- Flujo OAuth 2.0 operable en entorno configurado (Google Cloud Console)
- Tests o checklist de seguridad de almacenamiento de tokens
- Logs básicos del intento de conexión `(asumido: alineado a observabilidad de sync)`

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.5 + §5: Google Calendar API, OAuth 2.0
- Riesgo: setup Google Cloud Console y revisión de permisos (PRD §7)
- NFR: tokens seguros; privacidad entre usuarios

---

#### [US 5.2: Sincronizar tareas con fecha hacia Google Calendar]

**1. USER STORY**
Como usuario autenticado con Google conectado, quiero que mis tareas con fecha límite se reflejen como eventos en Google Calendar y se actualicen o eliminen cuando cambien en FlowSync, para no copiar fechas a mano.

**2. INVEST CHECK**
Small a nivel de comportamiento de producto (un flujo de sync outbound), aunque técnicamente arriesgado; Testable vía creación/actualización/eliminación de eventos ante cambios de tarea.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — crear evento**
  - **Dado** que tengo Google conectado y creo o tengo una tarea con fecha límite
  - **Cuando** se sincroniza
  - **Entonces** aparece un evento correspondiente en mi Google Calendar
- **Escenario 2: Actualizar fecha**
  - **Dado** que una tarea con fecha ya tiene evento en Calendar
  - **Cuando** cambio la fecha límite en FlowSync
  - **Entonces** el evento en Google Calendar se actualiza
- **Escenario 3: Completar o borrar tarea**
  - **Dado** que una tarea tiene evento asociado
  - **Cuando** completo o borro la tarea en FlowSync
  - **Entonces** el evento en Google Calendar se elimina o se marca según corresponda
- **Escenario 4: Tarea sin fecha límite**
  - **Dado** que creo una tarea sin fecha límite
  - **Cuando** se evalúa la sincronización
  - **Entonces** no se crea un evento en Google Calendar
- **Escenario 5: Sync inversa no comprometida** `(asumido: fuera de alcance comprometido — nota de producto del PRD)`
  - **Dado** que edito un evento solo en Google Calendar
  - **Cuando** no hay spike/alcance acordado para sync inversa
  - **Entonces** no se exige que FlowSync actualice la tarea en el MVP

**4. NON-GOALS (Out of Scope)**
- Sync inversa completa Google → FlowSync (spike previo)
- Eventos recurrentes y casos límite de all-day sin decisión de producto `(asumido / riesgo PRD §7)`
- Calendarios que no sean Google

**5. DEFINITION OF DONE (DoD)**
- Escenarios create/update/delete (o mark) cubiertos con tests de integración o contrato
- Operaciones de sync registradas en logs (observabilidad NFR)
- Spike o decisión documentada sobre timezone y forma del evento `(asumido: necesario por riesgo §7)`

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- Dirección primaria MVP: FlowSync → Google Calendar (PRD §3.5)
- Riesgos: rate limits, timezones, all-day/recurring (PRD §7)
- Éxito MVP: < 5% fallos de sync no recuperables (PRD §6)

---

#### [US 5.3: Desconectar Google y manejar fallos de sincronización]

**1. USER STORY**
Como usuario autenticado, quiero desconectar Google cuando quiera y que mis tareas se conserven aunque la API de Google falle, para no perder datos si la sync se cae.

**2. INVEST CHECK**
Small: disconnect + resiliencia de errores. Testable: post-desconexión sin sync; tarea local persistida ante fallo de API; reintento posterior.

**3. ACCEPTANCE CRITERIA**
- **Escenario 1: Caso feliz — desconectar**
  - **Dado** que tengo Google conectado
  - **Cuando** desconecto mi cuenta de Google
  - **Entonces** FlowSync deja de sincronizar y mis tareas en FlowSync no se borran
- **Escenario 2: API de Google no disponible al sincronizar**
  - **Dado** que tengo Google conectado y cambio una tarea que requiere sync
  - **Cuando** la API de Google no está disponible o devuelve error
  - **Entonces** la tarea se guarda en FlowSync igual y la sincronización se reintenta más tarde
- **Escenario 3: Usuario informado del fallo de sync** `(asumido: forma exacta del aviso)`
  - **Dado** que falló una operación de sincronización
  - **Cuando** vuelvo a la app
  - **Entonces** puedo entender que la tarea está guardada pero la sync pendiente/fallida (sin error técnico crudo)
- **Escenario 4: Tras desconectar no se crean eventos nuevos**
  - **Dado** que desconecté Google
  - **Cuando** creo o edito una tarea con fecha
  - **Entonces** no se intenta crear/actualizar eventos en Google Calendar

**4. NON-GOALS (Out of Scope)**
- No borra eventos históricos en Google al desconectar `(asumido: PRD solo dice que no borra tareas en FlowSync; limpieza de eventos remotos no especificada)`
- No incluye notificaciones push/email del fallo
- No incluye panel avanzado de cola de reintentos para el usuario final `(asumido)`

**5. DEFINITION OF DONE (DoD)**
- Tests de desconexión y de persistencia local ante error de API
- Reintentos posteriores implementados o diseñados de forma verificable
- Logs de operaciones de sync fallidas/reintentadas

**6. OPENSPEC LINK**
`[OpenSpec Change Link: Ready to link upon Sprint Planning]`

**7. TECHNICAL CONTEXT**
- PRD §3.5: desconectar sin borrar tareas; guardar local + reintentar si Google falla
- NFR observabilidad: logs de sync
- Riesgo OAuth/API (PRD §7)
